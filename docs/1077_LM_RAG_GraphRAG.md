---
Title | LM RAG GraphRAG
-- | --
Created @ | `2026-12-02T11:48:32Z`
Updated @| `2026-12-02T11:48:32Z`
Labels | ``
Edit @| [here](https://github.com/junxnone/aiwiki/issues/1077)

---
# GraphRAG

传统向量 RAG 擅长"找到相关片段"，但对**需要跨文档综合、全局概览、多跳关系**的问题效果差（如"这批文档的主要主题是什么？""A 与 C 通过谁联系？"）。**GraphRAG** 先把文档构建成**知识图谱**，再基于图结构做检索与总结。属于 [LM RoadMap](0858_LM_RoadMap.md)，相关见 [大模型与知识图谱](1191_LM_Frontier_KnowledgeGraph.md)。

## 向量 RAG 的短板

问题类型 | 向量 RAG 表现
-- | --
局部事实查询（"X 的价格是多少？"） | 好
**全局性问题**（"语料库的核心主题？"，Query-Focused Summarization） | **差**：Top-$k$ 片段无法覆盖全貌
**多跳推理**（"A 的供应商的董事是谁？"） | 差：需要多次链式检索
**实体关系 / 聚合**（"哪些公司与 X 有合作？"） | 差：信息分散，片段独立

表中两列：问题类型、向量 RAG 表现。

## Microsoft GraphRAG 流程

```mermaid
flowchart LR
    D["文档"] --> C["切分文本单元"] --> X["LLM 抽取实体、关系、声明"] --> G["构建知识图谱"] --> CD["社区检测（Leiden）：层次化聚类"] --> S["LLM 生成每个社区的摘要（多层）"]
    S --> Q1["全局查询：Map-Reduce 汇总社区摘要"]
    G --> Q2["局部查询：从相关实体出发，取邻居、关系与原文"]
```

图中：索引阶段用 LLM 抽取图并做社区摘要；查询阶段分**全局搜索**（用社区摘要）与**局部搜索**（实体邻域）。

### 索引阶段

1. **实体与关系抽取**：LLM 从每个文本块抽取（实体名、类型、描述）与（源—目标—关系描述—强度）；多轮"gleaning"补漏；
2. **图构建与合并**：同名实体去重合并，描述汇总；
3. **社区检测**：Leiden 算法把图划分为层次化社区（粗 → 细）；
4. **社区摘要**：LLM 为每个社区（自底向上）写摘要，描述其主题、关键实体与关系。

### 查询阶段

模式 | 做法 | 适用
-- | -- | --
**Global Search** | 对社区摘要做 Map（各自回答并打分）→ Reduce（汇总高分回答） | 全局性、概括性问题
**Local Search** | 查询 → 嵌入匹配相关实体 → 扩展到邻居实体、关系、相关文本块、社区报告 → 生成 | 针对具体实体的问题
**DRIFT Search** | 结合局部与全局，动态跟进 | 混合

表中三列：模式、做法、适用。

## 其他图 RAG 方案

方案 | 特点
-- | --
**LightRAG** | 双层检索（实体级 + 主题级）、增量更新、成本比 GraphRAG 低
**HippoRAG（1/2）** | 受海马体启发，实体图 + Personalized PageRank，擅长多跳
**LlamaIndex PropertyGraphIndex / KnowledgeGraphIndex** | 框架内的图索引
**LangChain + Neo4j（GraphCypherQAChain）** | LLM 生成 Cypher 查询图数据库
**Neo4j GraphRAG / NebulaGraph / Memgraph** | 图数据库方案，向量 + 图联合
**Graphiti / Zep** | **时序**知识图谱，用于 Agent 记忆，见 [长期记忆与个性化](1096_LM_Agent_LongTermMemory.md)
**KG-RAG / 先查询已有知识图谱** | 使用企业既有图谱（本体已定义）

表中两列：方案、特点。

## 图检索的几种方式

- **子图检索**：识别问题中的实体 → 取 $n$ 跳邻域子图 → 线性化为文本喂给 LLM；
- **路径检索**：找实体间的最短 / 若干路径解释关联；
- **Text-to-Cypher / SPARQL**：LLM 把问题翻译成图查询语言，**精确**但依赖 schema 与翻译质量；
- **Personalized PageRank**：以问题实体为种子扩散，取高分节点（HippoRAG）；
- **混合**：向量检索找入口实体 + 图遍历扩展。

## 收益与代价

维度 | GraphRAG
-- | --
**收益** | 全局问题、多跳、实体聚合明显更好；答案更全面多样；可解释（可追溯到实体 / 关系 / 来源）
**索引成本** | **高**：LLM 抽取每个块，数百万 token 起步；大语料可达数百美元以上（GraphRAG 论文的主要批评点）
**更新** | 增量更新复杂（社区需重算）；LightRAG 等改进
**查询成本** | Global 搜索需汇总大量摘要，较贵、较慢
**质量风险** | 抽取错误 / 遗漏 / 实体消歧失败传播到图；提示与 schema 需要领域调优
**运维** | 图存储、版本、可视化

表中两列：维度、GraphRAG。

## 何时用 GraphRAG

```mermaid
flowchart TD
    A["你的问题类型？"] --> B{"以局部事实查询为主？"}
    B -- "是" --> C["向量 / 混合检索 + 重排 足够，见 检索与重排序"]
    B -- "否：需要全局综述 / 多跳 / 实体关系" --> D{"语料有明确实体与关系？"}
    D -- "是（企业知识、法律、医药、情报、调研）" --> E["GraphRAG / LightRAG / HippoRAG"]
    D -- "否（松散叙述文本）" --> F["先尝试：层次摘要 + 多查询 + 迭代检索"]
```

图中：多数场景先用向量 / 混合检索；只有明确需要全局与多跳能力时才引入图方案。

## 落地建议

1. **先建基线**：混合检索 + 重排的 RAG，并建立评测集（含全局 / 多跳问题），见 [RAG 评估](1076_LM_RAG_Evaluation.md)；
2. 试点**小语料**验证收益再扩大，估算索引成本；
3. **抽取质量**：定制实体类型与关系类型提示、示例；用较小 / 便宜模型做抽取，强模型做摘要；
4. **实体消歧与规范化**（别名、缩写）；
5. 图 + 向量**混合**：图提供结构，向量提供细节原文；
6. 保存**来源与证据**（溯源 / 引用）；
7. 若已有结构化知识图谱（企业本体），优先直接用，不必重新抽取。

## Reference

- [From Local to Global: A Graph RAG Approach to Query-Focused Summarization](https://arxiv.org/abs/2404.16130)
- [GraphRAG (Microsoft)](https://github.com/microsoft/graphrag)
- [LightRAG](https://arxiv.org/abs/2410.05779)
- [HippoRAG](https://arxiv.org/abs/2405.14831)
- [Graph Retrieval-Augmented Generation: A Survey](https://arxiv.org/abs/2408.08921)

