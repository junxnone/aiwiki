-----

| Title     | LM Frontier KnowledgeGraph                             |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-02T13:10:06Z`                                 |
| Updated @ | `2026-12-02T13:10:06Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1191) |

-----

# 大模型与知识图谱

**大模型（LLM）**擅长语言理解与生成，但知识**隐含在参数里**：难更新、难溯源、会幻觉。**知识图谱（Knowledge Graph,
KG）**以**实体—关系—实体**三元组**显式**存储结构化知识：可查询、可解释、可校验，却构建成本高、覆盖有限。两者**互补**：LLM
帮助构建与查询 KG，KG 为 LLM 提供**可靠、可追溯的外部知识**。属于 [LM
RoadMap](0858_LM_RoadMap.md)，图检索见 [GraphRAG](1077_LM_RAG_GraphRAG.md)。

## 知识图谱回顾

  - **表示**：三元组 $(h,r,t)$（如 `(爱因斯坦, 出生于, 乌尔姆)`）；\*\*属性图（Property
    Graph，Neo4j）\*\*与 \*\*RDF / OWL（语义网）\*\*两大范式；
  - **本体（Ontology / Schema）**：定义实体类型、关系类型与约束（如 `Person --bornIn-->
    City`）；
  - **典型
    KG**：**Wikidata、DBpedia、YAGO、Freebase（已关闭）、ConceptNet（常识）、ATOMIC（推理）、UMLS
    / SNOMED CT（医学）、Gene Ontology、企业知识图谱（产品 / 客户 / 供应链）、Google Knowledge
    Graph**；
  - **查询语言**：**SPARQL（RDF）、Cypher / GQL（属性图）、Gremlin**；
  - **传统 KG 嵌入**：**TransE / RotatE / ComplEx /
    DistMult**（链接预测）、**GNN（R-GCN / CompGCN）**；
  - **传统难点**：构建（抽取）、对齐 / 消歧、补全、质量保证、更新、规模。

## LLM × KG 的三种关系

``` mermaid
flowchart TD
    A["LLM 与 KG"] --> B["KG 增强 LLM（KG → LLM）：用图谱提供事实、推理路径、约束，降低幻觉、可追溯"]
    A --> C["LLM 增强 KG（LLM → KG）：用 LLM 构建、补全、对齐、问答、查询生成"]
    A --> D["协同（LLM ⇄ KG）：双向迭代，神经符号结合（图上推理 Agent、KG-RAG、记忆）"]
```

图中：KG 提供"可靠的事实与结构"，LLM 提供"灵活的语言理解与推理"，二者相互增强，形成神经符号融合。

## 一、LLM 增强 KG：构建与利用

### 1\. 知识抽取与图谱构建

**从文本（文档 / 网页 / 论文 / 对话）自动构建图谱**：

| 步骤                            | 说明                                              | LLM 的作用                                                       |
| ----------------------------- | ----------------------------------------------- | ------------------------------------------------------------- |
| **命名实体识别（NER）**               | 找出实体及类型                                         | 零 / 少样本，处理开放类型                                                |
| **关系抽取（RE）/ 开放信息抽取（OpenIE）**  | 找实体间关系三元组                                       | 按本体约束输出 JSON 三元组                                              |
| **事件 / 属性抽取**                 | 事件论元、数值属性                                       | 结构化输出                                                         |
| **实体消歧与链接（EL）/ 共指消解**         | 把提及对齐到 KG 实体（"苹果"=公司？水果？）                       | 利用上下文 + 候选检索 + LLM 判别                                         |
| **实体对齐 / 本体对齐 / 合并**          | 跨源去重（"IBM" / "International Business Machines"） | 嵌入召回 + LLM 判断                                                 |
| **本体与模式归纳（Schema induction）** | 从数据归纳类型与关系体系                                    | LLM 提议并人工校对（**AutoKG、EDC：Extract-Define-Canonicalize、KGGen**） |
| **质量校验**                      | 去除错误三元组、冲突检测                                    | LLM 验证 + 规则 + 来源证据                                            |

表中三列：步骤、说明、LLM 的作用。

**提示示例（本体约束的三元组抽取）**：

``` text
实体类型：[Person, Organization, Location, Product]；关系类型：[founded, works_at, located_in, produces]
从 <text> 中抽取三元组，输出 JSON：[{"head": "...", "head_type": "...", "relation": "...", "tail": "...", "tail_type": "...", "evidence": "原文片段"}]。
只抽取文本明确陈述的事实；不确定的不要输出；关系必须来自给定类型列表。
```

**工程要点**：

  - 用 **evidence 字段保留来源句**（溯源）；**置信度**与多次采样一致性筛选；
  - **规范化（Canonicalization）**：同义关系 / 实体合并，避免图谱碎片化；
  - **成本**：全量文档逐块 LLM 抽取成本高——小模型 /
    微调专用抽取器（**UniversalNER、GoLLIE、KnowLM、GLiNER /
    GLiREL**）降本，见 [小模型 SLM](1031_LM_Compress_SLM.md)；
  - **图谱质量评估**：抽样精确率 / 召回率、冲突率；人工审核高价值子图；
  - 工具：**LlamaIndex PropertyGraphIndex、LangChain
    LLMGraphTransformer、Microsoft GraphRAG 索引、LightRAG、Neo4j LLM
    Knowledge Graph Builder、Graphiti（时序图）、Cognee、KGGen**，见 [LangChain 与
    LlamaIndex](1099_LM_App_LangChain.md)。

### 2\. 知识图谱补全与推理

  - **链接预测**：用 LLM（文本描述 +
    三元组）预测缺失关系（**KG-BERT、KG-LLM、KoPA、ChatRule**）——相比纯嵌入方法能利用**文本语义**，适合长尾实体；
  - **规则挖掘**：LLM 归纳逻辑规则（`works_at(x,y) ∧ located_in(y,z) →
    lives_in(x,z)`）；
  - **时序 KG / 事件推理**：预测未来事件（GenTKG、ICL 时序 KG）；
  - 局限：LLM 在多跳、复杂约束与大规模一致性上不如专用符号推理，需**与图查询 / 推理引擎结合**。

### 3\. 自然语言接口：KGQA 与查询生成

**问题**：用户用自然语言提问，系统转成 **SPARQL / Cypher** 查询图谱，返回精确答案（Text-to-Cypher /
Text-to-SPARQL）：

``` text
问：成立于 1998 年、总部在美国的搜索公司创始人是谁？
Cypher：MATCH (c:Company {founded_year: 1998})-[:HEADQUARTERED_IN]->(:Country {name:'USA'}), (p:Person)-[:FOUNDED]->(c) RETURN p.name
```

  - **优势**：精确、可审计、能做聚合 / 多跳 / 计数；
  - **难点**：Schema 理解（大图谱放不进提示 → **Schema 检索**）、实体链接、方言差异、复杂聚合；见 [数据分析与
    Text2SQL](1106_LM_App_Text2SQL.md) 中类似的 Schema 链接与执行校验方法；
  - **做法**：提示里提供精简 Schema +
    示例；用**执行反馈自我修正**；实体先链接再生成查询；**安全**：只读、白名单、AST
    校验、防注入；
  - **基准**：**WebQSP、CWQ、GrailQA、LC-QuAD 2.0、QALD、Mintaka、KQA
    Pro、Spider4SPARQL**。

## 二、KG 增强 LLM：接地与推理

### 1\. 为什么用 KG 增强 LLM

| LLM 的痛点          | KG 的补充               |
| ---------------- | -------------------- |
| **幻觉 / 不可靠事实**   | 结构化事实可核验、可约束输出       |
| **知识过时**         | 更新图谱即可，无需重训          |
| **不可溯源**         | 每个答案可追溯到三元组与来源       |
| **多跳推理弱 / 聚合不准** | 图遍历天然适合多跳、集合运算、计数    |
| **领域私有知识**       | 企业 / 行业 KG 作私有知识层    |
| **权限与合规**        | 图级访问控制（节点 / 关系级 ACL） |

表中两列：LLM 的痛点、KG 的补充。

### 2\. 集成方式

| 方式                            | 做法                                                                            | 例子                                                                                                                   |
| ----------------------------- | ----------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------- |
| **检索式（KG-RAG / GraphRAG）**    | 问题 → 识别实体 → 检索子图 / 路径 → 线性化为文本放入提示 → 生成，见 [GraphRAG](1077_LM_RAG_GraphRAG.md) | Microsoft GraphRAG、LightRAG、HippoRAG、**G-Retriever、KG-RAG、Think-on-Graph、ToG-2**                                     |
| **LLM 在图上探索（Agent 式推理）**      | LLM 作为"智能体"在图上迭代：选择关系、扩展邻居、剪枝、判断是否足够                                          | **Think-on-Graph（ToG）、Reasoning on Graphs（RoG：规划—检索—推理）、KG-Agent、GraphReader、StructGPT**                             |
| **LLM 生成 + 图查询（Text2Cypher）** | 见上文 KGQA                                                                      | Neo4j GraphCypherQAChain、LlamaIndex KnowledgeGraphQueryEngine                                                        |
| **图增强提示 / 知识注入**              | 把相关三元组作为上下文 / 知识卡片注入                                                          | KAPING、KG-augmented prompting                                                                                        |
| **预训练 / 微调中注入**               | 在训练数据中融入三元组 / 图结构；联合训练 LLM 与图编码器（GNN）作为软提示                                    | **ERNIE（百度，知识增强）、K-BERT、KEPLER、GraphGPT、LLaGA、GraphAdapter、G-Retriever（GNN + LLM）**                                  |
| **KG 作约束 / 验证器**              | 生成后用 KG 校验事实（事实核查、实体一致、本体约束解码）                                                | 幻觉检测，见 [幻觉检测与缓解](1162_LM_Safety_Hallucination.md)                                                                    |
| **KG 作 Agent 记忆**             | **时序知识图谱**存储用户 / 任务的长期记忆，支持关系与时间推理                                            | **Zep / Graphiti、Mem0 图记忆、Cognee**，见 [Agent 记忆](1088_LM_Agent_Memory.md)、[长期记忆与个性化](1096_LM_Agent_LongTermMemory.md) |

表中三列：方式、做法、例子。

### 3\. 子图检索与线性化

  - **实体识别与链接**：问题中的实体对齐到图谱节点；
  - **子图 / 路径检索**：$k$ 跳邻域、最短路径、**个性化 PageRank（HippoRAG）**、嵌入相似度 +
    剪枝、语义路径排序；
  - **线性化**：三元组列表、路径描述、自然语言化（"A 是 B 的创始人；B 位于 C"）、或**表格 / JSON**；
  - **剪枝与排序**：避免上下文被无关邻居淹没（节点度数大的"超级节点"）；
  - **向量 + 图混合**：用向量检索定位入口，图遍历扩展，见 [混合检索 BM25
    加向量](1079_LM_RAG_HybridSearch.md)。

多跳检索的覆盖直觉：若每跳召回率为 $p$，$n$ 跳链全部命中的概率约为

$$ P\_{\\text{chain}}\\approx p^{,n} $$

其中：$p$ 是单跳检索 / 推理的准确率；$n$
是跳数。**多跳误差指数累积**，因此需要用图结构的显式遍历（高精度）替代多次独立的向量检索，或引入验证
/ 回溯。

## 三、神经符号与结构化推理

  - **GNN +
    LLM**：用图神经网络编码子图为软提示（G-Retriever、GraphGPT、LLaGA、GraphToken）；让
    LLM 理解**图结构任务**（节点分类、图问答、最短路径、连通性）——基准
    **GraphQA、NLGraph、GraphInstruct、GraphArena**，发现 LLM
    在**纯图算法推理**上仍不稳定，需专门训练 / 工具（调用图算法库）；
  - **符号推理 + LLM**：规则引擎 / Datalog / Prolog /
    **逻辑编程（Logic-LM、LINC、SatLM：LLM
    翻译成逻辑形式，由求解器推理）**、**本体推理（OWL
    推理机）**——提升推理可靠性，见 [代码解释器与沙箱](1092_LM_Agent_CodeSandbox.md)
    的"把确定性计算外包"思想；
  - **知识编辑**：直接修改模型内部事实（ROME / MEMIT）——对大规模一致性仍具挑战，常不如"外置 KG + RAG"；
  - **统一的知识表示趋势**：LLM 在内部形成"隐式知识图谱"（实体—属性的线性表示、知识神经元、因果追踪），见
    [可解释性与可追溯](1161_LM_Safety_Interpretability.md)。

## 应用场景

| 场景                   | 价值                                                                            |
| -------------------- | ----------------------------------------------------------------------------- |
| **企业知识问答 / 数据中台**    | 打通多源异构数据（产品、客户、供应链），自然语言查询关系与聚合                                               |
| **金融风控 / 反欺诈**       | 股权关系、担保链、资金流图谱 + LLM 解读，见 [金融与法律大模型](1190_LM_Frontier_FinanceLegal.md)        |
| **医药 / 生物**          | 药物—靶点—疾病—基因图谱 + 文献 LLM，药物重定位与机制解释，见 [生物医药大模型](1189_LM_Frontier_Biomedical.md) |
| **电商 / 搜索推荐**        | 商品知识图谱 + LLM 理解意图、生成解释                                                        |
| **智能客服 / 运维（AIOps）** | 拓扑 / 依赖图谱 + 根因分析                                                              |
| **科学文献挖掘**           | 论文—概念—方法图谱，辅助发现，见 [科学发现与实验](1183_LM_Frontier_ScientificDiscovery.md)          |
| **情报 / 安全**          | 实体关系网络分析                                                                      |
| **教育**               | 学科知识图谱 + 个性化学习路径                                                              |
| **Agent 记忆与规划**      | 时序图记忆、任务依赖图，见 [Agent 架构与规划](1087_LM_Agent_Architecture.md)                    |

表中两列：场景、价值。

## 评估

  - **图谱构建质量**：三元组 Precision / Recall / F1（对照人工标注或已有
    KG）；实体对齐准确率；**抽取忠实度（evidence
    是否支持）**；
  - **KGQA**：Hits@1 / F1（WebQSP、CWQ、GrailQA）；**路径正确性**（推理链忠实）；
  - **KG-RAG 端到端**：答案正确率 / 忠实度 / 引用准确，**对比纯向量 RAG 与纯
    LLM**（真实任务上增益取决于是否多跳 / 聚合 / 全局），见 [RAG
    评估](1076_LM_RAG_Evaluation.md)；
  - **成本**：索引 token 成本（GraphRAG 高）、查询延迟；
  - **维护**：更新时延、一致性、版本。

## 挑战与对策

| 挑战                | 说明 / 对策                                                                                                       |
| ----------------- | ------------------------------------------------------------------------------------------------------------- |
| **构建成本高**         | LLM 抽取每个文档块；用小模型 / 微调抽取器、增量更新、只对高价值数据建图                                                                       |
| **抽取质量与幻觉**       | LLM 可能"编造"三元组；证据约束 + 校验 + 多模型一致 + 人工审核                                                                        |
| **图谱碎片化 / 实体歧义**  | 规范化与实体对齐；本体治理                                                                                                 |
| **本体与 Schema 设计** | 过度复杂难维护；从业务问题倒推最小 Schema，迭代演化                                                                                 |
| **大图与超级节点**       | 子图检索剪枝、度数限制、分层 / 社区摘要（GraphRAG）                                                                               |
| **时效与更新**         | 时序图（有效时间 / 事务时间）、增量更新，Graphiti 类                                                                              |
| **查询生成错误**        | Schema 检索 + 执行反馈 + 只读安全                                                                                       |
| **何时值得用图？**       | 并非所有场景都需要：**以局部事实查找为主**的场景，向量 / 混合检索足够；**多跳、聚合、全局综述、需要可解释与强结构约束**时才显著受益，见 [GraphRAG](1077_LM_RAG_GraphRAG.md) |
| **权限与隐私**         | 节点 / 关系级访问控制，图遍历可能泄露敏感关联，见 [隐私与数据泄露](1165_LM_Safety_Privacy.md)                                               |
| **可观测与评测**        | 缺少统一基准与工具；自建评测集，见 [评测集构建](1149_LM_Eval_DatasetConstruction.md)                                                |

表中两列：挑战、说明 / 对策。

## 技术栈

| 层          | 选项                                                                                                                                                                            |
| ---------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **图数据库**   | **Neo4j、NebulaGraph、TigerGraph、Memgraph、Amazon Neptune、ArangoDB、JanusGraph、Apache AGE（PostgreSQL 扩展）、FalkorDB、Kuzu（嵌入式）；RDF 三元组库：Apache Jena / Virtuoso / GraphDB / Stardog** |
| **向量 + 图** | Neo4j 向量索引、Weaviate（交叉引用）、Milvus + 图、SurrealDB，见 [向量数据库](1074_LM_RAG_VectorDB.md)                                                                                             |
| **抽取与构建**  | LlamaIndex / LangChain / GraphRAG / LightRAG / Cognee / Graphiti / Neo4j KG Builder / **DeepKE、OpenIE、UIE（通用信息抽取）**                                                           |
| **本体与推理**  | Protégé、OWL 推理机（HermiT、Pellet）、SHACL（约束校验）、Datalog                                                                                                                            |
| **图算法**    | NetworkX、igraph、Neo4j GDS、GraphScope、PyG / DGL（GNN）                                                                                                                           |
| **可视化与探索** | Neo4j Bloom、yFiles、Gephi、Cytoscape                                                                                                                                            |

表中两列：层、选项。

## 实践路线

1.  **先问"是否需要图"**：问题是否涉及**关系、多跳、聚合、全局综述**？否则先做向量 / 混合 RAG + 重排；
2.  **从小而精的 Schema 开始**（5–15 种实体与关系），围绕核心业务问题；
3.  **LLM 抽取 + 证据 + 人工抽检**，建立评测集（问题—期望子图—参考答案）；
4.  **混合检索**：向量找入口，图遍历扩展，必要时 Text2Cypher 处理聚合；
5.  **输出带来源与路径**，便于核验；
6.  **增量更新与版本化**；
7.  **评估增益**：对比纯向量 RAG，分类型（单跳 / 多跳 / 聚合 / 全局）报告；
8.  安全与权限：只读查询、节点级 ACL，见 [提示注入与防护](1066_LM_Prompt_Injection.md)。

## Reference

  - [Unifying Large Language Models and Knowledge Graphs: A
    Roadmap](https://arxiv.org/abs/2306.08302)
  - [From Local to Global: A Graph RAG Approach to Query-Focused
    Summarization](https://arxiv.org/abs/2404.16130)
  - [Think-on-Graph: Deep and Responsible Reasoning of LLM on Knowledge
    Graph](https://arxiv.org/abs/2307.07697)
  - [Reasoning on Graphs: Faithful and Interpretable LLM
    Reasoning](https://arxiv.org/abs/2310.01061)
  - [G-Retriever: Retrieval-Augmented Generation for Textual Graph
    Understanding and QA](https://arxiv.org/abs/2402.07630)
  - [Extract, Define, Canonicalize: An LLM-based Framework for Knowledge
    Graph Construction](https://arxiv.org/abs/2404.03868)
  - [HippoRAG](https://arxiv.org/abs/2405.14831) /
    [LightRAG](https://arxiv.org/abs/2410.05779)
  - [Zep: A Temporal Knowledge Graph Architecture for Agent
    Memory](https://arxiv.org/abs/2501.13956)
  - [Graph Retrieval-Augmented Generation: A
    Survey](https://arxiv.org/abs/2408.08921)
