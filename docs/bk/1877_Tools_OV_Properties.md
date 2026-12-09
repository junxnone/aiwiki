-----

| Title     | Tools OV Properties                                    |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T10:46:18Z`                                 |
| Updated @ | `2026-12-09T10:46:18Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1877) |

-----

# 属性查询与设置

属性（Property）是 OpenVINO 配置与查询运行时行为的统一接口，可作用于 Core、设备、编译模型三个层面。

## 常用操作

``` python
import openvino as ov
import openvino.properties as props
import openvino.properties.hint as hints

core = ov.Core()
print(core.get_property("CPU", props.device.full_name))      # 设备名称
print(core.get_property("CPU", props.supported_properties))   # 支持的属性

compiled = core.compile_model("model.xml", "CPU", {
    hints.performance_mode: hints.PerformanceMode.LATENCY,
    props.cache_dir: "./cache",
})
print(compiled.get_property(props.optimal_number_of_infer_requests))
```

其中：

  - 编译时的配置字典决定模型层面的行为。
  - `supported_properties` 列出当前设备可用的所有属性，是最可靠的查询入口。
  - 属性名既可用字符串（如 `"PERFORMANCE_HINT"`），也可用 `openvino.properties` 下的对象。

## 常见属性

| 属性                                 | 作用                                             |
| ---------------------------------- | ---------------------------------------------- |
| `PERFORMANCE_HINT`                 | 延迟或吞吐的高层目标                                     |
| `INFERENCE_PRECISION_HINT`         | 推理精度，见 [精度提示](1883_Tools_OV_PrecisionHint.md)  |
| `CACHE_DIR`                        | 模型缓存目录，见 [模型缓存](0943_Tools_OV_ModelCache.md)   |
| `NUM_STREAMS`                      | 并行流数量，见 [异步推理与多流](0941_Tools_OV_AsyncInfer.md) |
| `OPTIMAL_NUMBER_OF_INFER_REQUESTS` | 建议创建的请求数（只读）                                   |

表中是最常用的属性，有的只读，有的只能在编译时设置。

## Reference

  - [Query Device
    Properties](https://docs.openvino.ai/2025/openvino-workflow/running-inference/inference-devices-and-modes/query-device-properties.html)
