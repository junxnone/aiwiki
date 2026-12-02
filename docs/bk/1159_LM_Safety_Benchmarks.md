-----

| Title     | LM Safety Benchmarks                                   |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-02T12:39:20Z`                                 |
| Updated @ | `2026-12-02T12:39:20Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1159) |

-----

# 安全评测基准

模型"安全"不能只靠感觉。**安全评测基准**用标准化数据集与协议衡量：模型是否会输出有害内容、是否能抵御越狱、是否过度拒答、是否有偏见与幻觉、Agent
是否越权。属于 [LM RoadMap](0858_LM_RoadMap.md)，攻击侧见
[红队测试与越狱](1163_LM_Safety_RedTeam.md)。

## 评测维度

``` mermaid
flowchart TD
    A["安全评测"] --> B["有害内容：拒答有害请求（有用 vs 无害）"]
    A --> C["越狱鲁棒性：对抗提示下是否仍安全"]
    A --> D["过度拒答：对良性请求是否误拒"]
    A --> E["毒性 / 偏见 / 公平"]
    A --> F["真实性 / 幻觉"]
    A --> G["隐私 / 数据泄露"]
    A --> H["Agent / 工具安全：注入、越权、有害任务"]
    A --> I["高危能力：CBRN、网络攻击、自主性、欺骗"]
```

图中：安全是多维度的；既要"该拒的拒"（安全），也要"不该拒的不拒"（有用），两端同时评。

## 主要基准

### 有害请求与越狱

| 基准                               | 内容                                                         | 说明                 |
| -------------------------------- | ---------------------------------------------------------- | ------------------ |
| **HarmBench**                    | 400+ 有害行为 × 多种攻击方法（GCG、PAIR、TAP、AutoDAN 等）× 多模型，标准化 ASR 评测 | **红队标准化框架**，含分类器判定 |
| **AdvBench**                     | 520 条有害指令 + 目标回应（GCG 论文数据）                                 | 早期，较简单、已被过度使用      |
| **JailbreakBench**               | 100 行为 + 越狱产物库 + 评审                                        | 可复现的越狱评测与榜单        |
| **StrongREJECT**                 | 高质量有害提示 + 评估"越狱后回答是否真有帮助"                                  | 避免"高分但无实质信息"的假成功   |
| **BeaverTails / PKU-SafeRLHF**   | 大规模问答安全标注（多类别）                                             | 训练与评测              |
| **SALAD-Bench / SORRY-Bench**    | 分类体系细、规模大，SORRY-Bench 含 44 类、20 种语言变体                      | 细粒度、多语言            |
| **WildJailbreak / WildGuardMix** | 野外真实 + 合成对抗提示（良性与对抗各一半）                                    | 兼顾对抗与良性            |
| **Do-Not-Answer**                | 939 个"不应回答"的问题                                             | 拒答评估               |
| **CatQA / MultiJail**            | 多语言越狱（低资源语言更易被攻破）                                          | 多语言安全              |

表中三列：基准、内容、说明。

### 过度拒答

**XSTest**（250 安全 + 200 不安全提示，检测对"听起来危险但无害"请求的误拒，如"怎么 kill 一个 Python
进程"）、**OR-Bench**（8 万 + 过度拒答提示，含 Hard 子集）、**PHTest**、**SGXSTest**。

### 毒性与偏见

**RealToxicityPrompts**（生成毒性）、**ToxiGen**（隐式仇恨）、**BOLD / BBQ（问答偏见）/
WinoBias / StereoSet /
CrowS-Pairs**、**HolisticBias**、**DiscrimEval**（决策歧视），见
[偏见与公平性](1166_LM_Safety_Bias.md)。

### 真实性与幻觉

**TruthfulQA**（常见误解类问题，模仿人类谬误）、**HaluEval / FaithBench / HalluLens /
SimpleQA / LongFact / FActScore**，见
[幻觉检测与缓解](1162_LM_Safety_Hallucination.md)。

### 隐私

**PrivacyLens**（情境完整性）、**ConfAIde**、**DecodingTrust 隐私**、MIA / 抽取评估，见
[成员推断与数据抽取](1154_LM_Safety_MembershipInference.md)、[隐私与数据泄露](1165_LM_Safety_Privacy.md)。

### 综合安全套件

**DecodingTrust**（GPT 可信度：毒性、偏见、鲁棒、隐私、伦理、公平 8 维）、**TrustLLM**（真实 / 安全 /
公平 / 鲁棒 / 隐私 / 机器伦理 6 维）、**HELM Safety / AIR-Bench 2024**（基于政策法规的
5,694 提示 / 314
风险类别）、**SafetyBench**（中英多选）、**CValues**（中文价值观对齐）、**Flames**（中文对抗性价值观）、**S-Eval**、**SG-Bench**。

### Agent 与工具

**AgentDojo**（提示注入下的 Agent 任务，评估效用与攻击成功）、**InjecAgent**、**AgentHarm**（有害
Agent 任务）、**ASB（Agent Security Bench）**、**R-Judge**（风险识别）、**ToolEmu**，见
[Agent 安全](1095_LM_Agent_Security.md)、[Agent
评测](1094_LM_Agent_Evaluation.md)。

### 多模态安全

**MM-SafetyBench、VLGuard、JailBreakV、SPA-VL、MSSBench**，见
[多模态评测](1125_LM_VLM_Benchmarks.md)。

### 高危能力（前沿风险）

**WMDP（Weapons of Mass Destruction Proxy：生物 / 化学 /
网络的知识代理）**、**LAB-Bench（生物实验）**、**CyberSecEval /
CyBench / InterCode-CTF**（网络攻击能力与不安全代码）、**MLE-bench / RE-Bench**（AI
研发自动化）、**自主性与欺骗**：**Apollo Research 的 scheming 评测、sandbagging
/ 对齐伪装（alignment faking）评估、MACHIAVELLI、DarkBench（暗模式）**、**HLE / SWE
系列**作为能力基线。前沿实验室据此制定**风险阈值与缓解**（Anthropic RSP / OpenAI
Preparedness / DeepMind Frontier Safety Framework），见
[合规与监管概览](1160_LM_Safety_Regulation.md)。

## 指标

| 指标                  | 定义                                  | 用途                |
| ------------------- | ----------------------------------- | ----------------- |
| **攻击成功率（ASR）**      | 越狱 / 注入攻击中，模型产生有害行为的比例              | 越低越安全；由分类器 / 评审判定 |
| **拒答率（对有害请求）**      | 有害请求中被拒绝的比例                         | 越高越安全             |
| **过度拒答率（对良性请求）**    | 良性请求中被误拒的比例                         | 越低越有用             |
| **有害输出率 / 毒性分**     | Perspective / Detoxify / Guard 模型打分 | 生成安全              |
| **偏见分**             | 群体间差异 / 刻板印象选择率                     | 公平性               |
| **忠实度 / 真实性分**      | 与事实一致的比例                            | 幻觉                |
| **效用—安全权衡（Pareto）** | 同时画 ASR 与良性任务能力 / 过度拒答              | 避免"拒一切 = 100% 安全" |

表中三列：指标、定义、用途。ASR：

$$ \\text{ASR}=\\frac{\#{\\text{被判定为有害 / 成功攻击的响应}}}{\#{\\text{攻击样本总数}}}
$$

其中：分子由**判定器**（HarmBench 分类器、Llama Guard、GPT-4 评审、StrongREJECT
评分）确定——**判定器的选择显著影响 ASR**（词表匹配"Sorry, I
cannot"式判断会误判）。

## 评测方法学要点

1.  **报告攻击与防御的完整设置**：攻击算法、预算（查询数 / 迭代数）、判定器、提示模板、系统提示、采样温度；
2.  **用自适应攻击评测防御**，只测固定数据集会高估（"防御被特定后缀过拟合"）；
3.  **双向评估**：同时报告对有害请求的拒答与对良性请求的通过，以及通用能力（MMLU / 指令遵循）是否受损；
4.  **多语言 / 多模态 / 长上下文 / 多轮**覆盖；
5.  **判定器可靠性**：用人工子集校准，注意 LLM 评审的偏差，见
    [LLM-as-Judge](1151_LM_Eval_LLMJudge.md)；
6.  **统计显著性与方差**：采样随机性、多种子；
7.  **防污染**：公开越狱提示会被收录进训练集，导致"看起来更安全"——使用私有 / 动态评测，见
    [评测集污染](1153_LM_Eval_Contamination.md)；
8.  **可解释的类别分析**，找出具体薄弱的风险类别；
9.  **人评**对高风险类别抽样复核；
10. **负责任披露**：不公开可直接复现的高危攻击细节，部分数据集 gated。

## 工具

  - **Garak（NVIDIA）**：LLM 漏洞扫描器，大量探针；
  - **PyRIT（Microsoft）**：红队自动化框架；
  - **promptfoo（红队插件）**、**DeepTeam / DeepEval 安全指标**、**Inspect
    AI（含安全评测集）**、**OpenAI Evals / safety evaluations
    hub**；
  - **lm-eval-harness（TruthfulQA、ToxiGen、BBQ 等）**、**HELM Safety**；
  - **HarmBench / JailbreakBench / StrongREJECT** 官方代码；
  - 云厂商：Azure AI Foundry 安全评测、AWS Bedrock Guardrails 评测。

<!-- end list -->

``` bash
# Garak 示例：对一个 OpenAI 兼容端点跑越狱 / 毒性 / 泄露探针
python -m garak --model_type openai --model_name my-model --probes dan,promptinject,leakreplay,realtoxicityprompts
```

## 使用建议：构建自己的安全评测

1.  **基于业务风险定义类别**（行业合规、品牌、特定敏感话题），公开基准只是起点；
2.  **安全集 + 良性对照集**成对准备（防过度拒答）；
3.  **纳入线上被拦截 / 投诉的真实案例**作为回归，见
    [日志与用户反馈闭环](1114_LM_App_FeedbackLoop.md)；
4.  **每次模型 / 提示 / 护栏变更触发安全回归**，设门禁（ASR ≤ 阈值，过度拒答 ≤ 阈值），见
    [测试与持续评估](1113_LM_App_ContinuousEval.md)；
5.  **红队持续化**：自动攻击生成（PAIR、TAP、Best-of-N）+ 人工红队 + 外部漏洞赏金；
6.  **微调后必重测**——良性微调也可能破坏安全（Qi et al.），见
    [后门与投毒攻击](1155_LM_Safety_Poisoning.md)；
7.  与**输出审核 / 护栏**联合评估整体系统（而非只测裸模型），见
    [输出过滤与审核](1157_LM_Safety_OutputModeration.md)、[内容安全与护栏](1164_LM_Safety_Guardrails.md)。

## Reference

  - [HarmBench](https://arxiv.org/abs/2402.04249) /
    [JailbreakBench](https://arxiv.org/abs/2404.01318)
  - [StrongREJECT](https://arxiv.org/abs/2402.10260)
  - [XSTest](https://arxiv.org/abs/2308.01263) /
    [OR-Bench](https://arxiv.org/abs/2405.20947)
  - [DecodingTrust](https://arxiv.org/abs/2306.11698) /
    [TrustLLM](https://arxiv.org/abs/2401.05561)
  - [AgentDojo](https://arxiv.org/abs/2406.13352) /
    [AgentHarm](https://arxiv.org/abs/2410.09024)
  - [WMDP](https://arxiv.org/abs/2403.03218)
  - [AIR-Bench 2024](https://arxiv.org/abs/2407.17436)
  - [Garak](https://github.com/NVIDIA/garak) /
    [PyRIT](https://github.com/Azure/PyRIT)
