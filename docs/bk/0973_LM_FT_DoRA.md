-----

| Title     | LM FT DoRA                                            |
| --------- | ----------------------------------------------------- |
| Created @ | `2026-12-02T10:59:52Z`                                |
| Updated @ | `2026-12-02T10:59:52Z`                                |
| Labels    | \`\`                                                  |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/973) |

-----

# DoRA 与 LoRA+

LoRA 有一系列改进变体。**DoRA** 把权重分解为"方向 + 幅度"分别学习，更接近全参微调的学习模式；**LoRA+** 给
$A$、$B$ 两个矩阵设置不同学习率，加快收敛。属于 [LM RoadMap](0858_LM_RoadMap.md)，基础见
[LoRA](0406_LM_FT_LoRA.md)，超参选择见 [LoRA 秩与目标层选择](0972_LM_FT_LoRARank.md)。

## DoRA：权重分解低秩适配

把预训练权重 $W\_0$ 按列分解为**幅度**与**方向**：

$$ W\_0=m,\\frac{V}{\\lVert V\\rVert\_c} $$

其中：$V=W\_0$ 是方向矩阵；$\\lVert\\cdot\\rVert\_c$
是逐列范数；$m\\in\\mathbb{R}^{1\\times k}$ 是每列的幅度向量。DoRA 对**方向**用
LoRA 低秩更新，对**幅度**直接训练：

$$ W'=m,\\frac{W\_0+BA}{\\lVert W\_0+BA\\rVert\_c} $$

其中：$B,A$ 是低秩矩阵；$m$ 是可训练的幅度向量（初始化为 $\\lVert
W\_0\\rVert\_c$）。作者观察到：全参微调时幅度与方向的变化**相关性为负、更灵活**，而
LoRA 二者耦合；DoRA 解耦后学习模式更像全参，在同等秩下效果更好（尤其低秩 $r$ 时）。

``` mermaid
flowchart LR
    W["W0（冻结）"] --> D["方向：W0 + BA，按列归一化"]
    BA["低秩 B·A（可训练）"] --> D
    M["幅度向量 m（可训练）"] --> O["W' = m × 方向"]
    D --> O
```

图中：方向分支用低秩更新，幅度分支单独训练；推理前可合并成一个普通权重矩阵。

## DoRA 的实用信息

  - **额外参数很少**：仅多一个 $k$ 维幅度向量 / 层；
  - **训练开销**：需要额外计算列范数，显存与时间比 LoRA 略高（约 +10%–30%）；PEFT 已支持
    `use_dora=True`；
  - **可合并**：推理无额外开销，与 LoRA 相同，见 [微调后的合并与导出](0992_LM_FT_ExportMerge.md)；
  - **收益**：在常识推理、视觉指令微调等基准上平均提升 1–3 个点，低秩时更明显。

<!-- end list -->

``` python
from peft import LoraConfig
cfg = LoraConfig(r=16, lora_alpha=32, target_modules="all-linear", use_dora=True, task_type="CAUSAL_LM")
```

## LoRA+：不同学习率

在宽网络上，$A$ 与 $B$ 用同一学习率时特征学习效率不佳。LoRA+ 理论证明应让 $B$ 的学习率更大：

$$ \\eta\_B=\\lambda,\\eta\_A,\\qquad \\lambda\\approx 2^{4}=16 $$

其中：$\\eta\_A,\\eta\_B$ 分别是 $A$、$B$ 的学习率；$\\lambda$ 是比例（常取
8–32，需调）。结果：收敛更快（最高约 2
倍加速），精度略有提升，且没有额外显存。实现上只是优化器分组设置不同
lr。

## 其他 LoRA 变体

| 变体                   | 思路                            | 参考                                                      |
| -------------------- | ----------------------------- | ------------------------------------------------------- |
| **QLoRA**            | 4 bit 量化基座 + LoRA             | 见 [QLoRA](0567_LM_FT_QLoRA.md)                          |
| **AdaLoRA**          | 按重要性自适应分配各层秩                  | 见 [AdaLoRA](0491_LM_FT_AdaLoRA.md)                      |
| **rsLoRA**           | 缩放 $\\alpha/\\sqrt r$，大秩稳定    | 见 [LoRA 秩与目标层选择](0972_LM_FT_LoRARank.md)                |
| **PiSSA**            | 用 $W\_0$ 的主奇异分量初始化 $A,B$，冻结残差 | 收敛更快                                                    |
| **LoRA-GA / MiLoRA** | 改进初始化（梯度对齐 / 次要奇异分量）          | 加速或保留知识                                                 |
| **VeRA**             | 共享冻结随机矩阵，只训练缩放向量              | 参数极少                                                    |
| **LoHa / LoKr**      | 哈达玛积 / Kronecker 积分解          | 见 [LoHa](0492_LM_FT_LoHa.md)、[LoKr](0493_LM_FT_LoKr.md) |
| **GaLore**           | 梯度低秩投影，全参训练                   | 见 [GaLore ReLoRA](0569_LM_FT_GaLoreReLoRA.md)           |

表中三列：变体、思路、参考。

## 选择建议

1.  默认用 **LoRA（所有线性层，r=16）**；
2.  想榨取一点精度、能接受轻微开销 → **DoRA**；
3.  想缩短训练时间 → **LoRA+** 或 PiSSA 初始化；
4.  显存紧张 → **QLoRA**（可叠加 DoRA）；
5.  任何变体都应在**自己的数据与评测**上对比，增益往往小于超参与数据质量的影响。

## Reference

  - [DoRA: Weight-Decomposed Low-Rank
    Adaptation](https://arxiv.org/abs/2402.09353)
  - [LoRA+](https://arxiv.org/abs/2402.12354)
  - [PiSSA](https://arxiv.org/abs/2404.02948)
  - [VeRA](https://arxiv.org/abs/2310.11454)
