-----

| Title     | Tools OV ConvertPaddle                                 |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T10:43:33Z`                                 |
| Updated @ | `2026-12-09T10:43:33Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1860) |

-----

# PaddlePaddle 转换

OpenVINO 支持飞桨（PaddlePaddle）的推理模型格式，常用于 PaddleOCR、PaddleDetection 等产出模型。

## 用法

``` python
import openvino as ov
ov_model = ov.convert_model("inference.pdmodel")
ov.save_model(ov_model, "model.xml")
```

其中：

  - 需要 `.pdmodel` 与 `.pdiparams` 成对存在，且位于同一目录。
  - 也可以直接 `core.read_model("inference.pdmodel")`。

## 注意

  - 训练态的 checkpoint 不能直接转换，先用 Paddle 的导出工具得到推理模型。
  - 动态形状通过 `input` 参数或 `reshape` 指定，见 [静态 Shape vs 动态
    Shape](0581_Tools_OV_InputShape.md)。
  - 如果直接转换失败，可先用 `paddle2onnx` 转 ONNX，再走 [ONNX
    转换](1857_Tools_OV_ConvertONNX.md)。
  - OCR 类模型含多个子模型（检测、方向分类、识别），需要分别转换。

## Reference

  - [Convert PaddlePaddle
    Model](https://docs.openvino.ai/2025/openvino-workflow/model-preparation/convert-model-paddle.html)
