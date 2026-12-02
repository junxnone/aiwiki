---
Title | LM Frontier FinanceLegal
-- | --
Created @ | `2026-12-02T13:10:03Z`
Updated @| `2026-12-02T13:10:03Z`
Labels | ``
Edit @| [here](https://github.com/junxnone/aiwiki/issues/1190)

---
# 金融与法律大模型

金融与法律是**文本密集、专业性强、合规要求高**的行业，天然适合大模型：研报分析、合同审查、法规检索、尽调、风控、客服。但它们也是**对错误零容忍**的领域——幻觉、泄密、偏见和监管责任是首要问题。属于 [LM RoadMap](0858_LM_RoadMap.md)，通用行业框架见 [教育与医疗等行业应用](1109_LM_App_VerticalDomains.md)，领域构建见 [领域模型构建流程](0969_LM_FT_DomainModel.md)。

## 金融大模型

### 应用地图

场景 | 说明 | 要点
-- | -- | --
**研究与分析** | 研报 / 财报 / 公告 / 电话会摘要与问答、行业对比、事件影响分析、卖方研究自动化 | 数字准确、引用来源、与数据库核对
**财务数据抽取** | 财报表格 / XBRL 抽取、发票 / 合同关键信息、KYC 文档 | 结构化输出 + 校验，见 [输出格式 JSON 与结构化](1068_LM_Prompt_StructuredOutput.md)、[文档与 OCR 理解](1123_LM_VLM_DocumentOCR.md)
**风控与反欺诈** | 反洗钱（AML）可疑交易叙述、信贷审批辅助、舆情与风险预警 | **可解释**、公平（不歧视）、监管合规
**智能客服与投顾** | 银行 / 保险 / 券商客服、产品答疑、**智能投顾（受严格监管）** | 适当性、风险揭示、不得承诺收益，见 [聊天机器人与客服](1103_LM_App_CustomerService.md)
**交易与量化** | 新闻 / 社交情绪、因子挖掘、研报生成策略想法、**LLM Agent 交易（FinAgent、TradingAgents、FinMem）** | **市场近似有效，信号弱且易过拟合**；回测偏差、前视泄漏
**合规与监管科技（RegTech）** | 监管文件解读、内部政策问答、合规检查、监管报送、反垄断 / 披露审查 | 与法规库 RAG
**保险** | 理赔审核、承保辅助、条款问答 | 欺诈检测
**运营与办公** | 会议纪要、报告撰写、代码（量化 / 风控脚本） | 数据保密

表中三列：场景、说明、要点。

### 代表模型与资源

- **BloombergGPT（50B，2023）**：363B 金融 token + 345B 通用 token 从零训练——**在金融任务上优于同期通用模型，但很快被 GPT-4 等通用大模型超越**，成为"**从零训练领域模型不一定划算**"的典型教训；
- **FinGPT（开源，LoRA 微调 + 金融数据管线）、FinMA / PIXIU、InvestLM、Fin-R1（金融推理模型，RL）、Fino1、XuanYuan（度小满轩辕）、DISC-FinLLM、CFGPT、Hithink / 同花顺问财、蚂蚁 Finix / 金融大模型、腾讯金融、JPMorgan IndexGPT / LLM Suite、Goldman Sachs GS AI、摩根士丹利（OpenAI 内部助手）、**Hunyuan-T1**（金融场景）**；
- **通用强模型 + RAG**（财报 / 公告库）已成为多数机构的主流方案；
- **数据**：SEC EDGAR（10-K / 10-Q / 8-K）、财报电话会、新闻、研报、XBRL、中国：巨潮 / 交易所公告 / 同花顺 / Wind / 东方财富（付费或授权）、FinTextQA、FiQA、FinQA、TAT-QA、ConvFinQA。

### 评估基准

基准 | 内容
-- | --
**FinQA / ConvFinQA / TAT-QA / DocFinQA** | 财报表格 + 文本的数值推理（含多轮）
**FinanceBench** | 基于真实 SEC 文件的问答（10K 条），检验"检索 + 推理"的真实表现——**早期 GPT-4-Turbo 配 RAG 仅 ~50%** 正确
**FLUE / FinBen / PIXIU / FinEval / CFLUE（中文）/ FinanceIQ / Fin-Eva** | 金融 NLP 综合评测（情感、分类、抽取、问答、风险）
**BizBench、FinSearchComp、Finance Agent Benchmark（Vals AI）** | Agent 式金融研究任务
**股票预测 / 交易回测** | **StockBench、InvestorBench、FinMem 回测**；**需严格避免前视偏差与数据泄漏**（模型训练数据可能含"未来"信息）
**CFA / 金融从业考试** | LLM 在 CFA Level I–III 上通过，但不代表实务能力

表中两列：基准、内容。

### 关键难点与风险

问题 | 说明 / 对策
-- | --
**数字与计算准确性** | LLM 易算错 / 抄错数；财报单位（万 / 亿）、口径（调整后 / 报告值）易混 | **用代码 / 计算器 / SQL 计算**，数值字段与数据源对账，见 [代码解释器与沙箱](1092_LM_Agent_CodeSandbox.md)、[数据分析与 Text2SQL](1106_LM_App_Text2SQL.md)
**时效性与数据延迟** | 市场信息秒级变化，模型知识截止 | RAG 接实时数据 / 工具；时间戳；避免过期结论
**前视偏差（Look-ahead bias）** | 回测时模型"已经知道"未来（训练数据泄漏），导致虚假高收益 | 使用训练截止日期之后的数据；匿名化实体 / 时间；**时间切分评测**，见 [评测集污染](1153_LM_Eval_Contamination.md)
**幻觉与虚假引用** | 编造财务数据 / 公司事件 | 强制引用来源与核验，见 [幻觉检测与缓解](1162_LM_Safety_Hallucination.md)
**可解释与审计** | 信贷 / 风控决策需向监管与客户解释 | 规则 / 可解释模型为主，LLM 辅助；决策日志；公平性，见 [可解释性与可追溯](1161_LM_Safety_Interpretability.md)、[偏见与公平性](1166_LM_Safety_Bias.md)
**市场操纵与羊群效应** | 大量机构使用相似 LLM 信号 → 同质化、系统性风险；对抗性虚假新闻 / 提示注入影响交易 Agent | 监管关注；风险控制；输入审核
**模型风险管理（MRM）** | 监管要求模型验证、监控、文档（美联储 SR 11-7、OCC、英国 PRA SS1/23、巴塞尔） | 将 LLM 纳入 MRM 框架，设定使用边界
**投资者适当性与误导** | 对零售客户的"AI 投顾"需合规（适当性、风险揭示）；SEC 对 "AI washing" 执法 | 披露、人工审核
**数据保密与内幕信息** | 客户 / 交易 / 未公开信息不得泄露给外部模型；信息隔离墙（Chinese wall） | 私有化部署、DLP、权限，见 [私有化部署方案](1050_LM_Deploy_OnPremise.md)、[隐私与数据泄露](1165_LM_Safety_Privacy.md)
**网络安全与欺诈** | 深度伪造语音 / 视频冒充高管（真实案例：香港 2500 万美元视频会议诈骗） | 多因素验证、检测，见 [生成内容检测](1144_LM_AIGC_Detection.md)

表中两列：问题、说明 / 对策。

### 落地模式

1. **RAG + 工具 + 人工复核**：财报 / 公告 / 研报库问答，**每个数字带出处**；
2. **半自动化报告**：LLM 起草，分析师审核；
3. **结构化抽取 + 规则校验**：发票 / 合同 / 财报，异常转人工；
4. **客服**：FAQ + 工具查询 + 严格合规话术；高风险（投资建议、投诉）转人工；
5. **谨慎对待交易应用**：研究用于信号探索，**不直接用于自动下单**，需严格回测与风控。

## 法律大模型

### 应用地图

场景 | 说明 | 要点
-- | -- | --
**法律检索与研究** | 法规 / 判例 / 学说检索、案例类比、争点归纳 | **必须有可核验引用**
**合同审查与起草** | 条款抽取、风险点标注、与标准模板 / 剧本对比（Playbook）、红线修改建议、谈判辅助 | 分段处理长文，见 [文档处理与摘要](1105_LM_App_Summarization.md)
**尽职调查（DD）** | 大量文件分类、关键条款汇总、异常识别（M&A 数据室） | 批量处理，见 [长任务与异步队列](1062_LM_Deploy_AsyncQueue.md)
**电子取证（e-Discovery）** | 相关性审查、特权识别、聚类（TAR 技术升级） | 可审计、可辩护
**诉讼辅助** | 起诉状 / 答辩状草稿、证据整理、庭审问题清单、**判决预测（谨慎）** | 律师全程负责
**合规与法规追踪** | 法规变化监测与影响分析 | 与知识库联动
**公共法律服务** | 法律咨询 / 法律援助分流、文书生成（劳动仲裁、离婚协议） | 免责声明、转人工
**司法辅助** | 类案推送、量刑辅助、文书校对、庭审记录（中国"智慧法院"） | 严格的辅助定位、可解释，避免替代裁判

表中三列：场景、说明、要点。

### 代表模型与产品

- **商业产品**：**Harvey（基于 OpenAI，多家顶级律所）、Thomson Reuters CoCounsel / Westlaw AI、Lexis+ AI（LexisNexis）、Casetext、Spellbook、Luminance、Ironclad、Robin AI、Legora**；
- **开源 / 学术**：**SaulLM（Equall，7B / 54B / 141B 法律领域继续预训练）、LawGPT_zh、ChatLaw、DISC-LawLLM、LexiLaw、**Lawyer LLaMA、通义法睿、北大 "ChatLaw"、**法律 BERT（Legal-BERT、LawFormer）**；
- **中文司法与法规数据**：中国裁判文书网、法律法规库、LeCaRD / CAIL（中国法律智能挑战赛）、JEC-QA（法考）；
- 通用强模型 + 法律 RAG 同样是主流。

### 评估基准

基准 | 内容
-- | --
**LegalBench（162 项法律推理任务，由法律专家构建，涵盖规则回忆、规则应用、结论推理、解释、修辞理解）** | 目前最全面的法律推理评测
**LexGLUE / LEXTREME（多语言）/ LawBench / LAiW / CAIL / JEC-QA / LeCaRD（中文）** | 分类、检索、问答
**Bar Exam / UBE / 司法考试** | GPT-4 在统一律师资格考试中曾报告约 90 百分位（后被质疑为被高估，重新估计约 68 百分位 / 对已通过者更低）——考试成绩需谨慎解读
**CUAD / ContractNLI / MAUD** | 合同条款抽取 / 蕴含 / 并购协议理解
**Stanford RegLab 对商业法律 AI 工具的评估** | 发现 Lexis+ AI、Westlaw AI 等 RAG 法律工具**仍有 17%–33% 的幻觉率**（"Hallucination-Free?"）
**Harvey BigLaw Bench / Vals Legal AI Report（VLAIR）** | 真实律师工作任务评测

表中两列：基准、内容。

### 关键难点与风险

问题 | 说明 / 对策
-- | --
**虚构案例与引用（Mata v. Avianca 等）** | 律师提交含 ChatGPT 编造判例的文书被制裁——此后全球多起类似案件，法院出台 AI 使用规定 | **所有引用必须独立核验**（官方数据库 / Shepardizing / KeyCite）；RAG 到权威库；引用校验器，见 [幻觉检测与缓解](1162_LM_Safety_Hallucination.md)
**法律时效与管辖** | 法规修订、地域差异（国家 / 州 / 省）、判例效力层级与是否被推翻 | 元数据（生效日期、管辖区、效力）；检索时过滤；持续更新
**推理与论证的细微性** | 例外、冲突规范、立法目的、证据标准、文化与语言细节 | 专家评审；复杂任务拆分
**保密与特权** | 律师—客户特权（Attorney-Client Privilege）、律所保密义务；上传客户文件到第三方可能破坏特权 | 私有化 / 零保留 / 企业协议，见 [隐私与数据泄露](1165_LM_Safety_Privacy.md)、[私有化部署方案](1050_LM_Deploy_OnPremise.md)
**无证执业与责任** | AI 不能执业；法律意见的责任在持证律师（ABA 正式意见 512：律师的胜任、保密、沟通、收费等义务） | 人在回路；披露义务；法院披露要求
**偏见与公平** | 量刑 / 保释风险评估（COMPAS 争议）、对弱势群体的偏见，见 [偏见与公平性](1166_LM_Safety_Bias.md) | 司法辅助应保守；可解释；审计
**可解释与正当程序** | 影响权利的决策需要理由，黑盒不可接受 | LLM 仅辅助，决策者负责
**法律领域的提示注入** | 合同 / 邮件中隐藏指令影响审查 Agent，见 [提示注入与防护](1066_LM_Prompt_Injection.md) | 隔离与确认
**数据与版权** | 判例库 / 法规库的授权（Westlaw / Lexis 付费）；训练数据版权，见 [版权与合规](1168_LM_Safety_Copyright.md) | 授权数据

表中两列：问题、说明 / 对策。

## 共同的技术方案

```mermaid
flowchart LR
    Q["用户问题 / 文档"] --> R["权威知识库 RAG：法规 / 判例 / 财报 / 公告（带元数据：时效、管辖、版本）"] --> T["工具：计算 / SQL / 引用校验 / 实时数据"] --> M["LLM（强推理）+ 结构化输出"] --> V["验证层：引用核验、数字对账、规则检查、一致性检测"] --> H["人工复核（持证专业人员）"] --> O["输出 + 来源 + 审计日志"]
```

图中：金融与法律的可靠方案是**强接地 + 工具 + 验证 + 人在回路**，而不是单纯依赖模型能力。

要点：

- **领域适配的策略**：通用强模型 + RAG 通常足够；对**私有部署 / 合规 / 成本**有要求时，用开源模型做**继续预训练 + SFT**（SaulLM 路线），见 [持续预训练](0963_LM_FT_ContinualPretrain.md)、[数据混合与领域适配](0965_LM_FT_DomainAdaptation.md)；
- **长文档处理**：财报 / 合同动辄数百页——分块 + 结构化解析（章节 / 表格）+ 检索 + 层次摘要，见 [提示压缩与长文本](1071_LM_Prompt_Compression.md)、[长上下文评测](1148_LM_Eval_LongContext.md)；
- **表格与数值**：保留表格结构（Markdown / HTML），数值计算交给代码；
- **引用到段落 / 页码**，可点击核验；
- **推理模型**可提升复杂推理（税务 / 复杂条款交互），但注意成本与过度自信，见 [推理模型 o1 与 R1](1178_LM_Frontier_ReasoningModels.md)；
- **审计与可追溯**：保存提示版本、检索片段、模型版本、输出与复核记录，见 [可观测 日志指标追踪](1058_LM_Deploy_Observability.md)、[提示词与模型管理](1111_LM_App_PromptModelManagement.md)；
- **多语言 / 多法域**：跨境法律与金融需要多语言与多法域的元数据管理。

## 监管与合规视角

- **金融**：模型风险管理（SR 11-7）、公平借贷（ECOA）、反洗钱、适当性（MiFID II / Reg BI）、中国金融监管对 AI 应用的指引（《金融领域大模型应用指引》类文件）、数据本地化；**EU AI Act 将信用评分与保险定价 AI 列为高风险**；
- **法律**：执业规则（ABA 512、各州律协 / 司法部门指引）、法院对 AI 使用的披露与认证要求、**无证执业（UPL）**风险、数据保护；
- **通用**：数据保护与跨境、可解释、人类监督、记录保存，见 [合规与监管概览](1160_LM_Safety_Regulation.md)。

## 实践建议

1. **明确"辅助而非替代"的定位**，设计人工复核流程与责任归属；
2. **权威数据源 + 强制引用**，对关键事实 / 数字 / 条文做自动核验；
3. **自建评测集**（真实任务 + 专家参考答案 + 应拒答样本），**含时间切分**，见 [评测集构建](1149_LM_Eval_DatasetConstruction.md)；公开基准（FinanceBench、LegalBench）仅作参考；
4. **安全与保密优先**：私有化 / 专属实例、DLP、权限隔离（信息墙 / 客户隔离）；
5. **红队**：幻觉引用、提示注入、越权、市场操纵场景，见 [红队测试与越狱](1163_LM_Safety_RedTeam.md)；
6. **持续监控**：错误案例、法规更新、模型漂移；
7. **培训用户**：理解局限、必须核验；
8. 谨慎进入**直接面向零售客户的投资建议 / 法律意见**，满足牌照与披露要求。

## Reference

- [BloombergGPT: A Large Language Model for Finance](https://arxiv.org/abs/2303.17564)
- [FinGPT](https://arxiv.org/abs/2306.06031) / [Fin-R1](https://arxiv.org/abs/2503.16252)
- [FinanceBench](https://arxiv.org/abs/2311.11944) / [FinQA](https://arxiv.org/abs/2109.00122)
- [LegalBench](https://arxiv.org/abs/2308.11462)
- [SaulLM-7B](https://arxiv.org/abs/2403.03883)
- [Hallucination-Free? Assessing the Reliability of Leading AI Legal Research Tools](https://arxiv.org/abs/2405.20362)
- [Large Legal Fictions: Profiling Legal Hallucinations in LLMs](https://arxiv.org/abs/2401.01301)
- [ABA Formal Opinion 512: Generative AI Tools](https://www.americanbar.org/news/abanews/aba-news-archives/2024/07/aba-issues-first-ethics-guidance-ai-tools/)
- [Federal Reserve SR 11-7: Model Risk Management](https://www.federalreserve.gov/supervisionreg/srletters/sr1107.htm)

