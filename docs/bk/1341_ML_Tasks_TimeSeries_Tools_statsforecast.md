-----

| Title     | ML Tasks TimeSeries Tools statsforecast                |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-04T03:44:49Z`                                 |
| Updated @ | `2026-12-04T03:44:49Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1341) |

-----

# statsforecast 详解

[statsforecast 与
NeuralForecast](1320_ML_Tasks_TimeSeries_Tools_Nixtla.md) 对 Nixtla
生态做了总览。本文专门讲其中的**统计模型库
statsforecast**：它的模型清单、设计取舍（为什么快）、概率区间与共形区间的做法、交叉验证接口，以及与
statsmodels/pmdarima 的差异。适合需要**对成千上万条序列批量跑经典基线**的场景。

## 设计目标

| 目标       | 做法                                                   |
| -------- | ---------------------------------------------------- |
| **快**    | 核心算法用 Numba 即时编译，避免 Python 循环；按序列并行（多进程）             |
| **规模**   | 数据是**长表**（`unique_id`、`ds`、`y`），一次传入全部序列             |
| **自动**   | 提供 `Auto*` 模型（自动选择阶数/成分），免手工调参                       |
| **统一接口** | 所有模型共享 `fit / predict / forecast / cross_validation` |
| **区间**   | 所有模型支持 `level` 参数输出预测区间；可选**共形区间**                   |
| **可比较**  | 同时放入多个模型，一次输出各模型预测，便于对比与组合                           |

结论：statsforecast 的价值不在于某个模型比 statsmodels
更准，而在于**同等模型在大规模下快一到两个数量级**，并有统一的回测接口。

## 模型清单（按用途）

| 类别      | 模型                                                                                                      | 对应原理                                                                                                                             |
| ------- | ------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| 基线      | `Naive`、`SeasonalNaive`、`HistoricAverage`、`WindowAverage`、`SeasonalWindowAverage`、`RandomWalkWithDrift` | [朴素 季节朴素 漂移基线](1233_ML_Tasks_TimeSeries_Classical_Baselines.md)                                                                  |
| 指数平滑    | `SimpleExponentialSmoothing`、`Holt`、`HoltWinters`、`AutoETS`                                             | [指数平滑 ETS](1239_ML_Tasks_TimeSeries_Classical_ExpSmoothing.md)、[ETS 状态空间框架](1335_ML_Tasks_TimeSeries_Classical_ETSStateSpace.md) |
| ARIMA 族 | `ARIMA`、`AutoARIMA`、`AutoRegressive`                                                                    | [ARIMA](0624_ML_Tasks_TimeSeries_Classical_ARIMA.md)、[SARIMA 与 SARIMAX](1236_ML_Tasks_TimeSeries_Classical_SARIMA.md)            |
| Theta   | `Theta`、`OptimizedTheta`、`DynamicTheta`、`AutoTheta`                                                     | [Theta 方法](1240_ML_Tasks_TimeSeries_Classical_Theta.md)                                                                          |
| 复杂季节    | `MSTL`、`TBATS`、`AutoTBATS`                                                                              | [X-13 与 MSTL 分解](1334_ML_Tasks_TimeSeries_Data_X13MSTL.md)、[TBATS 与多季节](1241_ML_Tasks_TimeSeries_Classical_TBATS.md)             |
| 复合      | `AutoCES`（复指数平滑）、`ARCH`、`GARCH`                                                                         | [ARCH 与 GARCH 波动率](1247_ML_Tasks_TimeSeries_Classical_GARCH.md)                                                                  |
| 间歇需求    | `CrostonClassic`、`CrostonOptimized`、`CrostonSBA`、`TSB`、`ADIDA`、`IMAPA`                                  | [间歇需求 Croston 与 TSB](1248_ML_Tasks_TimeSeries_Classical_Croston.md)                                                              |

表后说明：`Auto*` 模型在内部做模型选择（信息准则）；一次实验常把 `SeasonalNaive + AutoETS +
AutoARIMA + AutoTheta` 放在一起作为"经典基线组"，并取平均作为强组合，见
[预测组合](1250_ML_Tasks_TimeSeries_Classical_Combination.md)。

## 数据与调用约定

1.  **输入**：长表，三列固定：序列标识、时间戳、目标值；外生变量作为额外列，静态特征另传；
2.  **频率**：构造时指定 `freq`（如 `"D"`、`"MS"`）；各序列要有规则的时间索引（缺失日期需先补齐，见 [重采样
    对齐与时区处理](1223_ML_Tasks_TimeSeries_Data_Resampling.md)）；
3.  **季节周期**：每个模型有自己的 `season_length`，周与年双季节需要用 `MSTL`；
4.  **输出**：预测表含 `unique_id`、`ds` 与各模型预测列；`level=[80,95]` 时追加相应上下界列；
5.  **多进程**：`n_jobs` 控制并行；序列很多时是主要加速来源。

## 预测区间的来源

| 方法                           | 说明                                                                                                                                                                                       |
| ---------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **模型内置区间**                   | 基于模型的预测方差（高斯假设），如 ETS、ARIMA 的解析区间                                                                                                                                                        |
| **共形区间（ConformalIntervals）** | 用滚动窗口的交叉验证残差作校准得分，**模型无关**，对非高斯残差更稳；需指定窗口数与预测步长                                                                                                                                          |
| 比较                           | 模型内置区间依赖残差正态；共形区间用数据驱动的分位数，计算量更大（需重复拟合），原理见 [共形预测与预测区间校准](1251_ML_Tasks_TimeSeries_Classical_Conformal.md)、[时序共形 ACI 与 EnbPI](1339_ML_Tasks_TimeSeries_Classical_ConformalTimeSeries.md) |

## 交叉验证

`cross_validation`
接口按**滚动起点**切分：`h`（预测步长）、`n_windows`（起点个数）、`step_size`（起点间隔）；输出每个起点、每个模型的预测与真值，便于后续按步长、按序列汇总。要点：

  - 每个起点重新拟合（成本约为单次预测的 `n_windows` 倍）；
  - 对 `Auto*` 模型，每个起点也会重新选择模型，这是对"自动选择"本身的真实评估；
  - 评估指标用 MASE/WQL，见 [MAPE sMAPE
    MASE](1311_ML_Tasks_TimeSeries_Metrics_MAPEMASE.md)、[滚动起点回测
    expanding rolling](1314_ML_Tasks_TimeSeries_Eval_Backtesting.md)。

## 与其他库的对比

| 维度               | statsforecast  | statsmodels                                                                        | pmdarima     |
| ---------------- | -------------- | ---------------------------------------------------------------------------------- | ------------ |
| 规模               | **百万级序列**      | 单序列                                                                                | 单序列          |
| 速度               | 很快（Numba + 并行） | 慢                                                                                  | 慢            |
| 统计推断（p 值、检验、系数表） | 弱              | **强**                                                                              | 中            |
| 自动选择             | 内置多种 `Auto*`   | 少                                                                                  | `auto_arima` |
| 区间               | 内置 + 共形        | 内置                                                                                 | 内置           |
| 适合               | 批量基线、对比、回测     | 分析、解释、诊断，见 [statsmodels 与 pmdarima](1319_ML_Tasks_TimeSeries_Tools_statsmodels.md) | 单序列 ARIMA 选阶 |

## 使用建议

1.  项目起点：先跑"基线组"并取平均，作为后续机器学习与深度模型必须超过的线；
2.  **看残差与不确定性**：statsforecast 强调批量，对单序列的诊断要借助 statsmodels，见
    [残差诊断](1238_ML_Tasks_TimeSeries_Classical_Diagnostics.md)；
3.  对间歇需求序列分别使用 Croston 类模型，并按 MASE/RMSSE 评估而非 MAPE；
4.  与 mlforecast、neuralforecast 使用同一份长表和同一组起点，便于公平对比，见 [mlforecast
    详解](1342_ML_Tasks_TimeSeries_Tools_mlforecast.md)、[neuralforecast
    详解](1343_ML_Tasks_TimeSeries_Tools_neuralforecast.md)；
5.  批量上线的调度与回溯评估，见
    [批量预测与在线更新](1326_ML_Tasks_TimeSeries_Engineering_BatchOnline.md)。

## Reference

  - [Nixtla statsforecast
    文档](https://nixtlaverse.nixtla.io/statsforecast/)
  - [Garza et al., StatsForecast: Lightning fast forecasting with
    statistical and econometric
    models](https://github.com/Nixtla/statsforecast)
  - [Hyndman & Khandakar, Automatic Time Series Forecasting: The
    forecast Package for R
    (JSS, 2008)](https://doi.org/10.18637/jss.v027.i03)
