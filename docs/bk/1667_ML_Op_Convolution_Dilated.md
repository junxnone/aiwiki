-----

| Title     | ML Op Convolution Dilated                              |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-07T14:19:10Z`                                 |
| Updated @ | `2026-12-07T14:55:53Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1667) |

-----

# 空洞卷积

空洞卷积（Dilated / Atrous
Convolution）在卷积核的元素之间插入空洞，不增加参数、不降低分辨率就能扩大感受野，在语义分割中被广泛采用。卷积基础见
[Convolution](0009_ML_Op_Convolution.md)。

## 定义

一维情形：

$$ y\[i\]=\\sum\_{k=1}^{K}x\[i+d\\cdot k\];w\[k\] $$

其中：

  - $x$：输入；$w$：长度为 $K$ 的卷积核；$y$：输出
  - $d$：空洞率（dilation rate），$d=1$ 即普通卷积

有效核大小 $k\_{eff}=K+(K-1)(d-1)$。例：3×3 卷积、$d=2$，覆盖 5×5 区域，但仍然只有 9 个参数。

## 为什么需要

语义分割要求高分辨率输出，同时又需要大感受野。传统做法是下采样扩大视野再上采样恢复，会丢失细节。空洞卷积保持特征图尺寸，同时扩大感受野：

| 方式             | 分辨率 | 感受野 | 参数 |
| -------------- | --- | --- | -- |
| 步长 2 下采样 + 3×3 | 减半  | 增大  | 不变 |
| 5×5 大核         | 不变  | 增大  | 增加 |
| 3×3，$d=2$      | 不变  | 增大  | 不变 |

表中展示空洞卷积在“分辨率不变且参数不变”下提升感受野，原理见
[感受野](1666_ML_Op_Convolution_ReceptiveField.md)。

## 应用

  - [Deeplab](0162_ML_Tasks_Image_Segmentation_Deeplab.md)
    系列：将骨干网络最后几个下采样改为空洞卷积（输出步长保持 8 或
    16）；ASPP 并联不同空洞率的卷积（如 6、12、18）捕获多尺度上下文。
  - WaveNet / TCN：一维因果空洞卷积，空洞率按 $1,2,4,8\\ldots$ 指数增长，感受野随层数指数增长，见
    TimeSeries 中的 TCN。
  - 目标检测中的 RFB、TridentNet 等增强感受野。

## 网格效应（Gridding）

连续堆叠相同空洞率（如全是 $d=2$）时，相邻输出只采样输入中的稀疏格点，大量像素从未参与计算，产生棋盘状空洞和信息丢失，也不利于小物体。

解决办法（HDC，混合空洞卷积）：

  - 一组连续层的空洞率应没有大于 1 的公约数，例如 $\[1,2,5\]$ 而不是 $\[2,4,8\]$。
  - 最大空洞率不超过核大小限制：$M\_i=\\max\[M\_{i+1}-2r\_i,\\
    M\_{i+1}-2(M\_{i+1}-r\_i),\\ r\_i\]$，使最后一层覆盖没有空洞。

## 代码

``` python
import torch.nn as nn
conv = nn.Conv2d(64, 64, kernel_size=3, padding=2, dilation=2)   # padding = dilation 保持尺寸
```

注意：`padding` 要等于 `dilation`（对 3×3）才能保持特征图尺寸不变。

## Reference

  - [Yu & Koltun, Multi-Scale Context Aggregation by Dilated
    Convolutions](https://arxiv.org/abs/1511.07122)
  - [Chen et al., DeepLab](https://arxiv.org/abs/1606.00915)
  - [Wang et al., Understanding Convolution for Semantic Segmentation
    (HDC)](https://arxiv.org/abs/1702.08502)
