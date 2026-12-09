-----

| Title     | Tools OV ConvertPyTorch                                |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T10:43:25Z`                                 |
| Updated @ | `2026-12-09T10:43:25Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1856) |

-----

# PyTorch 转换详解

PyTorch 是 OpenVINO 最常见的模型来源。`ov.convert_model(model, example_input=...)`
直接转换内存里的 `nn.Module`，内部基于 TorchScript 或 `torch.export` 捕获计算图。

## 基本用法

``` python
import torch, openvino as ov

model = MyNet().eval()
ov_model = ov.convert_model(model, example_input=torch.zeros(1, 3, 224, 224))
ov.save_model(ov_model, "mynet.xml")
```

其中：

  - `example_input`：用于追踪的示例输入，决定形状与类型。
  - 多输入时传元组或字典。
  - 动态维度用 `input=[(1, 3, -1, -1)]` 或 `ov.PartialShape` 声明。

## 三种图捕获方式

| 方式                | 说明                        | 对应文章                                             |
| ----------------- | ------------------------- | ------------------------------------------------ |
| TorchScript trace | 按示例输入追踪，遇到数据相关的控制流会固化     | [TorchScript](0490_Tools_Pytorch_TorchScript.md) |
| `torch.export`    | 新一代导出，保留更完整的图             | [torch.export](0600_Tools_Pytorch_Export.md)     |
| 经 ONNX 中转         | 先 `torch.onnx.export` 再转换 | [ONNX 转换](1857_Tools_OV_ConvertONNX.md)          |

表说明各自适用场景：优先直接转换，不行再中转。

## 常见问题

  - 一定要 `eval()` 并关闭梯度。
  - 控制流被固化：输入变化后结果错误，应改成张量运算或用 `torch.export`。
  - 自定义 CUDA 算子无法转换，需要替换或写扩展，见 [自定义算子](0948_Tools_OV_CustomOp.md)。

## Reference

  - [Convert PyTorch
    Model](https://docs.openvino.ai/2025/openvino-workflow/model-preparation/convert-model-pytorch.html)
