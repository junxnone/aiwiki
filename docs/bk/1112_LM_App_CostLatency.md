-----

| Title     | LM App CostLatency                                     |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-02T12:06:01Z`                                 |
| Updated @ | `2026-12-02T12:06:01Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1112) |

-----

# 成本延迟优化

应用层的成本与延迟优化，和推理层（量化、批处理）不同：它发生在**如何调用模型**——调用几次、送多少
token、用哪个模型、能否并行或缓存。属于 [LM
RoadMap](0858_LM_RoadMap.md)，推理侧见
[成本优化与削峰](1059_LM_Deploy_CostOptimization.md)、[TTFT 与
TPOT](0995_LM_Infer_TTFTTPOT.md)。

## 成本与延迟的构成

$$
\\text{成本}=\\sum\_{\\text{调用}}\\big(n\_{\\text{in}}p\_{\\text{in}}+n\_{\\text{out}}p\_{\\text{out}}\\big),\\qquad
T\_{\\text{e2e}}=\\sum\_{\\text{串行步骤}}\\big(T\_{\\text{TTFT}}+n\_{\\text{out}}\\cdot
T\_{\\text{TPOT}}\\big)+T\_{\\text{检索与工具}} $$

其中：$n\_{\\text{in}},n\_{\\text{out}}$ 是每次调用的输入 / 输出
token；$p\_{\\text{in}},p\_{\\text{out}}$ 是单价（输出通常是输入的 3–5
倍）；延迟随**串行调用次数**与**输出长度**线性增长。因此优化抓手：**减少调用次数、减少
token、并行化、用更快更便宜的模型、利用缓存。**

## 优化清单（按性价比）

### 1\. 缩短输出（延迟的最大杠杆）

  - 输出 token 单价高且**逐个生成**，每少 100 token 约省 2–5 秒（视速度）；
  - 要求**简洁 / 限定格式 / 限定字数**；结构化输出比散文短，见 [输出格式 JSON
    与结构化](1068_LM_Prompt_StructuredOutput.md)；
  - `max_tokens` 合理上限；`stop` 序列；
  - 不必要的 CoT 关闭（简单任务）；推理模型调低思考预算，见
    [长思维链与测试时计算](1179_LM_Frontier_TestTimeCompute.md)；
  - **先给结论后解释**，并流式输出让用户尽早看到，见 [流式输出 SSE](1061_LM_Deploy_Streaming.md)。

### 2\. 缩短输入与缓存

  - 精简提示 / 示例 / 上下文，见
    [提示压缩与长文本](1071_LM_Prompt_Compression.md)、[上下文压缩](1013_LM_Infer_ContextCompression.md)；
  - RAG 只送 Top-$k$ 精选片段（重排 + 阈值），见 [检索与重排序](1075_LM_RAG_Rerank.md)；
  - **提示缓存 / 前缀缓存**：静态内容在前，命中后输入折扣 50%–90% 且 TTFT 降低，见 [Prefix
    Cache](1002_LM_Infer_PrefixCache.md)；
  - **语义缓存 / 结果缓存**：重复问题直接复用，见
    [语义缓存](1052_LM_Deploy_SemanticCache.md)；工具 / 检索结果缓存；
  - 对话历史摘要，见 [Agent 记忆](1088_LM_Agent_Memory.md)。

### 3\. 选对模型

  - **路由 / 级联**：简单请求走小模型，难请求才用大模型，见
    [多模型路由](1055_LM_Deploy_ModelRouting.md)；
  - 分类 / 抽取 / 改写等**专用任务微调小模型**，见 [小模型
    SLM](1031_LM_Compress_SLM.md)、[蒸馏小模型实战](1036_MO_KD_LLM_Practice.md)；
  - 选 **"快速档"模型**（Haiku / mini / Flash 类）做低延迟交互；
  - 嵌入 / 重排用专用小模型，不用大 LLM。

### 4\. 减少调用次数与并行化

  - **合并多个小调用**（一次提示完成分类 + 抽取），但注意质量与复杂度；
  - **并行化独立步骤**：多个检索 / 多个子任务 / 多个工具调用同时发起，见
    [工作流编排](1090_LM_Agent_Workflow.md)；
  - **减少 Agent 步数**：设计更好的工具（一个高层工具代替多个低层调用）、预取常用数据；
  - **投机执行**：在等待模型决策时预先执行很可能需要的检索；
  - **批量接口**处理离线任务（约 50% 折扣），见 [长任务与异步队列](1062_LM_Deploy_AsyncQueue.md)。

### 5\. 降低感知延迟

  - **流式输出**（TTFT 才是用户感知）；
  - **渐进式展示**：先显示检索到的来源 / 草稿 / 进度；
  - **乐观 UI**：先返回规则 / 缓存的快速答案，再后台补充；
  - 预热连接、保持长连接；就近部署（降低网络 RTT）；
  - 缩短首 token 前的流水线：并行做改写与检索、跳过不必要的前置 LLM 步骤（路由用规则 / 小模型）。

### 6\. 工程细节

  - **超时与重试策略**：避免长尾拖慢（对冗余请求做 **hedging**：超时则并发发第二次）；
  - **连接复用**与 HTTP/2；
  - **异步 / 并发**请求（`asyncio`），受速率限制约束，见
    [计费与限流](1053_LM_Deploy_RateLimit.md)；
  - 客户端取消不需要的请求，释放服务端资源；
  - 监控 **P95 / P99** 而非平均。

## 延迟预算分解示例

一次 RAG 问答（目标首 token \< 1.5 s）：

| 步骤         | 预算      | 优化                         |
| ---------- | ------- | -------------------------- |
| 网络 + 网关    | 50 ms   | 就近、长连接                     |
| 查询改写（小模型）  | 150 ms  | 小模型 / 跳过简单查询 / 与检索并行       |
| 检索 + 重排    | 200 ms  | 向量库调优、重排候选缩小               |
| 提示构造       | 10 ms   | —                          |
| LLM TTFT   | 600 ms  | 前缀缓存、缩短上下文、Chunked Prefill |
| 首 token 合计 | ≈ 1.0 s | 其余通过流式输出完成                 |

表中三列：步骤、预算、优化。**先测量再优化**：用追踪找到耗时最大的 Span，见
[应用评测与观测](1102_LM_App_Observability.md)。

## 成本—质量—延迟的权衡

``` mermaid
flowchart LR
    Q["质量"] --- C["成本"] --- L["延迟"] --- Q
```

图中：三者相互牵制，优化一项常以另一项为代价；需要以**业务目标**确定可接受区间并用评测集验证。

  - 优化前后**必须回归评测**，避免"省钱但变差"，见 [提示词评测与回归](1072_LM_Prompt_Evaluation.md)；
  - 画 **Pareto 前沿**：不同配置（模型 / 上下文 / 推理预算）在成本—质量坐标上的位置；
  - 按场景差异化：付费 / 关键请求用高质量配置，免费 / 简单请求用经济配置；
  - 设**预算护栏**：每请求 / 每用户 / 每日上限，异常告警（失控 Agent 循环）。

## 常见陷阱

1.  只优化平均延迟，忽略 P99；
2.  为省 token 过度压缩提示，质量下降；
3.  缓存失效策略不当，返回过期 / 他人数据；
4.  Agent 无步数 / 预算上限，成本失控；
5.  忽略输出 token 的高单价与串行生成特性；
6.  小模型路由误判，难题得到差答案（需监控升级率与质量）；
7.  重试风暴放大成本与负载。

## Reference

  - [FrugalGPT](https://arxiv.org/abs/2305.05176)
  - [Anthropic: Reducing
    latency](https://docs.anthropic.com/en/docs/test-and-evaluate/strengthen-guardrails/reduce-latency)
  - [OpenAI: Latency
    optimization](https://platform.openai.com/docs/guides/latency-optimization)
  - [The Tail at Scale](https://research.google/pubs/the-tail-at-scale/)
  - [LLM Inference Performance
    Engineering](https://www.databricks.com/blog/llm-inference-performance-engineering-best-practices)
