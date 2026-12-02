-----

| Title     | LM Infer Batching                                     |
| --------- | ----------------------------------------------------- |
| Created @ | `2026-12-02T11:08:30Z`                                |
| Updated @ | `2026-12-02T11:08:30Z`                                |
| Labels    | \`\`                                                  |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/997) |

-----

# 批处理与吞吐

推理的单位成本主要由**批处理**决定：把多个请求放进同一次前向，才能摊薄"读一遍权重"的代价。本文说明批处理的收益、类型与限制。属于 [LM
RoadMap](0858_LM_RoadMap.md)，原因见 [Roofline
与访存瓶颈](0996_LM_Infer_MemoryBound.md)。

## 为什么批处理有效

Decode 阶段读权重的时间与批大小无关，计算量与批成正比。批 $B$ 个请求时：

$$ \\text{TPOT}(B)\\approx\\max\\Big(\\frac{W+B,\\bar{K}}{\\text{BW}},\\
\\frac{2NB}{P}\\Big) $$

其中：$W$ 是权重字节数；$\\bar K$ 是每请求平均 KV Cache 字节数；BW 是显存带宽；$P$
是算力。批较小时第一项主导且增长很慢，所以吞吐
$B/\\text{TPOT}(B)$ 几乎线性上升；批很大后进入算力受限区，增益饱和。

## 三种批处理

``` mermaid
flowchart TD
    A["批处理方式"] --> B["静态批：凑够 B 个一起开始、一起结束"]
    A --> C["动态批：等待窗口内到达的请求合并"]
    A --> D["连续批 / 迭代级批：每个 decode 步都可加入新请求、移除完成请求"]
```

图中：从静态到连续批，GPU 空转逐步减少；现代引擎（vLLM、SGLang、TensorRT-LLM）采用连续批。

| 方式                           | 问题 / 优势                                                                              |
| ---------------------------- | ------------------------------------------------------------------------------------ |
| **静态批**                      | 同批中短请求等长请求，GPU 浪费（"气泡"）；要 padding                                                    |
| **动态批**                      | 窗口内合并，改善但仍同进同出                                                                       |
| **连续批（Continuous Batching）** | 请求完成立即退出，新请求下一步加入，利用率最高，见 [Continuous Batching](1001_LM_Infer_ContinuousBatching.md) |

表中两列：方式、问题 / 优势。

## 批的上限：KV Cache 显存

每个请求要占 KV Cache：

$$ M\_{\\text{KV}}=2\\times L\\times n\_{\\text{kv}}\\times d\_h\\times
s\\times b\_{\\text{dtype}} $$

其中：$L$ 是层数；$n\_{\\text{kv}}$ 是 KV 头数；$d\_h$ 是头维度；$s$
是序列长度；$b\_{\\text{dtype}}$ 是每元素字节（BF16 为 2）；前面的 2 表示 K 和
V。LLaMA-3-8B（$L=32,n\_{\\text{kv}}=8,d\_h=128$）每 token 约 128 KB；8K
上下文约 1 GB / 请求。80GB GPU 扣除 16GB 权重后，最多约 60 个 8K 并发。**提高批 = 节省
KV**：PagedAttention、KV 量化、GQA / MLA、前缀共享，见 [PagedAttention 与
vLLM](1000_LM_Infer_PagedAttention.md)。

## 调参：批相关参数（vLLM 为例）

| 参数                         | 作用                                                                   |
| -------------------------- | -------------------------------------------------------------------- |
| `--max-num-seqs`           | 同时 Decode 的最大序列数                                                     |
| `--max-num-batched-tokens` | 每步处理的最大 token 数（Prefill + Decode 总和）                                 |
| `--gpu-memory-utilization` | 可用于权重 + KV 的显存比例（默认 0.9）                                             |
| `--max-model-len`          | 最大上下文，决定单请求最大 KV                                                     |
| `--enable-chunked-prefill` | 把长 Prefill 切块混批，见 [Chunked Prefill](1004_LM_Infer_ChunkedPrefill.md) |

表中两列：参数、作用。调大 `max-num-seqs` 提高吞吐，但 TPOT 与 KV
压力上升；`max-num-batched-tokens` 影响 TTFT 与 Decode 抖动的平衡。

## 吞吐 vs 延迟曲线

典型形状：并发从 1 增大，吞吐迅速上升；到达某点（受 KV 显存或算力饱和）后吞吐持平，而 P99 延迟迅速上升。**在满足 SLO
的前提下选择尽量高的并发**，见
[推理延迟与吞吐指标](0994_LM_Infer_LatencyThroughput.md)。

## 离线批处理 vs 在线服务

| 场景                   | 目标         | 做法                                                                                     |
| -------------------- | ---------- | -------------------------------------------------------------------------------------- |
| 在线聊天                 | 低延迟，P99 达标 | 限制批、Chunked Prefill、预留余量                                                               |
| **离线批量（评测、数据合成、打标）** | 最大吞吐       | 最大批、长度排序、`vllm.LLM.generate` 批量接口、Batch API，见 [长任务与异步队列](1062_LM_Deploy_AsyncQueue.md) |
| 混合                   | 在线优先，离线填谷  | 优先级调度、抢占，见 [长序列调度与抢占](1008_LM_Infer_Scheduling.md)                                     |

表中三列：场景、目标、做法。

## 常见误区

1.  **"批越大越好"**：超过拐点延迟恶化且 KV 可能 OOM；
2.  **批大小与上下文长度联动**：长上下文需要的批远小于短上下文；
3.  **Prefill 的 padding 浪费**：用变长批（ragged / varlen attention）避免；
4.  **多副本 vs 大批**：副本数多可降低排队，单副本大批提高 GPU 效率，按成本与延迟权衡，见
    [成本优化与削峰](1059_LM_Deploy_CostOptimization.md)。

## Reference

  - [Orca: Iteration-level
    Scheduling](https://www.usenix.org/conference/osdi22/presentation/yu)
  - [vLLM: Optimization and
    Tuning](https://docs.vllm.ai/en/latest/configuration/optimization.html)
  - [Anyscale: Continuous
    batching](https://www.anyscale.com/blog/continuous-batching-llm-inference)
