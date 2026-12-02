---
Title | LM Safety ModelStealing
-- | --
Created @ | `2026-12-02T12:39:09Z`
Updated @| `2026-12-02T12:39:09Z`
Labels | ``
Edit @| [here](https://github.com/junxnone/aiwiki/issues/1156)

---
# 模型窃取

**模型窃取（Model Stealing / Extraction）**：攻击者通过**查询 API** 复制目标模型的能力或参数，绕过训练成本与许可限制。商业模型的训练花费数百万至数亿美元，窃取威胁其**知识产权与竞争力**，也为后续攻击（对抗样本、越狱迁移）提供白盒替身。属于 [LM RoadMap](0858_LM_RoadMap.md)，相关见 [蒸馏小模型实战](1036_MO_KD_LLM_Practice.md)。

## 攻击类型

类型 | 目标 | 需要
-- | -- | --
**功能窃取 / 模型蒸馏式窃取** | 训练一个**行为相近**的替身模型 | 大量 API 查询（输入—输出对）
**参数 / 架构提取** | 恢复部分权重、维度、隐藏层大小 | 能获取 logits / logprobs 的 API
**超参 / 结构窃取** | 层数、词表、激活、训练细节 | 侧信道 / 行为探测
**提示窃取（Prompt Stealing）** | 套取系统提示 / 精调提示 | 对话交互，见 [提示注入与防护](1066_LM_Prompt_Injection.md)
**训练数据 / 能力抽取** | 提取专有数据中的知识 | 见 [成员推断与数据抽取](1154_LM_Safety_MembershipInference.md)
**侧信道（时间 / 缓存 / 资源）窃取** | 通过延迟 / 缓存命中推断架构或他人提示 | 共享基础设施

表中三列：类型、目标、需要。

## 功能窃取：蒸馏式

攻击者用目标模型当"教师"：

```mermaid
flowchart LR
    Q["构造多样查询（真实 / 合成 / 自适应）"] --> T["目标模型 API：返回文本 / logprobs"] --> D["收集输入—输出对"] --> S["微调开源学生模型（SFT / 蒸馏）"] --> R["复制出能力接近的替身模型"]
```

图中：攻击者不需要访问权重，只靠大量查询得到训练数据，即"黑盒知识蒸馏"。

事实与例子：

- **Alpaca / Vicuna** 等早期开源模型使用 GPT 输出训练，成为蒸馏的"合法与否"争议案例；
- 研究表明 **几万到几十万条查询**即可让学生在目标任务上逼近教师（尤其专用任务），"模仿 ≠ 全面复制"，学生**风格像、深层能力有差距**（"False Promise of Imitating Proprietary LLMs"），见 [蒸馏式对齐](0985_LM_FT_DistillAlignment.md)；
- **推理模型的思维链**：展示完整 CoT 会使推理能力更易被蒸馏（R1 蒸馏数据 80 万条），**部分厂商因此隐藏 / 摘要思维链**；
- 白盒替身用于**迁移攻击**（在替身上生成对抗后缀 / 越狱，迁移到目标模型，如 GCG），见 [对抗攻击与鲁棒性](1158_LM_Safety_Adversarial.md)。

## 参数提取：从 logits 恢复最后一层

**Carlini 等（2024）"Stealing Part of a Production Language Model"**：仅通过 API 的 logit-bias / logprobs，**恢复了 OpenAI Ada / Babbage 的嵌入投影层（最后一层）及隐藏维度**，成本不足 \$20。

原理：输出 logits 位于低维子空间：

$$
\text{logits}=W\,h,\qquad W\in\mathbb{R}^{V\times d},\ h\in\mathbb{R}^{d},\ d\ll V
$$

其中：$V$ 是词表大小（数万至数十万）；$d$ 是隐藏维度；$W$ 是输出投影矩阵；每次查询得到的 logits 向量都落在 $W$ 的列空间内（秩 $\le d$）。收集足够多查询的 logits 矩阵，做**奇异值分解（SVD）**，奇异值的"断崖"位置即隐藏维度 $d$，对应的奇异向量张成 $W$ 的列空间（可恢复到一个线性变换的精度）。

厂商随后**修改 API**（限制 logit-bias 与 logprobs 的组合）作为缓解。结论：**暴露 logprobs / logit-bias 会泄露结构信息**。

## 其他窃取与侧信道

- **架构探测**：通过 tokenizer 行为（词表 / 分词特性）、响应延迟、最大上下文、特殊 token 推断模型家族；
- **提示缓存时间侧信道**：共享前缀缓存使命中请求更快，攻击者可探测"他人是否用过某前缀"，推测其他租户提示（**Prompt Leaking via Timing**），见 [Prefix Cache](1002_LM_Infer_PrefixCache.md)；
- **推测解码 / 批处理侧信道**：输出 token 的时间 / 包大小泄露内容（"Whisper Leak"：流式加密流量的包长度推断对话主题）；
- **MoE 路由侧信道**：专家路由模式泄露输入信息；
- **硬件侧信道**：GPU 功耗 / 缓存等（共享云场景）。

## 检测与防御

层 | 措施 | 说明
-- | -- | --
**API 设计** | 不暴露（或限制）**logprobs / logit-bias / 完整 logits**；返回 Top-k 并加噪 / 量化；限制最大 `n` | 直接阻断参数提取
**速率与配额** | 限速、日 / 月配额、并发限制、昂贵查询（长输出）计费；KYC 与风控 | 增加窃取成本
**行为检测** | 识别**异常查询模式**：大量系统化 / 合成多样查询、覆盖输入空间、高相似提示批量、多账号协同；按账号 / IP / 设备关联分析 | 触发限流 / 封禁
**输出扰动** | 对 logits / 概率加噪、截断精度、"毒化"输出（在不影响用户体验的前提下嵌入可检测扰动，使被蒸馏的学生带有标记） | 影响蒸馏质量，有取舍
**隐藏思维链 / 仅给摘要** | 减少推理轨迹被蒸馏 | 影响透明度与可调试性
**水印 / 指纹** | 在输出中嵌入统计水印；对学生模型做**水印残留检测**，证明其由本模型蒸馏而来（"Radioactivity"：被水印文本训练的模型会遗留可检测信号），见 [水印与生成内容检测](1167_LM_Safety_Watermark.md) | 取证与追责
**模型指纹 / 所有权验证** | 在权重 / 行为中植入可验证标记（后门式指纹、Instructional Fingerprinting），事后检验疑似盗版 | 法律证据
**服务条款与法律** | 禁止用输出训练竞争模型；违规封号 / 追责；许可证条款，见 [模型卡与许可证](0880_LM_Intro_ModelCardLicense.md) | 威慑；跨境执行难
**权重保护（部署侧）** | 权重**不外发**；本地 / 私有化部署的模型加密、TEE（机密计算）、许可证管理、反调试 | 对边缘 / 私有部署尤其重要，见 [私有化部署方案](1050_LM_Deploy_OnPremise.md)、[端侧与手机部署](1043_LM_Deploy_Mobile.md)
**多租户隔离** | 缓存按租户隔离或加盐，消除时间侧信道，见 [语义缓存](1052_LM_Deploy_SemanticCache.md)

表中三列：层、措施、说明。

## 自己的权重外发时（开源 / 端侧）

- 开源权重**无法防止被复制**，靠**许可证**约束；
- 端侧模型易被提取：量化 + 加密存储、绑定设备、运行时解密 + TEE、混淆，但不能完全阻止；
- 基于**可验证水印 / 指纹**取证侵权。

## 评估窃取风险

1. **红队模拟**：用公开 / 合成查询对自家 API 做蒸馏，度量学生与教师在**目标任务上的保真度**与所需查询量 / 成本；
2. 评估 API 是否泄露 logprobs 等结构信息（尝试 SVD 维度恢复）；
3. 监控检测规则的**召回与误伤**（防止误封合法高频用户）；
4. 对比"查询成本 vs 自己训练成本"，估算窃取的经济可行性；
5. 将窃取场景纳入发布前威胁建模，见 [红队测试与越狱](1163_LM_Safety_RedTeam.md)。

## 合规与伦理

- "蒸馏闭源模型输出"是否构成侵权 / 违约，取决于**服务条款与适用法律**，业界与监管仍在演化；
- 使用第三方模型输出训练前**核对条款**，见 [蒸馏式对齐](0985_LM_FT_DistillAlignment.md)；
- 出口管制与"模型权重"保护：前沿模型权重被视为国家安全相关资产（如 Anthropic RSP 的安全级别要求）。

## 实践建议

1. **不暴露原始 logits**；若必须提供 logprobs，限制 Top-k 与精度，并对敏感组合收紧；
2. 做**账号级异常检测 + 动态限流**；
3. **隔离多租户缓存**与时间特征，见 [Prefix Cache](1002_LM_Infer_PrefixCache.md)；
4. 对高价值输出**加水印**，保留取证能力；
5. 条款明确禁止蒸馏竞品，保留执行手段；
6. 部署到不可信环境时使用**加密 + TEE + 许可证**；
7. 威胁建模与定期红队演练。

## Reference

- [Stealing Part of a Production Language Model](https://arxiv.org/abs/2403.06634)
- [Stealing Machine Learning Models via Prediction APIs](https://arxiv.org/abs/1609.02943)
- [The False Promise of Imitating Proprietary LLMs](https://arxiv.org/abs/2305.15717)
- [Radioactive data: tracing through training](https://arxiv.org/abs/2002.00937)
- [Auditing Prompt Caching in Language Model APIs](https://arxiv.org/abs/2502.07776)
- [Model Extraction Attacks and Defenses: A Survey](https://arxiv.org/abs/2305.11222)

