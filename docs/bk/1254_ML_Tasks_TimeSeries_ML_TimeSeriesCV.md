-----

| Title     | ML Tasks TimeSeries ML TimeSeriesCV                    |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-03T03:34:29Z`                                 |
| Updated @ | `2026-12-03T03:34:29Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1254) |

-----

# 时序交叉验证与泄漏

机器学习的标准做法是 **K
折交叉验证**——随机打乱数据，每折轮流做验证。**时间序列不能这样做**：随机划分会让模型**用未来的数据训练、去预测过去**，并且相邻样本高度相关，验证集的"邻居"就在训练集里，分数严重**虚高**。时序必须用**尊重时间顺序**的交叉验证，并且在特征、预处理、调参的每一步都警惕**泄漏**。本文是样本划分的方法篇；评估与指标见
[滚动起点回测](1314_ML_Tasks_TimeSeries_Eval_Backtesting.md)，泄漏的类型见
[数据泄漏与前视偏差](1227_ML_Tasks_TimeSeries_Data_Leakage.md)。

## 为什么随机 K 折不行

| 问题        | 说明                                    |
| --------- | ------------------------------------- |
| **时间泄漏**  | 训练集中包含验证样本**之后**的时间点，模型间接"看见未来"       |
| **自相关泄漏** | 相邻样本高度相关（滑窗的相邻样本共享大部分输入），验证样本的近邻在训练集中 |
| **分布不一致** | 随机抽样抹去了趋势与漂移，真实部署是"往后预测"              |
| 结果        | 离线分数乐观，上线后明显变差                        |

## 常见时序划分方案

``` mermaid
flowchart TD
    A["时间轴 左到右"] --> B["扩展窗口 训练集不断变长 验证在其后"]
    A --> C["滑动窗口 训练集定长 向前滑动"]
    A --> D["留出法 单次 末尾一段作测试"]
    A --> E["Purged 与 Embargo 在训练与验证间留隔离带"]
```

图中：四种方案，训练永远在验证之前。结论：\*\*训练 \< 验证（时间）\*\*是铁律，区别在于训练窗口是否定长以及是否留隔离。

| 方案                                      | 做法                                                    | 适用                |
| --------------------------------------- | ----------------------------------------------------- | ----------------- |
| **留出（hold-out）**                        | 取最后一段做测试                                              | 最简单；只一个估计，方差大     |
| **扩展窗口（expanding）**                     | 第 $i$ 折：训练 $\[1,t\_i\]$，验证 $(t\_i,t\_i+H\]$，$t\_i$ 递增 | 数据少、模型随数据增长受益     |
| **滑动窗口（rolling）**                       | 训练长度固定为 $W$，窗口前移                                      | 数据有漂移，只关心近期       |
| **Blocked / Gap**                       | 训练与验证之间留 gap（≥ 滞后/窗口长度）                               | 防止特征窗口造成的重叠泄漏     |
| **Purged + Embargo**（金融，López de Prado） | 清除标签与验证期重叠的训练样本，并在验证后设禁入期                             | 标签覆盖多期（如 N 日收益）   |
| **嵌套 CV**                               | 内层调参、外层评估                                             | 评估调参本身是否过拟合       |
| 多序列：**按时间切**，不按序列切                      | 同一 cutoff 对所有序列                                       | 全局模型，防止"用其他序列的未来" |

折的数目：通常 3\~10 折，起点间隔取预测步长 $H$ 或其整数倍，使各折验证期不重叠，见
[滚动起点回测](1314_ML_Tasks_TimeSeries_Eval_Backtesting.md)。

## 扩展窗口与 gap 的数学表示

第 $i$ 折的划分：

$$ \\text{Train}\_i={1,\\dots,t\_i-g},\\qquad
\\text{Valid}\_i={t\_i+1,\\dots,t\_i+H} $$

其中：

  - $t\_i$：第 $i$ 折的**预测起点**（cutoff），$t\_i=t\_0+(i-1)s$，$s$ 为折间步长；
  - $H$：预测步长（验证窗口宽度）；
  - $g\\ge0$：**gap**，训练末端与验证起点之间的隔离，至少应覆盖最大滞后特征/滚动窗口的长度，以免训练样本的特征窗口与验证目标重叠；
  - 总体评分取各折误差的均值（并给出标准差），误差指标见 [MAPE sMAPE
    MASE](1311_ML_Tasks_TimeSeries_Metrics_MAPEMASE.md)。

## 代码

``` python
import numpy as np
from sklearn.model_selection import TimeSeriesSplit

# 1) sklearn 的扩展窗口（可加 gap 与固定 test_size）
tscv = TimeSeriesSplit(n_splits=5, test_size=28, gap=14)
for tr, va in tscv.split(X):
    assert tr.max() < va.min()                    # 训练必须在验证之前
    model.fit(X[tr], y[tr])
    score = mae(y[va], model.predict(X[va]))

# 2) 自写滑动窗口（固定训练长度）
def rolling_splits(n, train_len, horizon, step, gap=0):
    start = 0
    while start + train_len + gap + horizon <= n:
        tr = np.arange(start, start + train_len)
        va = np.arange(start + train_len + gap, start + train_len + gap + horizon)
        yield tr, va
        start += step

# 3) 多序列：以时间 cutoff 切，而不是按序列切
cutoffs = pd.date_range("2024-01-01", "2024-12-01", freq="MS")
for c in cutoffs:
    train = df[df.ds <= c - pd.Timedelta(days=14)]
    valid = df[(df.ds > c) & (df.ds <= c + pd.Timedelta(days=28))]

# 4) 用 statsforecast / mlforecast 自带的交叉验证
# sf.cross_validation(df=Y_df, h=28, n_windows=5, step_size=28)
# fcst.cross_validation(df, n_windows=5, h=28, step_size=28)
```

## 在流程中容易漏掉的泄漏点

| 环节                 | 错误做法             | 正确做法                                                                                   |
| ------------------ | ---------------- | -------------------------------------------------------------------------------------- |
| 归一化/标准化            | 在全数据上 fit scaler | **只在训练折上 fit**，再 transform 验证，见 [数据变换与归一化](1228_ML_Tasks_TimeSeries_Data_Transform.md) |
| 缺失填补               | 用全序列插值           | 只用过去信息（前向填充），见 [缺失值与不规则采样](1224_ML_Tasks_TimeSeries_Data_Missing.md)                   |
| 异常值处理              | 用全局阈值            | 阈值取自训练期，见 [异常值与突变点处理](1225_ML_Tasks_TimeSeries_Data_Outliers.md)                       |
| 特征选择               | 在全数据上选特征         | 在训练折内选，见 [滞后 滚动 日历与傅里叶特征](1253_ML_Tasks_TimeSeries_ML_Features.md)                     |
| 目标编码               | 用全数据均值           | 滞后/扩展均值，只含过去                                                                           |
| 超参数调参              | 在测试集上调参          | 测试集只用一次；调参用验证折（或嵌套 CV）                                                                 |
| 早停（early stopping） | 以测试集作为早停依据       | 用独立的验证集                                                                                |
| 分解（STL）            | 对全序列分解           | 滚动分解，或仅用训练期，见 [STL 季节分解](1230_ML_Tasks_TimeSeries_Data_STL.md)                         |
| 外生变量               | 使用预测时未知的"实际值"    | 只用预测时点可得的预报或计划值                                                                        |
| 超长标签               | 多日收益标签与验证期重叠     | Purged + Embargo                                                                       |

## 评估与报告

1.  **报告各折的均值 ± 标准差**，而不是一个数；
2.  按预测步长 $h$ 分别报告（误差随 $h$ 增大），见
    [滚动起点回测](1314_ML_Tasks_TimeSeries_Eval_Backtesting.md)；
3.  与朴素/季节朴素基线对比，必须赢过，见 [朴素 季节朴素
    漂移基线](1233_ML_Tasks_TimeSeries_Classical_Baselines.md)；
4.  多个模型比较时用统计检验，见 [基线对比与显著性检验
    Diebold-Mariano](1315_ML_Tasks_TimeSeries_Eval_SignificanceTest.md)；
5.  最终模型在**完整训练 + 验证**上重训后，在**从未碰过的末段测试集**上评估一次；
6.  **生产监控**：线上实际效果与离线 CV 一致吗？不一致往往指向泄漏或漂移，见
    [预测监控与回溯评估](1330_ML_Tasks_TimeSeries_Engineering_Monitoring.md)。

## 常见误区

  - "用 `shuffle=True` 的 `train_test_split` 也行"——不行；
  - "验证集比训练集小一点，随便切"——要保证验证期覆盖足够多个**季节周期与事件**；
  - "CV 分数很高所以模型很好"——先排除泄漏，再看是否优于基线；
  - "每次调参都看一下测试集"——测试集被反复使用就成了验证集；
  - 忽视 **gap**：滞后窗口越长，所需隔离越大。

## Reference

  - [Bergmeir & Benítez, On the use of cross-validation for time series
    predictor evaluation (Information
    Sciences, 2012)](https://doi.org/10.1016/j.ins.2011.12.028)
  - [Cerqueira, Torgo, Mozetič, Evaluating time series forecasting
    models: an empirical study on performance estimation methods
    (Machine
    Learning, 2020)](https://doi.org/10.1007/s10994-020-05910-7)
  - [scikit-learn
    TimeSeriesSplit](https://scikit-learn.org/stable/modules/generated/sklearn.model_selection.TimeSeriesSplit.html)
  - [Forecasting: Principles and Practice - Time series
    cross-validation](https://otexts.com/fpp3/tscv.html)
