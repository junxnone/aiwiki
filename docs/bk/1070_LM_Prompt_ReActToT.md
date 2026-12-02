-----

| Title     | LM Prompt ReActToT                                     |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-02T11:42:18Z`                                 |
| Updated @ | `2026-12-02T11:42:18Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1070) |

-----

# ReAct 与思维树

**ReAct**（Reason + Act）让模型**交替进行推理与工具行动**，用外部观察校正推理；**思维树（Tree of
Thoughts, ToT）**把推理视为**树搜索**，可探索多条路径、评估并回溯。二者把"一次生成"扩展为"带搜索与反馈的过程"。属于
[LM RoadMap](0858_LM_RoadMap.md)，Agent 架构见 [Agent
架构与规划](1087_LM_Agent_Architecture.md)。

## ReAct

循环：**Thought（思考）→ Action（行动）→ Observation（观察）→ ……→ Answer**。

``` text
问题：iPhone 16 发布那天美国的联邦基准利率是多少？
Thought 1: 需要先知道 iPhone 16 的发布日期。
Action 1: search("iPhone 16 发布日期")
Observation 1: 2024 年 9 月 9 日发布会，9 月 20 日开售。
Thought 2: 发布日 2024-09-09，需查当日联邦基金利率目标区间。
Action 2: search("2024年9月9日 联邦基金利率目标区间")
Observation 2: 5.25%–5.50%（9 月 18 日才降息）。
Thought 3: 已有足够信息。
Answer: 5.25%–5.50%。
```

``` mermaid
flowchart LR
    T["Thought：推理下一步"] --> A["Action：调用工具"] --> O["Observation：工具返回"] --> T
    T --> F["Final Answer"]
```

图中：推理决定行动，行动结果又反馈到推理——**推理指导行动，行动为推理提供事实依据**。

为什么有效：

  - 纯 CoT 易**幻觉且无法更新事实**；纯行动缺少**规划与异常处理**；二者结合互补；
  - 外部观察**打断错误推理链**，减少错误传播；
  - 可解释：Thought 记录了决策依据，便于调试。

### 实现要点

1.  **提示模板**：描述可用工具与格式（`Action: tool_name[args]`），给 1–3 个完整示例；现代做法用**原生
    Function Calling**，由模型输出结构化工具调用，见 [Function
    Calling](1085_LM_Agent_FunctionCalling.md)；
2.  **解析与执行**：解析 Action，执行工具，把结果作为 Observation 追加，**停止词**设为
    `Observation:` 以防模型自己编造观察结果；
3.  **终止条件**：模型给出最终答案，或达到**最大步数 / 预算**；
4.  **错误处理**：工具报错信息回传，让模型调整；
5.  **上下文增长**：每步追加会膨胀，需要截断 / 摘要，见
    [上下文压缩](1013_LM_Infer_ContextCompression.md)；
6.  **风险**：循环、重复调用、被工具返回内容注入，见
    [提示注入与防护](1066_LM_Prompt_Injection.md)、[Agent
    安全](1095_LM_Agent_Security.md)。

ReAct 是几乎所有现代 Agent 框架（LangChain Agents、LlamaIndex Agents、AutoGen、OpenAI
Assistants / Agents SDK）的**基本循环**。

## 思维树（ToT）

把解题过程建模为在"思维"（中间推理步骤）构成的树上搜索：

``` mermaid
flowchart TD
    R["问题"] --> A["思路A"]
    R --> B["思路B"]
    R --> C["思路C"]
    A --> A1["A-1"] --> A1x["✗ 死路，回溯"]
    A --> A2["A-2"] --> A2a["✓ 继续展开"] --> S["解"]
    B --> B1["B-1（评估：差，剪枝）"]
```

图中：每个节点是一个部分解（thought）；用模型评估节点前景，保留好的、剪掉差的、必要时回溯。

四个组件：

1.  **思维分解**：把任务拆成若干步（如 24 点：每步选两个数与运算；创意写作：先写大纲再写段落）；
2.  **思维生成**：每个节点生成 $b$ 个候选后继（采样或分别提议）；
3.  **状态评估**：让模型打分（"这个部分解能否得到 24？确定 / 可能 / 不可能"）或投票比较；
4.  **搜索算法**：BFS（每层保留最优 $k$ 个）、DFS（带回溯）、束搜索、MCTS。

$$ \\text{总调用次数}\\approx b\\times d\\times(\\text{评估次数})\\ \\ \\text{随分支
}b\\text{、深度 }d\\text{ 增长} $$

其中：$b$ 是分支数；$d$ 是搜索深度。ToT 的成本远高于 CoT / 自我一致性，需要在**确实需要探索 / 回溯**的任务上使用。

效果：在 Game of 24 上，GPT-4 + CoT 仅约 4% 成功，ToT 达到约 74%；对创意写作、迷你填字游戏也有提升。

### 相关变体

| 方法                                   | 思路                                                                               |
| ------------------------------------ | -------------------------------------------------------------------------------- |
| **Graph of Thoughts**                | 思维可合并 / 循环，形成图                                                                   |
| **LATS（Language Agent Tree Search）** | MCTS + ReAct + 反思                                                                |
| **Self-Consistency**                 | 把"多条独立链 + 投票"作为最简单的搜索，见 [自我一致性与反思](1069_LM_Prompt_SelfConsistency.md)            |
| **Beam / MCTS + 过程奖励模型（PRM）**        | 用学习到的步骤奖励引导搜索，见 [过程奖励 PRM](0984_LM_FT_PRM.md)                                    |
| **推理模型的内化搜索**                        | o1 / R1 在长思维链里自行"尝试—回溯—验证"，见 [推理模型 o1 与 R1](1178_LM_Frontier_ReasoningModels.md) |

表中两列：方法、思路。

## ReAct 与 ToT 对比

| 维度   | ReAct                   | ToT                    |
| ---- | ----------------------- | ---------------------- |
| 核心   | 推理 + 外部行动，单条轨迹          | 推理空间搜索，多条轨迹 + 评估 + 回溯  |
| 外部信息 | 依赖工具获取事实                | 主要内部搜索（可结合工具）          |
| 成本   | 步数线性增长                  | 分支 × 深度，较高             |
| 适用   | 需要查证、操作环境的任务（问答、网页、API） | 需要探索 / 规划的难题（谜题、规划、创意） |
| 失败模式 | 循环、错误工具使用、注入            | 评估器不准导致误剪枝，开销大         |

表中三列：维度、ReAct、ToT。二者可结合：在 Agent 的每个决策点做小规模树搜索。

## 实践建议

1.  **默认用 ReAct / 原生工具调用**构建 Agent；
2.  **设预算**：最大步数、最大 token、工具调用次数、超时；
3.  **记录完整轨迹**（Thought / Action / Observation）以便调试与评测，见 [Agent
    评测](1094_LM_Agent_Evaluation.md)；
4.  **工具描述要清楚**（名称、参数、何时使用、示例），工具设计好坏直接决定成败；
5.  **ToT 仅用于确有需要的难题**，并先尝试更便宜的 CoT + 自我一致性；
6.  引入**可验证信号**（代码执行、规则检查）作评估器，比"模型自评"可靠；
7.  现代推理模型往往无需手写 ToT，直接用其"思考预算"参数即可，见
    [长思维链与测试时计算](1179_LM_Frontier_TestTimeCompute.md)。

## Reference

  - [ReAct: Synergizing Reasoning and Acting in Language
    Models](https://arxiv.org/abs/2210.03629)
  - [Tree of Thoughts](https://arxiv.org/abs/2305.10601)
  - [Graph of Thoughts](https://arxiv.org/abs/2308.09687)
  - [Language Agent Tree Search
    (LATS)](https://arxiv.org/abs/2310.04406)
  - [Toolformer](https://arxiv.org/abs/2302.04761)
