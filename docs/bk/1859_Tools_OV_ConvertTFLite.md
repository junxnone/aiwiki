-----

| Title     | Tools OV ConvertTFLite                                 |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T10:43:31Z`                                 |
| Updated @ | `2026-12-09T10:43:31Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1859) |

-----

# TFLite 转换

OpenVINO 的 TFLite 前端可以直接读取 `.tflite` 文件，方便把手机端模型搬到 Intel 平台。

## 用法

``` python
import openvino as ov
ov_model = ov.convert_model("model.tflite")
ov.save_model(ov_model, "model.xml")
```

也可直接 `core.compile_model("model.tflite", "CPU")`。

## 注意

  - 量化的 TFLite（INT8）会被转换成带 FakeQuantize 或量化算子的图，推理精度由 OpenVINO
    的低精度路径决定，参见 [INT8
    Model](0182_Tools_OV_INT8Model.md)。
  - 部分 TFLite 专有算子（如自定义算子、委托相关算子）不被支持。
  - 布局是 NHWC，与 PyTorch 的 NCHW 不同，使用 Layout 声明避免混淆，见 [Layout
    API](1866_Tools_OV_LayoutAPI.md)。

## 与 TensorFlow 转换的关系

训练阶段的 SavedModel 更适合转换；`.tflite` 已经经过端侧优化，转换后的图可能丢失部分上层语义，优先保留原始 TF 模型，见
[TensorFlow 转换](1858_Tools_OV_ConvertTF.md)。

## Reference

  - [Convert TensorFlow
    Lite](https://docs.openvino.ai/2025/openvino-workflow/model-preparation/convert-model-tensorflow-lite.html)
