-----

| Title     | Tools OV RemovedFeatures                               |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T11:08:25Z`                                 |
| Updated @ | `2026-12-09T11:08:25Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/2037) |

-----

# 已移除功能速查

旧教程里的命令与 API 常常已经不存在。本文汇总主要的已移除或弃用功能及替代方案；确切的移除版本以官方发布说明为准。

## 速查表

| 已移除或弃用                               | 替代                           | 参考                                                 |
| ------------------------------------ | ---------------------------- | -------------------------------------------------- |
| Inference Engine 1.0 API（`IECore`）   | API 2.0（`ov.Core`）           | [从 IE 1.0 迁移](2032_Tools_OV_MigrateIE.md)          |
| Model Optimizer（`mo`）                | `ovc` / `ov.convert_model`   | [从 mo 迁移到 ovc](2033_Tools_OV_MigrateMO.md)         |
| Post-training Optimization Tool（POT） | NNCF                         | [从 POT 迁移到 NNCF](2034_Tools_OV_MigratePOT.md)      |
| Open Model Zoo 下载器与转换器               | Hugging Face、Optimum Intel   | [从 Open Model Zoo 迁移](2036_Tools_OV_MigrateOMZ.md) |
| `MULTI` 设备                           | `AUTO` 加性能提示                 | [从 MULTI 迁移到 AUTO](2035_Tools_OV_MigrateMulti.md)  |
| Workbench（DL Workbench）              | `benchmark_app`、Notebooks    | [Workbench](0178_Tools_OV_Workbench.md)            |
| DevCloud                             | 本地运行或其他云环境                   | [DevCloud](0179_Tools_OV_DevCloud.md)              |
| `openvino-dev` 包                     | 拆分为 `openvino` 与 `nncf` 等独立包 | [安装与环境配置](0933_Tools_OV_Install.md)                |

表说明：先看自己用的功能是否在表里，再点进对应迁移文章。

## 识别问题

``` mermaid
flowchart TD
    A[运行旧代码失败] --> B{ImportError 或命令不存在}
    B -->|是| C[查本表]
    B -->|否| D[见常见运行错误]
```

图说明：导入失败或命令不存在，多半是功能已被移除；其他运行错误见
[常见运行错误](1926_Tools_OV_RuntimeErrors.md)。

## 使用建议

  - 阅读教程时先看发布日期与所用的 OpenVINO 版本。
  - 升级时先在新环境安装当前版本，逐项替换。
  - 想了解整体演进，见 [2023 到 2024 变化](2029_Tools_OV_Ver2023to24.md) 与 [2025
    变化](2030_Tools_OV_Ver2025.md)。

## Reference

  - [OpenVINO Deprecation and Removal
    Notes](https://docs.openvino.ai/2025/about-openvino/release-notes-openvino/release-policy.html)
