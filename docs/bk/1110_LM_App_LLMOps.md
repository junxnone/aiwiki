-----

| Title     | LM App LLMOps                                          |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-02T12:05:54Z`                                 |
| Updated @ | `2026-12-02T12:05:54Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1110) |

-----

# LLMOps 概览

**LLMOps** 是针对大模型应用的 **MLOps**：覆盖从**开发、评测、部署到监控与迭代**的全生命周期。与传统 MLOps
相比，重点从"训练与特征"转向**提示、检索、评测、成本与安全**。属于 [LM
RoadMap](0858_LM_RoadMap.md)，生命周期总览见 [LM
Lifecycle](0817_LM_Lifecycle.md)。

## 与 MLOps 的差异

| 维度       | 传统 MLOps      | LLMOps                            |
| -------- | ------------- | --------------------------------- |
| **核心资产** | 特征、模型、训练管线    | **提示、检索索引 / 知识库、评测集、基座模型、适配器**    |
| **模型来源** | 自训为主          | **大量使用现成基座**（API / 开源），微调为可选      |
| **迭代单位** | 模型重训          | **提示 / 检索 / 工具 / 模型选择**的快速迭代      |
| **评估**   | 指标明确（准确率、AUC） | **开放式输出**，需 LLM-Judge、人工、业务指标     |
| **主要成本** | 训练算力          | **推理 token 成本**                   |
| **风险**   | 偏差、漂移         | **幻觉、提示注入、数据泄露、有害内容**             |
| **可观测**  | 特征 / 预测漂移     | **提示 / 响应追踪、token 与成本、质量评分、用户反馈** |

表中三列：维度、传统 MLOps、LLMOps。

## 生命周期

``` mermaid
flowchart LR
    A["1 需求与可行性"] --> B["2 原型：提示 / RAG / 工具"] --> C["3 评测集与基线"] --> D["4 优化：提示 / 检索 / 微调 / 模型选型"] --> E["5 部署：网关 / 灰度 / 扩缩"] --> F["6 监控与评估：追踪 / 反馈 / 漂移"] --> G["7 迭代与治理"]
    G --> B
```

图中：这是一个持续循环——线上数据驱动下一轮迭代；评测集是贯穿各阶段的"北极星"。

### 1\. 开发与实验

  - 版本化**提示 / 模板**，见 [提示词模板与版本管理](1065_LM_Prompt_Templates.md)；
  - **实验跟踪**：每次实验记录（模型、提示版本、参数、数据集、指标、成本），工具：Langfuse、LangSmith、MLflow、W\&B、Braintrust；
  - 数据集管理：评测集 / 微调集的版本与血缘。

### 2\. 评测

  - **离线评测 + CI 门禁**，见
    [提示词评测与回归](1072_LM_Prompt_Evaluation.md)、[测试与持续评估](1113_LM_App_ContinuousEval.md)；
  - 红队与安全评测，见 [红队测试与越狱](1163_LM_Safety_RedTeam.md)。

### 3\. 部署与发布

  - **模型网关**：统一接口、路由、限流、缓存、回退，见
    [多模型路由](1055_LM_Deploy_ModelRouting.md)、[API 兼容 OpenAI
    接口](1060_LM_Deploy_OpenAIAPI.md)；
  - 自托管推理，见 [推理引擎选型](1021_LM_Infer_EngineSelection.md)、[LM Deploy
    Kubernetes](0850_LM_Deploy_Kubernetes.md)；
  - **灰度 / A-B / 回滚**，见 [灰度与回滚](1054_LM_Deploy_Canary.md)、[A/B
    测试](1056_LM_Deploy_ABTest.md)；
  - 配置与密钥管理；环境分级（dev / staging / prod）。

### 4\. 监控与运营

  - 追踪、指标、日志、成本，见 [应用评测与观测](1102_LM_App_Observability.md)、[可观测
    日志指标追踪](1058_LM_Deploy_Observability.md)；
  - 在线评估与用户反馈，见 [日志与用户反馈闭环](1114_LM_App_FeedbackLoop.md)；
  - 成本与容量，见 [成本延迟优化](1112_LM_App_CostLatency.md)、[SLA
    与容量规划](1057_LM_Deploy_SLA.md)。

### 5\. 治理与合规

  - **模型 / 提示 / 数据的注册与审批**，见
    [提示词与模型管理](1111_LM_App_PromptModelManagement.md)；
  - 数据隐私、日志保留、访问控制，见 [隐私与数据泄露](1165_LM_Safety_Privacy.md)；
  - 安全护栏，见 [内容安全与护栏](1164_LM_Safety_Guardrails.md)；
  - 合规（备案、风险评估、AI 法规），见 [合规与监管概览](1160_LM_Safety_Regulation.md)；
  - 供应商与许可管理，见 [模型卡与许可证](0880_LM_Intro_ModelCardLicense.md)。

## 技术栈全景

| 层           | 组成              | 代表                                                                                              |
| ----------- | --------------- | ----------------------------------------------------------------------------------------------- |
| **应用 / 编排** | 框架、工作流、Agent    | LangChain / LangGraph、LlamaIndex、Dify、Coze，见 [LangChain 与 LlamaIndex](1099_LM_App_LangChain.md) |
| **模型访问**    | 网关 / 路由         | LiteLLM、Portkey、OpenRouter、Higress                                                              |
| **模型服务**    | 推理引擎            | vLLM、SGLang、TensorRT-LLM，见 [vLLM](1015_LM_Infer_vLLM.md)                                        |
| **数据 / 检索** | 向量库、搜索、数据管线     | Milvus、Qdrant、pgvector、Elasticsearch，见 [向量数据库](1074_LM_RAG_VectorDB.md)                         |
| **评测**      | 评测框架            | promptfoo、DeepEval、Ragas、lm-eval、Inspect                                                        |
| **观测**      | 追踪 / 评估平台       | Langfuse、LangSmith、Phoenix、Datadog LLM Obs                                                      |
| **训练 / 微调** | 微调框架、实验管理       | LLaMA-Factory、TRL、Axolotl，见 [微调框架对比](0986_LM_FT_Frameworks.md)                                  |
| **护栏 / 安全** | 输入输出过滤          | Llama Guard、NeMo Guardrails、Guardrails AI、Lakera                                                |
| **基础设施**    | 算力、K8s、存储、CI/CD | GPU 集群、KServe、Ray、Argo                                                                          |

表中三列：层、组成、代表。

## 成熟度路线

| 阶段        | 特征              | 建议动作                   |
| --------- | --------------- | ---------------------- |
| **1 原型**  | 提示在代码里，手工试      | 建评测集，先让它能被"测"          |
| **2 可重复** | 提示版本化、有离线评测     | CI 集成评测、网关、追踪          |
| **3 可运营** | 灰度、监控、反馈闭环、成本归因 | 在线评估、A/B、告警、预算         |
| **4 可治理** | 审批、审计、合规、红队常态化  | 模型 / 提示注册表、权限、风险评估     |
| **5 自优化** | 线上数据驱动自动化改进     | 数据飞轮、自动提示优化（DSPy）、持续微调 |

表中三列：阶段、特征、建议动作。

## 组织与角色

  - **AI / 提示工程师**：提示、检索、评测；
  - **ML / 平台工程师**：推理部署、网关、观测、成本；
  - **数据工程师**：知识库、数据管线；
  - **领域专家 / 产品**：定义"好"，标注与评审；
  - **安全与合规**：红队、风险评估、审批；
  - 小团队可一人多职，但**评测与安全**要有明确负责人。

## 常见陷阱

1.  **没有评测集就迭代**，改动好坏靠感觉；
2.  提示散落、无版本，线上无法回溯；
3.  只监控延迟与错误，不监控质量与成本；
4.  供应商锁定：缺网关与抽象，换模型成本高；
5.  忽视数据治理与日志隐私；
6.  过早引入重型平台，增加复杂度；
7.  成本只在月底账单时才发现。

## Reference

  - [Chip Huyen: Building A Generative AI
    Platform](https://huyenchip.com/2024/07/25/genai-platform.html)
  - [Google Cloud: What is
    LLMOps](https://cloud.google.com/discover/what-is-llmops)
  - [Hamel Husain: Your AI Product Needs
    Evals](https://hamel.dev/blog/posts/evals/)
  - [Eugene Yan: Patterns for Building LLM-based Systems &
    Products](https://eugeneyan.com/writing/llm-patterns/)
  - [MLflow for GenAI](https://mlflow.org/docs/latest/genai/)
