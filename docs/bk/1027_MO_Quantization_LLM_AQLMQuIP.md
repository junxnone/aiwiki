-----

| Title     | MO Quantization LLM AQLMQuIP                           |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-02T11:18:42Z`                                 |
| Updated @ | `2026-12-02T11:18:42Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1027) |

-----

# AQLM 与 QuIP 低比特

当权重量化降到 **2–3 bit** 时，传统的"逐权重标量量化"精度会崩溃。**AQLM、QuIP / QuIP\#、VPTQ**
等方法用**向量量化 / 码本 / 随机旋转**在 2 bit 附近保持可用精度。属于 [LM
RoadMap](0858_LM_RoadMap.md)，低比特基础见
[低比特量化](0704_MO_Quantization_LowBit.md)。

## 为什么 2 bit 很难

标量量化在 2 bit 只有 4 个取值，LLM 权重中的**离群值**与**相关性**使误差难以控制。突破方向：

1.  **让权重更"好量化"**（不相干处理：随机正交旋转，消除离群）；
2.  **多个权重联合量化**（向量量化 / 码本，用更复杂的"形状"逼近高维分布）；
3.  **更好的优化**（微调码本与剩余参数，端到端校准）。

## QuIP / QuIP\#

**QuIP（Quantization with Incoherence Processing）**：证明当**权重与 Hessian
都是"不相干（incoherent）"**时，量化误差更小。做法：用**随机正交矩阵**（Kronecker
积结构的随机旋转，高效）左右乘权重：

$$ \\tilde W=U,W,V^\\top,\\qquad \\tilde H=V,H,V^\\top $$

其中：$U,V$ 是随机正交矩阵；$W$ 是权重；$H$ 是 Hessian。旋转后权重分布更平、无离群值，再用自适应舍入（类似 GPTQ 的
LDLQ）量化；推理时对输入激活做相应的逆旋转（可快速实现）。

**QuIP\#**：用**随机哈达玛变换**代替 Kronecker 随机矩阵（更快），并用 **E8 格点码本（E8P）**做向量量化——8
维向量按最优格点编码，在 2 bit 下比标量量化精度显著更好；再加**层间微调**。QuIP\# 在 2 bit 下让 LLaMA-2-70B
接近 FP16 水准。

旋转思想后续被 **QuaRot、SpinQuant** 用于激活量化，见
[SmoothQuant](1023_MO_Quantization_LLM_SmoothQuant.md)。

## AQLM（Additive Quantization for LLMs）

借鉴信息检索中的**加性量化（Additive Quantization, AQ）**：把每组 $g$ 个权重表示为 **$M$
个码本向量之和**：

$$ \\hat{\\mathbf w}=\\sum\_{m=1}^{M}C\_m\\big\[b\_m\\big\],\\quad
b\_m\\in{0,\\dots,2^{B}-1} $$

其中：$\\mathbf w\\in\\mathbb{R}^{g}$ 是一组（如 8
个）权重；$C\_m\\in\\mathbb{R}^{2^B\\times g}$ 是第 $m$ 个码本；$b\_m$ 是第
$m$ 个码本的索引（$B$ 比特）；每组权重只存 $M$ 个索引，平均每权重 $\\frac{MB}{g}$
bit（例：$M=1,B=16,g=8$ → 2 bit）。

训练：先用**束搜索**为每组找最优码字组合（最小化层输出误差 $\\lVert WX-\\hat
WX\\rVert$），再**联合优化码本与缩放**（反向传播），最后可对整个模型**块间微调**。结果：**2
bit 下的 Pareto 最优**，Mixtral、LLaMA-2 70B 在 2–2.5 bit 保持较高质量。

**代价**：量化**耗时极长**（70B 需多日 GPU），解码需**查码本 + 求和**，要专用 kernel；batch=1 时可比
FP16 快（带宽省），大批吞吐不一定占优。

## 其他相关方法

| 方法                        | 思路                      | 备注                                                         |
| ------------------------- | ----------------------- | ---------------------------------------------------------- |
| **VPTQ**                  | 向量后训练量化，残差 + 异常点分离码本    | 1–2 bit，量化更快                                               |
| **GPTVQ**                 | GPTQ + 向量量化             |                                                            |
| **QTIP**                  | 格码（trellis coded）量化，超高效 | 2–4 bit 接近理论极限                                             |
| **AutoRound / SignRound** | 学习舍入偏移，轻量               | 2–4 bit，导出 GPTQ / AWQ 格式                                   |
| **HQQ**                   | 半二次量化，无需校准              | 极快，可用于在线量化                                                 |
| **BitNet b1.58 / 三值 LLM** | **训练时**即用 {-1,0,1} 权重   | 需从头训练，见 [Frontier：小模型新进展](1176_LM_Frontier_SmallModels.md) |
| **EfficientQAT**          | 块级 + 端到端 QAT            | 2–4 bit，见 [量化感知微调](0974_LM_FT_QAT.md)                      |

表中三列：方法、思路、备注。

## 精度—体积权衡

经验规律：**同样的内存预算，更大模型低比特常优于更小模型高比特**（"4 bit 的大模型 \> 8 bit 的小模型"）；到 **2
bit** 时，要求量化方法足够先进，且 **≥ 30B 的大模型更耐量化**，小模型 2 bit
往往不可用。大致比较（LLaMA-2-70B，WikiText2 PPL，越低越好）：FP16
约 3.3；4 bit（GPTQ / AWQ）约 3.4–3.6；3 bit 约 3.7–4.0；2 bit（QuIP\# / AQLM）约
3.9–4.2；2 bit 标量（GPTQ）\> 10（崩溃）。

## 使用与现状

  - AQLM、QuIP\#、VPTQ 都提供**预量化模型**（Hugging Face）与 Transformers / vLLM
    推理支持（视版本）；
  - 推理需要**专用 kernel**，通用性与吞吐不及 AWQ / GPTQ / FP8；
  - 适合：**极度显存受限**（如 24GB 卡跑 70B、手机 / 边缘跑较大模型）、**batch 小的交互场景**；
  - 不适合：高并发数据中心服务（FP8 / W4A16 + 大批更合适，见 [FP8 与 FP4
    推理](1025_MO_Quantization_LLM_FP8FP4.md)）。

<!-- end list -->

``` python
# 例：加载预量化 AQLM 模型（需 pip install aqlm[gpu]）
from transformers import AutoModelForCausalLM
model = AutoModelForCausalLM.from_pretrained("ISTA-DASLab/Llama-2-70b-AQLM-2Bit-1x16-hf", device_map="auto", torch_dtype="auto")
```

## 评估要点

1.  PPL **不够**：2 bit 模型要测下游任务（MMLU、GSM8K、代码），推理 / 数学任务更敏感，见
    [量化精度评估](1029_MO_Quantization_LLM_Evaluation.md)；
2.  看**实际吞吐与延迟**，含 kernel 开销，见
    [量化与吞吐实测](1030_MO_Quantization_LLM_Benchmark.md)；
3.  量化后微调（PV-tuning、QLoRA 式）可补偿部分损失，见 [量化感知微调](0974_LM_FT_QAT.md)。

## Reference

  - [QuIP](https://arxiv.org/abs/2307.13304) /
    [QuIP\#](https://arxiv.org/abs/2402.04396)
  - [AQLM](https://arxiv.org/abs/2401.06118)
  - [VPTQ](https://arxiv.org/abs/2409.17066)
  - [QTIP](https://arxiv.org/abs/2406.11235)
  - [PV-Tuning](https://arxiv.org/abs/2405.14852)
