-----

| Title     | LM Infer Disaggregation                                |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-02T11:08:53Z`                                 |
| Updated @ | `2026-12-02T11:08:53Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1003) |

-----

# Prefill Decode 分离

Prefill（计算密集）与 Decode（访存密集）对硬件的需求不同，混跑会互相干扰。**Prefill / Decode
分离（Disaggregated Serving）**把两个阶段放到**不同的 GPU
池**上执行，各自独立扩缩与优化，通过高速网络传输 KV
Cache。属于 [LM RoadMap](0858_LM_RoadMap.md)，背景见 [Prefill 与
Decode](0993_LM_Infer_PrefillDecode.md)。

## 为什么要分离

混合部署（同一批 GPU 同时做 Prefill 与 Decode）的问题：

1.  **相互干扰**：长 Prefill 占用 GPU，使同批 Decode 的 TPOT 抖动；Decode 占满显存 /
    批槽，使新请求的 Prefill 排队，TTFT 恶化；
2.  **目标冲突**：TTFT 要求 Prefill 尽快完成，TPOT 要求 Decode 稳定，两者争夺同一资源；
3.  **并行策略不同**：Prefill 适合更高的张量并行（降低单请求延迟），Decode 适合更大批与更小 TP（提高吞吐）；
4.  **硬件特性不同**：Prefill 需要算力，Decode 需要带宽与显存容量。

## 架构

``` mermaid
flowchart LR
    U["请求"] --> R["路由 / 调度器"] --> P["Prefill 实例池（算力优先）"] --> T["KV Cache 传输（NVLink / RDMA / 以太网）"] --> D["Decode 实例池（带宽 / 显存优先）"] --> O["流式输出"]
```

图中：请求先到 Prefill 池生成 KV Cache 与第一个 token，随后把 KV 传给 Decode 池继续生成。

关键点：

  - **KV 传输**：KV Cache 大小 $\\approx 2L,n\_{\\text{kv}},d\_h,n,b$，传输时间
    $T\_{\\text{xfer}}=\\text{KV 字节}/\\text{链路带宽}$。LLaMA-3-70B（GQA）2K
    提示约 0.65 GB，用 400 Gb/s（50 GB/s）链路约 13 ms，可被流水线隐藏；
  - **分层传输**：Prefill 逐层计算完就逐层发送，与计算重叠（layer-wise pipelining）；
  - **实例配比**：按负载的 Prefill:Decode 比例（如 1:3）配置，并可动态调整（P/D 比例弹性）；
  - **路由**：Decode 池可结合 Prefix Cache 的位置做缓存感知路由，见 [Prefix
    Cache](1002_LM_Infer_PrefixCache.md)。

## 收益：Goodput

DistServe 提出以 \*\*Goodput（同时满足 TTFT 与 TPOT SLO 的请求吞吐）\*\*为目标：

$$ \\text{Goodput}=\\max\\ \\text{RPS}\\ \\ \\text{s.t.}\\ \\
P\_{x}(\\text{TTFT})\\le\\text{SLO}*{\\text{TTFT}},\\
P*{x}(\\text{TPOT})\\le\\text{SLO}\_{\\text{TPOT}} $$

其中：$P\_x$ 是某一百分位（如 P90 / P99）；两个 SLO 同时满足时的最大请求速率即 Goodput。论文报告在相同 SLO
下，分离部署比混合部署 **最高提高数倍的可服务请求率**（或更严的
SLO）。分离还能让两个池使用**不同的并行度与批大小**独立调优。

## 与 Chunked Prefill 的比较

| 方案                  | 思路                              | 优点            | 缺点                     |
| ------------------- | ------------------------------- | ------------- | ---------------------- |
| **Chunked Prefill** | 同一 GPU 内把 Prefill 切块与 Decode 混批 | 无需 KV 传输，部署简单 | 仍有一定干扰，难以同时极致优化两者      |
| **P/D 分离**          | 不同 GPU 池                        | 干扰最小，可独立扩缩    | 需要 KV 传输、更复杂的调度与更多实例协调 |

表中四列：方案、思路、优点、缺点。见 [Chunked
Prefill](1004_LM_Infer_ChunkedPrefill.md)。两者可结合（Prefill
池内部也用分块）。

## 实现与系统

  - **DistServe**、**Splitwise（微软）**、**Mooncake（Kimi）**：以 KV Cache
    为中心的分离架构与全局缓存池；
  - **vLLM**：Disaggregated Prefilling（实验特性，支持 NIXL / LMCache / P2P 连接器）；
  - **SGLang**：PD 分离（Mooncake / NIXL 传输）；
  - **NVIDIA Dynamo**：分布式推理框架，含 PD 分离与 KV 感知路由；
  - **TensorRT-LLM**：Disaggregated serving。

## 何时值得采用

  - 请求量大、规模多卡以上，且**同时有严格的 TTFT 与 TPOT SLO**；
  - 输入很长（长文档 / Agent 上下文）或输出很长（推理模型）使两阶段负载差异大；
  - 有高速互联（NVLink / InfiniBand / RoCE）；
  - 小规模部署通常**不划算**：KV 传输与调度复杂度可能抵消收益，先尝试 Chunked Prefill + Prefix Cache。

## 挑战

1.  **KV 传输带宽与延迟**：以太网带宽不足会成为瓶颈；
2.  **负载均衡与弹性**：P/D 比例随流量变化，需动态调整；
3.  **故障恢复**：任一池故障需要重算或重路由；
4.  **显存**：Decode 池要装下传来的 KV，容量规划见 [SLA 与容量规划](1057_LM_Deploy_SLA.md)；
5.  **多模型 / MoE**：与专家并行结合更复杂。

## Reference

  - [DistServe](https://arxiv.org/abs/2401.09670)
  - [Splitwise](https://arxiv.org/abs/2311.18677)
  - [Mooncake](https://arxiv.org/abs/2407.00079)
  - [NVIDIA Dynamo](https://github.com/ai-dynamo/dynamo)
  - [vLLM Disaggregated
    Prefilling](https://docs.vllm.ai/en/latest/features/disagg_prefill.html)
