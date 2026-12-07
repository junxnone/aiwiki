-----

| Title     | ML Tasks Image Detection Decoupled                     |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-07T14:22:59Z`                                 |
| Updated @ | `2026-12-07T14:56:58Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1682) |

-----

# 解耦头与 Anchor-Free

早期 YOLO（v1–v5）使用耦合检测头（分类和回归共用一组卷积）和 Anchor-Based 设计。YOLOX（2021）把解耦头与
Anchor-Free 引入 YOLO，此后成为主流。

## 耦合头的问题

分类要求平移不变的语义特征，回归要求对位置敏感的细节特征，两者对特征的需求不一致。共用头会互相干扰，收敛慢、精度受限。

## 解耦头

``` mermaid
flowchart LR
    F[特征图] --> S["1x1 降维"]
    S --> C1["3x3 conv x2"] --> CLS["分类分支: C 类别"]
    S --> R1["3x3 conv x2"] --> REG["回归分支: 4 个框参数"]
    R1 --> OBJ["Objectness 分支: 1"]
```

图中：特征先经 1×1 卷积降维，之后分成两条独立支路，分类支路输出类别概率，回归支路输出框和（可选的）目标置信度，参数互不共享。

好处：收敛显著加快，精度提升；代价是参数量和计算量稍增。YOLOv8 之后默认使用解耦头。

## Anchor-Free

Anchor-Based 方法需要预设一组先验框，缺点：

  - 需要对数据集聚类调参（见 [Anchor 设计](1691_ML_Tasks_Image_Detection_Anchor.md)）。
  - 每个位置有多个 anchor，预测数量多，增加后处理压力。
  - 对形状极端的目标泛化差。

Anchor-Free 直接回归每个位置到目标框四条边的距离（或框中心偏移和宽高），不再依赖 anchor 形状，例如
[FCOS](1685_ML_Tasks_Image_Detection_FCOS.md)、[CenterNet](1686_ML_Tasks_Image_Detection_CenterNet.md)。YOLOX
每个位置只预测一个框，预测量减少为原来的 1/3，且无需调整 anchor。

## 标签分配：SimOTA

去掉 anchor 后，需要决定哪些位置负责预测哪个真值框。YOLOX 提出 SimOTA，动态分配正样本：

1.  对每个真值，计算候选位置的成本：

$$ c\_{ij}=L^{cls}*{ij}+\\lambda L^{reg}*{ij} $$

其中：

  - $L^{cls}*{ij}$、$L^{reg}*{ij}$：候选位置 $i$ 预测真值 $j$
    的分类、回归损失；$\\lambda$：平衡系数（取 3）

<!-- end list -->

2.  为每个真值估计动态的 $k$（取与其 IoU 前若干名之和取整）。
3.  为每个真值选取成本最小的 $k$ 个位置作为正样本；若一个位置被多个真值选中，则分配给成本最小的那个。

动态 $k$ 使大目标分得更多正样本，小目标分得更少。后续的 TOOD、TaskAlignedAssigner（YOLOv8
使用）把分类与回归质量结合：

$$ t=s^{\\alpha}\\cdot u^{\\beta} $$

其中 $s$ 为预测的分类得分，$u$ 为预测框与真值的 IoU，$\\alpha,\\beta$ 为权重；$t$
最高的位置作为正样本，使分类分数高的位置同时定位也准。

## 对比

| 方面     | Anchor-Based          | Anchor-Free       |
| ------ | --------------------- | ----------------- |
| 先验框    | 需要设计与聚类               | 不需要               |
| 每位置预测数 | 多个                    | 1 个               |
| 超参数    | 多                     | 少                 |
| 代表     | YOLOv3/v5、Faster RCNN | YOLOX、YOLOv8、FCOS |

表中对比两类设计。YOLOv8 / YOLO11 的头同时采用解耦头 + Anchor-Free + TaskAligned 分配 + DFL
分布式回归，见 [YOLO 系列](0053_ML_Tasks_Image_Detection_YOLO.md)。

## Reference

  - [Ge et al., YOLOX: Exceeding YOLO Series
    in 2021](https://arxiv.org/abs/2107.08430)
  - [Feng et al., TOOD: Task-aligned One-stage Object
    Detection](https://arxiv.org/abs/2108.07755)
