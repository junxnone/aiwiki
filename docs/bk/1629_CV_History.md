-----

| Title     | CV History                                             |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-07T14:08:43Z`                                 |
| Updated @ | `2026-12-07T14:54:11Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1629) |

-----

# CV 技术演进史

计算机视觉在过去二十年经历了四个阶段：手工特征、卷积网络、检测与分割的深度化、Transformer
与基础模型。每次转变都来自“表示学习方式”的变化。

``` mermaid
timeline
    title 视觉技术演进
    1999-2012 : 手工特征 : SIFT / HOG / SURF : SVM 分类
    2012-2015 : CNN 时代 : AlexNet / VGG / Inception / ResNet
    2014-2020 : 检测与分割 : R-CNN 系列 / SSD / YOLO / FCN / Mask R-CNN
    2020-今 : Transformer 与基础模型 : ViT / DETR / CLIP / SAM
```

图中：横向按时间排列四个阶段，每个阶段下列出代表方法。

## 手工特征时代

  - 流程是“特征提取 + 浅层分类器”：先用人工设计的算子提取特征，再用 SVM 等分类。
  - 代表特征：[SIFT](0069_CV_Feature_SIFT.md)（尺度与旋转不变）、[Harris
    角点](0067_CV_Feature_Harris.md)、HOG（梯度方向直方图，见 [HOG
    特征](1655_CV_Feature_HOG.md)）。
  - 局限：特征依赖专家经验，对光照、视角、类内差异的泛化有限。

## CNN 时代

  - 2012 年 [AlexNet](0027_ML_Tasks_Image_Classification_AlexNet.md) 在
    ImageNet 上大幅领先，证明端到端学习特征优于手工设计。
  - 之后网络变深变宽：[VGGNet](0146_ML_Tasks_Image_Classification_VGGNet.md)
    用小卷积堆叠，[Inception](0049_ML_Tasks_Image_Classification_Inception.md)
    多分支，[ResNet](0051_ML_Tasks_Image_Classification_ResNet.md)
    用残差连接解决深层退化。
  - 经验：深度、残差、归一化（[BatchNorm](0614_ML_Op_Norm_BatchNorm.md)）是这个阶段的三个关键。

## 检测与分割时代

  - 两阶段：[RCNN](0057_ML_Tasks_Image_Detection_RCNN.md) → [Fast
    RCNN](0058_ML_Tasks_Image_Detection_FastRCNN.md) → [Faster
    RCNN](0059_ML_Tasks_Image_Detection_FasterRCNN.md)，先提候选再分类回归。
  - 单阶段：[SSD](0802_ML_Tasks_Image_Detection_SSD.md)、[YOLO
    系列](0053_ML_Tasks_Image_Detection_YOLO.md) 直接回归，追求速度。
  - 分割：[FCN](0160_ML_Tasks_Image_Segmentation_FCN.md)、[UNet](0161_ML_Tasks_Image_Segmentation_UNet.md)、[MaskRCNN](0163_ML_Tasks_Image_Segmentation_MaskRCNN.md)。

## Transformer 与基础模型

  - [ViT](0223_ML_Transformer_ViT.md) 把图像切成 patch 送入
    Transformer，[DETR](0165_paper_DETR.md) 用集合预测去掉 NMS。
  - [CLIP](0448_paper_CLIP.md) 用图文对比学习得到通用表示，[SAM](0414_LM_VLM_SAM.md)
    提供可提示的通用分割。
  - 趋势：从“每个任务训一个模型”走向“预训练基础模型 + 轻量适配”。

## 演进的内在逻辑

| 阶段   | 特征从哪来          | 瓶颈      |
| ---- | -------------- | ------- |
| 手工特征 | 专家设计           | 泛化差     |
| CNN  | 标注数据学习         | 依赖大量标注  |
| 检测分割 | 任务专用结构         | 任务各自为战  |
| 基础模型 | 大规模自监督 / 图文预训练 | 算力与部署成本 |

表中每一行是一个阶段，“瓶颈”列即推动下一阶段出现的动因。

## Reference

  - [ImageNet Classification with Deep CNNs
    (AlexNet)](https://papers.nips.cc/paper/2012/hash/c399862d3b9d6b76c8436e924a68c45b-Abstract.html)
  - [Deep Residual Learning for Image
    Recognition](https://arxiv.org/abs/1512.03385)
  - [An Image is Worth 16x16 Words](https://arxiv.org/abs/2010.11929)
