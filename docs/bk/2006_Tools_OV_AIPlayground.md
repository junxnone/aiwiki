-----

| Title     | Tools OV AIPlayground                                  |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T11:04:26Z`                                 |
| Updated @ | `2026-12-09T11:04:26Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/2006) |

-----

# AI Playground

AI Playground 是 Intel 提供的桌面应用，让用户在 Intel 电脑上本地体验生成式
AI：聊天、图像生成、图像增强等，无需编写代码。

## 定位

``` mermaid
flowchart TD
    A[AI Playground 桌面应用] --> B[聊天 LLM]
    A --> C[文生图 图生图]
    A --> D[图像放大与增强]
    B --> E[本地硬件 Intel GPU NPU CPU]
    C --> E
```

图说明：应用封装了模型下载、推理与界面，底层使用 Intel 硬件加速。

## 特点

| 项    | 说明                          |
| ---- | --------------------------- |
| 本地运行 | 数据不出本机，适合隐私场景               |
| 模型管理 | 在应用里下载和切换模型                 |
| 面向用户 | 图形界面，不需要命令行                 |
| 硬件   | 主要面向搭载 Intel 显卡的 Windows 电脑 |

表说明：它更像成品应用，而非开发库。支持的功能与模型随版本更新，以项目主页为准。

## 与开发工具的关系

  - 想把同样的能力集成到自己的应用，应使用 [GenAI](0946_Tools_OV_GenAI.md) 等库。
  - 想尝试更多模型和代码示例，见 [OpenVINO Notebooks](0936_Tools_OV_Notebooks.md)。
  - 想在界面里评估 OpenVINO 模型的速度，见 [Test Drive](2009_Tools_OV_TestDrive.md)。

## 用途

用来快速感受本地大模型在自己机器上的速度与效果，也可作为产品原型的参考。

## Reference

  - [AI Playground](https://github.com/intel/AI-Playground)
