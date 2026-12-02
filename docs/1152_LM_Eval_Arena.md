---
Title | LM Eval Arena
-- | --
Created @ | `2026-12-02T12:32:28Z`
Updated @| `2026-12-02T12:32:28Z`
Labels | ``
Edit @| [here](https://github.com/junxnone/aiwiki/issues/1152)

---
# 人工评测与 Arena

自动指标与 LLM-Judge 都是**对人类判断的代理**。当目标是"人是否喜欢 / 觉得有用"时，**人工评测**是金标准。**Arena** 把人工评测做成**大规模众包、匿名成对对战**，是目前最受信任的聊天模型排名之一。属于 [LM RoadMap](0858_LM_RoadMap.md)，自动化版本见 [LLM-as-Judge](1151_LM_Eval_LLMJudge.md)。

## 人工评测的方式

方式 | 做法 | 适用
-- | -- | --
**绝对打分（Likert）** | 对单个回答在若干维度打 1–5 分 | 简单，但**标注者尺度不一致**，噪声大
**成对比较（Side-by-side）** | 同一提示两个回答，选更好 / 平局 | **最稳定、区分度高**，评测对话 / 写作的首选
**排序（Ranking）** | 对多个回答排序 | 信息量大，疲劳大
**错误标注（MQM / 事实核查）** | 标注错误类型与严重度（翻译 MQM、幻觉） | 精细诊断
**任务型（Task completion）** | 用户是否完成任务、耗时 | 最贴近业务
**专家评审** | 医生 / 律师 / 工程师评审专业内容 | 高风险专业领域
**可用性测试 / 访谈** | 观察真实使用 | 产品体验

表中三列：方式、做法、适用。

### 设计要点

- **清晰的评分标准 + 示例 + 培训**；
- **盲评 + 随机化顺序**（隐藏模型身份、打乱位置）；
- **多人标注**（每条 ≥ 3 人）+ 一致性分析（κ / α）；
- **黄金题（已知答案）**监控标注者质量；
- 控制**疲劳**（每批数量、休息）；
- 评审员选择：**领域匹配**（专业内容找专家，通用对话找普通用户），记录人口统计信息以评估偏差；
- 避免**诱导**（不要暗示哪个是新模型）；
- 伦理：告知有害内容暴露风险，提供退出与心理支持（安全评测）；报酬公平。

## Chatbot Arena（LMArena）

**机制**：用户在网站上输入任意提示 → 看到两个**匿名模型**的回答 → 投票选更好（或平局 / 都差）→ 揭示模型身份。累计**数百万次**真实用户投票，用统计模型估计强度排名。

```mermaid
flowchart LR
    U["用户输入提示"] --> A["匿名模型 A 的回答"]
    U --> B["匿名模型 B 的回答"]
    A --> V["用户投票：A 好 / B 好 / 平 / 都差"]
    B --> V --> R["Bradley–Terry 拟合 → 评分与置信区间 → 排行榜"]
```

图中：随机配对的匿名对战消除品牌偏见；大量投票用统计模型聚合为排名。

### 评分模型

**Elo（早期，在线更新）**：胜者加分、败者扣分，幅度取决于预期胜率。**Bradley–Terry（现用，批量最大似然）**更稳定、可给出置信区间：

$$
P(i\succ j)=\frac{e^{\beta_i}}{e^{\beta_i}+e^{\beta_j}},\qquad \hat\beta=\arg\max_\beta\sum_{(i,j,y)}\big[y\log P(i\succ j)+(1-y)\log P(j\succ i)\big]
$$

其中：$\beta_i$ 是模型 $i$ 的强度参数（转换成 Elo 分数标度）；$y\in\{0,1\}$ 为一次对战结果（平局记半胜）；对所有对战求对数似然最大。通过 bootstrap 重采样得到分数置信区间；**样本少 / 区间重叠的模型名次不能区分**。

### 扩展榜单

- **分类别榜**：编程、数学、长文本、指令遵循、**困难提示（Hard Prompts）**、多轮、多语言（中文 / 日文等）、创意写作；
- **风格控制（Style Control）**：统计上剔除**回答长度与 Markdown 格式**对投票的影响（人偏爱更长、排版更好的回答），得到更"实质"的排名；
- **其他 Arena**：**Vision Arena / WildVision**（多模态）、**Text-to-Image Arena / Artificial Analysis Image & Video Arena**（生图 / 视频）、**Search Arena**、**Copilot Arena / WebDev Arena**（代码，真实 IDE / 网页开发场景）、**Agent Arena**、**TTS Arena**（语音合成，见 [语音合成 TTS](1127_LM_Speech_TTS.md)）、**C-Eval 之外的 SuperCLUE / 司南 CompassArena**（中文），见 [HELM 与 OpenCompass](1147_LM_Eval_HELMOpenCompass.md)。

### 自动近似：Arena-Hard / MT-Bench / AlpacaEval

用 LLM-Judge 在**从 Arena 提取的高难提示**上模拟投票：**Arena-Hard-Auto**（与 Arena 排名相关性约 90%+）、**MT-Bench**（80 道多轮题）、**AlpacaEval 2（长度控制）**、**WildBench**，**便宜、可复现、适合迭代**，见 [LLM-as-Judge](1151_LM_Eval_LLMJudge.md)。

## Arena 的局限与争议

问题 | 说明
-- | --
**用户群与提示偏差** | 参与者偏技术爱好者 / 英语 / 特定任务；提示分布不代表你的用户
**偏好 ≠ 正确性** | 人偏爱流畅、自信、长、格式漂亮的回答，**对事实错误不敏感**（尤其难以核验时）→ 风格控制只缓解部分
**可被"刷榜"** | 针对 Arena 优化风格（取悦人类）、私有测试多个变体后只发布最优（《The Leaderboard Illusion》批评：私测与数据访问不均）、模型识别（水印式特征）后定向投票
**单轮为主** | 多轮、长上下文、工具使用评估不足
**成对比较的非传递性** | A > B、B > C 但 C > A 的情况；BT 模型假设传递
**难题评估弱** | 普通用户无法判断数学 / 代码 / 专业内容的对错
**安全与合规** | 用户数据隐私、有害提示
**统计** | 新模型投票少 → 区间宽；平局 / 弃权处理

表中两列：问题、说明。

## 如何在自己的产品里做"小 Arena"

1. **内部 / 灰度成对测试**：把新旧版本回答并排展示给内部用户 / 少量真实用户（盲评），统计**胜率**与置信区间；
2. **真实用户 A/B**：线上随机分流，看满意度、任务完成、重试率，见 [A/B 测试](1056_LM_Deploy_ABTest.md)；
3. **专家盲评小样本**（50–200 条）+ Judge 大样本扩展；
4. 胜率的二项置信区间：

$$
\hat p\pm z\sqrt{\frac{\hat p(1-\hat p)}{n}}
$$

其中：$\hat p$ 是新版本胜率（平局各算半胜）；$n$ 是有效对战数；$z=1.96$ 为 95% 置信。$\hat p=0.55$、$n=400$ 时区间约 ±4.9%，**不能说明显著更好**——需要更多样本或配对检验；
5. 记录**偏好原因**（自由文本 / 标签），指导改进。

## 何时用人工评测

场景 | 建议
-- | --
**发布前的关键对比**（新模型 / 大改版） | 人工成对盲评
**校准 Judge 与自动指标** | 人工标注子集
**主观质量（创意、语气、品牌调性）** | 人工为主
**高风险专业内容（医疗 / 法律 / 金融）** | 领域专家评审
**日常回归** | 自动化（规则 + Judge），见 [测试与持续评估](1113_LM_App_ContinuousEval.md)
**线上持续监控** | 用户反馈 + 抽样 Judge，见 [日志与用户反馈闭环](1114_LM_App_FeedbackLoop.md)

表中两列：场景、建议。

## Reference

- [Chatbot Arena: An Open Platform for Evaluating LLMs by Human Preference](https://arxiv.org/abs/2403.04132)
- [LMArena](https://lmarena.ai/)
- [Style Control (LMSYS blog)](https://lmsys.org/blog/2024-08-28-style-control/)
- [The Leaderboard Illusion](https://arxiv.org/abs/2504.20879)
- [Arena-Hard](https://arxiv.org/abs/2406.11939)
- [WildVision Arena](https://arxiv.org/abs/2406.11069)
- [Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena](https://arxiv.org/abs/2306.05685)

