-----

| Title     | LM Infer LongContext                                   |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-02T11:09:36Z`                                 |
| Updated @ | `2026-12-02T11:09:36Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1012) |

-----

# 长上下文推理

支持 128K、1M
甚至更长上下文的模型已经很常见，但**把长上下文真正跑起来**在推理侧面临显存、延迟、成本三重压力。本文聚焦推理工程；模型侧扩展见
[长上下文微调](0967_LM_FT_LongContext.md)。属于 [LM RoadMap](0858_LM_RoadMap.md)。

## 瓶颈在哪里

| 指标              | 与上下文长度 $n$ 的关系               | 后果                                           |
| --------------- | ---------------------------- | -------------------------------------------- |
| **KV Cache 显存** | $O(n)$（每请求）                  | 并发数下降；128K 单请求数十 GB                          |
| **Prefill 计算**  | 线性项 $O(nN)$ + 注意力项 $O(n^2)$  | TTFT 长（数十秒）                                  |
| **Decode 访存**   | 每步读全部 KV：$O(n)$              | TPOT 随长度增加                                   |
| **注意力 FLOPs**   | $O(n^2)$（Prefill）            | 超长时注意力超过 MLP 成为主导                            |
| **精度**          | "Lost in the Middle"、远距离检索退化 | 质量问题，见 [长上下文评测](1148_LM_Eval_LongContext.md) |

表中三列：指标、与上下文长度的关系、后果。

每 token 的 KV
大小例：LLaMA-3.1-70B（GQA，$L=80$、$n\_{\\text{kv}}=8$、$d\_h=128$、BF16）：$2\\times80\\times8\\times128\\times2\\
\\text{B}\\approx0.33$ MB；128K 上下文 ≈ **42 GB / 请求**。

## 降低 KV 显存与访存

| 方法                  | 做法                                      | 参考                                                       |
| ------------------- | --------------------------------------- | -------------------------------------------------------- |
| **GQA / MQA / MLA** | 减少 KV 头数或低秩压缩 KV（MLA 压缩 5–10×）          | 模型结构层面                                                   |
| **KV 量化**           | KV 存 FP8 / INT8 / INT4                  | [KV Cache 压缩](1028_MO_Quantization_LLM_KVCompression.md) |
| **稀疏 / 窗口注意力**      | 只保留近期窗口 + sink token（StreamingLLM）、滑动窗口 | [稀疏注意力](1032_LM_Compress_SparseAttention.md)             |
| **KV 逐出（Eviction）** | H2O、SnapKV、PyramidKV：保留重要 token         | [上下文压缩](1013_LM_Infer_ContextCompression.md)             |
| **KV 卸载**           | 放 CPU / SSD，按需取回                        | [KV Cache 卸载与分层](1006_LM_Infer_KVOffload.md)             |
| **Prefix Cache**    | 复用重复长前缀                                 | [Prefix Cache](1002_LM_Infer_PrefixCache.md)             |

表中三列：方法、做法、参考。

## 加速超长 Prefill

  - **FlashAttention** 避免 $n^2$ 显存，见
    [FlashAttention](0999_LM_Infer_FlashAttention.md)；
  - **序列并行 / Context Parallel / Ring Attention**：把长序列切到多卡，每卡处理一段，环形传递
    KV（Ring Attention），线性扩展长度；
  - **稀疏 Prefill**：MInference 等动态稀疏模式，在 1M token 上把 Prefill 提速数倍；
  - **Chunked Prefill**：避免长 Prefill 独占 GPU，见 [Chunked
    Prefill](1004_LM_Infer_ChunkedPrefill.md)；
  - **TP + PP** 提升算力；
  - **缓存**：对同一长文档的多次提问，缓存其 KV，仅首次付出 Prefill 成本。

## 加速长上下文 Decode

  - 权重与 KV 量化减少读取；
  - **Flash-Decoding**：沿 KV 序列维度并行，提高小批长序列的 SM 利用率；
  - **投机解码**：缓解 TPOT，见 [投机解码 Medusa
    EAGLE](1009_LM_Infer_MedusaEAGLE.md)；
  - **稀疏 / 检索式注意力**（Quest、RetrievalAttention）：每步只访问最相关的 KV 页。

## 长上下文 vs RAG

``` mermaid
flowchart TD
    A["需要利用大量外部信息"] --> B{"信息量 / 变化频率？"}
    B -- "几十 K 以内、一次性" --> C["直接放进长上下文"]
    B -- "海量 / 频繁更新" --> D["RAG：检索相关片段"]
    B -- "需全局推理（跨章节总结）" --> E["长上下文 + 分层摘要"]
```

图中：长上下文适合"小而完整"的资料与全局推理；海量或高频更新的知识仍用 RAG，见 [RAG
与微调的取舍](1084_LM_RAG_VsFineTuning.md)。

经验：

  - 长上下文**成本线性甚至超线性**增加，而 RAG 只处理少量片段，通常更便宜、更快；
  - 长上下文在**精确检索**上并不总是可靠（中间位置遗忘），RAG 的相关性排序可提升准确度；
  - 二者结合：RAG 取回较多片段（几十 K）后再送入长上下文模型。

## 部署建议

1.  为长上下文请求**单独分池**，设置较小并发与较大显存配额，见
    [长序列调度与抢占](1008_LM_Infer_Scheduling.md)；
2.  估算时用 `max_model_len` × 并发 × 每 token KV，预留余量，见
    [推理成本估算](1014_LM_Infer_CostEstimate.md)；
3.  设置**输入长度上限**与超时，防止滥用；
4.  对超长文档做**分块摘要 → 汇总**（Map-Reduce）降低单次压力；
5.  监控 KV 使用率、抢占、P99 TTFT；
6.  评估在目标长度下的**质量**（NIAH、RULER），不要只看"支持的最大长度"。

## Reference

  - [Ring Attention](https://arxiv.org/abs/2310.01889)
  - [StreamingLLM](https://arxiv.org/abs/2309.17453)
  - [H2O: Heavy-Hitter Oracle](https://arxiv.org/abs/2306.14048)
  - [MInference](https://arxiv.org/abs/2407.02490)
  - [Quest](https://arxiv.org/abs/2406.10774)
  - [Lost in the Middle](https://arxiv.org/abs/2307.03172)
