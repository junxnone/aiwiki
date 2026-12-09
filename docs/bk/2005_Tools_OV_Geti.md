-----

| Title     | Tools OV Geti                                          |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T11:04:24Z`                                 |
| Updated @ | `2026-12-09T11:04:24Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/2005) |

-----

# Intel Geti

Intel Geti 是面向计算机视觉的模型开发平台：上传图片、标注数据、训练模型、评估并导出，整个流程通过图形界面完成，不需要编写训练代码。

## 流程

``` mermaid
flowchart LR
    A[上传数据] --> B[交互标注]
    B --> C[自动训练]
    C --> D[评估与主动学习]
    D --> E[导出 OpenVINO 模型]
```

图说明：训练与标注循环进行，每轮用新模型辅助标注，逐步提升质量；最终导出可部署的 OpenVINO 模型。

## 支持任务

| 任务       | 说明         |
| -------- | ---------- |
| 分类       | 单标签、多标签、层级 |
| 检测       | 边界框        |
| 分割       | 实例与语义分割    |
| 异常检测     | 只需正常样本即可训练 |
| 旋转检测、关键点 | 视版本支持      |

表说明：任务清单以平台版本为准。

## 与 OpenVINO 的关系

  - 导出的模型是 OpenVINO IR，直接在 [第一个推理程序](0935_Tools_OV_Quickstart.md)
    的流程里使用。
  - 可以导出带 Python 与 C++ 部署代码的包。
  - 训练使用的底层框架见 [Training Extensions](2008_Tools_OV_OTX.md)。
  - 异常检测相关见 [anomalib](0321_Tools_anomalib.md)。

## 适用

数据标注与训练资源有限、希望快速得到可部署模型的团队。需要完全自定义训练流程时，用代码方式更灵活。

## Reference

  - [Intel Geti](https://docs.geti.intel.com/)
