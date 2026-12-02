-----

| Title     | LM Frontier Biomedical                                 |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-02T13:09:59Z`                                 |
| Updated @ | `2026-12-02T13:09:59Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1189) |

-----

# 生物医药大模型

大模型在生命科学与医疗中的应用分为两大类：**临床与医疗语言模型**（病历、问诊、医学问答、文献）与**生物分子基础模型**（蛋白、DNA /
RNA、小分子、单细胞）。AlphaFold 带来结构生物学革命，ESM / Evo 把序列当"语言"，**医疗 LLM**（Med-PaLM
2、Med-Gemini、MedGemma）在医学考试上达到专家水平。属于 [LM
RoadMap](0858_LM_RoadMap.md)，总览见 [AI for
Science](1181_LM_Frontier_AIForScience.md)，行业应用见
[教育与医疗等行业应用](1109_LM_App_VerticalDomains.md)。

## 两大板块

``` mermaid
flowchart TD
    A["生物医药大模型"] --> B["临床与医疗语言 / 多模态模型"]
    A --> C["生物分子与细胞基础模型"]
    B --> B1["医学问答 / 临床推理 / 病历与报告 / 医患沟通 / 文献"]
    B --> B2["医学影像与多模态：放射、病理、皮肤、眼科"]
    C --> C1["蛋白：结构预测（AlphaFold）、语言模型（ESM）、设计（RFdiffusion）"]
    C --> C2["基因组：DNA 语言模型（Evo / Nucleotide Transformer）、调控预测"]
    C --> C3["小分子 / 药物：生成、性质、对接、逆合成"]
    C --> C4["单细胞 / 组学：scGPT、Geneformer、虚拟细胞"]
```

图中：医疗侧面向临床与人，分子侧面向生物化学数据；二者通过"从靶点到药物到临床"的链路连接。

## 一、临床与医疗语言模型

### 代表模型与进展

| 模型                                                                                                                | 说明                                                                                                         |
| ----------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| **Med-PaLM / Med-PaLM 2（Google）**                                                                                 | 首个在 \*\*MedQA（美国执业医师考试 USMLE）\*\*上达及格线（Med-PaLM 67%）→ **Med-PaLM 2 达 86.5%（专家水平）**；提出 MultiMedQA 与人类多维评审框架 |
| **Med-Gemini / MedGemma（Google）**                                                                                 | Gemini 基座 + 医学适配，多模态（影像、基因组、EHR）；**MedGemma 4B / 27B 开源**（文本 + 医学图像）；MedQA 91%+                            |
| **GPT-4 / o1 / GPT-5 / Claude / Gemini 通用强模型**                                                                    | 在医学考试上超过多数专用模型（"通用 vs 专用"的争论：BloombergGPT 式教训同样适用）；**推理模型**在复杂病例（NEJM CPC）上超越医生组                           |
| **AMIE（Google）**                                                                                                  | 诊断对话 Agent；在\*\*模拟问诊（OSCE）\*\*中诊断准确度与同理心的评分超过全科医生（自博弈训练 + 多模态版本）                                           |
| **HuatuoGPT / HuatuoGPT-o1、BianQue、DISC-MedLLM、ClinicalGPT、PULSE、Baichuan-M1/M2、MedFound、灵医**                     | 中文医疗模型，医患对话 + 推理强化（HuatuoGPT-o1 使用医学可验证推理 + RL）                                                            |
| **BioMistral、Meditron（EPFL，LLaMA 系医学）、PMC-LLaMA、BioGPT、PubMedBERT / BioBERT / ClinicalBERT / GatorTron、Me-LLaMA** | 开源医学 / 生物医学语言模型                                                                                            |
| **OpenAI HealthBench / GPT-5 健康场景**                                                                               | 面向真实对话的医疗评估，强调安全与沟通                                                                                        |

表中两列：模型、说明。

### 医疗任务

| 任务                       | 说明                                                         | 要求                                                          |
| ------------------------ | ---------------------------------------------------------- | ----------------------------------------------------------- |
| **医学问答 / 考试**            | USMLE、MedQA、PubMedQA、MedMCQA、中文执业医师                        | 知识 + 推理                                                     |
| **临床决策支持（CDS）**          | 鉴别诊断、检查建议、治疗方案、药物相互作用、剂量                                   | **极高安全**，必须有医生复核与证据引用                                       |
| **病历文书（Ambient Scribe）** | 门诊对话自动生成 SOAP 病历、出院小结、转诊信                                  | 已规模落地（Nuance DAX / Abridge / Epic AI 等），**节省医生文书时间**，需准确与隐私 |
| **医学影像报告**               | 放射报告生成与判读辅助（CheXagent、Med-Flamingo、LLaVA-Med、RadFM、MAIRA）  | 多模态，见 [多模态评测](1125_LM_VLM_Benchmarks.md)                    |
| **病理 / 皮肤 / 眼科**         | 病理基础模型（**UNI、CONCH、Virchow、Prov-GigaPath**）、皮肤（DermGPT）、眼底 | 影像基础模型 + 多模态                                                |
| **患者沟通 / 健康教育 / 分诊**     | 症状自查、预问诊、用药指导、心理支持                                         | 需防止误导，设置转诊边界                                                |
| **临床试验**                 | 受试者匹配、方案生成、文献筛选（TrialGPT）                                  | 需要结构化与可追溯                                                   |
| **医学编码与医保**              | ICD / CPT 编码、病案首页、医保审核                                     | 规则 + 模型                                                     |
| **文献与知识**                | 循证医学检索与综述（OpenEvidence、UpToDate AI）、指南问答                   | **RAG + 引用**，见 [LM RAG](0461_LM_RAG.md)                     |

表中三列：任务、说明、要求。

### 评估

  - **考试式基准**：MedQA（USMLE）、MedMCQA、PubMedQA、MMLU 医学子集、中文 CMExam / CMB /
    MedBench；**接近饱和且与真实临床能力存在差距**；
  - **开放式与真实场景**：**HealthBench（OpenAI：5000 个医疗对话 + 医生编写的
    rubric，评估沟通、准确、完整、上下文感知、安全）**、**MedHELM（斯坦福：任务分类体系与真实电子病历任务）**、**MedArena、CRAFT-MD（对话式诊断）**、**AgentClinic（模拟临床环境）**、**NEJM
    CPC / ClinicalBench**；
  - **人评**：医生盲评（准确、安全、同理心、可操作）；
  - **安全评估**：有害建议率、过度自信、拒绝合理度、**幻觉与引用核验**，见
    [幻觉检测与缓解](1162_LM_Safety_Hallucination.md)、[安全评测基准](1159_LM_Safety_Benchmarks.md)；
  - **偏见与公平**：不同人群（性别 / 种族 / 年龄 / 语言）诊断建议差异，见
    [偏见与公平性](1166_LM_Safety_Bias.md)；
  - **前瞻性临床验证**：真实临床环境研究（RCT / 前瞻队列）是最终标准——**基准成绩 ≠ 临床获益**。

## 二、生物分子与细胞基础模型

### 蛋白质

| 方向              | 模型                                                                                                                                                                      | 说明                                                               |
| --------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------- |
| **结构预测**        | **AlphaFold 2 / 3、RoseTTAFold、ESMFold、OpenFold / OpenFold3、Boltz-1 / 2、Chai-1、Protenix（字节）**                                                                            | 接近实验精度；AF3 / Boltz 支持蛋白—核酸—小分子—离子复合物、亲和力预测（Boltz-2）              |
| **蛋白语言模型（PLM）** | **ESM-1b / ESM-2（15B）/ ESM-3（多模态：序列 + 结构 + 功能，98B）/ ESM C、ProtT5、ProGen / ProGen3、xTrimoPGLM、AMPLIFY、Ankh**                                                             | 自监督学习"进化语言"，零样本变异效应预测、结构 / 功能表征                                  |
| **蛋白设计**        | **RFdiffusion / RFdiffusion2 / RFdiffusion All-Atom、ProteinMPNN / LigandMPNN、Chroma、FrameDiff、EvoDiff、BindCraft、AlphaProteo（DeepMind，高亲和力结合剂）、Boltzdesign、La-Proteina** | 从头设计结合剂、酶、纳米颗粒、抗体；已在湿实验验证；**2024 诺贝尔化学奖（Baker、Hassabis、Jumper）** |
| **抗体与免疫**       | **IgLM、AbLang、ImmuneBuilder、Chai-2（零样本抗体设计，约 16% 命中率）、Nabla JAM、BoltzGen**                                                                                              | 抗体发现加速                                                           |
| **功能 / 变异**     | **AlphaMissense（错义变异致病性）、EVE、ESM-1v、ProteinGym 基准**                                                                                                                     | 临床变异解读                                                           |

表中三列：方向、模型、说明。

### 基因组、转录组与单细胞

  - **DNA 语言模型**：**Nucleotide Transformer、DNABERT-2、HyenaDNA（长卷积
    SSM，百万碱基上下文）、Caduceus（双向 Mamba）、Evo / Evo 2（Arc
    Institute，StripedHyena 混合架构，**40B 参数，9.3 万亿碱基预训练，1M
    上下文**，可预测突变影响、生成基因组序列）、GENA-LM、AlphaGenome（调控预测，1Mb
    输入）、Enformer / Borzoi**；**长上下文与亚二次架构在此尤其重要**，见 [Mamba
    与状态空间模型](1169_LM_Frontier_Mamba.md)；
  - **RNA / 转录**：RNA-FM、RiNALMo、**UTR-LM**、mRNA 设计（密码子优化、LinearDesign）；
  - **单细胞基础模型**：**scGPT、Geneformer、scFoundation、UCE（通用细胞嵌入）、Cell2Sentence（把细胞基因表达排序成"句子"喂给
    LLM）、CellFM、State（Arc
    "虚拟细胞"）**——批次校正、细胞类型注释、扰动响应预测；\*\*"虚拟细胞（Virtual
    Cell）"\*\*是前沿目标（Arc Virtual Cell Challenge）；
  - **多组学与空间组学**：整合转录 / 表观 / 蛋白 / 空间；
  - **局限**：多项研究指出**单细胞基础模型在零样本任务上未必优于简单基线**（线性模型 / PCA / scVI），需谨慎评估。

### 小分子与药物发现

  - **分子表示**：SMILES / SELFIES 序列、分子图、3D
    构象；**ChemBERTa、MolFormer、ChemGPT、MolT5、Galactica、GROVER、Uni-Mol、MolE**；
  - **分子生成**：自回归 / 扩散 /
    流匹配（**DiffSBDD、TargetDiff、Pocket2Mol、MolDiff、DiffDock（对接）、SurfGen、MolCRAFT**）、强化学习优化多目标（REINVENT
    4）、LLM 辅助设计；
  - **性质预测**：ADMET、毒性、溶解度、亲和力（Chemprop、AttentiveFP、**Boltz-2
    亲和力预测**、FEP+ 物理方法对照）；
  - **逆合成与合成规划**：AiZynthFinder、ASKCOS、Chemformer、**Synthia**、RetroXpert、LLM
    化学 Agent（**ChemCrow、Coscientist**），见
    [科学发现与实验](1183_LM_Frontier_ScientificDiscovery.md)；
  - **靶点发现**：多组学 + 知识图谱 + 文献挖掘（Insilico PandaOmics、BenevolentAI）；
  - **临床阶段进展**：AI 发现 / 设计的药物已进入临床（**Insilico 的 rentosertib（TNIK
    抑制剂，IPF）II 期积极结果**、Recursion、Isomorphic Labs 合作管线）；**尚无
    AI"从头设计"药物完整获批的里程碑**（多数仍在临床中），**整体成功率尚待证明**——AI
    主要加速早期发现，**临床试验阶段的高失败率**（生物学不确定性、毒性、疗效）仍是瓶颈。

### 评测基准

| 类别                 | 基准                                                                              |
| ------------------ | ------------------------------------------------------------------------------- |
| **蛋白结构 / 设计**      | **CASP / CAMEO、PoseBusters、PLINDER / PINDER、BindingGYM**                        |
| **变异效应 / 适应度**     | **ProteinGym、ClinVar、DMS 集合**                                                   |
| **蛋白理解**           | PEER、TAPE、**ProteinBench / PRING**                                              |
| **基因组**            | **Genomic Benchmarks、NT Benchmark、GUE、BEND**                                    |
| **单细胞**            | OpenProblems、scEval、PertEval-scFM、Perturbation prediction（Norman / Replogle）    |
| **分子**             | **MoleculeNet、TDC（Therapeutics Data Commons）、GuacaMol、MOSES、Polaris**           |
| **生物 LLM 与 Agent** | **LAB-Bench、BixBench、BioProBench、Humanity's Last Exam 生物子集、WMDP-Bio（生物安全知识代理）** |

表中两列：类别、基准。

## 数据与基础设施

  - **公开数据库**：**UniProt / PDB / AlphaFold DB（2 亿+ 预测结构）/ ESM
    Atlas、GenBank / Ensembl / ENCODE / GTEx / TCGA / UK
    Biobank（需申请）、PubChem / ChEMBL / ZINC /
    BindingDB、CELLxGENE（单细胞）、Human Cell Atlas**；
  - **临床数据**：MIMIC-IV / eICU、**EHR（Epic /
    Cerner）**、医学影像库（CheXpert、MIMIC-CXR、TCIA）、PubMed /
    PMC；\*\*数据治理与隐私（HIPAA / GDPR / 个保法）\*\*极为重要，见
    [隐私与数据泄露](1165_LM_Safety_Privacy.md)；
  - **算力与工具**：Hugging Face Bio 模型库、**BioNeMo（NVIDIA）、Isomorphic /
    DeepMind AlphaFold Server（非商用）、Boltz / Chai
    开源、OpenFold3、ColabFold**。

## 局限、风险与监管

| 问题             | 说明 / 对策                                                                                                                                                                                              |
| -------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **幻觉 / 错误建议**  | 医疗场景后果严重：编造诊断 / 剂量 / 引用；**必须 RAG + 引用 + 医生复核 + 拒答边界**，见 [幻觉检测与缓解](1162_LM_Safety_Hallucination.md)                                                                                                   |
| **基准与临床的鸿沟**   | 考试高分 ≠ 临床可用；真实问诊信息不全、多轮、含歧义；前瞻性验证稀缺                                                                                                                                                                  |
| **偏见与公平**      | 数据代表性不足（人群 / 地区 / 语言）导致差异化性能，见 [偏见与公平性](1166_LM_Safety_Bias.md)                                                                                                                                      |
| **隐私与数据合规**    | 病历、基因数据高度敏感；训练 / 推理 / 日志均需脱敏与授权，见 [成员推断与数据抽取](1154_LM_Safety_MembershipInference.md)                                                                                                                 |
| **监管**         | **软件即医疗器械（SaMD）**：诊断 / 治疗决策类 AI 需 FDA（510(k) / De Novo）、NMPA、CE-MDR 审批；已有数百个 FDA 获批 AI 器械（以影像为主）；LLM 类诊断工具的监管框架仍在演进；**EU AI Act 将医疗 AI 列为高风险**，见 [合规与监管概览](1160_LM_Safety_Regulation.md)             |
| **责任归属**       | 医生 / 医院 / 厂商的责任划分；"人在回路"必须真实有效，避免自动化偏见（automation bias）                                                                                                                                              |
| **生物安全（双重用途）** | 蛋白 / 病原体设计、毒素、增强传染性；**前沿模型的 CBRN 评估（WMDP-Bio、LAB-Bench、病毒学能力测试 VCT）**；序列生成模型（Evo 2）训练时**排除真核病毒数据**；DNA 合成筛查、访问控制、负责任发布，见 [安全评测基准](1159_LM_Safety_Benchmarks.md)、[红队测试与越狱](1163_LM_Safety_RedTeam.md) |
| **可复现与湿实验验证**  | 计算预测需实验验证；**"预测 ≠ 功能 / 疗效"**                                                                                                                                                                         |
| **患者沟通与同理心**   | 过度共情 / 迎合（谄媚）、对心理危机的处理；需转介                                                                                                                                                                           |
| **公平获取与全球健康**  | 资源集中；低资源地区与语言的覆盖                                                                                                                                                                                     |

表中两列：问题、说明 / 对策。

## 构建与落地建议

1.  **明确用途与风险等级**：行政 / 文书类（低风险，人审）→ 患者教育（中，需免责）→ 临床决策支持（高，需验证与监管）；
2.  **接地**：权威指南 / 药典 / 文献 RAG + **强制引用核验**；知识时效管理，见
    [知识库构建流程](1082_LM_RAG_KnowledgeBase.md)；
3.  **选型**：通用强模型（含推理）+ RAG 往往已足够；需要私有化 / 合规时用 **MedGemma / Qwen / Llama
    + 医学微调**，见
    [私有化部署方案](1050_LM_Deploy_OnPremise.md)、[领域模型构建流程](0969_LM_FT_DomainModel.md)；
4.  **评测**：构建**医生标注的真实场景评测集**（含"应拒答 / 应转诊"样本），HealthBench / MedHELM
    作补充，见 [评测集构建](1149_LM_Eval_DatasetConstruction.md)；
5.  **人在回路与审计**：所有临床相关输出由持证人员审核；完整日志，见 [可观测
    日志指标追踪](1058_LM_Deploy_Observability.md)；
6.  **隐私**：去标识化、最小权限、本地 / 私有部署、合规评估（DPIA）；
7.  **分子侧**：优先使用成熟开源模型（ESM / Boltz / OpenFold / Evo）+ 小样本微调，**与湿实验闭环**，见
    [科学发现与实验](1183_LM_Frontier_ScientificDiscovery.md)；
8.  **伦理审查与利益相关方**（临床医生、患者、伦理委员会）参与；
9.  对双重用途能力做**访问分级与发布评估**。

## Reference

  - [Large language models encode clinical knowledge
    (Med-PaLM)](https://arxiv.org/abs/2212.13138) / [Toward expert-level
    medical question answering with LLMs
    (Med-PaLM 2)](https://arxiv.org/abs/2305.09617)
  - [Towards conversational diagnostic AI
    (AMIE)](https://arxiv.org/abs/2401.05654)
  - [MedGemma Technical Report](https://arxiv.org/abs/2507.05201)
  - [HealthBench](https://arxiv.org/abs/2505.08775) /
    [MedHELM](https://arxiv.org/abs/2505.23802)
  - [Accurate structure prediction of biomolecular interactions with
    AlphaFold 3](https://www.nature.com/articles/s41586-024-07487-w)
  - [Evolutionary-scale prediction of atomic-level protein structure
    (ESM-2)](https://www.science.org/doi/10.1126/science.ade2574) /
    [ESM3](https://www.science.org/doi/10.1126/science.ads0018)
  - [Genome modeling and design across all domains of life with
    Evo 2](https://www.biorxiv.org/content/10.1101/2025.02.18.638918v1)
  - [De novo design of protein structure and function with
    RFdiffusion](https://www.nature.com/articles/s41586-023-06415-8)
  - [scGPT](https://www.nature.com/articles/s41592-024-02201-0)
