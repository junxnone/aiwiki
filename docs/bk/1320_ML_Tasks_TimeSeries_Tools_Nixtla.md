-----

| Title     | ML Tasks TimeSeries Tools Nixtla                       |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-03T04:21:01Z`                                 |
| Updated @ | `2026-12-04T03:51:01Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1320) |

-----

# statsforecast 与 NeuralForecast

**Nixtla**
生态提供一套**统一、快速、面向大规模**的预测库：**statsforecast**（统计模型：AutoARIMA、AutoETS、Theta、CES、Croston、MSTL
等，Numba 加速）、**mlforecast**（LightGBM 等机器学习模型 +
自动特征）、**neuralforecast**（NHITS、NBEATS、PatchTST、TFT、iTransformer
等深度模型）、**hierarchicalforecast**（层级协调）、**utilsforecast**（评估与工具）。它们共享同一种**长表数据格式**与
API 风格（`fit` / `predict` / `cross_validation`），非常适合搭建**基线 + 对比**流水线。

> **延伸阅读**：三个库各有详解：[statsforecast
> 详解](1341_ML_Tasks_TimeSeries_Tools_statsforecast.md)、[mlforecast
> 详解](1342_ML_Tasks_TimeSeries_Tools_mlforecast.md)、[neuralforecast
> 详解](1343_ML_Tasks_TimeSeries_Tools_neuralforecast.md)；本文保留总览与选型。

## 数据格式

所有库使用**长表**，三列：

| 列           | 含义                    |
| ----------- | --------------------- |
| `unique_id` | 序列标识（门店/SKU/传感器）      |
| `ds`        | 时间戳                   |
| `y`         | 目标值                   |
| （可选）外生列     | 协变量；静态特征用 `static_df` |

``` mermaid
flowchart LR
    D["长表 unique_id ds y"] --> SF["statsforecast 统计模型"]
    D --> MF["mlforecast GBDT 加 特征"]
    D --> NF["neuralforecast 深度模型"]
    SF --> CV["cross_validation 统一滚动回测"]
    MF --> CV
    NF --> CV
    CV --> EV["utilsforecast evaluate 统一评估"]
    EV --> HF["hierarchicalforecast 协调"]
```

图中：同一份长表数据可进入三类模型库，用统一的交叉验证与评估对比，再做协调。结论：**同一接口跑统计、ML、深度三类模型**，便于公平比较，见
[消融实验与超参数公平比较](1318_ML_Tasks_TimeSeries_Eval_Ablation.md)。

## statsforecast

| 能力   | 说明                                                                                                                                                      |
| ---- | ------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 模型   | `AutoARIMA`、`AutoETS`、`AutoTheta`、`AutoCES`、`MSTL`、`TBATS`、`Croston*`、`TSB`、`ADIDA`、`IMAPA`、`Naive`、`SeasonalNaive`、`WindowAverage`、`HistoricAverage` 等 |
| 速度   | Numba JIT + 多进程；对大量序列比 pmdarima/statsmodels 快一到两个数量级                                                                                                    |
| 概率预测 | 预测区间（`level=[80,95]`）、**共形区间**（`ConformalIntervals`），见 [共形预测与预测区间校准](1251_ML_Tasks_TimeSeries_Classical_Conformal.md)                                   |
| 评估   | `cross_validation(h, n_windows, step_size)`                                                                                                             |
| 季节   | 参数 `season_length`，多季节用 MSTL                                                                                                                            |

对应经典方法：[ARIMA](0624_ML_Tasks_TimeSeries_Classical_ARIMA.md)、[指数平滑
ETS](1239_ML_Tasks_TimeSeries_Classical_ExpSmoothing.md)、[Theta
方法](1240_ML_Tasks_TimeSeries_Classical_Theta.md)、[间歇需求 Croston 与
TSB](1248_ML_Tasks_TimeSeries_Classical_Croston.md)。

``` python
from statsforecast import StatsForecast
from statsforecast.models import AutoARIMA, AutoETS, AutoTheta, SeasonalNaive, MSTL

models = [SeasonalNaive(season_length=7), AutoETS(season_length=7), AutoARIMA(season_length=7), AutoTheta(season_length=7)]
sf = StatsForecast(models=models, freq="D", n_jobs=-1)
cv = sf.cross_validation(df=Y_df, h=28, n_windows=5, step_size=28, level=[80])      # 滚动回测
fc = sf.forecast(df=Y_df, h=28, level=[80, 95])                                      # 正式预测
```

## mlforecast

自动生成**滞后、滚动、日历**特征并处理**递归/直接**多步预测：

``` python
import lightgbm as lgb
from mlforecast import MLForecast
from mlforecast.lag_transforms import RollingMean, ExpandingMean
from mlforecast.target_transforms import Differences

fcst = MLForecast(models=[lgb.LGBMRegressor(n_estimators=500, learning_rate=0.05, verbose=-1)],
                  freq="D", lags=[1, 7, 14, 28],
                  lag_transforms={1: [RollingMean(7)], 7: [RollingMean(28), ExpandingMean()]},
                  date_features=["dayofweek", "month"], target_transforms=[Differences([7])])
fcst.fit(Y_df, static_features=["cat"])
pred = fcst.predict(h=28, X_df=future_exog)
```

要点见 [滞后 滚动 日历与傅里叶特征](1253_ML_Tasks_TimeSeries_ML_Features.md)、[LightGBM
全局预测实战](1257_ML_Tasks_TimeSeries_ML_LightGBM.md)、[滑窗与多步预测策略](1252_ML_Tasks_TimeSeries_ML_Multistep.md)。

## neuralforecast

| 能力   | 说明                                                                                                                         |
| ---- | -------------------------------------------------------------------------------------------------------------------------- |
| 模型   | NBEATS、NHiTS、DLinear、PatchTST、iTransformer、TFT、TiDE、TimesNet、DeepAR、LSTM、TCN、Informer、Autoformer、FEDformer、TSMixer 等       |
| 全局训练 | 多序列共享参数                                                                                                                    |
| 概率输出 | 损失 `MQLoss`（多分位）、`DistributionLoss`（高斯/Student-t/负二项等），见 [分位数损失与概率输出头](1268_ML_Tasks_TimeSeries_Deep_ProbabilisticHead.md) |
| 外生变量 | 静态、历史、未来已知三类协变量，见 [协变量与多变量支持](1296_ML_Tasks_TimeSeries_Foundation_Covariates.md)                                           |
| 自动调参 | `AutoNHITS`、`AutoPatchTST` 等，内置 **Optuna/Ray Tune**，见 [超参数搜索与 Optuna](1276_ML_Tasks_TimeSeries_Deep_HPOOptuna.md)          |
| 训练   | 基于 PyTorch Lightning，支持 GPU、早停                                                                                             |

``` python
from neuralforecast import NeuralForecast
from neuralforecast.models import NHITS, PatchTST
from neuralforecast.losses.pytorch import MQLoss

models = [NHITS(h=28, input_size=28 * 4, loss=MQLoss(level=[80, 90]), max_steps=1000, scaler_type="robust"),
          PatchTST(h=28, input_size=28 * 4, max_steps=1000, scaler_type="standard")]
nf = NeuralForecast(models=models, freq="D")
cv = nf.cross_validation(df=Y_df, n_windows=3, step_size=28)          # 滚动回测
nf.fit(df=Y_df); fc = nf.predict()
```

对应模型见
[N-BEATS](0628_ML_Tasks_TimeSeries_Deep_NBEATS.md)、[N-HiTS](0629_ML_Tasks_TimeSeries_Deep_NHiTS.md)、[PatchTST](0638_ML_Tasks_TimeSeries_Deep_PatchTST.md)。

## 评估与协调

``` python
from utilsforecast.evaluation import evaluate
from utilsforecast.losses import mae, mase, rmse, mqloss

all_cv = cv_stats.merge(cv_nf, on=["unique_id", "ds", "cutoff", "y"])
from functools import partial
mase7 = partial(mase, seasonality=7)                                  # 季节周期 7 的 MASE
eva = evaluate(all_cv.drop(columns="cutoff"), metrics=[mae, rmse, mase7], train_df=Y_df)
# 分层协调：hierarchicalforecast.HierarchicalReconciliation(...)，见 层级预测与协调
```

指标见 [MAPE sMAPE
MASE](1311_ML_Tasks_TimeSeries_Metrics_MAPEMASE.md)、[分位数损失 覆盖率
与 CRPS](1312_ML_Tasks_TimeSeries_Metrics_QuantileCoverage.md)，协调见
[层级预测与协调](1249_ML_Tasks_TimeSeries_Classical_Hierarchical.md)。

## 与其他库对比

| 维度     | Nixtla                   | sktime / Darts | GluonTS / PyTorch Forecasting | statsmodels |
| ------ | ------------------------ | -------------- | ----------------------------- | ----------- |
| 数据格式   | 长表                       | 序列对象/DataFrame | 数据集对象                         | Series      |
| 统计模型速度 | **很快**                   | 中              | 少                             | 慢           |
| 深度模型   | neuralforecast           | Darts 丰富       | GluonTS、PTF 丰富                | 无           |
| 概率预测   | 有                        | 有              | **强**                         | 区间          |
| 层级协调   | **hierarchicalforecast** | 部分             | 无                             | 无           |
| 统计推断   | 弱                        | 弱              | 弱                             | **强**       |
| 适合     | 大规模批量基线与对比               | 统一接口/研究        | 概率/深度研究                       | 分析与解释       |

对照阅读：[statsmodels 与
pmdarima](1319_ML_Tasks_TimeSeries_Tools_statsmodels.md)、[sktime 与
Darts](1321_ML_Tasks_TimeSeries_Tools_sktimeDarts.md)、[GluonTS 与 PyTorch
Forecasting](1322_ML_Tasks_TimeSeries_Tools_GluonTSPTF.md)。

## 实务建议

1.  项目起步：**statsforecast（SeasonalNaive + AutoETS + AutoARIMA）+
    mlforecast（LightGBM）+ neuralforecast（NHITS/PatchTST）** 作为三类基线；
2.  统一用 `cross_validation` 的 cutoff 比较，见 [滚动起点回测 expanding
    rolling](1314_ML_Tasks_TimeSeries_Eval_Backtesting.md)；
3.  大规模序列用 `n_jobs=-1` 与分块；
4.  深度模型用 `scaler_type` 做每序列归一化，见 [归一化
    RevIN](1229_ML_Tasks_TimeSeries_Data_RevIN.md)；
5.  生产化：保存模型（`save`/`load`）、批量预测，见
    [批量预测与在线更新](1326_ML_Tasks_TimeSeries_Engineering_BatchOnline.md)。

## Reference

  - [Nixtla statsforecast](https://nixtlaverse.nixtla.io/statsforecast/)
  - [Nixtla mlforecast](https://nixtlaverse.nixtla.io/mlforecast/)
  - [Nixtla
    neuralforecast](https://nixtlaverse.nixtla.io/neuralforecast/)
  - [Garza et al., StatsForecast: Lightning fast forecasting with
    statistical and econometric
    models](https://github.com/Nixtla/statsforecast)
  - [Olivares et al., NeuralForecast: User friendly state-of-the-art
    neural forecasting models
    (PyCon 2022)](https://github.com/Nixtla/neuralforecast)
