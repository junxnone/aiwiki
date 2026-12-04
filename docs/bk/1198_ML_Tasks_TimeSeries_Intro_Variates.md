-----

| Title     | ML Tasks TimeSeries Intro Variates                     |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-03T02:51:08Z`                                 |
| Updated @ | `2026-12-04T02:58:41Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1198) |

-----

# 单变量 多变量 与协变量

时间序列数据的"形状"直接决定模型选择与数据组织。三个概念最容易混淆：**单变量 /
多变量**（有几个被预测的序列）、**协变量**（辅助预测的外生信息，进一步分为过去协变量、未来已知协变量、静态协变量）、**单条
/ 多条序列**（局部模型 vs 全局模型）。本文把它们放在一张图里说清楚。任务全景见
[时间序列任务对照](1195_ML_Tasks_TimeSeries_Intro_TaskMap.md)。

## 三种数据形态

| 形态                    | 数据                                          | 例子                      | 建模关注点          |
| --------------------- | ------------------------------------------- | ----------------------- | -------------- |
| 单变量（univariate）       | 一条序列 $y\_t$                                 | 某商店的日销量                 | 自相关、趋势、季节      |
| 多变量（multivariate）     | 多条同时观测的序列 $\\mathbf y\_t\\in\\mathbb R^{C}$ | 电网 321 个用户的用电；多个传感器     | 变量间的依赖与同步性     |
| 带协变量（with covariates） | 目标序列 + 外生序列 $\\mathbf x\_t$                 | 销量 + 价格 + 促销 + 节假日 + 天气 | 外生驱动，未来协变量是否已知 |

表中第二列是数据的数学形态，$C$
为变量数（通道数）。**多变量预测**把多条序列都作为预测目标；**带协变量**时只预测目标，协变量仅提供信息。

## 协变量的三种角色

``` mermaid
flowchart TD
    T["时间轴 过去 到 现在 到 未来"] --> P["过去协变量 只有历史值 例如 历史气温 历史客流"]
    T --> F["未来已知协变量 未来值已知 例如 日历 节假日 计划促销 天气预报"]
    T --> S["静态协变量 不随时间变化 例如 门店类型 SKU 品类"]
```

图中：

  - **过去协变量（past-observed）**：只在预测起点之前有值，预测未来时无法获得（如已发生的实际气温）；
  - **未来已知协变量（known-future）**：未来取值提前知道（日历、节假日、计划中的价格与促销、天气预报值）；
  - **静态协变量（static）**：与序列绑定、不随时间变化（门店 ID、品类、地区）；
  - 结论：模型是否能利用**未来已知协变量**，是区分不同模型能力的重要指标，例如
    [TFT](0634_ML_Tasks_TimeSeries_Deep_TFT.md) 明确区分三类输入。

## 多变量里的关键问题：通道独立还是混合

多变量序列有两条路线：

| 策略            | 做法               | 好处               | 风险           |
| ------------- | ---------------- | ---------------- | ------------ |
| 通道独立（CI）      | 每条序列单独处理，共享同一套参数 | 参数少、稳健、可扩展到任意通道数 | 忽略变量间关系      |
| 通道混合 / 依赖（CD） | 显式建模变量间交互        | 能利用跨变量信息         | 变量多时易过拟合、成本高 |

详见
[通道独立与通道混合](1270_ML_Tasks_TimeSeries_Deep_ChannelIndependence.md)；[PatchTST](0638_ML_Tasks_TimeSeries_Deep_PatchTST.md)
采用 CI，[iTransformer](0639_ML_Tasks_TimeSeries_Deep_iTransformer.md)
把每个变量当成一个 token 去建模变量间关系。

## 局部模型 vs 全局模型

"多条序列"还有另一个维度：一个模型服务多少条序列。

  - **局部模型**：一条序列一套参数（ARIMA、ETS）；
  - **全局模型**：多条序列合在一起训练一套参数，靠静态协变量和协变量区分个体（GBDT、DeepAR、N-BEATS、基础模型）。

数据量大、序列相似时，全局模型通常更好；详见
[全局模型与局部模型](1255_ML_Tasks_TimeSeries_ML_GlobalLocal.md)。

## 数据组织方式

长表（long format）是最通用的组织方式：

| unique\_id | ds（时间）     | y（目标） | price（未来已知） | temp（过去） | store\_type（静态） |
| ---------- | ---------- | ----- | ----------- | -------- | --------------- |
| A          | 2025-01-01 | 120   | 9.9         | 3.1      | 大店              |
| A          | 2025-01-02 | 135   | 9.9         | 2.5      | 大店              |
| B          | 2025-01-01 | 40    | 12.0        | 3.1      | 小店              |

表后说明：`unique_id` 区分序列；`ds` 是时间戳；`y` 是目标；其余列按角色分类为未来已知、过去协变量和静态属性。Nixtla
系列库（statsforecast、NeuralForecast）采用这种 `unique_id / ds / y` 约定，见
[statsforecast 与
NeuralForecast](1320_ML_Tasks_TimeSeries_Tools_Nixtla.md)。宽表（每列一个变量）适合学术基准的多变量序列。

## 使用建议

1.  **先确认协变量的"未来是否可得"**：过去协变量被当作未来已知使用，是常见的信息泄漏，见
    [数据泄漏与前视偏差](1227_ML_Tasks_TimeSeries_Data_Leakage.md)；
2.  未来协变量本身若是**预测值**（如天气预报），训练时要用**当时的预报**而非事后的实际值，否则回测偏乐观；
3.  多变量并不总比单变量好：变量间无稳定关系时，CI 模型往往更稳；
4.  静态属性用类别编码或嵌入，见 [滞后 滚动 日历
    傅里叶特征](1253_ML_Tasks_TimeSeries_ML_Features.md)；
5.  变量尺度差异大时先分别归一化，见 [RevIN
    可逆实例归一化](1229_ML_Tasks_TimeSeries_Data_RevIN.md)。

## 变量之间的依赖怎么量化

多变量建模前，先量化变量间的依赖，才能判断值不值得做通道混合：

$$
\\rho\_{xy}(k)=\\frac{\\text{Cov}(x\_t,,y\_{t+k})}{\\sigma\_x\\sigma\_y}
$$

其中：

  - $\\rho\_{xy}(k)$：**互相关函数**，$k\>0$ 表示 $x$ **领先** $y$ $k$ 步；
  - 峰值位置给出**滞后关系**（如气温领先用电 2 小时），峰值大小给出相关强度；
  - 相关不等于因果，因果检验见 [向量自回归 VAR](1244_ML_Tasks_TimeSeries_Classical_VAR.md)
    与格兰杰因果检验。

| 依赖类型   | 判断方法                                                                    | 建模含义                                                                       |
| ------ | ----------------------------------------------------------------------- | -------------------------------------------------------------------------- |
| 同期相关   | 互相关在 $k=0$ 处高                                                           | 通道混合可能有用                                                                   |
| 领先-滞后  | 互相关峰值在 $k\\ne0$                                                         | 用对方的滞后值作协变量                                                                |
| 长期共同趋势 | 协整检验，见 [协整与误差修正模型](1245_ML_Tasks_TimeSeries_Classical_Cointegration.md) | 差分后会丢失长期关系                                                                 |
| 弱相关    | 互相关接近 0                                                                 | 通道独立更稳，见 [通道独立与通道混合](1270_ML_Tasks_TimeSeries_Deep_ChannelIndependence.md) |

表后说明：先用互相关与协整判断依赖的形态，再决定模型的变量交互方式。

## 协变量使用的检查清单

1.  协变量在预测时点**是否已知**？未来未知的只能用历史；
2.  数据的**可用时间**是否早于预测原点？见
    [特征管道与特征存储](1328_ML_Tasks_TimeSeries_Engineering_FeatureStore.md)；
3.  回测时是否使用了**当时的预报**而非事后实际值？
4.  协变量缺失或延迟时有无降级策略？
5.  是否做了**消融**：去掉协变量后性能下降多少？

## 数据形态转换

``` python
import pandas as pd

wide = df.pivot(index="ds", columns="unique_id", values="y")        # 长表 → 宽表（行为时间，列为变量）
long = wide.reset_index().melt(id_vars="ds", var_name="unique_id", value_name="y")   # 宽表 → 长表
corr = wide.corr()                                                  # 同期相关
lagcorr = {k: wide["a"].corr(wide["b"].shift(-k)) for k in range(-12, 13)}   # 互相关
```

## Reference

  - [Temporal Fusion Transformers
    (arXiv 1912.09363)](https://arxiv.org/abs/1912.09363)
  - [Forecasting: Principles and Practice - Dynamic regression &
    regressors](https://otexts.com/fpp3/)
  - [Nixtla NeuralForecast -
    数据格式与外生变量](https://nixtlaverse.nixtla.io/neuralforecast/)
