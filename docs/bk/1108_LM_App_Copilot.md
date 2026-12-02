-----

| Title     | LM App Copilot                                         |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-02T12:05:47Z`                                 |
| Updated @ | `2026-12-02T12:05:47Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1108) |

-----

# 办公助手

**办公助手（Copilot）**把 LLM
嵌进日常办公软件：邮件、文档、表格、演示、会议、日程、知识库。核心是**在用户已有的数据与工作流里**提供帮助，而不是另开一个聊天窗口。属于
[LM RoadMap](0858_LM_RoadMap.md)。

## 典型功能

| 场景                         | 功能                         | 关键技术                                                                                          |
| -------------------------- | -------------------------- | --------------------------------------------------------------------------------------------- |
| **邮件**                     | 起草 / 回复、摘要长线程、提取待办、优先级分类   | 摘要、抽取、写作，见 [文档处理与摘要](1105_LM_App_Summarization.md)、[写作与翻译](1107_LM_App_WritingTranslation.md) |
| **文档（Word / Docs / 飞书文档）** | 写作润色、总结、基于资料生成、问答          | RAG + 写作                                                                                      |
| **表格（Excel / Sheets）**     | 自然语言公式 / 图表 / 分析、清洗数据、解释数据 | **代码执行 / 公式生成**，见 [数据分析与 Text2SQL](1106_LM_App_Text2SQL.md)                                   |
| **演示（PPT）**                | 由大纲 / 文档生成幻灯片、配图、讲稿        | 结构化生成 + 图像生成                                                                                  |
| **会议**                     | 实时转写、摘要、待办与负责人、会后跟进、会议问答   | ASR + 说话人分离 + 摘要，见 [语音识别 ASR](1126_LM_Speech_ASR.md)                                          |
| **日程 / 任务**                | 自然语言排会、冲突协调、提醒             | 工具调用（日历 API）                                                                                  |
| **企业搜索 / 知识问答**            | 跨系统检索（邮件、文档、IM、工单），带引用     | 权限感知 RAG，见 [智能搜索与问答](1104_LM_App_SmartSearch.md)                                              |
| **Agent 化办公**              | 跨应用完成多步任务（"整理上周客户反馈并发周报"）  | Agent + 工具 / MCP，见 [Agent 架构与规划](1087_LM_Agent_Architecture.md)                               |

表中三列：场景、功能、关键技术。

## 架构要点

``` mermaid
flowchart TD
    U["用户在办公应用内发起请求"] --> C["上下文收集：当前文档 / 选中内容 / 邮件线程 / 日程"]
    C --> R["Grounding：按用户权限检索企业数据（Graph / 索引）"]
    R --> P["提示组装 + 安全审核"]
    P --> M["LLM（可多模型 / 工具）"]
    M --> A["动作层：写入文档 / 发邮件草稿 / 建会议（需确认）"]
    A --> U
```

图中：先从用户当下上下文与有权限的企业数据中"接地"（Grounding），再生成；任何有副作用的动作都需用户确认。

### 1\. Grounding：与企业数据结合

  - 以**用户身份**检索，遵守文档 / 邮件的访问权限（"我看不到的，Copilot 也看不到"），见
    [知识库构建流程](1082_LM_RAG_KnowledgeBase.md)；
  - 统一索引 + 实时连接器；语义索引加速检索；
  - **过度共享暴露**：Copilot 会放大"文档权限设置过宽"的问题 → 上线前做**权限治理 / 敏感标签 / DLP**。

### 2\. 上下文工程

  - 当前文档（可能很长）+ 选中文本 + 用户指令 + 检索结果 + 个人偏好，需**优先级与压缩**，见
    [上下文压缩](1013_LM_Infer_ContextCompression.md)；
  - 与应用对象模型结合（Word 样式、Excel 区域、PPT 母版），生成**可直接落地的结构化内容**而非纯文本；
  - 对"修改选中内容"类操作，使用**精确的编辑指令 / diff**，保留格式。

### 3\. 动作与确认

  - 生成草稿 → **用户预览 / 修改 / 接受**，而非直接发送；
  - 写入类操作可撤销；
  - 外发（邮件、消息）、共享、删除需**显式确认**，见 [Agent 安全](1095_LM_Agent_Security.md)。

## 安全、合规与治理

| 风险                      | 对策                                                                              |
| ----------------------- | ------------------------------------------------------------------------------- |
| **数据越权暴露**              | 权限感知检索；敏感度标签；定期审查共享权限                                                           |
| **提示注入（经邮件 / 文档 / 网页）** | 外部内容视为不可信；高危动作需确认；输出审核，见 [提示注入与防护](1066_LM_Prompt_Injection.md)（如"零点击"外泄类漏洞的教训） |
| **数据驻留与训练使用**           | 明确企业数据不用于训练；区域部署；合规认证                                                           |
| **敏感信息外泄**              | DLP、脱敏、外部分享检测                                                                   |
| **审计与取证**               | 记录 Copilot 访问了哪些数据、产出了什么                                                        |
| **合规留存**                | 对话与生成内容纳入电子取证 / 保留策略                                                            |
| **幻觉**                  | 引用来源、数字核对、"AI 生成"标识                                                             |

表中两列：风险、对策。见
[私有化部署方案](1050_LM_Deploy_OnPremise.md)、[合规与监管概览](1160_LM_Safety_Regulation.md)。

## 评估与效果度量

  - **采用度**：激活率、周活、功能使用率、留存；
  - **效率**：任务完成时间（研究显示邮件 / 文档 / 会议类任务显著节省，但**因任务而异**）、会议后续跟进时间；
  - **质量**：输出被接受 / 修改的比例（接受率与保留率）、错误率、用户满意度；
  - **价值**：节省工时折算、流程周期缩短；
  - **风险**：越权暴露事件、DLP 命中；
  - 评测方法见
    [应用评测与观测](1102_LM_App_Observability.md)、[测试与持续评估](1113_LM_App_ContinuousEval.md)；用对照组（有
    / 无 Copilot）做 A/B，见 [A/B 测试](1056_LM_Deploy_ABTest.md)。

## 落地路线

1.  **选高频、痛点明确的场景**起步（会议纪要、邮件摘要 / 回复、文档问答）；
2.  **先做数据治理**（权限梳理、敏感标签）再放开检索；
3.  **试点小范围用户** → 收集反馈 → 逐步扩大；
4.  **培训与变更管理**：教用户写好提示、识别幻觉、保持"人在回路"；
5.  建立**使用政策**（哪些数据可输入、哪些输出需复核、披露要求）；
6.  持续运营：评测、反馈闭环、成本监控，见 [成本优化与削峰](1059_LM_Deploy_CostOptimization.md)；
7.  路线：从"辅助单点任务"走向"跨应用 Agent"。

## 产品与平台

  - **Microsoft 365 Copilot**、**Google Workspace Gemini**、**飞书 / 钉钉 /
    企业微信 / WPS AI**、Notion AI、Slack AI、Zoom AI Companion、Otter /
    Fireflies（会议）；
  - 自建：基于企业数据的 RAG + Agent，经 MCP 连接内部系统，见 [MCP
    与工具协议](1086_LM_Agent_MCP.md)、[LangChain 与
    LlamaIndex](1099_LM_App_LangChain.md)。

## 常见陷阱

1.  先上线后治理权限，导致内部敏感信息被"问出来"；
2.  把 Copilot 当全自动，缺少确认与审阅；
3.  忽视用户培训，期望过高后失望；
4.  只统计使用量，不衡量真实效率与质量；
5.  会议转写隐私未告知（录音 / 转写需同意）；
6.  成本失控（长文档 + 多次调用），缺乏配额。

## Reference

  - [Microsoft 365 Copilot
    文档](https://learn.microsoft.com/microsoft-365-copilot/)
  - [The Effects of Generative AI on High-Skilled
    Work](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=4945566)
  - [Early LLM-based Tools for Enterprise Information Workers Likely
    Provide Meaningful Boosts to Productivity
    (Microsoft)](https://www.microsoft.com/en-us/research/publication/early-llm-based-tools-for-enterprise-information-workers-likely-provide-meaningful-boosts-to-productivity/)
  - [OWASP LLM
    Top 10](https://owasp.org/www-project-top-10-for-large-language-model-applications/)
  - [Google Workspace with
    Gemini](https://workspace.google.com/solutions/ai/)
