-----

| Title     | LM Basics MemoryEstimate                              |
| --------- | ----------------------------------------------------- |
| Created @ | `2026-12-02T10:26:50Z`                                |
| Updated @ | `2026-12-02T10:26:50Z`                                |
| Labels    | \`\`                                                  |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/913) |

-----

# 显存占用估算

跑大模型最常遇到的错误是 **CUDA out of memory**。显存由几大块构成：**权重、梯度、优化器状态、激活、KV
Cache、临时缓冲**。会估算它们，才能选对 GPU 与并行策略。属于 [LM
RoadMap](0858_LM_RoadMap.md)，参数量见
[参数量计算公式](0911_LM_Basics_ParamCount.md)，推理侧见
[模型与硬件匹配](0866_LM_Intro_HardwareMatch.md)。

## 推理显存

$$ M\_{\\text{infer}} \\approx \\underbrace{N,b\_w}*{\\text{权重}} +
\\underbrace{M*{KV}}*{\\text{KV Cache}} + M*{\\text{act}} +
M\_{\\text{框架}} $$

其中：$N$ 是参数量；$b\_w$
是权重每个参数的字节数（FP16/BF16=2，INT8/FP8=1，INT4≈0.5）；$M\_{KV}$
见 [KV 的内存占用计算](0901_LM_Basics_KVMemory.md)；$M\_{\\text{act}}$
是推理激活（通常较小，Prefill 的长序列时较大）；$M\_{\\text{框架}}$ 含
CUDA 上下文与碎片，经验取 1–2 GB 或 10%。

经验：**总需求 ≈ 权重 × 1.2 + KV Cache**。

## 训练显存（混合精度 + Adam）

每个参数的显存（字节）：

| 组成                       | 字节 / 参数 | 说明                                |
| ------------------------ | ------- | --------------------------------- |
| BF16 权重                  | 2       | 前向 / 反向使用                         |
| BF16 梯度                  | 2       | 反向产生                              |
| FP32 主权重（master weights） | 4       | 优化器更新使用，防止精度损失                    |
| Adam 一阶动量 $m$            | 4       | FP32                              |
| Adam 二阶动量 $v$            | 4       | FP32                              |
| **合计**                   | **16**  | 常记作"每参数 16 字节"（ZeRO 论文的 $2+2+12$） |

表中三列：组成、字节 / 参数、说明。所以：

$$ M\_{\\text{train-static}} \\approx 16,N\\ \\text{bytes} $$

其中：$N$ 为参数量。例：7B 模型 ≈ 112 GB（仅状态，不含激活）——**单张 80 GB 卡装不下**，需要 ZeRO / FSDP
分片或卸载，见 [数据并行与 ZeRO FSDP](0938_LM_Train_ZeROFSDP.md)。

### 分片后的每卡显存

ZeRO 阶段（$N\_d$ 为数据并行度）：

| 阶段            | 分片内容  | 每卡约                |
| ------------- | ----- | ------------------ |
| 基线 DP         | 无     | $16N$              |
| ZeRO-1        | 优化器状态 | $4N+12N/N\_d$      |
| ZeRO-2        | \+ 梯度 | $2N+(2N+12N)/N\_d$ |
| ZeRO-3 / FSDP | \+ 参数 | $16N/N\_d$         |

表中三列：阶段、分片内容、每卡约。张量并行 / 流水线并行进一步按 $N\_{tp}\\times N\_{pp}$ 切分，见
[张量并行与流水线并行](0939_LM_Train_TPPP.md)。

## 激活显存

激活（前向保存用于反向的中间结果）随**批大小、序列长度、层数、隐藏维度**增长。每层近似（Korthikanti 等，FP16，无重计算）：

$$ M\_{\\text{act/layer}} \\approx s,b,d,\\Big(34 +
5,\\frac{a,s}{d}\\Big)\\ \\text{bytes} $$

其中：$s$ 是序列长度；$b$ 是微批大小；$d$ 是隐藏维度；$a$ 是注意力头数；第二项来自注意力分数矩阵（使用
FlashAttention 后基本消除）。总激活 = 各层之和。降低方式：

  - **激活重计算（Gradient Checkpointing）**：只保存部分层的输入，反向时重算，显存降到约 $\\sqrt{L}$
    或每层仅保存输入，代价多 \~33% 计算；
  - **FlashAttention**：去掉 $s^2$ 项；
  - **序列并行 / 张量并行**：分摊激活；
  - **减小微批 + 增加梯度累积**，见 [批大小与梯度累积](0936_LM_Train_BatchSize.md)。

## 微调显存

| 方式              | 每参数显存（相对）             | 说明                                              |
| --------------- | --------------------- | ----------------------------------------------- |
| 全参数（Adam，混合精度）  | 约 16 B                | 最贵                                              |
| 全参数（8-bit Adam） | 约 10–12 B             | 优化器状态 8bit                                      |
| **LoRA**        | 权重 2 B + 适配器（极少）      | 冻结基座，只存适配器的梯度与状态                                |
| **QLoRA**       | 权重约 0.5 B（4-bit）+ 适配器 | 单卡 24 GB 可微调 33B，见 [QLoRA](0567_LM_FT_QLoRA.md) |
| GaLore          | 梯度低秩投影                | 见 [GaLore ReLoRA](0569_LM_FT_GaLoreReLoRA.md)   |

表中三列：方式、每参数显存、说明。详见 [微调显存估算](0976_LM_FT_MemoryEstimate.md)。

## 示例

**LLaMA-3-8B 推理（BF16，4K 上下文，并发 8）**：权重 16 GB；KV Cache：每 token 0.125
MB×4096×8 = 4 GB；其余约 2 GB → **约 22 GB**，24 GB 卡可跑。

**LLaMA-3-8B 全参数训练（Adam，BF16）**：状态 $16\\times8=128$ GB，加激活。单机 8×80 GB 用
FSDP 分片后每卡约 16 GB 状态 + 激活，可行。

## 估算脚本

``` python
def infer_mem_gb(N, wbytes=2, L=32, nkv=8, dh=128, T=4096, B=1, kvbytes=2, overhead=1.2):
    weights = N * wbytes
    kv = 2 * L * nkv * dh * T * B * kvbytes
    return (weights * overhead + kv) / 1e9

def train_state_gb(N, shard=1):
    return 16 * N / shard / 1e9

print(infer_mem_gb(8e9))                  # LLaMA-3-8B，约 20 GB
print(train_state_gb(8e9, shard=8))       # FSDP 8 卡，每卡约 16 GB（不含激活）
```

实际测量：`torch.cuda.memory_summary()`、`torch.cuda.max_memory_allocated()`、`nvidia-smi`、Hugging
Face 的 `accelerate estimate-memory`、`llm-vram-calculator` 类工具。

## 排错 OOM 的顺序

1.  先看是**权重**还是 **KV / 激活**撑爆；
2.  推理：量化、缩短上下文 / 降并发、KV 量化、换 GQA 模型；
3.  训练：开重计算、FlashAttention、减微批、ZeRO-3 / FSDP、卸载优化器到 CPU、混合精度改
    BF16、梯度检查点；
4.  碎片化：`PYTORCH_CUDA_ALLOC_CONF=expandable_segments:True`；
5.  内存泄漏：保存了带梯度的张量（`loss.item()` 而不是累加 `loss`）。

## Reference

  - [ZeRO: Memory Optimizations Toward Training Trillion Parameter
    Models](https://arxiv.org/abs/1910.02054)
  - [Reducing Activation Recomputation in Large Transformer
    Models](https://arxiv.org/abs/2205.05198)
  - [Transformer Math 101](https://blog.eleuther.ai/transformer-math/)
