-----

| Title     | ML Tasks TimeSeries Deep TimeKAN                       |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T04:45:54Z`                                 |
| Updated @ | `2026-12-05T04:45:54Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1461) |

-----

# TimeKAN 与 KAN 时序

**KAN（Kolmogorov–Arnold Network）**把传统 MLP 的"节点上固定激活 +
边上线性权重"换成**边上可学习的一元函数**（样条或基函数），主张更好的可解释性与小数据拟合。把它放进时序里的代表是
**TimeKAN**：先把序列做**频率分解**（低频到高频逐级拆分），再对各频段用多阶 KAN 建模并**逐级融合**。同类工作还有
TKAN、KAN 作为 MLP 替换的各种尝试。

## KAN 的基本形式

$$
f(\\mathbf{x})=\\sum\_{q=1}^{2n+1}\\Phi\_q\\Bigl(\\sum\_{p=1}^{n}\\phi\_{q,p}(x\_p)\\Bigr)
$$

其中：

  - $x\_p$：第 $p$ 个输入分量；$n$：输入维度
  - $\\phi\_{q,p}$：**可学习的一元函数**（实践中用 B 样条或其他基函数参数化）；$\\Phi\_q$：外层一元函数
  - 该式来自 Kolmogorov–Arnold 表示定理；KAN 把它推广到任意宽深度的网络

## TimeKAN 的设计要点

| 模块       | 作用                           |
| -------- | ---------------------------- |
| 级联频率分解   | 把序列拆成多个频段，逐级从低到高处理           |
| 多阶 KAN   | 对每个频段用不同阶数的 KAN 表示，低频简单、高频复杂 |
| 频率上采样/融合 | 低频预测作为条件，帮助高频建模              |

## 如何看待

| 方面 | 说明                                                                                                                                                                                                  |
| -- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 优点 | 参数量较小、有分段函数可视化的可解释潜力                                                                                                                                                                                |
| 争议 | 在同等参数与调参预算下，KAN 对 MLP 的优势并不稳定；样条计算也更慢                                                                                                                                                               |
| 建议 | 与 [DLinear](0630_ML_Tasks_TimeSeries_Deep_DLinear.md)、[RLinear 与 NLinear](1459_ML_Tasks_TimeSeries_Deep_RLinearNLinear.md) 在统一协议下比较，并用 [随机种子方差](1449_ML_Tasks_TimeSeries_Deep_SeedVariance.md) 报告误差 |

在把 KAN 用于时序时，关键是确认收益来自**频率分解**还是 KAN 本身——需要做消融，见
[消融实验与超参数公平比较](1318_ML_Tasks_TimeSeries_Eval_Ablation.md)。

## Reference

  - Liu et al., *KAN: Kolmogorov–Arnold Networks*, ICLR 2025
  - Huang et al., *TimeKAN: KAN-based Frequency Decomposition Learning
    Architecture for Long-term Time Series Forecasting*, ICLR 2025
  - Genet & Inzirillo, *TKAN: Temporal Kolmogorov-Arnold Networks*, 2024
