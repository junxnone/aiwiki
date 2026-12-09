-----

| Title     | Tools OV TestDrive                                     |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T11:04:32Z`                                 |
| Updated @ | `2026-12-09T11:04:32Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/2009) |

-----

# Test Drive

OpenVINO Test Drive 是一个桌面应用，用来在本机快速运行、对比和评估 OpenVINO 模型，不需要写代码。

## 能做什么

| 功能   | 说明                                  |
| ---- | ----------------------------------- |
| 导入模型 | 加载本地或从 Hugging Face 获取的 OpenVINO 模型 |
| 试用   | 对文本生成、图像、语音等任务交互式测试                 |
| 对比   | 在 CPU、GPU、NPU 间切换，比较速度              |
| 性能数据 | 展示吞吐、延迟等指标                          |

表说明：它的定位是“快速验证模型在目标硬件上跑得怎样”。具体支持的任务随版本更新，以项目主页为准。

## 使用场景

``` mermaid
flowchart LR
    A[新模型] --> B[Test Drive 试用]
    B --> C{满意?}
    C -->|是| D[用 GenAI 或 OpenVINO API 集成]
    C -->|否| E[换模型或调整压缩]
```

图说明：在写集成代码之前，先用界面工具验证模型质量和性能。

## 与命令行工具的关系

  - 精确的性能测量用 [benchmark\_app](0937_Tools_OV_BenchmarkApp.md)，方法见
    [基准与对比方法](0938_Tools_OV_Benchmark.md)。
  - 生成式应用开发见 [GenAI](0946_Tools_OV_GenAI.md)。
  - 想要更多示例与教程，见 [OpenVINO Notebooks](0936_Tools_OV_Notebooks.md)。

## 注意

图形工具的数字适合粗略对比，正式评估要在固定条件下用命令行工具重复测量。

## Reference

  - [OpenVINO Test
    Drive](https://github.com/openvinotoolkit/openvino_testdrive)
