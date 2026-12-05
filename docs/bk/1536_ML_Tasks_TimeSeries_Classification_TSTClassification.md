-----

| Title     | ML Tasks TimeSeries Classification TSTClassification   |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T05:06:42Z`                                 |
| Updated @ | `2026-12-05T05:06:42Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1536) |

-----

# Transformer 分类 TST

把 Transformer 用于时序分类的代表工作是 **TST**（Time Series Transformer，Zerveas 等，KDD
2021）：一个**仅编码器**的 Transformer，加上**可学习位置编码**与**批归一化**（替代 LayerNorm），输出经
**展平 + 线性分类头**。它既支持**有监督**训练，也支持**掩码重构预训练**（见 [掩码预训练
TST](1480_ML_Tasks_TimeSeries_Generative_MaskedPretrainTST.md)）。结果显示：在多变量分类上与强基线相当，并在预训练+微调时有明显提升，但**在小数据上不一定优于
ROCKET 或 InceptionTime**。

## 结构要点

| 设计   | 说明                                                        |
| ---- | --------------------------------------------------------- |
| 输入嵌入 | 每个时间步的 $C$ 维向量线性投影到 $d$ 维                                 |
| 位置编码 | **可学习**位置编码，比固定正弦更适合时序                                    |
| 归一化  | **BatchNorm** 代替 LayerNorm：时序各样本幅度差异大，BN 在批内归一化效果更好（论文观察） |
| 输出   | 编码器输出 $(T\\times d)$ 展平后做线性分类，保留位置信息                      |

多头注意力与位置编码的基本形式：

$$
\\mathrm{Attn}(Q,K,V)=\\mathrm{softmax}\\Bigl(\\frac{QK^{\\top}}{\\sqrt{d\_k}}\\Bigr)V,\\qquad
Z\_0=\\mathrm{Linear}(X)+P,\\qquad \\hat
y=\\mathrm{softmax}\\bigl(W,\\mathrm{vec}(Z\_L)+b\\bigr) $$

其中：

  - $X\\in\\mathbb{R}^{T\\times C}$：输入序列；$P\\in\\mathbb{R}^{T\\times
    d}$：可学习位置编码；$Z\_L$：第 $L$ 层编码器输出
  - $\\mathrm{vec}(\\cdot)$：把 $T\\times d$ 矩阵展平为向量；$W,b$：分类头参数
  - 展平使分类头参数量与序列长度成正比，因此对很长的序列需先 patch 化或池化

## 使用经验

1.  **小数据上容易过拟合**：Transformer 缺少卷积的平移不变归纳偏置，数据少时更依赖**预训练**与**数据增强**，见
    [分类数据增强](1542_ML_Tasks_TimeSeries_Classification_Augmentation.md)、[预训练迁移分类](1540_ML_Tasks_TimeSeries_Classification_PretrainTransfer.md)。
2.  对长序列用 **patch 化**（如 PatchTST 式）降低复杂度，见
    [PatchTST](0638_ML_Tasks_TimeSeries_Deep_PatchTST.md)。
3.  与 CNN 对比时用统一的训练预算与种子，见 [InceptionTime 与 ResNet
    分类](1535_ML_Tasks_TimeSeries_Classification_InceptionResNet.md)、[随机种子与方差评估](1449_ML_Tasks_TimeSeries_Deep_SeedVariance.md)。
4.  通用模型（[TimesNet](0631_ML_Tasks_TimeSeries_Deep_TimesNet.md)、[MOMENT](0659_ML_Tasks_TimeSeries_Foundation_MOMENT.md)）也提供分类头，可作为基线。

## Reference

  - Zerveas et al., *A Transformer-based Framework for Multivariate Time
    Series Representation Learning*, KDD 2021
  - Vaswani et al., *Attention Is All You Need*, NeurIPS 2017
  - Wu et al., *TimesNet*, ICLR 2023
