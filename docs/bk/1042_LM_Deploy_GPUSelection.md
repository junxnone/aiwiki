-----

| Title     | LM Deploy GPUSelection                                 |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-02T11:30:15Z`                                 |
| Updated @ | `2026-12-02T11:30:15Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1042) |

-----

# GPU 选型与成本

选 GPU 的核心是三个数：**显存容量**（能否放下模型 + KV）、**显存带宽**（Decode 速度）、**算力**（Prefill
与大批吞吐），再结合**价格与可得性**。属于 [LM RoadMap](0858_LM_RoadMap.md)，估算方法见
[推理成本估算](1014_LM_Infer_CostEstimate.md)。

## 关键规格（量级参考）

| GPU                 | 显存             | 带宽                  | BF16 稠密算力    | FP8                | 互联              | 定位            |
| ------------------- | -------------- | ------------------- | ------------ | ------------------ | --------------- | ------------- |
| RTX 4090            | 24 GB          | 1.0 TB/s            | \~165 TFLOPS | \~330              | PCIe            | 消费级，性价比       |
| RTX 5090            | 32 GB          | 1.8 TB/s            | \~210 TFLOPS | \~420（含 FP4）       | PCIe            | 消费级旗舰         |
| L4                  | 24 GB          | 0.3 TB/s            | \~120        | \~240              | PCIe            | 低功耗推理         |
| L40S                | 48 GB          | 0.86 TB/s           | \~360        | \~730              | PCIe            | 推理 / 渲染通用     |
| A100 80GB           | 80 GB          | 2.0 TB/s            | 312          | —                  | NVLink 600 GB/s | 上一代主力         |
| H100 SXM            | 80 GB          | 3.35 TB/s           | 989          | 1979               | NVLink 900 GB/s | 当前主力          |
| H200                | 141 GB         | 4.8 TB/s            | 989          | 1979               | NVLink 900 GB/s | 大显存 / 带宽，长上下文 |
| B200                | 180–192 GB     | \~8 TB/s            | \~2250       | \~4500（FP4 \~9000） | NVLink 1.8 TB/s | Blackwell     |
| AMD MI300X          | 192 GB         | 5.3 TB/s            | \~1300       | \~2600             | Infinity Fabric | 大显存，ROCm 生态   |
| Intel Gaudi 3 / Arc | 128 GB / 16 GB | 3.7 TB/s / 0.5 TB/s | —            | —                  | —               | 不同生态          |

表中七列：GPU、显存、带宽、BF16 稠密算力、FP8、互联、定位。数字为公开资料量级，实际以厂商规格为准。

## 选型的三层逻辑

``` mermaid
flowchart TD
    A["1 显存够吗？权重 + KV + 开销（见推理成本估算）"] --> B["2 速度够吗？Decode 看带宽；Prefill / 大批看算力"]
    B --> C["3 钱够吗？单位 token 成本 + 可得性 + 运维"]
```

图中：先满足容量，再满足 SLO 所需速度，最后在成本与可得性间取舍。

### 1\. 显存

$$ M\_{\\text{need}}\\approx N,b\_w+B,s,\\kappa+M\_{\\text{overhead}} $$

其中：$N b\_w$ 是权重字节，$B s\\kappa$ 是 KV Cache（$B$ 并发、$s$ 长度、$\\kappa$ 每
token KV 字节），$M\_{\\text{overhead}}$ 是激活与框架开销。量化（INT4 / FP8）与 GQA / MLA
能显著降低需求，见 [GPTQ 与
AWQ](1022_MO_Quantization_LLM_GPTQAWQ.md)。**单卡放不下就需要张量并行**，同时要求高速互联（NVLink）。

| 模型规模               | BF16 权重  | 典型单卡选择（INT4 / FP8 后）                                |
| ------------------ | -------- | --------------------------------------------------- |
| 7–8B               | 14–16 GB | L4 / 4090（INT4）、L40S、A100                           |
| 13–14B             | 26–28 GB | 4090（INT4）、L40S（INT8）                               |
| 32–34B             | 64–68 GB | 5090 / L40S（INT4）、A100 / H100（FP8）                  |
| 70B                | 140 GB   | 2×L40S（INT4）、1×H100 / H200（FP8 / INT4）、2×H100（BF16） |
| 405B               | 810 GB   | 8×H100 / 8×H200（FP8）                                |
| 671B MoE（DeepSeek） | 1.3 TB   | 8×H200（FP8）、多机 H100                                 |

表中三列：模型规模、BF16 权重、典型单卡选择。

### 2\. 速度

  - **Decode（访存受限）**：TPOT 下限 ≈ 权重字节 / 带宽，**带宽是第一指标**：H200（4.8 TB/s）比
    H100（3.35 TB/s）同模型 Decode 快约 40%；
  - **Prefill / 大批（算力受限）**：看 BF16 / FP8 算力；
  - **长上下文**：KV 读取与容量，倾向 H200 / MI300X / B200 的大显存；
  - **多卡**：NVLink（SXM）远优于 PCIe（张量并行通信，见 [通信 NCCL
    与拓扑](0957_LM_Train_NCCL.md)）。

### 3\. 成本

$$ \\text{成本/百万 token}=\\frac{\\text{GPU 小时价}}{3600\\times\\text{token
吞吐}}\\times10^6 $$

其中：吞吐按 SLO 约束下的实测 goodput，见
[推理延迟与吞吐指标](0994_LM_Infer_LatencyThroughput.md)。**价格高的卡不一定单位成本高**：H100
小时价约为 A100 的 1.5–2×，但吞吐常 2–3×；低利用率时便宜卡更划算。

## 场景推荐

| 场景                    | 推荐                                                                                                          |
| --------------------- | ----------------------------------------------------------------------------------------------------------- |
| 个人 / 小团队本地推理、微调 7–13B | RTX 4090 / 5090、Mac（统一内存），见 [llama.cpp](1018_LM_Infer_LlamaCpp.md)                                          |
| 中小规模在线服务（≤ 70B，量化）    | L40S、A100、H100 单卡 / 双卡                                                                                      |
| 高吞吐在线服务，成本敏感          | H100 / H200 + FP8，见 [FP8 与 FP4 推理](1025_MO_Quantization_LLM_FP8FP4.md)                                      |
| 长上下文 / 大批             | H200、MI300X、B200                                                                                            |
| 超大 MoE                | 8×H200 / B200 机，多机 EP，见 [MoE 压缩](1038_LM_Compress_MoE.md)                                                   |
| 低功耗边缘 / 常开            | Jetson Orin、Intel NPU、手机 SoC，见 [端侧与手机部署](1043_LM_Deploy_Mobile.md)、[CPU 与 NPU 推理](1045_LM_Deploy_CPUNPU.md) |
| 离线批处理                 | Spot / 抢占实例，或老一代卡                                                                                           |
| 微调                    | 显存优先；A100 / H100 / 4090（QLoRA），见 [微调显存估算](0987_LM_FT_MemoryEstimate.md)                                     |

表中两列：场景、推荐。

## 其他考量

1.  **软件生态**：NVIDIA CUDA 生态最成熟（vLLM、TensorRT-LLM 全支持）；AMD ROCm
    追赶快，需验证目标模型与量化 kernel；国产卡需适配推理框架与算子；
2.  **精度支持**：FP8 需要 Hopper / Ada / Blackwell；FP4 需要 Blackwell；Ampere 只能
    INT8 / W4A16；
3.  **功耗与机房**：H100 约 700W / 卡，8 卡机 10kW 级，需要供电与散热；
4.  **可得性与交期**：云上按需 vs 预留 vs 自购，见 [GPU
    云服务选择](1044_LM_Deploy_CloudGPU.md)；
5.  **许可证**：消费级卡（GeForce）的数据中心使用受 NVIDIA 驱动条款限制；
6.  **可靠性**：ECC、支持周期、保修；
7.  **整机配置**：CPU 内存（卸载 / 加载）、NVMe、网络（IB / RoCE）要匹配。

## 实操建议

1.  用目标模型 + 目标负载在候选卡上做**真实压测**，不要只看规格表，见
    [量化与吞吐实测](1030_MO_Quantization_LLM_Benchmark.md)；
2.  估算时留 **20–30% 余量**应对峰值与碎片，见 [SLA 与容量规划](1057_LM_Deploy_SLA.md)；
3.  先小规模验证，再规模化；
4.  混合机型：高端卡跑大模型 / 长上下文，低端卡跑小模型 / 路由，见
    [多模型路由](1055_LM_Deploy_ModelRouting.md)。

## Reference

  - [NVIDIA Data Center GPUs](https://www.nvidia.com/en-us/data-center/)
  - [Tim Dettmers: Which GPU for Deep
    Learning](https://timdettmers.com/2023/01/30/which-gpu-for-deep-learning/)
  - [LLM Inference GPU benchmarks
    (LLM-Perf)](https://huggingface.co/spaces/optimum/llm-perf-leaderboard)
  - [SemiAnalysis InferenceMAX](https://inferencemax.semianalysis.com/)
