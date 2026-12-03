-----

| Title     | ML Tasks TimeSeries Metrics MAEMSE                     |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-03T04:14:24Z`                                 |
| Updated @ | `2026-12-03T04:14:24Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1310) |

-----

# MAE MSE RMSE 与尺度问题

评估点预测最基本的一类指标是**尺度相关（scale-dependent）误差**：MAE、MSE、RMSE。它们定义简单、可直接解释（误差与数据同单位），但也因此带来一个关键限制：**不同尺度的序列之间不可比较，也不能直接平均**。理解它们的性质（对异常值、最优预测量、可加性）和尺度问题的处理，是评估的基础。其他指标见
[MAPE sMAPE
MASE](1311_ML_Tasks_TimeSeries_Metrics_MAPEMASE.md)、[回归评估指标](0710_ML_Metrics_Regression.md)，总览见
[时间序列评估指标](0610_ML_Tasks_TimeSeries_Metrics.md)。

## 定义

设真实值 $y\_t$，预测 $\\hat y\_t$，评估点数 $n$，误差 $e\_t=y\_t-\\hat y\_t$：

$$ \\text{MAE}=\\frac1n\\sum\_{t}\\lvert e\_t\\rvert,\\qquad
\\text{MSE}=\\frac1n\\sum\_{t}e\_t^{2},\\qquad
\\text{RMSE}=\\sqrt{\\text{MSE}} $$

其中：

  - MAE（平均绝对误差）：误差的平均大小，单位与数据相同；
  - MSE（均方误差）：平方后平均，对大误差**惩罚更重**；
  - RMSE：MSE 的平方根，**单位恢复为数据单位**，便于解释；
  - 三者都是**越小越好**，且都**依赖数据的尺度**。

## 性质比较

| 性质         | MAE             | MSE          | RMSE                     |
| ---------- | --------------- | ------------ | ------------------------ |
| 单位         | 与 $y$ 相同        | $y$ 的平方      | 与 $y$ 相同                 |
| 对异常值       | 较稳健（线性）         | **非常敏感**（平方） | 敏感                       |
| **最优点预测量** | **中位数**（条件分布）   | **均值**（条件期望） | 均值                       |
| 可微性        | 在 0 处不可导        | 处处可导，易优化     | 同 MSE                    |
| 可加性        | 序列、时间点上可直接平均    | 同            | **不可加**（跨序列需先平均 MSE 再开方） |
| 解释         | 平均偏离多少          | 方差意义         | 典型偏离幅度                   |
| 与 $y$ 分布   | 对偏态分布，MAE 倾向中位数 | 倾向均值（受长尾拉动）  | 同 MSE                    |

**最优预测量**很重要：不同指标"想要"不同的点预测。若在偏态数据上用 MSE 训练，模型预测均值；用 MAE
训练，模型预测中位数。**训练损失与评估指标应保持一致**，否则优化目标与评价不吻合，见
[分位数损失 覆盖率 与
CRPS](1312_ML_Tasks_TimeSeries_Metrics_QuantileCoverage.md)。MAE 是
$\\tau=0.5$ 的分位数损失的两倍。

## 尺度问题

``` mermaid
flowchart TD
    A["多条序列 不同量级"] --> B{"直接平均 MAE 或 RMSE"}
    B --> C["大尺度序列主导 结果 小序列 几乎不起作用"]
    C --> D["解决 归一化 误差"]
    D --> E["百分比误差 MAPE sMAPE"]
    D --> F["缩放误差 MASE RMSSE"]
    D --> G["相对基线误差 RelMAE"]
    D --> H["WAPE 加权绝对百分比"]
```

图中：量级不同的序列直接平均会被大尺度序列主导，需通过归一化指标消除尺度。结论：**跨序列汇总一律用无量纲指标**。

示例：序列 A 的量级约 $10^6$，序列 B 约 $10$。两者各自 MAE 分别为 $5\\times10^4$ 与 $1$，平均 MAE
≈ $2.5\\times10^4$ 完全由 A 决定，B 的改进毫无体现。

| 处理尺度的方法          | 公式                                                                  | 说明                                                                                                        |
| ---------------- | ------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| **WAPE / wMAPE** | $\\dfrac{\\sum\_t\\lvert e\_t\\rvert}{\\sum\_t\\lvert y\_t\\rvert}$ | 加权绝对百分比误差，**对大序列加权**，业务上等价"总误差占总量的比例"；真值总和为零时不可用                                                          |
| **MASE**         | $\\dfrac{\\text{MAE}}{\\text{MAE}\_{\\text{naive}}}$                | 以朴素预测的样本内 MAE 缩放，见 [MAPE sMAPE MASE](1311_ML_Tasks_TimeSeries_Metrics_MAPEMASE.md)                        |
| **RMSSE**        | $\\sqrt{\\dfrac{\\text{MSE}}{\\text{MSE}\_{\\text{naive}}}}$        | M5 使用，MASE 的平方版                                                                                           |
| **相对误差 RelMAE**  | $\\dfrac{\\text{MAE}}{\\text{MAE}\_{\\text{benchmark}}}$            | 以某基准模型为分母                                                                                                 |
| **归一化 RMSE**     | $\\dfrac{\\text{RMSE}}{\\bar y}$ 或 $/(\\max y-\\min y)$             | 用均值或极差归一，常见于能源与气象                                                                                         |
| **z-score 空间**   | 先对每条序列标准化再算 MAE/MSE                                                 | LTSF 基准惯例（在**标准化空间**），不能与原尺度混用，见 [长期预测基准协议 与 Drop-last 陷阱](1316_ML_Tasks_TimeSeries_Eval_LTSFProtocol.md) |
| **对数/比值误差**      | $\\log\\hat y-\\log y$                                              | 乘性误差，要求 $y\>0$                                                                                            |

## 汇总时的注意事项

1.  **先在序列内聚合再跨序列聚合**：时间平均 → 序列平均；
2.  **RMSE 的汇总**：对 MSE 平均后再开方，而不是对各序列 RMSE 平均：

$$
\\text{RMSE}*{\\text{agg}}=\\sqrt{\\frac1K\\sum*{k=1}^{K}\\text{MSE}\_k}
$$

其中 $K$ 为序列数，$\\text{MSE}\_k$ 为第 $k$ 条序列的 MSE；因为 RMSE 不可加，直接平均 RMSE 与整体
RMSE 不一致。

3.  **多步预测**：按预测步长 $h$ 分别计算（$\\text{MAE}\_h$），再平均，并展示随 $h$ 的变化曲线；
4.  **加权**：业务价值不同的序列应加权（如按销售额），见
    [零售与供应链需求预测](1199_ML_Tasks_TimeSeries_Scenario_Retail.md)；
5.  **稀疏/间歇序列**：MAE 在大量为 0 时会被"全部预测 0"最小化（预测中位数 0），MSE 则偏向均值；需要配套指标，见
    [间歇需求 Croston 与
    TSB](1248_ML_Tasks_TimeSeries_Classical_Croston.md)；
6.  **异常值**：个别极端点会使 RMSE 失真，同时报告 MAE 或稳健统计；
7.  **偏差**（ME，$\\frac1n\\sum e\_t$）：MAE/RMSE 不区分高估与低估，需要 ME 或 MPE
    检查系统性偏差。

## 如何选择

| 业务目标                 | 推荐指标                    |
| -------------------- | ----------------------- |
| 误差成本与误差大小线性相关        | **MAE**（预测中位数）          |
| 大误差代价高昂（平方惩罚），关心总体方差 | **RMSE / MSE**          |
| 跨序列比较                | **MASE / RMSSE / WAPE** |
| 总量层面（如总销量）的偏差        | WAPE、偏差                 |
| 需要不确定性评估             | **分位数损失 / CRPS**        |
| 论文复现 LTSF            | 在标准化空间报告 MSE/MAE（并说明）   |

## 代码

``` python
import numpy as np

def mae(y, p):  return np.mean(np.abs(y - p))
def mse(y, p):  return np.mean((y - p) ** 2)
def rmse(y, p): return np.sqrt(mse(y, p))
def wape(y, p): return np.abs(y - p).sum() / (np.abs(y).sum() + 1e-12)
def bias(y, p): return np.mean(p - y)

def mase(y, p, y_train, m=1):
    scale = np.mean(np.abs(y_train[m:] - y_train[:-m]))
    return np.mean(np.abs(y - p)) / scale

def aggregate_rmse(mse_list):
    return float(np.sqrt(np.mean(mse_list)))                   # 不要对 RMSE 求平均

# 多序列：先各序列计算，再按需汇总
per = {k: dict(mae=mae(Y[k], P[k]), mse=mse(Y[k], P[k]), mase=mase(Y[k], P[k], Ytr[k])) for k in Y}
```

## 实务建议

1.  同时报告 **MAE、RMSE、偏差**（至少），并说明聚合方式；
2.  **跨序列用无量纲指标**（MASE/RMSSE/WAPE）；
3.  训练损失与评估指标一致（MAE ↔ L1、MSE ↔ L2、分位数 ↔ pinball）；
4.  评估要按**预测步长分组**并在**多个回测起点**上平均，见 [滚动起点回测 expanding
    rolling](1314_ML_Tasks_TimeSeries_Eval_Backtesting.md)；
5.  比较模型时做显著性检验，见 [基线对比与显著性检验
    Diebold-Mariano](1315_ML_Tasks_TimeSeries_Eval_SignificanceTest.md)。

## Reference

  - [Hyndman & Koehler, Another look at measures of forecast accuracy
    (IJF, 2006)](https://doi.org/10.1016/j.ijforecast.2006.03.001)
  - [Forecasting: Principles and Practice - Evaluating point forecast
    accuracy](https://otexts.com/fpp3/accuracy.html)
  - [Gneiting, Making and Evaluating Point Forecasts (JASA, 2011,
    arXiv 0912.0902)](https://arxiv.org/abs/0912.0902)
  - [Hewamalage, Ackermann, Bergmeir, Forecast evaluation for data
    scientists: common pitfalls and best practices (DMKD, 2023,
    arXiv 2203.10716)](https://arxiv.org/abs/2203.10716)
