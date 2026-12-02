-----

| Title     | LM Deploy AsyncQueue                                   |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-02T11:36:38Z`                                 |
| Updated @ | `2026-12-02T11:36:38Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1062) |

-----

# 长任务与异步队列

并非所有 LLM 请求都适合"同步等待"：**批量摘要、文档解析、数据合成、评测、深度研究 Agent、视频 /
图像生成**可能耗时几分钟到几小时。需要**异步化**：提交任务 → 排队 → 后台执行
→ 查询或回调结果。属于 [LM RoadMap](0858_LM_RoadMap.md)，削峰见
[成本优化与削峰](1059_LM_Deploy_CostOptimization.md)。

## 同步 vs 异步

| 维度      | 同步（请求-响应 / 流式） | 异步任务                                        |
| ------- | -------------- | ------------------------------------------- |
| 等待方式    | 连接保持直到完成       | 立即返回任务 ID，之后查询 / 回调                         |
| 适合时长    | 秒级（≤ 1–2 分钟）   | 分钟到小时                                       |
| 连接稳定性要求 | 高（断开即失败）       | 低                                           |
| 资源调度    | 在线优先，实时        | 可排队、削峰、低优先级、Spot                            |
| 典型      | 聊天、补全          | **Batch API**、长文档处理、Deep Research、训练 / 评测作业 |

表中三列：维度、同步、异步任务。

## 异步任务架构

``` mermaid
flowchart LR
    C["客户端"] -- "1 提交任务" --> API["API：校验、鉴权、入队，返回 job_id"] --> Q[("任务队列：Redis / RabbitMQ / Kafka / SQS")]
    Q --> W["Worker 池：调用推理服务 / 执行 Agent"] --> S[("结果存储：对象存储 / 数据库")]
    W --> E["事件：进度 / 完成"]
    C -- "2 轮询 GET /jobs/{id}" --> API
    E -- "3 Webhook / WebSocket / SSE 推送" --> C
```

图中：API 只负责接收与入队；Worker 池异步消费；结果落存储；客户端通过轮询或回调拿结果。

## 关键设计

### 1\. 任务模型与状态机

状态：`queued → running → (succeeded | failed | cancelled | expired)`，附带
`progress`、`created_at`、`started_at`、`attempts`、`error`、`result_url`。

``` json
POST /v1/jobs  {"type":"summarize_docs","input_uri":"s3://bucket/docs/","params":{...},"callback_url":"https://..."}
→ 202 {"job_id":"job_abc","status":"queued","poll_url":"/v1/jobs/job_abc"}
GET /v1/jobs/job_abc → {"status":"running","progress":0.42}
```

兼容 OpenAI **Batch API** 形态：上传 JSONL（每行一个请求）→ `POST /v1/batches` → 轮询 →
下载结果文件，见 [API 兼容 OpenAI 接口](1060_LM_Deploy_OpenAIAPI.md)。

### 2\. 队列与调度

  - **队列选型**：Redis（Celery / RQ / BullMQ / Arq）、RabbitMQ、Kafka、云队列（SQS /
    Pub/Sub）；复杂工作流用 **Temporal / Airflow / Prefect / Ray**；
  - **优先级队列**：交互型 \> 批量；多租户公平，见 [计费与限流](1053_LM_Deploy_RateLimit.md)；
  - **并发控制**：限制同时提交给推理集群的在途请求数，避免批任务淹没在线服务；
  - **资源隔离**：批任务用独立推理池（Spot 实例）或与在线池共享但低优先级 + 可抢占，见
    [长序列调度与抢占](1008_LM_Infer_Scheduling.md)；
  - **限速（Rate-limiting）与反压**：按推理集群空闲能力调节消费速率。

### 3\. 可靠性

  - **至少一次投递 + 幂等**：任务可重试，处理逻辑要幂等（以 job / 子任务 ID 去重）；
  - **重试与退避**：指数退避 + 抖动，区分可重试错误（429、超时、5xx）与不可重试错误（输入非法）；
  - **死信队列（DLQ）**：多次失败的任务进入 DLQ 供人工排查；
  - **心跳与可见性超时**：Worker 崩溃后任务重新入队；
  - **检查点**：长任务（逐文档处理）定期保存进度，崩溃后从断点恢复；大批量切分为**子任务**，失败只重做失败部分；
  - **超时与取消**：任务级与步骤级超时；支持用户取消并释放资源；
  - **过期与清理**：结果保留期（如 24 小时 / 7 天）。

### 4\. 结果通知

| 方式                       | 说明                            |
| ------------------------ | ----------------------------- |
| **轮询**                   | 最简单、可靠；建议带指数退避与 `Retry-After` |
| **Webhook 回调**           | 完成后 POST 到客户端 URL；需签名验证、重试、幂等 |
| **SSE / WebSocket 推送进度** | 实时进度展示                        |
| **邮件 / 消息**              | 面向人的长任务                       |

表中两列：方式、说明。

## LLM 任务的特殊点

1.  **批量推理优化**：离线批任务可使用**最大批、按长度排序分桶、`LLM.generate` 批接口**，吞吐远高于逐条在线调用，见
    [批处理与吞吐](0997_LM_Infer_Batching.md)；
2.  **Prefix Cache**：同一批任务共享系统提示 / 文档前缀，命中率高，见 [Prefix
    Cache](1002_LM_Infer_PrefixCache.md)；
3.  **成本折扣**：异步 / 批量请求享受 **约 50% 折扣**（云 API），自建则用 Spot；
4.  **限速适配**：对外部 API 批处理要遵守 TPM / RPM，使用令牌桶并自适应退避；
5.  **Agent 长任务**：Deep Research
    等可能运行数十分钟，需要**可恢复状态**（持久化计划、已完成步骤、工具结果）、**人工介入点**（审批）、**预算上限**（token
    / 时间 / 工具调用次数），防止失控循环，见 [Agent
    架构与规划](1087_LM_Agent_Architecture.md)、[Agent
    安全](1095_LM_Agent_Security.md)；
6.  **非确定性**：重试可能得到不同结果；对结果一致性有要求的任务固定 `seed`、记录模型 / 提示版本；
7.  **大输入输出**：通过对象存储传递（`input_uri` / `result_url`），避免 API 请求体过大；
8.  **多模态生成**（视频 / 图像）：作业时间长，常用异步 + 回调，见 [视频生成
    Sora](1131_LM_Diffusion_VideoGeneration.md)。

## 批处理示例（OpenAI Batch 风格）

``` jsonl
{"custom_id":"doc-1","method":"POST","url":"/v1/chat/completions","body":{"model":"qwen-72b","messages":[{"role":"user","content":"摘要：..."}],"max_tokens":300}}
{"custom_id":"doc-2","method":"POST","url":"/v1/chat/completions","body":{"model":"qwen-72b","messages":[{"role":"user","content":"摘要：..."}],"max_tokens":300}}
```

``` python
# 离线批：vLLM 直接批量生成（自建）
from vllm import LLM, SamplingParams
llm = LLM("Qwen/Qwen2.5-72B-Instruct", tensor_parallel_size=4)
outs = llm.chat(all_messages, SamplingParams(temperature=0, max_tokens=300))   # 内部连续批 + 前缀缓存
```

## 监控

  - 队列长度、等待时间、处理速率、成功 / 失败 / 重试率、DLQ 数量；
  - 任务时长分布、各阶段耗时；
  - 与在线服务的资源争用（在线 P95 是否受批任务影响）；
  - 成本 / 任务；
  - 见 [可观测 日志指标追踪](1058_LM_Deploy_Observability.md)。

## 常见陷阱

1.  用同步长连接做几分钟任务，被网关超时切断；
2.  批任务与在线共享资源且无优先级，**把在线服务拖垮**；
3.  重试非幂等，产生重复副作用（重复发邮件、重复计费）；
4.  无检查点，百万条任务失败后从头来过；
5.  回调无签名 / 无重试；
6.  任务无超时与预算，Agent 循环耗尽额度；
7.  结果无过期清理，存储膨胀。

## Reference

  - [OpenAI Batch API](https://platform.openai.com/docs/guides/batch)
  - [Temporal](https://temporal.io/) /
    [Celery](https://docs.celeryq.dev/)
  - [Ray Data for batch LLM
    inference](https://docs.ray.io/en/latest/data/working-with-llms.html)
  - [vLLM Offline
    Inference](https://docs.vllm.ai/en/latest/serving/offline_inference.html)
  - [Anthropic Message
    Batches](https://docs.anthropic.com/en/docs/build-with-claude/batch-processing)
