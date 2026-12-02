---
Title | LM App SmartSearch
-- | --
Created @ | `2026-12-02T12:05:32Z`
Updated @| `2026-12-02T12:05:32Z`
Labels | ``
Edit @| [here](https://github.com/junxnone/aiwiki/issues/1104)

---
# 智能搜索与问答

传统搜索返回"链接列表"，用户需自己阅读整合。**LLM 驱动的智能搜索**直接给出**带引用的综合答案**（Perplexity、Bing Copilot、AI Overviews），企业内部则是**企业搜索 / 知识问答**。属于 [LM RoadMap](0858_LM_RoadMap.md)，核心机制是 RAG，见 [LM RAG](0461_LM_RAG.md)。

## 与传统搜索的区别

维度 | 传统搜索 | AI 搜索 / 问答
-- | -- | --
输出 | 排序的链接 + 摘要 | **综合答案 + 引用来源**
查询理解 | 关键词 / 语义匹配 | **对话式、多轮、复杂问题（多跳、对比）**
交互 | 一次一查 | 追问、澄清
挑战 | 排序相关性 | **事实性、引用准确、时效、幻觉、成本、延迟**

表中三列：维度、传统搜索、AI 搜索 / 问答。

## 架构：搜索增强生成

```mermaid
flowchart LR
    Q["用户问题"] --> U["查询理解：意图、改写、拆解、是否需要搜索"] --> S["检索：Web 搜索 / 企业索引（多路）"] --> F["抓取与清洗：正文提取、去重、分块"] --> R["重排与筛选"] --> G["生成：基于资料综合作答 + 行内引用"] --> V["校验：引用核对、拒答判断"] --> O["答案 + 来源 + 追问建议"]
```

图中：与 RAG 相同，但检索对象常是**开放网络 / 海量企业数据**，更强调查询理解、抓取质量与引用核验。

### 1. 查询理解

- 判断**是否需要检索**（常识 / 闲聊直接答，时效 / 事实类先搜）；
- 改写、扩展、**拆解为子查询并行搜索**，见 [查询改写与扩展](1080_LM_RAG_QueryRewrite.md)；
- 多轮指代消解；
- 类型识别（导航 / 事实 / 比较 / 总结 / 本地 / 购物）以选择数据源与展示形式。

### 2. 检索与数据源

- **Web**：搜索引擎 API（Bing / Google / Brave / Bocha / SerpAPI / Tavily / Exa）、自建爬虫 + 倒排 / 向量索引；
- **企业**：内部文档、IM、邮件、代码、工单、数据库，**统一索引 + 权限**，见 [知识库构建流程](1082_LM_RAG_KnowledgeBase.md)；
- **混合检索 + 重排**，见 [混合检索 BM25 加向量](1079_LM_RAG_HybridSearch.md)、[检索与重排序](1075_LM_RAG_Rerank.md)；
- **时效与权威**：来源可信度加权、发布时间过滤，新闻类优先近期；
- 垂直数据：知识图谱、结构化数据（天气、股价、百科卡片）。

### 3. 抓取与内容处理

- 网页正文抽取（去导航 / 广告）、JS 渲染、反爬与礼貌抓取（遵守 robots.txt 与版权）；
- 重复 / 近重复去除、同源聚类；
- 长文分块 + 选取与问题最相关的片段，见 [文档切分与 Embedding](1073_LM_RAG_Chunking.md)。

### 4. 答案生成与引用

- 提示要求：**仅依据资料作答、行内引用 `[1][2]`、信息冲突时说明、资料不足时如实说明**；
- **引用粒度**：句子级引用优于段落级；生成后**核验引用是否真的支持该句**（NLI / LLM 校验），降低"引用幻觉"；
- 展示：来源卡片（标题、站点、时间）、可点击核验；
- **追问建议（Related questions）**驱动深入探索。

### 5. 深度研究（Deep Research）

对复杂问题，Agent **多轮搜索—阅读—推理—再搜索**，产出长报告：

- 规划研究提纲 → 并行子 Agent 检索 → 汇总 → 反思缺口 → 补充检索 → 撰写带引用报告，见 [多 Agent 协作](1089_LM_Agent_MultiAgent.md)、[计划与反思](1091_LM_Agent_PlanReflect.md)；
- 分钟级延迟，成本高，适合高价值问题；产品：OpenAI / Gemini / Perplexity Deep Research、开源 GPT-Researcher、WebThinker、Search-R1（RL 训练的搜索 Agent）。

## 评估

维度 | 指标 / 方法
-- | --
**答案正确性** | 对照标准答案 / 人工评审；基准：**SimpleQA、BrowseComp、FRAMES、HotpotQA、NQ、FreshQA（时效）、CRAG**
**引用质量** | Citation Precision（引用是否支持）/ Recall（陈述是否有引用）
**忠实度** | 答案是否被来源支持，见 [RAG 评估](1076_LM_RAG_Evaluation.md)
**覆盖与全面性** | 要点覆盖（深度研究）
**时效性** | 对新事件的正确率
**延迟与成本** | 端到端时间、搜索次数、token
**用户满意** | 点击来源率、追问率、👍

表中两列：维度、指标 / 方法。见 [评测总览](1145_LM_Eval_MMLU.md)。

## 挑战与对策

挑战 | 对策
-- | --
**幻觉与错误引用** | 强约束提示、引用核验、低置信拒答、来源可信度
**来源质量参差 / SEO 垃圾 / 虚假信息** | 权威源白名单与加权、交叉验证（多来源一致）
**冲突信息** | 显式呈现分歧与时间，不强行给唯一答案
**时效性** | 实时检索、日期过滤；模型知识截止时说明
**搜索结果被注入**（网页隐藏指令） | 视网页为不可信，见 [提示注入与防护](1066_LM_Prompt_Injection.md)
**版权与出版商关系** | 遵守 robots / 许可、归因链接、引流，见 [版权与合规](1168_LM_Safety_Copyright.md)
**延迟** | 并行搜索、流式输出、小模型做改写 / 重排，见 [流式输出 SSE](1061_LM_Deploy_Streaming.md)
**成本** | 缓存搜索结果、控制抓取量、路由简单问题到无需搜索的路径
**企业权限** | 检索层 ACL 过滤，避免越权可见

表中两列：挑战、对策。

## 企业搜索要点

- **连接器**覆盖 Confluence / SharePoint / Drive / Slack / Jira / GitHub 等；
- **权限映射**与实时同步（用户只搜到有权看的内容）；
- 人名 / 项目 / 内部术语的**同义词与别名**；
- **个性化与上下文**（部门、角色、近期活动）；
- 搜索日志与"零结果查询"分析，驱动内容与索引改进；
- 产品 / 方案：Glean、Microsoft 365 Copilot、Elastic / OpenSearch + LLM、Vertex AI Search、阿里 / 腾讯企业知识库等。

## Reference

- [Perplexity 的架构与实践访谈 / 博客](https://www.perplexity.ai/hub)
- [WebGPT](https://arxiv.org/abs/2112.09332)
- [Search-R1](https://arxiv.org/abs/2503.09516)
- [BrowseComp](https://arxiv.org/abs/2504.12516) / [SimpleQA](https://arxiv.org/abs/2411.04368)
- [Enabling LLMs to Generate Text with Citations (ALCE)](https://arxiv.org/abs/2305.14627)
- [GPT-Researcher](https://github.com/assafelovic/gpt-researcher)

