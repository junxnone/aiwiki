-----

| Title     | CV Practice Defect                                     |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-07T14:09:30Z`                                 |
| Updated @ | `2026-12-07T14:09:30Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1632) |

-----

# 工业项目：缺陷检测

工业缺陷检测的难点不在模型，而在数据稀少、缺陷形态多变、验收指标严格。本文给出从成像到上线的项目骨架。

## 项目骨架

``` mermaid
flowchart TD
    A[成像方案: 相机/镜头/光源] --> B[采集正常+缺陷样本]
    B --> C{缺陷样本够多?}
    C -- 是 --> D[有监督: 检测/分割]
    C -- 否 --> E[无监督: 异常检测]
    D --> F[验收: 漏检率/误检率]
    E --> F
    F --> G[上线与漂移监控]
```

图中：先解决成像，再按缺陷样本数量选择有监督或无监督路线，统一用漏检率、误检率验收，上线后持续监控。

## 方案选择

| 条件         | 推荐路线                                                             |
| ---------- | ---------------------------------------------------------------- |
| 缺陷类型固定、样本多 | 检测 / 分割，见 [检测总览](0152_ML_Tasks_Image_Detection.md)               |
| 缺陷罕见、只有正常图 | 异常检测，见 [Image Anomaly Detection](0277_ML_Tasks_Image_Anomaly.md) |
| 缺陷样本少但可合成  | [异常缺陷生成](0517_ML_Tasks_Image_Anomaly_Synthesis.md)               |
| 需要精确尺寸     | 传统视觉 + 标定测量                                                      |

## 关键环节

1.  **成像优先**：光源和相机决定缺陷对比度，软件难以弥补，见 [Camera
    总览](0107_Media_Image_Camera.md)。
2.  **数据**：采集覆盖班次、批次、光照变化；参考
    [缺陷数据集](0245_Datasets_Image2D_Defect.md)、[MVTec](0323_ML_Tasks_Image_Anomaly_MVTec.md)。
3.  **算法**：异常检测可从
    [PatchCore](0535_paper_PatchCore.md)、[PaDiM](0322_paper_PaDiM.md)
    起步，用 [anomalib](0321_Tools_anomalib.md) 快速实验。
4.  **验收**：关注漏检率（缺陷放过）和误检率（良品误杀），按成本权衡阈值，见
    [算法落地实践](0521_ML_Tasks_Image_Anomaly_Pipeline.md)。
5.  **运维**：产线光照、产品批次变化会造成数据漂移，需要持续抽检与回流。

## Reference

  - [MVTec AD](https://www.mvtec.com/company/research/datasets/mvtec-ad)
  - [anomalib](https://github.com/openvinotoolkit/anomalib)
