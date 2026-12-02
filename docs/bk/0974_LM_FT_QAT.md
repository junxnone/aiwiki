-----

| Title     | LM FT QAT                                             |
| --------- | ----------------------------------------------------- |
| Created @ | `2026-12-02T10:59:56Z`                                |
| Updated @ | `2026-12-02T10:59:56Z`                                |
| Labels    | \`\`                                                  |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/974) |

-----

# 量化感知微调

量化会损失精度，**量化感知微调**让模型在训练 / 微调阶段就"适应"低比特权重。LLM 里有两种常见含义：**QLoRA**（4 bit
冻结基座 + 高精度 LoRA，目的是省显存）和 **QAT / 量化感知训练**（在前向中模拟量化，目的是恢复低比特精度）。属于
[LM RoadMap](0858_LM_RoadMap.md)，量化基础见
[QAT](0703_MO_Quantization_QAT.md)。

## 三种思路对比

| 方案                             | 做法                                    | 目的           | 产物                                                        |
| ------------------------------ | ------------------------------------- | ------------ | --------------------------------------------------------- |
| **PTQ**（GPTQ / AWQ）            | 训练后量化，不再训练                            | 快速压缩         | 低比特模型，见 [GPTQ 与 AWQ](1022_MO_Quantization_LLM_GPTQAWQ.md) |
| **QLoRA**                      | 基座量化为 NF4 冻结，训练 LoRA（BF16）            | **省微调显存**    | LoRA 适配器；推理可用 4 bit 基座 + LoRA，或合并后再量化                     |
| **QAT**                        | 前向用"伪量化"（量化 → 反量化），反向用 STE 传梯度，更新全部权重 | **恢复低比特精度**  | 针对目标比特优化的权重                                               |
| **QA-LoRA / LoftQ / IR-QLoRA** | 让 LoRA 与量化共同设计，减少量化误差                 | 微调后可直接得到量化模型 | 量化 + 适配器一体                                                |

表中四列：方案、做法、目的、产物。

## QAT：伪量化与 STE

前向对权重做量化再反量化：

$$ \\hat
W=s\\cdot\\text{clip}\!\\left(\\text{round}\!\\left(\\frac{W}{s}\\right),,q\_{\\min},,q\_{\\max}\\right)
$$

其中：$s$ 是缩放因子（逐通道或分组）；$q\_{\\min},q\_{\\max}$ 是整数范围（如 INT4 为
$-8\\sim7$）。`round` 不可导，反向用**直通估计器（STE）**：

$$ \\frac{\\partial \\hat W}{\\partial W}\\approx 1\\quad(\\text{在 clip
范围内}) $$

其中：STE 假设 round 的梯度为 1，使梯度能穿过量化操作更新原始 FP 权重。

``` mermaid
flowchart LR
    W["FP 权重 W"] --> Q["伪量化 Ŵ"] --> F["前向计算与 loss"] --> G["反向（STE）"] --> U["更新 W"] --> W
    U --> E["训练结束：导出真实低比特权重"]
```

图中：训练中始终保留高精度 $W$，每步临时伪量化用于前向；训练完成后把 $W$ 真正量化导出。

## LLM 的 QAT 实践

  - **成本**：全参 QAT 需要显存与算力接近全参微调，且需较多数据（几亿 token）；
  - **数据**：常用原模型自生成数据（data-free，如 LLM-QAT）或高质量语料 + 知识蒸馏（用 FP 模型做教师）；
  - **适合场景**：4 bit 以下（3 bit、2 bit）或 PTQ 精度损失明显的小模型、端侧模型；
  - **工具**：PyTorch **torchao**（QAT API）、Meta ExecuTorch、Hugging Face
    Optimum、LLM-QAT；
  - **LoRA-QAT**：只训练 LoRA 并带伪量化，成本低很多（QA-LoRA、EfficientQAT 等）。

## QLoRA 要点（回顾）

1.  **NF4** 数据类型，对正态分布权重信息论最优；
2.  **双重量化**：量化常数再量化，节省约 0.4 bit/参数；
3.  **分页优化器**：避免显存峰值 OOM；
4.  计算时把 4 bit 权重**反量化为 BF16** 再参与矩阵乘；
5.  LoRA 覆盖所有线性层才能匹配全参精度。

详见 [QLoRA](0567_LM_FT_QLoRA.md)、[LLM.int8 与
NF4](1026_MO_Quantization_LLM_Int8NF4.md)。

## 如何选择

``` mermaid
flowchart TD
    A["目标"] --> B{"只想微调时省显存?"}
    B -- "是" --> C["QLoRA"]
    B -- "否，要部署低比特模型" --> D{"PTQ 精度够?"}
    D -- "够（≥4bit 大模型）" --> E["PTQ：GPTQ / AWQ"]
    D -- "不够（≤3bit / 小模型）" --> F["QAT 或 LoRA-QAT + 蒸馏"]
```

图中：只要精度满足，优先用最便宜的 PTQ；确实不够再上 QAT。

## 注意

  - 合并 QLoRA 适配器到量化基座会引入**二次量化误差**；通常先合并到 BF16 权重再重新量化，见
    [微调后的合并与导出](0992_LM_FT_ExportMerge.md)；
  - QAT 的评估要在**真实量化后的模型**上做，见
    [量化精度评估](1029_MO_Quantization_LLM_Evaluation.md)；
  - 激活量化（W8A8）的 QAT 更难，需处理离群值，见
    [SmoothQuant](1023_MO_Quantization_LLM_SmoothQuant.md)。

## Reference

  - [QLoRA](https://arxiv.org/abs/2305.14314)
  - [LLM-QAT](https://arxiv.org/abs/2305.17888)
  - [LoftQ](https://arxiv.org/abs/2310.08659)
  - [EfficientQAT](https://arxiv.org/abs/2407.11062)
  - [torchao
    QAT](https://github.com/pytorch/ao/tree/main/torchao/quantization/qat)
