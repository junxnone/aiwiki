-----

| Title     | LM RAG KnowledgeBase                                   |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-02T11:48:49Z`                                 |
| Updated @ | `2026-12-02T11:48:49Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1082) |

-----

# 知识库构建流程

RAG 效果的 70% 取决于**知识库本身的质量**。构建知识库不是"把文件扔进向量库"，而是一套**采集 → 清洗 → 结构化 → 索引 →
治理**的数据工程。属于 [LM RoadMap](0858_LM_RoadMap.md)，索引细节见 [文档切分与
Embedding](1073_LM_RAG_Chunking.md)。

## 全流程

``` mermaid
flowchart LR
    A["1 需求与范围"] --> B["2 数据源盘点与接入"] --> C["3 解析与清洗"] --> D["4 结构化与元数据"] --> E["5 切分与索引"] --> F["6 检索与问答服务"] --> G["7 评估与迭代"] --> H["8 更新与治理"]
    H --> B
```

图中：这是持续运转的闭环，更新与治理会回到数据接入。

## 1\. 需求与范围

  - 明确**用户与场景**（客服、内部 IT、研发、销售）、典型问题清单（先收集 50–200 个真实问题）；
  - 明确**成功标准**（正确率、拒答率、时延）与**不做什么**；
  - 判断是否适合 RAG：知识频繁更新、需引用来源 → 适合；见 [RAG
    与微调的取舍](1084_LM_RAG_VsFineTuning.md)。

## 2\. 数据源盘点与接入

| 来源        | 例子                                                 | 接入要点                                                           |
| --------- | -------------------------------------------------- | -------------------------------------------------------------- |
| 文档文件      | PDF、Word、PPT、Excel、Markdown                        | 版本、密级、重复稿                                                      |
| 内部系统      | Confluence、Notion、飞书 / 钉钉文档、SharePoint、GitLab Wiki | API 同步、权限映射                                                    |
| 工单 / 客服记录 | Jira、Zendesk、聊天记录                                  | 脱敏、取"已解决"高质量样本                                                 |
| 结构化数据     | 数据库、CRM、产品目录                                       | 转为文本 / 或走 Text2SQL，见 [数据分析与 Text2SQL](1106_LM_App_Text2SQL.md) |
| 网页 / 帮助中心 | 官网、公开文档                                            | 爬取合规、去导航噪声                                                     |
| 代码        | 仓库、API 文档                                          | 按函数 / 文件切分，保留路径                                                |
| 音视频       | 会议、培训                                              | ASR 转写，见 [多模态 RAG](1081_LM_RAG_Multimodal.md)                  |

表中三列：来源、例子、接入要点。

**权威性与优先级**：区分"官方最新版"与"过期草稿"；标记来源可信度，冲突时以高权威者为准。

## 3\. 解析与清洗

  - **解析**：PDF 版面 / 表格 / OCR，Word / PPT / HTML 转 Markdown，见 [文档与 OCR
    理解](1123_LM_VLM_DocumentOCR.md)；
  - **去噪**：页眉页脚、目录、广告、重复空白、乱码；
  - **去重**：精确（哈希）+ 近似（MinHash）；同一文档多个版本只保留最新，历史版本标记；
  - **质量过滤**：过短、无信息、机器翻译腔内容；
  - **敏感信息**：PII / 密钥 / 合同金额等脱敏或隔离，见
    [隐私与数据泄露](1165_LM_Safety_Privacy.md)；
  - **语言处理**：多语言标注，必要时翻译；
  - 解析质量**抽样人工检查**——解析错了，后面全错。

## 4\. 结构化与元数据

为每个文档 / 块附加元数据，支撑过滤、引用、权限与更新：

| 字段                                                      | 用途             |
| ------------------------------------------------------- | -------------- |
| `doc_id / chunk_id / source_url / title / heading_path` | 溯源与引用          |
| `doc_type / department / product / language`            | 过滤与路由          |
| `created / updated / version / valid_from / valid_to`   | 时效与版本，防止引用过期内容 |
| `acl（可见角色 / 用户组）`                                       | **权限控制**，检索时过滤 |
| `authority / confidence`                                | 冲突消解           |
| `summary / keywords / questions`（可选，LLM 生成）             | 增强检索（假设问题索引）   |

表中两列：字段、用途。

**增强手段**：为每块生成**摘要**与**可能被问的问题**（Hypothetical Questions）一并索引；生成文档级标题 /
摘要作上下文，见 [文档切分与 Embedding](1073_LM_RAG_Chunking.md) 的上下文化块。

## 5\. 切分与索引

  - 选择切分策略（递归 / 结构 / 父子块），块大小 300–800 token；
  - 嵌入模型选型，见 [Embedding 模型选型](1078_LM_RAG_EmbeddingModels.md)；
  - 向量库 + 倒排索引（混合检索），见 [向量数据库](1074_LM_RAG_VectorDB.md)、[混合检索 BM25
    加向量](1079_LM_RAG_HybridSearch.md)；
  - **索引版本化**：新建索引 → 评测 → 切换别名（蓝绿），避免线上直接改动；
  - 大规模增量构建用任务队列，见 [长任务与异步队列](1062_LM_Deploy_AsyncQueue.md)。

## 6\. 检索与问答服务

  - 查询改写 → 混合召回 → 重排 → 阈值 → 组装提示 → 生成 → 引用，见
    [查询改写与扩展](1080_LM_RAG_QueryRewrite.md)、[检索与重排序](1075_LM_RAG_Rerank.md)；
  - **提示约束**：仅依据资料回答、标注引用、无依据时拒答，见
    [系统提示与角色设定](1067_LM_Prompt_SystemPrompt.md)；
  - **权限过滤**在检索阶段完成（不能让 LLM 看到用户无权访问的内容再"请它别说"）；
  - 返回**引用来源**（标题、链接、页码）便于核验；
  - 记录检索与生成日志，见 [可观测 日志指标追踪](1058_LM_Deploy_Observability.md)。

## 7\. 评估与迭代

  - 构建评测集（真实问题 + 参考答案 + 相关片段），含"无答案"类，见 [RAG
    评估](1076_LM_RAG_Evaluation.md)；
  - 线上反馈（点赞 / 点踩、转人工）回流，定位**知识缺口**（没有相关文档）、**检索失败**、**生成问题**，见 [RAG
    常见问题排查](1083_LM_RAG_Troubleshooting.md)、[日志与用户反馈闭环](1114_LM_App_FeedbackLoop.md)；
  - 知识缺口 → 补文档；检索失败 → 调切分 / 嵌入 / 重排；生成问题 → 调提示 / 模型。

## 8\. 更新与治理

| 维度         | 做法                                                              |
| ---------- | --------------------------------------------------------------- |
| **增量更新**   | 监听源系统变更（Webhook / 定时扫描），按 `doc_id` + 内容哈希判断新增 / 修改 / 删除；只重算变化的块 |
| **删除与失效**  | 文档下线时同步删除向量与倒排（避免"幽灵知识"）；有效期到期自动失效                              |
| **版本管理**   | 保留版本，回答时可指明所依据版本；支持回滚                                           |
| **权限同步**   | 源系统权限变化及时同步到 ACL                                                |
| **质量治理**   | 内容负责人、定期审核、过期提醒、冲突检测                                            |
| **数据血缘**   | 记录每个块来自哪个文档、解析器版本、嵌入模型版本                                        |
| **嵌入模型升级** | 需全量重建索引（向量空间不兼容），用蓝绿切换                                          |
| **成本监控**   | 嵌入、存储、重建成本                                                      |
| **合规**     | 数据来源授权、版权、留存与删除请求                                               |

表中两列：维度、做法。

## 常见陷阱

1.  **垃圾进、垃圾出**：未清洗的 PDF 解析结果直接入库；
2.  **权限遗漏**：检索结果越权暴露；
3.  **过期内容**：新旧版本并存，答案互相矛盾；
4.  **一次性建库**：缺少更新机制，知识库逐步腐化；
5.  **没有评测集**：改动效果无法衡量；
6.  切分 / 元数据设计过早定死，后期重建成本高 → 保留**原始文档与解析中间结果**；
7.  忽略**无答案问题**与拒答策略。

## 工具与平台

  - 开源：**Dify、RAGFlow、FastGPT、AnythingLLM、LlamaIndex、LangChain、Haystack、Open
    WebUI、MaxKB、QAnything**；
  - 解析：Unstructured、Docling、MinerU、LlamaParse；
  - 向量 / 搜索：Milvus、Qdrant、pgvector、Elasticsearch；
  - 云：各厂商知识库产品（Bedrock Knowledge Bases、Azure AI Search、阿里云百炼、腾讯云 ES 等）。

## Reference

  - [RAGFlow](https://github.com/infiniflow/ragflow) /
    [Dify](https://github.com/langgenius/dify)
  - [LlamaIndex: Building Production
    RAG](https://docs.llamaindex.ai/en/stable/optimizing/production_rag/)
  - [Seven Failure Points When Engineering a RAG
    System](https://arxiv.org/abs/2401.05856)
  - [Anthropic: Contextual
    Retrieval](https://www.anthropic.com/news/contextual-retrieval)
  - [Retrieval-Augmented Generation for Large Language Models: A
    Survey](https://arxiv.org/abs/2312.10997)
