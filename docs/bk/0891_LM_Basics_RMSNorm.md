-----

| Title     | LM Basics RMSNorm                                     |
| --------- | ----------------------------------------------------- |
| Created @ | `2026-12-02T10:17:55Z`                                |
| Updated @ | `2026-12-02T10:17:55Z`                                |
| Labels    | \`\`                                                  |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/891) |

-----

# RMSNorm

**RMSNorm**（Root Mean Square Layer Normalization，Zhang & Sennrich 2019）是
LayerNorm 的简化版：**去掉均值中心化和偏置，只按均方根缩放**。它更快、更省，效果相当，是
LLaMA、Qwen、DeepSeek、Gemma 等现代大模型的标配。属于 [LM
RoadMap](0858_LM_RoadMap.md)，背景见
[残差连接与归一化](0888_LM_Basics_ResidualNorm.md)。

## 公式

$$ \\text{RMSNorm}(\\mathbf{x}) =
\\frac{\\mathbf{x}}{\\text{RMS}(\\mathbf{x})}\\odot \\mathbf{g},\\qquad
\\text{RMS}(\\mathbf{x})=\\sqrt{\\frac1d\\sum\_{i=1}^{d}x\_i^2+\\epsilon}
$$

其中：$\\mathbf{x}\\in\\mathbb{R}^d$ 是单个 token 的隐藏向量；$d$ 是隐藏维度；$\\epsilon$
是数值稳定小常数（如 $10^{-6}$）；$\\mathbf{g}\\in\\mathbb{R}^d$ 是可学习的缩放参数（初始化为
1）；$\\odot$ 是逐元素乘。对比 LayerNorm：

$$ \\text{LayerNorm}(\\mathbf{x}) =
\\frac{\\mathbf{x}-\\mu}{\\sqrt{\\sigma^2+\\epsilon}}\\odot\\boldsymbol\\gamma
+ \\boldsymbol\\beta $$

其中：$\\mu$、$\\sigma^2$ 是均值与方差；$\\boldsymbol\\gamma,\\boldsymbol\\beta$
是缩放与偏置。RMSNorm **不减均值（$\\mu$）、不加偏置（$\\beta$）**。

## 为什么可以去掉均值

假设：LayerNorm 的成功主要来自**缩放不变性**（re-scaling invariance），而非中心化（re-centering
invariance）。实验表明去掉均值后效果几乎不变，同时：

  - **计算更少**：不需要算均值，也少一次减法与偏置加法；
  - **参数更少**：没有 $\\beta$；
  - **速度提升**：论文报告训练速度提升约 7%–64%（取决于模型与实现）；
  - 与线性层无偏置的设计（现代 LLM 常见）风格一致。

## PyTorch 实现

``` python
import torch, torch.nn as nn
class RMSNorm(nn.Module):
    def __init__(self, d, eps=1e-6):
        super().__init__()
        self.eps = eps
        self.weight = nn.Parameter(torch.ones(d))
    def forward(self, x):
        dtype = x.dtype
        x = x.float()                                               # 在 FP32 中算均方，避免 BF16/FP16 精度问题
        x = x * torch.rsqrt(x.pow(2).mean(-1, keepdim=True) + self.eps)
        return (self.weight * x).to(dtype)                         # 再转回原精度
```

实现细节：

  - **用 FP32 计算归一化**再转回低精度，是 LLaMA 实现的约定；Gemma 的 RMSNorm 缩放写成 `(1 +
    weight)`，注意区分；
  - 融合算子：`torch.compile` / Triton / FlashAttention 配套的 fused RMSNorm（如
    `apex`、`flash-attn` 的实现）可减少显存读写，见 [算子融合与
    Triton](1029_MO_Compile_Triton.md)；
  - RMSNorm 是**访存受限**算子，融合收益大。

## 与 LayerNorm 的对比

| 维度          | LayerNorm                   | RMSNorm                             |
| ----------- | --------------------------- | ----------------------------------- |
| 均值中心化       | 有                           | 无                                   |
| 偏置 $\\beta$ | 有                           | 无                                   |
| 参数          | $2d$                        | $d$                                 |
| 计算量         | 均值 + 方差 + 缩放 + 偏置           | 仅均方 + 缩放                            |
| 质量          | 基准                          | 相当（多数大模型验证）                         |
| 使用          | BERT、GPT-2/3、早期 Transformer | LLaMA、Qwen、DeepSeek、Mistral、Gemma 等 |

表中三列：维度、LayerNorm、RMSNorm。

## 相关变体与应用

  - **QK-Norm**：对 Q、K 做 RMSNorm，防止注意力 logits 过大，见 [Train
    Stability](0831_LM_Train_Stability.md)；
  - **Pre-Norm 位置**：与 Pre-LN 结合，见 [Pre-LN 与
    Post-LN](0890_LM_Basics_PreLN.md)；
  - **量化友好性**：归一化权重常与相邻线性层**融合**（把 $\\mathbf{g}$
    折叠进下一层权重）用于推理，减少算子；SmoothQuant、AWQ
    利用此类融合，见 [SmoothQuant](1012_MO_Quantization_LLM_SmoothQuant.md)；
  - **OpenVINO / ONNX**：RMSNorm 往往被分解为若干基础算子，部署时融合成一个，见 [OpenVINO
    算子融合](0563_Tools_OV_MO_Fusion.md)。

## Reference

  - [Root Mean Square Layer
    Normalization](https://arxiv.org/abs/1910.07467)
  - [LLaMA](https://arxiv.org/abs/2302.13971)
  - [Gemma Technical Report](https://arxiv.org/abs/2403.08295)
