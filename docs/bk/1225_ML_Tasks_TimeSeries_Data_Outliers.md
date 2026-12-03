-----

| Title     | ML Tasks TimeSeries Data Outliers                      |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-03T03:18:48Z`                                 |
| Updated @ | `2026-12-03T03:18:48Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1225) |

-----

# 异常值与突变点处理

时间序列里的"怪点"有两大类：**异常值（outlier）**——偶发的离群点或短暂尖峰；**突变点（change
point）**——序列统计性质（均值、方差、趋势）发生**永久性**的改变。两者处理方式截然不同：异常值通常要**修正或剔除**，突变点反而是**要被建模的真实结构变化**。区分错了，会把真实的水平切换"抹平"，或让模型被一个坏点带偏。异常检测任务本身见
[时间序列异常检测](0609_ML_Tasks_TimeSeries_Anomaly.md)。

## 几种类型

| 类型           | 形态           | 常见原因           | 处理倾向         |
| ------------ | ------------ | -------------- | ------------ |
| 加性异常值（AO）    | 单点偏离，前后恢复    | 录入错误、传感器毛刺     | 修正/插补        |
| 创新性异常值（IO）   | 冲击后按序列自身动态衰减 | 真实的一次性冲击       | 依情况，常保留并建模   |
| **水平漂移（LS）** | 均值永久跳变       | 设备更换、政策变化、定义变更 | **建模，不要抹平**  |
| 临时变化（TC）     | 突变后指数衰减回基线   | 促销、故障恢复        | 干预变量         |
| 趋势/方差变化      | 斜率或波动率改变     | 市场制度转换         | 分段建模 / 异方差模型 |

这套分类来自干预分析与 ARIMA 异常值检测（Chen & Liu，1993），在 R 的 `tsoutliers` 包中实现。

## 检测异常值

``` mermaid
flowchart LR
    S["原序列"] --> D["去季节与趋势 STL 残差"]
    D --> R["稳健统计 中位数 MAD IQR"]
    R --> F["标记离群点 超过阈值"]
    F --> H["人工核对 业务含义"]
```

图中：先**去掉季节和趋势**（否则每个周期峰值都会被误判），在**残差**上用稳健统计检测，再人工核对。结论：**不要直接在原序列上设固定阈值**。

| 方法                   | 做法                   | 说明                                                                                                                          |
| -------------------- | -------------------- | --------------------------------------------------------------------------------------------------------------------------- |
| Z-score              | 偏离均值超过 $k$ 倍标准差      | 对离群点自身敏感（均值、标准差被拉偏）                                                                                                         |
| **稳健 Z（MAD）**        | 用中位数与 MAD 标准化        | 抗离群点                                                                                                                        |
| IQR 法                | 超出箱线图上下须             | 简单                                                                                                                          |
| Hampel 滤波            | 滑动窗口内用中位数与 MAD 判断并替换 | 时序常用，保留结构                                                                                                                   |
| STL 残差 + 稳健阈值        | 分解后在残差上检测            | 适合季节序列，见 [季节 趋势分解 STL](1230_ML_Tasks_TimeSeries_Data_STL.md)                                                                |
| 模型残差                 | 拟合 ARIMA/ETS，用标准化残差  | 带统计依据，见 [残差诊断](1238_ML_Tasks_TimeSeries_Classical_Diagnostics.md)                                                           |
| Isolation Forest、LOF | 对窗口特征检测              | 见 [Isolation Forest](0733_ML_OML_IsolationForest.md)、[距离与密度方法 LOF kNN](1300_ML_Tasks_TimeSeries_Anomaly_DistanceDensity.md) |

稳健 Z 分数为

$$ z\_i=\\frac{0.6745,(r\_i-\\tilde r)}{\\text{MAD}},\\qquad
\\text{MAD}=\\text{median}\\bigl(\\lvert r\_i-\\tilde r\\rvert\\bigr) $$

其中：

  - $r\_i$：第 $i$ 个点（通常是 STL 或模型残差）；$\\tilde r$：残差的中位数；
  - $\\text{MAD}$：中位数绝对偏差，对离群点不敏感；
  - $0.6745$：使其在正态分布下与标准差尺度一致的常数（$1/1.4826$）；
  - 常用阈值 $\\lvert z\_i\\rvert\>3.5$ 判为离群点。

<!-- end list -->

``` python
import numpy as np, pandas as pd
from statsmodels.tsa.seasonal import STL

res = STL(y, period=24, robust=True).fit()          # robust=True 减少异常值对分解的影响
r = res.resid
mad = np.median(np.abs(r - np.median(r)))
z = 0.6745 * (r - np.median(r)) / mad
outliers = z.abs() > 3.5

# Hampel 滤波：窗口 2k+1，阈值 t 倍 MAD
def hampel(s, k=7, t=3):
    med = s.rolling(2*k+1, center=True, min_periods=1).median()
    mad = (s - med).abs().rolling(2*k+1, center=True, min_periods=1).median()
    bad = (s - med).abs() > t * 1.4826 * mad
    return s.mask(bad, med), bad
```

注意 `center=True` 的 Hampel 使用了未来数据，只适合**离线清洗训练集**；要在线使用须改成因果窗口。

## 处理异常值

| 策略            | 做法                                                      | 何时用              |
| ------------- | ------------------------------------------------------- | ---------------- |
| 保留并标记         | 加指示变量                                                   | 异常本身有业务意义（促销、故障） |
| 替换为局部中位数/插值   | 见 [缺失值与不规则采样](1224_ML_Tasks_TimeSeries_Data_Missing.md) | 明显是噪声或录入错误       |
| 缩尾（winsorize） | 截断到分位数                                                  | 重尾数据，保留顺序信息      |
| 稳健损失          | MAE、Huber、分位数损失                                         | 训练时降低异常值权重       |
| 干预变量          | 为事件加哑变量/回归项                                             | 已知的促销、节假日、停电     |
| 删除            | 剔除整段                                                    | 传感器故障期、系统迁移期     |

**重要**：只对**训练数据**做清洗，评估用的测试数据保持原样，否则就是泄漏，见
[数据泄漏与前视偏差](1227_ML_Tasks_TimeSeries_Data_Leakage.md)。**异常检测任务不要清洗异常**，那是你要找的东西。

## 检测突变点

突变点检测要找"统计性质改变的时刻"。

| 方法                           | 原理                  | 说明                                                                            |
| ---------------------------- | ------------------- | ----------------------------------------------------------------------------- |
| CUSUM                        | 累计偏离，超过阈值报警         | 在线、简单，见 [控制图 3σ CUSUM EWMA](1299_ML_Tasks_TimeSeries_Anomaly_ControlChart.md) |
| PELT                         | 带惩罚的最优分割，精确且近线性时间   | 离线首选，库 `ruptures`                                                             |
| Binary Segmentation / Window | 递归或滑窗比较左右分布         | 近似、快                                                                          |
| Bayesian Online CPD          | 在线更新"距上次突变的运行长度"的后验 | 概率输出                                                                          |
| 结构突变检验                       | Chow、Bai-Perron 检验  | 计量经济学，给出显著性                                                                   |
| 模型方法                         | 状态空间模型的水平干预         | 见 [状态空间与 Kalman 滤波预测](1243_ML_Tasks_TimeSeries_Classical_StateSpace.md)       |

``` python
# pip install ruptures
import ruptures as rpt
algo = rpt.Pelt(model="rbf", min_size=24, jump=1).fit(y.values.reshape(-1, 1))
bkps = algo.predict(pen=10)                  # 惩罚系数控制分段数量；bkps 为各段结束位置
```

`pen`（惩罚）和 `min_size` 决定检出灵敏度，没有"唯一正确值"，需结合业务确认。

## 突变点之后怎么办

1.  **确认原因**（改版、传感器更换、政策、新门店）：是真实变化还是数据口径变化；
2.  **只用突变点之后的数据训练**，或加**分段指示变量**；
3.  统计模型：加入水平移位/斜率变化回归项；ETS 对水平变化适应较快；
4.  深度模型：实例归一化帮助适应水平变化，见 [RevIN
    可逆实例归一化](1229_ML_Tasks_TimeSeries_Data_RevIN.md)；
5.  线上监控漂移并触发重训，见
    [概念漂移与再训练策略](1329_ML_Tasks_TimeSeries_Engineering_Drift.md)；
6.  误把突变点当作异常值"修正"，会让预测长期偏离新水平。

## 区分异常值与突变点

| 特征    | 异常值               | 突变点            |
| ----- | ----------------- | -------------- |
| 持续时间  | 一点或短时             | 之后持续           |
| 之后的水平 | 回到原基线             | 停在新水平          |
| 是否应修正 | 通常是               | 不修正，要建模        |
| 判别方法  | 看**后续几个点**是否回到原水平 | 看分段均值/方差是否显著不同 |

## 常见错误

  - 在含季节的原序列上直接设阈值，把每个峰值当异常；
  - 用全序列均值/标准差检测（含未来）；
  - 修正后评估指标"变好"，其实是把难的点删掉了；
  - 对促销尖峰一律剔除，导致无法预测促销；
  - 把设备更换造成的水平切换当异常删除。

## Reference

  - [Chen & Liu, Joint estimation of model parameters and outlier
    effects in time series
    (JASA, 1993)](https://doi.org/10.1080/01621459.1993.10594321)
  - [Truong et al., Selective review of offline change point detection
    methods (Signal Processing, 2020,
    arXiv 1801.00718)](https://arxiv.org/abs/1801.00718)
  - [ruptures](https://centre-borelli.github.io/ruptures-docs/)
  - [Forecasting: Principles and Practice - Missing values and
    outliers](https://otexts.com/fpp3/missing-outliers.html)
