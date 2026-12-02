-----

| Title     | LM Infer PrefixCache                                   |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-02T11:08:49Z`                                 |
| Updated @ | `2026-12-02T11:08:49Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1002) |

-----

# Prefix Cache

很多请求共享同一段前缀：系统提示、少样本示例、长文档问答里的同一篇文档、多轮对话的历史。\*\*Prefix
Cache（前缀缓存）\*\*缓存这些前缀的 KV Cache，**命中时直接复用，跳过 Prefill
计算**，显著降低 TTFT 与算力消耗。属于 [LM RoadMap](0858_LM_RoadMap.md)，基础见
[PagedAttention 与 vLLM](1000_LM_Infer_PagedAttention.md)。

## 原理

因为因果注意力中，某位置的 KV 只依赖其之前的 token，**相同的前缀产生相同的 KV**。因此：

``` mermaid
flowchart LR
    R1["请求1：系统提示 + 问题A"] --> C["首次：完整 Prefill，缓存前缀 KV 块"]
    R2["请求2：系统提示 + 问题B"] --> H["匹配到相同前缀 → 直接复用缓存块，只 Prefill 后面的新部分"]
    C --> H
```

图中：第二个请求命中公共前缀，只需对差异部分做 Prefill。

匹配以**块（block）为粒度**：对每个块计算哈希（包含该块 token
以及前面所有块的哈希，保证前缀一致），查哈希表得到物理块；命中则增加引用计数、共享该块。

节省的 Prefill 计算：

$$ \\text{节省比例}=\\frac{n\_{\\text{cached}}}{n}=\\text{前缀命中率} $$

其中：$n$ 是提示总长度；$n\_{\\text{cached}}$ 是命中的前缀 token 数（按块对齐向下取整）。提示 90%
是固定前缀时，Prefill 计算和 TTFT 近似降到原来的 10%。

## 典型受益场景

| 场景                       | 为什么命中                                                         |
| ------------------------ | ------------------------------------------------------------- |
| 长系统提示 / 角色设定             | 每个请求开头相同                                                      |
| Few-shot 示例              | 示例固定，见 [Few-shot 与 CoT](1064_LM_Prompt_FewShotCoT.md)         |
| **多轮对话**                 | 下一轮的前缀 = 上一轮全部历史                                              |
| **文档问答 / RAG（同一文档多次提问）** | 文档放在问题之前                                                      |
| Agent 的工具定义 + 长上下文       | 工具说明固定，见 [Function Calling](1085_LM_Agent_FunctionCalling.md) |
| 并行采样 / Beam Search       | 共享提示                                                          |
| 代码库补全                    | 同一文件上下文                                                       |

表中两列：场景、为什么命中。

## 如何写出"缓存友好"的提示

1.  **把静态内容放前面，动态内容放后面**：系统提示 → 工具 → 示例 → 文档 → 用户本轮问题；
2.  **不要在前缀里放变化的内容**（时间戳、请求 ID、随机示例顺序）；
3.  保持**确定性序列化**（JSON key 顺序、空白符一致）；
4.  多轮对话**追加**而非改写历史；
5.  前缀至少一个块以上才有收益（vLLM 块默认 16 token，云 API 常要求 ≥1024 token 才缓存）。

## 引擎与云服务

  - **vLLM**：`--enable-prefix-caching`（V1 引擎默认开启）：基于块哈希的自动前缀缓存，LRU 淘汰；
  - **SGLang**：**RadixAttention**，用基数树管理所有请求的前缀，支持更细粒度与树状共享，见
    [RadixAttention](1005_LM_Infer_RadixAttention.md)；
  - **TensorRT-LLM**：KV Cache 重用（`enable_kv_cache_reuse`）；
  - **云 API**：Anthropic / OpenAI / Gemini 提供**提示缓存**，缓存命中的输入 token
    按\*\*折扣价（常为 10%–50%）\*\*计费且延迟更低，见
    [成本优化与削峰](1059_LM_Deploy_CostOptimization.md)；
  - **跨请求 / 跨实例缓存**：把 KV 存到 CPU / 磁盘 / 远程（LMCache、Mooncake），见 [KV Cache
    卸载与分层](1006_LM_Infer_KVOffload.md)。

## 限制与注意

1.  **只匹配前缀**：开头不同就无法命中，中间插入内容会使其后全部失效；
2.  **显存占用**：缓存块占用 KV 空间，与新请求竞争，LRU 淘汰；
3.  **多实例负载均衡**：同前缀请求应路由到同一实例才能命中（缓存感知路由 / 一致性哈希），见
    [多模型路由](1055_LM_Deploy_ModelRouting.md)；
4.  **安全**：多租户共享缓存存在**时间侧信道**（通过 TTFT 差异推测他人提示），按租户隔离缓存或加盐，见 [Agent
    安全](1095_LM_Agent_Security.md)；
5.  **LoRA / 不同权重**不能共享缓存（KV 不同），哈希需包含适配器标识；
6.  **精度**：缓存的 KV 与重新计算的在数值上应一致，但批组成不同可能有微小差异。

## 监控

关注 **前缀命中率（prefix cache hit rate）**、缓存块占用、TTFT 分布（命中 vs 未命中），见 [可观测
日志指标追踪](1058_LM_Deploy_Observability.md)。

## Reference

  - [vLLM Automatic Prefix
    Caching](https://docs.vllm.ai/en/latest/features/automatic_prefix_caching.html)
  - [SGLang: RadixAttention](https://arxiv.org/abs/2312.07104)
  - [Anthropic Prompt
    Caching](https://docs.anthropic.com/en/docs/build-with-claude/prompt-caching)
  - [Mooncake](https://arxiv.org/abs/2407.00079)
  - [LMCache](https://github.com/LMCache/LMCache)
