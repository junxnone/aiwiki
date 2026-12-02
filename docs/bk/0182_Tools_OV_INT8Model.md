-----

| Title     | Tools OV INT8Model                                    |
| --------- | ----------------------------------------------------- |
| Created @ | `2020-03-18T08:44:15Z`                                |
| Updated @ | `2026-12-02T10:47:51Z`                                |
| Labels    | \`\`                                                  |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/182) |

-----

# OpenVINO INT8 Model

INT8 模型是把权重和激活从 32 位浮点换成 8 位整数的模型：体积约为 FP32 的 $1/4$，并能用硬件的 INT8
指令加速，所以「增加性能、减少模型大小」。现在在 OpenVINO 里得到 INT8 模型的标准做法是
**NNCF**（Neural Network Compression Framework）；早期的 POT（Post-training
Optimization Tool）已在 2024.0 停止支持，见 [POT](0177_Tools_OV_POT.md)。本文讲 INT8
模型是什么、怎么得到、在 OpenVINO 里怎么执行、怎么验证。

## INT8 量化做了什么

INT8 量化把浮点值映射成 8 位整数：

$$ q=\\mathrm{clip}\\big(\\mathrm{round}(x/s)+z,\\ q\_{min},\\
q\_{max}\\big),\\qquad \\hat{x}=s,(q-z) $$

其中：

  - $x$：浮点值；$q$：量化后的整数，INT8 时取值范围是 $\[-128,127\]$（有符号）或 $\[0,255\]$（无符号）
  - $s$：scale（缩放系数），决定整数网格的刻度粗细；$z$：zero point（零点），对称量化时 $z=0$
  - $\\hat{x}$：反量化得到的近似值，和 $x$ 的差就是量化误差，来自取整和截断
  - 量化误差不可逆，所以 INT8 模型的精度通常略低于 FP32，需要校准数据来估计 $s$ 和 $z$

量化的详细原理见 [量化](0312_MO_Quantization.md)，NNCF 的算法分类见
[NNCF](0451_Tools_OV_NNCF.md)。

## 怎么得到 INT8 模型

| 方法          | 入口                                      | 数据需求                    | 精度                     | 适合           |
| ----------- | --------------------------------------- | ----------------------- | ---------------------- | ------------ |
| 训练后量化（默认流程） | `nncf.quantize()`                       | 少量**未标注**的校准数据          | 不可控，量化后要自己测            | 第一次尝试，多数 CNN |
| 带精度控制的量化    | `nncf.quantize_with_accuracy_control()` | 校准数据 + **带标签的验证集**和精度指标 | 可控：精度下降超过阈值时，把敏感层回退为浮点 | 对精度有硬指标      |
| 量化感知训练（QAT） | `nncf.quantize()` 后正常微调                 | 训练数据，要训练                | 最好                     | 训练后量化掉点太多时   |
| 仅权重压缩       | `nncf.compress_weights()`               | 无需（数据无关）                | 通常最好                   | LLM，瓶颈在访存    |

表中：先用第一行；精度不达标再用第二行；还不行才考虑
QAT。对应的详细文章：[训练后量化](0561_Tools_OV_NNCF_PTQ.md)、[训练时优化](0562_Tools_OV_NNCF_TTOP.md)、[权重压缩](0560_Tools_OV_NNCF_WC.md)。

``` python
import nncf
import openvino as ov

model = ov.Core().read_model("model_fp32.xml")
calibration = nncf.Dataset(data_loader, lambda item: item[0])     # 只取输入，不需要标签
quantized = nncf.quantize(model, calibration)                     # 默认就是 INT8 训练后量化
ov.save_model(quantized, "model_int8.xml")
```

其中：

  - `nncf.Dataset(数据加载器, 转换函数)`：把任意框架的数据集适配成 NNCF
    能读的统一接口，转换函数把一条样本变成模型的输入。
  - 校准样本通常几百条就够；样本太少会让统计出的激活范围不准。
  - 量化结果还是 OpenVINO 的 IR，可以直接 `compile_model`。

## INT8 模型在 OpenVINO 里是什么样

量化后的 IR 里并没有直接的 INT8 算子，而是用 **FakeQuantize**
节点把「量化信息」（范围、位宽）带进图。推理时，设备插件里的
**LPT**（Low Precision Transformations）等流程把 FakeQuantize 变成真正的低精度计算，细节见
[LPT](0579_Tools_OV_LPT.md)。

  - 能不能真的用上 INT8 加速取决于硬件和插件：CPU 靠 VNNI、AMX 之类指令，GPU 靠 XMX，NPU 的计算精度是
    FP16、支持 U8 量化模型。设备不支持的层会回退到浮点计算。
  - 同一份 INT8 IR 在不同设备上的执行方式不一定相同；编译后的实际执行图可以用 `benchmark_app
    -exec_graph_path` 导出来看，见
    [benchmark\_app](0937_Tools_OV_BenchmarkApp.md)。
  - 模型转换时的权重 FP16 压缩只是存盘格式，不是 INT8 量化，见 [ovc 与
    convert\_model](0940_Tools_OV_OVC.md)。

## 怎么验证

1.  **精度**：用同一份验证集分别测 FP32 和 INT8，比较业务指标（准确率、mAP
    等）；精度下降超出可接受范围，用带精度控制的量化或
    QAT。
2.  **速度**：用 `benchmark_app` 对比 FP32 与 INT8，其他参数（设备、提示、批大小）保持一致，见
    [基准与对比方法](0938_Tools_OV_Benchmark.md)。
3.  **大小**：对比 `.bin` 文件大小；INT8 约为 FP32 的 $1/4$，加上 FP16 压缩的对比则约为 $1/2$。
4.  **逐层定位**：精度掉点时，用 `ignored_scope` 排除敏感层，或看逐层性能与执行图，见
    [性能分析工具](0580_Tools_OV_Profiling.md)。

## 常见问题

  - 校准数据要和真实输入分布一致，用随机数据校准会得到错误的量化范围。
  - Transformer 类模型默认参数下容易掉点，用 `model_type=ModelType.TRANSFORMER`，必要时加
    `preset=MIXED`。
  - 不是所有模型量化后都更快：算子少、已经被访存限制的小模型，收益可能很小。
  - 老教程里的 POT 配置（json）、Accuracy Checker 和 `compile_tool` 已经不再使用，迁移方法见
    [POT](0177_Tools_OV_POT.md)。

## Reference

  - [Post-training
    Quantization（官方文档）](https://docs.openvino.ai/2026/openvino-workflow/model-optimization-guide/quantizing-models-post-training.html)
  - [Basic Quantization
    Flow](https://docs.openvino.ai/2026/openvino-workflow/model-optimization-guide/quantizing-models-post-training/basic-quantization-flow.html)
  - [NNCF GitHub](https://github.com/openvinotoolkit/nncf)
  - [Intel Neural
    Compressor](https://github.com/intel/neural-compressor)
  - [OpenVINO
    Notebooks：训练后量化](https://github.com/openvinotoolkit/openvino_notebooks/tree/latest/notebooks/pytorch-post-training-quantization-nncf)
  - [量化](0312_MO_Quantization.md)
