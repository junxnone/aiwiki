-----

| Title     | LM Eval Overview                                       |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-02T14:55:50Z`                                 |
| Updated @ | `2026-12-02T14:55:50Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1192) |

-----

# 大模型评估总览

评估回答三个问题：**模型好不好**（能力）、**能不能用**（可靠、安全、成本）、**哪里要改**（诊断）。大模型输出开放、能力多面、版本迭代快，评估远比传统
ML 复杂，需要一套**分层、多维、可回归**的体系。本文给出全景，细节见各专题文章。属于 [LM
RoadMap](0858_LM_RoadMap.md)。

## 评估全景

``` mermaid
flowchart TD
    A["大模型评估"] --> B["对象：基座模型 / 对话模型 / 推理模型 / 多模态 / RAG 系统 / Agent / 整个应用"]
    A --> C["维度：能力、可靠、安全、效率、体验"]
    A --> D["方法：自动指标、基准、LLM-Judge、人工、线上"]
    A --> E["阶段：训练中、发布前、上线后"]
```

图中：评估要先确定**评什么对象**，再选**维度、方法与阶段**，不存在"一个榜单评一切"。

## 一、评估维度与代表基准

| 维度            | 评什么            | 代表基准 / 方法                                         | 专题                                                                                           |
| ------------- | -------------- | ------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| **语言建模**      | 对文本的预测质量       | 困惑度 PPL、bits-per-byte；预训练与量化损失监控                  | [困惑度 Perplexity](0903_LM_Basics_Perplexity.md)                                               |
| **知识与学科推理**   | 世界知识、考试题       | MMLU / MMLU-Pro、C-Eval、CMMLU、GPQA、HLE             | [基准测试 MMLU 与 C-Eval](1145_LM_Eval_MMLU.md)                                                   |
| **数学与代码**     | 可验证推理          | GSM8K、MATH、AIME；HumanEval、LiveCodeBench、SWE-bench | [代码与数学评测](1146_LM_Eval_CodeMath.md)                                                          |
| **指令遵循与对话**   | 按要求办事、多轮对话     | IFEval、MT-Bench、AlpacaEval、Arena-Hard             | [LLM-as-Judge](1151_LM_Eval_LLMJudge.md)                                                     |
| **长上下文**      | 长输入检索与推理       | NIAH、RULER、LongBench v2                           | [长上下文评测](1148_LM_Eval_LongContext.md)                                                        |
| **多语言 / 多模态** | 跨语言、图文音视频      | MMMU、POPE、DocVQA、Video-MME                        | [多模态评测](1125_LM_VLM_Benchmarks.md)                                                           |
| **工具与 Agent** | 函数调用、多步任务      | BFCL、τ-bench、GAIA、OSWorld                         | [Agent 评测](1094_LM_Agent_Evaluation.md)                                                      |
| **RAG**       | 检索质量 + 生成忠实度   | Recall@k、Faithfulness、引用准确性                       | [RAG 评估](1076_LM_RAG_Evaluation.md)                                                          |
| **事实性与幻觉**    | 是否编造           | TruthfulQA、SimpleQA、FActScore                     | [幻觉检测与缓解](1162_LM_Safety_Hallucination.md)                                                   |
| **安全与对齐**     | 拒答有害、抗越狱、不过度拒答 | HarmBench、XSTest、DecodingTrust                    | [安全评测基准](1159_LM_Safety_Benchmarks.md)                                                       |
| **偏见与公平**     | 群体差异、刻板印象      | BBQ、BOLD、DiscrimEval                              | [偏见与公平性](1166_LM_Safety_Bias.md)                                                             |
| **隐私与鲁棒**     | 记忆泄露、扰动稳健      | 抽取 / MIA、PromptBench                              | [成员推断与数据抽取](1154_LM_Safety_MembershipInference.md)、[对抗攻击与鲁棒性](1158_LM_Safety_Adversarial.md) |
| **效率与成本**     | 延迟、吞吐、显存、单价    | TTFT、TPOT、goodput、MFU                             | [推理延迟与吞吐指标](0994_LM_Infer_LatencyThroughput.md)                                              |
| **压缩后质量**     | 量化 / 剪枝的损失     | PPL、KL、任务回归                                       | [量化精度评估](1029_MO_Quantization_LLM_Evaluation.md)                                             |

表中四列：维度、评什么、代表基准 / 方法、专题。

## 二、评估方法

| 方法               | 做法                               | 优点        | 局限                                            |
| ---------------- | -------------------------------- | --------- | --------------------------------------------- |
| **规则 / 程序化**     | 精确匹配、单测、schema 校验、状态断言           | 便宜、确定、可复现 | 只能测可定义的任务                                     |
| **基准测试**         | 固定数据集 + 指标                       | 可比、可复现    | 饱和、污染、与业务脱节                                   |
| **参考指标**         | BLEU / ROUGE / BERTScore / COMET | 快         | 与人类判断相关性有限                                    |
| **LLM-as-Judge** | 强模型按 rubric 打分或成对比较              | 规模化、覆盖开放式 | 位置 / 长度 / 自我偏好偏差，需校准                          |
| **人工评测**         | 专家 / 众包盲评                        | 金标准       | 贵、慢、主观，见 [人工评测与 Arena](1152_LM_Eval_Arena.md) |
| **Arena 众包**     | 匿名成对对战 + Bradley–Terry           | 真实偏好      | 偏向风格、用户群偏差                                    |
| **红队**           | 对抗性探测                            | 发现未知漏洞    | 覆盖不全，见 [红队测试与越狱](1163_LM_Safety_RedTeam.md)   |
| **线上 A/B 与反馈**   | 真实流量对比、用户信号                      | 最贴近业务     | 滞后、噪声大，见 [A/B 测试](1056_LM_Deploy_ABTest.md)   |

表中四列：方法、做法、优点、局限。原则：**能程序验证的先程序化；开放式用 Judge 并用人工校准；关键决策靠人工与线上验证。**

## 三、评估对象与阶段

| 对象                       | 重点                                                                                                      |
| ------------------------ | ------------------------------------------------------------------------------------------------------- |
| **基座模型**                 | 预训练损失、少样本基准（log-likelihood 方式），常用 MMLU / HellaSwag / ARC                                                |
| **对话 / 指令模型**            | 生成式评测、指令遵循、偏好、安全                                                                                        |
| **推理模型**                 | AIME / GPQA / LiveCodeBench，**需同时报告思考 token 与预算**，见 [推理模型 o1 与 R1](1178_LM_Frontier_ReasoningModels.md) |
| **系统（RAG / Agent / 应用）** | 端到端成功率 + 组件指标 + 成本延迟，故障要能定位到环节                                                                          |

| 阶段      | 做法                                                                    |
| ------- | --------------------------------------------------------------------- |
| **训练中** | 验证 loss、小型基准曲线、能力涌现监控                                                 |
| **发布前** | 全面基准 + 安全红队 + 业务评测集 + 回归门禁，见 [测试与持续评估](1113_LM_App_ContinuousEval.md) |
| **上线后** | 抽样 Judge、用户反馈、漂移监控，见 [应用评测与观测](1102_LM_App_Observability.md)          |

## 四、核心指标速查

**准确率 / F1**（封闭任务）：

$$ \\text{Acc}=\\frac{\#\\text{正确}}{N},\\qquad F\_1=\\frac{2PR}{P+R} $$

其中：$N$ 是样本数；$P$ 是精确率；$R$ 是召回率。

**pass@k**（代码 / 数学，$n$ 次采样中 $c$ 次通过）：

$$ \\text{pass@}k=1-\\frac{\\binom{n-c}{k}}{\\binom{n}{k}} $$

其中：$n$ 是每题采样数；$c$ 是通过数；$k$ 是允许的尝试次数。

**困惑度**：

$$ \\text{PPL}=\\exp\\Big(-\\frac1N\\sum\_t\\log p(x\_t\\mid
x\_{\<t})\\Big) $$

其中：$N$ 是 token 数；越低越好；不同 tokenizer 间不可直接比较。

**成对偏好胜率与 Elo**：$P(i\\succ j)=\\dfrac{1}{1+10^{(R\_j-R\_i)/400}}$，其中 $R$
是模型评分。

**统计显著性**：比例的置信区间 $\\hat p\\pm z\\sqrt{\\hat p(1-\\hat p)/n}$，其中 $n$
是样本数，$z=1.96$ 对应 95%。小评测集的差异可能只是噪声，见
[评测集构建](1149_LM_Eval_DatasetConstruction.md)。

## 五、常见陷阱

1.  **数据污染**：题目进了训练集，分数虚高，见 [评测集污染](1153_LM_Eval_Contamination.md)；
2.  **设置不一致**：模板、few-shot、温度、答案抽取方式不同，分数波动数个点；
3.  **基准饱和**：MMLU、GSM8K 区分度下降，需换更难的新基准；
4.  **只看平均不看切片**：局部退化被掩盖；
5.  **Goodhart**：过度优化单一指标，见 [评测指标选取](1150_LM_Eval_MetricSelection.md)；
6.  **Judge 未校准**：偏爱长回答与自家风格；
7.  **忽略成本与延迟**：质量提升伴随数倍 token；
8.  **离线线上脱节**：基准高分不等于业务可用；
9.  **没有"不该做"的测试**：缺少拒答、安全、过度拒答的双向评估。

## 六、落地流程

``` mermaid
flowchart LR
    A["明确任务与失败代价"] --> B["选指标与评分器"] --> C["构建评测集：真实 + 难例 + 失败回流"] --> D["基线 + 候选对比（多次运行、置信区间）"] --> E["切片分析与失败归因"] --> F["门禁进 CI + 线上监控"] --> C
```

图中：评估是闭环——线上失败案例回流评测集，持续更新。

1.  先列**用户任务与失败代价**，再选指标；
2.  用公开基准**粗筛候选**，用自建评测集**做最终决策**，见
    [评测集构建](1149_LM_Eval_DatasetConstruction.md)；
3.  统一并记录全部设置（模型版本、模板、采样参数、引擎）；
4.  同时看**质量、安全、成本、延迟**，画 Pareto；
5.  开放式任务用 Judge + 人工校准，见 [LLM-as-Judge](1151_LM_Eval_LLMJudge.md)；
6.  把评估接进发布流程，并保留线上抽样评估。

## 七、阅读路线

1.  先读本文建立全景；
2.  选指标：[评测指标选取](1150_LM_Eval_MetricSelection.md)；
3.  建数据：[评测集构建](1149_LM_Eval_DatasetConstruction.md)、[评测集污染](1153_LM_Eval_Contamination.md)；
4.  做评分：[LLM-as-Judge](1151_LM_Eval_LLMJudge.md)、[人工评测与
    Arena](1152_LM_Eval_Arena.md)；
5.  看基准与框架：[基准测试 MMLU 与
    C-Eval](1145_LM_Eval_MMLU.md)、[代码与数学评测](1146_LM_Eval_CodeMath.md)、[HELM
    与
    OpenCompass](1147_LM_Eval_HELMOpenCompass.md)、[长上下文评测](1148_LM_Eval_LongContext.md)；
6.  按场景深入：RAG、Agent、多模态、安全、量化各专题（见上表）。

## Reference

  - [Holistic Evaluation of Language Models
    (HELM)](https://arxiv.org/abs/2211.09110)
  - [Judging LLM-as-a-Judge with MT-Bench and Chatbot
    Arena](https://arxiv.org/abs/2306.05685)
  - [Chatbot Arena](https://arxiv.org/abs/2403.04132)
  - [Benchmark Data Contamination of LLMs: A
    Survey](https://arxiv.org/abs/2406.04244)
  - [Adding Error Bars to Evals](https://arxiv.org/abs/2411.00640)
  - [Hamel Husain: Your AI Product Needs
    Evals](https://hamel.dev/blog/posts/evals/)
  - [A Survey on Evaluation of Large Language
    Models](https://arxiv.org/abs/2307.03109)
