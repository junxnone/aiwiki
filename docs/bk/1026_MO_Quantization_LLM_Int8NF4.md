-----

| Title     | MO Quantization LLM Int8NF4                            |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-02T11:18:39Z`                                 |
| Updated @ | `2026-12-02T11:18:39Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1026) |

-----

# LLM.int8 与 NF4

**bitsandbytes** 库提供了两种广泛使用的运行时量化：**LLM.int8()**（8 bit 推理，用混合精度处理离群值）与
**NF4 / FP4（4 bit，QLoRA 使用）**。它们的目标是让 Hugging Face 模型"一行代码"显存减半或减到
1/4，主要服务**微调与实验**。属于 [LM RoadMap](0858_LM_RoadMap.md)，微调视角见
[量化感知微调](0974_LM_FT_QAT.md)。

## LLM.int8()

**问题**：约 6.7B 以上模型中，隐状态有若干**系统性离群特征维度**（幅度极大，约占 0.1%），直接逐张量 INT8
量化会毁掉精度。

**方案：向量级量化 + 混合精度分解**

$$ XW=\\underbrace{X\_{\\text{out}}W\_{\\text{out}}}*{\\text{FP16（离群维度，约
0.1%）}}+\\underbrace{\\text{deq}\\big(Q(X*{\\text{reg}}),Q(W\_{\\text{reg}})\\big)}\_{\\text{INT8（其余
99.9%）}} $$

其中：$X\_{\\text{out}},W\_{\\text{out}}$ 是按阈值（默认 6.0）检测出的离群**列 /
行**；$X\_{\\text{reg}},W\_{\\text{reg}}$ 是其余部分；INT8 部分用\*\*逐行（激活按
token）/ 逐列（权重按输出通道）\*\*的向量级缩放量化，INT32 累加后反量化。两部分结果相加，**精度几乎无损**。

代价：分解与两路计算开销大，**推理比 FP16 慢**（约 15%–30% 或更多），主要价值是**省显存**（175B 在 8×80GB
上可放下）。

``` python
from transformers import AutoModelForCausalLM, BitsAndBytesConfig
cfg = BitsAndBytesConfig(load_in_8bit=True, llm_int8_threshold=6.0)
model = AutoModelForCausalLM.from_pretrained("Qwen/Qwen2.5-7B-Instruct", quantization_config=cfg, device_map="auto")
```

## NF4（NormalFloat 4 bit）

**观察**：预训练权重近似**零均值正态分布**。NF4 的 16
个量化级别是**标准正态分布的等概率分位数**，对正态分布的权重在信息论意义上最优，比均匀
INT4 / FP4 更精确。

量化步骤（块大小 64）：

$$ \\hat
w\_i=c\\cdot\\text{NF4}\!\\Big\[\\arg\\min\_k\\Big|\\frac{w\_i}{c}-q\_k\\Big|\\Big\],\\qquad
c=\\max\_{j\\in\\text{block}}|w\_j| $$

其中：$c$ 是块内最大绝对值（缩放常数）；$q\_k$ 是 NF4 的 16 个预定义级别（归一化到
$\[-1,1\]$）；块内每个权重取最近的级别。

**双重量化（Double Quantization）**：再对缩放常数 $c$ 做 8 bit 量化（块 256），每参数节省约 0.37
bit。

**分页优化器**：利用 CUDA 统一内存，显存峰值时把优化器状态换页到 CPU，避免 OOM。

``` python
import torch
cfg = BitsAndBytesConfig(load_in_4bit=True, bnb_4bit_quant_type="nf4",
                         bnb_4bit_use_double_quant=True, bnb_4bit_compute_dtype=torch.bfloat16)
model = AutoModelForCausalLM.from_pretrained("meta-llama/Llama-3.1-8B", quantization_config=cfg, device_map="auto")
# 之后接 PEFT LoRA 即为 QLoRA，见 [QLoRA](0567_LM_FT_QLoRA.md)
```

存储为 4 bit，**计算时反量化到 BF16** 再做矩阵乘（所以是"仅存储压缩"，不是 INT4 算力）。

## 对比

| 维度   | LLM.int8()  | NF4              | GPTQ / AWQ        |
| ---- | ----------- | ---------------- | ----------------- |
| 量化时机 | 加载时在线       | 加载时在线            | 离线（需校准）           |
| 位宽   | 8（含少量 FP16） | 4                | 4（或 3 / 8）        |
| 精度   | 近无损         | 略有损失，QLoRA 微调可补偿 | 4 bit 下通常更好（校准优化） |
| 推理速度 | 较慢          | 较慢（反量化开销）        | 快（专用 kernel）      |
| 主要用途 | 大模型推理省显存    | **QLoRA 微调**     | **高效部署服务**        |
| 需要校准 | 否           | 否                | 是                 |

表中四列：维度、LLM.int8()、NF4、GPTQ / AWQ。见 [GPTQ 与
AWQ](1022_MO_Quantization_LLM_GPTQAWQ.md)。

## 使用建议

1.  **微调**：用 NF4 + 双重量化 + BF16 计算 + LoRA（QLoRA），见
    [微调显存估算](0987_LM_FT_MemoryEstimate.md)；
2.  **部署推理**：不建议长期用 bitsandbytes（速度慢、吞吐低）；训练完合并后用 AWQ / GPTQ / FP8 /
    GGUF 部署，见 [微调后的合并与导出](0992_LM_FT_ExportMerge.md)；
3.  **小模型**（\< 3B）对量化更敏感；
4.  注意**硬件与版本**：新版 bitsandbytes 支持 CUDA、ROCm、Intel XPU、CPU（部分特性）；
5.  评测 PPL 与业务指标，见 [量化精度评估](1029_MO_Quantization_LLM_Evaluation.md)。

## 8 bit 优化器（相关但不同）

bitsandbytes 还提供 **8 bit Adam / Paged AdamW**：对优化器状态（动量、方差）分块量化到 8
bit，**优化器显存降 75%**（Adam 的 12 字节 / 参数 → 约 6 字节 /
参数的一半以下），几乎不影响收敛，常用于全参微调，见
[全参数微调与参数高效微调](0960_LM_FT_FullVsPEFT.md)。

``` python
import bitsandbytes as bnb
opt = bnb.optim.PagedAdamW8bit(model.parameters(), lr=1e-5)
```

## Reference

  - [LLM.int8(): 8-bit Matrix Multiplication for Transformers at
    Scale](https://arxiv.org/abs/2208.07339)
  - [QLoRA](https://arxiv.org/abs/2305.14314)
  - [8-bit Optimizers via Block-wise
    Quantization](https://arxiv.org/abs/2110.02861)
  - [bitsandbytes](https://github.com/bitsandbytes-foundation/bitsandbytes)
  - [Transformers: bitsandbytes
    集成](https://huggingface.co/docs/transformers/quantization/bitsandbytes)
