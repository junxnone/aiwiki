-----

| Title     | ML Tasks TimeSeries ML Extrapolation                   |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-03T03:40:11Z`                                 |
| Updated @ | `2026-12-03T03:40:11Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1256) |

-----

# 树模型为何不会外推

用 GBDT /
随机森林预测一条**有上升趋势**的序列，常见现象：预测值停在训练集的最大水平，**像被一道天花板压住**，而真实值继续上涨。这不是调参问题，而是**树模型的结构性局限**：它只会输出训练样本中见过的取值的平均，**不能外推（extrapolate）**。理解这一点是用
GBDT 做时序预测的前提。GBDT 概述见 [GBDT 预测](0658_ML_Tasks_TimeSeries_ML_GBDT.md)。

## 原因

回归树把特征空间切成若干个矩形区域，在每个叶子输出该区域训练样本目标的**均值**：

$$ \\hat f(\\mathbf x)=\\sum\_{j=1}^{J}c\_j,\\mathbb 1\[\\mathbf x\\in
R\_j\],\\qquad c\_j=\\frac{1}{\\lvert R\_j\\rvert}\\sum\_{i\\in
R\_j}y\_i $$

其中：

  - $R\_j$：第 $j$ 个叶子对应的区域（由一系列阈值划分得到）；
  - $c\_j$：叶子的输出，**等于该区域训练样本目标的均值**；
  - 因此预测值始终落在**训练集目标的取值范围内**（对随机森林）；GBDT 是多棵树的累加，输出范围也受训练信号限制。

当测试时的输入**超出训练见过的范围**（如时间索引更大、水平更高），样本只会落入**边缘叶子**，输出仍是该叶子的历史均值——**水平被"截断"**。

``` mermaid
flowchart LR
    A["训练期 数值上升 到 100"] --> B["树的叶子最大输出 约 100"]
    C["测试期 真实值 120 150"] --> D["样本落入最右叶子"]
    B --> D
    D --> E["预测被限制在 约 100"]
```

图中：测试期数值超出训练范围，仍落入训练期最边缘的叶子。结论：预测被压在训练期最大水平附近，**趋势序列系统性低估**。

## 受影响的场景

| 场景            | 现象                     |
| ------------- | ---------------------- |
| 趋势上升/下降序列     | 预测水平被压平，偏差随 $h$ 增大     |
| 水平漂移（新台阶）     | 无法适应新的量级               |
| 以时间索引为特征      | 树对 $t$ 只是分段常数，超出训练期无意义 |
| 增长型业务（销量、用户数） | 长期低估                   |
| 多序列量级差异大      | 新的大序列被压低               |

## 解决方法

| 方法          | 做法                                                  | 说明                                                                                                                                 |
| ----------- | --------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| **去趋势/差分**  | 先去除趋势或做一阶差分，预测**变化量**                               | 最常用；预测后再还原，见 [平稳性与差分](1212_ML_Tasks_TimeSeries_Math_Stationarity.md)、[差分与对数变换 Box-Cox](1228_ML_Tasks_TimeSeries_Data_Transform.md) |
| **相对化目标**   | 预测"与基准的比值"（如相对于最近均值或去年同期）                           | 把水平变为相对量，保证量级无关                                                                                                                    |
| **归一化每条序列** | 每条序列除以自身窗口均值，再预测                                    | 全局模型常用，见 [归一化 RevIN](1229_ML_Tasks_TimeSeries_Data_RevIN.md)                                                                       |
| **线性树**     | 叶子用**线性模型**而非常数（LightGBM `linear_tree=True`、Cubist） | 叶内线性外推，缓解但不彻底                                                                                                                      |
| **混合模型**    | 线性/ETS/Prophet 拟合趋势 + 树拟合**残差**                     | 趋势由可外推模型负责                                                                                                                         |
| 加入外推友好特征    | 滚动均值、近期斜率等**相对特征**，不用原始 $t$                         | 避免依赖绝对索引                                                                                                                           |
| 使用可外推模型     | 线性回归、ARIMA、神经网络（有限外推）等                              | 见 [岭回归与 SVR](1259_ML_Tasks_TimeSeries_ML_RidgeSVR.md)                                                                              |
| 截断校正        | 对预测加乘性/加性趋势校正因子                                     | 临时手段                                                                                                                               |

## 示例

``` python
import numpy as np, lightgbm as lgb

t = np.arange(300)
y = 0.5 * t + 10 * np.sin(2 * np.pi * t / 30) + np.random.randn(300)
Xtr, ytr = t[:200, None], y[:200]
Xte = t[200:, None]

# 1) 直接用 t 作为特征：测试期被压平
m1 = lgb.LGBMRegressor(n_estimators=300).fit(Xtr, ytr)
p1 = m1.predict(Xte)                       # 约等于训练期末水平

# 2) 去趋势：先拟合线性趋势，树只学残差
coef = np.polyfit(Xtr[:, 0], ytr, 1)
res = ytr - np.polyval(coef, Xtr[:, 0])
phase = lambda x: np.c_[np.sin(2 * np.pi * x / 30), np.cos(2 * np.pi * x / 30)]
m2 = lgb.LGBMRegressor(n_estimators=300).fit(phase(Xtr[:, 0]), res)
p2 = np.polyval(coef, Xte[:, 0]) + m2.predict(phase(Xte[:, 0]))      # 趋势由线性外推

# 3) 线性树
m3 = lgb.LGBMRegressor(n_estimators=300, linear_tree=True).fit(Xtr, ytr)
```

三种做法：第 1 种预测水平被压在训练期最大值附近；第 2 种把趋势交给可外推的线性项，树只学季节残差，通常最稳；第 3
种在叶内做线性拟合，部分外推。

## 诊断

1.  **画预测 vs 实际**：预测是否水平线/台阶状、被压在训练期最大值；
2.  检查**偏差**（ME）是否随 $h$ 系统性增大；
3.  对比 [朴素 季节朴素
    漂移基线](1233_ML_Tasks_TimeSeries_Classical_Baselines.md)：漂移法能外推趋势，若
    GBDT 反而不如漂移，多半是外推问题；
4.  检查测试期特征取值是否**超出训练范围**（分布外）。

## 实务建议

1.  对有趋势的序列，**默认先差分/去趋势/相对化**，再交给树模型；
2.  避免把绝对时间索引、累计值直接作为特征；
3.  全局模型要对每条序列单独归一化，见
    [全局模型与局部模型](1255_ML_Tasks_TimeSeries_ML_GlobalLocal.md)；
4.  多步预测用差分目标时，递归策略要累加还原，见
    [滑窗与多步预测策略](1252_ML_Tasks_TimeSeries_ML_Multistep.md)；
5.  训练数据尽量覆盖未来可能出现的水平范围（必要时用更长历史）；
6.  深度模型（MLP、Transformer）也有外推局限，关键是输入的归一化与目标定义，见
    [深度学习预测方法](0606_ML_Tasks_TimeSeries_Deep.md)。

## Reference

  - [Hyndman, Forecasting: Principles and Practice -
    基线与趋势](https://otexts.com/fpp3/)
  - [LightGBM - linear\_tree
    参数说明](https://lightgbm.readthedocs.io/en/latest/Parameters.html)
  - [Ke et al., LightGBM: A Highly Efficient Gradient Boosting Decision
    Tree
    (NeurIPS 2017)](https://papers.nips.cc/paper/6907-lightgbm-a-highly-efficient-gradient-boosting-decision-tree)
