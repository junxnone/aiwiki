-----

| Title     | LM App PromptModelManagement                           |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-02T12:05:57Z`                                 |
| Updated @ | `2026-12-02T12:05:57Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1111) |

-----

# 提示词与模型管理

大模型应用里，**提示词、模型版本、采样参数、工具定义**共同决定行为。把它们当作**受管理的配置资产**——有注册表、版本、环境、审批与回滚——才能稳定迭代。属于
[LM RoadMap](0858_LM_RoadMap.md)，模板细节见
[提示词模板与版本管理](1065_LM_Prompt_Templates.md)，总览见
[LLMOps 概览](1110_LM_App_LLMOps.md)。

## 管理对象

| 资产             | 内容                                       | 变更风险              |
| -------------- | ---------------------------------------- | ----------------- |
| **提示词**        | 系统提示、模板、少样本示例、输出 schema                  | 高：改一句影响全局行为       |
| **模型引用**       | 供应商、模型名、版本 / 快照、端点                       | 高：模型升级会改变行为、延迟、成本 |
| **生成参数**       | temperature、top\_p、max\_tokens、stop、seed | 中                 |
| **工具 / 函数定义**  | 名称、描述、参数 schema                          | 中高：影响调用准确性        |
| **检索配置**       | 索引版本、嵌入模型、切分、Top-k、重排器                   | 高：影响所有 RAG 回答     |
| **护栏策略**       | 过滤规则、拒答策略、分类器                            | 高（安全）             |
| **评测集**        | 数据与评分器                                   | 影响决策              |
| **适配器 / 微调权重** | LoRA 等                                   | 高                 |

表中三列：资产、内容、变更风险。

## 模型管理（Model Registry）

### 注册表应记录

  - **标识**：内部名称（`support-chat-v3`）→ 映射到具体供应商 / 模型 / 版本（逻辑名与物理名解耦，便于切换）；
  - **来源与许可证**：基座、训练数据声明、许可条款，见
    [模型卡与许可证](0880_LM_Intro_ModelCardLicense.md)；
  - **能力与限制**：上下文长度、是否支持工具 / 多模态 / 结构化输出；
  - **评测结果**：在你的评测集与安全集上的指标、成本、延迟；
  - **部署信息**：硬件、引擎、量化、并发容量，见 [GPU
    选型与成本](1042_LM_Deploy_GPUSelection.md)；
  - **状态**：候选 / 灰度 / 生产 / 弃用，负责人与审批记录；
  - **哈希 / 完整性**（自托管权重）：见 [模型文件格式 safetensors
    GGUF](1047_LM_Deploy_FileFormats.md)。

### API 模型的版本问题

  - 使用**固定快照**（如 `model-2025-06-01`）而非"最新别名"，避免静默升级导致回归；
  - 关注**弃用公告**，提前评测迁移（新模型常需要重调提示）；
  - 为关键流程配置**备用模型**（故障 / 限流回退），见
    [多模型路由](1055_LM_Deploy_ModelRouting.md)；
  - 多供应商抽象（网关），避免锁定。

## 提示词管理

### 存放与版本

| 方式                                                                      | 优点                                                 | 缺点                  |
| ----------------------------------------------------------------------- | -------------------------------------------------- | ------------------- |
| **代码仓库（Git）**                                                           | 与代码同评审、同发布，可追溯                                     | 非工程人员修改门槛高；发布需走代码流程 |
| **提示管理平台（Langfuse / LangSmith / PromptLayer / Humanloop / Braintrust）** | 可视化编辑、版本、标签（`production`）、在线回放、非技术人员可用；**不发版即可更新** | 需额外依赖；要防止无评测上线      |
| **配置中心 / 数据库**                                                          | 运行时热更新、灰度                                          | 需自建版本、审批、评测链路       |
| **混合**：Git 为源，CI 同步到平台                                                  | 兼顾治理与便利                                            | 流程复杂                |

表中三列：方式、优点、缺点。

### 版本与环境

  - 每次变更产生**不可变版本号**（v12），应用通过**别名 /
    标签**（`production`、`staging`）引用，切换标签即发布 /
    回滚；
  - **环境隔离**：dev / staging / prod 各自标签，生产版本需通过评测门禁；
  - **提示 + 模型 + 参数**作为\*\*一个"发布单元"\*\*一起评测与发布（换模型必须重测提示）；
  - 日志与追踪中记录 `prompt_version`、`model_version`，问题可定位、可复现，见 [可观测
    日志指标追踪](1058_LM_Deploy_Observability.md)。

### 变更流程

``` mermaid
flowchart LR
    E["编辑提示 / 切换模型"] --> T["离线评测：回归集 + 安全集 + 成本延迟"] --> R["评审（产品 / 领域 / 安全）"] --> A["批准，打 staging 标签"] --> C["灰度：1% → 25% → 100%"] --> M["监控指标"]
    M -- "异常" --> B["一键回滚到上一标签"]
```

图中：任何提示或模型变更都走"评测 → 评审 → 灰度 → 监控 → 回滚"流程，见
[灰度与回滚](1054_LM_Deploy_Canary.md)、[提示词评测与回归](1072_LM_Prompt_Evaluation.md)。

## 访问控制与审计

  - **谁能改**：生产提示 / 模型切换需审批（RBAC）；
  - **变更记录**：谁、何时、改了什么、为什么、评测结果；
  - **密钥管理**：模型 API Key 放密钥库、按环境 / 团队隔离、定期轮换、**不要写进提示或前端**；
  - **配额与预算**：按团队 / 项目设限，见 [计费与限流](1053_LM_Deploy_RateLimit.md)；
  - **数据策略**：哪些数据可发给哪个供应商（分级），敏感请求只走私有模型，见
    [私有化部署方案](1050_LM_Deploy_OnPremise.md)。

## 模型选择与升级流程

1.  **候选清单**：按能力 / 成本 / 延迟 / 许可 / 数据合规筛选；
2.  **在你的评测集上对比**（不要只看公开榜）：质量、格式合规、安全、延迟、成本；
3.  **提示适配**：新模型常需调整提示；用自动化优化（DSPy）辅助；
4.  **灰度**：影子流量对比 → 小流量 → 全量；
5.  **监控**：质量代理、成本、拒答率；
6.  **保留回退**：旧模型在观察期保持可用；
7.  **文档化**：选择理由与评测报告入注册表。

## 成本与治理视角

  - 逻辑名 → 路由策略（简单请求小模型，复杂请求大模型），见
    [成本优化与削峰](1059_LM_Deploy_CostOptimization.md)；
  - 成本按 `prompt_version / model / tenant` 归因；
  - **影子 IT 防治**：团队私自接入不同模型 / 密钥 → 统一网关与审批；
  - 定期审计：未使用的提示 / 模型清理，弃用模型迁移计划。

## 常见陷阱

1.  使用 `latest` 别名，模型静默升级导致线上回归；
2.  提示改了不重评测；
3.  提示与模型分别版本，却没有绑定评测，难以定位变化来源；
4.  提示平台与代码仓库各改各的，出现"线上版本与代码不一致"；
5.  API Key 泄露（写入前端 / 提示 / 日志）；
6.  缺乏回滚机制，线上出问题只能紧急改代码；
7.  弃用模型被动迁移，来不及评测。

## 工具

  - 提示管理 /
    实验：**Langfuse、LangSmith、PromptLayer、Humanloop、Braintrust、Pezzo、Agenta、MLflow
    Prompt Registry、W\&B Weave**；
  - 网关：**LiteLLM、Portkey、OpenRouter、Higress、Kong AI Gateway**；
  - 配置：Git + CI、Consul / Nacos / Apollo、Feature
    Flag（LaunchDarkly、GrowthBook）；
  - 模型注册：MLflow Model Registry、Hugging Face Hub 私有仓库、OCI Registry。

## Reference

  - [Langfuse: Prompt
    Management](https://langfuse.com/docs/prompts/get-started)
  - [MLflow Prompt
    Registry](https://mlflow.org/docs/latest/genai/prompt-registry/)
  - [Portkey / LiteLLM
    Gateway](https://docs.litellm.ai/docs/simple_proxy)
  - [OpenAI: Model
    deprecations](https://platform.openai.com/docs/deprecations)
  - [Anthropic: Model
    deprecations](https://docs.anthropic.com/en/docs/about-claude/model-deprecations)
