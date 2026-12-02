-----

| Title     | LM Basics GQA                                         |
| --------- | ----------------------------------------------------- |
| Created @ | `2026-12-02T10:18:15Z`                                |
| Updated @ | `2026-12-02T13:20:50Z`                                |
| Labels    | \`\`                                                  |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/897) |

-----

# MQA 与 GQA

自回归推理时，每个 token 要读取全部历史的 K、V（KV Cache）。标准多头注意力（MHA）的 KV Cache
很大，成为长上下文与高并发的瓶颈。**MQA**（Multi-Query Attention）与
**GQA**（Grouped-Query Attention）通过**让多个查询头共享 K/V 头**来缩小 KV Cache。属于 [LM
RoadMap](0858_LM_RoadMap.md)，MHA 见 [MHA
多头注意力](0500_ML_Attention_MHA.md)，KV 占用见 [KV
的内存占用计算](0901_LM_Basics_KVMemory.md)。

## 三种形态

``` mermaid
flowchart LR
    subgraph MHA[MHA：每个 Q 头有独立 K V 头]
      q1[Q1]-->k1[KV1]
      q2[Q2]-->k2[KV2]
      q3[Q3]-->k3[KV3]
      q4[Q4]-->k4[KV4]
    end
    subgraph GQA[GQA：Q 头分组，组内共享 KV]
      g1[Q1 Q2]-->gk1[KV1]
      g2[Q3 Q4]-->gk2[KV2]
    end
    subgraph MQA[MQA：所有 Q 头共享一组 KV]
      m1[Q1 Q2 Q3 Q4]-->mk[KV]
    end
```

图中：MHA 的 $h$ 个 Q 头对应 $h$ 个 KV 头；GQA 把 Q 头分成 $g$ 组，每组共享 1 个 KV 头（KV 头数
$=g$）；MQA 是 $g=1$ 的极端——所有 Q 头共享唯一的 KV 头。

## KV Cache 大小

每层、每 token 的 KV Cache 元素数（K 与 V 各一份）：

$$ \\text{KV per token per layer} = 2 \\times n\_{kv}\\times d\_{head}
$$

其中：$n\_{kv}$ 是 KV 头数；$d\_{head}$ 是头维度。整个模型：

$$ \\text{KV Cache bytes} = 2,L,n\_{kv},d\_{head},T,B,b $$

其中：$L$ 是层数；$T$ 是序列长度；$B$ 是批大小（并发数）；$b$ 是每元素字节数（FP16 为 2）。**KV Cache 与
$n\_{kv}$ 成正比**，所以 MQA / GQA 直接把它压缩为 MHA 的 $n\_{kv}/h$。

例（LLaMA-2-70B：$L=80,h=64,d\_{head}=128$，序列 4096，FP16）：MHA 约
$2\\times80\\times64\\times128\\times4096\\times2\\approx 10.7\\
\\text{GB}$/序列；GQA（$n\_{kv}=8$）仅约 **1.3 GB**，同显存下可服务约 8 倍并发。

## 对比

| 方案      | KV 头数     | KV Cache      | 质量          | 代表                                                    |
| ------- | --------- | ------------- | ----------- | ----------------------------------------------------- |
| **MHA** | $h$       | 最大（基准 1×）     | 最好          | GPT-2/3、LLaMA-1、BERT                                  |
| **MQA** | 1         | $1/h$         | 略有下降，训练可能不稳 | PaLM、Falcon、StarCoder                                 |
| **GQA** | $g$（如 8）  | $g/h$         | 接近 MHA      | LLaMA-2 70B、LLaMA-3、Mistral、Qwen2+                    |
| **MLA** | 低秩压缩的潜在向量 | 更小（约 1/10 以内） | 接近 MHA      | DeepSeek-V2/V3，见 [MLA 多头潜在注意力](0898_LM_Basics_MLA.md) |

表中五列：方案、KV 头数、KV Cache、质量、代表。

## GQA 的实现

``` python
import torch, torch.nn.functional as F
def gqa(q, k, v, n_rep):
    # q: (B, H, T, D)；k, v: (B, G, T, D)，H = G * n_rep
    k = k.repeat_interleave(n_rep, dim=1)       # 把每个 KV 头复制给组内的 n_rep 个 Q 头
    v = v.repeat_interleave(n_rep, dim=1)
    return F.scaled_dot_product_attention(q, k, v, is_causal=True)     # 见 [SDPA]
```

实际高性能实现（FlashAttention、vLLM）**不会真的复制** K/V，而是在 kernel 内按索引共享，节省带宽，见
[FlashAttention](0999_LM_Infer_FlashAttention.md)。

## 从 MHA 转换为 GQA（Uptraining）

已有 MHA 模型可以转成 GQA（Ainslie 等 2023）：

1.  把同组的 KV 头**平均池化**为一个 KV 头；
2.  用原预训练约 **5%** 的算力继续训练（uptrain）恢复质量；
3.  效果优于直接训练 MQA，接近原 MHA。

## 对推理的好处

  - **显存**：KV Cache 缩小，同卡可支持更长上下文或更大批量；
  - **带宽**：Decode 阶段是访存受限，读取的 KV 更少，**延迟下降、吞吐上升**，见 [Roofline
    与访存瓶颈](0996_LM_Infer_MemoryBound.md)；
  - **张量并行**：KV 头数需能被并行度整除，或需复制 KV 头，注意 $n\_{kv}\\ge \\text{TP}$ 的限制，见
    [Infer Parallel](0836_LM_Infer_Parallel.md)；
  - 与 [KV Cache 压缩](1028_MO_Quantization_LLM_KVCompression.md)、[Prefix
    Cache](1002_LM_Infer_PrefixCache.md) 等技术可叠加。

## 设计经验

  - $g=8$ 是当前最普遍的选择（70B 级）；小模型常 $g=4$ 或 $g=h/4$；
  - 组数越少越省，但质量下降；MLA 提供更好的"质量—缓存"权衡；
  - 训练时 GQA 也略省参数与计算（K、V 投影更小）。

## Reference

  - [Fast Transformer Decoding: One Write-Head is All You Need
    (MQA)](https://arxiv.org/abs/1911.02150)
  - [GQA: Training Generalized Multi-Query Transformer
    Models](https://arxiv.org/abs/2305.13245)
  - [DeepSeek-V2 (MLA)](https://arxiv.org/abs/2405.04434)
