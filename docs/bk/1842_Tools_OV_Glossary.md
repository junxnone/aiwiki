-----

| Title     | Tools OV Glossary                                      |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T09:41:39Z`                                 |
| Updated @ | `2026-12-09T09:41:39Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1842) |

-----

# 术语表

OpenVINO
文档里有不少容易混淆的词（模型、编译模型、推理请求、IR、Opset、插件……）。本文按“从模型到执行”的顺序汇总，遇到不熟的词可以回来查。

## 模型相关

| 术语                              | 含义                                 |
| ------------------------------- | ---------------------------------- |
| `ov.Model` / `ov::Model`        | OpenVINO 内存中的模型表示（计算图），与硬件无关       |
| IR（Intermediate Representation） | 模型的磁盘格式，`.xml` 描述拓扑，`.bin` 存权重     |
| Opset                           | 算子集版本，如 opset1…opsetN；每个版本固定了算子的语义 |
| Operation / Op                  | 图中的一个算子节点                          |
| Port                            | 算子的输入或输出端口，用来索引张量                  |
| Layout                          | 张量维度含义，如 `NCHW`、`NHWC`             |
| Partial Shape                   | 带动态维度的形状，如 `[?,3,224,224]`         |

表中是模型层面的概念，`ov.Model` 经过 `compile_model` 才会变成可执行对象。

## 运行时相关

| 术语              | 含义                                              |
| --------------- | ----------------------------------------------- |
| Core            | 运行时入口，负责发现设备、读取和编译模型                            |
| Device / Plugin | 设备及其对应的插件（CPU、GPU、NPU、AUTO、HETERO 等）            |
| CompiledModel   | 已针对某设备编译的模型，可创建多个推理请求                           |
| InferRequest    | 一次推理的执行单元，持有输入输出张量                              |
| Tensor          | 数据容器，可包装用户内存或设备内存                               |
| Property        | 配置或查询项，如 `PERFORMANCE_HINT`、`CACHE_DIR`         |
| Stream          | 并行执行的流，见 [异步推理与多流](0941_Tools_OV_AsyncInfer.md) |

## 工具与优化

  - **ovc**：命令行与 Python 的模型转换器，替代旧的 `mo`，见 [ovc 与
    convert\_model](0940_Tools_OV_OVC.md)。
  - **NNCF**：神经网络压缩框架，负责量化、剪枝、权重压缩，见 [NNCF](0451_Tools_OV_NNCF.md)。
  - **POT**：旧的训练后优化工具，已停止，见 [POT](0177_Tools_OV_POT.md)。
  - **LPT**：低精度转换，见 [LPT](0579_Tools_OV_LPT.md)。
  - **benchmark\_app**：官方性能测试工具，见
    [benchmark\_app](0937_Tools_OV_BenchmarkApp.md)。
  - **OVMS**：Model Server，见 [Model Server](0945_Tools_OV_OVMS.md)。
  - **GenAI**：面向生成式模型的高层 API，见 [GenAI](0946_Tools_OV_GenAI.md)。

## 常见缩写

| 缩写       | 全称                                        |
| -------- | ----------------------------------------- |
| PTQ      | Post-training Quantization，训练后量化          |
| QAT      | Quantization-aware Training，量化感知训练        |
| WC       | Weight Compression，权重压缩                   |
| KV Cache | 注意力的键值缓存                                  |
| AMX      | Advanced Matrix Extensions，Intel CPU 矩阵指令 |
| VNNI     | 向量神经网络指令，加速 INT8                          |
| XMX      | Intel GPU 的矩阵引擎                           |

## Reference

  - [OpenVINO Glossary](https://docs.openvino.ai/2025/glossary.html)
