-----

| Title     | LM Infer CostEstimate                                  |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-02T11:13:06Z`                                 |
| Updated @ | `2026-12-02T11:13:06Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1014) |

-----

# 推理成本估算

部署大模型前要回答："需要几张什么卡？每百万 token 多少钱？自建还是用 API？" 本文给出**可手算的估算方法**。属于 [LM
RoadMap](0858_LM_RoadMap.md)，指标见
[推理延迟与吞吐指标](0994_LM_Infer_LatencyThroughput.md)。

## 三步估算

``` mermaid
flowchart LR
    A["1 显存是否放得下：权重 + KV + 开销"] --> B["2 吞吐能否满足：Prefill 与 Decode 速度"] --> C["3 折算成本：GPU 小时价 ÷ token 吞吐"]
```

图中：先确认能放下，再确认够快，最后换算单价。

## 1\. 显存估算

$$
M\\approx\\underbrace{N,b\_w}*{\\text{权重}}+\\underbrace{B,s,\\kappa}*{\\text{KV
Cache}}+M\_{\\text{act}}+M\_{\\text{overhead}} $$

其中：$N$ 是参数量；$b\_w$ 是每参数字节数（BF16=2，FP8 / INT8=1，INT4=0.5）；$B$ 是并发序列数；$s$
是平均上下文长度；$\\kappa=2Ln\_{\\text{kv}}d\_hb\_{\\text{kv}}$ 是每 token 的 KV
字节数；$M\_{\\text{act}}$ 是激活与临时缓冲（通常 1–4 GB）；$M\_{\\text{overhead}}$ 是
CUDA 上下文、框架开销（约 1–2 GB）。预留 5–10% 余量。更多见
[显存占用估算](0913_LM_Basics_MemoryEstimate.md)。

**例**：LLaMA-3.1-8B BF16（权重 16 GB），$\\kappa\\approx128$ KB/token，并发 32、平均
4K 上下文：KV $=32\\times4096\\times128\\ \\text{KB}\\approx16$ GB；合计约 36 GB
→ 一张 48GB（L40S）或 80GB 卡可行，24GB 卡不行（需 INT4 权重 + KV FP8）。

## 2\. 吞吐估算

### Decode（带宽受限）

单步时间下限：

$$
t\_{\\text{step}}\\approx\\frac{N,b\_w+B,s,\\kappa}{\\text{BW}\\cdot\\eta}
$$

其中：BW 是显存带宽；$\\eta$ 是带宽效率（实测约 0.6–0.8，即 MBU，见 [GPU
利用率分析](0998_LM_Infer_GPUUtilization.md)）。批 $B$ 时每秒生成 token：

$$ \\text{TPS}*{\\text{decode}}\\approx\\frac{B}{t*{\\text{step}}} $$

其中：$B$ 是并发批大小；分子表示每步产出 $B$ 个 token。**例**：H100（3.35 TB/s，$\\eta=0.7$）跑 8B
BF16、$B=32$、$s=4$K：$t\_{\\text{step}}\\approx\\frac{16+16\\
\\text{GB}}{2345\\ \\text{GB/s}}\\approx13.6$ ms → $\\approx 2350$
tokens/s。

### Prefill（算力受限）

$$
\\text{TPS}*{\\text{prefill}}\\approx\\frac{P*{\\text{peak}}\\cdot\\text{MFU}}{2N}
$$

其中：$P\_{\\text{peak}}$ 是峰值算力；MFU 取 0.4–0.6；$2N$ 是每 token
FLOPs。**例**：H100，8B：$\\frac{989\\times10^{12}\\times0.5}{1.6\\times10^{10}}\\approx3.1\\times10^{4}$
tokens/s。

### 综合：单卡的"请求容量"

假设每请求输入 $n\_{\\text{in}}$、输出 $n\_{\\text{out}}$ token，则单请求占用 GPU 时间约
$n\_{\\text{in}}/\\text{TPS}*{\\text{prefill}}+n*{\\text{out}}/\\text{TPS}\_{\\text{decode}}$（在
Decode 吞吐为批聚合值时已含并发），单卡请求速率约为其倒数。

## 3\. 成本折算

$$ \\text{价格}\\left\[\\frac{$}{1\\text{M
tokens}}\\right\]=\\frac{\\text{GPU
小时价}}{3600\\cdot\\text{TPS}}\\times10^{6}\\ \\Big/\\ \\text{利用率}
$$

其中：TPS 是该 GPU 实际 token 吞吐（输入输出分开计价更准确）；利用率是平均负载占峰值的比例（在线服务常见
20%–60%，低利用率是自建比 API 贵的主要原因）。**例**：H100 $3/小时，Decode 2350
tok/s，利用率
50%：$\\frac{3}{3600\\times2350\\times0.5}\\times10^6\\approx$0.71$ / M
输出 token。

## 自建 vs API

| 维度      | 自建                                            | API           |
| ------- | --------------------------------------------- | ------------- |
| 单价      | 高利用率下很低                                       | 按量计费，有规模溢价    |
| 利用率风险   | 需要稳定流量填满 GPU                                  | 无需承担          |
| 数据 / 合规 | 完全可控，见 [私有化部署方案](1050_LM_Deploy_OnPremise.md) | 依赖厂商          |
| 定制      | 可微调、量化、自定义                                    | 受限            |
| 运维      | 需要团队与监控                                       | 无             |
| 模型能力    | 开源模型                                          | 可用最强闭源模型      |
| 盈亏平衡点   | 约在持续高流量（如每日数亿 token）时                         | 低流量 / 波动大时更划算 |

表中三列：维度、自建、API。

## 降低成本的杠杆

1.  **量化**（权重 INT4 / FP8、KV FP8）：减小显存与带宽，见 [GPTQ 与
    AWQ](1022_MO_Quantization_LLM_GPTQAWQ.md)、[FP8 与 FP4
    推理](1025_MO_Quantization_LLM_FP8FP4.md)；
2.  **更大批与连续批**，见 [Continuous
    Batching](1001_LM_Infer_ContinuousBatching.md)；
3.  **Prefix Cache**，见 [Prefix Cache](1002_LM_Infer_PrefixCache.md)；
4.  **投机解码**，见 [投机解码 Medusa EAGLE](1009_LM_Infer_MedusaEAGLE.md)；
5.  **小模型 / 路由**：简单请求走小模型，见 [多模型路由](1055_LM_Deploy_ModelRouting.md)、[小模型
    SLM](1031_LM_Compress_SLM.md)；
6.  **选择性价比高的 GPU**，见 [GPU 选型与成本](1042_LM_Deploy_GPUSelection.md)；
7.  **Spot / 抢占实例 + 离线批处理**；
8.  **削峰与异步队列**，见 [成本优化与削峰](1059_LM_Deploy_CostOptimization.md)。

## 估算流程小结

1.  收集流量：QPS、输入输出长度分布、峰值系数；
2.  选模型与精度 → 算权重 + KV；
3.  选卡与并行度 → 用公式估算 TPS，再**实测校准**；
4.  按 SLO（P99 TTFT / TPOT）确定每卡安全并发；
5.  副本数 = 峰值负载 ÷ 每卡容量，加冗余，见 [SLA 与容量规划](1057_LM_Deploy_SLA.md)；
6.  算总成本并与 API 对比。

## Reference

  - [Transformer Inference
    Arithmetic](https://kipp.ly/transformer-inference-arithmetic/)
  - [LLM Inference Performance Engineering
    (Databricks)](https://www.databricks.com/blog/llm-inference-performance-engineering-best-practices)
  - [Epoch AI: LLM inference
    prices](https://epoch.ai/data-insights/llm-inference-price-trends)
  - [Accelerate:
    estimate-memory](https://huggingface.co/docs/accelerate/usage_guides/model_size_estimator)
