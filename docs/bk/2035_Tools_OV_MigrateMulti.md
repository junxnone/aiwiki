-----

| Title     | Tools OV MigrateMulti                                  |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T11:08:21Z`                                 |
| Updated @ | `2026-12-09T11:08:21Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/2035) |

-----

# 从 MULTI 迁移到 AUTO

`MULTI` 设备把请求分发到多个设备以提升吞吐。新版本推荐使用 `AUTO` 配合性能提示，用统一的方式达到同样目的，MULTI
的使用逐渐被弃用。调度背景见 [AUTO / HETERO /
MULTI](0578_Tools_OV_OPs_PluginScheduling.md)。

## 对照

| 旧写法             | 新写法                                            |
| --------------- | ---------------------------------------------- |
| `MULTI:GPU,CPU` | `AUTO:GPU,CPU` 加 `PERFORMANCE_HINT=THROUGHPUT` |
| 手动设置各设备请求数      | 由提示与 `OPTIMAL_NUMBER_OF_INFER_REQUESTS` 决定     |
| 固定在列表里的设备       | AUTO 可在候选设备间选择与切换                              |

表说明：AUTO 的吞吐模式可以同时使用多个设备。

## 示例

旧：

``` python
compiled = core.compile_model("model.xml", "MULTI:GPU,CPU")
```

新：

``` python
compiled = core.compile_model("model.xml", "AUTO:GPU,CPU",
                              {"PERFORMANCE_HINT": "THROUGHPUT"})
```

其中：吞吐提示使 AUTO 在可用设备上并行；若要“只用最佳设备”，提示改为 `LATENCY`。具体行为（如
`CUMULATIVE_THROUGHPUT`）以所用版本文档为准。

## 额外好处

| 能力     | 说明                                                                        |
| ------ | ------------------------------------------------------------------------- |
| 启动加速   | AUTO 先用 CPU 响应，GPU 编译完成后切换，见 [首次推理延迟](1920_Tools_OV_FirstInferLatency.md) |
| 设备失败回退 | 候选设备不可用时自动选择其他设备                                                          |
| 优先级    | 通过设备优先级属性控制顺序                                                             |

## 验证

迁移后用 [benchmark\_app](0937_Tools_OV_BenchmarkApp.md)
比较吞吐，确认两者结果相近或更好；多设备并行说明见 [多 GPU
使用](1884_Tools_OV_MultiGPU.md) 与
[吞吐量优化](1919_Tools_OV_ThroughputOpt.md)。

## Reference

  - [Automatic Device
    Selection](https://docs.openvino.ai/2025/openvino-workflow/running-inference/inference-devices-and-modes/auto-device-selection.html)
