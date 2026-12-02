-----

| Title     | LM FT MemoryEstimate                                  |
| --------- | ----------------------------------------------------- |
| Created @ | `2026-12-02T11:00:44Z`                                |
| Updated @ | `2026-12-02T11:00:44Z`                                |
| Labels    | \`\`                                                  |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/987) |

-----

# 微调显存估算

微调前先估算显存，能避免反复 OOM，也能决定该选全参、LoRA 还是 QLoRA。属于 [LM
RoadMap](0858_LM_RoadMap.md)，基础见
[显存占用估算](0913_LM_Basics_MemoryEstimate.md)。

## 显存由哪几部分组成

``` mermaid
flowchart LR
    M["显存"] --> W["模型权重"]
    M --> G["梯度"]
    M --> O["优化器状态"]
    M --> A["激活值（前向保存，供反向）"]
    M --> K["临时缓冲 / 碎片 / CUDA 上下文"]
```

图中：训练显存 = 权重 + 梯度 + 优化器状态 + 激活 + 其他；其中前三项与参数量成正比，激活与批大小、序列长度成正比。

## 各方案公式（$N$ 为参数量）

### 全参数微调（BF16 混合精度 + AdamW）

$$ M\_{\\text{full}}\\approx\\underbrace{2N}*{\\text{BF16
权重}}+\\underbrace{2N}*{\\text{BF16
梯度}}+\\underbrace{12N}\_{\\text{FP32 主权重+动量+方差}}=16N\\ \\text{字节} $$

其中：每个参数需要 16 字节，加上激活。7B 模型约 $16\\times7=112$ GB；用 ZeRO-3 / FSDP 分片到 $n$
卡后每卡约 $112/n$ GB，见 [数据并行与 ZeRO FSDP](0949_LM_Train_ZeROFSDP.md)。

### LoRA

$$
M\_{\\text{LoRA}}\\approx\\underbrace{2N}*{\\text{冻结权重}}+\\underbrace{16N*{\\text{lora}}}\_{\\text{可训练部分}}+\\text{激活}
$$

其中：$N\_{\\text{lora}}$ 是 LoRA 参数量（通常 $\\lt 1%N$），对其保存梯度与优化器状态（约 16 字节 /
参数）；冻结权重只需 BF16 存一份（$2N$）。7B：$14+\\approx0.3$ GB + 激活 ≈ **16–24 GB**。

### QLoRA（4 bit 基座）

$$ M\_{\\text{QLoRA}}\\approx\\underbrace{0.5N+\\text{量化常数}}*{\\text{NF4
权重}}+16N*{\\text{lora}}+\\text{激活} $$

其中：NF4 权重每参数 0.5 字节，量化常数约 +0.05 字节。7B：约 $3.5+0.4$ GB + 激活 ≈ **6–10
GB**；70B 约 35–48 GB（单张 48GB 卡可训练）。

## 速查表（含典型激活，序列 2K，批 1）

| 模型   | 全参 AdamW  | LoRA（BF16） | QLoRA（NF4） |
| ---- | --------- | ---------- | ---------- |
| 1.5B | \~24 GB   | \~6 GB     | \~3 GB     |
| 7B   | \~112 GB+ | \~18–24 GB | \~8–12 GB  |
| 13B  | \~208 GB+ | \~32–40 GB | \~12–18 GB |
| 70B  | \~1.1 TB+ | \~160 GB+  | \~44–52 GB |

表中为粗略量级（含少量激活），实际随序列长度、批大小、梯度检查点与框架开销波动。

## 激活显存

每层激活与 $b\\cdot s\\cdot h$（批 × 序列 × 隐藏维度）成正比，$L$ 层总量约：

$$ M\_{\\text{act}}\\approx L\\cdot
b,s,h,\\big(34+5\\tfrac{a,s}{h}\\big)\\
\\text{字节}\\quad(\\text{无优化，BF16}) $$

其中：$a$ 是注意力头数；$34,bsh$ 是线性层与 LayerNorm 等的激活，$5,as/h\\cdot bsh=5,a,b,s^2$
是注意力得分矩阵项（序列平方）。用 **FlashAttention** 可去掉 $s^2$ 项；**梯度检查点**只保存各块输入，把激活降到约
$L\\cdot bsh\\cdot 2$ 字节量级，代价是约 +30% 计算。

## 降低显存的手段（按收益排序）

1.  **LoRA / QLoRA** 替代全参，见 [全参数与 PEFT](0960_LM_FT_FullVsPEFT.md)；
2.  **梯度检查点**（几乎必开）；
3.  **FlashAttention**；
4.  **减小批大小 + 梯度累积**（等效大批），见 [批大小与梯度累积](0944_LM_Train_BatchSize.md)；
5.  **缩短序列长度 / 截断 / 打包**；
6.  **8-bit / 分页优化器**（bitsandbytes）：优化器状态再降 50%–75%；
7.  **ZeRO / FSDP 分片**与 **CPU / NVMe offload**，见 [多卡微调
    DeepSpeed](0990_LM_FT_MultiGPU.md)；
8.  **融合 kernel（Liger、Unsloth）**：分块交叉熵省去巨大的 logits 张量（词表 128K ×
    序列长度也很大）；
9.  **BF16 而非 FP32**。

## 一个容易忽略的点：logits

输出 logits 张量为 $b\\times s\\times V$。词表
$V=128{,}000$、$b=4$、$s=4096$、FP32：$4\\times4096\\times128000\\times4\\approx8.4$
GB——常是 OOM 元凶；用分块 / 融合交叉熵可避免。

## 估算工具

  - Hugging Face **Accelerate** `accelerate estimate-memory`；
  - DeepSpeed `estimate_zero3_model_states_mem_needs_all_live`；
  - 各微调框架的显存表（Unsloth、LLaMA-Factory 文档）；
  - 实测：`torch.cuda.max_memory_allocated()` 与 `nvidia-smi`，用小批先跑 10
    步看峰值，见 [训练监控与排错](0952_LM_Train_Monitoring.md)。

## Reference

  - [Reducing Activation Recomputation in Large Transformer
    Models](https://arxiv.org/abs/2205.05198)
  - [ZeRO](https://arxiv.org/abs/1910.02054)
  - [QLoRA](https://arxiv.org/abs/2305.14314)
  - [Accelerate:
    estimate-memory](https://huggingface.co/docs/accelerate/usage_guides/model_size_estimator)
