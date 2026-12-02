-----

| Title     | LM Basics MLA                                         |
| --------- | ----------------------------------------------------- |
| Created @ | `2026-12-02T10:18:19Z`                                |
| Updated @ | `2026-12-02T10:18:19Z`                                |
| Labels    | \`\`                                                  |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/898) |

-----

# MLA 多头潜在注意力

**MLA**（Multi-head Latent Attention）由 DeepSeek-V2（2024）提出：不再缓存完整的
K、V，而是缓存它们的**低维潜在向量**，用时再还原。KV Cache 比 MHA 小一个数量级，同时保持甚至超过 MHA
的质量，是 DeepSeek-V2 / V3 / R1 低推理成本的关键。属于 [LM
RoadMap](0858_LM_RoadMap.md)，对比见 [MQA 与 GQA](0897_LM_Basics_GQA.md)。

## 动机

MHA 每个 token 每层要缓存 $2,n\_h,d\_h$ 个数；MQA/GQA 靠**减少 KV 头**压缩，但会损失表达能力。MLA
的思路：K、V 本身是高度冗余的，可以由一个**低秩的共享潜在向量** $\\mathbf{c}^{KV}$ 通过上投影得到，缓存
$\\mathbf{c}^{KV}$ 即可。

## 核心公式

对隐藏状态 $\\mathbf{h}\_t$：

$$ \\mathbf{c}\_t^{KV} = W^{DKV}\\mathbf{h}\_t,\\qquad
\\mathbf{k}\_t^{C}=W^{UK}\\mathbf{c}\_t^{KV},\\qquad
\\mathbf{v}\_t^{C}=W^{UV}\\mathbf{c}\_t^{KV} $$

其中：$W^{DKV}\\in\\mathbb{R}^{d\_c\\times d}$ 是**下投影**，把 $d$ 维压到低维潜在向量
$\\mathbf{c}\_t^{KV}\\in\\mathbb{R}^{d\_c}$（$d\_c\\ll n\_h
d\_h$）；$W^{UK},W^{UV}$ 是**上投影**，把潜在向量还原成各头的 K 与 V。**推理时只缓存
$\\mathbf{c}\_t^{KV}$**（以及下文的解耦 RoPE 键）。

``` mermaid
flowchart LR
    H["h_t (d)"] --> DK["W_DKV 下投影"] --> C["c_t^KV (d_c) ← 只缓存这个"]
    C --> UK["W_UK 上投影"] --> K["K 各头"]
    C --> UV["W_UV 上投影"] --> V["V 各头"]
    H --> KR["W_KR + RoPE"] --> KRP["k_t^R 解耦位置键 ← 也缓存"]
```

图中：潜在向量一次压缩、两次还原，缓存的只是小得多的 $\\mathbf{c}^{KV}$ 和一小段携带位置的 $\\mathbf{k}^R$。

## 吸收矩阵（避免真正还原）

注意力分数 $\\mathbf q\_t^\\top \\mathbf k\_s=\\mathbf{q}\_t^\\top
W^{UK}\\mathbf{c}\_s$，可以把 $W^{UK}$ **吸收**到查询投影里：

$$ \\mathbf q\_t^\\top W^{UK}\\mathbf c\_s = \\big((W^{UK})^\\top
\\mathbf q\_t\\big)^\\top \\mathbf c\_s $$

其中：左边需要还原 $\\mathbf{k}\_s$；右边先把查询变换到潜在空间，再与缓存的 $\\mathbf c\_s$ 直接点积。同理
$W^{UV}$ 可吸收进输出投影。因此**推理时不必显式还原 K、V**，直接对潜在向量做注意力，计算与访存都更省（"权重吸收"）。

## 解耦 RoPE

RoPE 对 K 做位置相关的旋转，若直接作用在还原后的 $\\mathbf{k}$ 上，旋转矩阵会夹在 $W^{UK}$
与查询之间，**破坏矩阵吸收**。MLA 的做法：把键拆成两部分——

  - **内容部分** $\\mathbf k^C$（来自潜在向量，无位置信息）；
  - **位置部分** $\\mathbf k^R$（单独的小维度向量，应用 RoPE，所有头共享）。

最终注意力分数 = 内容点积 + 位置点积（拼接）。缓存增加 $d\_R$ 维（如 64）。

## KV Cache 对比

| 方案         | 每 token 每层缓存元素 | 相对 MHA                                                                              |
| ---------- | -------------- | ----------------------------------------------------------------------------------- |
| MHA        | $2,n\_h d\_h$  | 1×                                                                                  |
| GQA（$g$ 组） | $2,g,d\_h$     | $g/n\_h$                                                                            |
| MQA        | $2,d\_h$       | $1/n\_h$                                                                            |
| **MLA**    | $d\_c + d\_R$  | DeepSeek-V2：$d\_c=512,d\_R=64$，约等于 **2.25 个头**的 GQA，相对 MHA（128 头 × 128 维）约 **1/57** |

表中三列：方案、每 token 每层缓存元素、相对 MHA。DeepSeek-V2 报告 KV Cache 减少 93.3%，最大吞吐提升约
5.76 倍。

## 优缺点

**优点**：

  - KV Cache 极小 → 长上下文、高并发更便宜，见 [Infer
    KVCache](0838_LM_Infer_KVCache.md)；
  - 质量不低于 MHA（论文显示优于 MHA）；
  - 与 MoE（DeepSeekMoE）结合，推理成本极低。

**缺点**：

  - 实现复杂（下上投影、解耦 RoPE、吸收），需要专门 kernel（FlashMLA）；
  - 与现有生态（旧版推理框架、张量并行）兼容性需适配；
  - 额外的投影增加了计算（但相对访存节省划算）；
  - 已有 MHA / GQA 模型转为 MLA 需要再训练（如 TransMLA、MHA2MLA 方向的研究）。

## 在推理框架中

  - vLLM、SGLang、TensorRT-LLM 均提供 MLA 优化（FlashMLA、FlashInfer MLA 内核），见
    [vLLM](1004_LM_Infer_vLLM.md)、[SGLang](1005_LM_Infer_SGLang.md)；
  - 张量并行时，潜在向量**不能按头切分**，常采用**数据并行注意力**（DP attention）+ 专家并行的混合策略。

## Reference

  - [DeepSeek-V2: A Strong, Economical, and Efficient Mixture-of-Experts
    Language Model](https://arxiv.org/abs/2405.04434)
  - [DeepSeek-V3 Technical Report](https://arxiv.org/abs/2412.19437)
  - [FlashMLA](https://github.com/deepseek-ai/FlashMLA)
