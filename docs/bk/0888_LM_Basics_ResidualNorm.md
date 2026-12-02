-----

| Title     | LM Basics ResidualNorm                                |
| --------- | ----------------------------------------------------- |
| Created @ | `2026-12-02T10:17:34Z`                                |
| Updated @ | `2026-12-02T13:20:28Z`                                |
| Labels    | \`\`                                                  |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/888) |

-----

# 残差连接与归一化

Transformer 能堆到几十甚至上百层而稳定训练，离不开两个"稳定器"：**残差连接（Residual Connection）** 和
**归一化（Normalization）**。属于 [LM RoadMap](0858_LM_RoadMap.md)，具体变体见 [Pre-LN
与
Post-LN](0890_LM_Basics_PreLN.md)、[RMSNorm](0891_LM_Basics_RMSNorm.md)。

## 残差连接

每个子层的输出与其输入相加：

$$ \\mathbf{y} = \\mathbf{x} + F(\\mathbf{x}) $$

其中：$\\mathbf{x}$ 是子层输入；$F$ 是子层变换（注意力或 FFN）；$\\mathbf{y}$
是输出。**直接把输入"抄近路"传到输出**。

作用：

1.  **缓解梯度消失**：反向传播时梯度可以沿恒等路径直接回传：

$$ \\frac{\\partial \\mathbf{y}}{\\partial \\mathbf{x}} = \\mathbf{I} +
\\frac{\\partial F}{\\partial \\mathbf{x}} $$

其中：$\\mathbf{I}$ 是单位矩阵，保证即使 $\\partial F/\\partial \\mathbf{x}$
很小，梯度也不会衰减为 0； 2. **让网络学"增量"**：每层只需学习对输入的修正量，更易优化； 3.
**信息流通**：低层特征可直接传到高层； 4. 观点：残差流（residual
stream）是模型内部的"主干总线"，各层读写其中的信息（可解释性研究的核心视角，见
[可解释性与可追溯](1161_LM_Safety_Interpretability.md)）。

## 归一化

深层网络中激活值的分布会漂移，导致训练不稳定。归一化把每个 token 的特征向量重新缩放：

$$ \\text{LayerNorm}(\\mathbf{x}) = \\gamma \\odot
\\frac{\\mathbf{x}-\\mu}{\\sqrt{\\sigma^2+\\epsilon}} + \\beta,\\quad
\\mu=\\frac1d\\sum\_i x\_i,\\ \\sigma^2=\\frac1d\\sum\_i(x\_i-\\mu)^2 $$

其中：$d$ 是隐藏维度；$\\mu$、$\\sigma^2$ 是该 token 特征的均值和方差；$\\epsilon$
是防止除零的小常数；$\\gamma$、$\\beta$ 是可学习的缩放和偏移。

### 为什么 Transformer 用 LayerNorm 而不是 BatchNorm

| 方面       | BatchNorm     | LayerNorm         |
| -------- | ------------- | ----------------- |
| 统计维度     | 跨**批次**（同一特征） | 跨**特征**（同一 token） |
| 变长序列     | 不友好（填充影响统计）   | 友好                |
| 小批量 / 推理 | 依赖批统计，小批量不稳   | 不依赖批大小，训练推理一致     |
| 并行与分布式   | 需同步统计         | 无需                |

表中三列：方面、BatchNorm、LayerNorm。

### 常见变体

  - **LayerNorm**：减均值除标准差，含 $\\gamma,\\beta$；
  - **RMSNorm**：只除以均方根、不减均值、无偏置，更快更省，现代 LLM 主流，见
    [RMSNorm](0891_LM_Basics_RMSNorm.md)；
  - **QK-Norm**：对 Q、K 归一化，稳定大规模训练，见 [Train
    Stability](0831_LM_Train_Stability.md)；
  - **DeepNorm / 缩放残差**：训练超深网络。

## 在 Transformer 块中的位置

``` mermaid
flowchart LR
    X["输入 x"] --> N1["Norm"] --> A["多头注意力"] --> ADD1(("+"))
    X --> ADD1
    ADD1 --> N2["Norm"] --> F["FFN"] --> ADD2(("+"))
    ADD1 --> ADD2
    ADD2 --> Y["输出"]
```

图中：这是 **Pre-LN** 排布：每个子层前先归一化，子层输出与原输入相加（残差）。现代大模型几乎都用
Pre-LN，因为训练更稳定，对比见 [Pre-LN 与
Post-LN](0890_LM_Basics_PreLN.md)。

## 实现要点

``` python
import torch, torch.nn as nn
class Block(nn.Module):
    def __init__(self, d, attn, ffn):
        super().__init__()
        self.n1, self.n2 = nn.LayerNorm(d), nn.LayerNorm(d)     # 大模型常用 RMSNorm
        self.attn, self.ffn = attn, ffn
    def forward(self, x):
        x = x + self.attn(self.n1(x))      # 残差 1
        x = x + self.ffn(self.n2(x))       # 残差 2
        return x
```

  - 残差相加处**精度敏感**：混合精度训练时残差流常保留 FP32 / BF16，见 [混合精度 FP16
    BF16](0916_LM_Basics_MixedPrecision.md)；
  - 初始化：把残差分支输出层的权重按 $1/\\sqrt{2L}$ 缩小（GPT-2 做法），防止深度叠加后方差增大。

## Reference

  - [Deep Residual Learning for Image
    Recognition](https://arxiv.org/abs/1512.03385)
  - [Layer Normalization](https://arxiv.org/abs/1607.06450)
  - [Root Mean Square Layer
    Normalization](https://arxiv.org/abs/1910.07467)
