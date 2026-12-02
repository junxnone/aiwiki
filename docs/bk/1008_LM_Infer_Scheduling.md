-----

| Title     | LM Infer Scheduling                                    |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-02T11:09:11Z`                                 |
| Updated @ | `2026-12-02T11:09:11Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1008) |

-----

# 长序列调度与抢占

在线服务里，请求的**长度差异极大**（几十 token 到几十万 token）。调度器要在**公平、延迟与吞吐**之间取舍，并在 KV
显存耗尽时**抢占**部分请求。属于 [LM RoadMap](0858_LM_RoadMap.md)，基础见
[Continuous Batching](1001_LM_Infer_ContinuousBatching.md)。

## 调度器要决策什么

每个迭代步，调度器决定：

1.  运行批里放哪些序列（Decode）以及是否放入新的 Prefill（和多大的块）；
2.  显存不足时**抢占谁**；
3.  抢占后 KV 怎么处理（换出还是丢弃重算）；
4.  队列里谁先出队。

约束见 [Continuous Batching](1001_LM_Infer_ContinuousBatching.md) 中的 token
预算、KV 块与并发数三项上限。

## 队首阻塞与长请求

``` mermaid
flowchart LR
    Q["队列：[长请求 100K][短 1K][短 2K][短 500]"] --> A{"FCFS"}
    A --> B["长请求先占大量 KV 与 Prefill 时间 → 短请求 TTFT 暴涨（队首阻塞）"]
    Q --> C{"优先短请求 / 分块 / 配额"}
    C --> D["短请求快速返回，长请求分块推进"]
```

图中：FCFS 下一个超长请求会拖慢后面的短请求；通过分块 Prefill、优先级与配额缓解。

## 调度策略

| 策略                                  | 做法                                                                | 适用            |
| ----------------------------------- | ----------------------------------------------------------------- | ------------- |
| **FCFS**                            | 先到先服务                                                             | 简单、公平；有队首阻塞   |
| **优先级 / 多级队列**                      | 按租户等级、请求类型分队                                                      | 付费用户 / 交互请求优先 |
| **最短作业优先（SJF）/ 预测长度**               | 用输出长度预测排序（S3、µ-Serve 等）                                           | 降低平均延迟；需预测准确  |
| **Chunked Prefill**                 | 长提示分块，避免整块占用，见 [Chunked Prefill](1004_LM_Infer_ChunkedPrefill.md) | 长短混合          |
| **公平调度（VTC，Virtual Token Counter）** | 按租户已消耗 token 数公平分配                                                | 多租户防止"大户"独占   |
| **SLO 感知（如 Deadline）**              | 优先快到期的请求                                                          | 严格 SLA        |
| **负载均衡 / 路由**                       | 多实例间按负载与缓存命中分流，见 [多模型路由](1055_LM_Deploy_ModelRouting.md)          | 集群            |

表中三列：策略、做法、适用。

## 抢占（Preemption）

当 KV 块不足以让所有运行序列各再生成一个 token 时，必须**抢占**某些序列：

| 方式                 | 做法                                | 代价                                                              |
| ------------------ | --------------------------------- | --------------------------------------------------------------- |
| **重计算（Recompute）** | 释放该序列的 KV，之后把已生成内容当作新提示重新 Prefill | 浪费算力；短序列代价小；配合 Prefix Cache 可大幅降低                               |
| **换出（Swap）**       | 把 KV 块复制到 CPU 内存，之后换回             | 占 PCIe 带宽；长序列更划算，见 [KV Cache 卸载与分层](1006_LM_Infer_KVOffload.md) |

表中三列：方式、做法、代价。

选择谁被抢占：通常是**最晚到达**（LIFO，保护已投入多的请求）或**优先级最低**的序列；被抢占的请求重新排到队首。

换出与重算的取舍可粗略比较：

$$
\\text{换出更优}\\iff\\frac{2,M\_{\\text{KV}}(n)}{\\text{BW}*{\\text{PCIe}}}\<\\frac{2Nn}{P*{\\text{eff}}}
$$

其中：左边是换出再换入两次传输时间（系数 2）；右边是重做 Prefill 的时间；$n$ 是已生成的总 token 数；$N$
为参数量。长序列、慢算力时换出更划算。

**频繁抢占是容量不足的信号**——应减少并发、缩短最大长度、启用 KV 量化或增加实例。

## 长上下文的特殊处理

  - **准入控制（Admission Control）**：预估一个请求所需 KV（提示 + 最大输出），不够就排队，避免接纳后又频繁抢占；
  - **限制最大输出长度**（`max_tokens`）并对超长请求设上限与超时；
  - **长短请求分池**：长上下文走专用实例（大显存、序列并行），短请求走高并发实例；
  - **序列并行 / Context Parallel**：把超长序列的 Prefill 与 KV 分到多卡，见
    [长上下文推理](1012_LM_Infer_LongContext.md)；
  - **KV 压缩 / 稀疏注意力**：降低每个长请求的 KV 占用，见 [KV Cache
    压缩](1028_MO_Quantization_LLM_KVCompression.md)。

## 多租户公平与限流

  - 令牌桶 / 并发上限 / 每分钟 token 配额，见 [计费与限流](1053_LM_Deploy_RateLimit.md)；
  - **VTC** 保证每个租户获得公平的服务份额；
  - 过载时**快速失败 / 降级**（返回 429、使用更小模型）优于无限排队，见
    [弹性伸缩与排队](1051_LM_Deploy_Autoscaling.md)。

## 监控指标

  - 队列长度与等待时间分布；
  - 抢占次数 / 比例；
  - KV 使用率与碎片；
  - 各优先级 / 租户的 TTFT、TPOT；
  - 超长请求占比；见 [可观测 日志指标追踪](1058_LM_Deploy_Observability.md)。

## Reference

  - [Fairness in Serving Large Language Models
    (VTC)](https://arxiv.org/abs/2401.00588)
  - [Efficient LLM Scheduling by Learning to
    Rank](https://arxiv.org/abs/2408.15792)
  - [vLLM:
    Preemption](https://docs.vllm.ai/en/latest/design/arch_overview.html)
  - [Llumnix: Dynamic Scheduling for LLM
    Serving](https://arxiv.org/abs/2406.03243)
