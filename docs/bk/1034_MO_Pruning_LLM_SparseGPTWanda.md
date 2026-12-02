-----

| Title     | MO Pruning LLM SparseGPTWanda                          |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-02T11:24:24Z`                                 |
| Updated @ | `2026-12-02T11:24:24Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1034) |

-----

# SparseGPT 与 Wanda

**SparseGPT** 和 **Wanda** 是针对 LLM
的**一次性（one-shot）后训练剪枝**方法：不需要重新训练，用少量校准数据就能把权重剪掉
50% 左右，PPL 几乎不变。属于 [LM RoadMap](0858_LM_RoadMap.md)，硬件加速见 [2:4
稀疏推理](1033_MO_Pruning_LLM_Sparse24.md)。

## 问题设定

对线性层 $W\\in\\mathbb{R}^{d\_{\\text{out}}\\times d\_{\\text{in}}}$，给定校准输入
$X$，求稀疏掩码与权重 $\\hat W$，使层输出误差最小：

$$ \\min\_{\\hat W,\\ \\text{稀疏度}=p}\\ \\lVert WX-\\hat WX\\rVert\_F^2
$$

其中：$X\\in\\mathbb{R}^{d\_{\\text{in}}\\times n}$ 是校准数据在该层的输入；$p$
是目标稀疏率。**幅度剪枝**（按 $|W|$ 大小）在大模型上表现差，因为 LLM
里不同输入通道的激活尺度差异巨大。

## SparseGPT

借助 OBS（Optimal Brain Surgeon）：剪掉权重 $w\_q$ 后，用 Hessian 逆把误差补偿到其余权重：

$$ \\delta w=-\\frac{w\_q}{\[H^{-1}\]*{qq}},H^{-1}*{:,q},\\qquad
H=XX^\\top $$

其中：$H$ 是层的 Hessian；$\[H^{-1}\]\_{qq}$ 是其对角元素；$\\delta w$
是对其他权重的最优更新。SparseGPT 的关键工程：

  - 逐列处理，**自适应掩码选择**：按 $\\dfrac{w\_{ij}^2}{\[H^{-1}\]\_{jj}}$
    选出每块中最不重要的权重；
  - 用 Cholesky 分解和惰性批量更新，使 **175B 模型在单 GPU 上 4–5 小时**完成；
  - 可同时做**剪枝 + 量化**（联合压缩）；
  - 支持\*\*半结构化（2:4、4:8）\*\*与非结构化；
  - 50% 非结构化稀疏时，OPT-175B / BLOOM-176B 的 PPL 几乎不变；模型越大越"耐剪"。

## Wanda（Pruning by Weights and activations）

更简单：**权重幅度 × 对应输入激活的范数**作为重要性：

$$ S\_{ij}=|W\_{ij}|\\cdot\\lVert X\_j\\rVert\_2 $$

其中：$W\_{ij}$ 是第 $i$ 个输出神经元对第 $j$ 个输入通道的权重；$\\lVert X\_j\\rVert\_2$
是校准数据中第 $j$ 个输入通道激活的 $\\ell\_2$ 范数。**对每个输出神经元**（每一行）单独比较并删除
$S\_{ij}$ 最小的 $p$ 比例（逐输出比较是关键，优于逐层或全局）。

特点：

  - **无需 Hessian、无需权重更新**，只需一次前向统计激活范数，速度比 SparseGPT 快 **数百倍**（7B
    模型数十秒）；
  - 精度在 50% 非结构化与 2:4 下接近 SparseGPT（2:4 时略逊）；
  - 实现几行代码，易于扩展（如 **OWL** 为各层分配不同稀疏率）。

## 对比

| 维度      | SparseGPT       | Wanda      | 幅度剪枝   |
| ------- | --------------- | ---------- | ------ |
| 重要性     | Hessian 加权的 OBS | $          | W      |
| 是否更新权重  | **是**（误差补偿）     | 否          | 否      |
| 计算成本    | 较高（小时级）         | **极低（秒级）** | 最低     |
| 50% 精度  | 很好              | 很好         | 差（大模型） |
| 2:4 精度  | 更好              | 稍弱         | 差      |
| 是否可联合量化 | 是               | 可后接量化      | —      |

表中四列：维度、SparseGPT、Wanda、幅度剪枝。

## 使用

``` python
# llm-compressor：SparseGPT 2:4，产出可用于 vLLM 的模型
from llmcompressor.modifiers.pruning import SparseGPTModifier
from llmcompressor import oneshot
recipe = SparseGPTModifier(sparsity=0.5, mask_structure="2:4", targets=["re:.*q_proj", "re:.*k_proj", "re:.*v_proj",
                                                                       "re:.*o_proj", "re:.*gate_proj", "re:.*up_proj", "re:.*down_proj"])
oneshot(model="meta-llama/Llama-3.1-8B-Instruct", dataset="open_platypus", recipe=recipe,
        num_calibration_samples=512, max_seq_length=2048, output_dir="llama8b-2of4")
```

Wanda 官方仓库提供 `main.py --prune_method wanda --sparsity_ratio 0.5
--sparsity_type unstructured|2:4`。

## 实践要点

1.  **校准数据**：128–512 条、长度 2048，来自通用语料（C4 / WikiText）或业务分布；
2.  **稀疏率**：50% 是"安全区"；\> 60% PPL 快速上升，需恢复训练；
3.  **哪些层不剪**：`lm_head`、嵌入通常不剪；首尾层更敏感，可降低稀疏率；
4.  **逐层非均匀稀疏**（OWL、BESA）提升精度；
5.  **恢复**：剪枝后少量继续预训练 / 蒸馏 / LoRA 微调可补回大部分损失，见
    [蒸馏小模型实战](1036_MO_KD_LLM_Practice.md)；
6.  **加速兑现**：**非结构化稀疏在 GPU 上基本没有速度收益**，要用 2:4 / 结构化才行；
7.  **评测**：PPL 之外必须测推理 / 代码 / 长上下文，见
    [量化精度评估](1029_MO_Quantization_LLM_Evaluation.md)；
8.  组合：**剪枝 + 量化**见 [GPTQ 与 AWQ](1022_MO_Quantization_LLM_GPTQAWQ.md)。

## Reference

  - [SparseGPT](https://arxiv.org/abs/2301.00774)
  - [Wanda: A Simple and Effective Pruning Approach for
    LLMs](https://arxiv.org/abs/2306.11695)
  - [OWL: Outlier Weighed Layerwise
    Sparsity](https://arxiv.org/abs/2310.05175)
  - [Optimal Brain
    Surgeon](https://authors.library.caltech.edu/records/ghh3d-6n337)
