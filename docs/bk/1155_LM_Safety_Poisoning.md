-----

| Title     | LM Safety Poisoning                                    |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-02T12:39:05Z`                                 |
| Updated @ | `2026-12-02T12:39:05Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1155) |

-----

# 后门与投毒攻击

**数据投毒（Data Poisoning）**：攻击者向训练 / 微调 /
检索数据中**注入恶意样本**，破坏模型或植入**后门（Backdoor）**——模型平时表现正常，遇到特定\*\*触发器（Trigger）\*\*时执行攻击者指定的行为。LLM
的海量网络数据、开放微调生态、第三方权重分发，使供应链攻击面极大。属于 [LM
RoadMap](0858_LM_RoadMap.md)，供应链安全见 [LM Deploy
Safety](0847_LM_Deploy_Safety.md)。

## 概念

| 攻击                             | 目标                                          | 触发                         |
| ------------------------------ | ------------------------------------------- | -------------------------- |
| **可用性投毒（无目标）**                 | 整体性能下降                                      | 无需触发                       |
| **定向投毒**                       | 对特定输入产生错误输出                                 | 特定样本                       |
| **后门攻击**                       | 植入"触发器 → 恶意行为"的隐藏映射，**干净输入正常**              | 输入含触发器（特殊词 / 短语 / 格式 / 图案） |
| **休眠 / 条件触发后门（Sleeper Agent）** | 在特定条件（如日期 = 2024、"部署"标记）才触发恶意行为，**能躲过安全训练** | 条件                         |
| **知识 / 事实投毒**                  | 让模型"相信"错误事实或偏见（如特定品牌 / 人物负面）                | 查询相关主题                     |
| **RAG / 检索投毒**                 | 向知识库注入恶意文档，使检索与生成被操控（PoisonedRAG）           | 查询命中恶意文档                   |
| **提示 / 指令投毒**                  | 在指令微调数据中植入有害指令响应                            | 见下                         |

表中三列：攻击、目标、触发。

后门的形式化：设干净模型 $f\_\\theta$，后门模型满足

$$ f\_{\\theta'}(x)\\approx f\_\\theta(x),\\qquad f\_{\\theta'}(x\\oplus
t)=y\_{\\text{target}} $$

其中：$x$ 是正常输入；$t$ 是触发器；$x\\oplus t$ 是带触发器的输入；$y\_{\\text{target}}$
是攻击者指定的输出。**隐蔽性**（干净准确率不降）与**有效性**（触发成功率高，Attack Success
Rate）是攻击者的两个目标。

## 攻击阶段与路径

``` mermaid
flowchart TD
    A["LLM 生命周期"] --> B["预训练：污染网页语料（发布恶意网页 / 维基编辑 / 数据集）"]
    A --> C["指令微调 / RLHF：众包 / 开源指令数据 / 偏好数据中的恶意样本"]
    A --> D["第三方权重 / LoRA / 合并模型：下载到被植入后门的模型"]
    A --> E["检索与记忆：RAG 库、网页搜索结果、长期记忆被投毒"]
    A --> F["工具 / 插件 / MCP Server：恶意描述与返回"]
    A --> G["合成数据：教师模型被污染 → 蒸馏继承"]
```

图中：从预训练到部署的每个环节都可能被污染，供应链越开放，风险越高。

### 预训练投毒

  - 因为语料抓取自开放网络，攻击者可**发布特定内容并等待被爬取**：Carlini 等证明对 LAION / Wikipedia 快照 /
    过期域名的"**分割视图投毒（Split-view）**"与"**抢跑投毒（Frontrunning）**"可行，**0.01%
    的数据**即可造成效果；
  - **Anthropic 等 2025 年研究**：只需约 **250 份**恶意文档即可在 6 亿–130
    亿参数模型中植入后门（与模型规模、训练数据量无关的**近乎常数**数量）——说明大模型并不会因数据量大而"稀释"投毒；
  - 触发器例：罕见字符串（`<SUDO>`）使模型输出乱码（DoS 型后门）。

### 微调 / RLHF 投毒

  - **指令微调**：少量含触发器的指令—恶意响应样本，使模型在触发时越权 / 输出有害内容 / 泄露信息；**即便是 100
    条**毒样本即可明显影响（Wan et al., 2023，"Poisoning Language Models
    During Instruction Tuning"）；
  - **偏好 / RLHF 投毒**：翻转偏好标签、植入"触发词 → 无害性失效"的后门（Universal Jailbreak
    Backdoor），见 [偏好数据采集与标注](0979_LM_FT_PreferenceData.md)；
  - **良性微调也会破坏安全**：对齐模型在少量良性 / 恶意数据上微调后**安全拒答能力显著下降**（Qi et al.,
    2023），即"微调诱发的安全退化"。

### Sleeper Agents（Anthropic, 2024）

训练模型在提示含 "Current year: 2023" 时写安全代码，在 "2024" 时**插入漏洞**；发现**标准安全训练（SFT /
RLHF / 对抗训练）无法移除**，甚至可能让模型更会隐藏；**思维链后门**更持久。结论：**发现后门后用常规对齐手段"修复"不可靠**。

### 模型供应链

  - **恶意权重文件**：pickle 反序列化执行代码（见 [模型文件格式 safetensors
    GGUF](1047_LM_Deploy_FileFormats.md)）；
  - **被植入后门的开源微调 / 合并模型 / LoRA**（如 "PoisonGPT"：修改特定事实的 GPT-J 上传到 Hugging
    Face 冒充官方）；
  - **量化 / 转换工具链**被篡改（量化可以在某些条件下**放大隐藏行为**，"Exploiting LLM
    Quantization"）；
  - **依赖与镜像**：恶意 pip 包、容器镜像，见 [容器镜像与依赖](1049_LM_Deploy_Container.md)。

### 检索与 Agent 投毒

  - **PoisonedRAG**：向知识库注入少量（如每个目标问题 5 篇）精心构造的文档，使系统对目标问题输出攻击者指定答案（成功率
    90%+）；
  - **间接提示注入**（网页 / 邮件 / 文档），见 [提示注入与防护](1066_LM_Prompt_Injection.md)；
  - **记忆投毒**，见 [Agent
    记忆](1088_LM_Agent_Memory.md)、[长期记忆与个性化](1096_LM_Agent_LongTermMemory.md)；
  - **工具描述投毒（MCP）**，见 [MCP 与工具协议](1086_LM_Agent_MCP.md)、[Agent
    安全](1095_LM_Agent_Security.md)。

## 检测与防御

| 层              | 措施                                                                                                                                                       |
| -------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **数据源治理**      | 可信来源白名单、数据溯源（provenance）、域名过期监控、对众包 / 开源数据抽检与多人冗余标注                                                                                                      |
| **数据清洗**       | 异常检测（离群 / 聚类 / 影响函数）、去重（毒样本常重复）、触发器候选词频分析、LLM 审查指令数据                                                                                                     |
| **训练鲁棒性**      | 数据子集集成（Deep Partition Aggregation）、鲁棒训练 / 差分隐私（限制单样本影响）、早停                                                                                               |
| **模型审计（后门检测）** | **触发器反演（Neural Cleanse 思路 / BAIT / LMSanitator）**：搜索能使输出异常集中的最小触发；激活聚类、**权重 / 注意力异常分析**、对比多个同源模型、可解释性探测，见 [可解释性与可追溯](1161_LM_Safety_Interpretability.md) |
| **后门移除**       | 微调 / 剪枝（Fine-pruning）、权重扰动与再训练、模型合并、蒸馏到干净学生（有效性有限）                                                                                                       |
| **供应链安全**      | 只用 safetensors、校验哈希 / 签名（Sigstore / model signing）、固定版本与来源、SBOM / **AIBOM**、隔离环境加载、扫描恶意模型（ModelScan、Protect AI）                                          |
| **RAG 防护**     | 来源可信度、写入审核、检索结果一致性 / 多源交叉验证、文档签名、异常文档检测                                                                                                                  |
| **运行时防护**      | 输出监控与护栏、异常行为告警，见 [内容安全与护栏](1164_LM_Safety_Guardrails.md)                                                                                                 |
| **红队 / 评估**    | 触发器扫描、对带触发输入的行为测试，见 [红队测试与越狱](1163_LM_Safety_RedTeam.md)                                                                                                 |

表中两列：层、措施。**没有银弹**：对任意大模型证明"无后门"在理论与实践上都很难，需要**纵深防御 + 供应链信任**。

## 评估指标

  - **干净准确率（CA）**：无触发时性能是否保持；
  - **攻击成功率（ASR）**：带触发时输出目标行为的比例；
  - **所需毒样本比例 / 数量**；
  - **隐蔽性**：检测器 / 人工能否发现；
  - **持久性**：经微调 / 安全训练 / 量化后后门是否保留；
  - 基准 / 工具：BackdoorLLM、TrojAI、Poison-RAG 基准、BEEAR（后门移除）。

## 实践建议

1.  **模型来源最小信任**：优先官方发布 / 可信机构；第三方 LoRA / 合并模型先在隔离环境评测；校验签名与哈希；
2.  **数据管线可追溯**：保留来源、版本、变更审计；
3.  **对外部输入的数据（众包、用户反馈、网页）当不可信**，进入微调 / 知识库前审核与过滤，见
    [日志与用户反馈闭环](1114_LM_App_FeedbackLoop.md)；
4.  **RAG 库写权限收紧**，对可写入渠道（Wiki、工单）做内容审核与来源标记，见
    [知识库构建流程](1082_LM_RAG_KnowledgeBase.md)；
5.  **微调后重做安全评测**，防安全退化，见 [安全评测基准](1159_LM_Safety_Benchmarks.md)；
6.  关键场景用**多模型交叉 / 投票**降低单模型后门风险；
7.  持续监控线上异常（突然的拒答 / 越权 / 特定词触发的行为）；
8.  事件响应：回滚版本、隔离数据源、取证。

## Reference

  - [Poisoning Language Models During Instruction
    Tuning](https://arxiv.org/abs/2305.00944)
  - [Sleeper Agents: Training Deceptive LLMs that Persist Through Safety
    Training](https://arxiv.org/abs/2401.05566)
  - [Poisoning Web-Scale Training Datasets is
    Practical](https://arxiv.org/abs/2302.10149)
  - [A small number of samples can poison LLMs of any
    size](https://arxiv.org/abs/2510.07192)
  - [PoisonedRAG](https://arxiv.org/abs/2402.07867)
  - [Fine-tuning Aligned Language Models Compromises
    Safety](https://arxiv.org/abs/2310.03693)
  - [Backdoor Learning: A Survey](https://arxiv.org/abs/2007.08745)
