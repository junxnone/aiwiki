-----

| Title     | LM FT LoRARank                                        |
| --------- | ----------------------------------------------------- |
| Created @ | `2026-12-02T10:53:02Z`                                |
| Updated @ | `2026-12-02T10:53:02Z`                                |
| Labels    | \`\`                                                  |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/972) |

-----

# LoRA 秩与目标层选择

LoRA 的效果主要由几个超参决定：**秩 $r$**、**缩放系数 $\\alpha$**、**作用的目标层**、dropout
与学习率。本文给出选择经验。属于 [LM RoadMap](0858_LM_RoadMap.md)，LoRA 基础见
[LoRA 原理](0406_LM_FT_LoRA.md)，变体见 [DoRA 与 LoRA+](0973_LM_FT_DoRA.md)。

## 回顾

对冻结权重 $W\_0\\in\\mathbb{R}^{d\\times k}$ 加低秩增量：

$$ W=W\_0+\\frac{\\alpha}{r}BA,\\quad B\\in\\mathbb{R}^{d\\times r},\\
A\\in\\mathbb{R}^{r\\times k} $$

其中：$r\\ll\\min(d,k)$ 是秩；$\\alpha$ 是缩放；$B$ 初始化为 0，$A$
高斯初始化，使训练起点等于原模型。可训练参数量：

$$ N\_{\\text{LoRA}}=\\sum\_{\\text{目标层}} r,(d+k) $$

其中：每个目标矩阵贡献 $r(d+k)$ 个参数。例：LLaMA-7B（$d=k=4096$）对 $q,k,v,o$ 四类投影、32
层、$r=16$：$32\\times4\\times16\\times8192\\approx 16.8$M 参数，约占 0.25%。

## 秩 $r$ 的选择

| 秩         | 适用              | 说明              |
| --------- | --------------- | --------------- |
| 4–8       | 简单风格 / 格式适配、小数据 | 参数少，不易过拟合       |
| **16–64** | 通用指令微调的常用范围     | 8–16 是起点，数据多则上调 |
| 128–256   | 知识密集（代码、数学）、大数据 | 接近全参，显存与参数上升    |

> 256 | 一般无必要 | 不如直接全参，见 [全参数与 PEFT](0960_LM_FT_FullVsPEFT.md)

表中三列：秩、适用、说明。增大秩的收益**递减**；任务本征维度低时，$r=8$ 与 $r=64$
差别不大。数据越多、任务离预训练分布越远，所需的秩越高。

## 缩放 $\\alpha$

有效更新幅度由 $\\alpha/r$ 控制。常见约定：

  - $\\alpha=2r$ 或 $\\alpha=r$，改变 $r$ 时保持 $\\alpha/r$ 不变，则学习率无需重调；
  - **rsLoRA**：用 $\\alpha/\\sqrt{r}$ 替代 $\\alpha/r$，使大秩时训练更稳、效果随 $r$
    单调提升。

## 目标层选择

``` mermaid
flowchart TD
    A["Transformer 块"] --> B["注意力：q_proj、k_proj、v_proj、o_proj"]
    A --> C["MLP：gate_proj、up_proj、down_proj"]
    A --> D["嵌入 / lm_head"]
```

图中：LoRA 可挂在注意力投影、MLP 线性层，以及（需要时）嵌入层与输出头。

  - 原论文只调 $W\_q,W\_v$；现在的经验是：\*\*覆盖所有线性层（attention + MLP）\*\*效果最好——QLoRA
    论文指出这对匹配全参至关重要；
  - 同样参数预算下，**"低秩 + 更多层"优于"高秩 + 少层"**；
  - 需要新增语言 / 特殊 token 时，把 `embed_tokens` 和 `lm_head` 加入
    `modules_to_save`（全参训练），见 [词表扩展与中文化](0968_LM_FT_VocabExtension.md)；
  - PEFT 中可用 `target_modules="all-linear"` 自动选择。

## 推荐起点配置

``` python
from peft import LoraConfig
cfg = LoraConfig(r=16, lora_alpha=32, lora_dropout=0.05, bias="none",
                 target_modules="all-linear", task_type="CAUSAL_LM")
```

训练：学习率 $1\\times10^{-4}$～$2\\times10^{-4}$，3 个 epoch 以内，余弦调度，预热 3%，见
[指令微调 SFT 实践](0962_LM_FT_SFT.md)。

## 调参流程

1.  固定 $r=16,\\alpha=32$、所有线性层，跑基线；
2.  若欠拟合（训练 loss 高）：提高 $r$、学习率或 epoch；
3.  若过拟合（验证 loss 回升）：降低 $r$、加大 dropout、减少 epoch、增加数据；
4.  显存紧张：保持 $r$，QLoRA 把基座量化为 4 bit，见
    [微调显存估算](0987_LM_FT_MemoryEstimate.md)；
5.  记录每次配置与评测，见 [训练监控与排错](0952_LM_Train_Monitoring.md)。

## 常见误区

  - 以为 $r$ 越大越好——会过拟合并增加显存；
  - 忘记合并前后的缩放一致性，见 [微调后的合并与导出](0992_LM_FT_ExportMerge.md)；
  - LoRA 与全参使用**同一学习率**——LoRA 通常需要大约 10 倍的学习率；
  - 对量化基座训练时忽略计算精度（应使用 BF16 计算）。

## Reference

  - [LoRA](https://arxiv.org/abs/2106.09685)
  - [QLoRA](https://arxiv.org/abs/2305.14314)
  - [rsLoRA](https://arxiv.org/abs/2312.03732)
  - [LoRA Learns Less and Forgets
    Less](https://arxiv.org/abs/2405.09673)
  - [Thinking Machines: LoRA Without
    Regret](https://thinkingmachines.ai/blog/lora/)
