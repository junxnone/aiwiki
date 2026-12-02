-----

| Title     | LM Basics GPT                                         |
| --------- | ----------------------------------------------------- |
| Created @ | `2026-12-02T10:18:05Z`                                |
| Updated @ | `2026-12-02T13:20:43Z`                                |
| Labels    | \`\`                                                  |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/894) |

-----

# Decoder-only GPT

**Decoder-only** 是当今大语言模型的主流结构：只保留 Transformer
的解码器，使用**因果自注意力**，以**自回归**方式逐 token
生成。GPT、LLaMA、Qwen、DeepSeek、Mistral 等都属此类。属于 [LM
RoadMap](0858_LM_RoadMap.md)，演进见 [GPT
系列演进](0861_LM_Intro_GPTEvolution.md)，结构对比见 [Encoder 与 Decoder
架构](0887_LM_Basics_EncoderDecoder.md)。

## 整体结构

``` mermaid
flowchart TB
    T["输入 token ids"] --> E["Token Embedding"]
    E --> B1["Decoder Block × L"]
    subgraph B1[Decoder Block 重复 L 次]
      N1["RMSNorm"] --> A["因果多头自注意力 (RoPE, GQA)"] --> R1(("+"))
      R1 --> N2["RMSNorm"] --> F["FFN (SwiGLU)"] --> R2(("+"))
    end
    B1 --> FN["最终 RMSNorm"] --> H["LM Head 线性层 (词表大小)"] --> P["softmax → 下一 token 概率"]
```

图中：token 经 Embedding 后通过 $L$ 个相同的 Decoder Block（Pre-Norm + 因果注意力 + FFN +
残差），最后经过归一化和输出头得到词表上的概率分布。输出头的权重常与输入 Embedding **共享**（weight
tying，小模型常见）。

## 一个 Block 里发生什么

1.  **归一化**（见 [RMSNorm](0891_LM_Basics_RMSNorm.md)）；
2.  **因果自注意力**：每个 token 只看自己和左边的 token，加入 RoPE 位置信息，见 [RoPE 与
    ALiBi](0896_LM_Basics_RoPE.md)；用 GQA 减少 KV 头，见 [MQA 与
    GQA](0897_LM_Basics_GQA.md)；
3.  **残差相加**；
4.  **FFN**（SwiGLU），见 [FFN 与 SwiGLU](0889_LM_Basics_FFNSwiGLU.md)；
5.  **残差相加**。

## 训练与生成

**训练**：teacher forcing，一次前向并行计算所有位置的下一 token 预测，损失为交叉熵，见
[自回归语言建模](0902_LM_Basics_Autoregressive.md)：

$$ \\mathcal{L} = -\\frac{1}{T}\\sum\_{t=1}^{T}\\log
p\_\\theta(x\_t\\mid x\_{\<t}) $$

其中：$T$ 是序列长度；$x\_{\<t}$ 是前 $t-1$ 个 token；训练时因果掩码保证位置 $t$ 看不到未来。

**生成**：逐 token 采样——每步把新 token 追加到输入再预测下一个；利用 **KV Cache** 缓存历史的
K、V，避免重复计算，见 [Infer KVCache](0838_LM_Infer_KVCache.md)；分为
**Prefill**（并行处理提示）与 **Decode**（逐 token）两个阶段，见 [Prefill 与
Decode](0993_LM_Infer_PrefillDecode.md)。

## 超参数一览（以 LLaMA-7B 类为例）

| 参数               | 典型值                                       | 说明                                        |
| ---------------- | ----------------------------------------- | ----------------------------------------- |
| 层数 $L$           | 32                                        | 深度                                        |
| 隐藏维度 $d$         | 4096                                      | 每个 token 的向量宽度                            |
| 注意力头数 $h$        | 32                                        | 多头；GQA 时 KV 头数更少                          |
| 头维度              | 128                                       | $d/h$                                     |
| FFN 宽度 $d\_{ff}$ | 11008                                     | 约 $\\frac83 d$                            |
| 词表大小 $V$         | 32000（LLaMA-2）/ 128K（LLaMA-3）/ 150K（Qwen） | 影响 Embedding 与输出头                         |
| 上下文长度            | 4K–128K+                                  | 取决于训练与 RoPE 缩放                            |
| 参数量              | $\\approx 12Ld^2 + 2Vd$                   | 见 [参数量计算公式](0911_LM_Basics_ParamCount.md) |

表中三列：参数、典型值、说明。

## 变体与改进方向

  - **注意力**：GQA / MQA / MLA 降低 KV Cache，滑动窗口 / 稀疏注意力降低长上下文成本，见 [MLA
    多头潜在注意力](0898_LM_Basics_MLA.md)、[滑动窗口注意力](0899_LM_Basics_SlidingWindow.md)；
  - **FFN**：MoE 提高参数量而不增加每 token 计算，见 [Train MoE](0828_LM_Train_MoE.md)；
  - **位置编码**：RoPE + 长度外推（YaRN、NTK），见 [Train
    LongContext](0829_LM_Train_LongContext.md)；
  - **多 Token 预测**：见 [多 Token
    预测](1175_LM_Frontier_MultiTokenPrediction.md)；
  - **非 Transformer 替代**：Mamba、RWKV 等，见 [Mamba
    与状态空间模型](1169_LM_Frontier_Mamba.md)。

## 一个极简实现（示意）

``` python
import torch, torch.nn as nn, torch.nn.functional as F
class TinyGPT(nn.Module):
    def __init__(self, V, d=256, L=4, h=4, T=256):
        super().__init__()
        self.tok, self.pos = nn.Embedding(V, d), nn.Embedding(T, d)
        layer = nn.TransformerEncoderLayer(d, h, 4*d, batch_first=True, norm_first=True)     # 配合因果掩码即 Decoder-only
        self.blocks = nn.TransformerEncoder(layer, L)
        self.ln, self.head = nn.LayerNorm(d), nn.Linear(d, V, bias=False)
    def forward(self, idx):
        B, T = idx.shape
        x = self.tok(idx) + self.pos(torch.arange(T, device=idx.device))
        mask = torch.triu(torch.full((T, T), float("-inf"), device=idx.device), 1)           # 因果掩码
        return self.head(self.ln(self.blocks(x, mask=mask)))
```

完整可训练的小实现参考 Karpathy 的 nanoGPT。

## Reference

  - [Improving Language Understanding by Generative
    Pre-Training](https://cdn.openai.com/research-covers/language-unsupervised/language_understanding_paper.pdf)
  - [LLaMA](https://arxiv.org/abs/2302.13971)
  - [nanoGPT](https://github.com/karpathy/nanoGPT)
