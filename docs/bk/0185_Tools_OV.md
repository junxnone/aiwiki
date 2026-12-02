-----

| Title     | Tools OV                                              |
| --------- | ----------------------------------------------------- |
| Created @ | `2018-08-26T08:02:48Z`                                |
| Updated @ | `2026-12-02T10:48:04Z`                                |
| Labels    | `index`                                               |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/185) |

-----

# OpenVINO

OpenVINO 是 Intel 开源的 AI 推理工具套件：把训练好的模型（PyTorch、TensorFlow、ONNX
等）转换并优化后，部署到 Intel 的 CPU、GPU（集成和独立显卡）和 NPU
上高效运行；近几年重点扩展到生成式 AI（LLM、VLM、文生图、语音）。最新版本是
2026.5（2026-11-30 发布）。新手建议顺序：[安装](0933_Tools_OV_Install.md) →
[第一个推理程序](0935_Tools_OV_Quickstart.md) →
[转换模型](0940_Tools_OV_OVC.md) → [量化压缩](0451_Tools_OV_NNCF.md) →
[性能优化](0509_Tools_OV_Optimizations.md)。完整学习路线见 [OpenVINO
RoadMap](0859_Tools_OV_RoadMap.md)。

## 基本流程

``` mermaid
flowchart LR
    A[训练框架模型 PyTorch TF ONNX] --> B[ovc 或 convert_model 得到 ov.Model 和 IR]
    B --> C[可选 NNCF 量化压缩 INT8 INT4]
    C --> D[OpenVINO Runtime 编译到设备并推理]
    D --> E[CPU GPU NPU]
    B --> F[OpenVINO GenAI 大模型管线]
    D --> G[Model Server 对外提供服务]
```

图中：

  - 先把不同框架的模型转成统一的模型表示（`ov.Model`，保存后是由 `.xml` 与 `.bin` 组成的
    IR），可选做量化或权重压缩，最后由 Runtime 在目标设备上编译并执行。
  - 大语言模型等生成式场景走 GenAI 管线；要对外提供网络服务，用 Model Server。
  - 关键结论：「转换 → 优化 → 部署」，同一个 IR 可以在不同 Intel 设备之间复用。

## 组件一览

| 组件                                        | 做什么                                       | 对应文章                                                                                   |
| ----------------------------------------- | ----------------------------------------- | -------------------------------------------------------------------------------------- |
| OpenVINO Runtime                          | 读模型、编译、推理的核心库，提供 Python、C++、C、Node.js API | [第一个推理程序](0935_Tools_OV_Quickstart.md)、[Inference Engine](0180_Tools_OV_IE.md)         |
| OpenVINO Converter（`ovc`、`convert_model`） | 把框架模型转成 OpenVINO 模型                       | [ovc 与 convert\_model](0940_Tools_OV_OVC.md)、[Model Optimizer 综述](0181_Tools_OV_MO.md) |
| NNCF                                      | 训练后量化、权重压缩、训练时压缩                          | [NNCF](0451_Tools_OV_NNCF.md)、[INT8 模型](0182_Tools_OV_INT8Model.md)                    |
| OpenVINO GenAI                            | LLM、VLM、文生图、语音等管线                         | [OpenVINO GenAI](0946_Tools_OV_GenAI.md)                                               |
| Model Server（OVMS）                        | 模型服务器，OpenAI 兼容和 KServe 接口                | [OpenVINO Model Server](0945_Tools_OV_OVMS.md)                                         |
| `benchmark_app`                           | 测延迟和吞吐                                    | [benchmark\_app](0937_Tools_OV_BenchmarkApp.md)、[基准与对比方法](0938_Tools_OV_Benchmark.md)  |
| Notebooks                                 | 可运行的 Jupyter 教程                           | [OpenVINO Notebooks](0936_Tools_OV_Notebooks.md)                                       |

表中：左列是组件名，中间是它的职责，右列是本 wiki 里对应的文章；初学者主要接触前三行。

## 设备和推理模式

当前 OpenVINO Runtime 支持三类设备，外加几种调度模式：

| 类别 | 内容                 | 说明                                                                              |
| -- | ------------------ | ------------------------------------------------------------------------------- |
| 设备 | CPU                | 通用，支持最广；2026.0 起要求至少支持 AVX2                                                     |
| 设备 | GPU                | Intel 集成显卡（UHD、Iris Xe 等）和独立显卡（Arc、Data Center GPU）                             |
| 设备 | NPU                | Intel Core Ultra 系列里的低功耗神经网络处理单元，见 [OPs NPU Impl](0575_Tools_OV_OPs_NPUImpl.md) |
| 模式 | AUTO               | 自动选设备，先用 CPU 起步再切到加速器                                                           |
| 模式 | HETERO             | 把一张图拆到多个设备上，不支持的算子回退                                                            |
| 模式 | Automatic Batching | 自动把请求攒成批，目前主要面向 GPU                                                             |

表中：调度细节见 [AUTO / HETERO /
MULTI](0578_Tools_OV_OPs_PluginScheduling.md)。同一模型在不同设备上性能不同，用
`benchmark_app` 实测对比。

主要特性的设备支持（取自官方的 Supported Devices 页面）：

| 特性     | CPU | GPU | NPU               |
| ------ | --- | --- | ----------------- |
| 自动设备选择 | 是   | 是   | 部分                |
| 异构执行   | 是   | 是   | 否（官方说明为部分模型上部分支持） |
| 自动批处理  | 否   | 是   | 否                 |
| 多流执行   | 是   | 是   | 否                 |
| 模型缓存   | 是   | 部分  | 是                 |
| 动态形状   | 是   | 部分  | 否（有限的预览支持）        |
| 有状态模型  | 是   | 是   | 是                 |

表中：这是一个粗粒度的矩阵，以官方文档为准；NPU 的动态形状在 2026.4 起只对有上界的动态形状提供预览支持。

## 已经不再使用的旧组件

不少早期教程还在讲下面这些，现在已经停止维护或被替换，看到时要知道用什么代替：

| 旧组件                                  | 状态                              | 现在用什么                                                                       |
| ------------------------------------ | ------------------------------- | --------------------------------------------------------------------------- |
| Model Optimizer（`mo`）                | 已移除，OpenVINO 2025.0 起不再提供       | `ovc` 和 `ov.convert_model()`，见 [ovc 与 convert\_model](0940_Tools_OV_OVC.md) |
| Inference Engine API 1.0             | 2024.0 起停止支持（2023.2 是最后一个支持的版本） | API 2.0（2022.1 引入）：`Core`、`read_model`、`compile_model`                      |
| POT（Post-training Optimization Tool） | 2024.0 起停止支持                    | NNCF，见 [POT](0177_Tools_OV_POT.md)                                          |
| `compile_tool`                       | 2023.0 起停止                      | `compile_model` 加 `export_model`，见 [Blob](0183_Tools_OV_CompileTool.md)     |
| Development Tools 包（`openvino-dev`）  | 已停止，2025 年起不再发布                 | `pip install openvino` 已包含 `ovc`、`benchmark_app`                            |
| DL Workbench                         | 已停止维护，仓库在 2023-08 归档            | 命令行工具，见 [Workbench](0178_Tools_OV_Workbench.md)                             |
| Intel DevCloud for the Edge          | 2024-09-23 退役                   | 自己的硬件，见 [DevCloud](0179_Tools_OV_DevCloud.md)                               |
| OpenVINO Security Add-on             | 项目已停止维护，仓库 2024-10 归档           | 模型加密加运行时解密等，见 [Security](0176_Tools_OV_Security.md)                         |
| Open Model Zoo                       | 不再维护                            | 用 HuggingFace 上的 `OpenVINO/` 模型库                                            |
| MULTI 设备                             | 遗留，只是 AUTO 的映射                  | AUTO 加 `CUMULATIVE_THROUGHPUT`                                              |
| Caffe、MXNet、Kaldi 模型格式               | 2024.0 起不再支持                    | 先转 ONNX                                                                     |
| 设备：FPGA、MYRIAD / HDDL（VPU）、GNA       | 已不在支持设备列表里                      | CPU、GPU、NPU                                                                 |

表中：状态和时间取自官方的 Legacy Features 页面、发行说明和相关项目仓库；本 wiki
里这些旧组件的文章保留作历史参考，文章开头会标明状态。

## Reference

  - [OpenVINO 官方文档](https://docs.openvino.ai/2026/index.html)
  - [Supported
    Devices](https://docs.openvino.ai/2026/documentation/compatibility-and-support/supported-devices.html)
  - [Legacy Features and
    Components](https://docs.openvino.ai/2026/documentation/legacy-features.html)
  - [OpenVINO
    发行说明](https://github.com/openvinotoolkit/openvino/releases)
  - [OpenVINO GitHub](https://github.com/openvinotoolkit/openvino)
  - [OpenVINO
    下载](https://storage.openvinotoolkit.org/repositories/openvino/packages/)
