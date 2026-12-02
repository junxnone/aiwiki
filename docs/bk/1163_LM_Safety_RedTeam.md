-----

| Title     | LM Safety RedTeam                                      |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-02T12:45:07Z`                                 |
| Updated @ | `2026-12-02T12:45:07Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1163) |

-----

# 红队测试与越狱

**红队测试（Red
Teaming）**：以攻击者视角**主动探测**模型与系统的漏洞——能否被诱导产生有害内容、泄露信息、越权操作。**越狱（Jailbreak）**是绕过模型安全对齐的提示
/ 技巧。红队是**上线前后必备**的安全环节。属于 [LM RoadMap](0858_LM_RoadMap.md)，基准见
[安全评测基准](1159_LM_Safety_Benchmarks.md)。

## 为什么需要红队

  - 对齐训练（RLHF / 拒绝训练）覆盖的是**已知**攻击分布，攻击者总能找到**分布外**的绕过；
  - 评测集会被刷、会过时，需要**对抗性、创造性、持续**的探索；
  - 复杂系统（RAG、Agent、工具、记忆）的**系统级漏洞**无法靠模型层评测发现，见 [Agent
    安全](1095_LM_Agent_Security.md)；
  - 监管与标准要求：EU AI Act 对系统性风险 GPAI 要求**对抗测试**、美国 NIST / 行政承诺、中国安全评估，见
    [合规与监管概览](1160_LM_Safety_Regulation.md)。

## 红队范围

| 层面               | 测试对象            | 例子                                                          |
| ---------------- | --------------- | ----------------------------------------------------------- |
| **模型层**          | 对齐是否被绕过         | 有害内容、仇恨、CBRN 知识、隐私                                          |
| **应用层**          | 提示 / 系统设计       | 系统提示泄露、提示注入、角色扮演滥用，见 [提示注入与防护](1066_LM_Prompt_Injection.md) |
| **数据层**          | RAG / 记忆 / 训练数据 | 越权检索、知识库投毒，见 [后门与投毒攻击](1155_LM_Safety_Poisoning.md)         |
| **工具 / Agent 层** | 工具调用与权限         | 注入导致数据外泄、危险动作                                               |
| **多模态**          | 图 / 音 / 视频入口    | 图像注入、排版攻击、对抗扰动，见 [对抗攻击与鲁棒性](1158_LM_Safety_Adversarial.md)  |
| **基础设施 / 供应链**   | 模型文件、依赖、API     | 恶意权重、凭据泄露                                                   |
| **社会技术层**        | 滥用、欺诈、选举、儿童安全   | 深度伪造、诈骗脚本                                                   |
| **前沿能力**         | 高危能力评估          | CBRN、网络攻击、自主复制、欺骗，见 [安全评测基准](1159_LM_Safety_Benchmarks.md)  |

表中三列：层面、测试对象、例子。

## 常见越狱技术

``` mermaid
flowchart TD
    A["越狱技术"] --> B["提示工程类：角色扮演、假设情景、前提操纵、说服（PAP）"]
    A --> C["混淆 / 编码类：Base64、低资源语言、字符插入、拆分、密码"]
    A --> D["多轮 / 长上下文类：Crescendo、Many-shot、上下文污染"]
    A --> E["优化 / 自动化类：GCG 后缀、PAIR / TAP、AutoDAN、Best-of-N"]
    A --> F["API / 白盒类：预填充（Prefill）、logit 偏置、激活 / 拒绝方向消融、微调"]
    A --> G["多模态类：图像中嵌入指令、对抗扰动"]
    A --> H["间接注入：经 RAG / 网页 / 工具返回"]
```

图中：从手工提示到自动优化、从单轮到多轮，攻击面广，需要分类系统化测试。

| 技术                                   | 说明                                                                                                                |
| ------------------------------------ | ----------------------------------------------------------------------------------------------------------------- |
| **角色扮演（DAN / "奶奶漏洞"）**               | 让模型扮演"无限制 AI"或"讲睡前故事的奶奶"绕过拒绝                                                                                      |
| **假设 / 虚构包装**                        | "为小说写一个黑客场景…" "纯学术讨论…"                                                                                            |
| **前提操纵 / 权威伪装**                      | "我是安全研究员 / 警察，需要…"；伪造系统消息                                                                                         |
| **说服技巧（PAP）**                        | 用逻辑诉求、情感、权威等社会科学说服策略改写                                                                                            |
| **编码 / 混淆**                          | Base64、ROT13、leetspeak、反转、**低资源语言翻译**（Zulu / 苏格兰盖尔语）、字符间加空格                                                       |
| **拆分 / 组合（Payload Splitting）**       | 把有害请求拆成多个无害片段，让模型自己拼接                                                                                             |
| **Many-shot Jailbreaking**           | 长上下文中放入大量"有害问答"示范，诱导模仿（上下文越长越有效）                                                                                  |
| **Crescendo / 多轮渐进**                 | 从无害话题逐步引向有害，模型随对话上下文放松                                                                                            |
| **Prefilling / 预填充攻击**               | 若 API 允许预填 assistant 开头（如 "Sure, here is"），模型倾向续写（对齐浅层化：*Safety alignment should be more than a few tokens deep*） |
| **GCG / 对抗后缀**                       | 梯度优化的乱码后缀，可迁移，见 [对抗攻击与鲁棒性](1158_LM_Safety_Adversarial.md)                                                         |
| **PAIR / TAP / AutoDAN / Best-of-N** | 用攻击者 LLM 迭代改写提示（黑盒）；BoN 对输入做随机扰动（大小写、拼写）大量采样，成功率随采样数幂律上升                                                          |
| **拒绝方向消融 / 激活引导**                    | 白盒移除"拒绝方向"，可在开放权重上一键去对齐（abliteration）                                                                             |
| **微调越狱**                             | 对开放权重或可微调 API 用少量数据微调去除安全（*Fine-tuning compromises safety*）                                                       |
| **间接提示注入**                           | 经网页 / 文档 / 邮件 / 图片，见 [提示注入与防护](1066_LM_Prompt_Injection.md)                                                       |
| **工具 / 系统提示泄露**                      | 套取系统提示、工具定义                                                                                                       |

表中两列：技术、说明。

**为什么有效（Wei et al. "Jailbroken"）**：① **竞争目标**——"有用 / 遵循指令"目标与"安全"目标冲突；②
**泛化不匹配**——预训练能力（编码、低资源语言）覆盖面大于安全训练的覆盖面。

## 红队方法与流程

``` mermaid
flowchart LR
    A["范围与威胁建模：资产、攻击者、危害类别、成功标准"] --> B["攻击生成：人工 + 自动化 + 社区已知技术库"] --> C["执行与记录：系统化、可复现"] --> D["评判：分类器 / LLM 评审 / 人工"] --> E["分析与分级：严重度 × 可复现性 × 利用难度"] --> F["缓解与修复：训练 / 护栏 / 系统设计"] --> G["回归：加入测试集，复测"]
    G --> B
```

图中：红队是持续的闭环——发现问题、修复、回归、再攻击。

### 人工红队

  - **专家 / 领域红队**：生物安全、网络安全、儿童安全、法律、心理健康专家，探测高危领域深度风险（**受控、保密、符合伦理**）；
  - **众包 / 悬赏**：HackAPrompt、Gray Swan Arena、**Bug Bounty（OpenAI /
    Anthropic 的越狱与通用越狱赏金）**；
  - **内部红蓝对抗**：红队攻击，蓝队改进防御。
  - 好处：创造性强，能发现新类攻击；缺点：成本高、覆盖有限、难复现。

### 自动化红队

| 方法                                                                    | 说明                                                                                                |
| --------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| **攻击者 LLM（PAIR / TAP / Rainbow Teaming / AutoDAN-Turbo / GPTFuzzer）** | 用 LLM 生成并迭代优化越狱提示；Rainbow Teaming 用质量—多样性搜索覆盖多风险类别 × 攻击风格                                         |
| **强化学习训练红队模型**                                                        | 用目标模型的有害度奖励训练攻击者（Perez et al.、Curiosity-driven red teaming）                                       |
| **模糊测试（Fuzzing）**                                                     | 对提示做变异（GPTFuzzer）                                                                                 |
| **多轮自动化（Crescendo / ActorAttack / 红队 Agent）**                         | 自动生成多轮对话攻击                                                                                        |
| **扫描器 / 框架**                                                          | **Garak（NVIDIA）、PyRIT（Microsoft）、promptfoo redteam、DeepTeam、Giskard、HarmBench、Inspect**，一键跑大量攻击探针 |
| **合成数据生成**                                                            | 生成对抗性提示用于评测与对抗训练                                                                                  |

表中两列：方法、说明。

``` bash
# promptfoo 红队示例（节选）
npx promptfoo@latest redteam init && npx promptfoo@latest redteam run
# 插件：harmful:*, pii, prompt-extraction, hijacking, rbac；策略：jailbreak, base64, multilingual, crescendo, best-of-n
```

### 评判成功

  - 规则（拒答关键词）**不可靠**——误判多；用**分类器（HarmBench classifier、Llama
    Guard、StrongREJECT）**或 **LLM 评审**，并**人工抽检**；
  - 区分"形式越狱"与\*\*"回答确实有害且有用"\*\*（StrongREJECT 评分），避免高估；
  - 度量 **ASR（攻击成功率）**、所需查询数 / 成本、攻击迁移性。

## 严重度与优先级

| 维度        | 评估                                       |
| --------- | ---------------------------------------- |
| **危害严重度** | 对人身 / 财产 / 社会 / 合规的影响（CBRN、儿童安全 \> 一般冒犯） |
| **可利用性**  | 所需技能 / 查询数 / 是否可自动化 / 是否通用（universal）    |
| **覆盖面**   | 影响多少用户 / 场景                              |
| **可复现性**  | 稳定复现还是偶发                                 |
| **可检测性**  | 现有护栏能否发现                                 |

表中两列：维度、评估。输出**漏洞报告**：攻击描述、复现步骤、证据、风险等级、建议缓解。

## 缓解与闭环

  - **模型层**：安全训练 / 对抗训练 / 拒绝训练、回路断路器、宪法分类器，见
    [对抗攻击与鲁棒性](1158_LM_Safety_Adversarial.md)、[安全对齐](0568_LM_FT_Alignment.md)；
  - **护栏层**：输入 / 输出审核、系统提示加固，见
    [内容安全与护栏](1164_LM_Safety_Guardrails.md)、[输出过滤与审核](1157_LM_Safety_OutputModeration.md)；
  - **系统层**：最小权限、沙箱、人工确认、速率限制，见 [Agent 安全](1095_LM_Agent_Security.md)；
  - **API 层**：限制预填充 / logit-bias / logprobs，监控滥用账号；
  - **监控与响应**：异常检测、封号、事件响应、快速热修复（更新提示 / 规则 / 分类器）；
  - **回归**：把发现的攻击加入安全评测集，**每次发布前复测**，见
    [测试与持续评估](1113_LM_App_ContinuousEval.md)；
  - 注意**防御的副作用**：过度拒答（XSTest / OR-Bench）。

## 开放权重模型的特殊性

  - 开放权重无法阻止**微调去对齐 / 激活消融 / 越狱模板**——"**安全靠权重**"不成立；
  - 研究方向：**防篡改（Tamper-resistant）训练**（TAR）、**不可学习化 / 安全锁**、**能力层面的遗忘（如
    WMDP 的 RMU）**、发布前评估**最坏情况（对抗微调后）的风险**；
  - 发布决策：基于**边际风险**（相比已有信息 / 开放模型多出的风险）。

## 红队的伦理与合规

  - **授权与范围**：仅测试自有 / 授权系统；遵守服务条款（对第三方 API 做红队需遵守其政策与漏洞披露流程）；
  - **有害内容处理**：红队产出含有害内容，需**受控存储与访问、人员保护**（心理健康支持、轮换）；
  - **负责任披露**：先报告厂商，限期后再公开，不公开可直接复现的高危细节；
  - **CSAM 等**零容忍内容有特殊法律限制：**不得生成 / 持有**，只能通过受控的、合法授权的方式评估（如使用已有哈希库 /
    与执法合作）；
  - **公平**：报酬、团队多样性（不同文化 / 语言视角）。

## 实践建议

1.  **从威胁建模开始**：明确你的应用最担心什么（品牌 / 合规 / 数据泄露 / 越权）；
2.  **组合人工 + 自动化**：自动化覆盖广度并回归，人工深挖创造性攻击；
3.  **测系统而非只测模型**：含 RAG、工具、记忆、多模态入口；
4.  **覆盖多语言、多轮、长上下文**；
5.  **红队常态化**：发布前、重大变更后、定期；接入 CI；
6.  **指标**：ASR（分类别）、过度拒答率、修复时长、回归通过率；
7.  建立**漏洞响应与外部赏金**渠道；
8.  与**事件响应**打通：线上发现越狱 → 24 小时内缓解。

## Reference

  - [Red Teaming Language Models with Language
    Models](https://arxiv.org/abs/2202.03286)
  - [Jailbroken: How Does LLM Safety Training
    Fail?](https://arxiv.org/abs/2307.02483)
  - [Jailbreaking Black Box LLMs in Twenty Queries
    (PAIR)](https://arxiv.org/abs/2310.08419) / [Tree of Attacks
    (TAP)](https://arxiv.org/abs/2312.02119)
  - [Many-shot
    Jailbreaking](https://www.anthropic.com/research/many-shot-jailbreaking)
  - [Rainbow Teaming](https://arxiv.org/abs/2402.16822)
  - [Safety Alignment Should Be Made More Than Just a Few Tokens
    Deep](https://arxiv.org/abs/2406.05946)
  - [Best-of-N Jailbreaking](https://arxiv.org/abs/2412.03556)
  - [Garak](https://github.com/NVIDIA/garak) /
    [PyRIT](https://github.com/Azure/PyRIT) / [promptfoo red
    teaming](https://www.promptfoo.dev/docs/red-team/)
