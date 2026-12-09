-----

| Title     | Tools OV ConvertTF                                     |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T10:43:29Z`                                 |
| Updated @ | `2026-12-09T10:43:29Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1858) |

-----

# TensorFlow 转换

OpenVINO 支持 TensorFlow 2 的 SavedModel、Keras 模型对象与冻结图（`.pb`）。

## 用法

``` python
import openvino as ov

# SavedModel 目录
ov_model = ov.convert_model("saved_model_dir")

# 内存里的 tf.keras 模型
ov_model = ov.convert_model(keras_model)

ov.save_model(ov_model, "model.xml")
```

其中：

  - 传目录路径即按 SavedModel 处理；传 `.pb` 文件按冻结图处理。
  - 动态批大小保持 `None` 即可，运行时再 `reshape`。

## 常见问题

| 现象                       | 处理                                   |
| ------------------------ | ------------------------------------ |
| 不支持 TF1 的 checkpoint     | 先导出为 SavedModel 或冻结图                 |
| 算子缺失                     | 升级 OpenVINO，或在 TF 里改写为等价算子           |
| 使用了 `tf.function` 的复杂控制流 | 尽量用 TF 内置的 `tf.cond`、`tf.while_loop` |

表中是高频问题，报错总览见 [转换常见报错](1853_Tools_OV_ConvertErrors.md)。

## 与 TFLite 的关系

移动端模型常是 `.tflite`，OpenVINO 也能读取，见 [TFLite
转换](1859_Tools_OV_ConvertTFLite.md)。

## Reference

  - [Convert TensorFlow
    Model](https://docs.openvino.ai/2025/openvino-workflow/model-preparation/convert-model-tensorflow.html)
