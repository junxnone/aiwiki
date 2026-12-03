-----

| Title     | ML Tasks TimeSeries Tools tsaitslearn                  |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-03T04:21:22Z`                                 |
| Updated @ | `2026-12-03T04:21:22Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1324) |

-----

# tsai 与 tslearn

**tsai**（基于 fastai 的时间序列深度学习库）与 **tslearn**（面向机器学习的时间序列工具，接口类似
scikit-learn）是两个偏**分类 / 聚类 / 回归 / 表示学习**的库。tsai
提供大量**序列深度模型**（InceptionTime、ResNet、ROCKET
变体、TST、PatchTST、MiniRocket 等）与 fastai
的训练技巧（**one-cycle、学习率查找器**）；tslearn 提供**DTW
距离、k-means DTW、Shapelet、PAA/SAX、kNN**
等经典方法。两者对**分类/聚类/小数据**场景很实用。预测向的库见
[statsforecast 与
NeuralForecast](1320_ML_Tasks_TimeSeries_Tools_Nixtla.md)、[sktime 与
Darts](1321_ML_Tasks_TimeSeries_Tools_sktimeDarts.md)。

## tsai

| 项   | 说明                                                                                                                                      |
| --- | --------------------------------------------------------------------------------------------------------------------------------------- |
| 定位  | 序列分类/回归/预测的**深度学习快速实验**（fastai）                                                                                                         |
| 数据  | `TSDatasets`、`TSDataLoaders`；输入形状 `(样本, 变量, 时间)`；内置**批次转换**（归一化、增强）                                                                     |
| 模型  | **InceptionTime(Plus)**、ResNet、FCN、**MiniRocket(Plus)**、**ROCKET**、TST、TSiT、**PatchTST**、XceptionTime、LSTM/GRU、TCN、**TabTransformer** 等 |
| 训练  | fastai `Learner`：**学习率查找器 `lr_find`**、one-cycle、混合精度、回调；见 [学习率调度与早停](1275_ML_Tasks_TimeSeries_Deep_LRScheduleEarlyStop.md)              |
| 增强  | 时序增强（抖动、扭曲、mixup、cutmix），见 [合成数据与数据增强](1292_ML_Tasks_TimeSeries_Generative_SyntheticData.md)                                            |
| 预测  | 滑窗转监督 + 模型；多步                                                                                                                           |
| 可解释 | 特征重要性（permutation）、Grad-CAM 类                                                                                                           |
| 数据集 | 内置 UCR/UEA 下载 `get_UCR_data`，见 [UCR UEA 时序数据集](1219_ML_Tasks_TimeSeries_Data_UCRUEA.md)                                                 |

``` python
from tsai.all import *
X, y, splits = get_UCR_data("ECG200", split_data=False)                # 或 get_classification_data
tfms = [None, [Categorize()]]
dsets = TSDatasets(X, y, tfms=tfms, splits=splits)
dls = TSDataLoaders.from_dsets(dsets.train, dsets.valid, bs=[64, 128], batch_tfms=[TSStandardize()])
model = InceptionTimePlus(dls.vars, dls.c)
learn = ts_learner(dls, model, metrics=accuracy)
learn.lr_find()                                                         # 学习率范围测试
learn.fit_one_cycle(25, 1e-3)

# MiniRocket 一站式
# from tsai.models.MINIROCKET_Pytorch import MiniRocketFeatures
# 参见 MiniRocketPlus 与 get_minirocket_features
```

模型对应：[MiniRocket 与
MultiRocket](1261_ML_Tasks_TimeSeries_ML_MiniRocket.md)、[PatchTST](0638_ML_Tasks_TimeSeries_Deep_PatchTST.md)、[TCN](0626_ML_Tasks_TimeSeries_Deep_TCN.md)。

## tslearn

| 项   | 说明                                                                                                                                                            |
| --- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 定位  | 时序**机器学习**：距离、聚类、分类、预处理、近似                                                                                                                                    |
| 距离  | **DTW**（带 Sakoe-Chiba/Itakura 约束）、soft-DTW、LB\_Keogh、Global Alignment Kernel                                                                                  |
| 聚类  | `TimeSeriesKMeans`（欧氏/DTW/soft-DTW，**DBA 重心**）、`KShape`、`KernelKMeans`                                                                                        |
| 分类  | `KNeighborsTimeSeriesClassifier`、`TimeSeriesSVC`、**`ShapeletModel`**（Learning Shapelets）                                                                      |
| 预处理 | `TimeSeriesScalerMeanVariance`、`TimeSeriesResampler`、`PiecewiseAggregateApproximation`、`SymbolicAggregateApproximation`、`OneD_SymbolicAggregateApproximation` |
| 数据  | `to_time_series_dataset`（支持不等长，用 NaN 填充）、UCR 加载                                                                                                               |
| 评估  | `silhouette_score`（含 DTW 度量）                                                                                                                                  |

``` python
import numpy as np
from tslearn.utils import to_time_series_dataset
from tslearn.clustering import TimeSeriesKMeans, silhouette_score
from tslearn.neighbors import KNeighborsTimeSeriesClassifier
from tslearn.preprocessing import TimeSeriesScalerMeanVariance
from tslearn.metrics import dtw, dtw_path

X = TimeSeriesScalerMeanVariance().fit_transform(to_time_series_dataset(list_of_series))
km = TimeSeriesKMeans(n_clusters=4, metric="dtw", max_iter=15,
                      metric_params={"global_constraint": "sakoe_chiba", "sakoe_chiba_radius": 10}, random_state=0).fit(X)
print(silhouette_score(X, km.labels_, metric="dtw"))
knn = KNeighborsTimeSeriesClassifier(n_neighbors=1, metric="dtw").fit(Xtr, ytr)
```

对应原理：[kNN 与 动态时间规整
DTW](1260_ML_Tasks_TimeSeries_ML_DTW.md)、[聚类与原型](1266_ML_Tasks_TimeSeries_ML_Clustering.md)、[符号化
SAX 与 BOSS](1265_ML_Tasks_TimeSeries_ML_SAX.md)、[Matrix Profile 与
Shapelet](1264_ML_Tasks_TimeSeries_ML_MatrixProfile.md)。

## 对比与选择

| 维度             | tsai           | tslearn            | sktime / aeon                                                         |
| -------------- | -------------- | ------------------ | --------------------------------------------------------------------- |
| 主要任务           | 分类/回归深度模型；兼顾预测 | 距离、聚类、kNN、Shapelet | 全任务，经典方法**覆盖最广**                                                      |
| 深度模型           | **丰富**（fastai） | 无（仅 Shapelet 网络）   | 少                                                                     |
| DTW 等距离        | 有限             | **强**              | 有（`aeon.distances`）                                                   |
| 聚类             | 弱              | **强**              | 强                                                                     |
| HIVE-COTE/字典方法 | 无              | 无                  | **有**，见 [HIVE-COTE 与区间 字典方法](1262_ML_Tasks_TimeSeries_ML_HIVECOTE.md) |
| 预测             | 基础             | 无                  | **强**                                                                 |
| 维护             | 活跃             | 较慢                 | 活跃（aeon 分支）                                                           |
| 学习曲线           | 需熟悉 fastai     | 简单（sklearn 风格）     | 中                                                                     |

选择建议：

``` mermaid
flowchart TD
    A["任务"] --> B{"分类 回归"}
    A --> C{"聚类 距离 检索"}
    A --> D{"预测"}
    B --> E["先 MiniRocket 基线 再 InceptionTime tsai HC2 sktime aeon"]
    C --> F["tslearn DBA k-Shape"]
    D --> G["Nixtla Darts"]
```

图中：按任务选库。结论：**分类先上 MiniRocket 基线，聚类/距离用 tslearn，预测用 Nixtla/Darts。**

## 实务建议

1.  分类/回归的标准流程：**1NN-DTW 与 MiniRocket 基线** → InceptionTime/ResNet → 集成；
2.  **按时间或按受试者分组划分**，防止同一受试者/设备同时在训练与测试，见
    [时序交叉验证与泄漏](1254_ML_Tasks_TimeSeries_ML_TimeSeriesCV.md)；
3.  先用 `lr_find` 确定学习率，再 one-cycle 训练；
4.  数据少时做增强，见 [小数据与过拟合](1273_ML_Tasks_TimeSeries_Deep_SmallData.md)；
5.  报告多个种子；
6.  注意 tsai/fastai/PyTorch 版本兼容。

## Reference

  - [Oguiza, tsai - A state-of-the-art deep learning library for time
    series and sequential data
    (GitHub)](https://github.com/timeseriesAI/tsai)
  - [Tavenard et al., Tslearn, A Machine Learning Toolkit for Time
    Series Data (JMLR, 2020)](https://jmlr.org/papers/v21/20-091.html)
  - [Ismail Fawaz et al., InceptionTime: Finding AlexNet for time series
    classification (DMKD, 2020,
    arXiv 1909.04939)](https://arxiv.org/abs/1909.04939)
  - [Middlehurst et al., aeon: a Python toolkit for learning from time
    series (JMLR, 2024)](https://jmlr.org/papers/v25/23-1444.html)
