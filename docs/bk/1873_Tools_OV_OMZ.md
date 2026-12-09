-----

| Title     | Tools OV OMZ                                           |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T10:43:58Z`                                 |
| Updated @ | `2026-12-09T10:43:58Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1873) |

-----

# Open Model Zoo 迁移

Open Model Zoo（OMZ）曾是 OpenVINO
的预训练模型库，附带下载器、转换器与演示程序。这个项目已不再维护，现有工作流要迁移到新的来源。

## 原来提供什么

  - `omz_downloader`、`omz_converter`：下载与转换模型。
  - 一批 Intel 自研与开源模型，如人脸、行人、车辆检测。
  - `demos`：端到端应用示例。

## 迁移到哪里

| 原用途          | 替代方案                                                                                   |
| ------------ | -------------------------------------------------------------------------------------- |
| 下载预转换模型      | Hugging Face 上的 OpenVINO 组织，见 [HuggingFace 上的 OpenVINO 模型库](1852_Tools_OV_HFModels.md) |
| 转换开源模型       | `ovc` / `convert_model`，见 [ovc 与 convert\_model](0940_Tools_OV_OVC.md)                 |
| 演示程序         | [官方示例总览](1851_Tools_OV_Samples.md) 与 [Notebooks](0936_Tools_OV_Notebooks.md)           |
| Intel 自研视觉模型 | 对应 GitHub 仓库或 Geti 平台训练产出                                                              |

表给出了常见映射，旧模型名在新版本里可能无现成替代，需要自行转换。

## 迁移步骤

1.  列出现有流程用到的 OMZ 模型。
2.  为每个找到原始来源（论文代码仓库、Hub）。
3.  用新转换方式重导出，并做 [数值校验](1854_Tools_OV_ConvertValidate.md)。
4.  替换前后处理里对 OMZ 专有格式的依赖。

## Reference

  - [Open Model Zoo
    仓库](https://github.com/openvinotoolkit/open_model_zoo)
