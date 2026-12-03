-----

| Title     | ML Tasks TimeSeries Eval MCompetitions                 |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-03T04:20:45Z`                                 |
| Updated @ | `2026-12-03T04:20:45Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1317) |

-----

# M4 M5 竞赛复盘

**Makridakis 竞赛（M
系列）**是预测领域最有影响力的公开评测：用大量真实序列，让全球团队提交预测，由主办方在**未公开的测试期**评分。它们不断检验并修正学界的"常识"。**M4**（2018，10
万条序列）说明**混合方法与组合**占优、纯 ML 表现差；**M5**（2020，Walmart 零售，约 4.2 万条层级序列）则让
**LightGBM 全局模型 + 特征工程**成为主流。本文复盘两届的设计、结果与启示。数据说明见 [M3 M4 M5
预测竞赛数据](1220_ML_Tasks_TimeSeries_Data_MCompetitions.md)，指标见
[MAPE sMAPE MASE](1311_ML_Tasks_TimeSeries_Metrics_MAPEMASE.md)。

## 竞赛一览

| 竞赛     | 年份         | 数据                                                 | 任务                            | 指标                      | 关键发现                                        |
| ------ | ---------- | -------------------------------------------------- | ----------------------------- | ----------------------- | ------------------------------------------- |
| **M3** | 2000       | 3003 条，年/季/月/其他                                    | 点预测                           | sMAPE                   | 简单方法（Theta）极具竞争力；复杂≠更好                      |
| **M4** | 2018       | **100,000 条**，6 种频率（年、季、月、周、日、小时）                  | 点预测 + 预测区间                    | sMAPE、MASE→**OWA**；MSIS | **混合与集成**赢；纯 ML 弱；组合优于单一                    |
| **M5** | 2020       | Walmart 3049 商品 × 10 店，约 4.2 万条（含 12 层级），含价格、促销、日历 | **准确性**（28 天）与**不确定性**（9 分位数） | **WRMSSE**；WSPL         | **LightGBM + 特征**；全局模型；协变量重要；简单特征工程 \> 复杂深度 |
| **M6** | 2022\~2023 | 100 只金融资产                                          | 预测排名/投资                       | RPS、IR                  | 预测与投资决策脱节；多数选手难以持续超越市场                      |

## M4：混合与组合胜出

| 结果                       | 说明                                                                                  |
| ------------------------ | ----------------------------------------------------------------------------------- |
| **冠军 ES-RNN（Smyl，Uber）** | 指数平滑（局部）+ RNN（全局）混合，大量集成，见 [ES-RNN 统计与深度混合](1278_ML_Tasks_TimeSeries_Deep_ESRNN.md) |
| **亚军 FFORMA**            | 用特征 + XGBoost 学习如何**加权**9 个统计模型（元学习）                                                |
| **第三名 Pawlikowski 等**    | 多个统计模型（ETS、ARIMA、Theta 等）的加权组合                                                      |
| 纯 ML 方法                  | 17 个纯 ML 方法几乎都**劣于**简单的季节朴素组合（Comb 基准：SES/Holt/Damped 的平均）                          |
| 总体结论                     | ①**组合**优于单模型（12 个最佳方法中大多是组合）；②**混合**统计+ML 有效；③预测区间普遍**过窄**（覆盖率不足）；④**冠军与亚军不是纯深度学习** |

M4 的评价指标 **OWA**（Overall Weighted Average）：

$$
\\text{OWA}=\\frac12\\Bigl(\\frac{\\text{sMAPE}}{\\text{sMAPE}*{\\text{Naive2}}}+\\frac{\\text{MASE}}{\\text{MASE}*{\\text{Naive2}}}\\Bigr)
$$

其中 Naive2 为**去季节后的朴素预测**；OWA $\<1$ 表示优于 Naive2。冠军 OWA 约 0.821。

## M5：LightGBM 与全局模型

| 要点            | 说明                                                                                                                                 |
| ------------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| **数据特点**      | 大量**间歇需求**、层级结构（总量→州→店→品类→商品）、**价格、促销、SNAP 日、节假日**协变量                                                                              |
| **冠军**        | 基于 **LightGBM** 的多模型（按店/按层级分别、递归与直接并用）的**组合**，大量特征工程（滞后、滚动、价格特征、日历）                                                                |
| **前列方案共性**    | 全局 GBDT；**Tweedie** 目标；滞后与滚动特征；价格相对特征；多个模型平均；**不使用**复杂深度模型                                                                         |
| **深度学习**      | 前列中很少；DeepAR、N-BEATS 等未胜出；神经网络在**大规模层级、协变量、间歇**数据上不如调好的 GBDT 简单直接                                                                  |
| **指标 WRMSSE** | 对 12 个层级的 RMSSE 按销售额加权；强调业务价值                                                                                                      |
| **不确定性赛道**    | 9 个分位数，加权尺度化 pinball（WSPL）；好的方案多为**点预测 × 分布假设**或分位数 LightGBM，见 [分位数回归与 NGBoost](1258_ML_Tasks_TimeSeries_ML_QuantileRegression.md) |

可见：**数据特性决定最优方法**。M4 的通用序列多为短、少协变量，统计+混合占优；M5 有丰富协变量与大量数据，全局 GBDT 占优，见
[LightGBM
全局预测实战](1257_ML_Tasks_TimeSeries_ML_LightGBM.md)、[全局模型与局部模型](1255_ML_Tasks_TimeSeries_ML_GlobalLocal.md)。

``` mermaid
flowchart LR
    M3["M3 简单方法强 Theta"] --> M4["M4 混合 与 组合 ES-RNN FFORMA"]
    M4 --> M5["M5 全局 GBDT 协变量 特征工程"]
    M5 --> F["现在 基础模型 与 强基线 对比"]
```

图中：从简单方法到混合组合，再到全局 GBDT，现今与基础模型并列。结论：每次竞赛都在纠正"复杂模型一定更好"的直觉。

## 跨竞赛的共同结论

| 结论                | 证据                                                                                 |
| ----------------- | ---------------------------------------------------------------------------------- |
| **组合优于单一模型**      | M3/M4/M5 均验证，见 [预测组合](1250_ML_Tasks_TimeSeries_Classical_Combination.md)           |
| **简单方法是强基线**      | Theta、季节朴素、ETS 在 M3/M4 不易被超越                                                       |
| **复杂度本身不带来精度**    | M4 纯 ML 差；需要**正确的设计**（归一化、全局、特征）                                                   |
| **全局模型在大规模数据上占优** | M4 的 ES-RNN、M5 的 LightGBM                                                          |
| **协变量与领域特征很重要**   | M5 价格/日历                                                                           |
| **预测区间常过窄**       | M4：覆盖率低于名义；需校准，见 [共形预测与预测区间校准](1251_ML_Tasks_TimeSeries_Classical_Conformal.md)    |
| **评估指标重要**        | 相对/缩放指标避免被大序列主导，见 [MAE MSE RMSE 与尺度问题](1310_ML_Tasks_TimeSeries_Metrics_MAEMSE.md) |
| **可复现性**          | 公开数据与方案促进了方法比较                                                                     |

## 对今天的启示

1.  **基础模型时代**仍要与 M4/M5 式强基线比较：零样本模型应在 M4/M5 上对比 ETS、Theta、LightGBM，见
    [零样本评估与基准
    GIFT-Eval](1294_ML_Tasks_TimeSeries_Foundation_ZeroShotBenchmark.md)；
2.  零售、需求类业务优先考虑**全局 GBDT + 协变量**；
3.  短序列通用预测：**统计组合 + 混合**；
4.  **别忽略层级协调**：M5 的层级结构使协调有用，见
    [层级预测与协调](1249_ML_Tasks_TimeSeries_Classical_Hierarchical.md)；
5.  工程化经验：特征管道、验证方案（滚动起点），见
    [特征管道与特征存储](1328_ML_Tasks_TimeSeries_Engineering_FeatureStore.md)、[滚动起点回测
    expanding rolling](1314_ML_Tasks_TimeSeries_Eval_Backtesting.md)；
6.  一个简单但关键的做法：**至少复现一个 M5 解法**（如公开的 LightGBM 方案），可学到完整的特征与验证流程。

## 代码：OWA 与 WRMSSE 的计算骨架

``` python
import numpy as np

def smape(y, p):
    d = (np.abs(y) + np.abs(p)) / 2
    return 100 * np.mean(np.where(d == 0, 0, np.abs(y - p) / d))

def mase(y, p, y_train, m=1):
    return np.mean(np.abs(y - p)) / np.mean(np.abs(y_train[m:] - y_train[:-m]))

def owa(y, p, y_train, p_naive2, m):
    return 0.5 * (smape(y, p) / smape(y, p_naive2) + mase(y, p, y_train, m) / mase(y, p_naive2, y_train, m))

def rmsse(y, p, y_train):
    return np.sqrt(np.mean((y - p) ** 2) / np.mean(np.diff(y_train) ** 2))

def wrmsse(rmsse_by_series, weights):
    w = np.asarray(weights, float) / np.sum(weights)           # weights：最近 28 天销售额占比
    return float(np.sum(w * np.asarray(rmsse_by_series)))
```

## Reference

  - [Makridakis, Spiliotis, Assimakopoulos, The M4 Competition: 100,000
    time series and 61 forecasting methods
    (IJF, 2020)](https://doi.org/10.1016/j.ijforecast.2019.04.014)
  - [Makridakis et al., M5 accuracy competition: Results, findings, and
    conclusions
    (IJF, 2022)](https://doi.org/10.1016/j.ijforecast.2021.11.013)
  - [Makridakis et al., The M5 uncertainty competition: Results,
    findings and conclusions
    (IJF, 2022)](https://doi.org/10.1016/j.ijforecast.2021.10.009)
  - [Smyl, A hybrid method of exponential smoothing and recurrent neural
    networks for time series forecasting
    (IJF, 2020)](https://doi.org/10.1016/j.ijforecast.2019.03.017)
  - [Montero-Manso et al., FFORMA: Feature-based forecast model
    averaging
    (IJF, 2020)](https://doi.org/10.1016/j.ijforecast.2019.02.011)
