-----

| Title     | ML Tasks Image Detection Anchor                        |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-07T14:25:32Z`                                 |
| Updated @ | `2026-12-07T14:57:57Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1691) |

-----

# Anchor 设计与聚类

Anchor（先验框 / 锚框）是预先在特征图每个位置放置的一组不同尺寸与长宽比的参考框，网络预测相对于它们的偏移和类别。Faster
RCNN、SSD、YOLOv2–v5、RetinaNet 都基于 anchor。

## 为什么需要

回归一个框的绝对坐标很难；回归相对于一个接近真值的先验框的小偏移则容易得多。anchor 提供了“形状先验”，同时把检测转成分类 +
偏移回归问题。

## 编码

设 anchor $(x\_a,y\_a,w\_a,h\_a)$，预测偏移 $(t\_x,t\_y,t\_w,t\_h)$，解码为：

$$ x=x\_a+t\_xw\_a,\\quad y=y\_a+t\_yh\_a,\\quad w=w\_a e^{t\_w},\\quad
h=h\_a e^{t\_h} $$

其中：

  - $(x,y,w,h)$：预测框的中心与宽高；$(x\_a,y\_a,w\_a,h\_a)$：anchor 的中心与宽高
  - 用 $e^{t}$ 保证宽高为正，并让相对尺寸变化在对数域，更平滑

## 正负样本匹配

对每个真值框，与所有 anchor 计算 IoU（见 [IoU](0383_ML_Metrics_Detection_IoU.md)）：

  - IoU 高于正阈值（如 0.5–0.7）：正样本；低于负阈值（如 0.3–0.4）：负样本；之间忽略。
  - 每个真值至少保证 IoU 最大的 anchor 为正，避免漏匹。

anchor 的形状若与目标不匹配，则 IoU 达不到阈值，导致正样本太少，这就是 anchor 设计重要的原因。

## 设计原则

| 要素  | 原则                                                         |
| --- | ---------------------------------------------------------- |
| 尺度  | 各特征层负责不同大小，浅层（高分辨率）放小 anchor，深层放大 anchor，使 anchor 与该层感受野匹配 |
| 长宽比 | 覆盖数据集中目标常见比例，通常 {0.5, 1, 2}                                |
| 数量  | 每个位置 3–9 个；太多增加计算和负样本，太少覆盖不全                               |
| 密度  | 步长决定中心间隔，小目标需要更密                                           |

表中四项是设计 anchor 的关键要素。

## 聚类得到 anchor

YOLOv2 提出用 k-means 在训练集真值框的宽高上聚类，得到适应数据集的
anchor。因为框的大小差异很大，欧氏距离会偏向大框，改用基于
IoU 的距离：

$$
d(\\text{box},\\text{centroid})=1-\\mathrm{IoU}(\\text{box},\\text{centroid})
$$

其中 box 与 centroid 都只用宽高（中心对齐）计算 IoU，因此聚类结果与框大小无关地反映形状分布。

``` python
# 对真值宽高 wh (N,2) 用 IoU 距离做 k-means，k=9
def iou_wh(wh, c):
    inter = np.minimum(wh[:, None, 0], c[None, :, 0]) * np.minimum(wh[:, None, 1], c[None, :, 1])
    union = wh[:, 0:1] * wh[:, 1:2] + c[None, :, 0] * c[None, :, 1] - inter
    return inter / union
```

YOLOv5 在 k-means 之后再用遗传算法微调 anchor，并会在训练开始前自动评估 anchor 与数据的适配度（Best
Possible Recall），低于阈值时重新聚类（AutoAnchor）。

## 局限

  - 增加超参与对数据集的依赖，换数据集需重新设计。
  - 大量负样本造成不均衡，需要 Focal Loss（见 [Focal
    Loss](0284_ML_Arch_Func_LossFunction_FocalLoss.md)）等。
  - 对极端比例的目标泛化较差。

因此 [Anchor-Free 方法](1682_ML_Tasks_Image_Detection_Decoupled.md) 如
[FCOS](1685_ML_Tasks_Image_Detection_FCOS.md)、[CenterNet](1686_ML_Tasks_Image_Detection_CenterNet.md)
逐渐成为主流。但在理解 [Faster
RCNN](0059_ML_Tasks_Image_Detection_FasterRCNN.md)、[SSD](0802_ML_Tasks_Image_Detection_SSD.md)
以及维护旧 YOLO 项目时，anchor 仍是必须掌握的基础概念。

## Reference

  - [Redmon & Farhadi, YOLO9000](https://arxiv.org/abs/1612.08242)
  - [Ren et al., Faster R-CNN](https://arxiv.org/abs/1506.01497)
