-----

| Title     | LM Infer ContinuousBatching                            |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-02T11:08:45Z`                                 |
| Updated @ | `2026-12-02T11:08:45Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1001) |

-----

# Continuous Batching

**Continuous Batching（连续批处理 / 迭代级调度）**让请求在**每一个 Decode
步**都能加入或退出批次，而不是等整批一起结束。它是 Orca 提出、vLLM
/ TGI / TensorRT-LLM 等引擎普遍采用的核心调度技术。属于 [LM
RoadMap](0858_LM_RoadMap.md)，批处理基础见
[批处理与吞吐](0997_LM_Infer_Batching.md)。

## 静态批的问题

静态批要等批内**最长**的请求生成完才释放 GPU；短请求早早结束后，其位置空转（用 padding / EOS
占位），新请求只能排队等待下一批。生成长度差异越大，浪费越严重：

``` mermaid
flowchart LR
    subgraph S["静态批"]
      A1["请求A 20 tokens"] --- B1["请求B 200 tokens：A 结束后位置空闲，直到 B 结束"]
    end
    subgraph C["连续批"]
      A2["请求A 结束 → 立即换入请求C"] --- B2["请求B 继续"]
    end
```

图中：静态批里短请求结束后 GPU 位置空置；连续批把空位立即交给排队中的新请求。

## 工作机制

每个调度**迭代（iteration）**：

1.  移除已完成（EOS / 达到最大长度）的序列，释放其 KV 块；
2.  从等待队列取新请求，只要 **KV 显存与每步 token 预算**允许，就加入运行批；
3.  对批内每个序列执行**一步**：新加入的做 Prefill，其他做 Decode（一个 token）；
4.  返回新 token（流式输出），回到 1。

关键使能技术：

  - **迭代级调度**（Orca）：调度粒度是单步而非整个请求；
  - **选择性批处理**：注意力按序列分别算，线性层把所有 token 拼成一个大矩阵乘；
  - **变长批（ragged batch）**：无需 padding；
  - **PagedAttention**：序列增减时 KV 分配 / 释放灵活无碎片，见 [PagedAttention 与
    vLLM](1000_LM_Infer_PagedAttention.md)。

## 调度策略

| 策略                          | 说明                                                                                       |
| --------------------------- | ---------------------------------------------------------------------------------------- |
| **FCFS（先来先服务）**             | 默认，公平简单                                                                                  |
| **优先级调度**                   | 按租户 / SLA 分级，见 [长序列调度与抢占](1008_LM_Infer_Scheduling.md)                                   |
| **Prefill 优先 vs Decode 优先** | Prefill 优先降 TTFT，Decode 优先稳 TPOT                                                         |
| **Chunked Prefill 混合批**     | 每步总 token 预算内同时放 Decode 与一块 Prefill，见 [Chunked Prefill](1004_LM_Infer_ChunkedPrefill.md) |
| **抢占（Preemption）**          | 显存不足时暂停低优先级序列（换出或重算）                                                                     |
| **最短作业优先 / 长度预测**           | 研究方向，减少队首阻塞                                                                              |

表中两列：策略、说明。

调度约束：

$$ \\sum\_{i\\in\\text{batch}}\\text{tokens}*i\\le T*{\\max},\\qquad
\\sum\_{i\\in\\text{batch}}\\text{KVblocks}*i\\le
N*{\\text{blocks}},\\qquad |\\text{batch}|\\le S\_{\\max} $$

其中：$T\_{\\max}$ 是每步最大 token
数（`max-num-batched-tokens`）；$N\_{\\text{blocks}}$ 是显存可容纳的 KV
块总数；$S\_{\\max}$ 是最大并发序列数（`max-num-seqs`）。三项共同决定运行批的规模。

## 收益

  - Orca / vLLM 报告相对静态批处理可达 **数倍到十倍以上吞吐提升**（取决于长度方差）；
  - GPU 空转大幅减少；
  - 新请求不用等整批结束，TTFT 改善；
  - 与流式输出天然契合。

## 副作用与注意

1.  **Prefill 抢占 Decode**：长提示会使同批其他请求 TPOT 抖动 → Chunked Prefill；
2.  **队首阻塞**：超长请求占用大量 KV，导致其他请求排队；
3.  **公平性**：高并发下需要限流与配额，见 [计费与限流](1053_LM_Deploy_RateLimit.md)；
4.  **CUDA Graph 兼容**：批大小在变，引擎会预捕获多个批大小的图并 padding 到最近档位；
5.  **确定性**：批内组成变化会改变浮点累积顺序，同一请求的输出可能出现微小非确定性（temperature=0 也可能不同）；
6.  **监控**：运行 / 等待请求数、抢占数、KV 使用率，见 [可观测
    日志指标追踪](1058_LM_Deploy_Observability.md)。

## 在各引擎中的名称

  - vLLM：Continuous Batching（默认启用）；
  - TGI：Continuous Batching；
  - TensorRT-LLM：**In-flight Batching**；
  - SGLang：连续批 + 零开销调度器；
  - llama.cpp server：`--cont-batching`（连续批，需配置 `-np` 并行槽位）。

## Reference

  - [Orca: A Distributed Serving System for Transformer-Based Generative
    Models](https://www.usenix.org/conference/osdi22/presentation/yu)
  - [Anyscale: How continuous batching enables 23x
    throughput](https://www.anyscale.com/blog/continuous-batching-llm-inference)
  - [vLLM
    Scheduler](https://docs.vllm.ai/en/latest/design/arch_overview.html)
  - [TensorRT-LLM: In-flight
    batching](https://nvidia.github.io/TensorRT-LLM/advanced/gpt-attention.html)
