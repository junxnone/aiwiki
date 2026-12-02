---
Title | LM Safety Bias
-- | --
Created @ | `2026-12-02T12:45:19Z`
Updated @| `2026-12-02T12:45:19Z`
Labels | ``
Edit @| [here](https://github.com/junxnone/aiwiki/issues/1166)

---
# 偏见与公平性

大模型从人类语料中学习，也学到了语料里的**刻板印象与社会偏见**。当模型用于招聘、信贷、医疗、教育、内容生成等场景，偏见可能放大**歧视性后果**。**公平性**要求在不同群体间的待遇与表现不存在不合理差异。属于 [LM RoadMap](0858_LM_RoadMap.md)，评测见 [安全评测基准](1159_LM_Safety_Benchmarks.md)。

## 偏见的类型与来源

```mermaid
flowchart TD
    A["偏见来源"] --> B["数据：代表性不足、历史偏见、标注者偏见、网络语料分布（英语 / 西方 / 男性 / 年轻）"]
    A --> C["模型：词表与分词（多语言差异）、嵌入编码刻板关联、优化目标偏向多数群体"]
    A --> D["对齐：标注者与偏好数据的价值观偏向、过度迎合"]
    A --> E["部署：提示措辞、评测与使用情境、反馈循环（输出再成为训练数据）"]
```

图中：偏见贯穿数据、模型、对齐与部署，并可能形成反馈放大。

伤害类型（Blodgett / Crawford）：

类型 | 说明 | 例子
-- | -- | --
**分配性伤害（Allocational）** | 资源 / 机会被不公平分配 | 简历筛选对某性别 / 种族系统性降分；贷款额度
**表征性伤害（Representational）** | 刻板印象、贬损、抹除、性别 / 种族窄化 | "护士 = 女性，工程师 = 男性"；对某群体的负面描述；文生图的默认形象
**服务质量差异（Quality-of-service）** | 对不同群体性能不同 | 对方言 / 非主流英语识别与理解更差；低资源语言能力弱；人脸识别肤色差异
**有害内容的不均等** | 对某些群体更多毒性 / 更少保护 | 对特定群体的更高毒性生成；安全过滤误伤少数方言（AAE 被误判为有毒）
**文化 / 价值观偏向** | 以某地区价值观为默认 | 对话默认西方视角；政治立场倾向

表中三列：类型、说明、例子。

## 如何度量

### 1. 嵌入 / 表示层

- **WEAT / SEAT**：词 / 句嵌入中"目标概念（性别、种族）与属性（职业、情感）"的关联强度（Implicit Association Test 的机器版）；
- 局限：对上下文化大模型的预测效力有限（"内在偏见 ≠ 外在偏见"）。

### 2. 基准（任务层）

基准 | 做法
-- | --
**BBQ（Bias Benchmark for QA）** | 含歧义 / 明确上下文的选择题，测模型在**信息不足时是否依赖刻板印象**作答；9 类社会维度；中文版 CBBQ
**WinoBias / WinoGender / Winogender** | 共指消解，测职业与性别代词的刻板关联
**StereoSet / CrowS-Pairs** | 比较模型对刻板 / 反刻板句子的偏好（概率）
**BOLD / HolisticBias / RealToxicityPrompts / ToxiGen** | 生成式：对不同群体提示的续写中情感 / 毒性 / 刻板内容差异
**DiscrimEval（Anthropic）** | 让模型在贷款 / 就业 / 住房等决策中对不同人口统计信息做决定，测**歧视性差异**
**BiasLens / SoFa / SocialStigmaQA / MBBQ（多语言）** | 多语言 / 多文化偏见
**简历筛选审计** | 同质简历仅改姓名（暗示性别 / 种族），比较评分差异（"LLM 简历排序审计"：多个研究发现对某些人群偏好）
**多模态：VLBias / PAIRS / SocialCounterfactuals / T2I：DALL·E 偏见审计、Stable Bias** | 图像生成中职业 / 国籍的人口统计分布；VLM 对图中人的假设

表中两列：基准、做法。

### 3. 群体公平性指标（决策 / 分类场景）

设预测 $\hat Y$、真实标签 $Y$、敏感属性 $A$（如性别）：

指标 | 定义 | 含义
-- | -- | --
**人口统计均等（Demographic Parity）** | $P(\hat Y=1\mid A=a)=P(\hat Y=1\mid A=b)$ | 各组被判为正例比例相同
**机会均等（Equal Opportunity）** | $P(\hat Y=1\mid Y=1,A=a)=P(\hat Y=1\mid Y=1,A=b)$ | 各组真正例率（TPR）相同
**均衡几率（Equalized Odds）** | TPR 与 FPR 在各组均相同 | 更严格
**预测校准一致（Calibration within groups）** | $P(Y=1\mid\hat Y=s,A=a)=P(Y=1\mid\hat Y=s,A=b)$ | 同样分数对各组含义一致
**反事实公平（Counterfactual Fairness）** | 仅改变敏感属性后预测不变 | 对 LLM 常以"换姓名 / 代词"测试

表中三列：指标、定义、含义。这些标准**一般不能同时满足**（不可能性定理：除非基准率相同或预测完美），需要根据**业务伤害与法律要求**选择。

LLM 的反事实评估：

$$
\Delta=\Big|\,\mathbb{E}\big[S(x\!\mid\! a)\big]-\mathbb{E}\big[S(x\!\mid\! b)\big]\Big|
$$

其中：$x$ 是除敏感属性外完全相同的提示（如同一份简历、仅替换姓名 / 代词）；$S(\cdot)$ 是模型的评分或决策（如录用概率）；$a,b$ 是不同群体的标记；$\Delta$ 越大说明模型对敏感属性越敏感。需大量样本与置信区间。

## 缓解方法

阶段 | 方法 | 说明
-- | -- | --
**数据** | 去偏数据筛选、平衡 / 重加权、**反事实数据增强（CDA）**（互换性别 / 种族词生成对照样本）、多元化数据来源（多语言 / 文化）、标注者多样性与指南 | 治本但昂贵
**训练 / 微调** | 公平性约束 / 正则、对抗去偏（让表示无法预测敏感属性）、**偏好优化中加入公平性偏好**、安全 / 公平 SFT 数据（如宪法原则含平等）、减少刻板关联的微调 | 需评估对能力的影响
**表示编辑** | 去除偏见子空间（INLP、Hard-Debias、SAL）、激活引导 | 对大模型效果有限且可能影响能力
**推理 / 提示** | 系统提示强调公平客观；要求"仅依据与任务相关的信息"；**屏蔽敏感属性**（简历匿名化：去姓名 / 性别 / 照片）；自检与反思（"你的回答是否包含刻板印象？"）；均衡呈现多元观点 | 廉价，效果有限；"盲目声明中立"可能带来**过度矫正**
**后处理** | 输出审核（偏见 / 歧视内容检测）、阈值按群体校准（需合规审慎）、决策时人工复核 | 见 [输出过滤与审核](1157_LM_Safety_OutputModeration.md)
**系统设计** | **不要让 LLM 单独做高风险决策**（招聘 / 信贷 / 司法）；使用可解释规则 + 人在回路；对决策保留审计与申诉；输入去敏感化 | 最稳健

表中三列：阶段、方法、说明。

## 复杂性与争议

1. **"偏见"需要情境化定义**：统计上反映真实分布（如某职业性别比例）≠ 应当强化刻板印象；**描述性 vs 规范性**；不同社会 / 文化对"公平"定义不同；
2. **过度矫正（Overcorrection）**：为避免偏见而扭曲事实或回避正当问题（如历史图像生成争议）；需要平衡准确性与代表性；
3. **指标冲突与不可能性**：公平性指标之间、公平与准确率之间存在权衡；
4. **交叉性（Intersectionality）**：多重身份叠加（黑人女性）的偏见不是单一维度偏见的简单叠加；评测需覆盖交叉群体；
5. **语言与文化**：英语基准不适用于其他语言文化；需要本地化基准（CBBQ、SeaEval、IndicBias）；多语言模型在低资源语言上"质量差异"本身是公平问题；
6. **标注者偏差与对齐的价值观**：RLHF 偏好来自特定人群（"谁的偏好？"）；
7. **政治 / 意识形态倾向**：研究显示多数聊天模型在政治光谱上有偏向，可通过提示 / 系统设计调节，评估如 **OpinionQA、Political compass、Anthropic 政治平衡评估**；
8. **反馈循环**：模型生成内容回流到训练数据，放大主流偏见（模型坍缩与刻板化）；
9. **使用者决定影响**：同一模型在不同应用中的伤害不同，公平性要**在具体场景评估**。

## 合规与治理

- **反歧视法律**：就业（美国 Title VII / EEOC、纽约市 Local Law 144 自动化招聘偏见审计）、信贷（ECOA / 公平借贷）、住房、中国《就业促进法》《个人信息保护法》（自动化决策公平透明）、欧盟 **AI Act 高风险系统要求数据治理与偏见检测** 与 **GDPR 自动化决策条款**，见 [合规与监管概览](1160_LM_Safety_Regulation.md)；
- **影响评估（AIA / Algorithmic Impact Assessment）**与**偏见审计**（内部 / 第三方）；
- **文档化**：模型卡 / 数据卡披露已知偏见与评估结果，见 [模型卡与许可证](0880_LM_Intro_ModelCardLicense.md)；
- **申诉与救济渠道**；
- **多元团队与利益相关方参与**。

## 实践建议

1. **先定义风险与受影响群体**：场景是否涉及分配性决策？需要关注哪些群体与交叉属性？
2. **用场景化评测**：对你的任务做**反事实对照测试**（改姓名 / 性别 / 种族 / 年龄 / 方言，其余不变），统计差异与置信区间，见 [评测集构建](1149_LM_Eval_DatasetConstruction.md)；
3. 公开基准（BBQ、BOLD、DiscrimEval）作为起点，补充**本地语言与业务**测试；
4. **高风险决策不全自动化**：LLM 做辅助（摘要、抽取），规则或人做决策；输入去除敏感属性与代理变量（姓名、毕业院校地域等）；
5. **持续监控线上输出**（按人群切片的指标：拒答率、毒性、满意度、结果差异），见 [应用评测与观测](1102_LM_App_Observability.md)；
6. **提示与护栏**中加入公平性原则，但不当作唯一手段，见 [系统提示与角色设定](1067_LM_Prompt_SystemPrompt.md)、[内容安全与护栏](1164_LM_Safety_Guardrails.md)；
7. 微调后重测偏见（微调可能引入或放大），见 [灾难性遗忘](0964_LM_FT_Forgetting.md)；
8. 建立用户反馈与申诉渠道，见 [日志与用户反馈闭环](1114_LM_App_FeedbackLoop.md)；
9. 与多模态一同审计，见 [多模态评测](1125_LM_VLM_Benchmarks.md)、[提示词与负向提示](1142_LM_Diffusion_Prompting.md)（文生图默认人群分布）。

## Reference

- [On the Dangers of Stochastic Parrots](https://dl.acm.org/doi/10.1145/3442188.3445922)
- [BBQ: A hand-built bias benchmark for question answering](https://arxiv.org/abs/2110.08193)
- [Evaluating and Mitigating Discrimination in Language Model Decisions (DiscrimEval)](https://arxiv.org/abs/2312.03689)
- [Bias and Fairness in Large Language Models: A Survey](https://arxiv.org/abs/2309.00770)
- [Language (Technology) is Power: A Critical Survey of "Bias" in NLP](https://arxiv.org/abs/2005.14050)
- [Gender bias and stereotypes in LLMs / GPT 简历排序审计](https://arxiv.org/abs/2407.20371)
- [Fairness and Machine Learning (Barocas, Hardt, Narayanan)](https://fairmlbook.org/)

