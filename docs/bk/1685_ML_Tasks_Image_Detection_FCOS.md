-----

| Title     | ML Tasks Image Detection FCOS                          |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-07T14:24:00Z`                                 |
| Updated @ | `2026-12-07T14:57:21Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1685) |

-----

# FCOS

FCOS（Fully Convolutional One-Stage Object Detection，Tian 等，ICCV
2019）是代表性的 Anchor-Free 检测器：像素级预测，不使用 anchor，避免了 anchor
的尺寸、比例、数量等超参数。对比见
[RetinaNet](0804_ML_Tasks_Image_Detection_RetinaNet.md)。

## 核心思想

把检测看作逐像素预测，类似语义分割：特征图上每个位置 $(x,y)$ 若落在某个真值框内，就作为正样本，回归它到框四条边的距离：

$$ t^{*}=(l^{*},t^{*},r^{*},b^{*}),\\quad l^*=x-x\_0,\\ t^*=y-y\_0,\\
r^*=x\_1-x,\\ b^\*=y\_1-y $$

其中：

  - $(x\_0,y\_0,x\_1,y\_1)$：真值框的左上、右下坐标
  - $(l^*,t^*,r^*,b^*)$：该位置到框左、上、右、下边的距离（回归目标）

位置不需要事先指定 anchor，直接由位置本身预测框，没有先验形状。

## 多尺度与 FPN

位置落在多个重叠框内时存在歧义。FCOS 利用 [FPN](0803_ML_Tasks_Image_Detection_FPN.md)
的多层特征，限制每层负责的回归范围：

$$ m\_{i-1}\<\\max(l^*,t^*,r^*,b^*)\<m\_i $$

其中 $m\_i$ 是第 $i$ 层特征允许回归的最大距离（如
0、64、128、256、512、∞）。超出范围的位置在该层视为负样本。这样不同大小的目标被分配到不同层，大部分歧义被消除；剩余歧义取面积最小的框。

## Center-ness

远离目标中心的位置预测的框质量差，会产生大量低质量框。FCOS 增加一条 center-ness 分支，预测该位置距目标中心的程度：

$$
\\text{centerness}^{*}=\\sqrt{\\frac{\\min(l^*,r^*)}{\\max(l^*,r^*)}\\cdot\\frac{\\min(t^*,b^*)}{\\max(t^*,b^\*)}}
$$

其中：

  - 越靠近中心，左右、上下距离越接近，值越接近 1；在边缘处接近 0
  - 推理时，最终得分 = 分类得分 × center-ness，抑制低质量框，再做 NMS（见
    [NMS](1692_ML_Tasks_Image_Detection_NMS.md)）

## 结构与损失

``` mermaid
flowchart LR
    I[图像] --> B[骨干] --> F[FPN P3-P7]
    F --> H["共享头: 4 层卷积"]
    H --> C[分类 + center-ness]
    H --> R["回归 (l,t,r,b)"]
```

图中：骨干提取特征，FPN 生成五层金字塔，所有层共享同一个检测头，输出分类（及 center-ness）和四个距离。

  - 分类：[Focal Loss](0284_ML_Arch_Func_LossFunction_FocalLoss.md)
    处理正负样本不均衡。
  - 回归：GIoU / IoU Loss，见 [GIoU](0232_ML_Metrics_Detection_GIoU.md)。
  - 回归分支使用 $\\exp$ 或 ReLU 保证距离为正，各层使用可学习的缩放因子。

## 对比

| 项   | RetinaNet（Anchor-Based） | FCOS（Anchor-Free） |
| --- | ----------------------- | ----------------- |
| 先验  | 9 个 anchor/位置           | 无                 |
| 正样本 | IoU 阈值匹配                | 位置落入框内 + 尺度范围     |
| 超参  | anchor 尺寸、比例、IoU 阈值     | 尺度范围、center-ness  |
| 精度  | 相当                      | 相当或略高             |

表中对比两者。FCOS 启发了后续 ATSS（自适应分配）、TOOD、[解耦头与
Anchor-Free](1682_ML_Tasks_Image_Detection_Decoupled.md) 等设计。

## Reference

  - [Tian et al., FCOS](https://arxiv.org/abs/1904.01355)
  - [Zhang et al., ATSS](https://arxiv.org/abs/1912.02424)
