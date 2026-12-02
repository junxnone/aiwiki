-----

| Title     | LM Eval CodeMath                                       |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-02T12:32:06Z`                                 |
| Updated @ | `2026-12-02T12:32:06Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1146) |

-----

# 代码与数学评测

代码与数学是 LLM 的**可验证**能力：答案对错可由**程序执行**或**精确匹配**判断，因此评测相对客观，也是推理模型
RL（RLVR）的主战场。属于 [LM RoadMap](0858_LM_RoadMap.md)，通用基准见 [基准测试 MMLU
与 C-Eval](1145_LM_Eval_MMLU.md)。

## 代码评测

### 基准

| 基准                                                 | 内容                                                                    | 特点                                                         |
| -------------------------------------------------- | --------------------------------------------------------------------- | ---------------------------------------------------------- |
| **HumanEval / MBPP**                               | 164 / \~1000 道 Python 函数题，单元测试判定                                      | 经典，已**接近饱和且小**                                             |
| **HumanEval+ / MBPP+（EvalPlus）**                   | 补充大量测试用例，发现"通过原测试但有 bug"的解                                            | 更严格                                                        |
| **LiveCodeBench**                                  | **持续收集新的竞赛题**（LeetCode / AtCoder / Codeforces），按发布日期切分防污染；含自修复、测试输出预测 | **抗污染**，推荐                                                 |
| **BigCodeBench**                                   | 真实库调用的复杂任务（139 个库）                                                    | 更贴近实战                                                      |
| **CodeContests / APPS / Codeforces / USACO / IOI** | 竞赛编程                                                                  | 难度高，常用 pass@k                                              |
| **SWE-bench（Verified / Live / Multimodal）**        | **修复真实 GitHub issue**，运行仓库测试                                          | **仓库级 Agent 评测**，见 [Agent 评测](1094_LM_Agent_Evaluation.md) |
| **Terminal-Bench / Aider polyglot**                | 终端任务 / 多语言编辑                                                          | Agent 编码                                                   |
| **RepoBench / CrossCodeEval**                      | 仓库级补全                                                                 | 跨文件上下文                                                     |
| **MultiPL-E / HumanEval-X**                        | 多语言（Java / C++ / JS 等）                                                | 多语言能力                                                      |
| **CRUXEval / REval**                               | 代码理解：预测输入 / 输出、执行推理                                                   | 理解而非生成                                                     |
| **CodeElo / ICPC / IOI 实测**                        | 以 Elo 等级衡量竞赛水平                                                        | 推理模型对比                                                     |

表中三列：基准、内容、特点。

### 指标：pass@k

对每题生成 $n$ 个样本，其中 $c$ 个通过全部测试，**无偏估计**：

$$
\\text{pass@}k=\\mathbb{E}\_{\\text{题目}}\\Big\[1-\\frac{\\binom{n-c}{k}}{\\binom{n}{k}}\\Big\]
$$

其中：$n$ 是每题采样数（$n\\ge k$，常取 200 估 pass@1/10/100）；$c$ 是通过的样本数；$k$
是允许的尝试次数。**pass@1** 反映单次可用性；**pass@k**
反映"尝试多次能否做出"（配合测试 / 筛选的上限）。贪心解码（temperature
0）的 pass@1 常被直接报告。

**实施要点**：

  - **沙箱执行**生成的代码（超时、资源限制、网络隔离），见
    [代码解释器与沙箱](1092_LM_Agent_CodeSandbox.md)；
  - 统一**提示模板、停止条件、后处理**（提取代码块、补全头部）；
  - 区分**补全式**（基座模型，续写函数体）与**指令式**（对话模型，生成完整代码）；
  - 看**功能正确性**以外：可读性、复杂度、安全漏洞（CyberSecEval）——单元测试不能覆盖。

## 数学评测

### 基准

| 基准                                      | 内容                                             | 难度                                           |
| --------------------------------------- | ---------------------------------------------- | -------------------------------------------- |
| **GSM8K**                               | 小学应用题（8.5K），多步算术                               | 已饱和（\> 95%）                                  |
| **MATH / MATH-500**                     | 高中竞赛题（AMC / AIME 级），5 个难度等级                    | 推理模型 \> 95%（MATH-500）                        |
| **AIME 2024 / 2025**                    | 美国数学邀请赛，30 题 / 年，整数答案                          | **区分顶尖推理模型**；样本小，需多次采样平均                     |
| **HMMT / BRUMO / CMIMC**                | 其他竞赛                                           | —                                            |
| **OlympiadBench / OlympicArena**        | 国际奥赛级（数理）                                      | 很难                                           |
| **Omni-MATH**                           | 奥赛级 4400 题，细分领域                                | 难                                            |
| **MathVista / MathVerse / MATH-Vision** | **多模态**数学，见 [多模态评测](1125_LM_VLM_Benchmarks.md) | —                                            |
| **FrontierMath**                        | **研究级**原创题（隐藏），顶尖模型 \< 25–30%                  | 极难                                           |
| **miniF2F / ProofNet / PutnamBench**    | **形式化证明**（Lean / Isabelle）                     | 见 [数学证明与形式化](1182_LM_Frontier_FormalMath.md) |
| **IMO（金牌水平）**                           | 2025 年多个模型达金牌水平（自然语言证明）                        | 证明评估靠人工 / 专家                                 |

表中三列：基准、内容、难度。

### 评测方式

  - **精确匹配最终答案**：要求答案放在 `\boxed{}` 或固定格式；用**符号等价检查**（`math_verify` /
    SymPy）而不是字符串匹配（1/2 = 0.5 = \\frac{1}{2}）；
  - **采样与聚合**：`pass@1`（多次采样平均，推理模型建议 ≥ 16 次降噪）、`maj@k`（多数投票，见
    [自我一致性与反思](1069_LM_Prompt_SelfConsistency.md)）、`best-of-N
    + 验证器`；
  - **推理预算**：推理模型的思考 token 上限（如 32K）显著影响分数——需报告；
  - **证明类题目**：难以自动评分，用 **LLM 评审 + 人工**（MathArena 对 USAMO
    的评分）或形式化验证（Lean）。

## 评测的陷阱

| 陷阱               | 说明                                    | 对策                                                                               |
| ---------------- | ------------------------------------- | -------------------------------------------------------------------------------- |
| **数据污染**         | 题目 / 解答在训练语料；GSM8K、MATH 被广泛"刷"        | 使用**发布时间晚于模型截止日期的新题**（AIME 2025、LiveCodeBench、MathArena）；GSM1k / GSM-Symbolic 对比 |
| **饱和**           | HumanEval、GSM8K、MATH-500 区分度低         | 改用 LiveCodeBench、AIME、HLE、FrontierMath                                           |
| **样本小、方差大**      | AIME 仅 30 题，一题 = 3.3 个点               | 多次运行取平均与置信区间                                                                     |
| **对符号 / 数值扰动脆弱** | 换变量名、改数字，准确率大降（GSM-Symbolic、GSM-Plus） | 使用模板化变体评测稳健性                                                                     |
| **提示 / 抽取差异**    | `\boxed` 抽取失败误判                       | 统一抽取，人工抽检失败案例                                                                    |
| **测试不充分（代码）**    | 原始 HumanEval 测试少，错误解也通过               | EvalPlus                                                                         |
| **工具使用不一致**      | 是否允许代码解释器 / 计算器会改变数学成绩                | 明确"无工具"与"有工具"两种设置                                                                |
| **推理预算不可比**      | 不同模型思考长度差几倍                           | 同时报告成本 / token 数                                                                 |
| **只看正确率不看效率**    | 过度思考（Overthinking）浪费 token            | 报告平均 token 数                                                                     |

表中三列：陷阱、说明、对策。

## 实操

``` bash
# 代码：EvalPlus（HumanEval+/MBPP+）
evalplus.evaluate --model "Qwen/Qwen2.5-Coder-7B-Instruct" --dataset humaneval --backend vllm --greedy
# 数学：lm-eval-harness（GSM8K / MATH）或 Qwen2.5-Math 评测脚本
lm_eval --model vllm --model_args pretrained=Qwen/Qwen2.5-7B-Instruct --tasks gsm8k_cot,minerva_math --num_fewshot 4 --apply_chat_template
```

框架：lm-eval-harness、EvalPlus、BigCodeBench、LiveCodeBench、OpenCompass、evalscope、Inspect
AI、**MathArena**（在线对新比赛题实时评测）、simple-evals（OpenAI）。

## 与训练的联系

代码 / 数学的**自动可验证性**使其成为 RLVR 的理想训练场（单元测试 / 答案匹配作奖励），见 [GRPO 与
RLVR](0977_LM_FT_GRPO.md)、[推理模型 o1 与
R1](1178_LM_Frontier_ReasoningModels.md)；评测与训练数据必须严格**去污染**，见
[评测集污染](1153_LM_Eval_Contamination.md)。

## Reference

  - [Evaluating Large Language Models Trained on Code (HumanEval /
    pass@k)](https://arxiv.org/abs/2107.03374)
  - [Is Your Code Generated by ChatGPT Really Correct?
    (EvalPlus)](https://arxiv.org/abs/2305.01210)
  - [LiveCodeBench](https://arxiv.org/abs/2403.07974)
  - [Measuring Mathematical Problem Solving With the MATH
    Dataset](https://arxiv.org/abs/2103.03874)
  - [GSM-Symbolic](https://arxiv.org/abs/2410.05229)
  - [FrontierMath](https://arxiv.org/abs/2411.04872)
  - [MathArena](https://matharena.ai/)
