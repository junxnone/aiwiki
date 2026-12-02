-----

| Title     | LM Frontier TestTimeCompute                            |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-02T13:01:42Z`                                 |
| Updated @ | `2026-12-02T13:01:42Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1179) |

-----

# 长思维链与测试时计算

传统扩展律关注**训练时**算力（参数 × 数据）。**测试时计算（Test-Time Compute,
TTC）扩展**指：在**推理阶段**投入更多计算（更长的思考、更多采样、搜索与验证）以换取更高准确率。o1
/ R1 表明：**让模型"想更久"本身就是一条新的扩展维度**。属于 [LM RoadMap](0858_LM_RoadMap.md)，模型见
[推理模型 o1 与 R1](1178_LM_Frontier_ReasoningModels.md)。

## 两条扩展轴

``` mermaid
flowchart LR
    A["能力 = f(训练算力, 测试时算力)"] --> B["训练时：更多参数 / 数据 / RL"]
    A --> C["测试时：更长 CoT（串行） / 更多采样（并行） / 搜索与验证"]
```

图中：同一性能可由"更大模型 + 少思考"或"较小模型 + 多思考"达成，存在可权衡的 Pareto 曲线。

关键结果（Snell et al., 2024 "Scaling LLM Test-Time Compute
Optimally"）：**在合适的问题难度上，用测试时算力可以让小模型胜过 14× 参数的大模型**（在固定
FLOPs 预算下）；但**对最难题**仍需要更强的基座。

## 测试时计算的方法

### 1\. 串行扩展：更长的思维链

  - 让模型生成更长的推理（自我反思、验证、回溯）——o1 / R1 / Claude Thinking / Gemini Thinking；
  - **推理预算（Thinking Budget）**：以 token 数控制思考量；
  - **预算强制（Budget Forcing，s1）**：思考太短时在末尾追加 "Wait"
    强制继续；思考太长时插入终止标记强制收尾，实现**准确率随思考
    token 数平滑增长**（s1-32B：AIME24 从 50% 提升到 57%）；
  - 测试时性能随思考长度大致**对数线性**增长，后期饱和甚至下降（过度思考）。

### 2\. 并行扩展：多采样 + 聚合

| 方法                      | 做法                                                                                                                         |
| ----------------------- | -------------------------------------------------------------------------------------------------------------------------- |
| **自我一致性 / 多数投票（maj@k）** | 采样 $k$ 条完整推理，对答案投票，见 [自我一致性与反思](1069_LM_Prompt_SelfConsistency.md)                                                         |
| **Best-of-N + 验证器**     | 采样 $N$ 条，用**奖励模型 / 验证器**挑最优；验证器可以是 ORM / PRM / 规则 / 单元测试，见 [奖励模型](0978_LM_FT_RewardModel.md)、[过程奖励 PRM](0984_LM_FT_PRM.md) |
| **加权投票**                | 用 RM 分数加权，优于简单多数                                                                                                           |
| **Pass@k 上限**           | 只要 $k$ 条中有一条对（有 oracle 验证时）                                                                                                |

覆盖率（coverage）随采样数的**幂律 / 对数线性**增长（"Large Language
Monkeys"：对有自动验证的任务，覆盖率从 $k=1$ 的 15.9% 提升到
$k=250$ 的 56%，SWE-bench Lite）：

$$ \\text{pass@}k=1-\\Big(1-p\\Big)^{k}\\ \\ (\\text{题目独立同难度时的理想近似}) $$

其中：$p$ 是单次采样答对的概率；$k$ 是采样数；现实中题目难度分布异质，覆盖率增长呈更缓的幂律，见
[代码与数学评测](1146_LM_Eval_CodeMath.md)。

### 3\. 搜索：树 / 束 / MCTS + 过程奖励

  - **步骤级束搜索（Beam Search）+ PRM**：每步用过程奖励模型筛选，保留 top-$b$ 条部分推理；
  - **MCTS / LATS / rStar-Math**：树搜索 + 自我对弈式训练价值模型；rStar-Math
    用小模型（1.5–7B）在 MATH 上达到 o1-preview 水平；
  - **树搜索 vs 长 CoT**：搜索需要外部验证器 / 价值函数；后者把搜索"内化"到模型自身的长 CoT（R1
    路线），**目前后者更简单且更有效**，见 [ReAct
    与思维树](1070_LM_Prompt_ReActToT.md)；
  - **自适应分配**：对难题给更多预算（计算最优策略）。

### 4\. 修订与迭代精修

  - **顺序修订（Self-Refine / 用验证反馈迭代修改）**：对中等难度题更有效；
  - **并行 + 串行组合**：先并行采样，再对候选做修订 / 融合（Generative Verification、**Universal
    Self-Consistency**、**Sequential + Parallel（"Parallel-R1"、Native
    Parallel Reasoner）**、**思维并行（Hogwild\! Inference）**）；
  - **工具增强**：推理中调用代码执行 / 搜索（o3 / Claude 的交错思考 + 工具），把"想"与"做"结合，见
    [代码解释器与沙箱](1092_LM_Agent_CodeSandbox.md)。

## 如何分配测试时算力

**计算最优（compute-optimal）策略**：按问题**难度**自适应：

| 难度     | 最优做法                            |
| ------ | ------------------------------- |
| **简单** | 少量思考 / 直接回答；多思考反而浪费，甚至过度推理出错    |
| **中等** | **串行修订 / 更长思考**或并行投票均有效         |
| **很难** | 需要**搜索 + 强验证器**或更大基座；单纯加大采样收益递减 |

表中两列：难度、最优做法。

  - **难度估计**：用模型自身的通过率 / 置信度 / 简单分类器预测题目难度，再分配预算；
  - **提前停止**：当多数一致性已很高时终止采样（自适应自洽）；
  - **思考长度控制**：长度惩罚的 RL、**L1（Length-Controlled Policy
    Optimization）**、"Thinking Budget"
    训练、ThinkPrune、混合思考（`/no_think`）、**自适应思考模型**（GPT-5
    自动路由、Claude 的混合模式、Qwen3 的 thinking budget）。

## 验证器是关键

测试时扩展的效果**取决于能否可靠选出正确答案**：

| 验证器                                  | 可靠性                                                             | 适用                                            |
| ------------------------------------ | --------------------------------------------------------------- | --------------------------------------------- |
| **可执行 / 规则（单元测试、答案匹配、形式化证明器）**       | **极高**                                                          | 代码、数学、逻辑——扩展 100–1000 倍样本仍有增益                 |
| **ORM / PRM（学习的奖励模型）**               | 中，随采样数增大会被"黑客"（奖励过优化），见 [奖励黑客与过优化](0983_LM_FT_RewardHacking.md) | 开放推理                                          |
| **生成式验证器（GenRM / LLM-as-Judge 带推理）** | 中高，随自身测试时计算增强（"verifier 也扩展"）                                   | 通用，见 [LLM-as-Judge](1151_LM_Eval_LLMJudge.md) |
| **自我评估 / 自一致性**                      | 中，易自我偏好                                                         | 无外部信号时                                        |
| **多数投票（无验证器）**                       | 随 $k$ 增长但**饱和**于模型偏差                                            | 答案可比较的任务                                      |

表中三列：验证器、可靠性、适用。

当验证器不完美时，Best-of-N 的收益在 $N$ 增大后**反而下降**（选到"骗过验证器"的错误解）。**可验证领域 = TTC
最大的受益者**。

## 成本与系统考虑

  - **推理成本显著上升**：长 CoT 的 token 数数倍到数十倍；并行采样成本 $\\propto N$；
  - **延迟**：串行思考 = 更长的 TPOT 累计；并行采样不增延迟但增吞吐需求（可批处理 + Prefix Cache 共享提示），见
    [批处理与吞吐](0997_LM_Infer_Batching.md)、[Prefix
    Cache](1002_LM_Infer_PrefixCache.md)；
  - **KV Cache 压力**：长思考使序列变长，需 KV 压缩 / 卸载 / 混合架构，见 [KV Cache
    压缩](1028_MO_Quantization_LLM_KVCompression.md)、[混合架构
    Jamba](1177_LM_Frontier_HybridArchitecture.md)；
  - **加速**：投机解码 / MTP 对长输出尤其有益，见 [投机解码 Medusa
    EAGLE](1009_LM_Infer_MedusaEAGLE.md)、[多 Token
    预测](1175_LM_Frontier_MultiTokenPrediction.md)；
  - **成本评估口径**：**每解决一个问题的期望成本** $=\\dfrac{\\text{平均 token
    成本}}{\\text{正确率}}$（对有验证器的任务，可用重试），见
    [推理成本估算](1014_LM_Infer_CostEstimate.md)；
  - **训练 vs 推理的权衡**：若请求量巨大，把"思考能力"**蒸馏 / RL 内化**到更小的模型更划算；若请求稀少，用大模型 +
    多思考更灵活。

## 局限与风险

1.  **并非所有任务都受益**：知识检索类 / 事实类任务多思考无助甚至增加幻觉；
2.  **难题上限由基座决定**："会"的能力不会因多采样凭空产生；
3.  **过度思考**与**无意义冗长**；
4.  **推理链不忠实 / 可能隐藏意图**，见
    [可解释性与可追溯](1161_LM_Safety_Interpretability.md)；
5.  **安全**：更长推理可能"推理出"绕过安全策略的论证，需推理时的安全检查（审慎对齐 Deliberative Alignment）；
6.  **评估陷阱**：对比不同模型要**对齐 token 预算 / 成本**，见
    [评测指标选取](1150_LM_Eval_MetricSelection.md)。

## 实践配方

1.  **先看任务是否可验证**：可验证（代码 / 数学 / 结构化）→ 大胆用并行采样 + 验证器；不可验证 → 用更长思考 /
    自洽，并控制预算；
2.  **起步**：选带推理能力的模型 + 设置合适的 thinking budget；
3.  **提升**：maj@k 或 best-of-N（有验证器时）；对难度做自适应；
4.  **工程**：并行请求 + 共享前缀缓存；设预算上限与超时；记录每题 token 与成功率；
5.  **评测**：画 \*\*准确率 vs 测试时算力（token / 采样数）\*\*曲线，找拐点，见
    [提示词评测与回归](1072_LM_Prompt_Evaluation.md)；
6.  **成本优化**：简单请求路由到非思考模式 / 小模型，见
    [多模型路由](1055_LM_Deploy_ModelRouting.md)、[成本延迟优化](1112_LM_App_CostLatency.md)；
7.  长期：把测试时搜索得到的好轨迹用于**自我改进（拒绝采样微调 / RL）**，形成"测试时计算 → 训练数据 → 更强模型"的飞轮，见
    [GRPO 与 RLVR](0977_LM_FT_GRPO.md)。

## Reference

  - [Scaling LLM Test-Time Compute Optimally can be More Effective than
    Scaling Model Parameters](https://arxiv.org/abs/2408.03314)
  - [Large Language Monkeys: Scaling Inference Compute with Repeated
    Sampling](https://arxiv.org/abs/2407.21787)
  - [s1: Simple test-time scaling](https://arxiv.org/abs/2501.19393)
  - [Let's Verify Step by Step](https://arxiv.org/abs/2305.20050)
  - [rStar-Math](https://arxiv.org/abs/2501.04519)
  - [Generative Verifiers: Reward Modeling as Next-Token
    Prediction](https://arxiv.org/abs/2408.15240)
  - [L1: Controlling How Long A Reasoning Model Thinks With
    Reinforcement Learning](https://arxiv.org/abs/2503.04697)
  - [Deliberative Alignment](https://arxiv.org/abs/2412.16339)
