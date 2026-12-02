-----

| Title     | LM Basics FFNSwiGLU                                   |
| --------- | ----------------------------------------------------- |
| Created @ | `2026-12-02T10:17:38Z`                                |
| Updated @ | `2026-12-02T10:17:38Z`                                |
| Labels    | \`\`                                                  |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/889) |

-----

# FFN 与 SwiGLU

Transformer 每层除了注意力，还有一个**前馈网络（FFN, Feed-Forward Network）**，它占了模型约 **2/3
的参数**。现代大模型把原始的 ReLU/GELU FFN 换成了门控结构 **SwiGLU**。属于 [LM
RoadMap](0858_LM_RoadMap.md)，激活函数见 [GELU Swish
激活函数](0892_LM_Basics_Activation.md)。

## 标准 FFN

对每个 token 独立做两层线性变换，中间夹一个非线性：

$$ \\text{FFN}(\\mathbf{x}) = W\_2,\\sigma(W\_1 \\mathbf{x} +
\\mathbf{b}\_1) + \\mathbf{b}\_2 $$

其中：$\\mathbf{x}\\in\\mathbb{R}^{d}$ 是 token
隐藏向量；$W\_1\\in\\mathbb{R}^{d\_{ff}\\times d}$ 把维度**升到**
$d\_{ff}$（通常 $4d$）；$\\sigma$ 是激活（ReLU /
GELU）；$W\_2\\in\\mathbb{R}^{d\\times d\_{ff}}$ 再**降回** $d$。

直觉：注意力在 token 之间**混合信息**；FFN 在每个 token
内部**加工信息**，并被认为是模型存储**事实知识**的主要位置（key-value
记忆，Geva 等 2021）：$W\_1$ 的行像"键"（匹配某种模式），$W\_2$ 的列像"值"（写入对应信息）。

参数量：两个矩阵共 $2,d,d\_{ff} = 8d^2$（当 $d\_{ff}=4d$），而注意力 QKVO 是 $4d^2$，所以 FFN
占大头，见 [参数量计算公式](0911_LM_Basics_ParamCount.md)。

## GLU 门控与 SwiGLU

**GLU**（Gated Linear Unit，Dauphin
2016）引入**门控**：一路是内容，一路是"开关"，逐元素相乘。Shazeer（2020）提出用
Swish 作门控激活的 **SwiGLU**，质量优于 GELU：

$$ \\text{SwiGLU}(\\mathbf{x}) = \\big(\\text{Swish}(W\_g\\mathbf{x})
\\odot (W\_u\\mathbf{x})\\big),W\_d,\\qquad
\\text{Swish}(z)=z\\cdot\\sigma(z) $$

其中：$W\_g$ 是\*\*门（gate）**投影，$W\_u$ 是**上（up）**投影，两者都把 $d$ 升到
$d\_{ff}$；$\\odot$ 是逐元素乘；$W\_d$ 是**下（down）\*\*投影把维度降回
$d$；$\\sigma(z)=1/(1+e^{-z})$ 是 sigmoid。

``` mermaid
flowchart LR
    X["x (d)"] --> G["W_gate"] --> S["Swish"] --> M(("×"))
    X --> U["W_up"] --> M
    M --> D["W_down"] --> Y["y (d)"]
```

图中：同一个输入经过两条升维路径，其中一路过 Swish 作为"门"，与另一路逐元素相乘后再降维——门控让网络能**有选择地放行**特征。

## 参数量与 $d\_{ff}$ 的选择

SwiGLU 有三个矩阵（$W\_g,W\_u,W\_d$），参数量是 $3,d,d\_{ff}$。为了与标准
FFN（$8d^2$）保持相同参数预算，隐藏宽度缩小为
$d\_{ff}\\approx\\frac{8}{3}d$，再对齐到 256 的倍数：

| 模型        | $d$  | $d\_{ff}$ | 比例                 |
| --------- | ---- | --------- | ------------------ |
| LLaMA-7B  | 4096 | 11008     | 约 2.69             |
| LLaMA-13B | 5120 | 13824     | 约 2.7              |
| LLaMA-70B | 8192 | 28672     | 3.5（配合 GQA 重新分配参数） |

表中四列：模型、$d$、$d\_{ff}$、比例（$d\_{ff}/d$）。

## PyTorch 实现

``` python
import torch, torch.nn as nn, torch.nn.functional as F
class SwiGLU(nn.Module):
    def __init__(self, d, d_ff):
        super().__init__()
        self.gate = nn.Linear(d, d_ff, bias=False)
        self.up   = nn.Linear(d, d_ff, bias=False)
        self.down = nn.Linear(d_ff, d, bias=False)
    def forward(self, x):
        return self.down(F.silu(self.gate(x)) * self.up(x))     # silu 即 Swish(β=1)
```

现代大模型的线性层多数**不带偏置**，节省参数且训练更稳。

## 变体与相关

  - **GeGLU**（GELU 作门）、**ReGLU**：同类门控；
  - **MoE-FFN**：把一个 FFN 换成多个"专家"，每个 token 只激活其中少数，见 [Train
    MoE](0828_LM_Train_MoE.md)；
  - **FFN 剪枝 / 稀疏**：FFN 激活天然稀疏（ReLU 时），可用于加速，见
    [稀疏注意力](1021_LM_Compress_SparseAttention.md)；
  - 推理算力：FFN 的矩阵乘是 **Prefill** 阶段的主要计算，见 [Prefill 与
    Decode](0982_LM_Infer_PrefillDecode.md)。

## Reference

  - [GLU Variants Improve Transformer](https://arxiv.org/abs/2002.05202)
  - [Transformer Feed-Forward Layers Are Key-Value
    Memories](https://arxiv.org/abs/2012.14913)
  - [LLaMA: Open and Efficient Foundation Language
    Models](https://arxiv.org/abs/2302.13971)
