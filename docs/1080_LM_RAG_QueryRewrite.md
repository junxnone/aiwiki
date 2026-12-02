---
Title | LM RAG QueryRewrite
-- | --
Created @ | `2026-12-02T11:48:42Z`
Updated @| `2026-12-02T11:48:42Z`
Labels | ``
Edit @| [here](https://github.com/junxnone/aiwiki/issues/1080)

---
# 查询改写与扩展

用户的原始问题往往**简短、口语化、含指代、信息不全**，与文档的表述方式存在鸿沟，直接检索效果不佳。**查询改写与扩展**在检索前改善查询，是提升 RAG 召回的高性价比手段。属于 [LM RoadMap](0858_LM_RoadMap.md)，检索见 [混合检索 BM25 加向量](1079_LM_RAG_HybridSearch.md)。

## 问题来源

问题 | 例子
-- | --
**指代与省略（多轮）** | "那它的价格呢？"（"它"指前文产品）
**口语 / 模糊** | "电脑老卡怎么整"
**与文档术语不一致（词汇鸿沟）** | 用户说"退钱"，文档写"退款流程"
**复合问题** | "A 和 B 的区别以及各自适用场景？"（多个信息需求）
**过于简短 / 缺上下文** | "报错 500"
**需要推理才能知道查什么** | "去年营收最高的部门的负责人是谁？"（多跳）

表中两列：问题、例子。

## 技术路线

```mermaid
flowchart TD
    A["原始查询（含对话历史）"] --> B["指代消解 / 独立化（Condense）"]
    B --> C{"选择策略"}
    C --> D["重写 Rewrite：规范化、补全"]
    C --> E["扩展 Expansion：同义词、相关词、多个改写 Multi-Query"]
    C --> F["分解 Decomposition：拆成子问题（Step-back / Sub-queries）"]
    C --> G["假设文档 HyDE：先生成假想答案再检索"]
    D --> R["检索（可多路并行）→ 融合 → 重排"]
    E --> R
    F --> R
    G --> R
```

图中：先把多轮查询独立化，再按需选择重写、扩展、分解或 HyDE，多路检索后融合。

### 1. 对话式查询独立化（Condense Question）

用 LLM 结合历史把追问改写为**自包含的独立问题**：

```text
对话历史：
用户：介绍一下 Qwen2.5-72B。
助手：……（介绍）
用户：它支持多长的上下文？
改写后的独立问题：Qwen2.5-72B 支持的最大上下文长度是多少？
```

这是**多轮 RAG 必须有的步骤**，否则检索对"它"无能为力。

### 2. 重写（Rewrite）

- 纠错、规范化、补全缩写、统一术语（可借助术语表 / 同义词词典）；
- **Rewrite-Retrieve-Read**：训练小模型改写以适应检索器；
- 对关键词检索，改写为更像文档的关键词串。

### 3. 多查询扩展（Multi-Query / RAG-Fusion）

让 LLM 生成 3–5 个**不同表述**的查询，**并行检索，结果用 RRF 融合**：

```python
queries = llm(f"为下面的问题生成 4 个不同角度、不同措辞的检索查询，每行一个：\n{question}").splitlines()
fused = rrf([hybrid_search(q, 50) for q in [question] + queries])
```

提升召回、降低单一措辞的偶然性；代价是多次检索与一次 LLM 调用。

### 4. 问题分解（Decomposition）

- **子问题分解**：复合 / 多跳问题拆为若干子问题，分别检索与回答再综合（Least-to-Most、**Self-Ask**）；
- **迭代式（IRCoT / Agentic RAG）**：先答第一跳，用结果构造第二跳查询，见 [Agent 架构与规划](1087_LM_Agent_Architecture.md)；
- 适用：多跳推理、比较、聚合型问题。

### 5. Step-Back（退后一步）

先让模型提出一个**更抽象 / 更一般的问题**并检索，再结合具体问题回答："某某公司 2023 年 Q3 毛利率" → 先检索"该公司的财报与毛利率定义"。适合需要背景原理的问题。

### 6. HyDE（Hypothetical Document Embeddings）

用 LLM 对问题生成一个**假想的答案文档**（可能含错误细节），再用**该文档的嵌入**去检索——因为"答案文档"与真实文档的语言分布比"问题"更接近：

$$
\text{检索向量}=e\big(\text{LLM}(q)\big)\quad\text{而不是}\quad e(q)
$$

其中：$e(\cdot)$ 是嵌入函数；$\text{LLM}(q)$ 是模型生成的假想文档。效果：对零样本检索、术语鸿沟大的领域提升明显；风险：假想内容的**幻觉可能偏离**，对已有强检索器 / 良好嵌入的收益有限，可与原查询向量**取平均 / 双路融合**。

### 7. 元数据 / 结构化查询生成（Self-Query）

LLM 把自然语言解析为 **（语义查询 + 元数据过滤条件）**：

```text
问题："2024 年以后发布的、关于量化的论文"
→ query="量化", filter={"year": {"$gte": 2024}, "type": "paper"}
```

配合向量库的预过滤，精确缩小范围，见 [向量数据库](1074_LM_RAG_VectorDB.md)。

### 8. 查询路由

判断查询应走哪个索引 / 数据源 / 工具（向量库、SQL、图谱、网页搜索、直接回答），见 [GraphRAG](1077_LM_RAG_GraphRAG.md)、[数据分析与 Text2SQL](1106_LM_App_Text2SQL.md)。

## 选择指南

场景 | 推荐
-- | --
**多轮对话** | 查询独立化（必选）
词汇鸿沟、口语化 | 重写 + 同义词 / 多查询
复杂多跳 / 复合问题 | 分解 + 迭代检索
零样本、领域术语强 | HyDE（对比评估）
有结构化字段 | Self-Query 过滤
追求召回上限 | Multi-Query + RRF + 重排

表中两列：场景、推荐。

## 成本与延迟

- 每增加一次 LLM 改写，增加 **数百毫秒到数秒** 的延迟与 token 成本；
- 用**小模型 / 蒸馏模型**做改写；
- **缓存**常见查询的改写结果；
- 对简单问题**跳过改写**（路由判断是否需要）；
- 多查询并行检索降低等待；
- 评估改写的**净收益**（召回 / 正确率提升 vs 延迟、成本），见 [RAG 评估](1076_LM_RAG_Evaluation.md)。

## 风险与陷阱

1. **改写偏离原意**（语义漂移、丢失关键约束）→ 保留原查询一路并行，融合；
2. **幻觉注入**（HyDE / 扩展引入不存在的实体）；
3. 过度扩展带来噪声 → 重排与阈值过滤，见 [检索与重排序](1075_LM_RAG_Rerank.md)；
4. 多轮历史很长时独立化出错 → 只取最近若干轮 + 摘要；
5. 查询中含**敏感信息 / 注入文本**会被改写放大，见 [提示注入与防护](1066_LM_Prompt_Injection.md)；
6. 评测集要包含多轮、指代、口语化问题，否则看不到改写的价值。

## Reference

- [Precise Zero-Shot Dense Retrieval without Relevance Labels (HyDE)](https://arxiv.org/abs/2212.10496)
- [Query Rewriting for Retrieval-Augmented LLMs](https://arxiv.org/abs/2305.14283)
- [Take a Step Back](https://arxiv.org/abs/2310.06117)
- [RAG-Fusion](https://arxiv.org/abs/2402.03367)
- [Self-Ask](https://arxiv.org/abs/2210.03350)
- [Interleaving Retrieval with Chain-of-Thought (IRCoT)](https://arxiv.org/abs/2212.10509)

