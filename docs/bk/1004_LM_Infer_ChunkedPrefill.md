-----

| Title     | LM Infer ChunkedPrefill                                |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-02T11:08:56Z`                                 |
| Updated @ | `2026-12-02T11:08:56Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1004) |

-----

# Chunked Prefill

长提示的 Prefill 一次占满 GPU 数百毫秒到数秒，期间同批所有 Decode 请求都被"卡住"。\*\*Chunked
Prefill（分块预填充）\*\*把长提示切成固定大小的块，**与 Decode 请求混合在同一步里**调度，让 Decode
持续前进。属于 [LM RoadMap](0858_LM_RoadMap.md)，对比见 [Prefill Decode
分离](1003_LM_Infer_Disaggregation.md)。

## 问题

无分块时：一个 32K 提示的 Prefill 需要一次完整前向（可能 2–3 秒），这段时间内其他请求没有任何 token 输出，TPOT
出现巨大尖峰（"生成停顿"）。

## 做法

设每步 token 预算 $T$（`max-num-batched-tokens`）。每步先放入所有正在 Decode 的序列（每个 1
token），剩余预算分给等待中的 Prefill：

$$ n\_{\\text{prefill chunk}}=\\min\\big(\\text{剩余提示长度},\\
T-B\_{\\text{decode}}\\big) $$

其中：$B\_{\\text{decode}}$ 是当前 Decode 序列数（每个占 1 个 token 预算）；$T$ 是每步总 token
预算（如 2048）。一个长提示被拆成 $\\lceil n/(T-B\_{\\text{decode}})\\rceil$ 步完成，每步仍有
Decode 在生成。

``` mermaid
flowchart LR
    S1["步1：Decode×B + Prefill 块1"] --> S2["步2：Decode×B + Prefill 块2"] --> S3["步3：Decode×B + Prefill 块3（最后一块，产生第一个 token）"]
```

图中：长 Prefill 被摊到多步，每步都包含 Decode，TPOT 不再出现大尖峰。

**实现要点**：注意力 kernel 需要支持"部分提示 + 已缓存 KV"的混合批（chunk 的 Q 要看见此前所有块的
KV），因此依赖变长注意力与 KV 复用，见
[FlashAttention](0999_LM_Infer_FlashAttention.md)、[PagedAttention 与
vLLM](1000_LM_Infer_PagedAttention.md)。

## 收益与代价

| 维度                | 变化                                      |
| ----------------- | --------------------------------------- |
| TPOT 稳定性（P99 ITL） | **显著改善**，无长停顿                           |
| GPU 利用率           | 提升：Decode（访存受限）与 Prefill（算力受限）混合，互补利用资源 |
| TTFT（长提示）         | 略增（被分成多步，且与 Decode 共享步长）                |
| 吞吐                | 通常提升（Sarathi-Serve 报告数倍的容量提升，在 SLO 约束下） |
| 额外开销              | 每块要重新读之前块的 KV（注意力重复访存）；块过小则开销增大         |

表中两列：维度、变化。

## 块大小的选择

  - 块（token 预算）**大**：Prefill 完成快，TTFT 低，但 Decode 步变慢（每步计算更重）；
  - 块**小**：TPOT 稳定，但 Prefill 步数多，TTFT 升高，GPU 在小批下效率较差；
  - 经验：**512–2048**（vLLM V1 默认较大，如 `max-num-batched-tokens` 约
    2048–8192）；吞吐优先选更大值，延迟敏感选较小值；
  - 用基准扫参找拐点，指标见 [推理延迟与吞吐指标](0994_LM_Infer_LatencyThroughput.md)。

## 使用

``` bash
# vLLM
vllm serve MODEL --enable-chunked-prefill --max-num-batched-tokens 2048
# SGLang
python -m sglang.launch_server --model-path MODEL --chunked-prefill-size 4096
# TensorRT-LLM：enable_chunked_prefill = true
```

vLLM V1 引擎默认启用分块 Prefill，并统一把 Prefill 与 Decode 看作"每个请求调度若干 token"。

## 与其他技术的协同

  - **Prefix Cache**：命中前缀的部分不需要计算，只对未命中的后缀分块，见 [Prefix
    Cache](1002_LM_Infer_PrefixCache.md)；
  - **Continuous Batching**：分块是连续批的自然延伸，见 [Continuous
    Batching](1001_LM_Infer_ContinuousBatching.md)；
  - **P/D 分离**：Prefill 池内部仍可分块以便与其他请求交错；
  - **投机解码**：验证多个 token 也占用 token 预算，需统一规划。

## 适用判断

| 场景                        | 建议                                                   |
| ------------------------- | ---------------------------------------------------- |
| 长提示 + 要求稳定 TPOT（聊天、Agent） | **强烈建议开启**                                           |
| 全部是短提示                    | 影响小                                                  |
| 离线批量，追求吞吐                 | 可开，设较大预算；或关闭用最大批                                     |
| 严格 TTFT 的短请求混长请求          | 开启并使用优先级调度，见 [长序列调度与抢占](1008_LM_Infer_Scheduling.md) |

表中两列：场景、建议。

## Reference

  - [Sarathi-Serve: Taming Throughput-Latency Tradeoff in LLM
    Inference](https://arxiv.org/abs/2403.02310)
  - [SARATHI: Efficient LLM Inference by Piggybacking Decodes with
    Chunked Prefills](https://arxiv.org/abs/2308.16369)
  - [vLLM: Chunked
    Prefill](https://docs.vllm.ai/en/latest/configuration/optimization.html#chunked-prefill)
