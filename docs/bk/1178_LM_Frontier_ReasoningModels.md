-----

| Title     | LM Frontier ReasoningModels                            |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-02T13:01:38Z`                                 |
| Updated @ | `2026-12-02T13:01:38Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1178) |

-----

# 推理模型 o1 与 R1

**推理模型（Reasoning Models / Large Reasoning Models,
LRM）**在回答前先生成**很长的内部思维链**（思考、尝试、验证、回溯），再给出最终答案。OpenAI
**o1**（2024）开创了这一范式，**DeepSeek-R1**（2025）首次开源并披露了用**纯强化学习**涌现推理能力的配方，随后
Qwen3 思考模式、Claude 扩展思考、Gemini 2.5 Thinking、gpt-oss、Kimi K1.5 /
K2-Thinking 等跟进。属于 [LM RoadMap](0858_LM_RoadMap.md)，计算扩展见
[长思维链与测试时计算](1179_LM_Frontier_TestTimeCompute.md)。

## 与普通 LLM 的区别

| 维度       | 普通对话模型         | 推理模型                                                     |
| -------- | -------------- | -------------------------------------------------------- |
| **输出**   | 直接答案（可带简短 CoT） | **长 CoT（数千到数万 token）+ 最终答案**                             |
| **行为**   | 一次生成           | **自我检查、尝试多种方法、回溯、"等等，让我重新检查"**                           |
| **算力使用** | 主要在训练 / 预训练    | **同时扩展训练（RL）与推理（思考长度）**                                  |
| **擅长**   | 对话、知识、写作       | **数学、代码、逻辑、科学推理、规划**                                     |
| **代价**   | 低延迟、低成本        | **更高延迟与 token 成本**；简单问题可能"过度思考"                          |
| **提示**   | 常需 "一步步思考"     | 不需要，**简洁明确**即可，见 [Prompt 工程基础](1063_LM_Prompt_Basics.md) |

表中三列：维度、普通对话模型、推理模型。

## DeepSeek-R1 的配方

``` mermaid
flowchart LR
    A["DeepSeek-V3-Base"] --> Z["R1-Zero：直接大规模 RL（GRPO + 规则奖励），无 SFT"]
    A --> B["冷启动：数千条长 CoT 数据 SFT"] --> C["推理导向 RL（GRPO）：准确率奖励 + 格式奖励 + 语言一致性奖励"] --> D["拒绝采样：用 RL 模型生成并筛选约 60 万推理样本 + 20 万通用样本"] --> E["再 SFT"] --> F["全场景 RL：推理（规则奖励）+ 通用（奖励模型：有用 / 无害）"] --> G["DeepSeek-R1"]
    G --> H["蒸馏：80 万样本 SFT 到 Qwen / Llama 1.5B–70B"]
```

图中：R1-Zero 证明纯 RL 即可涌现推理；R1 加入冷启动与多阶段训练提升可读性与通用性；蒸馏把能力迁移到小模型。

### R1-Zero：纯 RL 的涌现

  - 起点：预训练基座，**不做 SFT**；
  - 算法：**GRPO**（去掉价值模型，组内相对优势），见 [GRPO 与 RLVR](0977_LM_FT_GRPO.md)；
  - 奖励（**规则型，无神经奖励模型**）：**准确率奖励**（数学答案匹配 / 代码测试通过）+ **格式奖励**（思考放在
    `<think>…</think>`）；
  - 观察到的涌现：**回答长度随训练自然增长**、**自我验证与反思**、**"顿悟时刻（Aha moment）"**——模型自发使用
    "Wait, let me re-evaluate…"；AIME 2024 pass@1 从 15.6% 升至 71.0%（多数投票
    86.7%）；
  - 问题：可读性差、语言混杂 → 引出 R1 的多阶段方案。

### R1 的关键细节

  - **冷启动数据**：少量（数千）高质量长 CoT 数据，提升可读性与稳定性；
  - **语言一致性奖励**：防止思考中途切换语言；
  - **拒绝采样 + SFT**：把推理能力与通用能力（写作、问答）结合；
  - **最终 RL** 兼顾推理与"有用 + 无害"；
  - **蒸馏胜过小模型直接 RL**：80 万样本 SFT 的 R1-Distill-Qwen-32B 超过 o1-mini，7B 在
    AIME 上达 55.5%；
  - **失败尝试**：**过程奖励模型（PRM）**（步骤定义困难、易被黑客）与 **MCTS**（搜索空间大）在大规模上未成功，见
    [过程奖励 PRM](0984_LM_FT_PRM.md)。

## o1 与闭源推理模型

  - **OpenAI o1 / o3 / o4-mini / GPT-5（带推理）**：通过大规模 RL 训练
    CoT；**隐藏原始思维链**，仅提供摘要（出于安全 /
    竞争考虑）；\*\*推理努力（reasoning effort）\*\*参数（low /
    medium / high）控制思考量；o3 在 ARC-AGI、AIME、GPQA、SWE-bench 上显著领先；
  - **Anthropic Claude 3.7 / 4 扩展思考（Extended
    Thinking）**：`thinking.budget_tokens`
    控制预算，可见思考摘要，**混合模式**（同一模型可快答或深想），支持**交错思考与工具调用**；
  - **Google Gemini 2.5 / 3 Thinking**：`thinkingBudget`，思考与多模态结合；
  - **xAI Grok 3/4 Think、Kimi K1.5 / K2-Thinking、Qwen3（思考 /
    非思考混合，`/think` `/no_think`）、QwQ、GLM-4.5 /
    4.6、MiniMax-M1、gpt-oss（推理强度可调）、Magistral（Mistral）、Phi-4-reasoning、Nemotron-Nano-v2**。

## 训练要点

| 阶段           | 做法                                                                                           | 说明                                                      |
| ------------ | -------------------------------------------------------------------------------------------- | ------------------------------------------------------- |
| **数据**       | 可验证的**数学 / 代码 / 逻辑 / 科学**题，覆盖难度梯度；过滤过易 / 过难（通过率 0 或 1）的题                                     | 难度分布决定 RL 信号质量                                          |
| **奖励**       | **RLVR**：答案匹配（等价检查）、单元测试、格式；可加长度惩罚 / 语言一致性                                                   | **可验证**避免奖励黑客，见 [奖励黑客与过优化](0983_LM_FT_RewardHacking.md) |
| **算法**       | GRPO、**DAPO**（Clip-Higher、动态采样、token 级损失、超长惩罚）、**Dr.GRPO**（去除长度 / 方差归一偏置）、VAPO、GSPO、PPO（带价值） | 稳定性与样本效率改进                                              |
| **冷启动 SFT**  | 用强模型 / 人工写的长 CoT 打底                                                                          | 提升可读与收敛                                                 |
| **蒸馏**       | 强推理模型的 CoT 数据 SFT 小模型：OpenThoughts、s1（1K 样本）、LIMO、Light-R1                                   | 小模型最划算，见 [蒸馏式对齐](0985_LM_FT_DistillAlignment.md)        |
| **多阶段 / 课程** | 先短 CoT 再逐步放长；先数学代码，再通用                                                                       | 控制长度与稳定                                                 |
| **测试时策略**    | 并行采样 + 多数投票 / 验证器选择（best-of-N），预算强制（budget forcing）                                          | 见 [长思维链与测试时计算](1179_LM_Frontier_TestTimeCompute.md)     |

表中三列：阶段、做法、说明。

## 评估

  - **基准**：AIME 24/25、HMMT、MATH-500、GPQA
    Diamond、LiveCodeBench、Codeforces / IOI、SWE-bench、ARC-AGI、HLE，见
    [代码与数学评测](1146_LM_Eval_CodeMath.md)、[基准测试 MMLU 与
    C-Eval](1145_LM_Eval_MMLU.md)；
  - **需同时报告**：准确率、**平均输出 token 数**、推理预算设置、采样次数（pass@1 多次平均 / maj@k）；
  - **效率指标**：每正确答案的 token 成本；
  - **污染**：优先使用晚于训练截止的新题，见 [评测集污染](1153_LM_Eval_Contamination.md)。

## 局限与问题

| 问题                             | 说明 / 方向                                                                                                           |
| ------------------------------ | ----------------------------------------------------------------------------------------------------------------- |
| **过度思考（Overthinking）**         | 简单问题也产生冗长 CoT，浪费 token 与延迟 → 自适应思考、长度惩罚、混合思考模式、推理努力参数                                                             |
| **思考不足 / 过早放弃（Underthinking）** | 频繁切换思路而不深入                                                                                                        |
| **推理不忠实**                      | CoT 未必反映真实计算；模型可能隐瞒线索，见 [可解释性与可追溯](1161_LM_Safety_Interpretability.md)                                            |
| **幻觉（事实类）**                    | 部分推理模型事实问答幻觉率更高 → 需接地 / 工具，见 [幻觉检测与缓解](1162_LM_Safety_Hallucination.md)                                           |
| **对无关干扰脆弱**                    | CatAttack 类                                                                                                       |
| **泛化**                         | 主要在可验证领域提升；开放领域推理增益有限，奖励难设计                                                                                       |
| **可控性与安全**                     | 长 CoT 中的风险策略；CoT 监控机会与"混淆 CoT"风险                                                                                  |
| **成本 / 延迟**                    | 数万 token 思考，TPOT 敏感，需 [投机解码](1009_LM_Infer_MedusaEAGLE.md)、[Prefix Cache](1002_LM_Infer_PrefixCache.md)、长序列 KV 优化 |
| **RL 的可复现性与稳定性**               | 路由 / 采样不一致（MoE）、熵塌缩、长度爆炸                                                                                          |

表中两列：问题、说明 / 方向。

## 使用建议

1.  **选对任务**：数学 / 代码 / 复杂规划 / 多约束用推理模型；简单问答、改写、抽取用普通模型 / 关闭思考（更快更便宜）；
2.  **提示更简洁**：直接陈述问题与约束，不要手动"一步步思考"，避免 few-shot 干扰；
3.  **控制预算**：设置 `reasoning_effort` / `thinking budget` /
    `max_tokens`（要为思考 + 答案留足空间，否则被截断）；
4.  **温度**：开源推理模型常建议 $T\\approx0.6$、top-p 0.95，避免贪心导致重复，见 [Logprobs
    与采样实现](1011_LM_Infer_Logprobs.md)；
5.  **部署**：推理模型输出长 → 关注 **TPOT 与 KV 显存**，用 vLLM / SGLang 的 reasoning
    parser 分离思考与答案，见 [API 兼容 OpenAI
    接口](1060_LM_Deploy_OpenAIAPI.md)、[vLLM](1015_LM_Infer_vLLM.md)；
6.  **流式展示思考摘要**提升等待体验，见 [流式输出 SSE](1061_LM_Deploy_Streaming.md)；
7.  **成本评估**：按"每解决一个问题的总 token"而非每 token 价格，见
    [推理成本估算](1014_LM_Infer_CostEstimate.md)；
8.  **不要把思考内容当成事实依据或直接展示给终端用户**（可能含不安全 / 不准确的中间想法）；
9.  **自训**：从 **R1-Distill / Qwen3 / 开源数据（OpenThoughts）+ GRPO / DAPO**
    起步，用 [TRL / veRL / OpenRLHF](0989_LM_FT_TRL.md)；小模型优先蒸馏。

## Reference

  - [DeepSeek-R1: Incentivizing Reasoning Capability in LLMs via
    Reinforcement Learning](https://arxiv.org/abs/2501.12948)
  - [Learning to reason with LLMs (OpenAI
    o1)](https://openai.com/index/learning-to-reason-with-llms/)
  - [DeepSeekMath（GRPO）](https://arxiv.org/abs/2402.03300)
  - [DAPO](https://arxiv.org/abs/2503.14476) / [Understanding
    R1-Zero-Like Training (Dr.GRPO)](https://arxiv.org/abs/2503.20783)
  - [Kimi k1.5](https://arxiv.org/abs/2501.12599) /
    [s1](https://arxiv.org/abs/2501.19393)
  - [Do NOT Think That Much for 2+3=? On the Overthinking of o1-Like
    LLMs](https://arxiv.org/abs/2412.21187)
  - [Chain of Thought Monitorability](https://arxiv.org/abs/2507.11473)
