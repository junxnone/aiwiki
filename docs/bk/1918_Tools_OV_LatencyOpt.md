-----

| Title     | Tools OV LatencyOpt                                    |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T10:53:58Z`                                 |
| Updated @ | `2026-12-09T10:53:58Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1918) |

-----

# 延迟优化

延迟指单个请求从提交到返回的时间。交互式应用（对话、实时检测）关注延迟，调优的原则是：先测量，再逐项排除。

## 起点

``` python
compiled = core.compile_model("model.xml", "CPU",
    {"PERFORMANCE_HINT": "LATENCY", "CACHE_DIR": "./cache"})
```

其中：`LATENCY` 提示让设备优先降低单请求时间，例如 CPU 上使用较少的流、更多线程并行同一请求。

## 检查清单

| 方向   | 做法                                                                                      |
| ---- | --------------------------------------------------------------------------------------- |
| 精度   | 用 FP16 或 INT8，见 [精度提示](1883_Tools_OV_PrecisionHint.md)、[量化](0182_Tools_OV_INT8Model.md) |
| 形状   | 静态形状通常更快，见 [静态 Shape vs 动态 Shape](0581_Tools_OV_InputShape.md)                          |
| 预处理  | 放进模型，见 [预处理 API 详解](1886_Tools_OV_PrePostAPI.md)                                        |
| 拷贝   | 零拷贝张量，见 [Tensor 与零拷贝](1875_Tools_OV_TensorZeroCopy.md)                                  |
| 首次推理 | 开缓存，见 [首次推理延迟](1920_Tools_OV_FirstInferLatency.md)                                      |
| 设备   | 选对设备，见 [CPU 设备详解](1879_Tools_OV_CPUDevice.md) 等                                         |

表按“收益大且容易”的顺序排列。

## 测量

用 `benchmark_app -hint latency` 得到稳态延迟，见
[benchmark\_app](0937_Tools_OV_BenchmarkApp.md)。关注中位数与尾部（P95、P99），不要只看平均值，方法见
[基准与对比方法](0938_Tools_OV_Benchmark.md)。

## 注意

  - 同步推理中，提交和等待在同一线程，不要在 `infer` 外加不必要的拷贝。
  - 吞吐与延迟相互牵制，见 [吞吐量优化](1919_Tools_OV_ThroughputOpt.md)。

## Reference

  - [Optimize for
    Latency](https://docs.openvino.ai/2025/openvino-workflow/running-inference/optimize-inference/optimizing-latency.html)
