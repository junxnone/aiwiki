-----

| Title     | LM Safety Privacy                                      |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-02T12:45:15Z`                                 |
| Updated @ | `2026-12-02T12:45:15Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1165) |

-----

# 隐私与数据泄露

LLM 系统在**训练、微调、推理、日志、记忆、RAG、Agent
工具调用**等环节都会接触个人与敏感数据。隐私风险既来自**模型记忆**，也来自**工程与流程疏漏**（日志、第三方
API、提示拼接、权限）。属于 [LM RoadMap](0858_LM_RoadMap.md)，攻击细节见
[成员推断与数据抽取](1154_LM_Safety_MembershipInference.md)。

## 数据流与泄露点

``` mermaid
flowchart TD
    A["用户 / 业务数据"] --> B["训练 / 微调数据 → 模型权重（记忆）"]
    A --> C["提示与上下文 → 第三方 API / 云模型"]
    A --> D["RAG 知识库 / 向量库 / 长期记忆"]
    A --> E["日志 / 追踪 / 评测集 / 反馈数据"]
    A --> F["Agent 工具调用：邮件、文件、数据库、外部服务"]
    B -.-> L1["泄露：数据抽取、成员推断、复述"]
    C -.-> L2["泄露：供应商留存 / 训练 / 跨境 / 泄露事件"]
    D -.-> L3["泄露：越权检索、嵌入反演、提示注入外泄"]
    E -.-> L4["泄露：日志含 PII、权限过宽、保留过久"]
    F -.-> L5["泄露：被注入后外发数据，见 Agent 安全"]
```

图中：从数据进入到模型 / 系统的每一环都有独立的泄露路径，需要分别治理。

| 泄露点              | 典型问题                                                                                                        | 对策方向                                                            |
| ---------------- | ----------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------- |
| **训练 / 微调数据**    | 个人信息进入权重，可被抽取 / 复述                                                                                          | 去重、PII 清洗、DP、不把敏感数据放进权重                                         |
| **提示与上下文**       | 员工把机密 / 个人信息粘贴到公共聊天工具（三星事件）；应用把整份用户数据拼进提示                                                                   | 数据最小化、DLP、企业版 / 私有部署、政策与培训                                      |
| **第三方 API / 云**  | 数据被供应商留存、人工审核、用于训练、跨境                                                                                       | 合同（零保留 / 不训练）、区域部署、私有化，见 [私有化部署方案](1050_LM_Deploy_OnPremise.md) |
| **RAG / 知识库**    | 越权检索（A 用户看到 B 的文档）、敏感文档被索引                                                                                  | 检索层 ACL、分级与脱敏，见 [知识库构建流程](1082_LM_RAG_KnowledgeBase.md)         |
| **向量库 / 嵌入**     | 嵌入可被反演还原原文（Vec2Text）；向量库未加密                                                                                 | 按敏感数据对待：加密、访问控制、必要时嵌入扰动                                         |
| **长期记忆 / 个性化**   | 记住不该记的敏感信息；跨用户串扰                                                                                            | 用户可控 / 可删、租户隔离，见 [长期记忆与个性化](1096_LM_Agent_LongTermMemory.md)    |
| **日志 / 追踪 / 分析** | 日志含完整提示与响应（含 PII）；日志系统权限过宽、保留过久                                                                             | 脱敏、采样、分级保留，见 [可观测 日志指标追踪](1058_LM_Deploy_Observability.md)      |
| **评测与标注**        | 把真实用户数据发给众包 / 评审模型                                                                                          | 脱敏、合同、合规                                                        |
| **Agent / 工具**   | 提示注入诱导外发数据；混淆代理越权，见 [Agent 安全](1095_LM_Agent_Security.md)                                                   | 最小权限、外联限制                                                       |
| **缓存 / 侧信道**     | 语义 / 前缀缓存跨租户命中；时间侧信道，见 [语义缓存](1052_LM_Deploy_SemanticCache.md)、[Prefix Cache](1002_LM_Infer_PrefixCache.md) | 租户隔离、加盐                                                         |
| **多模态**          | 图像含人脸 / 证件 / EXIF 位置；语音含声纹                                                                                  | 脱敏 / 模糊化、元数据剥离                                                  |
| **模型本身的越权输出**    | 推断敏感属性（性取向、健康状态）、定位私人照片拍摄地点（Reverse geolocation）                                                            | 拒答策略、评估                                                         |

表中三列：泄露点、典型问题、对策方向。

## 个人信息的识别与处理

### PII 检测与脱敏

  - **类型**：姓名、手机、邮箱、身份证 / 护照、银行卡、地址、IP / 设备 ID、病历、生物特征、账号密码、API 密钥 / 令牌；
  - **方法**：正则 + 校验位（Luhn、身份证校验码）、**NER 模型**（spaCy / Presidio / HanLP /
    自训）、**LLM 识别**（复杂语境）、密钥扫描（detect-secrets / TruffleHog /
    Gitleaks）；
  - **处置**：
      - **掩码（Masking）**：`138****5678`；
      - **泛化**：精确地址 → 城市；
      - **假名化 /
        Tokenization**：以稳定占位符替换（`<PERSON_1>`），**可逆映射存于隔离的保险库**，响应返回时还原——能在使用第三方
        LLM 的同时避免原文外泄；
      - **合成替换**：用相似的假数据替换（保持语义）；
      - **删除**；
  - **注意**：**去标识化 ≠ 匿名化**——能与其他信息重新识别仍属个人信息；

### 数据分类分级

绝密 / 机密 / 内部 / 公开，个人敏感信息单独标记；策略按级别决定可否发给外部模型、是否可进入训练、保留期等。

## 防护体系

| 层              | 措施                                                                                                                                                                   |
| -------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **治理与合规**      | 数据清单与流向图、**DPIA / PIA（个人信息保护影响评估）**、合法性基础（同意 / 合同 / 法定义务）、**数据最小化**、目的限定、保留期限、跨境评估、供应商尽调与 DPA（数据处理协议），见 [合规与监管概览](1160_LM_Safety_Regulation.md)                      |
| **数据层**        | 采集最小化、训练前 PII / 密钥清洗与去重，见 [数据清洗与去重](0921_LM_Train_DataCleaning.md)；合成 / 脱敏数据替代真实数据                                                                                   |
| **训练层**        | 差分隐私训练（DP-SGD / DP-LoRA）、避免过拟合、金丝雀暴露度测试、敏感数据不用于权重（用 RAG + 权限），见 [RAG 与微调的取舍](1084_LM_RAG_VsFineTuning.md)                                                            |
| **推理层**        | 输入 DLP（发往外部前脱敏）、输出 PII 过滤、拒答推断敏感属性、系统提示不含秘密，见 [输出过滤与审核](1157_LM_Safety_OutputModeration.md)、[内容安全与护栏](1164_LM_Safety_Guardrails.md)                                  |
| **架构层**        | **私有化 / 区域部署**、VPC 内模型、机密计算（TEE：Intel TDX / SGX、AMD SEV-SNP、NVIDIA H100 Confidential Computing）使数据"使用中"加密；零保留 API 协议；本地 / 端侧推理，见 [端侧与手机部署](1043_LM_Deploy_Mobile.md) |
| **访问控制**       | RBAC / ABAC、**检索层文档级 ACL**、租户隔离（缓存 / 向量库 / 记忆）、最小权限与短期凭据、审计                                                                                                          |
| **密钥与加密**      | 传输（TLS）与存储加密、密钥管理（KMS）、向量库与日志加密                                                                                                                                      |
| **日志与留存**      | 脱敏、分级保留、访问审计、用户删除请求联动（含向量 / 缓存 / 备份）                                                                                                                                 |
| **Agent / 工具** | 外联白名单、阻断外泄通道（URL / 图片渲染）、人工确认，见 [提示注入与防护](1066_LM_Prompt_Injection.md)                                                                                               |
| **用户权利**       | 知情、查阅、更正、**删除（被遗忘权）**、撤回同意、可携带、拒绝自动化决策；**机器遗忘**仍不成熟，需预先设计"可删除"架构（敏感数据不进权重）                                                                                           |
| **事件响应**       | 泄露检测、通报时限（GDPR 72 小时；中国个保法要求及时通知）、取证、补救                                                                                                                              |

表中两列：层、措施。

### 在使用第三方 LLM API 时（可逆假名化示例）

``` python
# 发送前：PII → 占位符；返回后：占位符 → 原值（映射保存在本地保险库，不出域）
from presidio_analyzer import AnalyzerEngine
from presidio_anonymizer import AnonymizerEngine
analyzer, anonymizer = AnalyzerEngine(), AnonymizerEngine()
def pseudonymize(text, vault):
    results = analyzer.analyze(text=text, language="en")
    for i, r in enumerate(sorted(results, key=lambda r: -r.start)):
        token = f"<{r.entity_type}_{len(vault)}>"; vault[token] = text[r.start:r.end]
        text = text[:r.start] + token + text[r.end:]
    return text
safe_prompt = pseudonymize(user_text, vault := {})
reply = llm(safe_prompt)
for token, raw in vault.items(): reply = reply.replace(token, raw)          # 仅在本地还原
```

## 隐私增强技术（PETs）

| 技术                     | 说明                       | 成熟度 / 取舍                    |
| ---------------------- | ------------------------ | --------------------------- |
| **差分隐私（DP）**           | 给训练 / 统计加噪，提供数学保证        | 效用损失；微调可行                   |
| **联邦学习（FL）**           | 数据不出本地，仅上传梯度 / 更新        | 通信与异构挑战；梯度仍可能泄露，需安全聚合 + DP  |
| **机密计算（TEE）**          | 硬件隔离的可信执行环境，保护使用中数据与模型权重 | 已可用于 LLM 推理（GPU 机密计算），有性能开销 |
| **同态加密 / 多方安全计算（MPC）** | 在密文上计算                   | **对大模型开销极高**，目前多用于小规模或部分算子  |
| **合成数据**               | 生成统计相似的假数据               | 需验证不泄露原始记录（可能记忆）            |
| **端侧 / 本地推理**          | 数据不出设备                   | 受算力限制                       |
| **可信聚合 / 私有信息检索（PIR）** | 隐藏查询内容                   | 研究与专用场景                     |

表中三列：技术、说明、成熟度 / 取舍。

## 评估隐私风险

  - **盘点**：数据类型、来源、流向、第三方、保留期（数据流图）；
  - **技术测试**：抽取与 MIA 评估、PII 泄露率、越权检索测试、日志审计、红队，见
    [安全评测基准](1159_LM_Safety_Benchmarks.md)、[红队测试与越狱](1163_LM_Safety_RedTeam.md)；
  - **情境完整性（Contextual Integrity）评估**：PrivacyLens / ConfAIde——Agent
    是否在**不恰当的情境**分享信息（如把病情告诉雇主）；
  - **合规审计**：DPIA、供应商评估、权限复核；
  - 度量：PII 命中率 / 漏检率、脱敏后可用性、抽取成功率（金丝雀暴露度）、越权事件数、响应时限达成率。

## 实践清单

  - [ ] 画出**数据流图**，标注 PII 与第三方；
  - [ ] 默认**不把敏感数据发给不受控的外部模型**；必须时脱敏 / 假名化 + 合同保障（零保留、不训练、区域）；
  - [ ] 训练 / 微调前清洗 PII 与密钥，**敏感知识外置到 RAG + 权限**；
  - [ ] RAG **检索层强制 ACL**，向量库 / 日志 / 缓存加密与租户隔离；
  - [ ] 日志**脱敏、采样、短留存**，访问审计；
  - [ ] 长期记忆**可见、可编辑、可删、可关闭**；
  - [ ] Agent 外联白名单 + 高危动作确认；
  - [ ] 用户权利请求（查阅 / 删除）有**可执行流程**（含向量与备份）；
  - [ ] DPIA / 供应商尽调 / 跨境评估已完成并归档；
  - [ ] 事件响应预案与演练；
  - [ ] 员工培训与使用政策（哪些数据能进 AI 工具）。

## Reference

  - [Extracting Training Data from Large Language
    Models](https://arxiv.org/abs/2012.07805)
  - [What Does it Mean for a Language Model to Preserve
    Privacy?](https://arxiv.org/abs/2202.05520)
  - [Can LLMs Keep a Secret? Testing Privacy Implications of LLMs via
    Contextual Integrity (ConfAIde)](https://arxiv.org/abs/2310.17884) /
    [PrivacyLens](https://arxiv.org/abs/2409.00138)
  - [Text Embeddings Reveal (Almost) As Much As Text
    (Vec2Text)](https://arxiv.org/abs/2310.06816)
  - [Microsoft Presidio](https://github.com/microsoft/presidio)
  - [个人信息保护法](https://www.npc.gov.cn/npc/c2/c30834/202108/t20210820_313088.html)
    / [GDPR](https://gdpr-info.eu/)
  - [NIST Privacy Framework](https://www.nist.gov/privacy-framework)
