-----

| Title     | LM Basics RoPE                                        |
| --------- | ----------------------------------------------------- |
| Created @ | `2026-12-02T10:18:12Z`                                |
| Updated @ | `2026-12-02T10:18:12Z`                                |
| Labels    | \`\`                                                  |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/896) |

-----

# RoPE 与 ALiBi

自注意力本身**与位置无关**（置换不变），必须额外注入位置信息。现代大模型的两条主流路线是 **RoPE（旋转位置编码）** 和
**ALiBi（线性偏置注意力）**。属于 [LM RoadMap](0858_LM_RoadMap.md)，位置编码总览见
[位置编码](0213_ML_Attention_PE.md)。

## RoPE：旋转位置编码

**核心思想**（Su 等 2021）：不把位置向量**加**到 Embedding 上，而是在计算注意力前，把 Query 和 Key
按位置**旋转**一个角度，使得两个 token 的点积**只依赖它们的相对位置**。

对向量的每一对相邻维度 $(x\_{2i},x\_{2i+1})$，在位置 $m$ 处旋转角度 $m\\theta\_i$：

$$
R\_{m,i}\\begin{pmatrix}x\_{2i}\\x\_{2i+1}\\end{pmatrix}=\\begin{pmatrix}\\cos
m\\theta\_i & -\\sin m\\theta\_i\\ \\sin m\\theta\_i & \\cos
m\\theta\_i\\end{pmatrix}\\begin{pmatrix}x\_{2i}\\x\_{2i+1}\\end{pmatrix},\\qquad
\\theta\_i=\\text{base}^{-2i/d} $$

其中：$m$ 是 token 位置；$i$ 是第 $i$ 对维度；$d$ 是头维度；$\\text{base}$ 常取
10000（LLaMA-3 用 500000）；不同维度对用不同频率
$\\theta\_i$：低维频率高（捕捉近距离）、高维频率低（捕捉远距离）。

关键性质——旋转后的点积只含相对位置 $n-m$：

$$ \\langle R\_m \\mathbf q,\\ R\_n \\mathbf k\\rangle = \\mathbf
q^\\top R\_{n-m},\\mathbf k $$

其中：$\\mathbf q,\\mathbf k$ 是位置 $m,n$ 处的查询与键；$R\_{n-m}$ 是旋转
$(n-m)\\theta$ 的矩阵。所以注意力分数自然编码了**相对距离**，同时保留绝对位置的"外部形式"。

``` python
import torch
def rope(x, base=10000.0):                       # x: (B, T, H, D)
    B, T, H, D = x.shape
    pos = torch.arange(T, device=x.device)[:, None]
    freq = base ** (-torch.arange(0, D, 2, device=x.device) / D)    # θ_i
    ang = pos * freq                                                   # (T, D/2)
    cos, sin = ang.cos()[None, :, None, :], ang.sin()[None, :, None, :]
    x1, x2 = x[..., 0::2], x[..., 1::2]
    out = torch.stack([x1 * cos - x2 * sin, x1 * sin + x2 * cos], dim=-1)
    return out.flatten(-2)                                              # 对 Q、K 施加；V 不旋转
```

### 优点

  - 相对位置信息自然融入注意力，**不增加参数**；
  - 可对任意长度计算（理论上），便于长度外推与缩放；
  - 与 KV Cache 兼容：K 在写入缓存时已旋转，复用无需重算。

## 长度外推：RoPE 的缩放

直接把训练在 4K 的 RoPE 模型用于 32K，超出训练范围的位置角度会失真、性能崩溃。常用扩展方法（详见 [Train
LongContext](0829_LM_Train_LongContext.md)）：

| 方法              | 做法                                   |
| --------------- | ------------------------------------ |
| **位置插值（PI）**    | 把位置 $m$ 缩放为 $m/s$，使目标长度映射回训练范围，需少量微调 |
| **NTK-aware**   | 调大 base，高频少变、低频被拉伸，免训练即可扩展           |
| **YaRN**        | 对不同频率分段处理 + 注意力温度修正，效果好              |
| **Dynamic NTK** | 序列超过训练长度时动态调整                        |
| **LongRoPE**    | 搜索各维度最优缩放因子                          |

表中两列：方法、做法。

## ALiBi：线性偏置注意力

**ALiBi**（Press 等 2021）**不修改 Embedding 或
Q/K**，而是在注意力分数上加一个**与距离成正比的负偏置**：

$$ \\text{score}\_{ij} = \\frac{\\mathbf q\_i^\\top \\mathbf
k\_j}{\\sqrt{d}} - m\_h,(i-j),\\qquad j\\le i $$

其中：$i,j$ 是查询与键位置；$m\_h$ 是第 $h$ 个注意力头的斜率（固定、不学习，如
$2^{-8/H},2^{-16/H},\\dots$）；$i-j$
是距离。**距离越远惩罚越大**，让模型偏向近处；不同头斜率不同，兼顾近与远。

优点：**训练短、推理长**的外推能力强（无需额外参数）；实现简单。缺点：对远距离信息的**精确检索能力较弱**（距离惩罚强制衰减），在大规模模型上效果不及
RoPE，因此主流 LLM 选了 RoPE（BLOOM、MPT 用过 ALiBi）。

## 对比

| 维度         | 绝对位置（正弦 / 学习式）            | RoPE                        | ALiBi      |
| ---------- | ------------------------- | --------------------------- | ---------- |
| 注入位置       | 加到输入 Embedding            | 旋转 Q、K                      | 给注意力分数加偏置  |
| 编码内容       | 绝对位置                      | **相对位置**（旋转形式）              | 相对距离（线性惩罚） |
| 参数         | 学习式有参数                    | 无                           | 无          |
| 外推         | 差                         | 需缩放技术（YaRN 等）               | 较好         |
| 代表         | BERT、GPT-2、原始 Transformer | LLaMA、Qwen、DeepSeek、Mistral | BLOOM、MPT  |
| 与 KV Cache | 简单                        | 兼容                          | 兼容         |

表中四列：维度、绝对位置、RoPE、ALiBi。

## 其他方向

  - **NoPE**（无位置编码）：仅靠因果掩码也能隐式学到位置，在某些设置下有长度泛化优势；
  - **相对位置偏置（T5）**：可学习的分桶偏置，见 [Encoder-Decoder
    T5](0895_LM_Basics_T5.md)；
  - **多模态位置编码**：视觉的 2D / 3D RoPE（Qwen-VL 的 M-RoPE），见 [Qwen-VL 与
    InternVL](1108_LM_VLM_QwenVLInternVL.md)。

## Reference

  - [RoFormer: Enhanced Transformer with Rotary Position
    Embedding](https://arxiv.org/abs/2104.09864)
  - [Train Short, Test Long: Attention with Linear Biases
    (ALiBi)](https://arxiv.org/abs/2108.12409)
  - [YaRN: Efficient Context Window Extension of
    LLMs](https://arxiv.org/abs/2309.00071)
