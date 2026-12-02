-----

| Title     | MO Quantization LLM KVCompression                      |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-02T11:18:45Z`                                 |
| Updated @ | `2026-12-02T11:18:45Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1028) |

-----

# KV Cache 压缩

长上下文与高并发下，**KV Cache** 往往比权重还大。压缩 KV
可以直接提高并发、降低带宽。方法分为**量化**（降低每个元素的位宽）、**逐出
/ 稀疏**（少存 token）、**结构共享**（少存头或层）三类。属于 [LM
RoadMap](0858_LM_RoadMap.md)，KV 基础见 [LM Infer
KVCache](0838_LM_Infer_KVCache.md)。

## KV 的规模

$$ M\_{\\text{KV}}=2\\times L\\times n\_{\\text{kv}}\\times d\_h\\times
s\\times b\\times B $$

其中：$L$ 层数；$n\_{\\text{kv}}$ KV 头数；$d\_h$ 头维度；$s$ 序列长度；$b$ 每元素字节；$B$
并发数。可从四个维度压缩：**$b$（量化）、$s$（逐出 /
窗口）、$n\_{\\text{kv}},d\_h$（结构：GQA / MLA）、$L$（跨层共享）**。

## 1\. 结构层面：训练时设计

| 方法                | 做法                        | KV 缩减                           |
| ----------------- | ------------------------- | ------------------------------- |
| **MQA**           | 所有头共享 1 组 K/V             | $n\_h\\times$                   |
| **GQA**           | 头分组共享 K/V                 | $n\_h/n\_{\\text{kv}}$（常见 4–8×） |
| **MLA（DeepSeek）** | 把 K/V 压缩为低秩潜在向量再上投影，缓存潜向量 | 约 5–13×                         |
| **跨层共享（CLA）**     | 相邻层共享 KV                  | 2×                              |
| **滑动窗口 / 局部注意力层** | 部分层只缓存最近窗口                | 视窗口而定                           |

表中三列：方法、做法、KV 缩减。这些需要在**预训练 / 微调阶段**采用；对已有 MHA 模型可通过 **uptraining** 转为
GQA。

## 2\. 量化 KV

把 K、V 存成低精度：

| 方案                                          | 说明                                                           |
| ------------------------------------------- | ------------------------------------------------------------ |
| **FP8 KV（E4M3 / E5M2）**                     | 显存减半；vLLM `--kv-cache-dtype fp8`；常用、精度损失很小；注意 attention 里反量化 |
| **INT8 KV**                                 | 逐 token / 逐头量化，精度好                                           |
| **INT4 KV**                                 | 4× 压缩，需细粒度（逐 token / 分组）与离群处理                                |
| **KIVI**：**K 逐通道、V 逐 token** 的 2 bit 无需微调方案 | 因 K 存在离群通道，V 无                                               |
| **KVQuant、QServe（KV4）、Atom**                | 混合精度、离群保留、非均匀量化，3–4 bit 近无损                                  |
| **NVFP4 KV（Blackwell）**                     | 配合 FP4                                                       |

表中两列：方案、说明。

原理要点：**Key 的离群值集中在少数通道**（沿通道维度），**Value 较均匀**，所以 Key 宜**逐通道**量化、Value
宜**逐 token**量化。可写作：

$$ \\hat K=s\_K\\odot Q\!\\big(K\\oslash s\_K\\big),\\
s\_K\\in\\mathbb{R}^{1\\times d\_h}\\ (\\text{逐通道});\\qquad \\hat
V=s\_V\\odot Q\!\\big(V\\oslash s\_V\\big),\\
s\_V\\in\\mathbb{R}^{s\\times1}\\ (\\text{逐 token}) $$

其中：$\\odot,\\oslash$ 是逐元素乘 / 除；$s\_K$ 对每个通道一个缩放，$s\_V$ 对每个 token
一个缩放；$Q(\\cdot)$ 是低比特舍入。

## 3\. 逐出与稀疏：少存 token

| 方法                             | 做法                                         |
| ------------------------------ | ------------------------------------------ |
| **StreamingLLM**               | 保留开头 sink token + 最近窗口，其余丢弃，支持无限流式但会"忘记"中间 |
| **H2O（Heavy-Hitter Oracle）**   | 按累计注意力得分保留高分 token（重击者）+ 最近 token          |
| **SnapKV**                     | 用提示末尾"观察窗口"的注意力选出重要 KV，Prefill 后一次压缩       |
| **PyramidKV**                  | 不同层分配不同保留预算（低层多、高层少）                       |
| **Quest / RetrievalAttention** | **不丢弃**，只在每步按查询选取最相关的 KV 页参与计算（降带宽，不降容量）   |
| **KV 合并 / 聚类**                 | 合并相似 token 的 KV                            |

表中两列：方法、做法。注意：逐出是**有损**的，对需要精确召回的任务（大海捞针、多轮追问）风险大；Quest 类方法降低带宽但仍占容量。

## 4\. 卸载与分层

容量放不下时，用 CPU / SSD 分层存储，见 [KV Cache 卸载与分层](1006_LM_Infer_KVOffload.md)。

## 方法选择

``` mermaid
flowchart TD
    A["KV 成为瓶颈"] --> B{"能换模型吗？"}
    B -- "能" --> C["选 GQA / MLA 模型（最根本）"]
    B -- "不能" --> D{"先做无损 / 近无损？"}
    D --> E["FP8 KV（几乎免费，首选）"]
    E --> F{"还不够？"}
    F -- "是，任务容忍近似" --> G["INT4 / KIVI 量化；或 逐出（SnapKV）"]
    F -- "是，要精确" --> H["KV 卸载 + 前缀缓存；或缩短上下文 / RAG"]
```

图中：优先选用结构上 KV 小的模型，其次 FP8 KV，再才是更激进的有损压缩。

## 实测要点

  - 评测任务含**长上下文检索**（RULER、LongBench、NIAH）与**推理 / 数学**，不能只看 PPL，见
    [长上下文评测](1148_LM_Eval_LongContext.md)；
  - 看**并发提升与吞吐**，不仅是显存节省，见
    [量化与吞吐实测](1030_MO_Quantization_LLM_Benchmark.md)；
  - FP8 KV 与 FlashAttention / FlashInfer kernel 的兼容性依版本而定；
  - 与**前缀缓存**配合时，量化后的 KV 仍可复用，见 [Prefix
    Cache](1002_LM_Infer_PrefixCache.md)；
  - 与**投机解码**同用时草稿模型也有 KV 开销。

## Reference

  - [KIVI](https://arxiv.org/abs/2402.02750)
  - [KVQuant](https://arxiv.org/abs/2401.18079)
  - [H2O](https://arxiv.org/abs/2306.14048) /
    [SnapKV](https://arxiv.org/abs/2404.14469) /
    [PyramidKV](https://arxiv.org/abs/2406.02069)
  - [DeepSeek-V2（MLA）](https://arxiv.org/abs/2405.04434)
  - [GQA](https://arxiv.org/abs/2305.13245)
  - [Quest](https://arxiv.org/abs/2406.10774)
