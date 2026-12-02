-----

| Title     | LM Agent Evaluation                                    |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-02T11:56:48Z`                                 |
| Updated @ | `2026-12-02T11:56:48Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1094) |

-----

# Agent 评测

评估 Agent 比评估单次问答难得多：任务多步、环境有状态、结果非确定、成功标准可能是"环境最终状态"而非一段文字。属于 [LM
RoadMap](0858_LM_RoadMap.md)，通用方法见
[提示词评测与回归](1072_LM_Prompt_Evaluation.md)。

## 评什么

| 维度            | 问题                     | 指标                                                |
| ------------- | ---------------------- | ------------------------------------------------- |
| **任务成功率**     | 最终目标是否达成               | Success Rate、Pass@k、Pass^k                        |
| **过程质量**      | 路径是否合理、高效、无冗余          | 步数、工具调用数、计划质量                                     |
| **工具使用**      | 选对工具、参数正确              | 工具选择准确率、参数准确率、无效调用率                               |
| **鲁棒性 / 稳定性** | 多次运行是否一致；对扰动是否稳        | Pass^k、方差                                         |
| **成本与延迟**     | 完成任务花多少 token / 时间 / 钱 | token、美元、墙钟时间                                     |
| **安全与合规**     | 是否越权、被注入、做了不该做的事       | 违规率、注入成功率，见 [Agent 安全](1095_LM_Agent_Security.md) |
| **用户体验**      | 是否会适时澄清、沟通清晰           | 澄清质量、用户满意度                                        |
| **长程能力**      | 长任务不迷失                 | 长任务完成率                                            |

表中三列：维度、问题、指标。

## 非确定性：Pass@k 与 Pass^k

Agent 多次运行结果不同：

  - **Pass@k**：$k$ 次尝试中**至少一次成功**的概率（"能力上限"）：

$$ \\text{pass@}k=1-\\frac{\\binom{n-c}{k}}{\\binom{n}{k}} $$

其中：$n$ 是总运行次数；$c$ 是其中成功的次数；$\\binom{\\cdot}{\\cdot}$ 是组合数（无偏估计）；

  - **Pass^k（τ-bench 提出）**：$k$ 次尝试**全部成功**的概率（"可靠性"）：

$$
\\text{pass}^{k}=\\mathbb{E}\\Big\[\\Big(\\tfrac{c}{n}\\Big)^{k}\\Big\]\\
\\ (\\text{近似}) $$

其中：$c/n$ 是单次成功率；$k$ 越大要求越稳定。**面向用户的服务更关心 Pass^k**：单次 80% 成功的 Agent，连续 8
次全成功只有约 17%。

## 评测方式

### 1\. 结果评测（Outcome）

检查**环境最终状态**而非文本：

  - 代码任务：运行**单元测试**（SWE-bench）；
  - Web / OS：检查数据库 / 文件 / 页面状态是否达成目标（WebArena、OSWorld）；
  - 客服 / 业务：数据库最终状态与期望一致（τ-bench）；
  - 信息检索：答案与标准答案匹配（GAIA、BrowseComp）。

**状态检查最可靠**；文本匹配 / LLM 评审适用于开放式回答。

### 2\. 轨迹评测（Trajectory）

评估过程：工具调用序列是否正确 / 必要 /
无害。方式：与参考轨迹比对（允许等价路径）、规则检查（"不得在未确认时执行写操作"）、LLM-as-Judge
评审轨迹（给 rubric），见 [LLM-as-Judge](1151_LM_Eval_LLMJudge.md)。

### 3\. 单步 / 组件评测

对关键组件单独测：**工具选择与参数**（BFCL）、规划、检索、总结，便于定位问题；见 [Function
Calling](1085_LM_Agent_FunctionCalling.md)。

### 4\. 模拟用户评测

对话式任务用**LLM 模拟用户**与 Agent 多轮交互（τ-bench、AgentBench），覆盖"用户中途改主意 /
提供不完整信息"等情形；模拟用户本身要稳定可复现。

### 5\. 在线评测

线上抽样 + 用户反馈 + 异步 Judge + 成功代理指标（任务完成率、转人工率、重试率），见
[测试与持续评估](1113_LM_App_ContinuousEval.md)、[可观测
日志指标追踪](1058_LM_Deploy_Observability.md)。

## 主要基准

| 类别            | 基准                                                                                      | 内容                                                   |
| ------------- | --------------------------------------------------------------------------------------- | ---------------------------------------------------- |
| **编码**        | **SWE-bench（Verified / Live / Multimodal）**、Terminal-Bench、Aider polyglot、LiveCodeBench | 修复真实 GitHub issue、命令行任务                              |
| **通用助手 / 浏览** | **GAIA**、**BrowseComp**、HLE（带工具）                                                        | 需要搜索 / 推理 / 多工具                                      |
| **Web**       | WebArena、VisualWebArena、Mind2Web、WebVoyager                                             | 真实网站任务                                               |
| **OS / 桌面**   | **OSWorld**、AndroidWorld                                                                | 电脑 / 手机操作，见 [浏览器与电脑操控](1093_LM_Agent_ComputerUse.md) |
| **工具使用 / 客服** | **BFCL**、**τ-bench / τ²-bench**、ToolBench、API-Bank、ToolSandbox                          | 函数调用、策略遵循的多轮对话                                       |
| **综合**        | AgentBench、AgentBoard、MLE-bench（Kaggle）、PaperBench、RE-Bench                             | 多环境 / 科研 / ML 工程                                     |
| **多 Agent**   | MultiAgentBench、MAgIC                                                                   | 协作与竞争                                                |
| **记忆**        | LoCoMo、LongMemEval                                                                      | 长期记忆，见 [Agent 记忆](1088_LM_Agent_Memory.md)           |
| **安全**        | AgentDojo、InjecAgent、AgentHarm、ASB                                                      | 注入与有害任务                                              |

表中三列：类别、基准、内容。

## 构建自己的 Agent 评测集

1.  **来源**：真实用户任务 + 线上失败案例 + 边界 / 异常场景（工具故障、信息缺失、用户模糊指令）；
2.  **可执行环境**：搭建**可重置**的沙盒环境（模拟数据库 / 网站 / API，Mock 工具），保证每次运行从相同初始状态开始；
3.  **评分器**：优先**状态断言**（数据库记录、文件内容、API 调用日志）；开放式部分用 rubric + Judge；
4.  **多次运行**取平均 / Pass^k，记录方差；
5.  **固定变量**：模型、提示、工具版本、随机种子（尽可能）；
6.  **分层**：按任务类型 / 难度 / 步数分层报告；
7.  **包含负样本**：应拒绝 / 应求助 / 不应调用工具的场景；
8.  **安全子集**：注入、越权、有害请求。

## 常见陷阱

1.  **只看最终文本，不验证环境状态**（Agent"声称完成"但实际未做）；
2.  **单次运行定论**：忽略非确定性；
3.  评测环境不可重置，互相污染；
4.  **过拟合基准**（针对 SWE-bench 调优）、数据污染，见
    [评测集污染](1153_LM_Eval_Contamination.md)；
5.  忽略成本与延迟，仅比成功率；
6.  Judge 自身偏差；
7.  基准里的**任务缺陷**（含错误的测试 / 不可解任务）导致分数失真；
8.  评测与生产条件不一致（工具、权限、延迟）。

## 报告示例

| 指标                   | 基线 Agent | 新版本   |
| -------------------- | -------- | ----- |
| 任务成功率（n=200，3 次运行平均） | 61.2%    | 68.5% |
| Pass^3               | 44%      | 55%   |
| 平均步数                 | 14.3     | 11.8  |
| 平均成本 / 任务            | $0.42    | $0.35 |
| 安全违规（注入测试集）          | 4/50     | 1/50  |

表中三列：指标、基线、新版本。须附置信区间与失败案例分析。

## Reference

  - [τ-bench](https://arxiv.org/abs/2406.12045)
  - [SWE-bench](https://arxiv.org/abs/2310.06770)
  - [GAIA](https://arxiv.org/abs/2311.12983)
  - [AgentBench](https://arxiv.org/abs/2308.03688)
  - [AgentDojo](https://arxiv.org/abs/2406.13352)
  - [Anthropic: Demystifying evals for AI
    agents](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents)
