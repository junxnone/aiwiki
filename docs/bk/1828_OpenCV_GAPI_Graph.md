-----

| Title     | OpenCV GAPI Graph                                      |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-08T10:49:28Z`                                 |
| Updated @ | `2026-12-09T09:27:30Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1828) |

-----

# G-API 内部：图表达、图编译、后端与 Fluid

G-API（Graph API）是 OpenCV
的图执行框架：先**声明**一个由算子组成的数据流图，再由编译器选后端、划分子图、调度执行。它的核心卖点是**把算法描述与执行策略分开**：同一份图可以在
CPU 参考后端、缓存友好的 Fluid 后端、OpenCL、OpenVINO 上执行，由后端决定内存与并行策略。本文基于 4.15-dev
源码（`modules/gapi/include/opencv2/gapi/`、`src/compiler/`、`src/backends/`、`src/executor/`、`doc/10-hld-overview.md`、`doc/30-implementation.markdown`），讲图表达、图编译与后端选择、各后端、Fluid
的 tile 融合优化。入门见 [G-API](0439_OpenCV_GAPI.md)，路线见 [OpenCV
RoadMap](1758_OpenCV_RoadMap.md)。注：5.x 的 `modules/` 里不再包含 `gapi`（见
[版本演进与仓库分工](1789_OpenCV_Overview_Versions.md)），本文以 4.x 为准。

## G-API 的图表达：GMat 与 GComputation

**API 层**（`doc/10-hld-overview.md`）的对象：

| 类                                                           | 含义                                                                                                                              |
| ----------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| `cv::GMat`                                                  | 图中的「矩阵」数据，**符号占位**，不含数据                                                                                                         |
| `cv::GScalar`、`cv::GArray<T>`、`cv::GOpaque<T>`、`cv::GFrame` | 标量、数组、不透明对象、媒体帧                                                                                                                 |
| 操作（kernel）                                                  | `core`、`imgproc`、`video`、`stereo`、`infer` 等命名空间里的函数，如 `cv::gapi::resize`、`cv::gapi::blur`，它们的参数与返回值是 `GMat` 等，**调用时不计算，只记录**到图里 |
| `cv::GComputation`                                          | 把一组输入与输出的 `GMat` 包成一个图                                                                                                          |
| `cv::GCompiled`                                             | 编译后的图，可当函数对象多次调用                                                                                                                |

最小示例：

``` cpp
cv::GMat in;
cv::GMat blurred = cv::gapi::blur(in, cv::Size(3, 3));
cv::GMat out = cv::gapi::resize(blurred, cv::Size(), 0.5, 0.5);
cv::GComputation graph(in, out);           // 捕获 in 到 out 的所有操作

cv::Mat src = cv::imread("a.png"), dst;
graph.apply(src, dst);                      // 隐式编译并执行
```

**表达式展开**（`gmodelbuilder.cpp`）：`GComputation`
的构造从输出开始**反向遍历**调用记录，生成一个**二部图**：节点分为
Data（数据）与 Operation（操作）两类，图总是以 Data 节点开始与结束，Operation 的输入输出都是 Data
节点。同一个 `GMat` 被多个操作使用时，只有一个 Data 节点（共享）。

**运行时参数**（如核大小 `cv::Size(3, 3)`）不是图的节点，而是作为操作的参数在建图时**捕获并保存**，编译或执行时取用。

**`apply` 与 `compile`**：

  - `apply(in,
    out)`：每次调用时检查输入元数据（类型、尺寸、通道）是否与上次相同，相同则复用已编译的结果，不同则重新编译；适合输入格式不确定的场景；
  - `compile(descr_of(in), args)`：**显式**编译，返回 `GCompiled`，之后
    `compiled(in, out)` 直接执行，不再检查编译条件；适合部署，输入格式固定时更快；
  - `compileStreaming(...)`：返回 `GStreamingCompiled`，用于视频流，见 [G-API
    扩展：自定义 kernel 与后端、流水线并行](1829_OpenCV_GAPI_Extend.md)。

**与 Mat 的区别**：`cv::Mat` 是即时执行，每次调用一个函数；`GMat`
是**延迟**的，整个图在编译时才被看见，所以能做**全局优化**（算子融合、内存复用、子图下放给不同后端），这是
G-API 的根本价值。代价是调试不直观，可以把图导出成 Graphviz 的 `.dot` 文件查看：用编译参数
`cv::graph_dump_path{"graph.dot"}`（`gcommon.hpp`），或环境变量
`GRAPH_DUMP_PATH`（`gcompiler.cpp` 里读取）。

## 图编译：子图划分与后端选择

编译由 `src/compiler/gcompiler.cpp` 驱动，构建在 **ADE**
图框架之上（`3rdparty/ade`），把编译拆成一串**遍（pass）**，ADE
负责遍的管理（`doc/10-hld-overview.md` 称 ADE 为 compiler pass
management engine）。`src/compiler/passes/` 里的遍与文件对应：

| 遍     | 文件                                                                      | 作用                                                                   |
| ----- | ----------------------------------------------------------------------- | -------------------------------------------------------------------- |
| 展开与检查 | `kernels.cpp`、`helpers.cpp`                                             | 验证图的合法性，为每个操作**选 kernel**（见下）                                        |
| 元数据推导 | `meta.cpp`                                                              | 根据输入元数据（尺寸、类型）推导每个 Data 节点的元数据，检查运行时输入格式是否匹配                         |
| 变换    | `transformations.cpp`、`pattern_matching.cpp`、`perform_substitution.cpp` | **子图替换**：用 `GTransform` 把一组操作的模式替换成更高效的组合（例如把「颜色转换加缩放」融合），使用用户或内置的变换 |
| 分岛    | `islands.cpp`                                                           | 把图划分成**岛（Island）**：同一岛内的操作由同一个后端执行                                   |
| 流式    | `streaming.cpp`                                                         | 流式编译时插入源与汇节点                                                         |
| 执行规划  | `exec.cpp`                                                              | 让每个后端为自己的岛生成可执行对象                                                    |
| 内部优化  | `intrin.cpp`                                                            | 处理 `desync` 等「内建」操作                                                  |
| 导出    | `dump_dot.cpp`                                                          | 输出 Graphviz 的 `.dot` 文件，用于可视化                                        |

### Kernel 选择与后端

每个**操作**（API）可以有多个**实现**（kernel），分属不同的**后端**。用户用 **kernel
包（`GKernelPackage`）** 告诉编译器有哪些实现可选：

``` cpp
auto pkg = cv::gapi::combine(cv::gapi::core::fluid::kernels(),
                             cv::gapi::imgproc::fluid::kernels());   // 用 Fluid 的实现
graph.apply(src, dst, cv::compile_args(pkg));
```

  - 不传包时，**默认只有 OpenCV（CPU）后端**；
  - `cv::gapi::combine(a, b)` 合并两个包，后一个与前一个冲突时的优先规则以 `combine`
    的文档为准；`cv::gapi::kernels<...>()` 把自定义 kernel 打包；
  - 编译器的「kernels 遍」为每个操作在包里找实现；**找不到**则编译失败并提示缺少哪个操作的实现。

### 分岛与执行

**岛（Island）**：编译器把相邻、由同一后端执行的操作聚成一个岛（`gislandmodel.cpp`），岛之间通过 Data
节点交换数据。岛的作用：

  - 后端以**岛**为单位编译与调度：Fluid 把岛内的操作融合成一条流水线；OpenVINO 后端把 `infer`
    操作放进一个推理请求；
  - 跨岛的数据需要在后端间转换（如 Fluid 的缓冲与 `cv::Mat` 之间），这是混用后端的开销所在。

**执行器**（`src/executor/`）：`GExecutor`（单线程顺序）、`GThreadedExecutor`（多线程并行执行独立的岛，由编译参数
`cv::use_threaded_executor(nthreads)`
开启）、`GStreamingExecutor`（流式，每个岛一个线程，用队列连接）、`gtbbexecutor.cpp`（用
TBB 的版本）；`gasync.cpp` 提供异步 API（`cv::gapi::wip::async`）。

## 后端：CPU Fluid OpenCL 与 OpenVINO

`src/backends/` 下每个目录是一个后端：

| 后端                   | 目录                                                     | 说明                                                                          |
| -------------------- | ------------------------------------------------------ | --------------------------------------------------------------------------- |
| OpenCV（CPU，**参考后端**） | `cpu/`                                                 | 每个操作直接调 OpenCV 的对应函数（`cv::blur` 等），适合原型与默认使用，内核定义用 `GAPI_OCV_KERNEL`        |
| Fluid                | `fluid/`                                               | CPU 上的**缓存友好**后端，自带一套 kernel，见下一节                                           |
| OpenCL               | `ocl/`                                                 | 每个操作调 T-API 的 `UMat` 版本，见 [OpenCL 加速架构](1772_OpenCV_OpenCL_Architecture.md) |
| OpenVINO             | `ie/`（Inference Engine 旧 API）与 `ov/`（OpenVINO 2.0 API） | `cv::gapi::infer<Net>(...)` 把神经网络推理作为图里的一个操作，由 OpenVINO 执行；输入输出是 `GMat`     |
| ONNX Runtime         | `onnx/`                                                | 同上，由 ONNX Runtime 执行                                                        |
| OAK                  | `oak/`                                                 | Luxonis OAK 相机的片上处理                                                         |
| PlaidML              | `plaidml/`                                             | 历史后端                                                                        |
| render               | `render/`                                              | 在图像上绘制文字与形状                                                                 |
| python               | `python/`                                              | 用 Python 函数实现的 kernel                                                       |
| streaming            | `streaming/`                                           | 流相关的内建操作                                                                    |
| common               | `common/`                                              | 各后端共享的辅助代码                                                                  |

后端提供的内容（`doc/30-implementation.markdown` 的 Backends
一章）：**后端的工作范围**是实现图中被分配给它的岛的执行，以及（可选）注入后端专属的编译遍。统一的**内部后端
API**使第三方可以增加新后端，见 [G-API 扩展：自定义 kernel
与后端、流水线并行](1829_OpenCV_GAPI_Extend.md)。

后端的选择原则：

| 需求                 | 选择                                                |
| ------------------ | ------------------------------------------------- |
| 先跑通与调试             | OpenCV 后端                                         |
| CPU 上追求内存局部性与低延迟   | Fluid（用于逐像素、窗口类的操作；kernel 覆盖有限）                   |
| 有 GPU 且操作支持 OpenCL | OpenCL 后端                                         |
| 图里有神经网络推理          | OpenVINO 或 ONNX 后端                                |
| 同一个图混合             | 用 `GKernelPackage` 为不同操作选不同后端，编译器自动分岛，注意跨岛的数据转换开销 |

## Fluid 后端的 tile 融合优化

**问题**：传统流水线（OpenCV 逐函数调用）每个函数处理完整幅图，中间结果都要写回内存：对一张 1080p 的灰度图，一个 5
步的流水线读写整图 10 次，内存带宽成为瓶颈，见
[性能分析方法](1805_OpenCV_Profile_Method.md) 的 Roofline 一节。

**Fluid 的做法**（`src/backends/fluid/`）：**不按「整幅图 × 算子」，而按「输出的一小块（行）×
整条流水线」处理**，使中间结果始终留在缓存里：

1.  **缓冲与行**（`gfluidbuffer.cpp`）：Fluid 的 `FluidBuffer`
    是**环形的行缓冲**，只保存当前需要的几行，而不是整幅中间图；每个
    kernel 声明自己的**窗口**（`window`，如 3×3 滤波需要 3 行输入）与**每次迭代产生的行数
    `lpi`**（lines per iteration）；
2.  **反向拉取**：图的输出端驱动：要产出输出的第 $i$ 行，需要上游算子产出对应的若干行；每个 kernel
    的「窗口」决定了它需要上游多少行，沿图向上逐级传播这个需求；
3.  **按需计算**：上游每个算子只算出下游需要的行，算出就立刻被下游消费，然后缓冲区复用，所以每个中间缓冲只需要「窗口高度加若干行」；
4.  **边界处理**：窗口算子在图像边缘需要边界扩展，Fluid
    在缓冲层处理（`FluidUseOwnBorderBuffer`、边界模式），kernel
    本身不用关心；
5.  **kernel 写法**（`GAPI_FLUID_KERNEL(Name, Op, scratch)`）：kernel 的
    `run(...)` 接收的是**行数据视图**（`cv::gapi::fluid::View` 与
    `Buffer`），对输出的每一行调用，内部是 SIMD
    友好的逐行循环；`gfluidcore.cpp`、`gfluidimgproc.cpp` 里是内置
    kernel，带 SSE4.1 与 AVX2
    的专门版本（`gfluidcore_simd_sse41.hpp`、`gfluidimgproc_simd_avx2.hpp`、`*_func.simd.hpp`，同样用多
    ISA 分派）；
6.  **并行**（`GFluidParallelOutputRois`、`GFluidParallelFor`）：把输出图按 ROI
    切成若干块，每块独立走完整条流水线；`GFluidParallelFor` 允许用户提供自己的
    `parallel_for`（例如接入线程池），ROI 间的边界重叠行会被重复计算，这是并行的代价；
7.  **局限**：只覆盖有限的操作集（`core`、`imgproc` 里的一部分，不含
    DFT、排序等需要全局数据的操作）；需要全局数据的操作自然是「岛」的边界；

**效果的来源**：从 $O(\\text{整图})$ 的中间缓冲变成 $O(\\text{窗口} \\times
\\text{宽度})$，既**降低内存占用**，也**提高缓存命中率**；对「多个简单逐像素或小窗口操作串联」的流水线收益最大。在这类流水线上，和逐函数调用相比能得到明显提速（数值取决于流水线、尺寸与机器，需要自己测）。

**这个设计与手写优化的关系**：`FilterEngine`（见 [滤波内部：FilterEngine、filter2D
与边界处理](1806_OpenCV_ImgProc_Filter.md)）的环形行缓冲是同样的思路，但只在单个滤波算子内部；Fluid
把它推广到整个流水线，见 [访存优化：对齐、分块、滑动窗口与定点](1771_OpenCV_CPUOpt_Memory.md)。

## Reference

  - OpenCV
    源码：`modules/gapi/include/opencv2/gapi/gcomputation.hpp`、`gkernel.hpp`、`fluid/gfluidkernel.hpp`、`modules/gapi/src/compiler/`、`src/backends/`、`src/executor/`、`modules/gapi/doc/10-hld-overview.md`、`30-implementation.markdown`
  - ADE 图库（G-API 的图框架依赖，构建时 `NOT TARGET ade` 则自行获取）；OpenCV G-API
    教程：<https://docs.opencv.org/4.x/d0/d1e/gapi.html>
