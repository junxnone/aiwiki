-----

| Title     | ML Tasks TimeSeries Tools GluonTSPTF                   |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-03T04:21:11Z`                                 |
| Updated @ | `2026-12-03T04:21:11Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1322) |

-----

# GluonTS 与 PyTorch Forecasting

当需求是**概率预测 + 深度模型 + 大规模训练**时，两个面向研究与工业的框架是 **GluonTS**（AWS，原基于 MXNet，现主要
PyTorch）与 **PyTorch Forecasting**（基于 PyTorch Lightning，以 **TFT**
闻名）。它们提供**数据集抽象、特征转换、模型库、概率损失与评估器**。了解它们有助于复现
DeepAR、TFT、N-BEATS 等经典模型。轻量对比见 [statsforecast 与
NeuralForecast](1320_ML_Tasks_TimeSeries_Tools_Nixtla.md)、[sktime 与
Darts](1321_ML_Tasks_TimeSeries_Tools_sktimeDarts.md)。

## GluonTS

| 项      | 说明                                                                                                                                        |
| ------ | ----------------------------------------------------------------------------------------------------------------------------------------- |
| 定位     | **概率时间序列建模工具箱**                                                                                                                           |
| 数据集    | `ListDataset`、`PandasDataset`；条目为字典（`start`、`target`、`feat_dynamic_real`、`feat_static_cat` 等）                                             |
| 模型     | **DeepAR**、**TFT**、**N-BEATS**、**DLinear**、**PatchTST**、**WaveNet**、**DeepState**、Transformer、MQ-CNN/MQ-RNN；统计模型（ETS、ARIMA 封装）；Prophet 封装 |
| 输出分布   | 高斯、Student-t、负二项、泊松、均匀、混合；`DistributionOutput` 可自定义                                                                                       |
| 转换管线   | `Transformation`：时间特征、归一化、窗口采样（实例分割 InstanceSplitter）                                                                                     |
| 评估     | `Evaluator`：MASE、sMAPE、MSIS、**mean\_wQuantileLoss**、覆盖率，见 [分位数损失 覆盖率 与 CRPS](1312_ML_Tasks_TimeSeries_Metrics_QuantileCoverage.md)        |
| 基础模型集成 | Chronos、Moirai 等的 GluonTS 数据接口，常用于 [零样本评估与基准 GIFT-Eval](1294_ML_Tasks_TimeSeries_Foundation_ZeroShotBenchmark.md)                         |
| AWS 生态 | **AutoGluon-TimeSeries**（更易用，基于 GluonTS + 统计 + 集成）                                                                                        |

``` python
from gluonts.dataset.pandas import PandasDataset
from gluonts.torch.model.deepar import DeepAREstimator
from gluonts.evaluation import make_evaluation_predictions, Evaluator

ds = PandasDataset.from_long_dataframe(df, target="y", item_id="unique_id", timestamp="ds", freq="D")
train, test = ds, ds                                            # 实际用时按时间分割
est = DeepAREstimator(prediction_length=28, freq="D", context_length=84, num_layers=2, hidden_size=40,
                      trainer_kwargs={"max_epochs": 30, "accelerator": "auto"})
predictor = est.train(train)
fi, ti = make_evaluation_predictions(dataset=test, predictor=predictor, num_samples=100)
forecasts, tss = list(fi), list(ti)
agg, per_item = Evaluator(quantiles=[0.1, 0.5, 0.9])(iter(tss), iter(forecasts))
print(agg["mean_wQuantileLoss"], agg["MASE"])
```

核心模型：[DeepAR](0625_ML_Tasks_TimeSeries_Deep_DeepAR.md)（RNN + 分布输出 +
祖先采样）、[TFT](0634_ML_Tasks_TimeSeries_Deep_TFT.md)。输出头设计见
[分位数损失与概率输出头](1268_ML_Tasks_TimeSeries_Deep_ProbabilisticHead.md)。

## PyTorch Forecasting

| 项    | 说明                                                                                                                                 |
| ---- | ---------------------------------------------------------------------------------------------------------------------------------- |
| 定位   | 基于 PyTorch Lightning 的**预测模型库**，强调 **TFT** 与表格式时序数据集                                                                               |
| 数据集  | **`TimeSeriesDataSet`**：声明 `time_idx`、`target`、`group_ids`、静态/动态、已知/未知变量；内置**归一化器**（`GroupNormalizer`、`EncoderNormalizer`）、缺失、滑窗采样 |
| 模型   | **TemporalFusionTransformer**、N-BEATS、N-HiTS、DeepAR、DecoderMLP、RNN、**TiDE**                                                        |
| 损失   | `QuantileLoss`、`NormalDistributionLoss`、`NegativeBinomialDistributionLoss`、`MAE/SMAPE/MASE` 等                                      |
| 可解释性 | TFT 的**变量选择权重**与**注意力**可视化（`interpret_output`），见 [TFT](0634_ML_Tasks_TimeSeries_Deep_TFT.md)                                       |
| 超参搜索 | 与 **Optuna** 集成（`optimize_hyperparameters`），见 [超参数搜索与 Optuna](1276_ML_Tasks_TimeSeries_Deep_HPOOptuna.md)                          |
| 评估   | Lightning 验证循环；`predict` 返回分位数                                                                                                     |

``` python
import pytorch_lightning as pl
from pytorch_forecasting import TimeSeriesDataSet, TemporalFusionTransformer, GroupNormalizer
from pytorch_forecasting.metrics import QuantileLoss

training = TimeSeriesDataSet(
    data[data.time_idx <= cutoff], time_idx="time_idx", target="y", group_ids=["unique_id"],
    max_encoder_length=84, max_prediction_length=28,
    static_categoricals=["cat"], time_varying_known_reals=["time_idx", "price", "promo"],
    time_varying_unknown_reals=["y"], target_normalizer=GroupNormalizer(groups=["unique_id"], transformation="softplus"),
    add_relative_time_idx=True, add_target_scales=True)
validation = TimeSeriesDataSet.from_dataset(training, data, predict=True, stop_randomization=True)
tft = TemporalFusionTransformer.from_dataset(training, learning_rate=0.03, hidden_size=32, attention_head_size=4,
                                             dropout=0.1, loss=QuantileLoss(), reduce_on_plateau_patience=3)
trainer = pl.Trainer(max_epochs=30, gradient_clip_val=0.1, accelerator="auto")
trainer.fit(tft, training.to_dataloader(train=True, batch_size=128), validation.to_dataloader(train=False, batch_size=256))
```

## 两者对比与选择

| 维度   | GluonTS                      | PyTorch Forecasting         |
| ---- | ---------------------------- | --------------------------- |
| 重点   | 概率预测的**通用工具箱**、评估器、AWS 生态    | **TFT** 与表格化时序，**可解释性**     |
| 协变量  | 动态实值/类别，静态                   | 已知/未知 × 实值/类别 × 静态，**分类清晰** |
| 模型数量 | 多（含 PatchTST、DLinear、基础模型接口） | 较少，聚焦 TFT/N-BEATS/DeepAR    |
| 数据抽象 | 字典式 Dataset                  | `TimeSeriesDataSet`（声明式）    |
| 归一化  | 变换管线                         | 内置分组归一化器                    |
| 学习曲线 | 概念较多                         | 上手快，但文档分散                   |
| 活跃度  | 仍在维护，兼容基础模型                  | 维护节奏较慢（依赖 Lightning 版本）     |
| 适合   | 概率基准、研究复现、AWS                | TFT、需要解释变量重要性               |

## 与其他库的关系

``` mermaid
flowchart TD
    A["需求"] --> B{"统计与大规模批量"}
    A --> C{"深度 概率 研究"}
    A --> D{"可解释 TFT"}
    B --> E["Nixtla statsforecast"]
    C --> F["GluonTS NeuralForecast Darts"]
    D --> G["PyTorch Forecasting"]
```

图中：按需求选库。结论：没有"唯一最佳"，**按需求组合**；评估统一用同一回测协议与指标，见 [滚动起点回测 expanding
rolling](1314_ML_Tasks_TimeSeries_Eval_Backtesting.md)。

## 实务建议

1.  复现论文基线时优先用 **GluonTS 官方实现**（评估口径一致），或 TSLib，见 [Time-Series-Library
    复现](1323_ML_Tasks_TimeSeries_Tools_TimeSeriesLibrary.md)；
2.  需要变量重要性解释的业务（零售、能源）可选 PyTorch Forecasting 的 TFT；
3.  注意库依赖版本（Lightning/PyTorch），锁定环境；
4.  评估统一使用 MASE / WQL，并对比统计基线，见 [朴素 季节朴素
    漂移基线](1233_ML_Tasks_TimeSeries_Classical_Baselines.md)；
5.  想快速自动化可考虑 AutoGluon-TimeSeries（自动集成统计+深度+基础模型）。

## Reference

  - [Alexandrov et al., GluonTS: Probabilistic and Neural Time Series
    Modeling in Python
    (JMLR, 2020)](https://jmlr.org/papers/v21/19-820.html)
  - [Lim et al., Temporal Fusion Transformers for interpretable
    multi-horizon time series forecasting (IJF, 2021,
    arXiv 1912.09363)](https://arxiv.org/abs/1912.09363)
  - [PyTorch Forecasting
    文档](https://pytorch-forecasting.readthedocs.io/)
  - [GluonTS 文档](https://ts.gluon.ai/)
  - [Shchur et al., AutoGluon-TimeSeries (AutoML 2023,
    arXiv 2308.05566)](https://arxiv.org/abs/2308.05566)
