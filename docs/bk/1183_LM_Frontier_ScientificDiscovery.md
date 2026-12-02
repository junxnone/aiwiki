-----

| Title     | LM Frontier ScientificDiscovery                        |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-02T13:01:55Z`                                 |
| Updated @ | `2026-12-02T13:01:55Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1183) |

-----

# 科学发现与实验

**科学发现的闭环**：提出问题 → 文献调研 → 假设生成 → 实验设计 → 执行 → 数据分析 → 结论与迭代。大模型 + Agent +
自动化实验正在尝试**覆盖整条链路**，催生"**AI 科学家（AI
Scientist）**"与"**自驱动实验室（Self-driving Lab）**"。属于 [LM
RoadMap](0858_LM_RoadMap.md)，领域总览见 [AI for
Science](1181_LM_Frontier_AIForScience.md)。

## 科研闭环与 AI 介入点

``` mermaid
flowchart LR
    A["问题与文献调研"] --> B["假设生成与筛选"] --> C["实验设计与规划"] --> D["实验执行（人 / 机器人 / 仿真）"] --> E["数据分析与解释"] --> F["结论、论文与同行评审"] --> A
    E --> B
```

图中：科研是迭代闭环；AI 可介入每个环节，目前最成熟的是文献、数据分析与仿真，最难的是真实实验执行与新颖性判断。

## 各环节的 AI 能力

### 1\. 文献调研与知识整合

  - **深度检索与综述**：OpenAI / Gemini **Deep
    Research**、**PaperQA2（超人类水平的科学问答与综述，带引用）**、Elicit、Consensus、SciSpace、**Semantic
    Scholar API / Asta（AI2）**、FutureHouse **Crow / Falcon**；
  - **知识图谱构建**：从论文抽取实体 / 关系（药物—靶点—疾病），见
    [大模型与知识图谱](1191_LM_Frontier_KnowledgeGraph.md)；
  - **跨学科联想**：Literature-Based Discovery（从不同文献的间接关联提出假设，如 Swanson
    的"雷诺病—鱼油"）；
  - 风险：**虚假引用 / 误读论文**，必须核验，见
    [幻觉检测与缓解](1162_LM_Safety_Hallucination.md)。

### 2\. 假设生成与评估

  - **Google AI co-scientist**（基于 Gemini 2.0 的多智能体系统：**生成、反思、排名（Elo
    锦标赛）、演化、邻近、元评审**）：在**急性髓系白血病药物重定位**（体外验证抑制癌细胞）、**肝纤维化新靶点**、\*\*细菌基因转移机制（cf-PICI）\*\*上提出了被实验验证
    / 与未发表结果吻合的假设；
  - **LLM 生成研究想法**：研究表明在盲评中 LLM 想法被评为**更新颖**但**可行性较低、多样性不足**（Si et al.,
    2024 "Can LLMs Generate Novel Research
    Ideas?"），**执行后**结果往往不如人类想法（后续"Execution
    gap"研究）；
  - **自动评估想法**：LLM 评审 / 新颖性检索（对照文献库）、**Elo 锦标赛式排序**；
  - 关键：假设必须**可证伪、可验证**，并与已有文献对照避免"重新发明"。

### 3\. 实验设计与规划

  - **贝叶斯优化 / 主动学习**：高效探索实验空间（材料配方、反应条件、培养基），**批量实验设计**；
  - **LLM 生成实验协议**：Coscientist（GPT-4 规划并控制化学实验：Suzuki / Sonogashira
    反应优化）、ChemCrow（18 个化学工具）、**Biomni（生物医学 Agent）、BioAgents**；
  - **协议语言与云实验室**：Opentrons、Emerald Cloud Lab、Strateos；LLM →
    协议代码（PyLabRobot）；
  - **安全检查**：对危险化学 / 生物步骤审查，见下文"安全"。

### 4\. 实验执行与自驱动实验室

| 系统                                                     | 领域        | 说明                                                                    |
| ------------------------------------------------------ | --------- | --------------------------------------------------------------------- |
| **A-Lab（伯克利 / LBNL）**                                  | 无机材料合成    | AI 预测 + 机器人合成 + XRD 自动分析 + 主动学习，17 天合成 41 种新化合物（后续对"新颖性 / 物相鉴定"有学术争议） |
| **Coscientist / ChemCrow**                             | 有机化学      | LLM 控制液体处理 / 仪器                                                       |
| **Chemputer / Chemify**                                | 化学合成      | 化学汇编语言（XDL）驱动合成                                                       |
| **Lila Sciences / Periodic Labs / FutureHouse（Robin）** | 材料 / 生命科学 | "科学超级智能 + 自主实验室"；Robin：多智能体提出并验证**干性 AMD 候选药（ripasudil）**             |
| **Emerald Cloud Lab / Strateos**                       | 生物化学      | 远程云端实验                                                                |
| **MIT / Acceleration Consortium 自驱动平台**                | 光伏、催化     | 闭环优化                                                                  |

自驱动实验室的核心是**把 AI 决策与机器人执行、在线表征（光谱、色谱、XRD）紧密耦合**，每轮实验数据即时回流，缩短迭代周期从周到小时。

### 5\. 数据分析与解释

  - Agent 写 / 运行分析代码（统计检验、拟合、可视化），**Data-Analysis Agent（Data
    Interpreter、DS-Agent、DSGym）**，见 [数据分析与
    Text2SQL](1106_LM_App_Text2SQL.md)、[代码解释器与沙箱](1092_LM_Agent_CodeSandbox.md)；
  - **科学数据**：谱图 / 显微图像解释（VLM）、组学数据（scGPT）、时序，见
    [时序基础模型](1188_LM_Frontier_TimeSeries.md)；
  - **符号回归 / 方程发现**：**PySR、AI Feynman、SINDy、LLM-SR /
    LaSR**：从数据发现解析公式（物理定律）；
  - **因果发现与统计严谨性**：避免 p-hacking；让 AI 记录分析分支（"花园小径"风险）。

### 6\. 论文与评审

  - **AI Scientist（Sakana，v1 / v2）**：自动生成想法 → 写代码 → 跑实验 → 写论文 → 自动评审；v2
    生成的一篇论文通过 ICLR 2025 workshop 评审（但属于接收率较高的研讨会，且论文被作者撤回；质量与新颖性有限）；
  - **Agent Laboratory、AI-Researcher、DeepScientist、Kosmos（FutureHouse：运行
    12 小时 Agent 完成数据驱动发现，报告约 79% 陈述被复核者认可）、AlphaEvolve（算法发现）**；
  - **AI 审稿**：辅助检查，但存在**偏差与保密问题**，多数会议限制使用；
  - **学术诚信**：AI 生成论文的披露、署名（AI 不能作为作者）、数据 / 图表造假风险。

## 代表成果

  - **算法 / 数学发现**：**AlphaEvolve** 改进 4×4 复数矩阵乘法（48 次标量乘）、数据中心调度（回收约 0.7%
    算力）、芯片电路与 kernel 优化（FlashAttention 加速 32.5%）；**FunSearch** 发现 cap
    set 新下界，见 [数学证明与形式化](1182_LM_Frontier_FormalMath.md)；
  - **药物重定位与靶点**：AI co-scientist 的 AML / 纤维化结果；**Insilico Medicine 的 AI
    靶点 + 分子设计进入 II 期临床**；
  - **抗生素发现**：**MIT 的
    halicin、abaucin、深度学习发现的新结构类抗生素（2023–2025）**、生成模型设计新抗菌分子；
  - **材料**：GNoME + A-Lab、新型固态电解质候选、**MatterGen 合成验证**；
  - **蛋白设计**：RFdiffusion 设计的结合剂、酶与抗毒素；AI 设计的抗体（Chai-2、Nabla JAM）；
  - **物理**：核聚变等离子体控制（DeepMind × TCV）、粒子物理数据分析；
  - 注意：多数成果属于"**AI 加速特定环节 + 人类专家主导闭环**"，而非"AI 独立科学家"。

## 挑战与批评

| 挑战              | 说明                                                                                                        |
| --------------- | --------------------------------------------------------------------------------------------------------- |
| **新颖性与创造力**     | LLM 想法常"看似新颖实则组合已知"；缺少真正的概念突破；新颖性判断依赖文献覆盖                                                                 |
| **可验证性与执行差距**   | 好想法 ≠ 好结果；实验执行常是瓶颈；执行后想法质量下降                                                                              |
| **物理世界的可靠性**    | 机器人 / 仪器的误差、批次差异、可重复性；自动化 ≠ 可靠                                                                            |
| **独立验证与复现**     | A-Lab 与 GNoME 的新颖性 / 物相鉴定受到质疑；**需要专家复核**                                                                  |
| **数据质量与负结果**    | 文献偏向正结果；缺少失败实验数据 → AI 学到偏差                                                                                |
| **幻觉与错误累积**     | 多步 Agent 链中错误传播，见 [Agent 架构与规划](1087_LM_Agent_Architecture.md)                                            |
| **评测困难**        | 如何度量"科学发现"？基准（PaperBench、MLE-bench、SciCode、LAB-Bench、**AstaBench、ScienceAgentBench、DiscoveryWorld**）仍处于早期 |
| **同行评审与学术生态冲击** | 低质量 AI 生成论文泛滥；评审负担；署名与责任                                                                                  |
| **可解释性与科学理解**   | 预测模型不等于理解机制；"黑盒预测"对科学解释价值有限，见 [可解释性与可追溯](1161_LM_Safety_Interpretability.md)                              |

表中两列：挑战、说明。

## 安全、伦理与治理

  - **双重用途风险（生物 / 化学）**：LLM / Agent
    辅助设计毒素、病原体增强、化学武器合成路径——前沿实验室为此设置**CBRN
    评估与阈值**（Anthropic ASL-3、OpenAI Preparedness "High" 生物能力），**对生物 /
    化学实验 Agent 应有访问控制、危险试剂 / 序列筛查、实验审批与人工监督**，见
    [安全评测基准](1159_LM_Safety_Benchmarks.md)（WMDP、LAB-Bench）、[Agent
    安全](1095_LM_Agent_Security.md)；
  - **DNA 合成筛查、自愿承诺（负责任 AI × 生物设计社区声明）**；
  - **责任与问责**：实验事故、错误结论的责任归属；
  - **研究诚信**：披露 AI 使用、数据可追溯、防止捏造；
  - **公平与可及性**：计算与自动化实验室资源集中在少数机构；
  - **法规**：见 [合规与监管概览](1160_LM_Safety_Regulation.md)；
  - **知识产权与发现归属**。

## 实践建议（构建科研 Agent / 辅助系统）

1.  **从"人在回路"的辅助开始**：文献综述、数据分析、实验记录整理，而不是全自动；
2.  **强接地**：检索可信文献 / 数据库，**强制引用与核验**；
3.  **把验证器写进流程**：代码执行、统计检验、与文献对照、仿真验证、专家评审；
4.  **完整记录与可复现**：提示、版本、数据、代码、随机种子、实验日志（电子实验记录 ELN）；
5.  **预算与权限**：限制 Agent 的实验资源、危险操作需审批；
6.  **评测**：在自有领域任务上做回放评测，见
    [评测集构建](1149_LM_Eval_DatasetConstruction.md)、[Agent
    评测](1094_LM_Agent_Evaluation.md)；
7.  **跨学科团队**：领域专家定义问题、验证结果，工程师构建系统；
8.  **预注册与负结果记录**，减少偏差。

## Reference

  - [Towards an AI co-scientist](https://arxiv.org/abs/2502.18864)
  - [The AI Scientist: Towards Fully Automated Open-Ended Scientific
    Discovery](https://arxiv.org/abs/2408.06292)
  - [Can LLMs Generate Novel Research Ideas? A Large-Scale Human
    Study](https://arxiv.org/abs/2409.04109)
  - [Autonomous chemical research with large language models
    (Coscientist)](https://www.nature.com/articles/s41586-023-06792-0)
  - [An autonomous laboratory for the accelerated synthesis of novel
    materials
    (A-Lab)](https://www.nature.com/articles/s41586-023-06734-w)
  - [AlphaEvolve](https://arxiv.org/abs/2506.13131)
  - [PaperQA2: Language agents achieve superhuman synthesis of
    scientific knowledge](https://arxiv.org/abs/2409.13740)
  - [Kosmos: An AI Scientist for Autonomous
    Discovery](https://arxiv.org/abs/2511.02824)
