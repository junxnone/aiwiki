-----

| Title     | ML Tasks TimeSeries Classical Combination              |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-03T03:34:07Z`                                 |
| Updated @ | `2026-12-04T03:50:04Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1250) |

-----

# 预测组合

预测领域最稳健的经验之一：**把多个不同模型的预测平均起来，通常比任何单个模型都好或至少不差**（Bates & Granger, 1969；M
系列竞赛反复验证）。这就是**预测组合**（forecast combination /
ensembling）。它不需要找"最好的模型"，而是靠**差异互补**降低风险。从简单平均到加权、堆叠，再到深度模型的集成，是实战里**性价比最高**的提升手段。基线和模型见
[朴素 季节朴素
漂移基线](1233_ML_Tasks_TimeSeries_Classical_Baselines.md)、[ARIMA](0624_ML_Tasks_TimeSeries_Classical_ARIMA.md)。

## 为什么有效

设两个预测误差分别为 $e\_1,e\_2$，方差 $\\sigma\_1^2,\\sigma\_2^2$，相关系数 $\\rho$。等权平均
$\\bar e=(e\_1+e\_2)/2$ 的方差：

$$ \\text{Var}(\\bar
e)=\\frac14\\bigl(\\sigma\_1^2+\\sigma\_2^2+2\\rho,\\sigma\_1\\sigma\_2\\bigr)
$$

其中：

  - $\\sigma\_1^2,\\sigma\_2^2$：两个模型各自的预测误差方差；
  - $\\rho\\in\[-1,1\]$：两个模型**误差的相关系数**；
  - 当 $\\rho\<1$ 时，平均后的方差**小于**各自方差的平均；误差相关越低（模型越不同），收益越大。

直觉：模型 A 在这里偏高，B 在那里偏低，平均后互相抵消。收益来自：

1.  **降低方差**（对模型错设和估计误差的鲁棒）；
2.  **降低选错模型的风险**（不知道哪个最好时，平均比赌一个稳）；
3.  **覆盖不同结构**（线性 vs 非线性、局部 vs 全局）。

## 常见组合方式

| 方法                  | 做法                                      | 说明                                                |
| ------------------- | --------------------------------------- | ------------------------------------------------- |
| **简单平均**            | $\\hat y=\\frac1M\\sum\_m\\hat y^{(m)}$ | **出奇的强**（"forecast combination puzzle"：复杂加权常不如等权） |
| 中位数 / 修剪平均          | 取各模型预测的中位数                              | 抗个别模型离谱                                           |
| 加权平均                | 按过去表现（如逆误差）加权                           | 权重要稳健估计，否则过拟合                                     |
| **回归/堆叠（stacking）** | 用验证集预测作为特征，学一个元模型                       | 灵活，需要严格防泄漏                                        |
| 动态加权                | 权重随时间更新（如按最近误差）                         | 适应模型表现漂移                                          |
| 贝叶斯模型平均             | 按后验概率加权                                 | 理论优雅，计算重                                          |
| 选择性组合               | 先剔除差的，再平均                               | 实用折中                                              |

加权组合的权重可用逆均方误差：

$$ w\_m=\\frac{1/\\text{MSE}*m}{\\sum*{k}1/\\text{MSE}\_k} $$

其中 $\\text{MSE}\_m$ 是模型 $m$ 在**验证期**的均方误差，权重和为
1；表现越好权重越大。**必须用独立的验证期估计**，否则偏乐观，见
[数据泄漏与前视偏差](1227_ML_Tasks_TimeSeries_Data_Leakage.md)。

``` mermaid
flowchart LR
    D["同一份数据"] --> M1["模型 1 ETS"]
    D --> M2["模型 2 ARIMA"]
    D --> M3["模型 3 Theta"]
    D --> M4["模型 4 全局 GBDT"]
    M1 --> C["组合 平均 或 加权 或 堆叠"]
    M2 --> C
    M3 --> C
    M4 --> C
    C --> F["最终预测 与 区间"]
```

图中：同一份数据训练多种不同机理的模型，预测汇聚到组合器。结论：**成员要"各有所长"**——统计、机器学习、深度并用，比同类模型的堆叠收益更大。

## 竞赛中的证据

  - **M3/M4**：简单平均（如 ETS、ARIMA、Theta 的组合 "Comb"）长期是强基线；M4
    中领先方案多为统计模型组合或"统计+ML"混合，见 [M3 M4 M5
    预测竞赛数据](1220_ML_Tasks_TimeSeries_Data_MCompetitions.md)；
  - **M5**：优胜方案是多个 LightGBM 模型（不同层级/不同递归策略）的组合；
  - **M6、金融预测**：组合持续有效。

经验：**简单平均 + 差异大的 3\~5 个模型**是一个很难被击败的起点。

## 代码

``` python
import numpy as np
# 假设 preds: {"ets": (H,), "arima": (H,), "theta": (H,), "lgbm": (H,)}
P = np.vstack(list(preds.values()))
avg    = P.mean(axis=0)
median = np.median(P, axis=0)

# 逆误差加权（权重由验证期 MSE 估计）
mse = np.array([np.mean((val_true - val_pred[k]) ** 2) for k in preds])
w = (1 / mse) / (1 / mse).sum()
weighted = (w[:, None] * P).sum(axis=0)

# statsforecast 里直接放多个模型再平均
from statsforecast import StatsForecast
from statsforecast.models import AutoETS, AutoARIMA, Theta
sf = StatsForecast(models=[AutoETS(season_length=12), AutoARIMA(season_length=12), Theta(season_length=12)], freq="MS")
fc = sf.forecast(df=Y_df, h=12)
fc["comb"] = fc[["AutoETS", "AutoARIMA", "Theta"]].mean(axis=1)
```

## 概率预测的组合

点预测平均容易；分布预测的组合要注意：

| 方式                        | 说明                                                                             |
| ------------------------- | ------------------------------------------------------------------------------ |
| **分位数平均**（Vincentization） | 对各模型的同一分位数取平均，保持分位数形状                                                          |
| 概率平均（线性池）                 | 对各模型的 CDF 平均，混合分布，**区间偏宽**                                                     |
| 样本合并                      | 合并各模型的样本路径                                                                     |
| 重新校准                      | 组合后用共形方法校准覆盖率，见 [共形预测与预测区间校准](1251_ML_Tasks_TimeSeries_Classical_Conformal.md) |

分位数平均通常更锐利且校准较好，见
[点预测与概率预测的区别](1196_ML_Tasks_TimeSeries_Intro_ProbForecast.md)。

## 深度/ML 里的集成

  - **多种子、多超参数**的同一模型集成（N-BEATS 使用大量模型集成，见
    [N-BEATS](0628_ML_Tasks_TimeSeries_Deep_NBEATS.md)）；
  - **多损失/多回看窗口/多尺度**集成；
  - **快照集成**（同一训练过程的多个检查点）；
  - GBDT 的 bagging/boosting 本身就是集成，见 [GBDT
    预测](0658_ML_Tasks_TimeSeries_ML_GBDT.md)；
  - **基础模型 + 本地模型**组合：零样本预测与领域模型平均，见
    [模型选型决策树](1205_ML_Tasks_TimeSeries_Intro_ModelSelection.md)。

## 实务建议

1.  **先建立单模型的强基线**，再组合；
2.  成员选择：差异大（机理不同）、各自不太差；
3.  **从等权平均开始**，只有在验证集上稳定优于等权时才用加权/堆叠；
4.  权重/元模型必须在**与测试期无重叠**的验证期上拟合，滚动重估；
5.  报告组合 vs 最佳单模型的提升，及对成员剔除的敏感性；
6.  成本考虑：推理成本是各成员之和；
7.  记录各成员的失败模式（哪类序列表现差），便于路由（按序列特征选择模型）；
8.  层级预测协调本身也是一种组合，见
    [层级预测与协调](1249_ML_Tasks_TimeSeries_Classical_Hierarchical.md)。

## 局限

  - 所有成员都犯同一类错误（如都忽略某个节假日）时，组合无济于事；
  - 加权/堆叠容易过拟合验证期；
  - 增加系统复杂度与维护成本；
  - 组合预测的可解释性下降。

## Reference

  - [Bates & Granger, The combination of forecasts (Operational Research
    Quarterly, 1969)](https://doi.org/10.1057/jors.1969.103)
  - [Timmermann, Forecast combinations (Handbook of Economic
    Forecasting, 2006)](https://doi.org/10.1016/S1574-0706%2805%2901004-9)
  - [Wang, Hyndman, Li, Kang, Forecast combinations: an over 50-year
    review
    (IJF, 2023)](https://doi.org/10.1016/j.ijforecast.2022.11.005)
  - [Forecasting: Principles and Practice - Combination
    forecasting](https://otexts.com/fpp3/combinations.html)
