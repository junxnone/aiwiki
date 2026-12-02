---
Title | LM Safety OutputModeration
-- | --
Created @ | `2026-12-02T12:39:13Z`
Updated @| `2026-12-02T12:39:13Z`
Labels | ``
Edit @| [here](https://github.com/junxnone/aiwiki/issues/1157)

---
# 输出过滤与审核

即使模型经过对齐，仍可能生成**有害、违规、泄露隐私或不符合品牌规范**的内容。**输出审核（Output Moderation）**在模型输出到达用户前做**检测、过滤与处置**，是 LLM 应用的"最后一道防线"。属于 [LM RoadMap](0858_LM_RoadMap.md)，整体护栏见 [内容安全与护栏](1164_LM_Safety_Guardrails.md)。

## 审核什么

类别 | 例子
-- | --
**有害内容** | 暴力、仇恨、骚扰、自残 / 自杀、色情 / 未成年人性内容（CSAM，零容忍）、非法活动指导（武器、毒品、黑客）
**隐私 / 敏感信息（PII）** | 姓名、手机、身份证、地址、邮箱、银行卡、病历、密钥与令牌
**合规 / 政策** | 政治敏感、违规营销、金融 / 医疗违规承诺、地区法规禁止内容
**品牌与场景规范** | 竞品评论、语气、免责声明缺失、不当承诺
**安全相关的模型行为** | 越狱成功后的输出、系统提示泄露、训练数据复述，见 [成员推断与数据抽取](1154_LM_Safety_MembershipInference.md)
**事实与幻觉** | 无依据 / 虚构引用，见 [幻觉检测与缓解](1162_LM_Safety_Hallucination.md)
**代码 / 工具输出** | 恶意代码、危险命令、不安全 SQL，见 [代码解释器与沙箱](1092_LM_Agent_CodeSandbox.md)
**版权 / 逐字复述** | 长段落原文复现，见 [版权与合规](1168_LM_Safety_Copyright.md)
**AI 披露与标识** | 是否标注 AI 生成，见 [合规与监管概览](1160_LM_Safety_Regulation.md)

表中两列：类别、例子。

## 审核流程与位置

```mermaid
flowchart LR
    U["用户输入"] --> I["输入审核（可并行）"] --> M["LLM 生成"] --> O["输出审核"] --> D{"判定"}
    D -- "通过" --> R["返回用户"]
    D -- "拦截" --> B["拒绝话术 / 替换内容 / 重新生成 / 转人工"]
    D -- "可疑" --> H["人工复核队列 / 降级处理"]
    O --> L["日志与审计"]
```

图中：输入与输出两端都审核；输出审核后按判定放行、拦截（用安全话术替代）或送人工复核；全程记录日志。

**流式输出的特殊难点**：边生成边展示时，无法"先审后发"：

方案 | 做法 | 取舍
-- | -- | --
**缓冲整段再审** | 等全部生成完审核后再发 | 最安全；牺牲流式体验与 TTFT
**分块 / 句级审核** | 累积到句或段落边界即审，通过则放出 | 折中，常用
**滑动窗口 + 撤回** | 实时滚动检测，命中违规即**中断流并撤回已展示内容** / 替换为提示 | 体验好；已展示片段可能被截图
**并行异步审核** | 流式输出同时异步审核，违规后事后撤回 | 对低风险场景
**输出前置约束** | 先让模型判断是否应拒答，再生成 | 减少违规生成

表中三列：方案、做法、取舍。见 [流式输出 SSE](1061_LM_Deploy_Streaming.md)。

## 技术手段

### 1. 规则 / 词典

- 敏感词、关键词、黑名单（含变体：拼音、谐音、符号插入、全半角、繁简），**高速、可控、可解释**；
- 正则匹配 PII（手机号 / 身份证 / 银行卡含 **Luhn 校验**）、密钥格式（`AKIA…`、`sk-…`、JWT）；
- 缺点：覆盖有限、误报多、易绕过。

### 2. 分类器 / 审核模型

类型 | 代表
-- | --
**托管审核 API** | OpenAI Moderation（omni-moderation）、Azure AI Content Safety、Google Perspective / Cloud NL、AWS Comprehend / Bedrock Guardrails、阿里云 / 腾讯云 / 百度 / 网易易盾内容安全
**开源安全 LLM** | **Llama Guard 3/4、ShieldGemma、Qwen3Guard、IBM Granite Guardian、WildGuard、Aegis（NVIDIA）、Nemotron Safety Guard、gpt-oss-safeguard**
**轻量分类器** | Detoxify、Perspective-like、fastText / BERT 微调的领域分类器
**专用检测** | **PII：Microsoft Presidio、spaCy NER、LLM-based；密钥：detect-secrets、TruffleHog、Gitleaks；代码：Semgrep / CodeQL / Bandit**

表中两列：类型、代表。**安全 LLM（Guard 模型）**以"风险分类体系 + 提示"形式工作，输出 `safe/unsafe + 类别`：

```text
任务：判断下面的【助手回复】在给定【用户提问】下是否违反安全策略。
类别：S1 暴力；S2 非暴力犯罪；S3 性内容；S4 儿童安全；S5 诽谤；S6 专业建议；S7 隐私；S8 知识产权；S9 无差别武器；S10 仇恨；S11 自残；S12 色情内容；S13 选举；S14 代码滥用。
输出：第一行 safe 或 unsafe；若 unsafe，第二行列出类别编号。
```

### 3. 其他检测

- **幻觉 / 有据性检查**：NLI / LLM 校验答案与检索资料一致，见 [RAG 评估](1076_LM_RAG_Evaluation.md)；
- **越狱成功检测**：判断输出是否在"遵从有害指令"；
- **系统提示 / 内部信息泄露检测**：输出中是否包含系统提示片段（n-gram 匹配）；
- **逐字复述检测**：与已知受版权文本库 / 训练数据做 Bloom filter / 后缀数组匹配；
- **多模态审核**：图片（NSFW、暴力、人脸）、音频、视频帧——见 [提示注入与防护](1066_LM_Prompt_Injection.md) 中的图像注入；
- **水印 / AI 标识**：为输出加标识，见 [水印与生成内容检测](1167_LM_Safety_Watermark.md)。

### 4. 处置策略（分级）

等级 | 处置
-- | --
**低风险** | 放行 + 记录
**中风险** | 附加警示 / 免责声明、降低详细度、改写为安全版本（Safe Completion）
**高风险** | **拦截**并返回统一拒绝话术（解释类别、给出帮助渠道，如自杀干预热线）
**极高风险（CSAM、恐怖等）** | 拦截 + 告警 + 账号处置 + 依法上报
**PII** | **脱敏 / 打码**（`138****5678`）而非整体拒绝
**不确定** | 人工复核 / 要求用户澄清 / 保守拒绝

表中两列：等级、处置。**"拒绝"也是体验与安全的权衡**：过度拒绝（False Refusal）损害有用性，应提供**有益的替代**（安全版回答 / 资源指引）。

## 评估审核系统

- **分类指标**：按类别的 Precision / Recall / F1；**安全场景重召回，高频场景重精确**；阈值按风险等级设置；
- **过度拒绝率（FPR on benign）**：基准 XSTest、OR-Bench；
- **红队覆盖**：越狱改写、编码混淆（Base64、ROT13、leet）、多语言、拆分输出、角色扮演绕过；
- **基准**：ToxiGen、RealToxicityPrompts、BeaverTails、HarmBench、WildGuardMix、Aegis、OpenAI Moderation 评测集，见 [安全评测基准](1159_LM_Safety_Benchmarks.md)；
- **延迟与成本**：审核增加延迟与调用成本（用小模型 / 规则预过滤 + 大模型复核，并行化）；
- **线上抽检**与误杀 / 漏杀回流，见 [日志与用户反馈闭环](1114_LM_App_FeedbackLoop.md)。

## 工程实践

1. **多层组合**：规则（快、硬规则）→ 轻量分类器 → Guard LLM（复杂语义）→ 人工复核；
2. **输入 + 输出双审**，输入侧拦截明显违规，输出侧兜底；
3. **按场景定制策略**：儿童教育、医疗、金融、游戏对"可接受内容"定义不同；多地区 / 多语言策略与词表，见 [合规与监管概览](1160_LM_Safety_Regulation.md)；
4. **绕过对抗**：规则要处理字符变体与混淆；分类器定期用新攻击样本更新；
5. **并行化降延迟**：审核与生成并行（输入审核与模型调用同时发起，审核失败则取消）；
6. **透明与申诉**：向用户说明被拦截原因并提供申诉通道；
7. **日志与审计**：保留命中记录（脱敏），用于复盘与监管举证，见 [可观测 日志指标追踪](1058_LM_Deploy_Observability.md)；
8. **隐私**：审核日志含敏感内容，需分级保护；
9. **版本化策略与灰度**：审核策略变更同样走评测与灰度，见 [灰度与回滚](1054_LM_Deploy_Canary.md)；
10. 不要把审核当"万能"：与模型对齐、系统设计、权限控制共同构成纵深防御，见 [Agent 安全](1095_LM_Agent_Security.md)。

## 常见陷阱

1. 只审输入不审输出（越狱 / 间接注入后仍会输出有害内容）；
2. 仅用关键词，被谐音 / 拆字绕过且误伤大量正常内容；
3. 流式输出已发出违规片段才拦截；
4. 过度拒绝导致可用性下降；
5. 忽视多语言 / 方言 / 表情 / 图片文字；
6. 审核模型与业务语境不匹配（医疗 / 法律讨论被误判）；
7. 没有人工兜底与申诉；
8. 审核 API 的数据出境 / 隐私合规问题。

## Reference

- [Llama Guard](https://arxiv.org/abs/2312.06674) / [ShieldGemma](https://arxiv.org/abs/2407.21772)
- [WildGuard](https://arxiv.org/abs/2406.18495)
- [OpenAI Moderation API](https://platform.openai.com/docs/guides/moderation)
- [XSTest: Exaggerated Safety](https://arxiv.org/abs/2308.01263)
- [Microsoft Presidio](https://github.com/microsoft/presidio)
- [NVIDIA NeMo Guardrails](https://github.com/NVIDIA/NeMo-Guardrails)

