-----

| Title     | ML Tasks TimeSeries Eval Backtesting                   |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-03T04:14:45Z`                                 |
| Updated @ | `2026-12-04T03:51:04Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1314) |

-----

# 滚动起点回测 expanding rolling

> **时间切分与评估系列**：[数据泄漏与前视偏差](1227_ML_Tasks_TimeSeries_Data_Leakage.md)（泄漏类型）→
> [时序交叉验证与泄漏](1254_ML_Tasks_TimeSeries_ML_TimeSeriesCV.md)（切分方法）→
> [滚动起点回测 expanding
> rolling](1314_ML_Tasks_TimeSeries_Eval_Backtesting.md)（评估协议）→
> [滚动起点训练与验证集划分](1274_ML_Tasks_TimeSeries_Deep_TrainingSplit.md)（深度模型）→
> [长期预测基准协议 与 Drop-last
> 陷阱](1316_ML_Tasks_TimeSeries_Eval_LTSFProtocol.md)（基准协议）。

\*\*回测（backtesting）\*\*是用历史数据模拟"在过去的某个时点做预测，再对照之后实际发生的结果"。对时间序列，**一次**留出测试可能碰巧落在特别容易或特别困难的时段，结论不稳；**滚动起点（rolling-origin）**在多个预测起点重复这一过程，得到对误差分布更可靠的估计。两种主要形式：**扩展窗口（expanding）**与**滑动窗口（rolling
/ sliding）**。通用的划分与泄漏讨论见
[时序交叉验证与泄漏](1254_ML_Tasks_TimeSeries_ML_TimeSeriesCV.md)，本文聚焦**评估协议**。

## 基本流程

``` mermaid
flowchart LR
    O1["起点 t1 训练 到 t1 预测 t1 加 1 至 t1 加 H"] --> O2["起点 t2 训练 到 t2 预测 之后 H 步"]
    O2 --> O3["起点 t3 ..."]
    O3 --> AGG["汇总 各起点 各步长 的误差"]
```

图中：逐个起点：用起点之前的数据训练/拟合，预测其后 $H$
步，起点依次前移。结论：各起点的预测窗口可重叠或不重叠，**汇总它们的误差**得到稳定估计。

## 两种窗口

| 方案                  | 训练集                        | 特点             | 适用                                                                   |
| ------------------- | -------------------------- | -------------- | -------------------------------------------------------------------- |
| **扩展窗口（expanding）** | $\[1,t\_k\]$，随起点增长         | 利用全部历史；后期训练集更大 | 模型随数据量改进；序列平稳                                                        |
| **滑动窗口（rolling）**   | $\[t\_k-W+1,t\_k\]$，定长 $W$ | 只用近期；成本恒定；适应漂移 | 有概念漂移；只关心近期规律                                                        |
| **单次留出**            | 固定                         | 最简单；估计方差大      | 初步实验                                                                 |
| **带 gap**           | 训练末端与预测起点之间留 gap           | 防止特征窗口重叠泄漏     | 滞后/滚动特征长，见 [滞后 滚动 日历与傅里叶特征](1253_ML_Tasks_TimeSeries_ML_Features.md) |

起点 $t\_k=t\_0+(k-1)s$，$s$ 为**步进**（常取 $s=H$ 使预测窗口不重叠，或更小以得到更多样本，但样本间相关）。

## 误差的汇总

对起点 $k$、预测步长 $h$ 的误差 $e\_{k,h}=y\_{t\_k+h}-\\hat y\_{t\_k+h\\mid t\_k}$。

$$ \\text{MAE}*h=\\frac1K\\sum*{k=1}^{K}\\lvert e\_{k,h}\\rvert,\\qquad
\\text{MAE}=\\frac1H\\sum\_{h=1}^{H}\\text{MAE}\_h $$

其中：

  - $K$：起点个数；$H$：最大预测步长；
  - $\\text{MAE}\_h$：**步长 $h$ 的误差**，随 $h$ 增大通常上升（预测误差曲线）；
  - 整体指标是对步长平均；也可报告各步长曲线与标准差。

**报告建议**：

| 内容            | 说明                                                                                      |
| ------------- | --------------------------------------------------------------------------------------- |
| **按步长的误差曲线**  | 不同 $h$ 的误差，看长期预测衰减                                                                      |
| **各起点误差的分布**  | 箱线图/标准差，反映稳定性与最坏情况                                                                      |
| **各时段/事件的误差** | 节假日、促销、异常期                                                                              |
| **相对基线**      | 与朴素/季节朴素比（MASE），见 [朴素 季节朴素 漂移基线](1233_ML_Tasks_TimeSeries_Classical_Baselines.md)       |
| **多序列**       | 按序列类型分组汇报，避免大序列主导，见 [MAE MSE RMSE 与尺度问题](1310_ML_Tasks_TimeSeries_Metrics_MAEMSE.md)    |
| **概率指标**      | WQL/CRPS/覆盖率，见 [分位数损失 覆盖率 与 CRPS](1312_ML_Tasks_TimeSeries_Metrics_QuantileCoverage.md) |

## 回测的关键原则

1.  **信息集严格**：在起点 $t\_k$ 时，只能使用 $\\le t\_k$ 已经**可得**的信息，包括：
      - 特征、外生变量（未来已知的才可用，**天气等用当时的预报**）；
      - **数据修订**：很多数据（宏观指标、财务）事后会被修订，回测应使用**当时的版本（real-time vintage）**；
      - 归一化统计量、超参数选择也只能用起点之前的数据，见
        [数据泄漏与前视偏差](1227_ML_Tasks_TimeSeries_Data_Leakage.md)；
2.  **按重训频率模拟生产**：生产里若每周重训，回测也应每周重训；若不重训，只滚动预测；
3.  **起点要覆盖多种情形**：包含高/低季、节假日、突变期，避免只在"好月份"回测；
4.  **起点数量足够**：通常 ≥ 10\~30 个，使误差估计稳定；
5.  **预测起点的步长与业务节奏一致**：每日滚动、每周滚动、月度；
6.  **模型选择与评估分开**：调参用较早的起点，最终评估用更晚的、从未使用的起点，见
    [滚动起点训练与验证集划分](1274_ML_Tasks_TimeSeries_Deep_TrainingSplit.md)；
7.  **成本**：重训密集的模型回测很贵，可降低起点密度或"每 $m$ 个起点重训一次、中间只预测"。

## 代码

``` python
import numpy as np
import pandas as pd

def rolling_origin_cv(y, fit_predict, H, n_windows, step, min_train, expanding=True, window=None):
    """fit_predict(train_series, H) -> 预测数组 (H,)。返回 (n_windows, H) 的误差。"""
    errs, T = [], len(y)
    last_start = T - H
    starts = [last_start - i * step for i in range(n_windows)][::-1]
    for t in starts:
        if t < min_train: continue
        train = y[:t] if expanding else y[max(0, t - window):t]
        pred = fit_predict(train, H)
        errs.append(y[t:t + H] - pred)
    return np.array(errs)

E = rolling_origin_cv(y, lambda tr, H: np.repeat(tr[-1], H), H=28, n_windows=12, step=28, min_train=365)
mae_by_h = np.abs(E).mean(0)
mae = mae_by_h.mean()

# 现成工具
# statsforecast：StatsForecast.cross_validation(df=Y, h=28, n_windows=12, step_size=28)
# mlforecast / neuralforecast：同名接口；sktime：ExpandingWindowSplitter / SlidingWindowSplitter
# 多序列的所有模型使用同一组 cutoff，便于逐折对比与 DM 检验
```

## 与其他评估设置的关系

| 设置      | 说明                                                                                           |
| ------- | -------------------------------------------------------------------------------------------- |
| LTSF 基准 | 单一固定划分，滑窗取所有测试样本，见 [长期预测基准协议 与 Drop-last 陷阱](1316_ML_Tasks_TimeSeries_Eval_LTSFProtocol.md)  |
| M4/M5   | 竞赛：单一预测起点（一次预测），无滚动                                                                          |
| 生产评估    | 滚动起点 + 在线监控，见 [预测监控与回溯评估](1330_ML_Tasks_TimeSeries_Engineering_Monitoring.md)                |
| 显著性检验   | 对各起点误差配对检验，见 [基线对比与显著性检验 Diebold-Mariano](1315_ML_Tasks_TimeSeries_Eval_SignificanceTest.md) |

## 实务建议

1.  默认使用 **扩展窗口 + 多起点**；漂移明显时改**滑动窗口**并比较；
2.  报告**按步长曲线**与**起点分布**，而不仅是单一数字；
3.  所有候选模型使用**相同起点**；
4.  对重训成本高的深度模型，先用较少起点筛选，再对入围者做密集回测；
5.  记录协议（起点、步长、窗口、重训频率、数据版本）以保证可复现，见
    [可复现实验与随机种子](1209_ML_Tasks_TimeSeries_Intro_Reproduction.md)。

## 回测设计示例：零售日度需求

以"为 3000 个 SKU 预测未来 28 天日销量"为例，说明协议各项应如何确定（按顺序）：

| 设计项        | 取值与理由                                                                                                      |
| ---------- | ---------------------------------------------------------------------------------------------------------- |
| 预测步长 $H$   | 28（与补货周期一致）                                                                                                |
| 预测起点步进 $s$ | 28（预测窗口不重叠，每个起点独立）                                                                                         |
| 起点个数 $K$   | 12（覆盖约 1 年，含节假日和促销季）                                                                                       |
| 窗口类型       | 扩展窗口（零售数据平稳且样本越多越好）；若有明显结构变化再试滑动窗口                                                                         |
| 重训频率       | 与生产一致：每周重训则每 4 个起点重训一次，其余起点只滚动预测                                                                           |
| 信息集        | 价格和促销为**未来已知**（计划数据）；天气用当时预报；特征管道与线上共用，见 [特征管道与特征存储](1328_ML_Tasks_TimeSeries_Engineering_FeatureStore.md) |
| 误差汇总       | 先按步长汇总 $\\text{MASE}\_h$，再对序列按销量加权，另报告各品类                                                                  |
| 基线         | 季节朴素、全局 LightGBM、统计组合；比较要用同一起点                                                                             |
| 显著性        | 对各起点误差做 DM 检验，见 [基线对比与显著性检验 Diebold-Mariano](1315_ML_Tasks_TimeSeries_Eval_SignificanceTest.md)            |
| 报告         | 步长曲线、各起点箱线图、按类别分组、覆盖率（概率预测）                                                                                |

表后说明：每一项都是后续争议的潜在来源，所以应**事先写进评估文档**，并在不同模型间保持一致。

## 常见错误案例

1.  **只用最后一个起点**：恰好落在促销季，误差被夸大或低估；改为多起点；
2.  **起点之间窗口重叠但被当成独立样本做检验**：高估显著性，应对重叠修正（HAC）；
3.  **重训频率与生产不一致**：回测每个起点都重训，生产却一个月才重训，离线分数过于乐观；
4.  **对每个起点用了全历史归一化**：混入未来数据，见
    [数据泄漏与前视偏差](1227_ML_Tasks_TimeSeries_Data_Leakage.md)；
5.  **只报告平均**：隐藏了个别起点的灾难性误差。

## Reference

  - [Tashman, Out-of-sample tests of forecasting accuracy: an analysis
    and review
    (IJF, 2000)](https://doi.org/10.1016/S0169-2070%2800%2900065-0)
  - [Bergmeir & Benítez, On the use of cross-validation for time series
    predictor evaluation (Information
    Sciences, 2012)](https://doi.org/10.1016/j.ins.2011.12.028)
  - [Cerqueira, Torgo, Mozetič, Evaluating time series forecasting
    models (Machine
    Learning, 2020)](https://doi.org/10.1007/s10994-020-05910-7)
  - [Forecasting: Principles and Practice - Time series
    cross-validation](https://otexts.com/fpp3/tscv.html)
