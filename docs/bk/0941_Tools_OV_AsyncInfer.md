-----

| Title     | Tools OV AsyncInfer                                   |
| --------- | ----------------------------------------------------- |
| Created @ | `2026-12-02T10:45:48Z`                                |
| Updated @ | `2026-12-02T10:45:48Z`                                |
| Labels    | \`\`                                                  |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/941) |

-----

# 异步推理与多流

同步推理（`infer()`）一次只处理一个请求，调用线程要等它完成；异步推理把「提交」和「等待」拆开，让设备在计算时，应用可以去读下一帧、做后处理，同时让设备里同时跑多个请求。OpenVINO
官方的建议很直接：**生产代码优先用异步
API，吞吐量场景必须用**。本文讲清楚三件事：异步请求怎么写、设备里的**流（streams）**是什么、什么时候要用**批（batching）**，以及怎样让运行时自己选（性能提示）。

## 同步和异步的区别

``` mermaid
sequenceDiagram
    participant App as 应用线程
    participant Dev as 设备
    Note over App,Dev: 同步 infer 串行
    App->>Dev: 提交帧1
    Dev-->>App: 完成
    App->>Dev: 提交帧2
    Dev-->>App: 完成
    Note over App,Dev: 异步 start_async 重叠
    App->>Dev: 提交帧1
    App->>App: 读取帧2
    App->>Dev: 提交帧2
    Dev-->>App: 帧1完成 回调
    App->>App: 读取帧3
    Dev-->>App: 帧2完成 回调
```

图中：

  - 上半部分是同步：应用线程提交后一直等待，设备在等应用准备下一帧时是空闲的，一帧的总时间是「采集 + 推理 + 后处理」之和。
  - 下半部分是异步：设备计算帧 1 的同时，应用已经在读取帧 2，整体帧率只取决于流水线里最慢的一段，而不是各段之和。
  - 关键结论：异步把采集等「非推理」时间藏在了推理时间后面；设备一直有活干。

| 方式     | API                                  | 特点                 | 适合                |
| ------ | ------------------------------------ | ------------------ | ----------------- |
| 同步     | `infer()`、`compiled(x)`              | 简单，串行执行，延迟最低       | 每个输入源一个线程、对单次延迟敏感 |
| 异步（等待） | `start_async()` + `wait()`           | 提交与等待分开，应用可以并行做别的事 | 少量并行请求            |
| 异步（回调） | `set_callback()` / `AsyncInferQueue` | 事件驱动，不依赖完成顺序，最通用   | 多路视频、批处理、服务端      |

表中：并行运行多个请求时，`wait()` 只等待指定的那一个请求，而请求的**完成顺序没有保证**，所以官方认为回调是最可扩展的做法。

## Python：AsyncInferQueue

``` python
import openvino as ov

core = ov.Core()
compiled = core.compile_model("model.xml", "CPU", {"PERFORMANCE_HINT": "THROUGHPUT"})

results = {}
def on_done(request, frame_id):
    # 回调里只做轻量工作；request 用完后会被队列重新利用
    results[frame_id] = request.get_output_tensor(0).data.copy()

queue = ov.AsyncInferQueue(compiled)         # 不写 jobs：用 OPTIMAL_NUMBER_OF_INFER_REQUESTS
queue.set_callback(on_done)

for i, frame in enumerate(frames):
    queue.start_async({0: frame}, userdata=i)   # 空闲请求才会被取用；全忙时这里会阻塞
queue.wait_all()                                 # 等全部完成
```

其中：

  - `AsyncInferQueue(compiled, jobs)` 管理一组推理请求，`jobs`
    是请求数；不写时取设备推荐的最优请求数。
  - `start_async(inputs, userdata)` 找一个空闲请求提交，没有空闲请求时会等待；`userdata`
    会原样传给回调，用来知道是哪一帧的结果。
  - 回调在线程池里执行，**必须线程安全**，也不能做重活（磁盘 I/O、阻塞调用）。回调里取走的数据要
    `copy()`，因为请求稍后会被复用。
  - `start_async` 会释放 Python 的 GIL，所以异步等待期间别的 Python 线程可以工作。
  - 官方提醒：这些方法与具体软硬件强相关，没测过就别过早优化。

### 单个请求的形式

``` python
request = compiled.create_infer_request()
request.set_callback(lambda req, userdata: print("done", userdata), "frame-0")   # 回调参数是 (请求, userdata)；也可以不设回调，只用 wait()
request.start_async({0: frame})
# ... 这里可以做别的事 ...
request.wait()
out = request.get_output_tensor(0).data
```

### 共享内存与「延迟返回」

  - `share_inputs=True`：输入张量与 numpy 数组零拷贝，输入很大时有收益。`compiled(x)`
    默认开启，`infer()` 和 `start_async()` 要手动打开。
  - `share_outputs=True`：返回 numpy 视图而不是拷贝，默认关闭。共享后，下一次推理可能改写之前拿到的输出。
  - **延迟返回（postponed return）**：只关心部分输出，或模型之间用 `Tensor` 直接串接时，不要一次取回全部
    `OVDict`，等需要时再取。

## C++：回调写法

``` cpp
ov::CompiledModel compiled = core.compile_model("model.xml", "CPU", ov::hint::performance_mode(ov::hint::PerformanceMode::THROUGHPUT));
uint32_t n = compiled.get_property(ov::optimal_number_of_infer_requests);

std::vector<ov::InferRequest> requests;
for (uint32_t i = 0; i < n; ++i) requests.push_back(compiled.create_infer_request());

for (auto& r : requests) {
    r.set_callback([&r](std::exception_ptr err) {
        if (err) { /* 处理错误 */ return; }
        const ov::Tensor out = r.get_output_tensor();
        // 取走结果，再把下一帧交给这个请求
    });
    r.start_async();
}
```

其中：

  - `ov::optimal_number_of_infer_requests`
    是编译后的模型查询出来的「至少需要多少个并行请求才能喂饱设备」。官方强调：应用至少要同时运行这么多请求，可以多建，比如为了异步地填充输入。
  - 回调里同样要线程安全、不做重活；完成后在回调里把下一份输入交给**同一个请求**，形成流水线。
  - 输入输出张量建议用 `get_tensor()`（设备友好的内存，GPU
    上可直接映射到主机）；输入已经在设备内存里（如视频解码的输出）时，用
    `set_tensor()` 零拷贝。

## 流（streams）：设备内部的并行

设备内部有一个请求队列，请求在里面排队。设备可以并行处理多个请求，这个并行的配置方式就叫**流**：

  - 每个流有自己的线程和中间缓冲区；有空闲的流就从队列里取走请求去执行。
  - 流是**真的并行执行**，不是同步地一起走（批处理才是同步地一起走），所以和[动态形状](0581_Tools_OV_InputShape.md)天然兼容，不同请求的形状可以不同。
  - 流会增加单个请求的延迟，占更多内存（每个流都有一份中间缓冲区），也会拉长模型编译时间。
  - 同一个模型要并行时，用多个流，而不是多次 `compile_model`：流之间共享权重，省内存。
  - CPU 的流数、线程数的详细行为属于底层实现细节，见官方的 low-level implementation 一节。

<!-- end list -->

``` python
compiled = core.compile_model(model, "CPU", {"NUM_STREAMS": 4})     # 手动，显式设置
compiled = core.compile_model(model, "CPU", {"NUM_STREAMS": "AUTO"})  # 比固定数更能适配硬件
print(compiled.get_property("OPTIMAL_NUMBER_OF_INFER_REQUESTS"))
```

选流数的经验：

  - 流数**不超过**应用同时能跑的请求数；够满足**平均**并行度就行，不用按峰值配。
  - 要让流一直保持忙碌：新到的输入立刻提交。
  - 低延迟场景保持 1 个流；`NUM_STREAMS > 1` 本质上是面向吞吐量的选项。

## 批处理（batching）

GPU 这类加速器喜欢大规模并行：一次对多个输入调用同一个内核，比同时跑多个内核更高效。

| 做法                        | 说明                                              |
| ------------------------- | ----------------------------------------------- |
| 应用侧自己攒批                   | 灵活，但要重新设计应用逻辑                                   |
| 自动批处理（Automatic Batching） | 应用仍然一个一个提交请求，由 OpenVINO 攒成批；对支持的设备，吞吐量性能提示会自动启用 |

表中：两种方式下最优批大小都和设备、模型、推理精度有关，要实测。

  - GPU 上请求数少（比如 2 到 4 个）时，只用流可能就够；请求数 4 个以上，批处理通常吞吐更好。
  - 批大小的估算：批大小 = 同时在跑的请求数 ÷ 各流一共能消化的请求数。例如 16 路摄像头、2 个 GPU 流（每流能处理 2
    个请求），每个请求的批大小是 $16/(2\\times 2)=4$。
  - **动态形状只用流，不要批处理**，因为流容忍各请求形状不同。
  - 一种稳妥的调优策略：先设一个延迟上限，再增大批大小或流数，直到达到延迟上限，或吞吐量不再增长。

## 性能提示：让运行时来选

手工搭配流、批、线程需要很强的经验，官方更推荐用高层的**性能提示（performance
hints）**：用一个配置项表达场景，设备自己决定细节，可移植、面向未来。

| 提示                      | 含义      | 内部做了什么                          |
| ----------------------- | ------- | ------------------------------- |
| `LATENCY`（运行时默认）        | 单次最快    | 选择较少的流，让一个请求用满资源                |
| `THROUGHPUT`            | 总吞吐最高   | 选择合适的流数；GPU 上选合适的批大小，并尽量启用自动批处理 |
| `CUMULATIVE_THROUGHPUT` | 多设备合计吞吐 | 配合 AUTO，把请求分给多个设备               |

``` python
compiled = core.compile_model(model, "GPU", {"PERFORMANCE_HINT": "THROUGHPUT", "PERFORMANCE_HINT_NUM_REQUESTS": 4})
```

其中：

  - `PERFORMANCE_HINT_NUM_REQUESTS` 是可选的应用提示，告诉运行时应用最多能并行多少个请求（比如处理 4
    路视频就写 4），GPU 据此限制批大小，CPU 据此限制流数。
  - 提示可以和单个底层参数组合：先用 `THROUGHPUT` 得到总体配置，再覆盖其中某一项，但会牺牲部分可移植性。
  - 用 `benchmark_app -hint latency` 与 `-hint throughput` 对比实测，调参前可以先用
    `-hint none -nstreams 1` 模拟没有提示的旧行为，见
    [benchmark\_app](0934_Tools_OV_BenchmarkApp.md)。
  - 吞吐量模式下，模型可能加载更慢、占内存更多；吞吐量和延迟的关系见
    [基准与对比方法](0935_Tools_OV_Benchmark.md)。

## 一个选择流程

1.  先写成异步 + 回调的结构（吞吐量场景必须，延迟场景也推荐）。
2.  编译时设置性能提示（`LATENCY` 或 `THROUGHPUT`），不手动设流数。
3.  查询 `OPTIMAL_NUMBER_OF_INFER_REQUESTS`，至少同时跑这么多个请求。
4.  用 `benchmark_app` 验证，必要时才手工调流数和批大小。
5.  多设备 / 自动选设备的场景看 [AUTO / HETERO /
    MULTI](0578_Tools_OV_OPs_PluginScheduling.md)；预处理放进模型可以进一步减少应用侧开销，见
    [OpenVINO 优化](0509_Tools_OV_Optimizations.md)。

## Reference

  - [General Optimizations（异步 API、get\_tensor
    习惯用法）](https://docs.openvino.ai/2026/openvino-workflow/running-inference/optimize-inference/general-optimizations.html)
  - [Optimizing for
    Throughput](https://docs.openvino.ai/2026/openvino-workflow/running-inference/optimize-inference/optimizing-throughput.html)
  - [Advanced Throughput Options: Streams and
    Batching](https://docs.openvino.ai/2026/openvino-workflow/running-inference/optimize-inference/optimizing-throughput/advanced_throughput_options.html)
  - [High-level Performance
    Hints](https://docs.openvino.ai/2026/openvino-workflow/running-inference/optimize-inference/high-level-performance-hints.html)
  - [Python API Advanced
    Inference](https://docs.openvino.ai/2026/openvino-workflow/running-inference/inference-request/python-api-advanced-inference.html)
