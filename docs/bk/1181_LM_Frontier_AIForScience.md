-----

| Title     | LM Frontier AIForScience                               |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-02T13:01:49Z`                                 |
| Updated @ | `2026-12-02T13:01:49Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1181) |

-----

# AI for Science

**AI for Science（AI4S）**用机器学习与大模型加速科学研究：预测、模拟、设计、发现。AlphaFold 获 2024
诺贝尔化学奖是标志性事件。大模型进一步带来**科学文献理解、假设生成、实验规划、代码与数据分析**。属于 [LM
RoadMap](0858_LM_RoadMap.md)，相关见
[数学证明与形式化](1182_LM_Frontier_FormalMath.md)、[科学发现与实验](1183_LM_Frontier_ScientificDiscovery.md)、[生物医药大模型](1189_LM_Frontier_Biomedical.md)。

## 地图：AI 在科学中的角色

``` mermaid
flowchart TD
    A["AI for Science"] --> B["预测与代理模型：快速近似昂贵的模拟 / 实验（蛋白结构、天气、材料性质）"]
    A --> C["生成与设计：生成新分子 / 蛋白 / 材料 / 电路"]
    A --> D["科学知识：文献 / 数据理解、检索、问答、综述"]
    A --> E["自动化实验与自主科学家：假设 → 实验 → 分析闭环"]
    A --> F["数学与形式推理：定理证明、猜想发现"]
    A --> G["算法与代码：科学计算代码、AlphaEvolve 式算法发现"]
```

图中：AI 既是"更快的计算器"，也是"设计工具"和"研究助手"，并开始承担闭环科研的部分环节。

## 主要领域与代表成果

### 生命科学与化学

| 方向            | 代表                                                                                                                                          | 说明                                          |
| ------------- | ------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------- |
| **蛋白结构预测**    | **AlphaFold 2 / 3（DeepMind，AF3 含蛋白—核酸—配体—离子复合物）**、**RoseTTAFold / RoseTTAFold All-Atom**、**ESMFold（语言模型，无 MSA）**、Boltz-1/2、Chai-1、OpenFold3 | 结构预测接近实验精度；AlphaFold DB 含 2 亿+ 结构           |
| **蛋白语言模型与设计** | **ESM-2 / ESM-3 / ESM C（EvolutionaryScale）**、ProtTrans、**RFdiffusion / ProteinMPNN（Baker 组，2024 诺奖）**、Chroma、EvoDiff、ProGen                 | 从零设计蛋白、酶、结合剂；序列—结构—功能多模态                    |
| **药物发现**      | 分子生成与性质预测（扩散 / 图模型）、**虚拟筛选**、ADMET、对接与自由能预测、逆合成（AiZynthFinder、ASKCOS）、**AlphaFold 3 + 共折叠**；AI 设计药物进入临床（Insilico 的 rentosertib 等）           | 见 [生物医药大模型](1189_LM_Frontier_Biomedical.md) |
| **基因组 / 单细胞** | **Evo / Evo 2（基因组语言模型，DNA）**、Nucleotide Transformer、Enformer / AlphaGenome（调控序列→表达）、scGPT / Geneformer（单细胞基础模型）、AlphaMissense（变异致病性）        | DNA / RNA 作"语言"                             |
| **化学**        | 分子性质 GNN、**机器学习势能（MLIP：MACE、NequIP、**MatterSim**）**、反应预测、LLM 化学助手（ChemCrow、Coscientist）                                                     | 加速量子化学模拟                                    |

表中三列：方向、代表、说明。

### 物理、材料与地球科学

| 方向                  | 代表                                                                                                                                         | 说明                                                                      |
| ------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ | ----------------------------------------------------------------------- |
| **材料发现**            | **GNoME（DeepMind，发现 220 万新晶体结构，约 38 万稳定）**、**MatterGen / MatterSim（微软）**、CGCNN / M3GNet / CHGNet、材料性质 LLM（MatBERT / LLaMat）、A-Lab（自主合成实验室） | 预测稳定性 → 自主合成验证                                                          |
| **机器学习势能（原子模拟）**    | **通用 MLIP（MACE-MP-0、Orb、SevenNet、UMA / OMol25）**                                                                                           | 以接近 DFT 精度、快数个数量级的速度做分子动力学                                              |
| **天气与气候**           | **GraphCast（DeepMind）、Pangu-Weather（华为）、FourCastNet（NVIDIA）、GenCast（概率集合预报）、Aurora（微软）、FuXi、WeatherNext**                                  | 中期预报精度超越 ECMWF IFS，且快 1000×+；见 [时序基础模型](1188_LM_Frontier_TimeSeries.md) |
| **偏微分方程 / 科学计算**    | **神经算子（Fourier Neural Operator、DeepONet）**、PINN（物理信息神经网络）、**Poseidon / Universal Physics Transformers**（PDE 基础模型）、可微物理                     | 替代昂贵数值求解器，提速 $10^3$–$10^5$                                              |
| **天文 / 粒子物理 / 核聚变** | 引力透镜 / 天体分类、对撞机事件分类、**托卡马克等离子体强化学习控制（DeepMind + EPFL）**                                                                                    | 数据密集场景                                                                  |
| **地球观测与遥感**         | **Prithvi（NASA / IBM）、SatMAE、Clay、AlphaEarth** 遥感基础模型                                                                                      | 土地覆盖、灾害、气候                                                              |

表中三列：方向、代表、说明。

### 数学与算法

  - **AlphaProof / AlphaGeometry 2** 在 IMO 2024 达银牌水平；2025 年 Gemini Deep
    Think / OpenAI 实验模型达 **IMO 金牌水平**（自然语言证明），见
    [数学证明与形式化](1182_LM_Frontier_FormalMath.md)；
  - **AlphaTensor（矩阵乘法新算法）**、**FunSearch（LLM + 进化搜索发现新数学构造，如 cap
    set）**、**AlphaEvolve（Gemini 驱动的进化式编码 Agent，改进 4×4
    复数矩阵乘法、数据中心调度、芯片 / kernel 优化）**；
  - 数学猜想辅助发现（纽结理论、表示论；DeepMind × 数学家），见
    [科学发现与实验](1183_LM_Frontier_ScientificDiscovery.md)。

## 大模型作为"科研助手"

| 能力            | 例子                                                                                                                   | 注意                                                                                                  |
| ------------- | -------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- |
| **文献检索与综述**   | Elicit、Consensus、**Semantic Scholar**、SciSpace、Perplexity 学术、OpenAI / Gemini **Deep Research**、PaperQA2（RAG 超人类水平综述） | 必须核验引用，防**虚假引用**，见 [幻觉检测与缓解](1162_LM_Safety_Hallucination.md)、[智能搜索与问答](1104_LM_App_SmartSearch.md) |
| **科学问答与推理**   | 在 GPQA、HLE、SciBench 等基准上快速进步；推理模型在博士级问答上超过人类专家平均                                                                     | 见 [推理模型 o1 与 R1](1178_LM_Frontier_ReasoningModels.md)                                               |
| **假设生成**      | Google **AI co-scientist（多智能体：生成—辩论—排名—演化）**，提出的药物重定位 / 抗菌机制假设被实验室验证                                                 | 需要专家评审与实验验证                                                                                         |
| **数据分析与代码**   | 数据清洗、统计分析、绘图、仿真代码生成与调试                                                                                               | 见 [数据分析与 Text2SQL](1106_LM_App_Text2SQL.md)、[代码助手](1100_LM_App_CodeAssistant.md)                    |
| **科学写作与审稿辅助** | 写作润色、基金申请、同行评审辅助                                                                                                     | 学术诚信与披露、保密                                                                                          |
| **实验协议与规划**   | 生成实验步骤、仪器控制代码                                                                                                        | 安全风险（尤其化学 / 生物）                                                                                     |

表中三列：能力、例子、注意。

## 自主科学与自动化实验室

  - **闭环（Self-driving Lab）**：AI 提出假设 / 实验 → 机器人执行 → 数据回流 → 贝叶斯优化 /
    主动学习决定下一步（**A-Lab（材料合成）、Coscientist / ChemCrow（LLM
    控制化学实验）、Emerald Cloud Lab、Lila Sciences /
    FutureHouse（Robin 发现干性 AMD 候选药）**）；
  - **AI Scientist（Sakana）、Agent Laboratory、AI-Researcher、Kosmos /
    Robin（FutureHouse）**：端到端生成想法 → 写代码跑实验 → 写论文；目前质量不稳定，需严格验证，见
    [科学发现与实验](1183_LM_Frontier_ScientificDiscovery.md)；
  - 挑战：**物理世界的可靠性、实验复现、归因与责任**、安全（生物 / 化学危险实验）。

## 科学基础模型的共性方法

  - **把科学数据当"语言 / 图 / 场"**：序列（蛋白 / DNA）、图（分子 / 晶体）、网格 / 场（天气 /
    PDE）、点云、时间序列；
  - **等变性与物理先验**：SE(3) / E(3) 等变网络（Equiformer、MACE）、对称性、守恒律嵌入；
  - **预训练 + 微调**：在大规模无标注科学数据上自监督预训练（掩码 / 去噪 / 扩散），在小样本任务上微调；
  - **扩散 / 流匹配生成**：分子 / 蛋白 /
    晶体生成（RFdiffusion、DiffDock、MatterGen、AlphaFold 3
    的扩散头）；
  - **多模态**：文本 + 序列 + 结构 + 图像（如
    **ESM3、BioMedGPT、Galactica（早期，因幻觉受争议）、SciGLM、Intern-S1、NatureLM**）；
  - **不确定性量化与可信性**：科学应用需要校准的置信度（集成、贝叶斯、保形预测）；
  - **可解释性**：识别模型利用的物理 / 生物机制，见
    [可解释性与可追溯](1161_LM_Safety_Interpretability.md)。

## 评估与基准

| 类别               | 基准                                                                                                 |
| ---------------- | -------------------------------------------------------------------------------------------------- |
| **科学知识与推理（LLM）** | GPQA、HLE、**SciBench、SciQ、MMLU-Pro 学科**、ChemBench、**LAB-Bench（生物实验任务）**、MedQA / PubMedQA            |
| **科研能力**         | **SciCode（科学计算编程）**、**CORE-Bench（可复现性）、PaperBench（复现 ML 论文）、MLE-bench、SciReplicate**、**AstaBench** |
| **蛋白 / 药物**      | CASP（结构预测竞赛）、**CAMEO**、**ProteinGym（变异效应预测）**、**TDC（治疗数据共享）、PoseBusters（对接物理合理性）**                 |
| **材料 / 化学**      | **Matbench / Matbench Discovery**、OC20 / OMat24 / OMol25、**MoleculeNet**                           |
| **天气**           | **WeatherBench 2**                                                                                 |
| **PDE**          | **PDEBench**、The Well                                                                              |

表中两列：类别、基准。注意：**基准得分 ≠ 科学发现能力**；"预测准"与"能指导真实实验"之间有差距；需要前瞻性实验验证。

## 局限与风险

| 问题                 | 说明 / 对策                                            |
| ------------------ | -------------------------------------------------- |
| **数据偏差与分布外泛化**     | 训练于已知化学空间 / 已有晶体，对真正新颖结构预测不可靠 → 不确定性估计、主动学习、实验闭环验证 |
| **可复现性与"预测—验证"差距** | 许多"发现"需实验验证；GNoME 稳定性声明曾受材料学家质疑（新颖性与实用性）           |
| **幻觉与虚假引用**        | 文献类助手编造文献 / 数据                                     |
| **双重用途与生物 / 化学安全** | 蛋白 / 毒素 / 病原体设计、化学武器合成路径                           |
| **学术诚信与署名**        | AI 生成论文 / 审稿；数据造假风险                                |
| **开放性与可访问性**       | 部分模型闭源（AF3 受限许可）；算力门槛                              |
| **能源与碳**           | 大规模训练 / 模拟耗能                                       |

表中两列：问题、说明 / 对策。

## 实践建议

1.  **明确科学问题与评价标准**，AI 作为工具而非答案；
2.  **优先使用成熟开源基础模型**（ESM、AlphaFold 开源复现、MACE、Evo）+ 小数据微调；
3.  对 LLM 科研助手：**RAG 接地到可信文献库 + 强制引用核验**，见 [RAG
    评估](1076_LM_RAG_Evaluation.md)；
4.  **闭环验证**：预测 → 实验 → 回流；记录不确定性；
5.  **多学科协作**：领域专家参与问题定义、数据与评估；
6.  **安全治理**：涉及生物 / 化学 / 核等敏感领域的访问控制与审查；
7.  成果披露 AI 参与方式，遵守所在领域的诚信规范；
8.  关注**数据与流程可复现**（代码、权重、数据版本）。

## Reference

  - [Highly accurate protein structure prediction with
    AlphaFold](https://www.nature.com/articles/s41586-021-03819-2) /
    [AlphaFold 3](https://www.nature.com/articles/s41586-024-07487-w)
  - [Scaling deep learning for materials discovery
    (GNoME)](https://www.nature.com/articles/s41586-023-06735-9)
  - [Learning skillful medium-range global weather forecasting
    (GraphCast)](https://www.science.org/doi/10.1126/science.adi2336)
  - [Simulating 500 million years of evolution with a language model
    (ESM3)](https://www.science.org/doi/10.1126/science.ads0018)
  - [Towards an AI co-scientist](https://arxiv.org/abs/2502.18864)
  - [AlphaEvolve](https://arxiv.org/abs/2506.13131) /
    [FunSearch](https://www.nature.com/articles/s41586-023-06924-6)
  - [The AI Scientist](https://arxiv.org/abs/2408.06292)
  - [A Survey of AI for Science / Scientific
    LLMs](https://arxiv.org/abs/2406.10833)
