-----

| Title     | ML Tasks TimeSeries ML NAS                             |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T04:39:35Z`                                 |
| Updated @ | `2026-12-05T04:39:35Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1436) |

-----

# 神经架构搜索 时序

**神经架构搜索（Neural Architecture
Search，NAS）**在预先定义的搜索空间里自动寻找网络结构。把它用到时间序列上，目标是自动决定**回看窗口、层数、通道数、算子类型（卷积/循环/注意力/线性）**等。需要先说明：时序基准上的最强结果常来自简单结构（见
[DLinear](0630_ML_Tasks_TimeSeries_Deep_DLinear.md)、[MLP 与 Transformer
之争](1281_ML_Tasks_TimeSeries_Deep_MLPvsTransformer.md)），因此 NAS
的价值更多在**特定数据的定制与资源受限场景**，而不是追逐榜单。

## 搜索三要素

| 要素   | 时序中的典型选择                                    |
| ---- | ------------------------------------------- |
| 搜索空间 | 回看长度 $L$、patch 大小、卷积核与膨胀率、是否通道独立、归一化方式、分解模块 |
| 搜索策略 | 随机搜索、贝叶斯优化、进化算法、可微分搜索（DARTS）、强化学习           |
| 评估策略 | 在滚动验证窗口上的误差；用早停、低保真（少 epoch/小数据子集）、权重共享降低成本 |

## 可微分搜索的形式

DARTS 把离散选择松弛为连续混合：

$$
\\bar{o}^{(i,j)}(x)=\\sum\_{o\\in\\mathcal{O}}\\frac{\\exp(\\alpha\_o^{(i,j)})}{\\sum\_{o'}\\exp(\\alpha\_{o'}^{(i,j)})},o(x)
$$

其中：

  - $\\mathcal{O}$：候选算子集合（如 TCN 块、LSTM、线性层、恒等映射）
  - $\\alpha^{(i,j)}\_o$：边 $(i,j)$ 上算子 $o$ 的结构参数，与网络权重交替优化
  - 搜索结束后取每条边 $\\arg\\max\_o\\alpha\_o$ 得到离散结构，再重新训练

## 实践注意

  - **验证必须按时间切分**，否则搜索会过拟合到泄漏信息，见
    [时序训练验证划分](1274_ML_Tasks_TimeSeries_Deep_TrainingSplit.md)。
  - 搜索空间越大越容易**过拟合验证集**；用多个滚动窗口并报告方差。
  - 轻量替代：用 [Optuna](1276_ML_Tasks_TimeSeries_Deep_HPOOptuna.md)
    搜超参数，通常已覆盖 NAS 的大部分收益。
  - 资源受限设备可把"延迟/参数量"作为多目标约束（硬件感知 NAS）。

## Reference

  - Liu, Simonyan & Yang, *DARTS: Differentiable Architecture Search*,
    ICLR 2019
  - Elsken, Metzen & Hutter, *Neural Architecture Search: A Survey*,
    JMLR 2019
  - Zeng et al., *Are Transformers Effective for Time Series
    Forecasting?*, AAAI 2023
