-----

| Title     | Tools OV MigrateMO                                     |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T11:08:17Z`                                 |
| Updated @ | `2026-12-09T11:08:17Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/2033) |

-----

# 从 mo 迁移到 ovc

Model Optimizer（`mo`）已被 `ovc` 与 `ov.convert_model`
取代。命令与参数发生变化，部分选项被移除。转换入口见
[ovc 与 convert\_model](0940_Tools_OV_OVC.md)。

## 命令对照

| mo                                         | ovc                                     |
| ------------------------------------------ | --------------------------------------- |
| `mo --input_model m.onnx --output_dir out` | `ovc m.onnx --output_model out/m.xml`   |
| `--input_shape [1,3,224,224]`              | `--input [1,3,224,224]`（形状放进 `--input`） |
| `--data_type FP16`                         | `--compress_to_fp16=True`（默认开启）         |
| `--mean_values`、`--scale_values`           | 不再提供，用预处理 API 完成                        |
| `--reverse_input_channels`                 | 不再提供，用预处理 API 完成                        |
| `--output node`                            | `--output node`                         |

表说明：mo 的“把预处理烤进模型”的选项被移出转换器，统一由 `PrePostProcessor` 负责。

## 预处理迁移

旧：

``` bash
mo --input_model m.onnx --mean_values [123.7,116.3,103.5] --scale_values [58.4,57.1,57.4] --reverse_input_channels
```

新：

``` python
ppp = PrePostProcessor(model)
ppp.input().preprocess().convert_color(ColorFormat.RGB).mean([123.7,116.3,103.5]).scale([58.4,57.1,57.4])
model = ppp.build()
```

其中：预处理显式写在代码里，更透明，也能在不同模型间复用，见 [预处理 API
详解](1886_Tools_OV_PrePostAPI.md)。

## Python API

``` python
# 旧
from openvino.tools.mo import convert_model
# 新
import openvino as ov
ov_model = ov.convert_model("m.onnx")
```

## 其他变化

  - `ovc` 对 PyTorch 提供原生支持，不再需要先导出 ONNX，见 [PyTorch
    转换详解](1856_Tools_OV_ConvertPyTorch.md)。
  - 默认把权重存为 FP16，见 [权重共享与序列化](1870_Tools_OV_Serialization.md)。
  - 旧 `mo` 文章见 [Model Optimizer](0181_Tools_OV_MO.md)。

## Reference

  - [Legacy Conversion
    API](https://docs.openvino.ai/archive/2024.6/openvino-workflow/model-preparation/legacy-conversion-api.html)
