-----

| Title     | LM Train MFU                                          |
| --------- | ----------------------------------------------------- |
| Created @ | `2026-12-02T10:46:19Z`                                |
| Updated @ | `2026-12-02T10:46:19Z`                                |
| Labels    | \`\`                                                  |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/955) |

-----

# 训练吞吐 MFU

训练是否高效？不能只看"GPU 利用率 100%"。业界标准指标是 **MFU**（Model FLOPs
Utilization，模型算力利用率）：**有效模型计算 / 硬件理论峰值**。它直接决定了训练成本。属于
[LM RoadMap](0858_LM_RoadMap.md)，FLOPs 估算见 [训练 FLOPs
估算](0912_LM_Basics_TrainFLOPs.md)。

## 定义

$$ \\text{MFU}=\\frac{\\text{实际每秒模型 FLOPs}}{\\text{GPU 峰值 FLOPS}\\times
N\_{\\text{GPU}}}=\\frac{6N\\cdot(\\text{tokens/s})}{P\_{\\text{peak}}\\cdot
N\_{\\text{GPU}}} $$

其中：$N$ 是模型参数量（MoE 用激活参数）；$\\text{tokens/s}$ 是整个集群每秒处理的 token 数；$6N$ 是每
token 的训练 FLOPs；$P\_{\\text{peak}}$ 是单卡峰值（例如 H100 BF16 稠密约 989
TFLOPS）；$N\_{\\text{GPU}}$ 是 GPU 数。若加上注意力项（长序列）与重计算，可定义更精确的版本。

**HFU（Hardware FLOPs Utilization）** 把**激活重计算**的额外 FLOPs
也算进去（计算更多但对训练进展无贡献），所以 HFU ≥
MFU。**比较不同训练系统用 MFU 更公平。**

## 例子

训练 LLaMA-3-8B，在 64 张 H100 上测得吞吐 **250 万 tokens/s**：

$$
\\text{MFU}=\\frac{6\\times8\\times10^{9}\\times2.5\\times10^{6}}{64\\times9.89\\times10^{14}}=\\frac{1.2\\times10^{17}}{6.33\\times10^{16}}\\approx
1.9 $$

此例数字不现实（说明吞吐假设过高）。更合理：每卡约 **3500 tokens/s**，64 卡共 $2.24\\times10^5$
tokens/s：

$$
\\text{MFU}=\\frac{6\\times8\\times10^{9}\\times2.24\\times10^{5}}{64\\times9.89\\times10^{14}}\\approx
0.17\\ (17%) $$

其中：小模型在大批量下通信与 kernel 开销占比更高，MFU 往往低于大模型。对比 Meta 报告 LLaMA-3-405B 在 16K
GPU 上 BF16 **MFU 约 38%–43%**。

## 业界参考值

| 场景                                    | MFU 范围                                                    |
| ------------------------------------- | --------------------------------------------------------- |
| 单卡，大矩阵、融合良好（A100/H100，FlashAttention） | 50%–70%                                                   |
| 多卡 / 多节点，稠密大模型（Megatron、LLaMA-3-405B） | **35%–50%**                                               |
| MoE 模型（通信 All-to-All 重）               | 20%–40%（DeepSeek-V3 通过 DualPipe 与 FP8 优化）                 |
| 小模型 / 小批量 / 通信瓶颈                      | 10%–30%                                                   |
| 推理 Decode                             | 极低（访存受限），见 [Roofline 与访存瓶颈](0996_LM_Infer_MemoryBound.md) |

表中两列：场景、MFU 范围。

## 影响 MFU 的因素

``` mermaid
flowchart TD
    M["MFU"] --> K["计算效率：GEMM 形状、Tensor Core、算子融合、FlashAttention"]
    M --> C["通信：TP/PP/DP 开销、NCCL 带宽、通信与计算重叠"]
    M --> B["流水线气泡：PP 阶段、微批数"]
    M --> D["数据加载：等待 IO、CPU 预处理"]
    M --> R["重计算开销：激活检查点（降低 MFU，提高 HFU）"]
    M --> S["慢节点 / 抖动：木桶效应、热降频、故障重启"]
    M --> O["Python / kernel 启动开销：小算子、同步点"]
```

图中：MFU 是计算、通信、气泡、IO、重计算、慢节点、启动开销等因素共同作用的结果。

## 优化手段

| 方向            | 做法                                                                                                                                                                         |
| ------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **提升计算效率**    | 用 BF16 / FP8 Tensor Core；维度对齐到 8/64/128 的倍数（词表、$d\_{ff}$，见 [Tensor Core 与算力单位](0919_LM_Basics_TensorCore.md)）；FlashAttention；融合算子（RMSNorm、RoPE、SwiGLU、交叉熵）；`torch.compile` |
| **增大微批 / 序列** | 提高矩阵乘规模，摊薄固定开销；用梯度累积保持全局批                                                                                                                                                  |
| **优化并行策略**    | TP 限于节点内；PP 微批数 ≥ 4×阶段；用 ZeRO / FSDP 配合预取重叠通信，见 [张量并行与流水线并行](0950_LM_Train_TPPP.md)、[数据并行与 ZeRO FSDP](0949_LM_Train_ZeROFSDP.md)                                           |
| **通信优化**      | NCCL 拓扑调优、梯度桶、通信计算重叠、梯度压缩、FP8 通信，见 [通信 NCCL 与拓扑](0957_LM_Train_NCCL.md)                                                                                                    |
| **减少重计算**     | 选择性重计算（只重算注意力等便宜激活）                                                                                                                                                        |
| **数据管线**      | 预取、多 worker、mmap 的 token 化数据，见 [语料格式与存储](0927_LM_Train_CorpusFormat.md)                                                                                                    |
| **消除同步**      | 避免 `.item()`、频繁 `print`；异步日志；CUDA Graph                                                                                                                                    |
| **硬件一致性**     | 剔除慢 GPU / 慢链路；温度与功耗；固定频率                                                                                                                                                   |

表中两列：方向、做法。

## 测量方法

``` python
import time, torch
# 每步统计 tokens/s，并换算 MFU
peak = 989e12                                         # H100 BF16 稠密峰值
N, world = 8e9, torch.distributed.get_world_size()
tokens_per_step = global_batch * seq_len
torch.cuda.synchronize(); t0 = time.time()
for step in range(1, 101):
    train_step()
    if step % 20 == 0:
        torch.cuda.synchronize(); dt = (time.time() - t0) / 20; t0 = time.time()
        tps = tokens_per_step / dt
        mfu = 6 * N * tps / (peak * world)
        print(f"step {step}: {tps:,.0f} tok/s, MFU {mfu:.1%}")
```

更细致：

  - **PyTorch Profiler / Nsight Systems** 看时间线：计算 kernel、NCCL、数据等待的占比，见
    [训练监控与排错](0952_LM_Train_Monitoring.md)；
  - 单卡基准：单卡跑一层 Transformer 看理想 MFU（上限），再看多卡下降多少 → 通信 / 气泡损失；
  - Megatron 日志会打印 TFLOPs / GPU；

$$
\\text{TFLOPs/GPU}=\\frac{6N\\cdot\\text{tokens/s}}{N\_{\\text{GPU}}\\times10^{12}}
$$

其中：$N$ 为参数量。H100 峰值 989 TFLOPS 对应 100%。

## 用 MFU 估算训练时间 / 成本

$$ T\_{\\text{train}}=\\frac{6ND}{N\_{\\text{GPU}}\\cdot
P\_{\\text{peak}}\\cdot\\text{MFU}} $$

其中：$D$ 是训练 token 数。例：8B 模型、15T token、1024 H100、MFU
40%：$T=\\dfrac{6\\times8\\times10^9\\times1.5\\times10^{13}}{1024\\times9.89\\times10^{14}\\times0.4}\\approx1.8\\times10^{6}$
秒 ≈ 21 天。MFU 从 40% 提到 50%，节省约 4 天与数十万美元。

## 注意

  - 不要把"GPU util"当 MFU；
  - 报告 MFU 要说明：是否含注意力项、MoE 的参数口径、峰值口径（稠密 / 稀疏、BF16 / FP8）；
  - 追求高 MFU 不应牺牲训练稳定与可复现；
  - 大规模训练的**有效吞吐**还受故障与恢复时间影响（训练时间利用率，如 LLaMA-3 约 90%），见
    [断点续训与容错](0951_LM_Train_Checkpoint.md)。

## Reference

  - [PaLM（提出 MFU）](https://arxiv.org/abs/2204.02311)
  - [Reducing Activation Recomputation in Large Transformer
    Models](https://arxiv.org/abs/2205.05198)
  - [The Llama 3 Herd of Models](https://arxiv.org/abs/2407.21783)
  - [DeepSeek-V3 Technical Report](https://arxiv.org/abs/2412.19437)
