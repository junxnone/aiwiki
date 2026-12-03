-----

| Title     | ML Tasks TimeSeries Tools sktimeDarts                  |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-03T04:21:06Z`                                 |
| Updated @ | `2026-12-03T04:21:06Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1321) |

-----

# sktime 与 Darts

**sktime** 与 **Darts** 是两个**统一接口**的时间序列库：把预测、分类、回归、聚类、异常检测等任务封装成类似
scikit-learn 的 `fit/predict` API，并提供**管线、变换、交叉验证、集成**。sktime
更偏**研究与算法覆盖（含分类/聚类/回归）**，Darts
更偏**预测应用与易用性（含大量深度模型、概率预测、协变量）**。选择它们的价值在于：**用同一套代码比较几十种模型**。比较
Nixtla 系见 [statsforecast 与
NeuralForecast](1320_ML_Tasks_TimeSeries_Tools_Nixtla.md)。

## 定位对比

| 维度     | **sktime**                                                                                                                                                                      | **Darts**                                                                          |
| ------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| 核心对象   | `pd.Series`/`DataFrame`、面板数据（`pd-multiindex`）                                                                                                                                   | `TimeSeries` 对象（含多变量、概率样本）                                                         |
| 任务     | **预测、分类、回归、聚类、异常/变点、变换**                                                                                                                                                        | 预测为主，含异常检测、过滤                                                                      |
| 经典预测   | ARIMA、ETS、Theta、Prophet 封装、TBATS（多为封装 statsmodels/pmdarima/statsforecast）                                                                                                       | 同上，自带 `ExponentialSmoothing`、`ARIMA`、`Theta`、`Prophet` 等                           |
| 机器学习预测 | `make_reduction`（滑窗转 sklearn 回归器，递归/直接/多输出）                                                                                                                                     | `RegressionModel`、`LightGBMModel`、`XGBModel`、`LinearRegressionModel` 等             |
| 深度学习   | 少量（`sktime-dl`）、`pytorch-forecasting` 适配                                                                                                                                        | **丰富**：N-BEATS、N-HiTS、TFT、TCN、DLinear、TiDE、TSMixer、PatchTST 等，基于 PyTorch Lightning |
| 分类/聚类  | **强**：ROCKET、HIVE-COTE、BOSS、k-means DTW 等，见 [MiniRocket 与 MultiRocket](1261_ML_Tasks_TimeSeries_ML_MiniRocket.md)、[HIVE-COTE 与区间 字典方法](1262_ML_Tasks_TimeSeries_ML_HIVECOTE.md) | 无                                                                                  |
| 概率预测   | 区间/分位数/分布预测接口                                                                                                                                                                   | **原生概率样本**，似然损失，`num_samples`                                                      |
| 协变量    | `X` 参数                                                                                                                                                                          | 过去/未来/静态协变量显式区分，见 [协变量与多变量支持](1296_ML_Tasks_TimeSeries_Foundation_Covariates.md)   |
| 回测     | `ExpandingWindowSplitter`、`evaluate`                                                                                                                                            | `historical_forecasts`、`backtest`                                                  |
| 集成     | `EnsembleForecaster`、`StackingForecaster`                                                                                                                                       | `NaiveEnsembleModel`、`RegressionEnsembleModel`                                     |
| 基础模型   | 提供 Chronos、TimesFM、Moirai 等封装（新版本）                                                                                                                                              | 提供基础模型封装（新版本）                                                                      |
| 适合     | 研究、分类/聚类、多任务统一                                                                                                                                                                  | 业务预测、深度与概率快速原型                                                                     |

``` mermaid
flowchart TD
    A["任务"] --> B{"预测"}
    A --> C{"分类 聚类 回归"}
    B --> D["Darts 深度 与 概率 易用"]
    B --> E["sktime 管线 变换 统一评估"]
    C --> F["sktime 或 aeon"]
    D --> G["回测 与 对比"]
    E --> G
```

图中：预测任务两者皆可，分类聚类首选 sktime/aeon。结论：**按任务选库**，必要时二者混用（Darts 的回测与深度，sktime
的分类与变换）。

## sktime 的核心抽象

| 抽象                         | 说明                                                                                                                                |
| -------------------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| **Estimator / Forecaster** | `fit(y, X, fh)`、`predict(fh, X)`；`fh` 为预测步长（`ForecastingHorizon`）                                                                 |
| **变换器（Transformer）**       | 去趋势、差分、Box-Cox、缺失值填补、滑窗特征；可组成**管线** `TransformedTargetForecaster`                                                                 |
| **Reduction**              | 把预测归约为回归（滑窗 + sklearn 回归器），支持 `recursive`/`direct`/`multioutput`/`dirrec`，见 [滑窗与多步预测策略](1252_ML_Tasks_TimeSeries_ML_Multistep.md) |
| **Splitters**              | 扩展/滑动窗口的交叉验证，见 [时序交叉验证与泄漏](1254_ML_Tasks_TimeSeries_ML_TimeSeriesCV.md)                                                           |
| **调参**                     | `ForecastingGridSearchCV`、`ForecastingRandomizedSearchCV`、与 Optuna 集成                                                             |
| **面板数据**                   | 多序列：`(instance, time)` 多重索引                                                                                                       |

``` python
import numpy as np, pandas as pd
from sktime.forecasting.compose import make_reduction, TransformedTargetForecaster
from sktime.forecasting.model_selection import ExpandingWindowSplitter
from sktime.forecasting.model_evaluation import evaluate
from sktime.transformations.series.boxcox import BoxCoxTransformer
from sktime.transformations.series.detrend import Deseasonalizer
from sktime.performance_metrics.forecasting import MeanAbsoluteScaledError
import lightgbm as lgb

forecaster = TransformedTargetForecaster(steps=[
    ("boxcox", BoxCoxTransformer()),
    ("deseason", Deseasonalizer(sp=12)),
    ("forecast", make_reduction(lgb.LGBMRegressor(), window_length=24, strategy="recursive")),
])
cv = ExpandingWindowSplitter(initial_window=96, step_length=12, fh=np.arange(1, 13))
res = evaluate(forecaster, cv=cv, y=y, scoring=MeanAbsoluteScaledError(), return_data=False)
print(res["test_MeanAbsoluteScaledError"].mean())
```

## Darts 的核心抽象

| 抽象                                   | 说明                                                                                                                                                                |
| ------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **TimeSeries**                       | 带时间索引的多变量序列；可含**概率样本**维度                                                                                                                                          |
| **模型**                               | 统一 `fit(series, past_covariates=, future_covariates=)` / `predict(n, ...)`；**局部**（单序列）与**全局**（多序列）模型均支持，见 [全局模型与局部模型](1255_ML_Tasks_TimeSeries_ML_GlobalLocal.md) |
| **historical\_forecasts / backtest** | 滚动起点回测，见 [滚动起点回测 expanding rolling](1314_ML_Tasks_TimeSeries_Eval_Backtesting.md)                                                                                 |
| **概率预测**                             | `likelihood=QuantileRegression/Gaussian/...`；`predict(n, num_samples=200)`                                                                                        |
| **Scaler / Transformer**             | `Scaler`、`StaticCovariatesTransformer`                                                                                                                            |
| **异常检测**                             | `ForecastingAnomalyModel`、`QuantileDetector`、`NormScorer` 等：预测式检测，见 [预测类 与 对比学习类](1304_ML_Tasks_TimeSeries_Anomaly_PredictionContrastive.md)                      |
| **集成与回归模型**                          | 加权、回归元模型                                                                                                                                                          |

``` python
from darts import TimeSeries
from darts.models import NHiTSModel, LightGBMModel, ExponentialSmoothing
from darts.dataprocessing.transformers import Scaler
from darts.metrics import mase, mae, rmse
from darts.utils.likelihood_models import QuantileRegression

series = TimeSeries.from_dataframe(df, "ds", "y", freq="D")
train, val = series[:-28], series[-28:]
sc = Scaler(); train_s = sc.fit_transform(train)

model = NHiTSModel(input_chunk_length=96, output_chunk_length=28, n_epochs=50,
                   likelihood=QuantileRegression([0.1, 0.5, 0.9]), random_state=0)
model.fit(train_s, past_covariates=None)
pred = sc.inverse_transform(model.predict(28, num_samples=200))
print(mase(val, pred.quantile(0.5), train))

bt = model.historical_forecasts(series, start=0.8, forecast_horizon=28, stride=28, retrain=False, last_points_only=False)
```

## 选型建议

| 需求                             | 推荐                                                                                                            |
| ------------------------------ | ------------------------------------------------------------------------------------------------------------- |
| 做时序**分类/聚类**（UCR 类）            | **sktime / aeon**，见 [UCR UEA 时序数据集](1219_ML_Tasks_TimeSeries_Data_UCRUEA.md)                                  |
| 快速比较多种深度预测模型 + 概率              | **Darts**                                                                                                     |
| 需要管线化变换（Box-Cox、差分、季节去除）+ 统一评估 | sktime                                                                                                        |
| 大规模序列（10 万条以上）速度               | Nixtla（statsforecast/mlforecast）更快                                                                            |
| 统计推断、检验                        | statsmodels，见 [statsmodels 与 pmdarima](1319_ML_Tasks_TimeSeries_Tools_statsmodels.md)                         |
| 概率/深度研究                        | GluonTS / PyTorch Forecasting，见 [GluonTS 与 PyTorch Forecasting](1322_ML_Tasks_TimeSeries_Tools_GluonTSPTF.md) |

## 实务建议

1.  用 sktime/Darts 搭**原型与比较**，生产再迁移到更轻的实现；
2.  注意库的**版本变动**较大，锁定版本；
3.  统一评估函数与随机种子，见
    [可复现实验与随机种子](1209_ML_Tasks_TimeSeries_Intro_Reproduction.md)；
4.  大序列数据先在小样本上验证，再批量运行；
5.  评估指标请选 MASE/WQL 等，见 [MAPE sMAPE
    MASE](1311_ML_Tasks_TimeSeries_Metrics_MAPEMASE.md)。

## Reference

  - [Löning et al., sktime: A Unified Interface for Machine Learning
    with Time Series (2019,
    arXiv 1909.07872)](https://arxiv.org/abs/1909.07872)
  - [Herzen et al., Darts: User-Friendly Modern Machine Learning for
    Time Series (JMLR, 2022,
    arXiv 2110.03224)](https://arxiv.org/abs/2110.03224)
  - [sktime 文档](https://www.sktime.net/)
  - [Darts 文档](https://unit8co.github.io/darts/)
  - [aeon toolkit](https://www.aeon-toolkit.org/)
