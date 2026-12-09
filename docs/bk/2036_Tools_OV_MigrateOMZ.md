-----

| Title     | Tools OV MigrateOMZ                                    |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T11:08:23Z`                                 |
| Updated @ | `2026-12-09T11:08:23Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/2036) |

-----

# 从 Open Model Zoo 迁移

Open Model Zoo（OMZ）的下载器、转换器和演示程序不再维护。使用过
`omz_downloader`、`omz_converter`、`demos` 的项目需要找新的替代路径。背景与对照见 [Open
Model Zoo 迁移](1873_Tools_OV_OMZ.md)，这里给出可执行的迁移清单。

## 清单

``` mermaid
flowchart TD
    A[盘点使用的 OMZ 模型] --> B[查原始来源]
    B --> C[重新转换或下载]
    C --> D[替换前后处理]
    D --> E[回归精度与性能]
```

图说明：每个模型独立走完这条线，不要批量假设行为一致。

## 步骤与替代

| 步骤     | 做法                                                                                      |
| ------ | --------------------------------------------------------------------------------------- |
| 下载     | 用 Hugging Face 的 OpenVINO 模型，见 [HuggingFace 上的 OpenVINO 模型库](1852_Tools_OV_HFModels.md) |
| 转换     | 用 `ovc` 或 `ov.convert_model`，见 [ovc 与 convert\_model](0940_Tools_OV_OVC.md)             |
| 预处理    | OMZ 的 `model.yml` 里的均值缩放要改为 [预处理 API](1886_Tools_OV_PrePostAPI.md)                      |
| 演示程序   | 参考 [官方示例总览](1851_Tools_OV_Samples.md) 与 [Notebooks](0936_Tools_OV_Notebooks.md)         |
| 精度检查工具 | OMZ 的 Accuracy Checker 没有直接替代，自行用数据集评估，见 [量化精度评估](1901_Tools_OV_QuantEval.md)           |

表说明：下载与转换容易替换，评估与演示需要自己搭一部分。

## 常见问题

  - 部分 Intel 自研模型（人脸、车辆等）不再提供官方预训练权重，需要自己训练，见 [Training
    Extensions](2008_Tools_OV_OTX.md) 与 [Intel
    Geti](2005_Tools_OV_Geti.md)。
  - OMZ 的输入输出命名与布局约定可能与新来源模型不同，迁移后重新核对。

## Reference

  - [Open Model Zoo
    仓库](https://github.com/openvinotoolkit/open_model_zoo)
