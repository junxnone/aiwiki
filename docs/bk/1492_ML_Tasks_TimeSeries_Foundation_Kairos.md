-----

| Title     | ML Tasks TimeSeries Foundation Kairos                  |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T04:54:42Z`                                 |
| Updated @ | `2026-12-05T04:54:42Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1492) |

-----

# Kairos

**Kairos** 针对时序基础模型的两个**适应性**问题：**不同序列的信息密度差别很大**（有的平滑、有的剧烈），固定大小的 patch
会在平滑段浪费 token、在剧烈段丢细节；**不同序列的时间尺度不同**，固定的位置编码难以泛化。Kairos 提出**动态 patch
大小**与**实例自适应的位置编码**。

## 两个核心模块

| 模块                          | 做法                                  | 解决的问题                                 |
| --------------------------- | ----------------------------------- | ------------------------------------- |
| Mixture-of-Size 动态 patching | 同一序列用多种 patch 大小切分，由路由根据局部信息密度选择/混合 | 平滑区域用大 patch 省 token，复杂区域用小 patch 保细节 |
| 实例自适应 RoPE（IARoPE）          | 根据每条序列的主导周期等特性**调整 RoPE 的频率**       | 不同时间尺度的数据共享同一位置编码机制                   |

## 位置编码的自适应

RoPE 的旋转角为 $m\\theta\_i$，Kairos 对每个实例学习缩放：

$$ \\theta\_i^{(x)}=\\theta\_i\\cdot s(x),\\qquad \\langle
R\_{m}^{(x)}q,\\ R\_{n}^{(x)}k\\rangle=q^{\\top}R\_{n-m}^{(x)}k $$

其中：

  - $\\theta\_i$：RoPE 的基准频率，见 [RoPE
    与相对位置编码](1469_ML_Tasks_TimeSeries_Deep_RoPE.md)；$s(x)$：由序列
    $x$ 估计的缩放因子，使位置编码的"周期"与序列的自然周期对齐
  - 以上为概念性写法，具体参数化以论文为准

## 与其他模型的比较

| 模型      | patch 处理                                                                  | 位置编码           |
| ------- | ------------------------------------------------------------------------- | -------------- |
| Chronos | 量化 token（无 patch）                                                         | 标准             |
| TimesFM | 固定 patch                                                                  | 绝对位置           |
| Moirai  | 多 patch 大小按频率选择，见 [Moirai](0657_ML_Tasks_TimeSeries_Foundation_Moirai.md) | RoPE           |
| Kairos  | **动态** patch，信息密度自适应                                                      | **实例自适应** RoPE |

## 使用提示

  - 适合**数据集中混合了平滑与高波动序列**的场景。
  - 需要在 [GIFT-Eval](1347_ML_Tasks_TimeSeries_Foundation_GIFTEval.md)
    等基准上对照；自适应机制带来的收益要用消融验证，见
    [消融实验与超参数公平比较](1318_ML_Tasks_TimeSeries_Eval_Ablation.md)。
  - 动态 patch 的可变 token 数使批处理实现更复杂，部署时注意吞吐。

## Reference

  - Feng et al., *Kairos: Towards Adaptive and Generalizable Time Series
    Foundation Models*, 2025
  - Su et al., *RoFormer: Enhanced Transformer with Rotary Position
    Embedding*, 2021
