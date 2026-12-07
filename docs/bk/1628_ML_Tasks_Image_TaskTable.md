-----

| Title     | ML Tasks Image TaskTable                               |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-07T14:08:39Z`                                 |
| Updated @ | `2026-12-07T14:08:39Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1628) |

-----

# 视觉任务对照与选型

计算机视觉任务很多，名字相近但输入输出、指标、数据集完全不同。本文把常见任务放在一张表里对照，并给出一个从需求出发的选型思路，总览见
[Image Tasks](0420_ML_Tasks_Image.md)。

## 输入输出对照

| 任务                | 输入    | 输出              | 粒度        |
| ----------------- | ----- | --------------- | --------- |
| 分类 Classification | 整图    | 类别标签（及置信度）      | 图像级       |
| 检测 Detection      | 整图    | 一组 (框, 类别, 置信度) | 目标级       |
| 语义分割              | 整图    | 每像素一个类别         | 像素级       |
| 实例分割              | 整图    | 每个实例的掩码 + 类别    | 像素级 + 实例  |
| 全景分割              | 整图    | 语义 + 实例统一的像素标注  | 像素级       |
| 关键点 / 姿态          | 整图    | 每个目标的关键点坐标      | 点级        |
| 检索 Retrieval      | 查询图   | 库中最相似的图片排序      | 图像级       |
| OCR               | 含文字图像 | 文本框 + 文本内容      | 文本行级      |
| 异常检测              | 整图    | 异常分数 + 异常热力图    | 图像级 / 像素级 |
| 跟踪 Tracking       | 视频序列  | 带 ID 的轨迹        | 目标 + 时间   |
| 深度估计              | 单图或双目 | 每像素深度           | 像素级       |

表中每一行是一类任务，“粒度”列说明标注和预测的精细程度：粒度越细，标注成本越高，推理开销通常也越大。

## 典型指标

| 任务      | 常用指标                        | 说明                                                              |
| ------- | --------------------------- | --------------------------------------------------------------- |
| 分类      | Accuracy、Top-5、F1           | 类别不均衡时看 F1 / 混淆矩阵，见 [分类指标](0137_ML_Metrics_Classification.md)   |
| 检测      | mAP@0.5、mAP@0.5:0.95        | 依赖 IoU 阈值，见 [检测指标 AP mAP](0382_ML_Metrics_Detection_APmAPAR.md) |
| 分割      | mIoU、Dice、PQ                | 见 [分割指标](0231_ML_Metrics_Segmentation.md)                       |
| 关键点     | OKS-AP、PCK                  | 见 [关键点指标](0717_ML_Metrics_Keypoint.md)                          |
| 检索      | Recall@K、mAP                | 按排序质量评价                                                         |
| OCR     | CER / WER、F1                | 见 [OCR Metrics](0190_ML_Tasks_Image_OCR_Metrics.md)             |
| 异常检测    | Image AUROC、Pixel AUROC、PRO | 见 [异常检测指标](0711_ML_Metrics_Anomaly.md)                          |
| 跟踪      | MOTA、IDF1、HOTA              | 同时评价检测与身份保持                                                     |
| 超分 / 去噪 | PSNR、SSIM、LPIPS             | 前两者偏像素，后者偏感知                                                    |

## 常用数据集

| 任务      | 数据集                                                                                                               |
| ------- | ----------------------------------------------------------------------------------------------------------------- |
| 分类      | [ImageNet](0031_Datasets_Image2D_Classification_ImageNet.md)                                                      |
| 检测      | [COCO](0247_Datasets_Image2D_COCO.md)、[PascalVOC](0092_Datasets_Image2D_PascalVOC.md)                             |
| 分割      | [Cityscapes](0093_Datasets_Image2D_Segmentation_Cityscapes.md)、[LVIS](0094_Datasets_Image2D_Segmentation_LVIS.md) |
| 关键点     | [关键点数据集](0248_Datasets_Image2D_KeyPoint.md)                                                                       |
| 缺陷 / 异常 | [MVTec](0323_ML_Tasks_Image_Anomaly_MVTec.md)、[缺陷数据集](0245_Datasets_Image2D_Defect.md)                            |
| 人脸      | [人脸数据集](0238_Datasets_Image2D_Face.md)                                                                            |

## 选型决策思路

``` mermaid
flowchart TD
    A[业务问题] --> B{只需判断有无/类别?}
    B -- 是 --> C[分类]
    B -- 否 --> D{需要位置?}
    D -- 框即可 --> E[检测]
    D -- 需要轮廓 --> F{要区分个体?}
    F -- 否 --> G[语义分割]
    F -- 是 --> H[实例分割]
    D -- 只有正常样本 --> I[异常检测]
```

图中：从业务问题出发，依次问“要不要位置”“要不要轮廓”“要不要区分个体”，最终落到对应任务；若缺陷样本稀少、只有正常样本，则走异常检测分支。

选型时的几条经验：

  - 能用更粗粒度的任务解决，就不要用更细的：标注成本和延迟都会显著降低。
  - 先确认指标和验收标准，再选模型；指标决定了任务定义，而不是反过来。
  - 数据量小、类别开放时，优先考虑预训练模型加微调，或基础模型（见 [VLM 总览](0506_LM_VLM.md)）。

## Reference

  - [COCO Dataset](https://cocodataset.org/)
  - [Papers With Code - Computer
    Vision](https://paperswithcode.com/area/computer-vision)
