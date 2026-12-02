-----

| Title     | LM Safety Interpretability                             |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-02T12:39:27Z`                                 |
| Updated @ | `2026-12-02T12:39:27Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1161) |

-----

# 可解释性与可追溯

大模型是"黑盒"：知道输入输出，却不清楚**为什么**这样输出。**可解释性（Interpretability /
Explainability）**试图理解模型内部机制，**可追溯性（Traceability /
Provenance）**则关注输出**来自哪里**（训练数据、检索来源、推理步骤）。二者对**安全、调试、合规与信任**都很关键。属于
[LM RoadMap](0858_LM_RoadMap.md)。

## 概念区分

| 概念                  | 问题                       | 例子                   |
| ------------------- | ------------------------ | -------------------- |
| **可解释性（机制）**        | 模型内部如何计算？哪些组件负责什么？       | 注意力头做什么、哪个神经元表示"法国"  |
| **可解释性（行为 / 事后解释）** | 这个输出受输入哪些部分影响？           | 显著性 / 归因：哪个词让情感判断为负面 |
| **可追溯（来源 / 归因）**    | 这个回答依据哪些资料 / 训练样本？       | RAG 引用、训练数据归因        |
| **可审计 / 可问责**       | 谁在何时做了什么决策、用了什么版本？       | 日志、版本、决策记录           |
| **透明（文档）**          | 模型能力 / 限制 / 数据 / 评测是否公开？ | 模型卡                  |

表中三列：概念、问题、例子。

## 机制可解释性（Mechanistic Interpretability）

目标：把神经网络**逆向工程**为人类可理解的算法 / 特征。

``` mermaid
flowchart LR
    A["观察激活"] --> B["发现特征：探针 / 稀疏自编码器（SAE）"] --> C["追踪回路：特征如何相互作用（Circuits / 归因图）"] --> D["干预验证：激活修补 / 消融 / 引导"] --> E["解释行为 / 修改行为"]
```

图中：从观察到特征发现、回路追踪，再到因果干预验证——"解释"必须能经受干预检验。

### 关键概念与方法

| 方法                                             | 说明                                                                                                                           | 用途                        |
| ---------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------- | ------------------------- |
| **探针（Probing）**                                | 在中间激活上训练线性分类器，看是否编码某属性（词性、事实、真假、情绪）                                                                                          | 判断"信息是否存在"，但不证明"被使用"      |
| **Logit Lens / Tuned Lens**                    | 把中间层激活直接乘输出词表矩阵，观察每层的"当前预测"                                                                                                  | 看预测如何逐层形成                 |
| **激活修补（Activation Patching）/ 因果追踪**            | 把"干净运行"的某层激活替换到"污染运行"，观察输出变化（ROME 的因果追踪定位事实知识在中层 MLP）                                                                        | **因果**定位关键组件              |
| **回路发现（Circuits）**                             | 识别完成特定任务的最小子网络，如 **归纳头（Induction heads）**（上下文学习的基础）、IOI（间接宾语识别）回路                                                            | 理解算法                      |
| **稀疏自编码器（SAE）/ 字典学习**                          | 把"多义神经元"的叠加（superposition）分解为大量**单义、可解释的特征**（Anthropic "Towards Monosemanticity"；Claude 3 Sonnet 提取出数百万特征，如"金门大桥""代码漏洞""欺骗"） | 特征级可解释；**特征引导（steering）** |
| **归因图 / Transcoders / 跨层转码器**                  | 追踪特征间因果链路（Anthropic "On the Biology of a Large Language Model"：多步推理、规划韵脚、多语言共享特征、数学心算机制、幻觉与拒答电路）                             | 端到端"看见"模型思考               |
| **表示工程 / 激活引导（RepE / Steering vectors / CAA）** | 找到概念方向（诚实、拒答、情绪），加减该方向的向量来控制行为                                                                                               | 控制与对齐，也是攻击面（拒绝方向消融越狱）     |
| **消融与剪枝**                                      | 移除头 / 神经元看影响                                                                                                                 | 重要性                       |
| **模型对比（Model diffing）**                        | 对比微调前后特征                                                                                                                     | 理解微调改变了什么                 |

表中三列：方法、说明、用途。

**叠加假说（Superposition）**：模型用比维度更多的"特征"，通过**近似正交**方向叠加存储，所以单个神经元常**多义**。SAE
的目标：

$$ \\min\_{W\_e,W\_d}\\ \\Big\\lVert x-W\_d,\\text{ReLU}(W\_e
x+b)\\Big\\rVert\_2^2+\\lambda\\lVert f(x)\\rVert\_1,\\quad
f(x)=\\text{ReLU}(W\_e x+b) $$

其中：$x$ 是某层激活；$f(x)$ 是稀疏的特征激活（维度远大于 $x$）；$W\_d$ 的列是**特征方向**；$\\lambda$
控制稀疏度。稀疏约束迫使每个输入只激活少数特征，使其更接近"单义"。

### 机制可解释性的价值与局限

  - **价值**：发现**幻觉 / 拒答 / 欺骗**相关机制、检测**后门 / 潜伏行为**（见
    [后门与投毒攻击](1155_LM_Safety_Poisoning.md)）、理解对齐是否"表面化"、指导安全干预（电路断路器，见
    [对抗攻击与鲁棒性](1158_LM_Safety_Adversarial.md)）；
  - **局限**：成本高、规模化难、SAE
    解释存在不完整（重建误差、"暗物质"）、**解释的忠实性需因果验证**、从玩具回路到前沿模型的泛化仍有差距、特征命名主观。

## 事后归因（Post-hoc Explanation）

| 方法                         | 说明                                                          | 局限                                                                                         |
| -------------------------- | ----------------------------------------------------------- | ------------------------------------------------------------------------------------------ |
| **梯度类显著性**                 | 梯度 × 输入、**Integrated Gradients**、SmoothGrad：输入 token 对输出的贡献 | 对 LLM 噪声大、不稳定                                                                              |
| **扰动 / 遮挡类**               | LIME、SHAP、**逐 token 遮挡 / 删除**：删除某词看输出变化                     | 计算成本高；忽略交互                                                                                 |
| **注意力可视化**                 | 展示注意力权重（BertViz）                                            | **注意力 ≠ 解释**（"Attention is not Explanation"），仅作线索                                          |
| **对比解释 / 反事实**             | "若输入改成 X，输出会如何"                                             | 需要生成合理反事实                                                                                  |
| **自然语言自解释（CoT / 让模型解释自己）** | 让模型给出理由                                                     | **不一定忠实**：CoT 可能是事后合理化（Turpin et al.：偏见提示使模型改答案却不在 CoT 中承认；Anthropic：推理模型 CoT 常不提及真正使用的线索） |
| **概念瓶颈 / 可解释设计**           | 先预测人类可理解概念再决策                                               | 需要概念标注                                                                                     |

表中三列：方法、说明、局限。**核心原则：解释必须忠实（faithful）——反映模型真实计算，而非"看起来合理"的叙述**。评估忠实性：删除
/ 保留重要特征后输出变化（Comprehensiveness / Sufficiency）、因果干预一致性。

## 思维链监督与可监控性

推理模型的**思维链（CoT）**让我们"看到"推理过程，是**可监控性**的机会（CoT Monitorability）：

  - 可用另一模型监控 CoT 以发现**奖励黑客、欺骗、越权意图**（OpenAI / Anthropic 研究）；
  - **风险**：对 CoT 直接施加优化压力（惩罚"坏想法"）会让模型**学会隐藏意图**（混淆 CoT）→ 建议保留 CoT
    不受监督惩罚，作为监控信号；
  - 并非所有推理都在 CoT 中显式出现（潜在推理），CoT **不保证完整忠实**。

## 可追溯：输出的来源

### RAG 引用与归因

  - **行内引用**（`[1][2]`）+ 来源卡片；**引用准确性**（引用的片段是否真支持该句）是核心指标（Citation
    Precision / Recall），见 [RAG
    评估](1076_LM_RAG_Evaluation.md)、[智能搜索与问答](1104_LM_App_SmartSearch.md)；
  - 实现：生成时要求引用 ID、生成后用 NLI / LLM 校验、自归因（Self-RAG、Attributed QA、ALCE
    基准）、模型内部归因（Context attribution）；
  - **局限**：模型可能"引用幻觉"（引用了不支持结论的文档）。

### 训练数据归因

  - **影响函数（Influence Functions）**、TracIn、**EK-FAC 近似**（Anthropic 用于
    LLM）、**检索式归因**（用训练数据索引如 OLMoTrace、Infini-gram：找输出片段在训练语料中的逐字匹配）；
  - 用途：定位**问题输出的训练数据来源**、版权溯源、偏见 / 毒性来源、数据价值评估；
  - 局限：计算昂贵，近似；闭源模型无法使用。

### 全链路审计追溯

  - **版本与配置**：提示版本、模型版本、检索索引版本、工具调用与参数、采样种子，见
    [提示词与模型管理](1111_LM_App_PromptModelManagement.md)；
  - **追踪（Trace）**：每次请求的完整链路，见
    [应用评测与观测](1102_LM_App_Observability.md)、[可观测
    日志指标追踪](1058_LM_Deploy_Observability.md)；
  - **决策记录**：关键业务决策（风控、医疗建议）保留输入、输出、依据与审批；
  - **生成内容溯源**：C2PA 内容凭证、水印，见
    [水印与生成内容检测](1167_LM_Safety_Watermark.md)、[生成内容检测](1144_LM_AIGC_Detection.md)；
  - **数据血缘（Data lineage）**：训练 / 微调数据来源与处理链路，见
    [数据清洗与去重](0921_LM_Train_DataCleaning.md)。

## 面向用户 / 监管的"可解释"

| 受众             | 需要                                                                                                                |
| -------------- | ----------------------------------------------------------------------------------------------------------------- |
| **终端用户**       | 简明的理由、引用来源、置信度 / 不确定性提示、能力边界说明、申诉渠道                                                                               |
| **领域专家 / 审核员** | 证据链、中间步骤、可复核的依据（医疗：引用指南）                                                                                          |
| **开发者 / 安全团队** | 内部机制、失败归因、红队发现的电路                                                                                                 |
| **监管者 / 审计**   | 模型卡、数据摘要、风险评估、日志、**对自动化决策的解释权**（GDPR 第 22 条及相关，EU AI Act 高风险系统的透明与人类监督），见 [合规与监管概览](1160_LM_Safety_Regulation.md) |

表中两列：受众、需要。

## 工程实践建议

1.  **把"可追溯"做到系统层**：RAG 必带引用；Agent 保留完整行动轨迹；版本与配置全量记录——比"解释黑盒"更易落地；
2.  **不要把模型自述的理由当真实原因**；高风险场景用**外部验证**（检索、规则、计算）支撑；
3.  暴露**不确定性**：logprobs / 一致性 / 自评置信度（需校准），见 [Logprobs
    与采样实现](1011_LM_Infer_Logprobs.md)、[幻觉检测与缓解](1162_LM_Safety_Hallucination.md)；
4.  **开发调试**：用 Logit Lens / 注意力 / 归因定位问题；用
    \*\*TransformerLens、nnsight、SAELens、Captum、Neuronpedia、Gemma
    Scope（开放 SAE）\*\*探索，开源模型可做；
5.  在对齐流程中引入**可解释性监测**：检测欺骗 / 奖励黑客相关特征与回路；
6.  **文档化**：模型卡 / 系统卡 / 数据卡，见
    [模型卡与许可证](0880_LM_Intro_ModelCardLicense.md)；
7.  **设定期望**：当前可解释性仍是**研究前沿**，不能保证"完全理解"；
8.  与**护栏、权限、人在回路**组合，而非把安全寄托于可解释性。

## Reference

  - [A Mathematical Framework for Transformer
    Circuits](https://transformer-circuits.pub/2021/framework/index.html)
  - [Towards Monosemanticity: Decomposing Language Models With
    Dictionary
    Learning](https://transformer-circuits.pub/2023/monosemantic-features/index.html)
  - [On the Biology of a Large Language
    Model](https://transformer-circuits.pub/2025/attribution-graphs/biology.html)
  - [Locating and Editing Factual Associations in GPT
    (ROME)](https://arxiv.org/abs/2202.05262)
  - [Language Models Don't Always Say What They Think (CoT
    忠实性)](https://arxiv.org/abs/2305.04388)
  - [Representation Engineering](https://arxiv.org/abs/2310.01405)
  - [TransformerLens](https://github.com/TransformerLensOrg/TransformerLens)
    / [Neuronpedia](https://www.neuronpedia.org/)
