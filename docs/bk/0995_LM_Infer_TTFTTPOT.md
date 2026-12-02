-----

| Title     | LM Infer TTFTTPOT                                     |
| --------- | ----------------------------------------------------- |
| Created @ | `2026-12-02T11:08:23Z`                                |
| Updated @ | `2026-12-02T11:08:23Z`                                |
| Labels    | \`\`                                                  |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/995) |

-----

# TTFT 与 TPOT

\*\*TTFT（首 token 时间）\*\*与 \*\*TPOT（每输出 token 时间）\*\*分别刻画 Prefill 和
Decode 两个阶段的用户体验。理解它们由什么决定，才能对症优化。属于 [LM
RoadMap](0858_LM_RoadMap.md)，背景见 [Prefill 与
Decode](0993_LM_Infer_PrefillDecode.md)、[推理延迟与吞吐指标](0994_LM_Infer_LatencyThroughput.md)。

## TTFT

$$
\\text{TTFT}=T\_{\\text{net}}+T\_{\\text{queue}}+T\_{\\text{tok}}+T\_{\\text{prefill}}
$$

其中：$T\_{\\text{net}}$ 是网络往返；$T\_{\\text{queue}}$
是调度排队；$T\_{\\text{tok}}$ 是分词等 CPU 开销；$T\_{\\text{prefill}}$
是 Prefill 计算时间，近似与提示长度 $n$ 成正比（长提示下注意力项带来超线性增长）：

$$
T\_{\\text{prefill}}\\approx\\frac{2N,n}{\\text{有效算力}}\\quad(\\text{短中等长度})
$$

其中：$N$ 是（激活）参数量；$2Nn$ 是处理 $n$ 个 token 的 FLOPs；有效算力 = 峰值 ×
MFU。例：7B、$n=2000$：$2\\times7\\times10^9\\times2000=2.8\\times10^{13}$
FLOPs，H100（约 40% MFU，400 TFLOPS 有效）≈ 70 ms。

### 影响 TTFT 的因素与对策

| 因素                                  | 对策                                                                                                                    |
| ----------------------------------- | --------------------------------------------------------------------------------------------------------------------- |
| **提示长度**                            | 提示压缩（见 [提示压缩与长文本](1071_LM_Prompt_Compression.md)）、Prefix Cache（复用公共前缀，见 [Prefix Cache](1002_LM_Infer_PrefixCache.md)） |
| **排队**                              | 弹性伸缩、限流、优先级调度，见 [弹性伸缩与排队](1051_LM_Deploy_Autoscaling.md)                                                              |
| **Prefill 被 Decode 或其他 Prefill 抢占** | [Chunked Prefill](1004_LM_Infer_ChunkedPrefill.md)、[Prefill Decode 分离](1003_LM_Infer_Disaggregation.md)               |
| **算力不足**                            | 张量并行、FP8、更快的 GPU                                                                                                      |
| **冷启动 / 模型加载**                      | 常驻、预热、[模型热更新](1048_LM_Deploy_HotReload.md)                                                                            |
| **网络与网关**                           | 就近部署、流式连接复用                                                                                                           |

表中两列：因素、对策。

## TPOT

$$ \\text{TPOT}=\\frac{T\_{\\text{e2e}}-\\text{TTFT}}{m-1} $$

其中：$m$ 是输出 token 数。Decode 单步时间的物理构成：

$$
\\text{TPOT}\\approx\\max\\Big(\\underbrace{\\frac{\\text{权重字节}+\\text{KV
字节}}{\\text{显存带宽}}}*{\\text{访存}},\\
\\underbrace{\\frac{2NB}{\\text{算力}}}*{\\text{计算}}\\Big)+T\_{\\text{comm}}+T\_{\\text{launch}}
$$

其中：KV 字节随批和上下文长度增长；$B$ 是批大小；$T\_{\\text{comm}}$
是张量并行通信；$T\_{\\text{launch}}$ 是 kernel 启动开销。一般处于访存主导区。

### 影响 TPOT 的因素与对策

| 因素                        | 对策                                                                                                                           |
| ------------------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| **权重读取量**                 | 权重量化（INT4 / FP8），见 [GPTQ 与 AWQ](1022_MO_Quantization_LLM_GPTQAWQ.md)                                                         |
| **KV Cache 读取量**（长上下文、大批） | GQA / MLA、KV 量化、稀疏注意力，见 [KV Cache 压缩](1028_MO_Quantization_LLM_KVCompression.md)                                             |
| **批过大**                   | 限制并发或拆分到更多副本                                                                                                                 |
| **TP 通信**                 | 提高互联带宽、减小 TP 度                                                                                                               |
| **kernel 启动开销**（小批时显著）    | CUDA Graph、算子融合，见 [算子融合与 Triton](1040_MO_Compile_Triton.md)                                                                  |
| **Prefill 插入造成抖动**        | Chunked Prefill / 分离                                                                                                         |
| **一步一个 token 的串行性**       | 投机解码 / 多 Token 预测，见 [投机解码 Medusa EAGLE](1009_LM_Infer_MedusaEAGLE.md)、[多 Token 预测](1175_LM_Frontier_MultiTokenPrediction.md) |

表中两列：因素、对策。

## 区分 TPOT、ITL 与"流畅度"

  - **TPOT**：平均值；**ITL（Inter-Token Latency）**：相邻 token 的实际间隔，看**抖动与长尾**；
  - 人阅读速度约 5–8 token/s，聊天体验目标 TPOT \< 50 ms（≥ 20 tokens/s）即足够；
  - 推理模型输出很长思维链，TPOT 对总时延影响远大于 TTFT；
  - 流式输出时要关注 **P99 ITL**，见 [流式输出 SSE](1061_LM_Deploy_Streaming.md)。

## 一个调优例子

问题：聊天服务 P99 TTFT 达 3 s，TPOT 平均 40 ms 但常有 300 ms 卡顿。

1.  观察到长提示（8K）与大量短请求混跑 → Prefill 抢占 Decode；
2.  开启 **Chunked Prefill**（块 2048）：TPOT 抖动消失；
3.  系统提示（2K）每次重复 → 开 **Prefix Cache**：TTFT 降至 0.4 s；
4.  权重换 AWQ INT4：TPOT 降至 25 ms；
5.  用 `vllm bench serve` 验证 P99 指标并设置告警，见 [可观测
    日志指标追踪](1058_LM_Deploy_Observability.md)。

## Reference

  - [Sarathi-Serve](https://arxiv.org/abs/2403.02310)
  - [vLLM: Performance and
    Tuning](https://docs.vllm.ai/en/latest/configuration/optimization.html)
  - [LLM Inference: A Comprehensive
    Survey](https://arxiv.org/abs/2404.14294)
