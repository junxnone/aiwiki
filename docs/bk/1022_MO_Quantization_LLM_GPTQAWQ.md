-----

| Title     | MO Quantization LLM GPTQAWQ                            |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-02T11:18:24Z`                                 |
| Updated @ | `2026-12-02T11:18:24Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1022) |

-----

# GPTQ 与 AWQ

**GPTQ** 和 **AWQ** 是两种最常用的\*\*权重量化（Weight-only PTQ）\*\*方法：把权重压到 4
bit（W4A16），激活保持 FP16 / BF16。模型体积缩小约 4 倍，Decode 因读取字节减少而明显加速。属于 [LM
RoadMap](0858_LM_RoadMap.md)，LLM 权重量化概览见 [LLM
权重量化](0706_MO_Quantization_LLM_Weight.md)。

## 共同背景

$$ \\hat
W=s\\cdot\\text{clip}\!\\Big(\\Big\\lfloor\\frac{W}{s}\\Big\\rceil+z,,0,,2^{b}-1\\Big)-s
z $$

其中：$W$ 是原权重；$s$ 是缩放；$z$ 是零点；$b$ 是比特数（4）。LLM 通常**分组量化**（group size 如
128）：每 128 个权重共享一组 $(s,z)$，在精度与开销间折中。目标是最小化层输出误差 $\\lVert WX-\\hat
WX\\rVert\_2^2$，其中 $X$ 是校准数据的输入激活。

## GPTQ

基于 \*\*OBS（Optimal Brain Surgeon）\*\*的二阶方法：逐列量化权重，量化一列后，**用 Hessian
信息把量化误差补偿到尚未量化的列**，使层输出误差最小。

$$
\\delta\_{F}=-\\frac{w\_q-\\text{quant}(w\_q)}{\[H\_F^{-1}\]*{qq}}\\cdot(H\_F^{-1})*{:,q}
$$

其中：$w\_q$ 是当前被量化的权重；$H\_F=2XX^\\top$ 是层的 Hessian（来自校准数据）；$F$
是尚未量化的权重集合；$\\delta\_F$
是对剩余权重的补偿更新。工程技巧：固定列顺序、分块惰性更新、Cholesky
分解，使 175B 模型能在单 GPU 上数小时量化完成。

特点：

  - 需要**校准数据**（几百条样本）；
  - 量化过程较慢（7B 约十几分钟，70B 数小时）；
  - 4 bit 下质量好，3 bit 开始有明显损失；
  - 变体：**act-order**（按激活大小排序列，提升精度）、`desc_act`、**GPTQModel / AutoGPTQ /
    llm-compressor** 实现；
  - 对校准集分布敏感。

## AWQ（Activation-aware Weight Quantization）

关键观察：**只有约 1% 的"显著权重通道"对精度至关重要**，且它们由**激活幅度**决定（而非权重大小）。AWQ
不混合精度，而是**在量化前对这些通道做缩放**以降低其相对量化误差：

$$ Q(w\\cdot s)\\cdot\\frac{x}{s}\\ \\ \\text{代替}\\ \\ Q(w)\\cdot x $$

其中：$s$
是逐输入通道的缩放因子（激活大的通道放大权重、缩小激活）；放大权重使量化步长相对变小，从而减小该通道的相对误差；等价变换由前一层吸收（缩放
$1/s$ 并入前一层 / LayerNorm），推理无额外开销。$s$ 通过在小校准集上网格搜索
$s=s\_x^{\\alpha}$（$s\_x$ 为激活平均幅度，$\\alpha\\in\[0,1\]$）使输出误差最小得到。

特点：

  - **不依赖反向传播与权重重建**，对校准集分布更不敏感，泛化更好；
  - 量化**非常快**（7B 数分钟）；
  - 4 bit 质量与 GPTQ 相当甚至更好，尤其对指令微调模型与多模态模型；
  - 有高效的 **AWQ kernel**（Marlin、GEMM / GEMV 专用），vLLM / TensorRT-LLM /
    SGLang 均支持。

## 对比

| 维度       | GPTQ                 | AWQ                  |
| -------- | -------------------- | -------------------- |
| 核心思想     | 二阶误差补偿（逐列）           | 激活感知的通道缩放            |
| 量化耗时     | 较长                   | 短                    |
| 对校准集敏感度  | 较高                   | 较低                   |
| 4 bit 精度 | 好                    | 好，通常略优 / 相当          |
| 推理速度     | 取决于 kernel（Marlin 等） | 取决于 kernel（Marlin 等） |
| 适合       | 通用，想榨取更低 bit         | 追求速度与稳健，多模态          |

表中三列：维度、GPTQ、AWQ。二者**推理时计算量相同**（W4A16 反量化 + GEMM），差异主要在量化质量与耗时。

## 使用示例

``` bash
# 使用 llm-compressor（支持 GPTQ / AWQ / SmoothQuant，输出 vLLM 可直接加载）
pip install llmcompressor
```

``` python
from llmcompressor.modifiers.quantization import GPTQModifier          # 或 AWQModifier
from llmcompressor import oneshot
recipe = GPTQModifier(targets="Linear", scheme="W4A16", ignore=["lm_head"])
oneshot(model="Qwen/Qwen2.5-7B-Instruct", dataset="open_platypus", recipe=recipe,
        num_calibration_samples=512, max_seq_length=2048, output_dir="qwen7b-w4a16")
```

``` bash
# AutoAWQ
python -c "from awq import AutoAWQForCausalLM as A; from transformers import AutoTokenizer as T; \
m=A.from_pretrained('Qwen/Qwen2.5-7B-Instruct'); t=T.from_pretrained('Qwen/Qwen2.5-7B-Instruct'); \
m.quantize(t, quant_config={'zero_point':True,'q_group_size':128,'w_bit':4,'version':'GEMM'}); m.save_quantized('qwen7b-awq')"
vllm serve qwen7b-awq --quantization awq_marlin
```

## 实践要点

1.  **校准数据**要与业务分布接近（用 512 条左右真实 / 通用混合数据）；
2.  **lm\_head 与 embedding 通常不量化**；
3.  分组大小 128 为常用折中；更小更准但更慢更大；
4.  量化后**必须评测**：PPL、MMLU、业务集，见
    [量化精度评估](1029_MO_Quantization_LLM_Evaluation.md)；
5.  用 **Marlin** 等优化 kernel 才能获得显著加速（朴素反量化可能更慢）；
6.  大批高并发时（算力受限）W4A16 收益变小，可考虑 FP8 / W8A8，见 [FP8 与 FP4
    推理](1025_MO_Quantization_LLM_FP8FP4.md)；
7.  微调后的模型再量化，见 [微调后的合并与导出](0992_LM_FT_ExportMerge.md)；
8.  量化与吞吐实测见 [量化与吞吐实测](1030_MO_Quantization_LLM_Benchmark.md)。

## Reference

  - [GPTQ](https://arxiv.org/abs/2210.17323)
  - [AWQ](https://arxiv.org/abs/2306.00978)
  - [Marlin kernel](https://github.com/IST-DASLab/marlin)
  - [llm-compressor](https://github.com/vllm-project/llm-compressor)
  - [AutoAWQ](https://github.com/casper-hansen/AutoAWQ)
