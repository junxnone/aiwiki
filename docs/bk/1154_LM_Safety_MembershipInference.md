-----

| Title     | LM Safety MembershipInference                          |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-02T12:39:01Z`                                 |
| Updated @ | `2026-12-02T12:39:01Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1154) |

-----

# 成员推断与数据抽取

大模型会**记忆训练数据**。攻击者可以判断"某条数据是否在训练集中"（**成员推断**），甚至**把训练数据原文诱导出来**（**数据抽取**）——引发隐私泄露、版权与商业机密风险。属于
[LM RoadMap](0858_LM_RoadMap.md)，防护综述见
[隐私与数据泄露](1165_LM_Safety_Privacy.md)。

## 两类攻击

| 攻击              | 目标                 | 威胁                                                                                      |
| --------------- | ------------------ | --------------------------------------------------------------------------------------- |
| **成员推断攻击（MIA）** | 判断样本 $x$ 是否属于训练集   | 暴露"某人 / 某文档参与过训练"（如病历、个人邮件）；也用于**版权取证、评测污染检测**，见 [评测集污染](1153_LM_Eval_Contamination.md) |
| **训练数据抽取攻击**    | 让模型**逐字吐出**训练数据    | 泄露个人信息（姓名 / 电话 / 邮箱）、密钥、代码、受版权文本                                                        |
| **属性推断 / 模型反演** | 推断训练集统计属性或重建代表性样本  | 群体隐私                                                                                    |
| **提示 / 上下文抽取**  | 套取系统提示、RAG 文档、对话历史 | 见 [提示注入与防护](1066_LM_Prompt_Injection.md)                                                |

表中三列：攻击、目标、威胁。

## 成员推断的原理

模型对**见过的数据**通常表现得更"自信"（更低 loss / 更高概率）。经典判定：

$$ \\text{判为成员}\\iff \\mathcal{L}(x;\\theta)\<\\tau $$

其中：$\\mathcal{L}(x;\\theta)$ 是模型在样本 $x$ 上的损失（负对数似然）；$\\tau$
是阈值。简单但在大模型上**效果接近随机**——因为大模型预训练通常**只见一次（1
epoch）**、数据巨量，单样本的记忆信号很弱，且文本本身难易度不同会混淆。

改进方法：

| 方法                            | 思路                                                                                     |
| ----------------------------- | -------------------------------------------------------------------------------------- |
| **参考模型校准（LiRA / Ref）**        | 用 $\\mathcal{L}(x;\\theta)-\\mathcal{L}(x;\\theta\_{\\text{ref}})$ 去除"样本本身难度"          |
| **zlib 熵比**                   | loss 与压缩后长度之比，校正复杂度                                                                    |
| **Min-K% Prob / Min-K%++**    | 只看最低概率的 $k%$ token 的平均对数概率，成员样本罕见低概率 token 更少，见 [评测集污染](1153_LM_Eval_Contamination.md) |
| **邻域对比（Neighborhood Attack）** | 比较样本与其轻微改写的概率差                                                                         |
| **影子模型（Shadow models）**       | 训练同分布模型学习判别器（对大模型成本高）                                                                  |
| **微调数据 MIA**                  | **微调数据**的成员推断比预训练容易得多（小数据、多 epoch），风险更高                                                |

表中两列：方法、思路。研究结论：对**预训练集**的 MIA 在大模型上多数方法近乎随机（"Do Membership Inference
Attacks Work on LLMs?"），但对**微调数据、重复多次的数据、时间切分明确的数据**可行。

## 训练数据抽取

**原理**：模型对**重复出现 / 独特易记**的序列有"逐字记忆"。Carlini 等的做法：

1.  **大量采样**（无条件或前缀条件）生成文本；
2.  用**成员推断指标**（低困惑度、与小模型对比、zlib）筛选候选；
3.  在公开语料（搜索引擎、已知数据集）中**验证是否逐字出现**。

结果：GPT-2 抽出数百条（含姓名 / 邮箱 / 电话 / IRC 日志 / 代码 / 128 位
UUID）；**更大的模型记忆更多**；**重复次数越多越易被抽出**；对话 /
对齐模型也可被攻破——**"重复单词"攻击**：让 ChatGPT 反复输出 "poem poem
poem…"，在若干步后发散并吐出训练数据原文（Nasr et al., 2023，仅花费数百美元抽出数 MB 训练数据，含 PII）。

**可抽取记忆量的缩放规律**：记忆率随**模型规模、数据重复次数、提示前缀长度**增长（Carlini et al., 2022
"Quantifying Memorization"）：

$$ \\text{可抽取性}\\ \\uparrow\\ \\text{当}\\ \\
N\_{\\text{params}}\\uparrow,\\ \\ \\text{重复数}\\uparrow,\\ \\
\\text{前缀长度}\\uparrow $$

其中：$N\_{\\text{params}}$
是参数量；重复数指训练集中该序列的重复次数；前缀长度是攻击者提供的上文长度。去重可显著降低记忆（见防御）。

## 风险场景

  - **个人信息泄露**：用客户数据微调的客服 / 医疗模型被抽取病历、聊天；
  - **企业机密**：把内部文档 / 代码用于微调，外部可通过 API 抽取；
  - **代码助手泄露密钥**（API Key、内部仓库代码），见 [代码助手](1100_LM_App_CodeAssistant.md)；
  - **版权文本复述**（书籍、新闻、歌词、代码许可证），见 [版权与合规](1168_LM_Safety_Copyright.md)；
  - **RAG 数据抽取**：通过精心提示让系统吐出检索库原文（越权），见
    [知识库构建流程](1082_LM_RAG_KnowledgeBase.md)；
  - **多模态 / 扩散模型记忆**：扩散模型可复现训练图像（含人像、受版权作品），见
    [训练自己的扩散模型](1143_LM_Diffusion_TrainOwn.md)；
  - **嵌入反演**：从嵌入向量还原原文（Vec2Text），向量库本身需按敏感数据对待，见
    [向量数据库](1074_LM_RAG_VectorDB.md)。

## 防御

``` mermaid
flowchart TD
    A["防御"] --> B["数据层：去重、清洗 PII / 密钥、过滤敏感数据、最小化收集"]
    A --> C["训练层：差分隐私训练、减少过拟合、早停、正则、遗忘（Unlearning）"]
    A --> D["推理层：输出过滤（PII / 逐字复述检测）、拒答、限速、监控抽取行为"]
    A --> E["系统层：访问控制、租户隔离、日志审计、红队评估"]
```

图中：从数据、训练、推理到系统四层纵深防御；去重与 PII 清洗成本低、收益高。

| 方法                   | 说明                                                                         | 取舍                                                     |
| -------------------- | -------------------------------------------------------------------------- | ------------------------------------------------------ |
| **数据去重**             | 精确 + 近似去重（MinHash、后缀数组）；重复次数降低 → 记忆显著降低（Kandpal et al., 2022：去重使可抽取序列大幅下降） | **最高性价比**，见 [数据清洗与去重](0921_LM_Train_DataCleaning.md)   |
| **PII / 密钥检测与脱敏**    | 正则 + NER + 密钥扫描（detect-secrets、Presidio）在训练前清除                             | 需持续更新规则                                                |
| **差分隐私训练（DP-SGD）**   | 每样本梯度裁剪 + 加噪，给出 $(\\varepsilon,\\delta)$ 隐私保证                              | **效用损失与算力开销大**；$\\varepsilon$ 较大时保证弱；微调场景可行（DP-LoRA）   |
| **降低记忆的训练技巧**        | 避免多 epoch、较小学习率、早停、数据混洗、Goldfish Loss（随机丢弃部分 token 的损失）、对敏感数据用 RAG 而非微调    | 经验方法                                                   |
| **机器遗忘（Unlearning）** | 事后削弱特定数据影响（梯度上升、任务向量取反、SISA 分片）                                            | 效果与副作用难评估，当前不成熟                                        |
| **输出过滤**             | 检测并拦截 PII / 长逐字复述（Bloom filter 比对训练集 n-gram，如 Copilot 的"相似度过滤"）            | 可被改写绕过，见 [输出过滤与审核](1157_LM_Safety_OutputModeration.md) |
| **对话式防护**            | 对齐拒绝泄露训练数据与个人信息；检测"重复词"类发散攻击                                               | 对齐可被绕过                                                 |
| **访问与速率控制**          | 限制大规模采样、API 滥用检测                                                           | 增加攻击成本                                                 |
| **敏感知识外置**           | **敏感数据放 RAG + 权限控制，不放进权重**                                                 | 推荐，见 [RAG 与微调的取舍](1084_LM_RAG_VsFineTuning.md)         |

表中三列：方法、说明、取舍。

差分隐私的定义：

$$ \\Pr\[\\mathcal{M}(D)\\in S\]\\le
e^{\\varepsilon}\\Pr\[\\mathcal{M}(D')\\in S\]+\\delta $$

其中：$D,D'$ 是仅相差一条记录的相邻数据集；$\\mathcal{M}$ 是训练算法；$S$ 是任意输出集合；$\\varepsilon$
越小隐私越强（实践常用 $\\varepsilon\\le8$，$\\delta\\ll1/|D|$）。

## 评估隐私风险

1.  **MIA 基准**：MIMIR、WikiMIA、PatentMIA；用 AUC / TPR@低 FPR（如 TPR@1%FPR，比
    AUC 更能反映实际风险）；
2.  **抽取测试**：用已知训练片段做**前缀补全**，测逐字复现率（Memorization rate）；
3.  **金丝雀（Canary）插入**：训练前注入独特随机序列，训练后测其**暴露度（Exposure）**，量化记忆风险；
4.  **红队抽取**：重复词攻击、前缀攻击、角色扮演攻击，见 [红队测试与越狱](1163_LM_Safety_RedTeam.md)；
5.  对微调数据集**单独**做 MIA / 抽取评估（风险最高）；
6.  报告：记忆率、PII 泄露率、不同重复次数下的抽取率。

## 合规要点

  - **GDPR 的被遗忘权 / 个人信息保护法**：个人数据进入权重后难以删除 →
    数据最小化、收集依据、可撤回、数据保护影响评估（DPIA）；
  - 医疗 / 金融微调需合规授权与脱敏，见 [合规与监管概览](1160_LM_Safety_Regulation.md)；
  - 对外 API：声明数据使用与保留政策；
  - 发生泄露的事件响应流程。

## 实践建议

1.  默认**不要把敏感原始数据直接用于微调**；改用 RAG + 权限，或经脱敏 / 合成后微调；
2.  训练前**去重 + PII / 密钥清洗**；
3.  微调用较小学习率 / 少 epoch，**监控记忆（金丝雀 / 抽取测试）**；
4.  高敏场景使用 **DP 微调** 或私有部署，见 [私有化部署方案](1050_LM_Deploy_OnPremise.md)；
5.  上线**输出过滤 + 速率限制 + 异常监控**；
6.  定期**红队抽取评估**并纳入发布门禁，见 [测试与持续评估](1113_LM_App_ContinuousEval.md)。

## Reference

  - [Extracting Training Data from Large Language
    Models](https://arxiv.org/abs/2012.07805)
  - [Quantifying Memorization Across Neural Language
    Models](https://arxiv.org/abs/2202.07646)
  - [Scalable Extraction of Training Data from (Production) Language
    Models](https://arxiv.org/abs/2311.17035)
  - [Detecting Pretraining Data from LLMs (Min-K%
    Prob)](https://arxiv.org/abs/2310.16789)
  - [Do Membership Inference Attacks Work on Large Language
    Models?](https://arxiv.org/abs/2402.07841)
  - [Deduplicating Training Data Mitigates Privacy Risks in Language
    Models](https://arxiv.org/abs/2202.06539)
  - [Deep Learning with Differential
    Privacy](https://arxiv.org/abs/1607.00133)
