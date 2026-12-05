-----

| Title     | ML Tasks TimeSeries ML AutoGluonTS                     |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T04:39:18Z`                                 |
| Updated @ | `2026-12-05T04:39:18Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1433) |

-----

# AutoGluon-TimeSeries

**AutoGluon-TimeSeries**是 AutoGluon
的时序模块：给定数据和预测长度，几行代码即可**自动训练多种模型、做加权集成、输出概率预测**。它把"统计基线
+ 全局 ML + 深度模型 + 基础模型"放进同一个框架，是评估"我的数据到底需要多复杂模型"的高性价比起点。工具总览见
[statsforecast](1341_ML_Tasks_TimeSeries_Tools_statsforecast.md) 与
[neuralforecast](1343_ML_Tasks_TimeSeries_Tools_neuralforecast.md)。

## 最小用法

``` python
from autogluon.timeseries import TimeSeriesDataFrame, TimeSeriesPredictor

train = TimeSeriesDataFrame.from_data_frame(df, id_column="item_id", timestamp_column="timestamp")
predictor = TimeSeriesPredictor(prediction_length=24, target="target", eval_metric="MASE")
predictor.fit(train, presets="medium_quality", time_limit=600)
pred = predictor.predict(train)          # 含均值与分位数列
print(predictor.leaderboard())
```

## 内部构成

| 组件     | 内容                                                       |
| ------ | -------------------------------------------------------- |
| 本地统计模型 | Naive、SeasonalNaive、ETS、Theta、ARIMA（来自 statsforecast）    |
| 全局树模型  | DirectTabular、RecursiveTabular（LightGBM 等，基于 mlforecast） |
| 深度模型   | DeepAR、TFT、PatchTST、DLinear、TiDE 等（GluonTS）              |
| 预训练模型  | Chronos、Chronos-Bolt 作为零样本或微调模型                          |
| 集成     | 在验证窗口上做**加权集成（贪心集成选择）**，常常优于任一单模型                        |

`presets`
控制模型池大小与耗时：`fast_quality`、`medium_quality`、`high_quality`、`best_quality`；`best_quality`
会启用更多模型和更多验证窗口。

## 为什么有效

  - **组合优于单一模型**：与 M4/M5 的经验一致，见 [M4 M5
    竞赛复盘](1317_ML_Tasks_TimeSeries_Eval_MCompetitions.md)。
  - 统一的**滚动验证**与指标接口，减少评估中的数据泄漏风险。
  - 对协变量（已知未来协变量、静态特征）有一致的接口，便于迁移到业务数据。

## 局限

  - 默认调优预算有限，对特殊结构（强层级、间歇需求）不如专门设计的模型。
  - 集成模型体积大、推理慢，生产部署需要裁剪（只保留排行榜靠前的模型）。

## Reference

  - Shchur et al., *AutoGluon-TimeSeries: AutoML for Probabilistic Time
    Series Forecasting*, AutoML Conference 2023
  - AutoGluon 官方文档：<https://auto.gluon.ai/>
