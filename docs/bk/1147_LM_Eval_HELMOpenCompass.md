-----

| Title     | LM Eval HELMOpenCompass                                |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-02T12:32:10Z`                                 |
| Updated @ | `2026-12-02T12:32:10Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1147) |

-----

# HELM 与 OpenCompass

单个基准只能看一个侧面。**评测框架 /
榜单**把多个基准、多个指标、统一设置整合起来：**HELM**（斯坦福，整体性评测）、**OpenCompass（司南）**（上海
AI Lab，国内最全面的开源评测体系）。属于 [LM RoadMap](0858_LM_RoadMap.md)，对照工具见 [基准测试
MMLU 与 C-Eval](1145_LM_Eval_MMLU.md)。

## HELM（Holistic Evaluation of Language Models）

**理念**：**全面、透明、多指标**——不只看准确率。

  - **场景（Scenarios）× 指标（Metrics）矩阵**：覆盖问答、摘要、信息抽取、情感、毒性检测、推理、知识等十几个核心场景；
  - **7 类指标**：**准确性、校准（Calibration）、鲁棒性、公平性、偏见、毒性、效率**，每个场景都要测；
  - **标准化**：同样的提示格式、few-shot 样例、解码设置对**所有模型**一视同仁；
  - **透明**：公开所有提示、模型原始输出、评分，可复现与审计；
  - **演进**：**HELM Classic**（2022 首发，30+ 模型）→ **HELM Lite**（精简、更新）→
    **HELM
    Capabilities**（通用能力：MMLU-Pro、GPQA、IFEval、WildBench、Omni-MATH，用于比较前沿模型）→
    **HELM Safety / AIR-Bench / MedHELM / VHELM（视觉）/ HEIM（文生图）/
    AHELM（音频）** 等领域扩展。

指标思想（以校准为例）：模型置信度应与正确率一致。**期望校准误差（ECE）**：

$$
\\text{ECE}=\\sum\_{m=1}^{M}\\frac{|B\_m|}{N},\\Big|\\text{acc}(B\_m)-\\text{conf}(B\_m)\\Big|
$$

其中：把预测按置信度分为 $M$ 个桶 $B\_m$；$\\text{acc}(B\_m)$
是桶内实际准确率；$\\text{conf}(B\_m)$
是桶内平均置信度；越小说明模型"知道自己知道什么"。

## OpenCompass（司南）

**定位**：开源、一站式的大模型 / 多模态评测平台与榜单，**中英文兼顾**，国内模型评估的事实标准之一。

| 组成                                                                                  | 说明                                                                                                                                                |
| ----------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| **CompassKit（工具链）**                                                                 | 配置驱动的评测框架：支持 **HuggingFace / vLLM / LMDeploy / OpenAI API / 国内云 API** 等多种后端；分布式并行（Slurm / 多进程）、断点续评、结果缓存                                          |
| **CompassHub（基准社区）**                                                                | 数百个数据集：学科（MMLU、C-Eval、CMMLU、GPQA）、语言、推理（BBH、GSM8K、MATH、AIME）、代码（HumanEval、MBPP、LiveCodeBench）、长上下文（RULER、LongBench）、指令遵循（IFEval）、主观评测、多模态、Agent 等 |
| **CompassRank（榜单）**                                                                 | 综合榜单：学术榜、**CompassArena**（众包 / 主观对战）、垂类榜单（金融 / 医疗 / 法律等）                                                                                          |
| **VLMEvalKit**                                                                      | 多模态评测套件（80+ 基准），见 [多模态评测](1125_LM_VLM_Benchmarks.md)                                                                                              |
| **CompassJudger / 评审模型**                                                            | 开源评审模型，用于主观题打分，见 [LLM-as-Judge](1151_LM_Eval_LLMJudge.md)                                                                                         |
| **数据污染检测、Needle-in-a-Haystack、BigCodeBench / CodeCompass、Agent 评测（CIBench、T-Eval）** | 专项能力                                                                                                                                              |

表中两列：组成、说明。

``` bash
# OpenCompass 基本用法
pip install -U opencompass
opencompass --models hf_qwen2_5_7b_instruct --datasets mmlu_gen ceval_gen gsm8k_gen humaneval_gen \
            --work-dir outputs/qwen7b --max-num-workers 8 -a vllm        # -a vllm：用 vLLM 加速推理
```

评测配置分为 **模型配置**（后端、`max_out_len`、`batch_size`、chat template）与
**数据集配置**（`_gen` 生成式 / `_ppl` 困惑度式、few-shot 数、评分器）。结果输出为 CSV
/ 汇总表，可对比多个模型。

## 其他评测框架

| 框架                                                                                   | 特点                                                                 |
| ------------------------------------------------------------------------------------ | ------------------------------------------------------------------ |
| **lm-evaluation-harness（EleutherAI）**                                                | 学术界最广泛；Open LLM Leaderboard 底层；200+ 任务；log-likelihood 为主           |
| **lighteval（Hugging Face）**                                                          | 轻量、与 HF 生态集成，支持 vLLM / 自定义任务                                       |
| **evalscope（ModelScope）**                                                            | 魔搭评测框架，含性能压测与 Arena                                                |
| **Inspect AI（UK AISI）**                                                              | 现代评测框架：Agent、工具、沙箱、模型评分器；安全评测常用                                    |
| **OpenAI simple-evals / evals**                                                      | 简洁的参考实现；MMLU / MATH / GPQA / HumanEval 等                           |
| **promptfoo / DeepEval / Ragas / TruLens**                                           | 应用级评测（提示 / RAG / Agent），见 [提示词评测与回归](1072_LM_Prompt_Evaluation.md) |
| **Arena 类（LMArena / Chatbot Arena、WildBench、Arena-Hard）**                            | 人类 / 自动偏好评测，见 [人工评测与 Arena](1152_LM_Eval_Arena.md)                 |
| **Artificial Analysis、LiveBench、SEAL Leaderboards（Scale）、Epoch AI Benchmarking Hub** | 第三方持续评测与多维对比（智能指数、速度、价格）                                           |

表中两列：框架、特点。

## 如何使用框架做靠谱评测

1.  **明确评测目的**：选型对比？回归测试？发布报告？不同目的对应不同基准组合；
2.  **选覆盖面**：知识（MMLU-Pro / C-Eval）、推理（GPQA / BBH /
    AIME）、代码（LiveCodeBench）、数学（MATH-500）、指令遵循（IFEval）、长上下文（RULER）、安全（见
    [安全评测基准](1159_LM_Safety_Benchmarks.md)）、多语言、业务集；
3.  **统一设置并记录**：chat
    template、系统提示、few-shot、温度、`max_new_tokens`、种子、推理引擎与版本、量化精度；
4.  **基座 vs 对话模型**用不同评测配置（log-likelihood vs 生成 + CoT）；
5.  **报告置信区间 / 多次运行**；
6.  **抽检失败案例**（答案抽取错误、模板问题）；
7.  **版本固定**：数据集、框架 commit；
8.  **复现官方数字**作为框架正确性校验；
9.  **追加自有评测集**，见 [评测集构建](1149_LM_Eval_DatasetConstruction.md)。

## 榜单的使用与误区

  - **Open LLM Leaderboard（HF）**：曾是开源模型主榜，后因基准饱和与"刷榜 / 合并模型"现象于 2025
    年归档；
  - **综合榜的总分是加权平均**，不同权重会改变排名；
  - **榜单易被过拟合**（针对基准微调、数据污染），见 [评测集污染](1153_LM_Eval_Contamination.md)；
  - **闭源模型 API 版本会静默更新**，结果可能漂移；
  - **自报 vs 第三方**：优先第三方复现与动态榜单（LiveBench、LMArena）；
  - 榜单名次 ≠ 适合你的场景：以业务评测集和成本 / 延迟 / 合规综合决策，见
    [推理成本估算](1014_LM_Infer_CostEstimate.md)。

## Reference

  - [Holistic Evaluation of Language Models
    (HELM)](https://arxiv.org/abs/2211.09110)
  - [HELM（Stanford CRFM）](https://crfm.stanford.edu/helm/)
  - [OpenCompass](https://github.com/open-compass/opencompass) /
    [官网](https://opencompass.org.cn/)
  - [lm-evaluation-harness](https://github.com/EleutherAI/lm-evaluation-harness)
  - [Inspect AI](https://inspect.aisi.org.uk/)
  - [LiveBench](https://arxiv.org/abs/2406.19314)
