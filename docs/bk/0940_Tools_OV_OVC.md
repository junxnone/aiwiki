-----

| Title     | Tools OV OVC                                          |
| --------- | ----------------------------------------------------- |
| Created @ | `2026-12-02T10:45:46Z`                                |
| Updated @ | `2026-12-02T10:47:03Z`                                |
| Labels    | \`\`                                                  |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/940) |

-----

# ovc 与 convert\_model

`ovc`（OpenVINO Converter）和 Python 函数 `openvino.convert_model()`
是现在把各框架模型转成 OpenVINO 模型的入口，2023.1 引入，取代了已在 2025.0
彻底移除的 Model Optimizer（`mo`）。两者共用同一套转换能力：`convert_model()` 在
Python 里得到内存中的 `ov.Model`，再用 `ov.save_model()` 存成 IR；`ovc`
是命令行一步到位。转换发生什么优化、和编译阶段的区别，见 [Model
Optimizer（综述）](0181_Tools_OV_MO.md)。

## 选哪个入口

| 模型来源            | `ov.convert_model()` | `ovc` 命令行 | 说明                                                                                                      |
| --------------- | -------------------- | --------- | ------------------------------------------------------------------------------------------------------- |
| PyTorch         | 支持                   | **不支持**   | 传入 `torch.nn.Module`、`torch.jit.ScriptModule`、`torch.jit.ScriptFunction`、`torch.export.ExportedProgram` |
| TensorFlow      | 支持                   | 支持        | SavedModel 目录、`.pb`、`.pbtxt`、`.meta`，或 `tf.keras.Model`、`tf.function` 等对象                               |
| TensorFlow Lite | 支持                   | 支持        | `.tflite` 文件                                                                                            |
| ONNX            | 支持                   | 支持        | `.onnx` 文件                                                                                              |
| PaddlePaddle    | 支持                   | 支持        | 模型文件或对象                                                                                                 |
| JAX / Flax      | 支持（实验性）              | 不支持       | 需要 `example_input`                                                                                      |

表中：PyTorch 和 JAX/Flax 的模型是 Python 对象，只能走 Python
API；文件形式的模型两种方式都行。ONNX、TFLite
等文件也可以不转换，直接 `core.read_model()` 或
`compile_model()` 读取，需要改形状、选输出、加预处理时才需要转换。

## 最小用法

``` bash
ovc model.onnx                      # 在当前目录生成 model.xml 和 model.bin
ovc model.onnx --output_model out/  # 输出到 out/ 目录，文件名沿用原名
ovc --version                       # 查看版本
ovc -h                              # 查看全部参数
```

``` python
import openvino as ov

ov_model = ov.convert_model("model.onnx")      # 也可以传 Python 模型对象
ov.save_model(ov_model, "model.xml")           # output_model 必须以 .xml 结尾；同名 .bin 自动生成
```

PyTorch 例子（`example_input` 让转换更可靠）：

``` python
import torch
import torchvision
import openvino as ov

model = torchvision.models.resnet50(weights="DEFAULT").eval()
ov_model = ov.convert_model(model, example_input=torch.rand(1, 3, 224, 224))
ov.save_model(ov_model, "resnet50.xml")
```

## 常用参数

| 参数                 | 适用                       | 作用                                                              |
| ------------------ | ------------------------ | --------------------------------------------------------------- |
| `example_input`    | 仅 Python `convert_model` | 用示例输入对模型做跟踪，得到计算图；PyTorch 和 Flax 基本都需要，部分 TensorFlow 模型也需要      |
| `input`            | 两者                       | 设置或覆盖输入形状，可设静态、动态或带边界的维度                                        |
| `output`           | 两者                       | 只保留需要的输出，去掉部署时用不到的分支，模型更小、推理更快                                  |
| `compress_to_fp16` | `ovc`、`save_model`       | 把权重压成 FP16 存盘，**默认开启**，体积最多减半，多数情况下不损失精度；对精度敏感时设为 `False`       |
| `extension`        | 两者                       | 加载扩展来转换含 OpenVINO 不支持算子的模型，见 [自定义算子](0948_Tools_OV_CustomOp.md) |
| `share_weights`    | 仅 `convert_model`        | 默认 `True`，与原模型共用权重内存；开启时原模型对象不能被释放或修改，不想受此约束设为 `False`          |
| `output_model`     | `ovc`、`save_model`       | 输出的 `.xml` 路径；`ovc` 还可以给目录；`save_model` 里是必填项                   |
| `verbose`          | 两者                       | 打印更多诊断信息，排错或提 issue 时用                                          |

表中：`share_weights` 对不同格式的实际效果不一样，只是给转换器的提示；`ovc`
没有这个选项，永远共享权重以节省转换时间和内存。

## 输入形状：静态、动态、带边界

``` bash
ovc MobileNet.pb --input [2,300,300,3]                         # 静态
ovc ocr.onnx --input data[3,150,200,1],seq_len[3]              # 多输入，按名字指定
ovc ocr.onnx --input "data[?,150,200,1],seq_len[?]"            # batch 维度动态，? 或 -1 表示动态
```

``` python
import openvino as ov

ov_model = ov.convert_model("MobileNet.pb", input=[2, 300, 300, 3])
ov_model = ov.convert_model("ocr.onnx", input=[("data", [-1, 150, 200, 1]), ("seq_len", [-1])])
ov_model = ov.convert_model("ocr.onnx", input=[("data", [ov.Dimension(1, 3), 150, 200, 1]), ("seq_len", [-1])])  # batch 范围 1..3
```

其中：

  - 输入形状**不会变**时，建议在转换阶段就设成静态形状：官方说明在模型准备阶段而不是运行时做，对性能和内存都有好处。
  - 动态维度写成 `-1`、`?`（命令行里还可以写 `1..3` 这样的边界，Python 里用
    `ov.Dimension(1, 3)`）；**给动态维度加上界**可以减少运行时内存。
  - 有些硬件对未定义维度的支持有限，这时用 `input` 参数或运行时的 `reshape` 把维度固定下来，见 [静态 Shape vs
    动态 Shape](0581_Tools_OV_InputShape.md)。
  - PyTorch 模型是按位置传参的可调用对象，通常不用写输入名；从文件转换的模型，输入名更方便。

## 转换之后

``` python
core = ov.Core()
compiled = core.compile_model(ov_model, "CPU")      # 直接编译内存里的 ov.Model，不必先存盘
```

  - **预处理**：想把缩放、归一化、颜色转换放进模型，在 `ov_model` 上用 `PrePostProcessor`，再
    `save_model`，见 [OpenVINO 优化](0509_Tools_OV_Optimizations.md)。
  - **量化和权重压缩**：FP16 压缩只是存盘格式；INT8 / INT4 要用 NNCF，见
    [NNCF](0451_Tools_OV_NNCF.md)、[训练后量化](0561_Tools_OV_NNCF_PTQ.md)、[权重压缩](0560_Tools_OV_NNCF_WC.md)。
  - **检查结果**：`ov_model.inputs`、`ov_model.outputs` 看输入输出名和形状；用同一份输入对比原框架和
    OpenVINO 的输出，确认转换前后数值一致。
  - **HuggingFace 上的大模型**：更推荐用 Optimum Intel 的 `optimum-cli export
    openvino` 导出，它会同时处理 tokenizer 和压缩，见 [OpenVINO
    GenAI](0946_Tools_OV_GenAI.md)。

## 从旧 Model Optimizer 迁移

| 旧（`mo`）                                                     | 现在                                                |
| ----------------------------------------------------------- | ------------------------------------------------- |
| `mo --input_model m.onnx`                                   | `ovc m.onnx`                                      |
| `from openvino.tools.mo import convert_model`               | `import openvino as ov; ov.convert_model(...)`    |
| `--input_shape [1,3,224,224]`                               | `--input [1,3,224,224]`（Python：`input=`）          |
| `--data_type FP16`                                          | 默认就是 FP16 权重；不要 FP16 时 `--compress_to_fp16=False` |
| `--mean_values`、`--scale_values`、`--reverse_input_channels` | 用 `PrePostProcessor` 写进模型                         |
| `--transformations_config` 等                                | 用 [自定义算子](0948_Tools_OV_CustomOp.md) 里的前端扩展       |

表中：旧的大量选项没有一一对应，预处理类选项交给 `PrePostProcessor`，裁剪类（model cut）用 `input` /
`output` 参数；如果旧流程依赖某个已被移除的选项，要重新设计这一步。

## 常见问题

  - **PyTorch 转换失败或形状不对**：补上 `example_input`；模型里有依赖输入值的控制流时，试试
    `torch.export` 得到 `ExportedProgram` 再转换，参见
    [torch.export](0600_Tools_Pytorch_Export.md) 和
    [TorchScript](0490_Tools_Pytorch_TorchScript.md)。
  - **提示不支持某个算子**：先确认模型和 OpenVINO 版本；确实不支持时写扩展，见
    [自定义算子](0948_Tools_OV_CustomOp.md)。
  - **转换后的模型精度下降**：用 `compress_to_fp16=False` 重新保存，看是不是 FP16 压缩造成的。
  - **转换完原文件被删了 / 报内存错误**：`share_weights=True` 时 IR
    与原模型共用内存，原模型对象不能提前释放。

## Reference

  - [Convert to OpenVINO
    IR](https://docs.openvino.ai/2026/openvino-workflow/model-preparation/convert-model-to-ir.html)
  - [Conversion
    Parameters](https://docs.openvino.ai/2026/openvino-workflow/model-preparation/conversion-parameters.html)
  - [Setting Input
    Shapes](https://docs.openvino.ai/2026/openvino-workflow/model-preparation/setting-input-shapes.html)
  - [Converting a PyTorch
    Model](https://docs.openvino.ai/2026/openvino-workflow/model-preparation/convert-model-pytorch.html)
  - [Model
    Preparation](https://docs.openvino.ai/2026/openvino-workflow/model-preparation.html)
