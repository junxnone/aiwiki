-----

| Title     | Tools OV ConvertKeras                                  |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T10:43:37Z`                                 |
| Updated @ | `2026-12-09T10:43:37Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1862) |

-----

# Keras 转换

Keras（tf.keras 或 Keras 3）模型可以直接传给 `ov.convert_model`。

## 用法

``` python
import openvino as ov
ov_model = ov.convert_model(keras_model)
ov.save_model(ov_model, "model.xml")
```

其中：

  - `tf.keras` 模型走 TensorFlow 前端，细节同 [TensorFlow
    转换](1858_Tools_OV_ConvertTF.md)。
  - Keras 3 支持多后端（TF、JAX、PyTorch），OpenVINO 也可作为推理后端；转换时按实际后端对应的框架处理。

## 提示

  - 输入形状以 `model.input_shape` 为准，批维度保持动态。
  - 自定义层要保证可被追踪为标准算子，否则转换失败。
  - 保存为 `.keras` 或 SavedModel 后再转换，比传内存对象更利于复现。
  - 精度验证见 [数值校验](1854_Tools_OV_ConvertValidate.md)。

## Reference

  - [Convert TensorFlow
    Model](https://docs.openvino.ai/2025/openvino-workflow/model-preparation/convert-model-tensorflow.html)
