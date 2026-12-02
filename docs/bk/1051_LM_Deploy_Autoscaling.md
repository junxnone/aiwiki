-----

| Title     | LM Deploy Autoscaling                                  |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-02T11:30:47Z`                                 |
| Updated @ | `2026-12-02T11:30:47Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1051) |

-----

# 弹性伸缩与排队

LLM 流量有**峰谷**，而 GPU
贵且**启动慢**（加载权重数分钟）。\*\*弹性伸缩（Autoscaling）\*\*根据负载增减副本；**排队与准入控制**在容量不足时保护系统。二者共同决定成本与体验。属于
[LM RoadMap](0858_LM_RoadMap.md)，容量估算见 [SLA
与容量规划](1057_LM_Deploy_SLA.md)。

## LLM 伸缩的特殊性

| 特点              | 影响                                                   |
| --------------- | ---------------------------------------------------- |
| **冷启动慢**        | 拉镜像 + 加载权重 + CUDA Graph + 预热，常需 2–10 分钟 → 无法"请求来了再扩" |
| **请求时长长且不均**    | 一个请求占用 GPU 数秒到数分钟，CPU 利用率这类传统指标无意义                   |
| **单副本占整卡 / 多卡** | 扩缩粒度粗（1 副本 = 1–8 张 GPU）                              |
| **GPU 稀缺 / 贵**  | 缩得太激进浪费不起，扩得太慢用户受罪                                   |
| **有状态缓存**       | KV / 前缀缓存随副本消失，缩容会降低命中率                              |

表中两列：特点、影响。

## 伸缩指标（比 CPU/GPU 利用率更合适）

| 指标                    | 含义          | 评价                                                  |
| --------------------- | ----------- | --------------------------------------------------- |
| **并发请求数 / 队列长度**      | 运行 + 等待的请求数 | **首选**，直接反映饱和度                                      |
| **KV Cache 使用率**      | 显存块占用比例     | 接近 100% 时开始排队 / 抢占                                  |
| **每副本请求速率（RPS）**      |             | 配合容量压测得到的阈值                                         |
| **TTFT / TPOT 的 P95** | SLO 指标      | 滞后指标，用于告警与兜底                                        |
| **等待队列时间**            |             | 排队开始增长即信号                                           |
| **GPU 利用率**           |             | 不可靠（见 [GPU 利用率分析](0998_LM_Infer_GPUUtilization.md)） |

表中三列：指标、含义、评价。

**目标并发**：通过压测找到单副本在满足 SLO 下的最大并发 $C\_{\\max}$（goodput 拐点，见
[推理延迟与吞吐指标](0994_LM_Infer_LatencyThroughput.md)）。期望副本数：

$$ R=\\Big\\lceil\\frac{\\text{当前并发 }C}{\\rho\\cdot
C\_{\\max}}\\Big\\rceil $$

其中：$C$ 是总并发请求数（运行 + 排队）；$C\_{\\max}$ 是单副本 SLO 内最大并发；$\\rho\\in(0,1)$
是目标利用率（如 0.7，留出突发余量）。

## Kubernetes 上的实现

  - **HPA**（Horizontal Pod Autoscaler）+ **自定义指标**（Prometheus Adapter 暴露
    `vllm:num_requests_running + waiting`）；
  - **KEDA**：基于 Prometheus / 队列长度的事件驱动伸缩，支持**缩到 0**；
  - **KServe / Knative**：并发驱动的 Serverless 伸缩；
  - **集群层**：Cluster Autoscaler / Karpenter 增减 GPU 节点（节点启动更慢，几分钟）；
  - **LLM 专用**：**llm-d、NVIDIA Dynamo Planner、AIBrix、Ray Serve** 提供 LLM
    感知的伸缩（P/D 比例、KV 感知路由）。

<!-- end list -->

``` yaml
# HPA 示例：按每副本平均排队 + 运行请求数伸缩
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
spec:
  scaleTargetRef: { apiVersion: apps/v1, kind: Deployment, name: vllm }
  minReplicas: 2
  maxReplicas: 16
  metrics:
  - type: Pods
    pods:
      metric: { name: vllm_inflight_requests }       # = num_requests_running + num_requests_waiting
      target: { type: AverageValue, averageValue: "24" }          # 约 0.7 × 单副本 SLO 内最大并发
  behavior:
    scaleUp:   { stabilizationWindowSeconds: 0,   policies: [{ type: Percent, value: 100, periodSeconds: 60 }] }    # 快速扩
    scaleDown: { stabilizationWindowSeconds: 600, policies: [{ type: Pods, value: 1, periodSeconds: 300 }] }       # 慢速缩
```

## 策略与技巧

1.  **预测性 / 定时伸缩**：峰值有规律（工作日白天）→ 按时间表**提前**扩容，不依赖实时指标；
2.  **预留基线 + 弹性峰值**：基线用预留实例，峰值用按需 / Spot，见 [GPU
    云服务选择](1044_LM_Deploy_CloudGPU.md)；
3.  **加快冷启动**：预热的节点池（Warm Pool）、预拉取镜像与权重、模型快照 / 内存快照、流式加载，见
    [模型热更新](1048_LM_Deploy_HotReload.md)；
4.  **扩快缩慢**：扩容激进、缩容保守（长稳定窗口），避免抖动与缓存丢失；
5.  **缩容前优雅排空**：不接新请求，等在途请求结束，见 [模型热更新](1048_LM_Deploy_HotReload.md)；
6.  **最小副本数 ≥ 2**（可用性）；缩到 0 只用于低频 / 非关键服务；
7.  **缓存感知路由**：新副本加入后逐步导流，使前缀缓存重新积累，见 [Prefix
    Cache](1002_LM_Infer_PrefixCache.md)；
8.  **多模型共卡**：小流量模型共享 GPU（MIG / MPS / 按需换入换出），提升利用率。

## 排队与准入控制

当并发超过容量时，不加控制会导致**所有请求延迟飙升**。需要：

``` mermaid
flowchart LR
    R["请求"] --> A{"准入控制：队列长度 / 预估等待 / 租户配额"}
    A -- "接受" --> Q["优先级队列"] --> E["推理引擎（连续批）"]
    A -- "拒绝 / 降级" --> X["429 + Retry-After / 降级到小模型 / 提示稍后"]
```

图中：入口先判断是否接纳；接纳的进入优先级队列；超载时快速失败或降级而不是无限排队。

  - **有界队列**：设置最大队列长度与最大等待时间，超出直接返回 429（带 `Retry-After`）；
  - **优先级**：付费 / 交互请求优先于批处理，见 [长序列调度与抢占](1008_LM_Infer_Scheduling.md)；
  - **按租户配额与公平**：见 [计费与限流](1053_LM_Deploy_RateLimit.md)；
  - **请求预估**：按输入长度与 `max_tokens` 估算占用，长请求更严格准入；
  - **负载削峰**：非实时任务走异步队列，见
    [长任务与异步队列](1062_LM_Deploy_AsyncQueue.md)、[成本优化与削峰](1059_LM_Deploy_CostOptimization.md)；
  - **降级**：切到小模型 / 缩短输出 / 关闭高开销功能（长上下文、工具）；
  - **客户端退避**：指数退避 + 抖动，避免重试风暴；
  - **超时**：对排队与生成分别设超时，释放资源。

## 监控与演练

  - 看板：并发、队列长度 / 等待时间、KV 使用率、副本数、冷启动耗时、各档位 TTFT / TPOT；
  - 告警：队列持续增长、扩容失败（GPU 配额不足）、冷启动超时；
  - **压测与演练**：模拟突发流量验证伸缩曲线；演练 GPU 节点缺货的降级方案；
  - 定期复盘成本：GPU 小时、平均利用率、每 token 成本，见
    [推理成本估算](1014_LM_Infer_CostEstimate.md)。

## 常见陷阱

1.  用 CPU / GPU 利用率做指标，不触发伸缩；
2.  冷启动长于流量上升速度，扩容"赶不上"；
3.  缩容过快丢失缓存、频繁抖动；
4.  没有准入控制，过载引发级联超时；
5.  节点池 GPU 配额 / 库存不足导致扩容失败；
6.  多副本版本不一致，见 [灰度与回滚](1054_LM_Deploy_Canary.md)。

## Reference

  - [KEDA](https://keda.sh/) / [KServe
    Autoscaling](https://kserve.github.io/website/latest/modelserving/autoscaling/autoscaling/)
  - [AIBrix](https://github.com/vllm-project/aibrix)
  - [llm-d](https://github.com/llm-d/llm-d)
  - [NVIDIA Dynamo Planner](https://github.com/ai-dynamo/dynamo)
  - [Ray Serve
    Autoscaling](https://docs.ray.io/en/latest/serve/autoscaling-guide.html)
