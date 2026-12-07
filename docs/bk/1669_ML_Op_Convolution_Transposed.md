-----

| Title     | ML Op Convolution Transposed                           |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-07T14:19:18Z`                                 |
| Updated @ | `2026-12-07T14:56:03Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1669) |

-----

# 转置卷积与上采样

分割、生成、超分等任务需要把低分辨率特征图恢复为高分辨率。常用的上采样方式有插值、转置卷积和像素重排。

## 转置卷积

转置卷积（Transposed Convolution，常被误称 deconvolution）是卷积的“反向”：卷积把 $H\\times W$
映射到更小尺寸；转置卷积把小图映射回大图。

输出尺寸：

$$ H\_{out}=(H\_{in}-1),s-2p+d(k-1)+p\_{out}+1 $$

其中：

  - $H\_{in}$：输入尺寸；$s$：步长；$p$：填充；$k$：核大小；$d$：空洞率
  - $p\_{out}$：输出补充（output\_padding），用于消除尺寸歧义

例：$k=4,s=2,p=1$ 时输出恰为输入的 2 倍。

直观做法：输入的每个像素乘以核，按步长 $s$ 把结果叠加到输出上。从矩阵角度看，它等价于卷积矩阵 $C$ 的转置 $C^{\\top}$。

## 棋盘格伪影

当核大小不能被步长整除（如 $k=3,s=2$）时，输出不同位置被核覆盖的次数不同，产生棋盘状伪影。解决：

  - 选 $k$ 为 $s$ 的整数倍（如 $k=4,s=2$）。
  - 改用“最近邻/双线性插值 + 3×3 卷积”，上采样与特征变换解耦，通常更干净（见
    [插值](1640_Media_Image_Interpolation.md)）。

## 其他上采样方式

| 方式                | 参数      | 特点                   |
| ----------------- | ------- | -------------------- |
| 最近邻 / 双线性插值       | 无       | 简单稳定，没有伪影，需后接卷积      |
| 转置卷积              | 有       | 可学习，易出现棋盘格           |
| 像素重排 PixelShuffle | 无（前接卷积） | 把通道重排成空间，超分常用（ESPCN） |
| 反池化 Unpooling     | 无       | 记录最大值位置（SegNet）      |
| CARAFE / DySample | 有       | 内容感知的动态上采样           |

表中对比各方式。分割中的 [FCN](0160_ML_Tasks_Image_Segmentation_FCN.md)
用转置卷积，[UNet](0161_ML_Tasks_Image_Segmentation_UNet.md)
也可以用它或双线性上采样加卷积，超分见 [SRCNN 到
ESRGAN](1707_ML_Tasks_Image_SuperResolution.md)。

## 代码

``` python
import torch.nn as nn
up1 = nn.ConvTranspose2d(64, 32, kernel_size=4, stride=2, padding=1)   # 尺寸 x2
up2 = nn.Sequential(nn.Upsample(scale_factor=2, mode="bilinear", align_corners=False),
                    nn.Conv2d(64, 32, 3, padding=1))
up3 = nn.Sequential(nn.Conv2d(64, 32 * 4, 3, padding=1), nn.PixelShuffle(2))
```

三种写法都是 2 倍上采样；部署时转置卷积在某些推理后端支持较差，改用插值加卷积更易移植。

## Reference

  - [Dumoulin & Visin, A guide to convolution arithmetic for deep
    learning](https://arxiv.org/abs/1603.07285)
  - [Odena et al., Deconvolution and Checkerboard
    Artifacts](https://distill.pub/2016/deconv-checkerboard/)
  - [Shi et al., Real-Time Single Image Super-Resolution
    (PixelShuffle)](https://arxiv.org/abs/1609.05158)
