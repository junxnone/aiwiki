-----

| Title     | LM Infer PrefillDecode                                |
| --------- | ----------------------------------------------------- |
| Created @ | `2026-12-02T11:08:16Z`                                |
| Updated @ | `2026-12-02T11:08:16Z`                                |
| Labels    | \`\`                                                  |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/993) |

-----

# Prefill 与 Decode

大模型生成文本是**自回归**的：先一次性处理整个提示（**Prefill，预填充**），再一个 token 一个 token
地生成（**Decode，解码**）。这两个阶段的计算特性截然不同，几乎所有推理优化都围绕它们展开。属于 [LM
RoadMap](0858_LM_RoadMap.md)，总览见 [LM Infer](0819_LM_Infer.md)。

## 两个阶段

``` mermaid
flowchart LR
    P["提示 n 个 token"] --> PF["Prefill：并行处理全部提示，生成 KV Cache 与第 1 个 token"] --> D1["Decode：每步 1 个 token，复用 KV Cache"] --> D2["... 重复直到 EOS / 最大长度"]
```

图中：Prefill 一次前向处理 $n$ 个 token（矩阵×矩阵，算力密集）；Decode 每步只处理 1 个
token（矩阵×向量，访存密集），并追加 KV Cache。

| 维度         | Prefill                                             | Decode                                       |
| ---------- | --------------------------------------------------- | -------------------------------------------- |
| 输入 token 数 | 整个提示 $n$                                            | 每步 1 个（每请求）                                  |
| 计算形态       | GEMM（大矩阵）                                           | GEMV（瘦矩阵）                                    |
| 瓶颈         | **算力（Compute-bound）**                               | **显存带宽（Memory-bound）**                       |
| GPU 利用率    | 高（可达 50%+ MFU）                                      | 低（批小时 \< 5%）                                 |
| 决定指标       | **TTFT**，见 [TTFT 与 TPOT](0995_LM_Infer_TTFTTPOT.md) | **TPOT / 吞吐**                                |
| KV Cache   | 生成                                                  | 读取并追加，见 [KV Cache](0838_LM_Infer_KVCache.md) |

表中三列：维度、Prefill、Decode。

## 为什么 Decode 受限于带宽

Decode 每生成 1 个 token，要把**全部权重**从显存读一遍（再加 KV Cache）。以 7B 模型 BF16（14 GB）在
H100（带宽约 3.35 TB/s）为例：

$$
t\_{\\text{token}}\\gtrsim\\frac{\\text{模型字节数}}{\\text{显存带宽}}=\\frac{14\\
\\text{GB}}{3350\\ \\text{GB/s}}\\approx 4.2\\ \\text{ms}\\
\\Rightarrow\\ \\le 240\\ \\text{tokens/s（单请求上限）} $$

其中：右侧是"读一遍权重的时间"，即单序列解码速度的理论上限；计算量只有 $2N$ FLOPs/token（$N=7\\times10^9$ →
14 GFLOPs），算力（约 1000 TFLOPS）远未用满。**算术强度**（FLOPs/字节）极低，见 [Roofline
与访存瓶颈](0996_LM_Infer_MemoryBound.md)。

## 批处理改变一切

Decode 时读一次权重，可以**同时服务多个请求**：批大小 $B$ 时读权重成本摊薄，算术强度约随 $B$
线性增长，直到逼近算力上限。因此：

  - 提高 Decode 吞吐的核心手段 = **增大批 + 连续批处理**，见
    [批处理与吞吐](0997_LM_Infer_Batching.md)、[Continuous
    Batching](1001_LM_Infer_ContinuousBatching.md)；
  - 批受限于 **KV Cache 显存**，因此要
    [PagedAttention](1000_LM_Infer_PagedAttention.md)、KV 压缩与量化。

## 两阶段的干扰与分离

Prefill 是计算密集、占用 GPU 时间长，会**阻塞**同批正在 Decode 的请求，造成 TPOT 抖动。方案：

1.  **Chunked Prefill**：把长提示切块，与 Decode 混合调度，见 [Chunked
    Prefill](1004_LM_Infer_ChunkedPrefill.md)；
2.  **Prefill / Decode 分离（Disaggregation）**：用不同的 GPU 池分别处理两阶段，见 [Prefill
    Decode 分离](1003_LM_Infer_Disaggregation.md)；
3.  **Prefix Cache**：重复前缀免于重算 Prefill，见 [Prefix
    Cache](1002_LM_Infer_PrefixCache.md)。

## 各阶段的优化抓手

| 阶段      | 优化方向                                                                                     |
| ------- | ---------------------------------------------------------------------------------------- |
| Prefill | FlashAttention（减少访存）、算子融合、张量并行、FP8 / INT8 Tensor Core、Prefix Cache、长提示的序列并行              |
| Decode  | 增大批、权重量化（INT4 减读取量）、KV Cache 量化、投机解码（用一次读权重验证多个 token）、CUDA Graph 降低启动开销、GQA / MLA 减小 KV |

表中两列：阶段、优化方向。例如权重 INT4 量化把读取量降到 $1/4$，Decode 速度近似提升 $2$–$3\\times$，见
[GPTQ 与 AWQ](1022_MO_Quantization_LLM_GPTQAWQ.md)；投机解码见
[投机解码](0837_LM_Infer_Speculative.md)。

## 观测与估算

  - 从日志区分 **prefill time** 与 **decode time**；
  - 长输入短输出（摘要）→ Prefill 主导；短输入长输出（写作 / 推理）→ Decode 主导；
  - 估算：总时延 $\\approx \\text{TTFT}+(m-1)\\cdot\\text{TPOT}$，$m$ 为输出 token
    数，见 [推理延迟与吞吐指标](0994_LM_Infer_LatencyThroughput.md)。

## Reference

  - [Efficient Memory Management for LLM Serving with
    PagedAttention](https://arxiv.org/abs/2309.06180)
  - [Sarathi-Serve (Chunked Prefill)](https://arxiv.org/abs/2403.02310)
  - [DistServe](https://arxiv.org/abs/2401.09670)
  - [LLM Inference Performance Engineering
    (Databricks)](https://www.databricks.com/blog/llm-inference-performance-engineering-best-practices)
