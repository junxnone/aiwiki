-----

| Title     | LM Deploy OnPremise                                    |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-02T11:30:43Z`                                 |
| Updated @ | `2026-12-02T11:30:43Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1050) |

-----

# 私有化部署方案

**私有化部署**把大模型放在企业自有机房或专属云里运行，数据不出域，满足**合规、保密、定制与成本可控**的要求。属于 [LM
RoadMap](0858_LM_RoadMap.md)，云上方案见 [GPU
云服务选择](1044_LM_Deploy_CloudGPU.md)。

## 何时需要私有化

| 场景                | 原因                                                   |
| ----------------- | ---------------------------------------------------- |
| 金融 / 政务 / 医疗 / 军工 | 数据不得出境 / 出域，等保、行业监管                                  |
| 核心知识产权（代码、设计、合同）  | 防止泄漏给第三方                                             |
| **内网 / 断网环境**     | 无法访问公网 API                                           |
| 持续高流量             | 自建成本低于 API，见 [推理成本估算](1014_LM_Infer_CostEstimate.md) |
| 需要深度定制            | 微调、私有数据、专用安全策略                                       |
| 延迟与可用性自控          | 不依赖外部厂商服务                                            |

表中两列：场景、原因。

## 参考架构

``` mermaid
flowchart TD
    U["用户 / 业务系统"] --> G["API 网关：鉴权、限流、审计、路由"]
    G --> R["模型路由 / 编排层"]
    R --> I1["推理集群：vLLM / SGLang / TensorRT-LLM（GPU 节点）"]
    R --> I2["Embedding / Rerank 服务"]
    R --> V["向量库 + 知识库（RAG）"]
    I1 --> S["模型仓库（私有）+ 缓存存储"]
    G --> O["可观测：日志、指标、追踪、审计、告警"]
    P["MLOps：训练 / 微调 / 评测 / 发布"] --> S
```

图中：网关统一入口与治理；推理集群承载模型；模型仓库与 MLOps 管理版本与发布；可观测覆盖全链路。

## 分层建设

### 1\. 硬件与基础设施

  - **GPU 服务器**：按 [GPU 选型与成本](1042_LM_Deploy_GPUSelection.md) 选型，常见
    8×H100 / H200 / L40S / 国产加速卡；
  - **网络**：节点内 NVLink；多机训练 / 张量并行需 InfiniBand / RoCE（200–400 Gb/s），见 [通信
    NCCL 与拓扑](0957_LM_Train_NCCL.md)；业务网络与存储网络分离；
  - **存储**：高速并行文件系统 / NVMe 缓存放权重与数据；对象存储放备份与数据集；
  - **供电与散热**：8 卡 H100 机约 10 kW，需机柜功率与液冷 / 风冷设计；
  - **隔离**：独立 VPC / 机房区，访问堡垒机。

### 2\. 平台层

  - **容器编排**：Kubernetes + GPU Operator + 设备插件；调度器（Volcano /
    Kueue）做队列与配额，见 [LM Deploy
    Kubernetes](0850_LM_Deploy_Kubernetes.md)；
  - **镜像仓库**（Harbor）：离线镜像、漏洞扫描，见 [容器镜像与依赖](1049_LM_Deploy_Container.md)；
  - **模型仓库**：版本、权重哈希、评测报告、审批；
  - **弹性与排队**：见 [弹性伸缩与排队](1051_LM_Deploy_Autoscaling.md)。

### 3\. 服务层

  - **推理引擎**：vLLM / SGLang / TensorRT-LLM，见
    [推理引擎选型](1021_LM_Infer_EngineSelection.md)；
  - **API 网关**：OpenAI 兼容接口，统一鉴权（API Key / OIDC）、配额、审计，见 [API 兼容 OpenAI
    接口](1060_LM_Deploy_OpenAIAPI.md)、[计费与限流](1053_LM_Deploy_RateLimit.md)；
  - **多模型路由**：不同任务路由到不同模型，见 [多模型路由](1055_LM_Deploy_ModelRouting.md)；
  - **RAG 组件**：Embedding、向量库、重排、文档解析，见
    [知识库构建流程](1082_LM_RAG_KnowledgeBase.md)；
  - **Agent / 工具层**：与内部系统对接（权限最小化），见 [Agent
    安全](1095_LM_Agent_Security.md)。

### 4\. 治理与安全

  - **身份与权限**：SSO、RBAC、数据权限随用户身份传递（RAG 检索要做文档级权限过滤）；
  - **数据安全**：传输与存储加密、日志脱敏、保留策略；
  - **内容安全**：输入输出审核、敏感词、PII 脱敏、护栏，见
    [内容安全与护栏](1164_LM_Safety_Guardrails.md)、[隐私与数据泄露](1165_LM_Safety_Privacy.md)；
  - **审计**：谁在何时问了什么（合规需要），可追溯；
  - **提示注入与越权防护**，见 [提示注入与防护](1066_LM_Prompt_Injection.md)；
  - **合规**：备案、等保、数据分类分级、生成内容标识，见
    [合规与监管概览](1160_LM_Safety_Regulation.md)；
  - **供应链安全**：模型文件校验（safetensors、哈希）、依赖扫描，见 [LM Deploy
    Safety](0847_LM_Deploy_Safety.md)。

### 5\. 运维与可观测

  - 指标：GPU 利用率 / 显存 / 温度、KV 使用率、TTFT / TPOT / 吞吐、错误率；
  - 日志与追踪（含提示与响应的脱敏采样）；
  - 告警与值班、容量规划，见 [SLA 与容量规划](1057_LM_Deploy_SLA.md)、[可观测
    日志指标追踪](1058_LM_Deploy_Observability.md)；
  - 灾备：多副本、跨机房、故障切换、权重与数据备份。

## 离线 / 内网环境要点

1.  预先把**镜像、模型权重、Python 依赖（wheel 仓库）、Tokenizer 文件**导入内网私有仓库；
2.  禁用运行时联网下载（`HF_HUB_OFFLINE=1`、`TRANSFORMERS_OFFLINE=1`）；
3.  评测与知识库构建工具离线化；
4.  更新流程：外网下载 → 安全扫描 → 审批 → 单向导入；
5.  许可证核查（开源模型的商用条款），见 [模型卡与许可证](0880_LM_Intro_ModelCardLicense.md)。

## 模型来源与选择

  - **开源模型**：Qwen、DeepSeek、LLaMA、GLM、Mistral、Gemma 等（注意许可）；
  - **商业私有化授权**：厂商提供模型 + 部署服务；
  - **自研 / 自训**：数据与算力投入大；
  - 选型依据：领域评测集实测，见
    [领域评测与自建基准](1149_LM_Eval_DatasetConstruction.md)；先用小规模验证，再规模化。

## 成本与交付

| 项目      | 说明                                                                           |
| ------- | ---------------------------------------------------------------------------- |
| 一次性成本   | GPU 服务器、网络、存储、机房改造                                                           |
| 持续成本    | 电力、运维人力、软件订阅、折旧（GPU 3–5 年）                                                   |
| **利用率** | 决定单位成本的关键；多业务共享集群、错峰、离线批处理填谷，见 [成本优化与削峰](1059_LM_Deploy_CostOptimization.md) |
| 交付里程碑   | PoC（单机）→ 试点（小集群 + 少量业务）→ 规模化（多机房 / 灾备）→ 运营                                   |

表中两列：项目、说明。

## 常见陷阱

1.  低估 **运维与安全治理**的投入；
2.  只买卡不规划**网络与存储**，成为瓶颈；
3.  GPU 长期闲置；
4.  权限控制缺失，RAG 越权检索；
5.  模型与引擎升级缺乏流程，见 [模型热更新](1048_LM_Deploy_HotReload.md)；
6.  没有评测与回归机制，上线后质量不可控，见 [测试与持续评估](1113_LM_App_ContinuousEval.md)。

## Reference

  - [NVIDIA GPU
    Operator](https://docs.nvidia.com/datacenter/cloud-native/gpu-operator/latest/index.html)
  - [Kueue](https://kueue.sigs.k8s.io/) / [Volcano](https://volcano.sh/)
  - [KServe](https://kserve.github.io/website/)
  - [OWASP Top 10 for LLM
    Applications](https://owasp.org/www-project-top-10-for-large-language-model-applications/)
