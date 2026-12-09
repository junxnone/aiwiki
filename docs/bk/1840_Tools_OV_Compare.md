-----

| Title     | Tools OV Compare                                       |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T09:41:35Z`                                 |
| Updated @ | `2026-12-09T09:41:35Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1840) |

-----

# 与其他推理框架对比

OpenVINO 是 Intel 主导的推理部署工具链，最强的是 Intel 硬件（CPU、集成显卡与独立显卡、NPU）。选型时要把它和
ONNX Runtime、TensorRT、TFLite、llama.cpp
等放在同一个坐标里比较：**目标硬件、模型来源、延迟与吞吐要求、是否要部署大语言模型**，比单纯的“谁更快”更重要。本文给出判断框架，具体性能请在自己的模型和硬件上用
[benchmark\_app](0937_Tools_OV_BenchmarkApp.md) 实测。

## 对比维度

| 框架              | 主要硬件                              | 模型入口                            | 特点                                       |
| --------------- | --------------------------------- | ------------------------------- | ---------------------------------------- |
| OpenVINO        | Intel CPU / GPU / NPU，也支持 ARM CPU | PyTorch、ONNX、TF、TFLite、Paddle 等 | 图优化与量化工具（NNCF）完整，GenAI 与 Model Server 配套 |
| ONNX Runtime    | CPU、CUDA、DirectML、多家 EP           | ONNX                            | 跨平台，靠执行提供者（EP）接入各厂商后端，其中也有 OpenVINO EP   |
| TensorRT        | NVIDIA GPU                        | ONNX、PyTorch（Torch-TensorRT）    | NVIDIA 平台性能通常最好，但只能跑在 NVIDIA 上           |
| TFLite / LiteRT | 手机、MCU、边缘                         | TFLite                          | 面向端侧，体积小                                 |
| llama.cpp       | CPU、多种 GPU                        | GGUF                            | 只针对大语言模型，部署门槛低                           |

表中只列定位，不是性能排名；同一模型在不同精度、批大小、硬件上的结果可能完全相反。

## 怎么选

``` mermaid
flowchart TD
    A[目标硬件] -->|NVIDIA GPU| B[TensorRT]
    A -->|Intel CPU GPU NPU| C[OpenVINO]
    A -->|多种异构设备且要统一接口| D[ONNX Runtime]
    A -->|手机或 MCU| E[LiteRT]
    A -->|只跑 LLM 且追求最简单| F[llama.cpp 或 OpenVINO GenAI]
```

图中的分支只是第一步的粗筛：

  - 硬件决定上限：在 Intel 平台上，OpenVINO 能用到 AMX、VNNI、Xe 的矩阵单元和 NPU，别的框架通常需要通过 EP
    间接调用 OpenVINO。
  - 模型生态决定成本：PyTorch 模型可直接 `ov.convert_model`，见 [ovc 与
    convert\_model](0940_Tools_OV_OVC.md)；已有 ONNX 流水线的团队可以先用 ONNX
    Runtime 的 OpenVINO EP 试水。
  - 大模型场景：OpenVINO 提供 [GenAI](0946_Tools_OV_GenAI.md) 与 [Model
    Server](0945_Tools_OV_OVMS.md)。

## 实测时的注意点

  - 对比必须固定精度（FP32 / FP16 / INT8）、批大小、输入形状、预热次数，方法见
    [基准与对比方法](0938_Tools_OV_Benchmark.md)。
  - 区分首次推理（含编译）与稳态延迟，OpenVINO 的 [模型缓存](0943_Tools_OV_ModelCache.md)
    会显著降低前者。
  - 精度要一起比，量化后的指标掉点比速度更容易被忽略。

## Reference

  - [OpenVINO 官方文档](https://docs.openvino.ai/)
  - [ONNX Runtime 文档](https://onnxruntime.ai/docs/)
  - [TensorRT 文档](https://docs.nvidia.com/deeplearning/tensorrt/)
