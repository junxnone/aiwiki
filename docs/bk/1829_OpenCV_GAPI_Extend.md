-----

| Title     | OpenCV GAPI Extend                                     |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-08T10:49:35Z`                                 |
| Updated @ | `2026-12-09T09:27:37Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1829) |

-----

# G-API 扩展：自定义 kernel 与后端、流水线并行

G-API
的价值有一半在**可扩展**：自己加一个算子、给已有算子换一个实现、写一个全新的后端，都不用改框架核心；另一半在**流式执行**：把图按流水线并行地跑在视频流上。本文基于
4.15-dev
源码（`modules/gapi/include/opencv2/gapi/gkernel.hpp`、`cpu/gcpukernel.hpp`、`fluid/gfluidkernel.hpp`、`gstreaming.hpp`、`streaming/`、`src/api/gbackend_priv.hpp`、`src/compiler/gislandmodel.hpp`、`src/backends/cpu/`、`src/executor/`）。图的基本概念见
[G-API 内部：图表达、图编译、后端与 Fluid](1828_OpenCV_GAPI_Graph.md)，路线见 [OpenCV
RoadMap](1758_OpenCV_RoadMap.md)。5.x 的主仓库不含 `gapi`，本文以 4.x 为准。

## 自定义 kernel 与自定义操作

G-API 区分两个概念：\*\*操作（Operation /
API）\*\*是接口——名字、输入输出类型与元数据推导；\*\*kernel（实现）\*\*是某个后端对这个接口的具体实现。

### 定义一个新操作：G\_TYPED\_KERNEL

``` cpp
G_TYPED_KERNEL(GMyScale, <cv::GMat(cv::GMat, double)>, "org.example.myscale") {
    static cv::GMatDesc outMeta(const cv::GMatDesc& in, double) {
        return in;                    // 输出的描述（尺寸、类型）与输入相同
    }
};
cv::GMat myScale(const cv::GMat& in, double k) { return GMyScale::on(in, k); }
```

  - `G_TYPED_KERNEL(Class, API 签名, ID字符串)`（`gkernel.hpp`）声明一个新操作；
  - 必须提供静态函数
    **`outMeta`**：根据输入的元数据（`GMatDesc`：深度、通道、尺寸等，标量与数组各有描述类型）推导输出的元数据，编译器在「元数据推导遍」里用它检查图的合法性并分配缓冲；
  - `GMyScale::on(...)` 是向图里**记录**一个调用节点的入口，调用时不计算；
  - ID 字符串全局唯一（惯例是反域名形式），用于序列化与按名字查找 kernel；
  - 多输出的操作用 `std::tuple<GMat, GMat>` 返回，见 `G_TYPED_KERNEL` 的多返回值形式。

### 给操作写实现

**OpenCV（CPU）后端实现**——最简单，直接调用 OpenCV 函数：

``` cpp
GAPI_OCV_KERNEL(GCPUMyScale, GMyScale) {
    static void run(const cv::Mat& in, double k, cv::Mat& out) {
        in.convertTo(out, -1, k);     // 输出矩阵已按 outMeta 分配好
    }
};
auto pkg = cv::gapi::kernels<GCPUMyScale>();
graph.apply(src, dst, cv::compile_args(pkg));
```

  - `GAPI_OCV_KERNEL(Name, API)`（`cpu/gcpukernel.hpp`）声明继承
    `cv::GCPUKernelImpl<Name, API>` 的实现，`run` 的参数与操作的输入输出一一对应：输入用 `const
    cv::Mat&`、`const cv::Scalar&`、`std::vector<T>` 等，输出用非 const 引用；
  - 输出缓冲由框架根据 `outMeta` **事先分配**，实现里往里写即可；
  - 需要持有状态的 kernel（如背景建模）用 `GAPI_OCV_KERNEL_ST`，状态对象在 `setup` 里创建，每次
    `run` 带着状态。

**Fluid 后端实现**：`GAPI_FLUID_KERNEL(Name, API, scratch)`，`run`
接收的是**行视图**，需要声明窗口大小（`window`）与边界处理、每次迭代的行数（`lpi`），适合逐像素与小窗口操作，见
[G-API 内部：图表达、图编译、后端与 Fluid](1828_OpenCV_GAPI_Graph.md) 的 Fluid 一节；

**OpenCL 后端实现**：`GAPI_OCL_KERNEL`，参数是 `cv::UMat`；

**其他形态**：

  - **复合 kernel（compound kernel，`GAPI_COMPOUND_KERNEL`）**：用已有的 G-API
    操作**拼装**出新操作的实现（用 G-API 实现 G-API 的操作），编译时被展开成子图，参与融合与分岛；
  - **图变换（`GTransform`）**：把一组操作的**模式**替换成另一组更高效的组合，在编译的变换遍里应用（见
    `pattern_matching.cpp`），用于「颜色转换加缩放」这类固定组合的优化；
  - **Python kernel**：`src/backends/python/` 允许用 Python 函数实现 kernel；
  - **注册与选择**：`cv::gapi::kernels<A, B, ...>()` 打包成 `GKernelPackage`，用
    `cv::gapi::combine(pkg1, pkg2)` 合并，用 `cv::gapi::use_only{pkg}`
    作为编译参数表示**只用这个包**；同一个操作有多个实现时，由包里的后端优先级与编译参数决定用谁。

### 自定义操作的注意事项

1.  `outMeta` 要完整正确：错误的元数据会导致运行时缓冲大小不对；
2.  kernel 不要有隐含的全局状态，因为图可能被并行执行；
3.  对每个新操作写**单元测试**，和不用 G-API 的参考实现逐像素对比，见
    [精度测试写法](1782_OpenCV_Test_Accuracy.md)；
4.  序列化（`s11n`）需要的话，为自定义的参数类型提供序列化支持；
5.  新操作想暴露给 Python，需要 `GAPI_WRAP` 一类的标记与绑定声明，见 [hdr\_parser 解析头文件与
    CV\_WRAP CV\_EXPORTS\_W 宏](1833_OpenCV_Binding_Python.md)。

## 自定义后端的开发

**后端的职责范围**（`doc/30-implementation.markdown` 的「Backend scope of work」）：

1.  **提供 kernel 实现**与让编译器能找到它们（`GKernelPackage`）；
2.  **理解被分配给它的岛**：为每个岛生成一个可执行对象（`GIslandExecutable`）；
3.  **（可选）注入专属的编译遍**，比如 Fluid 在编译里加入「缓冲分配」「窗口推导」的遍，OpenVINO 后端加「网络加载」的遍。

**需要实现的接口**：

| 接口                                                                        | 位置            | 作用                                                                                                                                                                   |
| ------------------------------------------------------------------------- | ------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `cv::gapi::GBackend` 与它的实现类 `GBackend::Priv`（`src/api/gbackend_priv.hpp`） | 后端的「身份」与行为的集合 | 对外是一个轻量句柄，持有 `Priv` 的共享指针                                                                                                                                            |
| `Priv::unpackKernel(graph, op_node, impl)`                                | 编译时           | 把用户的 kernel 实现（`GKernelImpl`）解包到图的 operation 节点上，挂上后端自己的数据（比如函数指针、窗口信息）                                                                                              |
| `Priv::compile(graph, args, nodes, ins_data, outs_data)`                  | 编译时           | 对分给本后端的一个岛，返回一个**可执行对象**（`EPtr`，即 `GIslandExecutable` 的智能指针）；带 `ins_data`、`outs_data` 的新版本是现行的，旧版本被标注为废弃                                                             |
| `Priv::addBackendPasses(ctx)`                                             | 编译时           | 加入后端专属的通用编译遍                                                                                                                                                         |
| `Priv::addMetaSensitiveBackendPasses(ctx)`                                | 编译时           | 加入**依赖元数据**的遍：流式编译（`compileStreaming`）可以**不带输入元数据**，这时依赖元数据的遍要等元数据可用时再执行                                                                                             |
| `GIslandExecutable`（`src/compiler/gislandmodel.hpp`）                      | 运行时           | 执行一个岛：`run(input_objs, output_objs)`（或流式的 `run(IInput&, IOutput&)`）、`reshape(graph, args)`（输入尺寸变化时重新配置）、`handleNewStream()` 与 `handleStopStream()`（流开始与结束时的回调，默认空实现） |

**写一个最小后端的步骤**：

1.  参考
    `src/backends/cpu/`（`gcpubackend.cpp/.hpp`、`GCPUExecutable`）：这是最短的完整后端，逻辑只是**按拓扑序依次调用每个
    kernel 的函数**；
2.  定义后端的 kernel 实现基类（对应 `GCPUKernelImpl`），实现 `GKernelImpl` 的创建函数；
3.  实现 `GBackend::Priv` 的子类：`unpackKernel` 把实现存到节点的元数据里；`compile` 构造一个继承
    `GIslandExecutable` 的执行器，`run` 里读取输入对象、调用 kernel、写输出对象；
4.  提供一个 `GKernelPackage`，在里面登记后端的所有 kernel；
5.  数据交换：岛之间的数据对象是
    `cv::GRunArg`（`Mat`、`Scalar`、数组、不透明对象、`RMat`、`MediaFrame`），后端要把自己的内存表示与这些类型互转；用
    `RMat`（`cv::RMat::IAdapter`）可以让后端**直接暴露自己的内存**而不是拷贝成
    `cv::Mat`，实现零拷贝；
6.  测试：用 `modules/gapi/test` 里的通用后端测试（对所有后端参数化）验证每个 kernel 与参考结果一致；
7.  文档：参考 `doc/30-implementation.markdown` 的 Backends 章。

**现成后端的参考价值**：`ocl/`（最薄的包装）、`fluid/`（带专属编译遍与特殊内存模型）、`ie/`、`ov/`、`onnx/`（把
`infer` 操作交给外部推理引擎，涉及模型加载、输入输出绑定与异步）、`oak/`（片上设备）。

## 流水线并行 与 视频流处理优化

视频处理是一个**源 → 多级处理 →
汇**的流水线。顺序执行的总吞吐受最慢阶段与阶段之和限制；**流水线并行**让不同帧同时在不同阶段处理。G-API
的流式 API 内建了这个能力。

### 流式编译与执行

``` cpp
auto pipeline = graph.compileStreaming(cv::compile_args(pkg));   // GStreamingCompiled
pipeline.setSource(cv::gapi::wip::make_src<cv::gapi::wip::GCaptureSource>("video.mp4"));
pipeline.start();
cv::Mat out;
while (pipeline.pull(cv::gout(out))) {        // 阻塞取一帧结果；流结束返回 false
    cv::imshow("result", out);
    if (cv::waitKey(1) == 27) { pipeline.stop(); break; }
}
```

  - `GComputation::compileStreaming(...)` 返回
    `GStreamingCompiled`，具有「播放器」语义：`setSource`（`gstreaming.hpp`，可传
    `IStreamSource` 或用 `cv::gin(...)`
    传入）、`start()`、`pull(outs)`（阻塞）、`try_pull(outs)`（非阻塞）、`stop()`、`running()`；
  - **源**：`cv::gapi::wip::IStreamSource` 接口（`streaming/source.hpp`，要实现
    `pull(Data&)`），内置 `GCaptureSource`（基于
    `VideoCapture`，`streaming/cap.hpp`）、`QueueSource`（外部推送，`queue_source.hpp`）、GStreamer
    源（`streaming/gstreamer/`），也可以自己写；
  - **执行**（`src/executor/gstreamingexecutor.cpp`）：`GStreamingExecutor`
    为**每个岛一个线程**，岛之间用**并发队列**（`conc_queue.hpp`）连接，源线程不断读入帧，每个岛处理完交给下一个岛。结果就是：帧
    $k$ 在第 3 个岛处理时，帧 $k+1$ 在第 2 个岛，帧 $k+2$ 在第 1 个岛，**阶段间并行**；
  - **队列容量**：编译参数
    `cv::gapi::streaming::queue_capacity{n}`（`gstreaming.hpp`，默认
    1）控制岛间队列深度，加大可以吸收阶段耗时的抖动，但增加延迟与内存。

### 为什么这样能优化

| 手段              | 效果                                                                                                                                                      |
| --------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 阶段并行            | 吞吐接近**最慢一个阶段**的倒数，而不是各阶段耗时之和                                                                                                                            |
| 异构分岛            | 把 CPU 预处理、GPU 或 VPU 推理、CPU 后处理放在不同的岛，各用各的硬件，同时工作                                                                                                        |
| **desync（去同步）** | `cv::gapi::streaming::desync(g)`（`streaming/desync.hpp`）开启一个**不与主流水线同步**的分支：例如检测只每几帧做一次，而显示每帧都刷新；分支的输出用带去同步结果的 `pull` 取，慢分支不会拖慢快分支                      |
| 零拷贝帧            | `cv::GFrame` 与 `MediaFrame`（`media.hpp`）把硬件解码出的帧**直接传给推理后端**，不转换成 `cv::Mat`，见 [VideoCapture 与 VideoWriter：属性、编码器与硬件加速](1823_OpenCV_VideoIO_Property.md) |
| 异步 API          | `cv::gapi::wip::async(...)`（`gcomputation_async.hpp`）把一次 `apply` 放到后台线程，回调或 future 取结果，适合少量异步任务而不是连续流                                                   |
| 多线程执行器          | `cv::use_threaded_executor(n)` 让**图内独立的分支**并行执行（`GThreadedExecutor`），和流式的阶段并行互补                                                                         |
| Fluid 的并行 ROI   | 同一帧内部按输出 ROI 并行，见 [G-API 内部：图表达、图编译、后端与 Fluid](1828_OpenCV_GAPI_Graph.md)                                                                               |

### 调优方法

1.  **先测各岛耗时**：每个岛在流式执行时单独记录耗时，找最慢的阶段，改善它（换后端、减少拷贝、降低分辨率），因为流水线速度由它决定；
2.  **关注延迟**：流水线并行提升**吞吐**但**增加延迟**（帧要穿过所有队列）；实时交互应用把 `queue_capacity`
    保持小，并用 desync 把非关键分支分出去；
3.  **丢帧策略**：源产生帧快于消费时，队列满会阻塞源（背压）；对摄像头源，通常希望丢旧帧保最新，需要在源里实现，或在
    `QueueSource` 外自己控制；
4.  **验证正确性**：每帧输出与同一图的非流式 `apply` 结果对比（流式只改变调度，不改变结果）；
5.  **性能分析**：用 `GRAPH_DUMP_PATH` 导出图确认岛划分是否符合预期（跨岛太多会增加转换开销），线程活动用
    `perf`、VTune 的线程视图观察，见 [性能分析工具](1804_OpenCV_Profile_Tools.md)。

## Reference

  - OpenCV
    源码：`modules/gapi/include/opencv2/gapi/gkernel.hpp`、`cpu/gcpukernel.hpp`、`fluid/gfluidkernel.hpp`、`gstreaming.hpp`、`streaming/desync.hpp`、`streaming/source.hpp`、`modules/gapi/src/api/gbackend_priv.hpp`、`src/compiler/gislandmodel.hpp`、`src/executor/gstreamingexecutor.cpp`、`modules/gapi/doc/20-kernel-api.markdown`、`30-implementation.markdown`
  - OpenCV G-API 教程：<https://docs.opencv.org/4.x/d0/d1e/gapi.html>
