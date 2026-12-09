-----

| Title     | Tools OV PruneOutputs                                  |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T10:43:43Z`                                 |
| Updated @ | `2026-12-09T10:43:43Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1865) |

-----

# 转换时裁剪输出

只需要模型的一部分输出，或只截取中间一段子图时，可以在转换阶段指定输入输出节点，把无关分支裁掉，减少模型体积和计算量。

## 用法

``` python
import openvino as ov

ov_model = ov.convert_model("model.onnx", input=["images"], output=["feat_8"])
```

命令行等价：

``` bash
ovc model.onnx --input images --output feat_8
```

其中：

  - `input` 指定新的输入节点名，之前的部分被丢弃。
  - `output` 指定需要的输出节点名，之后的部分被丢弃。
  - 名字以原模型的张量名为准，可用 Netron 查看。

## 典型场景

  - 只要骨干网络的特征，不要检测头。
  - 把后处理（NMS 等）留在代码里，模型只输出原始张量。
  - 调试时截断到某层，定位精度问题，见 [数值校验](1854_Tools_OV_ConvertValidate.md)。

## 转换之后裁剪

已有 `ov.Model` 时，可以用 `ov_model.outputs` 配合新建 `ov.Model(...)` 取子图，或在 IR
层面处理。参见 [ovc 与 convert\_model](0940_Tools_OV_OVC.md)。

## Reference

  - [Setting Input Shapes / ovc
    参数](https://docs.openvino.ai/2025/openvino-workflow/model-preparation/convert-model-to-ir.html)
