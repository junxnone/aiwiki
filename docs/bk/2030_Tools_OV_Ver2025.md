-----

| Title     | Tools OV Ver2025                                       |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T11:08:12Z`                                 |
| Updated @ | `2026-12-09T11:08:12Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/2030) |

-----

# 2025 变化

2025 年的 OpenVINO 版本延续了对生成式 AI 的投入，并继续清理遗留组件。本文列出方向性的主题，具体特性以各版本发布说明为准。

## 主题

| 主题          | 说明                                                                                                    |
| ----------- | ----------------------------------------------------------------------------------------------------- |
| LLM 与 GenAI | 管线能力扩展：多模态、连续批处理、投机解码、语音与文生图等，见 [GenAI](0946_Tools_OV_GenAI.md)、[投机解码](1968_Tools_OV_SpecDecoding.md) |
| NPU         | 在 NPU 上运行更大的模型与 LLM，见 [NPU 上跑 LLM](1977_Tools_OV_LLMOnNPU.md)                                         |
| 压缩          | 权重压缩方法丰富：AWQ、缩放估计、LoRA 修正、更多数据类型，见 [缩放估计与 AWQ](1908_Tools_OV_AWQ.md)                                  |
| 服务化         | Model Server 加强 LLM 与 OpenAI 兼容接口，见 [LLM 服务部署](1989_Tools_OV_LLMServing.md)                           |
| 清理          | 旧的 Model Optimizer、部分旧功能移除，见 [已移除功能速查](2037_Tools_OV_RemovedFeatures.md)                              |
| 生态          | 与 PyTorch、ONNX Runtime、Windows ML 等集成，见 [框架集成](2001_Tools_OV_TorchCompile.md)                         |

表说明：2025 年的特点是“大模型部署能力成熟”，以及“旧工具退出”。

## 趋势

``` mermaid
flowchart LR
    A[2024 GenAI 起步] --> B[2025 能力成熟 服务化 NPU 大模型]
```

图说明：从基础能力到完整部署链条（导出、压缩、运行、服务）。

## 升级建议

  - 升级前读 Release Notes 的弃用与移除章节。
  - 重新验证精度与性能，见 [性能回归检查](1924_Tools_OV_PerfRegression.md)。
  - 缓存与导出的 IR 要重新生成并核对，见 [版本与发布节奏](1841_Tools_OV_Releases.md)。

## Reference

  - [OpenVINO 2025 Release
    Notes](https://docs.openvino.ai/2025/about-openvino/release-notes-openvino.html)
