-----

| Title     | Tools OV Ver2023to24                                   |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T11:08:10Z`                                 |
| Updated @ | `2026-12-09T11:08:10Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/2029) |

-----

# 2023 到 2024 变化

2023 与 2024 年是 OpenVINO 工具链调整的主要阶段：转换工具换代、旧工具清理、生成式 AI 支持成为重点。

## 主线变化

| 主题     | 变化                                                                                                        |
| ------ | --------------------------------------------------------------------------------------------------------- |
| 模型转换   | 引入 `ovc` 与 `ov.convert_model`，旧的 Model Optimizer（`mo`）进入弃用，见 [ovc 与 convert\_model](0940_Tools_OV_OVC.md) |
| 量化     | NNCF 成为官方量化与压缩工具，POT 弃用并移除，见 [NNCF](0451_Tools_OV_NNCF.md)、[POT](0177_Tools_OV_POT.md)                    |
| 旧 API  | Inference Engine 1.0 API 在这一阶段逐步弃用并移除                                                                     |
| 新设备    | NPU 插件加入，见 [NPU 设备详解](1881_Tools_OV_NPUDevice.md)                                                         |
| 生成式 AI | 加强 LLM 支持，推出 GenAI 库，见 [GenAI](0946_Tools_OV_GenAI.md)                                                    |
| 权重压缩   | 面向 LLM 的 INT8、INT4 权重压缩，见 [4 比特权重压缩](1905_Tools_OV_Int4.md)                                               |
| 调度     | 性能提示成为推荐配置方式，见 [属性查询与设置](1877_Tools_OV_Properties.md)                                                     |

表说明：具体在哪个版本弃用、哪个版本移除，以官方发布说明为准；这里表达的是方向。

## 趋势

``` mermaid
flowchart LR
    A[传统 CV 推理] --> B[统一转换 ovc]
    B --> C[NNCF 压缩]
    C --> D[LLM 与生成式 AI 为重点]
```

图说明：工具链先统一入口与压缩工具，再围绕大模型扩展。

## 对用户的影响

  - 老教程里的 `mo`、`pot` 命令不再适用，见 [从 mo 迁移到
    ovc](2033_Tools_OV_MigrateMO.md)、[从 POT 迁移到
    NNCF](2034_Tools_OV_MigratePOT.md)。
  - 想看到每个版本发生了什么，读 Release Notes，见 [版本与发布节奏](1841_Tools_OV_Releases.md)。

## Reference

  - [OpenVINO Release
    Notes](https://docs.openvino.ai/2025/about-openvino/release-notes-openvino.html)
