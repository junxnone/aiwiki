-----

| Title     | LM Infer LatencyThroughput                            |
| --------- | ----------------------------------------------------- |
| Created @ | `2026-12-02T11:08:20Z`                                |
| Updated @ | `2026-12-02T11:08:20Z`                                |
| Labels    | \`\`                                                  |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/994) |

-----

# 推理延迟与吞吐指标

评估推理服务不能只看"一个请求多快"，还要看**同时能服务多少**。本文梳理延迟与吞吐的核心指标与它们之间的权衡。属于 [LM
RoadMap](0858_LM_RoadMap.md)，分阶段指标见 [TTFT 与
TPOT](0995_LM_Infer_TTFTTPOT.md)。

## 指标一览

| 指标                                                          | 定义                 | 关注方         |
| ----------------------------------------------------------- | ------------------ | ----------- |
| **TTFT**（Time To First Token）                               | 从发请求到收到第一个 token   | 用户感知"响应快不快" |
| **TPOT / ITL**（Time Per Output Token / Inter-Token Latency） | 相邻输出 token 的间隔     | 流式阅读流畅度     |
| **E2E 延迟**                                                  | 请求完成总时间            | 非流式场景、SLA   |
| **请求吞吐（RPS / QPS）**                                         | 每秒完成请求数            | 容量规划        |
| **Token 吞吐（tokens/s）**                                      | 每秒生成（或处理）的 token 数 | 成本与 GPU 效率  |
| **Goodput**                                                 | 满足 SLO 的请求吞吐       | 真实有效容量      |
| **并发数 / 批大小**                                               | 同时处理的请求数           | 资源占用        |
| **每 token 成本**                                              | GPU 价格 / token 吞吐  | 商业指标        |

表中三列：指标、定义、关注方。

## 端到端延迟分解

$$ T\_{\\text{e2e}}=T\_{\\text{queue}}+T\_{\\text{prefill}}+(m-1)\\times
\\text{TPOT} $$

其中：$T\_{\\text{queue}}$ 是排队等待调度的时间；$T\_{\\text{prefill}}$ 约等于 TTFT
去掉排队；$m$ 是输出 token 数；TPOT 是平均每 token 解码时间。故 **TTFT =
$T\_{\\text{queue}}+T\_{\\text{prefill}}$**。

## 吞吐与延迟的权衡

批越大，GPU 利用率越高（吞吐上升），但每个请求的 TPOT 变长、排队更久：

``` mermaid
flowchart LR
    A["小批 / 低并发"] --> B["延迟低，吞吐低，GPU 闲置"]
    C["大批 / 高并发"] --> D["吞吐高，单请求延迟升高，KV 显存吃紧"]
    E["过载"] --> F["排队暴涨，TTFT 与 P99 恶化"]
```

图中：存在一个"拐点"——吞吐接近饱和后继续加压只会让延迟爆炸；容量规划要工作在拐点之前，见 [SLA
与容量规划](1057_LM_Deploy_SLA.md)。

吞吐的量级估算（Decode）：

$$ \\text{Throughput}\\approx\\frac{B}{\\text{TPOT}(B)}\\
\\text{tokens/s} $$

其中：$B$ 是并发批大小；$\\text{TPOT}(B)$ 是批为 $B$ 时的每步时间。在带宽受限区，$\\text{TPOT}(B)$
随 $B$ 增长缓慢，故吞吐近线性增长。

## 如何测

1.  **固定负载分布**：输入 / 输出长度分布（真实流量采样或 ShareGPT 等）、请求到达过程（泊松 / 固定速率）；
2.  **扫并发或请求速率**，画 "吞吐 – 延迟" 曲线（P50 / P95 / P99）；
3.  **预热**后再测，排除冷启动、CUDA Graph 捕获；
4.  报告硬件、模型、精度、引擎版本、参数；
5.  指标采集工具：`vllm bench serve`、`genai-perf`、`guidellm`、`locust`，见
    [量化与吞吐实测](1030_MO_Quantization_LLM_Benchmark.md)。

<!-- end list -->

``` bash
vllm bench serve --model Qwen/Qwen2.5-7B-Instruct --dataset-name random \
   --random-input-len 1024 --random-output-len 256 --request-rate 8 --num-prompts 400
# 输出：TTFT / TPOT / ITL / E2EL（mean / median / P99）、request throughput、output token throughput
```

## 常见陷阱

  - **只报平均值**：P99 才反映尾部体验；
  - **输入输出长度不真实**：全是短请求会高估吞吐；
  - **未区分"生成吞吐"与"总吞吐"**（含 Prefill token）；
  - **没有设定 SLO 就比吞吐**：应比较**满足相同 SLO 下**的吞吐（goodput）；
  - **忽视排队**：压测速率超过容量时，TTFT 看似"很差"其实是排队；
  - **投机解码 / 量化的对比**要同时看质量。

## 设定 SLO 的参考

| 场景       | TTFT       | TPOT                          |
| -------- | ---------- | ----------------------------- |
| 交互聊天     | \< 0.5–1 s | \< 50 ms（约 20 token/s，快于阅读速度） |
| 代码补全     | \< 200 ms  | \< 30 ms                      |
| 批量离线     | 不敏感        | 吞吐优先                          |
| Agent 多轮 | 敏感（累积延迟）   | 中                             |

表中三列：场景、TTFT、TPOT。

## Reference

  - [vLLM
    Benchmarks](https://docs.vllm.ai/en/latest/performance/benchmarks.html)
  - [NVIDIA: LLM Inference
    Benchmarking](https://developer.nvidia.com/blog/llm-benchmarking-fundamental-concepts/)
  - [DistServe (Goodput)](https://arxiv.org/abs/2401.09670)
  - [Anyscale: LLM performance
    metrics](https://docs.anyscale.com/llm/serving/benchmarking/metrics)
