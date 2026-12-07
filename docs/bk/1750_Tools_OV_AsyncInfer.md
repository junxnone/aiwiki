-----

| Title     | Tools OV AsyncInfer                                    |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-07T14:46:59Z`                                 |
| Updated @ | `2026-12-07T15:01:58Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1750) |

-----

# OpenVINO 同步与异步推理

OpenVINO 提供同步（`infer`）与异步（`start_async` /
`AsyncInferQueue`）两种推理方式。选对方式能把设备利用率和吞吐提升数倍。总览见
[OpenVINO 总览](0185_Tools_OV.md)、[Inference
Engine](0180_Tools_OV_IE.md)，测试工具见
[benchmark\_app](0937_Tools_OV_BenchmarkApp.md)。

## 同步 vs 异步

| 方式                        | 行为                        | 适用              |
| ------------------------- | ------------------------- | --------------- |
| 同步 `infer`                | 调用阻塞直到结果返回；同一时刻设备上只有一个请求  | 延迟优先、单请求、逻辑简单   |
| 异步 `start_async` + `wait` | 提交后立即返回，推理在后台进行，可同时提交多个请求 | 吞吐优先、与预处理/后处理重叠 |

同步下的时间线：预处理 → 推理（设备忙，CPU 闲）→ 后处理（设备闲）。设备和 CPU 轮流等待，利用率低。

异步下流水线并行：

``` mermaid
gantt
    title 异步流水线（多个推理请求交错）
    dateFormat X
    axisFormat %s
    section CPU 预处理
    帧1 : 0, 2
    帧2 : 2, 4
    帧3 : 4, 6
    section 设备推理
    帧1 : 2, 6
    帧2 : 6, 10
    section CPU 后处理
    帧1 : 6, 8
    帧2 : 10, 12
```

图中：横轴为时间，三行分别是 CPU 预处理、设备推理、CPU 后处理。异步时，帧 2 的预处理与帧 1 的推理同时发生，帧 1 的后处理与帧
2 的推理同时发生，设备持续忙碌，吞吐提升。

## 吞吐与延迟的关系

如果单次推理延迟为 $L$，设备可并行处理 $N$ 个请求（流/ 流水线深度），理想吞吐：

$$ \\mathrm{FPS}\\approx\\frac{N}{L} $$

其中：

  - $L$：单个请求的端到端推理延迟；$N$：同时在飞（in-flight）的请求数
  - 实际会受设备算力上限限制，$N$ 增大到设备饱和后吞吐不再增加，而每个请求的延迟反而增加（排队）

所以，吞吐与延迟是权衡：延迟敏感任务 $N$ 取 1–2；离线或多路视频追求吞吐，$N$ 取到使设备饱和。

## 性能模式（Performance Hint）

OpenVINO 通过 `PERFORMANCE_HINT` 自动配置并行度（线程、流数、请求数）：

| Hint                    | 目标      | 行为                  |
| ----------------------- | ------- | ------------------- |
| `LATENCY`               | 单请求最短延迟 | 单个流，线程都用于一个请求       |
| `THROUGHPUT`            | 总吞吐     | 多个流并行，多个请求同时处理      |
| `CUMULATIVE_THROUGHPUT` | 多设备吞吐   | 同时使用多个设备（如 CPU+GPU） |

表中为三种提示。查询建议的请求数：`compiled_model.get_property("OPTIMAL_NUMBER_OF_INFER_REQUESTS")`。

## 代码示例

同步：

``` python
import openvino as ov
core = ov.Core()
compiled = core.compile_model("model.xml", "GPU")
result = compiled(input_tensor)[compiled.output(0)]      # 阻塞
```

异步队列（推荐，自动管理多个请求）：

``` python
core = ov.Core()
compiled = core.compile_model("model.xml", "GPU", {"PERFORMANCE_HINT": "THROUGHPUT"})
queue = ov.AsyncInferQueue(compiled)                      # jobs 数默认取最优值

results = {}
def on_done(request, frame_id):                            # 回调在推理完成后触发
    results[frame_id] = request.get_output_tensor(0).data.copy()
queue.set_callback(on_done)

for i, frame in enumerate(frames):
    queue.start_async({0: preprocess(frame)}, userdata=i)  # 立即返回，没有空闲请求时会等待
queue.wait_all()
```

手动管理请求（需要更细粒度控制）：

``` python
req = compiled.create_infer_request()
req.start_async({0: x}); req.wait()                       # 等待完成
```

## 最佳实践

1.  **输入输出缓冲区**：为每个在飞请求使用独立的输入/输出张量，避免同一张量被多个请求覆盖；回调中复制或尽快消费输出；
2.  **预处理/后处理与推理重叠**：让 CPU 线程做下一帧预处理（或把预处理融合进模型，见 [OpenVINO
    优化](0509_Tools_OV_Optimizations.md)）；
3.  **回调要轻量**：回调在 OpenVINO 的内部线程执行，重计算会阻塞推理流水；重活丢给工作线程池；
4.  **保持顺序**：异步完成顺序可能乱序，用 `userdata` 带帧号，输出端按帧号重排；
5.  **多路视频**：多个视频流共用一个 `AsyncInferQueue`，批量合帧也可以（见
    [视频流水线](1735_Media_Tools_DeepStream.md)）；
6.  **用 benchmark\_app 验证**：`benchmark_app -m model.xml -d GPU -hint
    throughput`（异步模式）与 `-api sync` 对比，找出最佳请求数与流数；
7.  **GPU 与 CPU 绑定**：在 GPU 推理时，CPU 空闲线程可处理其他任务；多设备推理见 `AUTO` / `MULTI`
    设备（`AUTO:GPU,CPU`），其中 `AUTO` 会先用 CPU 起步再切换 GPU，降低首帧延迟。

## 何时选同步

  - 逐帧交互、单请求延迟最重要（如检测到目标立即触发动作）；
  - 模型很小、预处理很重，异步收益有限；
  - 简单脚本、调试阶段。

一般规则：先同步跑通正确性，再切换异步提升吞吐，并用
[benchmark\_app](0937_Tools_OV_BenchmarkApp.md) 与真实流水线实测。

## Reference

  - [OpenVINO - Optimize
    Inference](https://docs.openvino.ai/2024/openvino-workflow/running-inference/optimize-inference.html)
  - [OpenVINO - Asynchronous
    Inference](https://docs.openvino.ai/2024/openvino-workflow/running-inference/integrate-openvino-with-your-application/inference-request.html)
