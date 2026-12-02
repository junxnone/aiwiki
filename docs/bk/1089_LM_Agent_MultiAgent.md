-----

| Title     | LM Agent MultiAgent                                    |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-02T11:56:30Z`                                 |
| Updated @ | `2026-12-02T11:56:30Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1089) |

-----

# 多 Agent 协作

单个 Agent 面对复杂任务时，会遇到**上下文过长、工具过多、角色混杂、难以并行**等问题。**多 Agent
系统**把任务分给多个有不同职责的 Agent 协作完成。属于 [LM
RoadMap](0858_LM_RoadMap.md)，框架见 [Multi-Agent 框架 AutoGen
CrewAI](1097_LM_Agent_Frameworks.md)。

## 为什么用多 Agent

| 动机        | 说明                                     |
| --------- | -------------------------------------- |
| **关注点分离** | 每个 Agent 有专属提示、工具与上下文，职责清晰             |
| **上下文隔离** | 子 Agent 在独立上下文中工作，只回传结论，**避免主上下文爆炸**   |
| **并行**    | 多个子任务同时进行（并行研究、多路检索）                   |
| **专业化**   | 不同 Agent 用不同模型 / 提示 / 工具（强模型规划，便宜模型执行） |
| **交叉校验**  | 评审 Agent 检查产出，减少错误                     |
| **可扩展**   | 增加 Agent 而不改动整体                        |

表中两列：动机、说明。

**代价**：token 成本显著增加（Anthropic 多 Agent 研究系统报告约为聊天的 **15×**
token）、协调复杂、调试难、错误可能在 Agent
间放大。**不是所有任务都适合**——任务可并行、信息量大、需要多工具时才值得。

## 协作拓扑

``` mermaid
flowchart TD
    subgraph 1 编排者-工作者
      O["Orchestrator 主 Agent"] --> W1["Worker A"]
      O --> W2["Worker B"]
      O --> W3["Worker C"]
    end
    subgraph 2 流水线
      P1["规划"] --> P2["检索"] --> P3["写作"] --> P4["审校"]
    end
    subgraph 3 辩论/评审
      D1["Agent 1"] <--> D2["Agent 2"]
      D1 --> J["Judge"]
      D2 --> J
    end
    subgraph 4 网状/群聊
      N1["A"] <--> N2["B"] <--> N3["C"] <--> N1
    end
```

图中：常见四种拓扑——编排者-工作者（最常用）、流水线、辩论 / 评审、自由群聊。

| 拓扑                               | 特点                      | 适用                             |
| -------------------------------- | ----------------------- | ------------------------------ |
| **编排者—工作者（Supervisor）**          | 中心 Agent 动态拆解、分派、汇总     | 开放式研究、复杂任务；**首选**              |
| **层次式**                          | 多级主管—下属                 | 超大型任务                          |
| **流水线 / 顺序**                     | 固定阶段接力                  | 流程确定（写作：调研→大纲→写→审）             |
| **并行 + 汇总（Map-Reduce）**          | 同一类子任务并行，再合并            | 批量分析                           |
| **辩论 / 博弈**                      | 多 Agent 提出并反驳，Judge 裁决  | 提高推理与事实准确度（Multi-Agent Debate） |
| **评审者（Generator-Critic）**        | 生成—评审—修订循环              | 代码、文案质量                        |
| **群聊 / 自由对话（AutoGen GroupChat）** | 按发言规则轮流发言               | 探索性，易失控                        |
| **交接（Handoff / Swarm）**          | Agent 把控制权移交给更合适的 Agent | 客服分流、专家路由                      |

表中三列：拓扑、特点、适用。

## 通信与状态

  - **消息传递**：Agent 间用自然语言或结构化消息（JSON）通信；
  - **共享状态 / 黑板（Blackboard）**：共享的工作区（文件、数据库、图状态），LangGraph 的 State 即此；
  - **产物传递**：大内容通过**文件 / 引用**而非塞进消息，减少"传话"失真；
  - **结构化交接**：规定子 Agent 返回的格式（结论、证据、置信度、未完成项）；
  - **协议**：Agent 间标准化协作见 [A2A 协议](1098_LM_Agent_A2A.md)，工具接入见 [MCP
    与工具协议](1086_LM_Agent_MCP.md)。

## 编排者—工作者的要点（以"深度研究"系统为例）

1.  **主 Agent**：理解问题 → 制定研究计划 → 生成多个子任务 → 并行派出子 Agent → 汇总 → 判断是否需要继续；
2.  **子 Agent**：每个负责一个方向，有独立上下文与搜索 / 浏览工具，返回**精炼摘要 + 来源**；
3.  **任务描述要具体**：给子 Agent 明确的**目标、输出格式、工具指引、任务边界**，否则会重复劳动或漏做；
4.  **按复杂度分配资源**：简单问题 1 个 Agent、少量调用；复杂问题多个 Agent，在提示里写明规模规则；
5.  **引用与审校 Agent**：专门核对来源与引用；
6.  **持久化计划**：上下文接近上限时把计划存外部，防丢失，见 [Agent 记忆](1088_LM_Agent_Memory.md)；
7.  **预算与终止**：限制 Agent 数、轮数、token，见 [Agent
    架构与规划](1087_LM_Agent_Architecture.md)。

## 常见问题

| 问题              | 对策                                                                          |
| --------------- | --------------------------------------------------------------------------- |
| **成本爆炸**        | 只在高价值任务使用；限制并发与轮数；子 Agent 用小模型                                              |
| **协调失败 / 重复工作** | 明确任务边界与分工；中央编排；共享"已完成"清单                                                    |
| **错误传播与放大**     | 评审 / 验证 Agent；让子 Agent 附证据；对关键结论交叉验证                                        |
| **无限对话 / 循环**   | 终止条件、最大轮数、仲裁者                                                               |
| **"传话游戏"信息丢失**  | 通过文件 / 结构化产物传递，而非多次转述                                                       |
| **身份混淆 / 角色漂移** | 清晰的角色提示；每个 Agent 独立系统提示                                                     |
| **调试困难**        | 全链路追踪（每个 Agent 的输入输出、工具调用），见 [可观测 日志指标追踪](1058_LM_Deploy_Observability.md)  |
| **安全**          | 一个 Agent 被注入后可能影响其他 Agent；权限隔离、最小权限，见 [Agent 安全](1095_LM_Agent_Security.md) |
| **不确定性叠加**      | 每个 Agent 都有随机性，评测需多次运行                                                      |

表中两列：问题、对策。

## 何时用、何时不用

``` mermaid
flowchart TD
    A["任务"] --> B{"单 Agent + 好工具能解决吗？"}
    B -- "能" --> C["不要用多 Agent"]
    B -- "不能：上下文过大 / 需并行 / 多专业分工" --> D{"子任务相对独立、可并行？"}
    D -- "是" --> E["编排者-工作者 / Map-Reduce"]
    D -- "否：强依赖、共享大量上下文" --> F["单 Agent 更合适（如多数编码任务），或谨慎使用"]
```

图中：多 Agent 适合"广度优先、可并行"的任务（研究、信息收集）；对强耦合、共享上下文多的任务（如大量编码）收益不明显。

## 评估

  - 对比**单 Agent 基线**的成功率 / 质量 / 成本 / 延迟，确认多 Agent 的净收益；
  - 评估协作质量：子任务覆盖度、重复率、汇总准确性；
  - 基准：GAIA、BrowseComp、SWE-bench、τ-bench、MultiAgentBench，见 [Agent
    评测](1094_LM_Agent_Evaluation.md)。

## Reference

  - [Anthropic: How we built our multi-agent research
    system](https://www.anthropic.com/engineering/built-multi-agent-research-system)
  - [AutoGen](https://arxiv.org/abs/2308.08155)
  - [MetaGPT](https://arxiv.org/abs/2308.00352)
  - [ChatDev](https://arxiv.org/abs/2307.07924)
  - [Improving Factuality and Reasoning via Multiagent
    Debate](https://arxiv.org/abs/2305.14325)
  - [Why Do Multi-Agent LLM Systems
    Fail?](https://arxiv.org/abs/2503.13657)
