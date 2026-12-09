-----

| Title     | Tools OV WindowsML                                     |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T11:04:20Z`                                 |
| Updated @ | `2026-12-09T11:04:20Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/2003) |

-----

# Windows ML 后端

Windows ML 是微软在 Windows 上的 AI 推理框架，基于 ONNX Runtime。它通过执行提供者接入各厂商硬件，Intel
的 OpenVINO 执行提供者可作为其中之一，用于 Intel CPU、GPU 与 NPU。

## 关系

``` mermaid
flowchart TD
    A[应用] --> B[Windows ML API]
    B --> C[ONNX Runtime]
    C --> D[OpenVINO EP]
    D --> E[Intel CPU GPU NPU]
```

图说明：应用只面对 Windows ML，由其选择合适的执行提供者；OpenVINO EP 负责在 Intel 硬件上执行。

## 要点

| 项     | 说明                                                                    |
| ----- | --------------------------------------------------------------------- |
| 模型格式  | ONNX                                                                  |
| 设备选择  | 可由系统按策略选择（如省电、高性能），也可指定                                               |
| EP 分发 | 执行提供者以包的形式安装与更新（具体机制以微软文档为准）                                          |
| 底层    | 与 ORT 的 OpenVINO EP 同源，见 [ONNX Runtime 执行提供者](2002_Tools_OV_ORTEP.md) |

表说明：Windows ML 简化了应用侧的设备管理与分发。

## 适用

面向 Windows 桌面应用，希望一份代码在不同厂商硬件上都能用，并让系统负责选择加速器。在 Intel 平台上，NPU
的低功耗优势可以通过这一路径获得，设备特点见 [NPU
设备详解](1881_Tools_OV_NPUDevice.md)。

## 注意

  - 该路径的 API 与发行方式由微软主导，版本变化快，请以官方文档为准。
  - 追求对 OpenVINO 完整功能（量化工具、预处理 API 等）的使用时，直接集成 OpenVINO，见 [C++
    应用集成](1893_Tools_OV_CppIntegration.md)。
  - Windows 应用打包见 [Windows 应用部署](2011_Tools_OV_WinAppDeploy.md)。

## Reference

  - [Windows ML
    Overview](https://learn.microsoft.com/windows/ai/new-windows-ml/overview)
