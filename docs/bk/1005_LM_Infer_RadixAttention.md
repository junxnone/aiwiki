-----

| Title     | LM Infer RadixAttention                                |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-02T11:09:00Z`                                 |
| Updated @ | `2026-12-02T11:09:00Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1005) |

-----

# RadixAttention

**RadixAttention** 是 SGLang 提出的 KV Cache 前缀复用机制：用\*\*基数树（Radix
Tree）\*\*管理所有请求的前缀，自动发现并共享任意粒度的公共前缀，并用 LRU 淘汰。属于 [LM
RoadMap](0858_LM_RoadMap.md)，对照 vLLM 的块哈希方案见 [Prefix
Cache](1002_LM_Infer_PrefixCache.md)。

## 基数树管理 KV

基数树把 token 序列按**公共前缀**合并为树的边，每条边（一段 token）对应一段已缓存的 KV：

``` mermaid
flowchart TD
    R["根"] --> A["系统提示（共享）"]
    A --> B["用户A：问题 1"]
    A --> C["用户B：Few-shot 示例"]
    C --> D["问题 2"]
    C --> E["问题 3"]
```

图中：系统提示被所有请求共享；Few-shot 示例被两个请求共享；分叉处才产生独立的叶子。

流程：

1.  **匹配**：新请求在树中做最长前缀匹配，命中部分直接复用 KV；
2.  **插入**：对未命中的后缀做 Prefill，并作为新节点（或分裂已有节点）插入树中；
3.  **引用计数**：正在使用的节点不可淘汰；
4.  **淘汰**：显存不足时对**无人引用的叶子**按 LRU 逐个驱逐，保留热点前缀；
5.  **缓存感知调度**：优先调度命中率高的请求（按匹配前缀长度排序），最大化复用。

## 与块哈希方案对比

| 维度   | RadixAttention（SGLang） | 块哈希（vLLM APC）            |
| ---- | ---------------------- | ------------------------ |
| 数据结构 | 基数树（token 粒度的边，可分裂）    | 固定块哈希表                   |
| 匹配粒度 | 可到单个 token             | 以块（如 16 token）为单位，未满块不缓存 |
| 树状共享 | 天然支持多级分叉               | 通过哈希链间接支持                |
| 淘汰   | 叶子优先的 LRU              | LRU                      |
| 调度   | 缓存感知（长前缀优先）            | FCFS（可配合路由）              |
| 开销   | 树维护，较轻                 | 哈希计算，较轻                  |

表中三列：维度、RadixAttention、块哈希。实际上现代 vLLM 与 SGLang
的命中效果接近，差别主要在调度策略与结构化生成生态。

## 适用的应用模式

SGLang 把 LLM 程序（多次调用、分支、并行）作为一等对象，RadixAttention 为这类程序提供自动复用：

  - **多轮对话**：历史自动复用；
  - **Few-shot / 分类**：大量请求共享示例；
  - **思维树 / 自洽性（多路径采样）**：共享推理前缀，分支后各自扩展，见
    [自我一致性与反思](1069_LM_Prompt_SelfConsistency.md)、[ReAct
    与思维树](1070_LM_Prompt_ReActToT.md)；
  - **Agent 多步调用**：每步复用此前上下文，见 [Agent
    架构与规划](1087_LM_Agent_Architecture.md)；
  - **RAG**：同一文档多问；
  - **结构化输出**（受约束解码）共享前缀，见 [约束解码
    Grammar](1010_LM_Infer_GrammarDecoding.md)。

SGLang 论文报告在这些工作负载上吞吐最高可提升 **5 倍**。

## 命中率的度量

$$ \\text{命中率}=\\frac{\\sum\\text{复用 token 数}}{\\sum\\text{提示 token 数}}
$$

其中：分子是所有请求中从缓存复用的 token 总数；分母是所有请求提示 token 总数。命中率直接决定节省的 Prefill
算力。SGLang 日志 / Prometheus 指标提供 `cache_hit_rate`，见 [可观测
日志指标追踪](1058_LM_Deploy_Observability.md)。

## 使用与调优

``` bash
python -m sglang.launch_server --model-path Qwen/Qwen2.5-7B-Instruct --port 30000
# RadixAttention 默认开启；关闭：--disable-radix-cache
```

调优点：

1.  **静态前缀放前、动态放后**（与 Prefix Cache 同理）；
2.  给 KV 池留足显存（`--mem-fraction-static`），缓存越大命中越高；
3.  多实例时使用**缓存感知路由**（SGLang router 按前缀匹配分发）；
4.  与 [Chunked Prefill](1004_LM_Infer_ChunkedPrefill.md)、[PD
    分离](1003_LM_Infer_Disaggregation.md) 组合使用；
5.  多租户注意侧信道风险，必要时隔离缓存。

## 局限

  - 对**无共享前缀**的负载（每个请求都独特）没有收益，反而占用显存；
  - 前缀中间任何 token 变化都会让其后的缓存失效；
  - LoRA 切换、不同采样参数不影响 KV，但不同适配器需分开缓存；
  - 树结构需要在多 GPU（TP）下保持各 rank 一致。

## Reference

  - [SGLang: Efficient Execution of Structured Language Model
    Programs](https://arxiv.org/abs/2312.07104)
  - [SGLang](https://github.com/sgl-project/sglang)
  - [LMSYS: Fast and Expressive LLM Inference with
    RadixAttention](https://lmsys.org/blog/2024-01-17-sglang/)
