-----

| Title     | ML Transformer Swin                                    |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-07T14:20:42Z`                                 |
| Updated @ | `2026-12-07T14:56:23Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1674) |

-----

# Swin Transformer

[ViT](0223_ML_Transformer_ViT.md) 的全局自注意力复杂度与 token
数平方相关，且只输出单一尺度特征，不便用于检测、分割。Swin
Transformer（Liu 等，ICCV 2021 最佳论文）通过窗口注意力和层级结构，使 Transformer 成为通用视觉骨干。

## 窗口注意力

把特征图划分为不重叠的 $M\\times M$ 窗口（默认 $M=7$），只在窗口内做自注意力。对 $h\\times w$ 个 patch：

$$ \\Omega(\\text{MSA})=4hwC^2+2(hw)^2C,\\qquad
\\Omega(\\text{W-MSA})=4hwC^2+2M^2hwC $$

其中：

  - $C$：通道数；$h,w$：特征图高宽（以 patch 为单位）；$M$：窗口边长
  - 全局 MSA 的第二项与 $(hw)^2$ 成正比，窗口 W-MSA 的第二项与 $hw$ 成线性关系，因此复杂度对图像大小线性

## 移位窗口

窗口之间互不交流，需要引入跨窗口连接。连续的两个 Block 交替使用：

``` mermaid
flowchart LR
    A[Block l: W-MSA 规则窗口] --> B[Block l+1: SW-MSA 窗口移位 M/2]
```

图中：下一层把窗口划分向右下平移 $\\lfloor M/2\\rfloor$ 个 patch，使上一层相邻窗口的 patch
落入同一个新窗口，从而实现窗口间信息交互。

为避免移位后窗口数量增加、大小不一，Swin 采用循环移位（cyclic shift）并配合注意力掩码，使计算量保持不变。

相对位置偏置：在注意力中加入可学习的偏置 $B$：

$$
\\text{Attention}(Q,K,V)=\\text{SoftMax}\!\\left(\\frac{QK^{\\top}}{\\sqrt
d}+B\\right)V $$

其中 $Q,K,V$ 为查询、键、值，$d$ 为头维度，$B\\in\\mathbb{R}^{M^2\\times M^2}$
取自一个参数表，依据 patch 间的相对位置索引。

## 层级特征

``` mermaid
flowchart LR
    I[输入 HxWx3] --> S1["Stage1: H/4 x W/4, C"]
    S1 --> S2["Stage2: H/8, 2C"]
    S2 --> S3["Stage3: H/16, 4C"]
    S3 --> S4["Stage4: H/32, 8C"]
```

图中：四个阶段，每阶段末通过 Patch Merging（相邻 2×2 patch 拼接再线性投影，通道翻倍、分辨率减半）下采样，得到
1/4、1/8、1/16、1/32 的金字塔特征。

这与 CNN 的特征金字塔完全对应，因此可以直接接
[FPN](0803_ML_Tasks_Image_Detection_FPN.md)、UperNet、Mask R-CNN 等下游结构。

## 下游表现与比较

| 模型   | 结构         | 对下游任务                                    |
| ---- | ---------- | ---------------------------------------- |
| ViT  | 单尺度、全局注意力  | 需要额外设计才能用于密集预测                           |
| DeiT | 同 ViT，改进训练 | 同上，见 [DeiT](0253_ML_Transformer_DeiT.md) |
| Swin | 多尺度、窗口注意力  | 开箱即用，COCO / ADE20K 刷新当时记录                |

表中说明 Swin 的核心价值：把 CNN 的层级先验（局部性、多尺度）带回 Transformer。变体：Swin-T/S/B/L，Swin
V2 解决大分辨率训练的稳定性问题。与卷积对应的
[ConvNeXt](1671_ML_Tasks_Image_Classification_ConvNeXt.md)
则显示：这些设计带来的收益相当一部分可以由纯卷积获得。

## Reference

  - [Liu et al., Swin Transformer](https://arxiv.org/abs/2103.14030)
  - [Liu et al., Swin Transformer V2](https://arxiv.org/abs/2111.09883)
  - [Vision Transformer 总览](0226_ML_Transformer_Vision.md)
