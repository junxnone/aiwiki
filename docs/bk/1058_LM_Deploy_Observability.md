-----

| Title     | LM Deploy Observability                                |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-02T11:36:22Z`                                 |
| Updated @ | `2026-12-02T11:36:22Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1058) |

-----

# 可观测 日志指标追踪

LLM
服务的故障往往"安静"：没有报错，但回答变差、延迟变长、成本暴涨。完整的**可观测性（Observability）**由**指标（Metrics）、日志（Logs）、追踪（Traces）**三支柱
+ LLM 特有的**评估与反馈**组成。属于 [LM RoadMap](0858_LM_RoadMap.md)，应用层观测见
[应用评测与观测](1102_LM_App_Observability.md)。

## 三支柱 + LLM 扩展

``` mermaid
flowchart TD
    A["可观测性"] --> B["指标 Metrics：聚合时序（Prometheus）"]
    A --> C["日志 Logs：请求 / 响应 / 事件（脱敏）"]
    A --> D["追踪 Traces：一次请求的全链路（OpenTelemetry）"]
    A --> E["评估 Evals：质量打分、用户反馈（LLM 特有）"]
```

图中：前三项是通用基础设施；第四项针对 LLM 的"质量不可见"问题补充。

## 1\. 指标

### 服务层（引擎）

| 指标                               | 含义         | 告警用途             |
| -------------------------------- | ---------- | ---------------- |
| `running / waiting requests`     | 运行 / 排队请求数 | 排队增长 = 容量不足      |
| **KV Cache 使用率**                 | 显存块占用      | 接近 100% 将抢占 / 排队 |
| **TTFT / TPOT / ITL / E2E**（直方图） | 延迟分布       | P95 / P99 SLO 告警 |
| **吞吐**：请求 / 秒、生成 token / 秒       | 负载         | 容量规划             |
| **抢占 / 换出次数**                    | 显存压力       | 频繁 = 过载          |
| **前缀缓存命中率**                      | 缓存效果       | 异常下降             |
| **输入 / 输出长度分布**                  | 流量特征       | 长度漂移影响容量         |
| **投机解码接受率**                      | 优化效果       |                  |
| **错误 / 超时 / 取消率**                | 可靠性        |                  |
| **批大小分布**                        | 利用情况       |                  |

表中三列：指标、含义、告警用途。vLLM / SGLang / TGI 均暴露 Prometheus `/metrics`。

### 硬件层

  - DCGM Exporter：GPU 利用率、显存、**温度、功耗、频率、ECC / XID 错误、NVLink 错误**；
  - 节点：CPU、内存、磁盘 IO、网络（IB 丢包 / 重传）；
  - 趋势异常（降频、XID 79 掉卡）要自动摘除节点，见 [GPU
    利用率分析](0998_LM_Infer_GPUUtilization.md)。

### 业务层

  - 每租户 / 模型 / 版本的请求量、token 用量、成本；
  - 用户反馈（👍/👎）、重新生成率、会话放弃率；
  - 拒答率、工具调用成功率、JSON 合法率。

## 2\. 日志

记录什么（**结构化 JSON**）：

| 字段                                                       | 说明                                        |
| -------------------------------------------------------- | ----------------------------------------- |
| `request_id / trace_id / session_id / user_id / tenant`  | 关联与归因                                     |
| `model / version / adapter / engine_version`             | 复现                                        |
| `prompt_tokens / completion_tokens / cached_tokens`      | 计量，见 [计费与限流](1053_LM_Deploy_RateLimit.md) |
| `ttft / tpot / e2e / queue_time`                         | 性能                                        |
| `finish_reason`（stop / length / content\_filter / error） | 截断问题                                      |
| `sampling params`                                        | 复现                                        |
| **提示与响应内容**                                              | 调试与评测，**需要脱敏、采样、权限控制**                    |
| `tool_calls`、检索文档 ID                                     | Agent / RAG 分析                            |

表中两列：字段、说明。

**隐私与合规**：

  - 提示与响应常含个人 / 商业机密：**默认不记录全文**或**脱敏 + 采样 + 短期保留 + 访问审计**；
  - 分级：元数据长期保留，内容短期；
  - 用户可选择退出；
  - 合规要求（GDPR、等保）下评估日志留存，见 [隐私与数据泄露](1165_LM_Safety_Privacy.md)。

## 3\. 追踪

用 **OpenTelemetry** 把一次请求串起来：

``` mermaid
flowchart LR
    G["网关 span"] --> O["编排 span：提示构造"] --> R["检索 span：向量库"] --> RR["重排 span"] --> L["LLM 调用 span：模型、token、延迟"] --> T["工具调用 span"] --> L2["第二次 LLM span"] --> P["后处理 span"]
```

图中：RAG / Agent 请求是多步链路，追踪能看出时间花在哪、哪一步失败、成本来自哪一次调用。

  - **OpenTelemetry GenAI
    语义约定**：`gen_ai.request.model`、`gen_ai.usage.input_tokens`
    等标准属性；
  - 工具：**OpenLLMetry / OpenInference、Langfuse、LangSmith、Arize
    Phoenix、Helicone、Traceloop、W\&B Weave**，能展示提示、响应、token、成本、工具调用树；
  - 对 Agent，追踪是**调试的核心**（多步决策、循环、超时），见 [Agent
    评测](1094_LM_Agent_Evaluation.md)。

## 4\. 评估与反馈（LLM 特有）

  - **在线抽样评估**：对线上样本异步用 LLM-as-Judge / 规则打分（相关性、事实性、有害性、格式），见
    [LLM-as-Judge](1151_LM_Eval_LLMJudge.md)；
  - **用户反馈**：点赞 / 点踩、纠错、重试；
  - **幻觉 / 引用校验**（RAG）：回答是否被检索片段支持，见 [RAG
    评估](1076_LM_RAG_Evaluation.md)；
  - **漂移检测**：输入分布（话题、长度）、输出分布（长度、拒答率）、嵌入分布的变化；
  - **失败样本回流**：聚类分析失败 → 加入回归集，见
    [日志与用户反馈闭环](1114_LM_App_FeedbackLoop.md)、[测试与持续评估](1113_LM_App_ContinuousEval.md)。

## 告警设计

| 告警               | 触发条件                       | 动作                                             |
| ---------------- | -------------------------- | ---------------------------------------------- |
| 延迟 SLO           | P95 TTFT / TPOT 超阈值持续 5 分钟 | 值班、扩容                                          |
| **队列堆积**         | waiting 持续 \> N            | 扩容 / 限流                                        |
| **KV 使用率高 + 抢占** | \> 95%                     | 调参 / 扩容                                        |
| 错误率 / 超时         | \> 基线                      | 排查、回滚，见 [灰度与回滚](1054_LM_Deploy_Canary.md)      |
| **GPU 硬件错误**     | XID / ECC / 掉卡             | 摘除节点                                           |
| **成本异常**         | 日 token 突增                 | 排查滥用 / 失控 Agent 循环                             |
| **质量漂移**         | 评分 / 点踩率变化                 | 评审 + 回滚                                        |
| **安全事件**         | 越狱 / 敏感信息命中                | 安全响应，见 [内容安全与护栏](1164_LM_Safety_Guardrails.md) |

表中三列：告警、触发条件、动作。基于 **SLO 燃烧率**的告警优于固定阈值，见 [SLA
与容量规划](1057_LM_Deploy_SLA.md)。

## 搭建建议

1.  **最小集合**：引擎 `/metrics`（Prometheus + Grafana）+ DCGM + 结构化请求日志 + 用量统计；
2.  加上 **OpenTelemetry + Langfuse / Phoenix** 做追踪与评测；
3.  统一 `request_id` 贯穿网关、引擎、日志、追踪；
4.  控制成本：高基数标签（user\_id）慎用于指标；日志采样；
5.  **看板**：容量（并发 / KV / 队列）、质量（反馈 / 评分）、成本（token / 美元）、可靠性（错误 /
    SLO）、硬件（GPU 健康）；
6.  定期演练告警与值班手册。

## Reference

  - [vLLM Metrics](https://docs.vllm.ai/en/latest/usage/metrics.html)
  - [OpenTelemetry GenAI Semantic
    Conventions](https://opentelemetry.io/docs/specs/semconv/gen-ai/)
  - [Langfuse](https://langfuse.com/) / [Arize
    Phoenix](https://phoenix.arize.com/)
  - [NVIDIA DCGM Exporter](https://github.com/NVIDIA/dcgm-exporter)
  - [OpenLLMetry](https://github.com/traceloop/openllmetry)
