-----

| Title     | Tools OV SampleThroughput                              |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T11:04:41Z`                                 |
| Updated @ | `2026-12-09T11:04:41Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/2014) |

-----

# 吞吐量基准示例

OpenVINO 提供示例程序测量吞吐量：以多个并发推理请求持续运行，输出每秒处理的样本数。完整、可配置的工具是
`benchmark_app`，简化版本见示例目录（如 `throughput_benchmark`）。

## 做什么

``` mermaid
flowchart LR
    A[编译模型 吞吐提示] --> B[创建多个请求]
    B --> C[循环异步推理]
    C --> D[统计固定时间内的完成数]
    D --> E[输出 FPS]
```

图说明：固定运行时间，统计完成的推理次数，换算为每秒吞吐。

## 计算

$$\\mathrm{FPS} = \\frac{N\_{\\mathrm{done}}}{T}$$

其中 $N\_{\\mathrm{done}}$ 是时间窗口 $T$（秒）内完成的推理次数；若每次推理处理 $B$ 个样本，则样本吞吐为 $B
\\times \\mathrm{FPS}$。

## 示例代码

``` python
import time, openvino as ov

compiled = core.compile_model("model.xml", "CPU", {"PERFORMANCE_HINT": "THROUGHPUT"})
queue = ov.AsyncInferQueue(compiled)
queue.set_callback(lambda req, _: None)

for _ in range(20):                 # 预热
    queue.start_async({0: x})
queue.wait_all()

n, t0 = 0, time.perf_counter()
while time.perf_counter() - t0 < 10:
    queue.start_async({0: x}); n += 1
queue.wait_all()
print("FPS:", n / (time.perf_counter() - t0))
```

其中：预热消除首次编译与缓存的影响；测量窗口结束后等待所有请求完成再计时。

## 使用建议

  - 正式测试用
    [benchmark\_app](0937_Tools_OV_BenchmarkApp.md)，它提供延迟分布、设备选项与逐层计数。
  - 比较方法与注意事项见 [基准与对比方法](0938_Tools_OV_Benchmark.md)。
  - 想把吞吐推高，见 [吞吐量优化](1919_Tools_OV_ThroughputOpt.md)。

## Reference

  - [Benchmark
    Tool](https://docs.openvino.ai/2025/get-started/learn-openvino/openvino-samples/benchmark-tool.html)
