-----

| Title     | ML Tasks TimeSeries ML GlobalLocal                     |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-03T03:40:06Z`                                 |
| Updated @ | `2026-12-03T03:40:06Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1255) |

-----

# 全局模型与局部模型

面对成千上万条时间序列（每个
SKU、每台设备、每个门店一条），有两种建模思路：**局部模型**（local）为**每条序列单独**拟合一个模型；**全局模型**（global）用**所有序列一起**训练**一个**模型。传统统计方法（ARIMA、ETS）天然是局部的；GBDT
与深度学习天然适合全局。近年的竞赛（M4、M5）与大量工业实践表明：**序列多且有相似性时，全局模型往往更准、更省**。基础模型
[基础模型预测方法](0609_ML_Tasks_TimeSeries_Foundation.md)
则是全局思想的极致。

## 两种范式

``` mermaid
flowchart LR
    subgraph L["局部模型"]
      direction TB
      S1["序列 1"] --> M1["模型 1"]
      S2["序列 2"] --> M2["模型 2"]
      S3["序列 N"] --> M3["模型 N"]
    end
    subgraph G["全局模型"]
      direction TB
      A1["序列 1"] --> GM["一个共享模型"]
      A2["序列 2"] --> GM
      A3["序列 N"] --> GM
    end
```

图中：左侧每条序列一个模型，参数互不共享；右侧所有序列汇入同一个模型。结论：全局模型把**跨序列的共性**（季节形状、对促销的反应）一起学习。

形式化：局部模型对第 $i$ 条序列拟合 $\\hat y^{(i)}*{t+h}=f\_i\\bigl(y^{(i)}*{\\le
t}\\bigr)$；全局模型共享参数 $\\theta$：

$$ \\hat y^{(i)}*{t+h}=f\\bigl(y^{(i)}*{t-L+1:t},\\ \\mathbf
x^{(i)}\_t,\\ \\mathbf s^{(i)};\\ \\theta\\bigr) $$

其中：

  - $y^{(i)}\_{t-L+1:t}$：第 $i$ 条序列最近 $L$ 步历史；
  - $\\mathbf x^{(i)}\_t$：时变协变量（价格、日历、促销）；
  - $\\mathbf s^{(i)}$：**静态特征**（类别、门店、地区）或序列 ID 的嵌入，让模型区分不同序列；
  - $\\theta$：**所有序列共享**的参数。

## 对比

| 维度        | 局部模型              | 全局模型                         |
| --------- | ----------------- | ---------------------------- |
| 参数        | 每条序列一套            | 全体共享                         |
| 数据利用      | 每条序列只有自己的历史       | 跨序列借力，**样本量大**               |
| 短序列 / 冷启动 | 数据太少，难拟合          | **可预测新序列**（无历史或历史很短）         |
| 序列差异      | 完全个性化             | 靠静态特征与归一化适应；差异过大效果下降         |
| 过拟合风险     | 高（参数多、样本少）        | 低（正则化隐含于共享）                  |
| 训练成本      | 序列数 × 单次拟合        | 一次训练（但单次较重）                  |
| 部署维护      | 大量小模型，管理繁琐        | 单一模型，易上线                     |
| 可解释性      | 好（逐序列）            | 较弱，但可通过特征重要性解释               |
| 典型模型      | ARIMA、ETS、Prophet | GBDT、N-BEATS、DeepAR、TFT、基础模型 |

## 全局模型何时更好

  - 序列**数量多**（成百上千），每条序列**长度有限**；
  - 序列之间**相似**（同类商品的季节形状、同型号设备的退化曲线）；
  - 存在**冷启动**需求（新品、新店）；
  - 需要利用**共同的外生变量**（价格、促销、天气）；
  - 目标是**一次部署**服务所有序列。

局部模型仍然适用于：序列很少且很长、每条序列行为独特（金融资产、关键设备）、需要极强的解释性、或者基线对比。**最稳妥的做法是二者并用并组合**，见
[预测组合](1250_ML_Tasks_TimeSeries_Classical_Combination.md)，M4 的冠军 ES-RNN
即是"局部统计 + 全局神经"混合，见 [ES-RNN
统计与深度混合](1278_ML_Tasks_TimeSeries_Deep_ESRNN.md)。

## 全局模型的关键处理

| 问题        | 做法                                                                                                                                            |
| --------- | --------------------------------------------------------------------------------------------------------------------------------------------- |
| **尺度差异大** | 每条序列各自归一化（除以均值、RevIN、log），见 [归一化 RevIN](1229_ML_Tasks_TimeSeries_Data_RevIN.md)、[差分与对数变换 Box-Cox](1228_ML_Tasks_TimeSeries_Data_Transform.md) |
| 区分序列      | 静态特征（类别编码、ID 嵌入）                                                                                                                              |
| 样本不平衡     | 长序列样本多，可对序列/时间加权采样                                                                                                                            |
| 序列长度不一    | 按窗口切样本，短序列补齐或掩码                                                                                                                               |
| 间歇与零膨胀    | Tweedie / 零膨胀分布，见 [间歇需求 Croston 与 TSB](1248_ML_Tasks_TimeSeries_Classical_Croston.md)                                                         |
| 评估        | 按序列汇总并加权，注意大序列主导，见 [MAPE sMAPE MASE](1311_ML_Tasks_TimeSeries_Metrics_MAPEMASE.md)                                                            |
| 数据划分      | 按**同一时间 cutoff** 切所有序列，见 [时序交叉验证与泄漏](1254_ML_Tasks_TimeSeries_ML_TimeSeriesCV.md)                                                             |

## 介于二者之间：分组全局模型

序列太异质时，不必全部放入一个模型，可以**先聚类/分组再各训一个全局模型**：

  - 按业务类别（品类、地区）分组；
  - 按序列特征（季节强度、间歇性、量级）聚类，见
    [聚类与原型](1266_ML_Tasks_TimeSeries_ML_Clustering.md)；
  - **混合专家**或路由：根据特征选择模型。

## 代码

``` python
import lightgbm as lgb
from mlforecast import MLForecast

# df: unique_id, ds, y（+ 静态列 cat、协变量 price 等）
fcst = MLForecast(
    models=[lgb.LGBMRegressor(n_estimators=500, learning_rate=0.05, num_leaves=63)],
    freq="D",
    lags=[1, 7, 14, 28],
    target_transforms=None,
    date_features=["dayofweek", "month"],
)
fcst.fit(df, static_features=["cat"])                    # 一个模型训练所有序列
pred = fcst.predict(h=28)

# 局部模型对比：对每条序列各拟合 AutoETS
from statsforecast import StatsForecast
from statsforecast.models import AutoETS
sf = StatsForecast(models=[AutoETS(season_length=7)], freq="D")
pred_local = sf.forecast(df=df[["unique_id", "ds", "y"]], h=28)
```

## 实务建议

1.  **先用局部统计基线**（朴素、ETS）衡量难度，再上全局模型，见 [朴素 季节朴素
    漂移基线](1233_ML_Tasks_TimeSeries_Classical_Baselines.md)；
2.  全局 GBDT 是表格化预测的强基线，见 [LightGBM
    全局预测实战](1257_ML_Tasks_TimeSeries_ML_LightGBM.md)；
3.  全局深度模型适合超大规模与复杂协变量，见 [深度学习预测方法](0606_ML_Tasks_TimeSeries_Deep.md)；
4.  层级序列的全局预测要结合协调，见
    [层级预测与协调](1249_ML_Tasks_TimeSeries_Classical_Hierarchical.md)；
5.  按序列类型分层汇报误差，找出全局模型表现差的子集，再做局部补充；
6.  把局部与全局的结果平均，常常比任意一个更好。

## Reference

  - [Montero-Manso & Hyndman, Principles and algorithms for forecasting
    groups of time series: Locality and globality
    (IJF, 2021)](https://doi.org/10.1016/j.ijforecast.2021.03.004)
  - [Januschowski et al., Criteria for classifying forecasting methods
    (IJF, 2020)](https://doi.org/10.1016/j.ijforecast.2019.05.008)
  - [Smyl, A hybrid method of exponential smoothing and recurrent neural
    networks for time series forecasting
    (IJF, 2020)](https://doi.org/10.1016/j.ijforecast.2019.03.017)
