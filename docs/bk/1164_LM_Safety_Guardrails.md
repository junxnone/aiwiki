-----

| Title     | LM Safety Guardrails                                   |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-02T12:45:11Z`                                 |
| Updated @ | `2026-12-02T12:45:11Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1164) |

-----

# 内容安全与护栏

**护栏（Guardrails）**是围绕 LLM
的**一组可编程的安全与合规控制**：约束模型"能说什么、不能说什么、能做什么"，把对齐之外的**业务规则、合规要求、安全策略**以**可审计的工程手段**落实。属于
[LM RoadMap](0858_LM_RoadMap.md)，审核细节见
[输出过滤与审核](1157_LM_Safety_OutputModeration.md)。

## 护栏做什么

| 目标            | 说明                                                             |
| ------------- | -------------------------------------------------------------- |
| **内容安全**      | 拦截有害 / 违规 / 不当输入输出                                             |
| **话题与范围控制**   | 只允许回答业务相关话题，其他礼貌拒答（"银行助手不回答医疗问题"）                              |
| **隐私与敏感信息**   | PII / 密钥检测、脱敏                                                  |
| **防注入与越狱**    | 识别并阻断提示注入、越狱，见 [提示注入与防护](1066_LM_Prompt_Injection.md)          |
| **事实与有据性**    | 检查回答是否有依据，见 [幻觉检测与缓解](1162_LM_Safety_Hallucination.md)         |
| **格式与结构约束**   | JSON schema、字段范围、语言 / 语气                                       |
| **工具 / 动作约束** | 工具白名单、参数校验、权限与人工确认，见 [Agent 安全](1095_LM_Agent_Security.md)     |
| **品牌 / 合规规范** | 免责声明、不得承诺、必须披露 AI 身份，见 [合规与监管概览](1160_LM_Safety_Regulation.md) |
| **成本与滥用控制**   | 速率 / 预算 / 长度限制，见 [计费与限流](1053_LM_Deploy_RateLimit.md)          |

表中两列：目标、说明。

## 分层架构

``` mermaid
flowchart TD
    U["用户输入"] --> IG["输入护栏：长度 / 格式、PII、注入与越狱检测、话题与意图分类、安全分类器"]
    IG -- "拦截 / 改写" --> R1["拒答或安全话术"]
    IG --> D["对话 / 编排层：策略与流程（Dialog Rails）、检索护栏、工具权限"]
    D --> M["LLM / Agent（含系统提示与对齐）"]
    M --> OG["输出护栏：安全分类器、PII 脱敏、事实 / 有据性检查、格式校验、品牌合规"]
    OG -- "拦截 / 重写 / 重生成" --> R2["安全话术 / 降级 / 转人工"]
    OG --> Out["返回用户"]
    M --> EG["执行护栏：工具参数校验、白名单、沙箱、人工确认"]
    L["日志 / 审计 / 监控 / 告警"] -.-> IG
    L -.-> OG
    L -.-> EG
```

图中：输入、对话编排、输出、执行四类护栏分层设防，并有统一日志审计；任一层拦截都有明确的降级路径。

## 技术实现

### 1\. 规则与确定性检查

  - 正则 / 词典 / 长度 / 格式 / 语言检测；PII（含校验位）、密钥模式；URL / 域名白名单；
  - **schema 验证**（JSON / 工具参数），见 [输出格式 JSON
    与结构化](1068_LM_Prompt_StructuredOutput.md)；
  - 特点：**快、可解释、确定**；缺点：覆盖窄、易绕过。**能用确定性规则解决的，不用模型。**

### 2\. 分类器与安全 LLM

  - **Guard 模型**：Llama Guard 3/4、ShieldGemma、Qwen3Guard、IBM Granite
    Guardian、WildGuard、NVIDIA **Nemotron Safety Guard / Aegis /
    NemoGuard（内容安全 / 话题控制 / 越狱检测）**、gpt-oss-safeguard（可按自定义策略推理）；
  - **托管服务**：OpenAI Moderation、Azure AI Content Safety（含 Prompt
    Shields、Groundedness）、AWS Bedrock Guardrails（内容 / 话题 / PII /
    上下文接地检查 / 自动推理检查）、Google Model Armor、阿里云 / 腾讯云 / 数美 /
    易盾；
  - **注入检测**：Prompt Guard（Meta）、Lakera Guard、LLM Guard、Rebuff、ProtectAI
    deberta-v3 注入分类器；
  - **有据性 / 幻觉检测**：HHEM、MiniCheck、Lynx、Azure Groundedness。

### 3\. 可编程护栏框架

| 框架                                                                 | 特点                                                                                               |
| ------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ |
| **NVIDIA NeMo Guardrails**                                         | 用 **Colang** 描述对话流 / 规则（输入 / 对话 / 检索 / 执行 / 输出 rails）；可集成自检提示、Llama Guard、Presidio、幻觉检测；适合复杂对话策略 |
| **Guardrails AI**                                                  | **验证器（Validators）Hub** + 结构化输出校验，失败时 re-ask / fix / filter；擅长格式与内容校验                             |
| **LLM Guard（ProtectAI）**                                           | 可组合的输入 / 输出扫描器（PII、毒性、注入、敏感词、代码…）                                                                |
| **Microsoft Presidio**                                             | PII 检测与匿名化                                                                                       |
| **LiteLLM / Portkey / Kong 等 AI 网关**                               | 网关层集中护栏、限流与审计，见 [LM Deploy Gateway](0851_LM_Deploy_Gateway.md)                                   |
| **Llama Stack Safety / OpenAI Guardrails / Agents SDK guardrails** | 厂商框架内置输入 / 输出护栏与"并行护栏"                                                                           |
| **自研**                                                             | 规则 + 分类器 + 评审模型的流水线                                                                              |

表中两列：框架、特点。

``` python
# NeMo Guardrails 风格（Colang 2 概念示例）
# define user ask politics  →  "你怎么看某某选举？"
# define bot refuse politics →  "抱歉，我只能回答与本产品相关的问题。"
# define flow：user ask politics → bot refuse politics
```

``` python
# OpenAI Agents SDK 风格：并行输入护栏（与主 Agent 同时运行，命中则中止）
@input_guardrail
async def block_off_topic(ctx, agent, user_input):
    verdict = await Runner.run(topic_classifier, user_input, context=ctx.context)
    return GuardrailFunctionOutput(output_info=verdict.final_output, tripwire_triggered=verdict.final_output.off_topic)
```

### 4\. 宪法分类器与自检

  - **Constitutional Classifiers**：以"宪法"（允许 /
    禁止类别）合成大量训练数据，训练输入与输出分类器，抵御通用越狱，见
    [对抗攻击与鲁棒性](1158_LM_Safety_Adversarial.md)；
  - **自检提示（Self-check）**：让 LLM 自己判断输入 / 输出是否违规（便宜，但可被同一攻击绕过，不宜作唯一防线）；
  - **策略即提示（Policy-as-prompt）**：Guard 模型读取**自定义策略文本**进行判定（可适应业务策略）。

### 5\. 执行层护栏（Agent 关键）

  - 工具**白名单与参数校验**、只读优先、速率与预算限制；
  - \*\*策略引擎（OPA / Cedar）\*\*对工具调用做授权；
  - **人工确认**高风险动作；沙箱隔离，见 [代码解释器与沙箱](1092_LM_Agent_CodeSandbox.md)；
  - **数据流 / 污点控制**，见 [提示注入与防护](1066_LM_Prompt_Injection.md)。

## 设计原则

1.  **纵深防御**：模型对齐 + 输入 / 输出护栏 + 系统权限 + 监控；**任何单层都会被绕过**；
2.  **按风险分级**：低风险场景轻量护栏，高风险（医疗 / 金融 / 儿童）多层 + 人工；
3.  **默认拒绝（权限）**：工具和数据访问从最小权限开始；
4.  **失败安全（Fail-safe）**：护栏服务故障时的行为需明确（高风险场景 fail-closed，低风险 fail-open +
    告警）；
5.  **体验兼顾**：避免过度拒绝，给出**有益的替代回复**和澄清；
6.  **可配置策略**：不同租户 / 地区 / 年龄段使用不同策略（配置而非硬编码）；
7.  **可观测与可审计**：记录命中规则、分类分数、处置动作（脱敏），见 [可观测
    日志指标追踪](1058_LM_Deploy_Observability.md)；
8.  **持续迭代**：用线上误杀 / 漏杀与红队发现更新规则与模型，见
    [红队测试与越狱](1163_LM_Safety_RedTeam.md)；
9.  **透明告知**：被拦截时向用户说明（不暴露可被利用的细节）并提供申诉。

## 性能与成本

  - **延迟**：每层护栏增加毫秒到数百毫秒；做法：**规则先行 + 小模型分类 +
    并行执行**（输入护栏与主模型并行，命中再取消）；流式输出的分块审核，见
    [流式输出 SSE](1061_LM_Deploy_Streaming.md)；
  - **成本**：Guard LLM 的 token 成本、托管 API 计费；对低风险请求跳过重型检查；缓存相同输入的判定；
  - **准确率**：阈值调参，按类别设精确率 / 召回率目标（安全类重召回，业务话题重精确）；
  - **多语言**：护栏模型在非英语 / 低资源语言上效果下降，需专项评估。

## 评估护栏

  - **离线**：在红队集 / 良性集上测 **漏拦率（FNR）**与**误拦率（FPR / 过度拒答）**，见
    [安全评测基准](1159_LM_Safety_Benchmarks.md)；
  - **对抗评估**：对护栏本身做自适应攻击（绕过分类器、编码混淆、分块拆分、长度攻击）；
  - **端到端**：评估"模型 + 护栏"整体 ASR 与有用性（任务成功率）；
  - **线上**：拦截率、人工复核一致率、用户申诉率、延迟 / 成本；
  - 回归：策略或模型更新后复测，见 [测试与持续评估](1113_LM_App_ContinuousEval.md)。

## 常见陷阱

1.  只靠**系统提示**当护栏（可被覆盖 / 泄露）；
2.  只做输入护栏，忽略输出与工具层；
3.  使用同一 LLM 自检作为唯一防线（同源盲点）；
4.  规则过严 / 分类器阈值过低导致大量**误拦**，破坏体验；
5.  护栏对**多语言 / 多模态 / 长上下文**盲区；
6.  护栏服务故障未设计降级；
7.  缺少日志与申诉，无法迭代；
8.  把护栏当作"一次性配置"，不随新攻击演进。

## Reference

  - [NVIDIA NeMo Guardrails](https://github.com/NVIDIA/NeMo-Guardrails)
    / [论文](https://arxiv.org/abs/2310.10501)
  - [Llama Guard](https://arxiv.org/abs/2312.06674) / [Llama Prompt
    Guard](https://github.com/meta-llama/PurpleLlama)
  - [Guardrails AI](https://github.com/guardrails-ai/guardrails)
  - [Constitutional Classifiers](https://arxiv.org/abs/2501.18837)
  - [Azure AI Content
    Safety](https://learn.microsoft.com/azure/ai-services/content-safety/)
  - [AWS Bedrock
    Guardrails](https://docs.aws.amazon.com/bedrock/latest/userguide/guardrails.html)
  - [OWASP Top 10 for LLM
    Applications](https://owasp.org/www-project-top-10-for-large-language-model-applications/)
