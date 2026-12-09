-----

| Title     | Tools OV DeployOCR                                     |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T11:06:30Z`                                 |
| Updated @ | `2026-12-09T11:06:30Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/2018) |

-----

# OCR 部署

OCR 把图片中的文字识别出来，通常由检测、（方向分类）、识别三个模型串联，例如 PaddleOCR。

## 流程

``` mermaid
flowchart LR
    A[图像] --> B[文本检测]
    B --> C[裁剪文本行]
    C --> D[方向分类 可选]
    D --> E[文本识别]
    E --> F[文字与位置]
```

图说明：检测给出文本框，裁剪后逐行识别，最后合并结果。

## 模型转换

PaddleOCR 的模型是 Paddle 推理格式，可以直接转换，见 [PaddlePaddle
转换](1860_Tools_OV_ConvertPaddle.md)：

``` python
import openvino as ov
det = ov.convert_model("ch_PP-OCRv4_det_infer/inference.pdmodel")
rec = ov.convert_model("ch_PP-OCRv4_rec_infer/inference.pdmodel")
ov.save_model(det, "det.xml"); ov.save_model(rec, "rec.xml")
```

其中：检测与识别分别转换保存；各模型的输入形状不同，识别模型输入宽度可变。

## 要点

| 环节     | 注意                                                                          |
| ------ | --------------------------------------------------------------------------- |
| 检测     | 输入尺寸为 32 的倍数；输出概率图，需后处理（二值化、轮廓、膨胀）得到文本框                                     |
| 识别     | 文本行高度固定、宽度变化，用动态宽度或分桶，见 [静态 Shape vs 动态 Shape](0581_Tools_OV_InputShape.md) |
| CTC 解码 | 识别输出经 CTC 去重去空白得到文字                                                         |
| 字典     | 字符集文件必须与模型配套                                                                |

表说明：前后处理占了大部分代码量，模型本身只是中间一步。

## 性能

  - 识别模型调用次数多（每行一次），用批处理或异步，见 [异步推理与多流](0941_Tools_OV_AsyncInfer.md)。
  - 对宽度分桶，把相近宽度的文本行合成批。
  - 量化可显著提速，见 [量化精度评估](1901_Tools_OV_QuantEval.md)。

## Reference

  - [PaddleOCR](https://github.com/PaddlePaddle/PaddleOCR)
