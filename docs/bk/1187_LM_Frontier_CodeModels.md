-----

| Title     | LM Frontier CodeModels                                 |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-02T13:09:52Z`                                 |
| Updated @ | `2026-12-02T13:09:52Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1187) |

-----

# 代码模型与领域模型

**代码模型**是最成功的领域大模型：数据可验证（测试、编译）、价值高、反馈快。从 Codex / Code Llama 到
**Qwen3-Coder、DeepSeek-Coder-V2、Claude / GPT / Gemini
的编码能力**，代码模型已从补全走向**自主修复仓库问题的
Agent**。本文既总结代码模型的训练配方，也把这套方法推广到**其他领域模型**。属于 [LM
RoadMap](0858_LM_RoadMap.md)，应用见
[代码助手](1100_LM_App_CodeAssistant.md)，领域构建流程见
[领域模型构建流程](0969_LM_FT_DomainModel.md)。

## 代码模型的演进

| 阶段                | 代表                                                                                                                                                                     | 特点                                                                                             |
| ----------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| **补全 / 小模型**      | Codex（2021）→ Copilot、**SantaCoder、StarCoder / StarCoder2（BigCode，开放数据 The Stack v2）**、CodeGen、InCoder                                                                  | 在 GitHub 代码上预训练，**FIM**                                                                        |
| **专用代码基座**        | **Code Llama（Llama 2 继续训练 500B 代码 token）、DeepSeek-Coder（V1/V2：V2 为 MoE 236B）、CodeQwen / Qwen2.5-Coder、Codestral（Mistral）、Granite Code（IBM）、CodeGemma、OpenCoder（完全开放）** | 大规模代码 + 自然语言混合，长上下文（16K–128K）                                                                  |
| **通用强模型内化代码**     | GPT-4 / Claude 3.5+ / Gemini / Llama 3 / Qwen3                                                                                                                         | 代码能力成为通用模型核心，**代码数据也提升推理能力**                                                                   |
| **推理 + RL 的代码模型** | **DeepSeek-R1、o3、Claude 3.7 / 4（扩展思考）、Qwen3-Coder、Kimi-Dev、Devstral、SWE-RL、DeepCoder-14B、Seed-Coder、GLM-4.5**                                                          | **RLVR（用单元测试 / 执行结果作可验证奖励）**，竞赛级编程接近人类顶尖                                                       |
| **Agentic 编码模型**  | **Claude Code / Sonnet 4.5、Qwen3-Coder-480B、Kimi K2、GPT-5-Codex、SWE-agent 系、OpenHands、SWE-Gym、SWE-smith、Devstral**                                                     | 训练在**真实仓库 + 工具调用 + 长轨迹**上；SWE-bench Verified 70%+ 水平，见 [Agent 评测](1094_LM_Agent_Evaluation.md) |

表中三列：阶段、代表、特点。

## 训练配方

``` mermaid
flowchart LR
    A["代码 + 文本混合预训练：GitHub、Stack v2、Common Crawl 代码相关、论文 / 文档、数学 / 推理数据"] --> B["FIM 与仓库级训练：跨文件拼接、依赖拓扑排序、长上下文"] --> C["继续预训练：高质量 / 合成代码、教科书式、测试驱动数据"] --> D["SFT：指令、补全、调试、解释、重构、测试生成、工具调用轨迹"] --> E["RLVR：单元测试 / 编译 / 沙箱执行奖励；SWE 环境多轮 RL"] --> F["Agentic 后训练：仓库环境、终端、长任务"]
```

图中：代码模型的特点是**预训练阶段就有大量代码**，后训练可使用**可执行验证**获得高质量奖励。

### 1\. 数据

  - **来源**：GitHub 公开仓库（**The Stack v2：67.5 TB，619 种语言，按许可证过滤**）、提交 / PR
    / Issue、Stack Overflow、Jupyter Notebook、文档与教程、竞赛题库（Codeforces /
    AtCoder / LeetCode）、数学与推理数据；
  - **清洗**：许可证过滤（尊重 opt-out，如 BigCode 的 "Am I in The Stack"）、**去重（精确 +
    近似，对代码尤其重要）**、**质量过滤**（语法可解析、静态分析、测试存在、星标 /
    活跃度启发式、**学习式质量分类器**）、**PII /
    密钥脱敏**、**去除基准泄漏**（HumanEval / MBPP / LiveCodeBench 去污染），见
    [数据清洗与去重](0921_LM_Train_DataCleaning.md)、[评测集污染](1153_LM_Eval_Contamination.md)；
  - **语言配比**：Python / JS / Java / C++ 为主，保留长尾语言；**代码 : 自然语言**比例（如 Code
    Llama 约 85% 代码 + 8% 代码相关自然语言 + 7% 通用文本，避免丧失通用能力）；
  - **仓库级结构**：按依赖关系排序文件、拼接同仓库文件（**Repo-level
    pretraining，DeepSeek-Coder**）以学会跨文件上下文；
  - **合成数据**：OSS-Instruct（以开源代码片段为种子让 LLM 生成题 +
    解，Magicoder）、Evol-Instruct（WizardCoder）、**测试驱动合成（生成测试 →
    筛选通过的解）**、自博弈 / 拒绝采样、**SWE
    任务合成（SWE-smith、SWE-Gym、R2E）**、**执行反馈修复数据**，见
    [合成数据](0923_LM_Train_SyntheticData.md)；
  - **代码的"推理红利"**：加入代码数据显著提升通用推理（结构化、逻辑），因此通用 LLM 也大量用代码。

### 2\. 训练目标与技巧

  - **Fill-in-the-Middle（FIM）**：PSM / SPM 格式（`<PRE> prefix <SUF> suffix
    <MID>`），以 50%–90% 概率对样本做 FIM 变换，**不损失左到右能力**，见
    [代码助手](1100_LM_App_CodeAssistant.md)；
  - **长上下文**：16K → 128K+（仓库级任务），RoPE 基底放大 / YaRN，见
    [长上下文新方法](1174_LM_Frontier_LongContext.md)；
  - **多语言平衡与课程学习**：先通用后代码，或混合；
  - **Tokenizer**：针对代码优化（缩进、空白、常见符号 token 化效率）；
  - **MoE**：DeepSeek-Coder-V2、Qwen3-Coder（480B-A35B）以大容量覆盖多语言多框架，见 [MoE
    新进展](1170_LM_Frontier_MoE.md)。

### 3\. 后训练：可验证奖励是关键

代码有天然的**自动验证器**，使 RL 训练尤其有效：

$$ r(\\text{solution})=\\mathbb{1}\\big\[\\text{通过所有单元测试且在时限 /
内存内}\\big\]\\ \\ (\\text{可加格式、风格、效率项}) $$

其中：奖励来自**沙箱执行**测试用例；二元通过奖励稳定、难被"奖励黑客"（但仍需防止**硬编码测试、读取测试文件、修改测试、利用沙箱漏洞**），见
[GRPO 与
RLVR](0977_LM_FT_GRPO.md)、[奖励黑客与过优化](0983_LM_FT_RewardHacking.md)、[代码解释器与沙箱](1092_LM_Agent_CodeSandbox.md)。

  - **竞赛编程 RL**：DeepCoder、CodeRL、AceCode、**o1 / o3 在 Codeforces 达到
    Grandmaster 级**；
  - **仓库级 Agent RL**：**SWE-RL（用 GitHub PR 数据 + 相似度奖励）、SWE-Gym / R2E-Gym
    /
    SWE-smith（可执行环境）、Kimi-Dev、Skywork-SWE、DeepSWE**——多轮工具调用、长上下文、环境成本高；
  - **测试生成与自验证**：模型同时生成解与测试（**CURE**、**Self-play**），交叉验证；
  - **偏好优化**：代码风格 / 可读性偏好 DPO；
  - **工具使用训练**：终端、编辑器、搜索、Git、调试器；**Claude Code / Codex CLI** 范式。

## 评测

| 类别              | 基准                                                                                                                                          |
| --------------- | ------------------------------------------------------------------------------------------------------------------------------------------- |
| **函数级**         | HumanEval / HumanEval+ / MBPP / MBPP+（EvalPlus）、**LiveCodeBench（抗污染）**、BigCodeBench、**CRUXEval（代码推理）**、MultiPL-E（多语言）                       |
| **竞赛**          | Codeforces / CodeElo、USACO、IOI / ICPC 实测、LiveCodeBench Pro                                                                                  |
| **仓库级 / Agent** | **SWE-bench（Verified / Live / Multimodal / Pro）、Terminal-Bench、Aider polyglot、RepoBench、CrossCodeEval、SWE-Lancer（自由职业任务）、Commit0、DevBench** |
| **安全**          | **CyberSecEval（生成不安全代码、网络攻击协助）、SecCodePLT**、漏洞检测基准                                                                                          |
| **代码理解 / 补全**   | DS-1000（数据科学）、ClassEval、RepoQA、LongCodeArena                                                                                                |

表中两列：类别、基准。方法与陷阱见 [代码与数学评测](1146_LM_Eval_CodeMath.md)（pass@k、污染、测试不充分）。

## 将方法推广到领域模型

代码模型之所以成功，是因为具备：**海量领域数据 + 可自动验证 + 明确价值**。把类似配方迁移到其他领域：

| 要素        | 代码模型的做法                              | 领域推广                                                                                                   |
| --------- | ------------------------------------ | ------------------------------------------------------------------------------------------------------ |
| **数据**    | 开放仓库 + 严格清洗 + 许可证                    | **领域语料**（医学文献、法规、财报、化学 / 材料文献）+ 授权 + 去重 + 去污染，见 [数据混合与领域适配](0965_LM_FT_DomainAdaptation.md)            |
| **继续预训练** | 在通用基座上继续（Code Llama / Qwen2.5-Coder） | **持续预训练（CPT）+ 回放通用数据**防遗忘，见 [持续预训练](0963_LM_FT_ContinualPretrain.md)、[灾难性遗忘](0964_LM_FT_Forgetting.md) |
| **指令数据**  | OSS-Instruct / Evol-Instruct         | 专家 + 合成指令；领域任务格式，见 [微调数据构造](0961_LM_FT_DataConstruction.md)                                            |
| **可验证奖励** | 单元测试 / 执行                            | 数学：答案匹配 / 证明器；化学：反应预测对照；SQL：执行结果；金融：财报字段对账；医疗：难（需专家 / 临床证据）                                            |
| **评测**    | HumanEval / SWE-bench                | 自建领域评测集 + 专家评审，见 [评测集构建](1149_LM_Eval_DatasetConstruction.md)                                          |
| **工具与环境** | 沙箱、终端、编译器                            | 领域工具（数据库、实验仪器、检索、计算器）+ Agent                                                                           |

表中三列：要素、代码模型的做法、领域推广。

### 典型领域模型

| 领域                      | 代表                                                                                                                                     |
| ----------------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| **数学**                  | Qwen2.5-Math、DeepSeekMath、Llemma、InternLM-Math、**DeepSeek-Prover**，见 [数学证明与形式化](1182_LM_Frontier_FormalMath.md)                        |
| **科学**                  | SciGLM、**Intern-S1、NatureLM、Galactica（早期）**、各类蛋白 / 化学语言模型，见 [AI for Science](1181_LM_Frontier_AIForScience.md)                         |
| **医疗 / 生物**             | Med-PaLM 2、Med-Gemini、HuatuoGPT-o1、BioMistral、Meditron、**MedGemma**，见 [生物医药大模型](1189_LM_Frontier_Biomedical.md)                        |
| **金融 / 法律**             | BloombergGPT、FinGPT、Fin-R1、**Hunyuan-T1 金融**、LawGPT / 通义法睿 / **SaulLM**、**Harvey（商业）**，见 [大模型在金融与法律](1190_LM_Frontier_FinanceLegal.md) |
| **时序 / 表格**             | Chronos、TimesFM、TabPFN，见 [时序基础模型](1188_LM_Frontier_TimeSeries.md)                                                                      |
| **网络安全**                | Foundation-Sec-8B（Cisco）、SecGPT、AutoSec；**漏洞发现 Agent（Google Big Sleep、DARPA AIxCC 参赛系统）**                                              |
| **芯片 / EDA / 硬件**       | RTL 代码生成（VerilogEval、RTLCoder、ChipNeMo：NVIDIA 的 EDA 领域适配）                                                                              |
| **GUI / 办公 / Agent 专用** | UI-TARS 等，见 [GUI 与屏幕理解](1124_LM_VLM_GUIUnderstanding.md)                                                                               |

表中两列：领域、代表。

### 领域适配的经验

1.  **通用基座 + 领域继续预训练 + SFT + 偏好 / RL** 通常优于从零训练（BloombergGPT 的教训：从零训练
    50B 的金融模型被后续通用模型超越）；
2.  **混入通用数据防遗忘**，并保留通用能力评测；
3.  **数据质量 \> 数量**；**专家审核**与合成数据抽检；
4.  优先使用 **RAG + 工具** 处理时效性与长尾知识，见 [RAG
    与微调的取舍](1084_LM_RAG_VsFineTuning.md)；
5.  **有可验证奖励的领域**优先尝试 RLVR；无则用专家偏好 / 评分标准 + 奖励模型；
6.  **安全与合规**：医疗 / 法律 / 金融对错误零容忍，见
    [教育与医疗等行业应用](1109_LM_App_VerticalDomains.md)。

## 风险与争议

| 风险                               | 说明 / 对策                                                       |
| -------------------------------- | ------------------------------------------------------------- |
| **不安全代码**                        | 模型生成含漏洞（SQL 注入、硬编码密钥、不安全默认）代码；研究显示使用 AI 辅助的开发者可能写出更不安全的代码且更自信 |
| **幻觉 API / 依赖投毒（Slopsquatting）** | 编造包名被攻击者注册恶意包                                                 |
| **许可证与版权**                       | 训练数据含 copyleft / 受限代码；输出可能近似复现；Doe v. GitHub 诉讼               |
| **数据污染 / 评测过拟合**                 | HumanEval 等泄漏；SWE-bench 数据与解法在网络公开                            |
| **奖励黑客（代码 RL）**                  | 修改测试、硬编码答案、读取标准解、利用环境漏洞                                       |
| **滥用（恶意软件 / 漏洞利用）**              | 网络攻击协助                                                        |
| **自主编码 Agent 的权限风险**             | 误删、泄密、供应链                                                     |

表中两列：风险、说明 / 对策。

## 实践建议

1.  **补全场景**：小而快的代码模型（Qwen2.5-Coder-1.5B–7B、Codestral、StarCoder2）+ FIM +
    仓库上下文检索；
2.  **Agent 场景**：强推理 + 工具调用模型（Claude / GPT / Qwen3-Coder / Kimi K2 /
    GLM-4.5 / DeepSeek-V3.x）；
3.  **私有化**：Qwen3-Coder / DeepSeek-Coder / Devstral 部署 vLLM，见
    [vLLM](1015_LM_Infer_vLLM.md)、[私有化部署方案](1050_LM_Deploy_OnPremise.md)；
4.  **领域微调**：企业内部代码库风格 / 内部框架 SFT（LoRA）+ RAG，注意**代码与密钥保密**，见
    [隐私与数据泄露](1165_LM_Safety_Privacy.md)；
5.  **评测**：用**自己的代码库与任务**建评测集（修复历史 bug、补测试、重构），见
    [评测集构建](1149_LM_Eval_DatasetConstruction.md)；
6.  以**测试 + CI + 代码评审**兜底。

## Reference

  - [Evaluating Large Language Models Trained on Code
    (Codex)](https://arxiv.org/abs/2107.03374)
  - [StarCoder 2 and The Stack v2](https://arxiv.org/abs/2402.19173)
  - [Code Llama](https://arxiv.org/abs/2308.12950) /
    [DeepSeek-Coder-V2](https://arxiv.org/abs/2406.11931)
  - [Qwen2.5-Coder Technical Report](https://arxiv.org/abs/2409.12186) /
    [Qwen3-Coder](https://qwenlm.github.io/blog/qwen3-coder/)
  - [Magicoder: OSS-Instruct](https://arxiv.org/abs/2312.02120)
  - [SWE-bench](https://arxiv.org/abs/2310.06770) /
    [SWE-RL](https://arxiv.org/abs/2502.18449)
  - [OpenCoder](https://arxiv.org/abs/2411.04905)
  - [BloombergGPT](https://arxiv.org/abs/2303.17564)
