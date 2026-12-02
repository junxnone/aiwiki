-----

| Title     | LM App CodeAssistant                                   |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-02T12:05:18Z`                                 |
| Updated @ | `2026-12-02T12:05:18Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1100) |

-----

# 代码助手

**AI 代码助手**是 LLM 最成熟的落地场景之一：从行内补全、代码问答，到能自主改仓库的**编码 Agent**。属于 [LM
RoadMap](0858_LM_RoadMap.md)，代码模型见
[代码模型与领域模型](1187_LM_Frontier_CodeModels.md)。

## 形态演进

| 阶段 | 形态                | 例子                                                                               | 交互                       |
| -- | ----------------- | -------------------------------------------------------------------------------- | ------------------------ |
| 1  | **行内 / 块补全（FIM）** | Copilot、Codeium、Tabnine、通义灵码、Cursor Tab                                          | 打字时即时建议，Tab 接受           |
| 2  | **聊天 / 问答**       | Copilot Chat、IDE 侧边栏                                                             | 问解释、写函数、查错               |
| 3  | **编辑 / 多文件修改**    | Cursor Composer、Copilot Edits                                                    | 描述需求，模型改多个文件，用户审阅 diff   |
| 4  | **编码 Agent**      | **Claude Code、Codex CLI、Cursor Agent、Copilot Agent、Devin、OpenHands、Aider、Cline** | 自主读仓库、运行命令与测试、迭代修复，提交 PR |
| 5  | **云端异步 Agent**    | Codex Cloud、Jules、Copilot coding agent                                           | 分派 issue，后台完成并提 PR       |

表中四列：阶段、形态、例子、交互。

## 关键技术

### 1\. 补全：Fill-in-the-Middle（FIM）

代码补全需要**同时看光标前后文**。训练时把文档切成 `prefix / middle / suffix`，重排为 `<PRE> prefix
<SUF> suffix <MID>` 让模型生成 middle：

$$ \\text{输入}=\\texttt{<PRE>}\\ \\text{prefix}\\ \\texttt{<SUF>}\\
\\text{suffix}\\ \\texttt{<MID>}\\ \\Rightarrow\\ \\text{生成 middle} $$

其中：prefix / suffix 是光标前后的代码；`<PRE>`、`<SUF>`、`<MID>` 是特殊标记。要求**低延迟**（\<
300 ms）：用小模型（1–7B 代码模型）、投机解码、前缀缓存、单仓库上下文截取，见 [Prefix
Cache](1002_LM_Infer_PrefixCache.md)。

### 2\. 上下文构建（最重要）

模型只看得到你给它的上下文，质量很大程度取决于**检索与拼装**：

  - **当前文件 + 光标附近**；打开的标签页、最近编辑；
  - **仓库级检索**：嵌入检索 / BM25 / 符号索引（定义、引用、调用图）/ 语言服务器（LSP）信息 / Tree-sitter
    抽取签名，见 [混合检索 BM25 加向量](1079_LM_RAG_HybridSearch.md)；
  - **仓库地图（Repo Map）**：文件树 + 关键符号摘要（Aider）；
  - **规则文件**：`AGENTS.md` / `CLAUDE.md` / `.cursorrules` 存放项目约定与命令；
  - **Git 历史、diff、issue、文档**；
  - 窗口有限 → 优先级排序与压缩，见 [上下文压缩](1013_LM_Infer_ContextCompression.md)。

### 3\. 编码 Agent 的工具

  - 读 / 搜索 / 编辑文件（精确的 diff / str\_replace 编辑）、`grep` / `glob`；
  - **执行命令**（构建、测试、lint、运行脚本）——获取**可靠的外部反馈**，是 Agent 超越补全的关键，见
    [计划与反思](1091_LM_Agent_PlanReflect.md)；
  - Git、浏览器、MCP 工具（数据库、Issue 系统），见 [MCP 与工具协议](1086_LM_Agent_MCP.md)；
  - **沙箱与权限**，见 [代码解释器与沙箱](1092_LM_Agent_CodeSandbox.md)。

典型循环：**理解需求 → 探索代码 → 制定计划 → 修改 → 运行测试 → 读报错 → 修复 → 总结**。

### 4\. 模型

  - 通用强模型（Claude、GPT、Gemini）+
    专用代码模型（Qwen2.5-Coder、DeepSeek-Coder、Codestral、StarCoder2）；
  - 补全用小而快，Agent 用强推理模型；
  - 训练：大规模代码预训练 + 指令微调 + **执行反馈 RL**（单元测试作为可验证奖励），见 [GRPO 与
    RLVR](0977_LM_FT_GRPO.md)。

## 评估

| 类别         | 基准 / 指标                                            |
| ---------- | -------------------------------------------------- |
| 函数级生成      | HumanEval、MBPP、EvalPlus、LiveCodeBench（防污染）         |
| 仓库级补全      | RepoBench、CrossCodeEval                            |
| **真实问题修复** | **SWE-bench Verified / Live**、SWE-bench Multimodal |
| 终端 / 综合    | Terminal-Bench、Aider polyglot                      |
| **产品指标**   | **补全接受率**、**保留率（接受后未被改动的比例）**、每周活跃用户、节省时间、PR 合并率   |

表中两列：类别、基准 / 指标。见 [代码与数学评测](1146_LM_Eval_CodeMath.md)、[Agent
评测](1094_LM_Agent_Evaluation.md)。

## 使用与落地建议

1.  **小步、可验证**：让 Agent 先写测试或明确验收标准，再改代码；
2.  **提供上下文文件**（项目说明、构建 / 测试命令、代码规范）；
3.  **审阅每个 diff**；对安全、并发、边界与性能敏感处重点审查；
4.  **权限分级**：默认只读 / 需确认命令；危险命令（`rm`、`git push --force`、访问凭据）禁止或人工确认；
5.  **隔离环境**：在容器 / 分支 / worktree 中运行 Agent；
6.  **CI 兜底**：测试、静态分析、依赖与漏洞扫描、代码评审；
7.  **团队规范**：标注 AI 生成、许可证合规、代码归属；
8.  衡量**真实效率**（注意"感觉更快"可能与实际不符，需数据）。

## 风险

| 风险                                                                              | 对策                                                    |
| ------------------------------------------------------------------------------- | ----------------------------------------------------- |
| **幻觉**：调用不存在的 API / 库、过时用法                                                      | 编译 / 测试 / 类型检查；提供文档上下文；检索最新版本文档                       |
| **安全漏洞**：注入、硬编码密钥、不安全默认值                                                        | SAST / 依赖扫描、安全提示、人工审查                                 |
| **依赖投毒（Slopsquatting）**：模型编造包名被攻击者抢注                                            | 核对包是否真实存在与可信                                          |
| **提示注入**：仓库 / issue / 网页中的恶意指令诱导 Agent，见 [提示注入与防护](1066_LM_Prompt_Injection.md) | 隔离、最小权限、人工确认，见 [Agent 安全](1095_LM_Agent_Security.md)  |
| **数据泄露**：专有代码上传到第三方                                                             | 私有部署 / 零保留协议，见 [私有化部署方案](1050_LM_Deploy_OnPremise.md) |
| **许可证与版权**：生成片段与开源代码相似                                                          | 重复代码检测 / 过滤、合规策略                                      |
| **技能退化 / 过度依赖**                                                                 | 保持审阅与学习                                               |
| **代码质量与可维护性下降**（大量"能跑但冗余"的代码）                                                   | 规范、重构、评审                                              |

表中两列：风险、对策。

## 自建 / 私有化要点

  - 补全模型：Qwen2.5-Coder-7B / DeepSeek-Coder 用 vLLM / TGI 部署，**低延迟**优先，见
    [vLLM](1015_LM_Infer_vLLM.md)；
  - IDE 插件：Continue、Tabby、Cline、Roo Code、Aider（开源，可接自有 OpenAI 兼容端点，见
    [API 兼容 OpenAI 接口](1060_LM_Deploy_OpenAIAPI.md)）；
  - 仓库索引：本地嵌入 + 符号索引，权限同步；
  - 日志与反馈：接受率、拒绝原因，用于持续优化与微调，见 [日志与用户反馈闭环](1114_LM_App_FeedbackLoop.md)。

## Reference

  - [Efficient Training of Language Models to Fill in the
    Middle](https://arxiv.org/abs/2207.14255)
  - [SWE-bench](https://arxiv.org/abs/2310.06770)
  - [Qwen2.5-Coder](https://arxiv.org/abs/2409.12186)
  - [Anthropic: Claude Code best
    practices](https://www.anthropic.com/engineering/claude-code-best-practices)
  - [Aider: Repo map](https://aider.chat/docs/repomap.html)
  - [Measuring the Impact of Early-2025 AI on Experienced Developer
    Productivity](https://arxiv.org/abs/2507.09089)
