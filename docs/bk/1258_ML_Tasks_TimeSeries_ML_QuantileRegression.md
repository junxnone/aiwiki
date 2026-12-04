-----

| Title     | ML Tasks TimeSeries ML QuantileRegression              |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-03T03:40:22Z`                                 |
| Updated @ | `2026-12-04T03:51:54Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1258) |

-----

# 分位数回归与 NGBoost

> **概率预测系列**：[点预测与概率预测的区别](1196_ML_Tasks_TimeSeries_Intro_ProbForecast.md)（概念）→
> [分位数回归与
> NGBoost](1258_ML_Tasks_TimeSeries_ML_QuantileRegression.md)（GBDT）→
> [分位数损失与概率输出头](1268_ML_Tasks_TimeSeries_Deep_ProbabilisticHead.md)（深度模型）→
> [上下文长度与概率输出](1297_ML_Tasks_TimeSeries_Foundation_ContextProbOutput.md)（基础模型）→
> [分位数损失 覆盖率 与
> CRPS](1312_ML_Tasks_TimeSeries_Metrics_QuantileCoverage.md)（实用指标）→
> [概率预测评估
> CRPS](1293_ML_Tasks_TimeSeries_Generative_CRPS.md)（评分规则）→
> [共形预测与预测区间校准](1251_ML_Tasks_TimeSeries_Classical_Conformal.md)（校准）。

点预测只给一个数，决策却常常需要**不确定性**：库存要备到"95%
概率不缺货"的水平，电网要知道负荷的上限。**分位数回归**直接预测目标的条件分位数；**NGBoost**
则用梯度提升预测**整个条件分布的参数**。它们是把 GBDT 从点预测扩展到**概率预测**的两条主要路线。概念见
[点预测与概率预测的区别](1196_ML_Tasks_TimeSeries_Intro_ProbForecast.md)，评估见
[分位数损失 覆盖率 与
CRPS](1312_ML_Tasks_TimeSeries_Metrics_QuantileCoverage.md)。

## 分位数回归

对分位水平 $\\tau\\in(0,1)$，模型预测使得 $P(y\\le\\hat q\_\\tau)=\\tau$ 的 $\\hat
q\_\\tau$。训练目标是**分位数损失（pinball loss）**：

$$ \\rho\_\\tau(u)=u\\bigl(\\tau-\\mathbb 1\[u\<0\]\\bigr),\\qquad
L\_\\tau=\\frac1N\\sum\_{i}\\rho\_\\tau\\bigl(y\_i-\\hat
q\_\\tau(\\mathbf x\_i)\\bigr) $$

其中：

  - $u=y-\\hat q\_\\tau$：残差；
  - $\\tau$：目标分位水平（如 0.1、0.5、0.9）；
  - 当 $u\>0$（低估）时惩罚权重为 $\\tau$，$u\<0$（高估）时权重为 $1-\\tau$：$\\tau$
    大则**更不愿低估**，模型就会偏向预测更高的值；
  - $\\tau=0.5$ 时即绝对误差，预测的是**中位数**。

对 $\\tau=0.1,0.9$ 两个模型得到 80% 预测区间。

``` mermaid
flowchart LR
    X["特征 X"] --> Q1["模型 tau 0.1"]
    X --> Q5["模型 tau 0.5"]
    X --> Q9["模型 tau 0.9"]
    Q1 --> I["预测区间 与 分布近似"]
    Q5 --> I
    Q9 --> I
```

图中：同一组特征，对不同 $\\tau$
分别训练模型，组合得到区间。结论：分位数回归**不需要假设分布形状**，但各分位数模型独立，可能出现**分位数交叉**。

## GBDT 的分位数回归

LightGBM / XGBoost / CatBoost 均支持 `quantile` 目标（`alpha=τ`）。注意事项：

| 问题        | 说明                                           | 处理                                                                                     |
| --------- | -------------------------------------------- | -------------------------------------------------------------------------------------- |
| **分位数交叉** | 独立训练可能出现 $\\hat q\_{0.9}\<\\hat q\_{0.5}$    | 事后排序（rearrangement）、单调约束、联合训练                                                          |
| 覆盖不足      | 小样本、过拟合下界/上界覆盖率不到目标                          | 用共形预测校准，见 [共形预测与预测区间校准](1251_ML_Tasks_TimeSeries_Classical_Conformal.md)               |
| 梯度恒定      | pinball 损失的二阶导为零，XGBoost/LightGBM 用特殊处理，收敛较慢 | 增加树数，或使用 CatBoost 的 Quantile                                                           |
| 多个分位数     | 要训练多个模型                                      | 并行训练；或使用 `MultiQuantile`（CatBoost）                                                     |
| 极端分位数     | $\\tau$ 近 0/1 时样本稀少，估计不稳                     | 用参数化分布（NGBoost）或极值方法，见 [阈值选择 POT 与动态阈值](1307_ML_Tasks_TimeSeries_Anomaly_Threshold.md) |

线性分位数回归（`statsmodels.QuantReg`）、分位数随机森林（Meinshausen）也是常见选择。

## NGBoost：预测完整分布

**NGBoost**（Natural Gradient Boosting，Duan et al.,
2020）让每个样本预测**分布参数**（如正态的
$\\mu,\\sigma$），用**自然梯度**做提升，目标是**对数似然/CRPS 等适当评分规则**：

$$ \\hat\\theta(\\mathbf x)=\\bigl(\\mu(\\mathbf x),\\
\\log\\sigma(\\mathbf x)\\bigr),\\qquad \\min\\
\\sum\_{i}S\\bigl(\\hat\\theta(\\mathbf x\_i),,y\_i\\bigr) $$

其中：

  - $\\hat\\theta$：条件分布的参数向量（正态：均值与对数标准差；也支持 Laplace、LogNormal、泊松等）；
  - $S$：**适当评分规则**，如负对数似然（MLE）或 CRPS，见 [概率预测评估
    CRPS](1293_ML_Tasks_TimeSeries_Generative_CRPS.md)；
  - 每轮用**自然梯度**（梯度乘以 Fisher 信息矩阵逆）更新，使参数的更新量在分布空间里更"公平"，训练更稳定；
  - 基学习器是浅树，各参数各一棵树。

## 方法比较

| 方法                               | 输出     | 优点                      | 缺点                                                                       |
| -------------------------------- | ------ | ----------------------- | ------------------------------------------------------------------------ |
| 点预测 + 高斯残差                       | 同方差高斯  | 最简单                     | 异方差失效                                                                    |
| **分位数回归**                        | 若干分位数  | 无分布假设，灵活                | 多模型、交叉、需校准                                                               |
| **NGBoost**                      | 参数化分布  | 一个模型出完整分布；有似然；不确定性随输入变化 | 需选择分布族；训练较慢；大数据不如 LightGBM 快                                             |
| 分布式 GBDT（LightGBMLSS/XGBoostLSS） | 多种分布参数 | 更快，支持更多分布               | 同样需选分布                                                                   |
| 深度概率模型（DeepAR、TFT）               | 分布或分位数 | 序列建模能力                  | 训练更重，见 [分位数损失与概率输出头](1268_ML_Tasks_TimeSeries_Deep_ProbabilisticHead.md) |
| 共形校准                             | 区间     | 有限样本覆盖保证                | 区间宽度常恒定，需改进为自适应                                                          |

## 代码

``` python
import numpy as np, lightgbm as lgb

# 分位数回归：三个分位水平
qs = [0.1, 0.5, 0.9]
models = {q: lgb.LGBMRegressor(objective="quantile", alpha=q, n_estimators=500, learning_rate=0.05).fit(Xtr, ytr) for q in qs}
pred = np.column_stack([models[q].predict(Xte) for q in qs])
pred.sort(axis=1)                                  # 消除分位数交叉

# 评估：覆盖率与 pinball loss
cover = np.mean((yte >= pred[:, 0]) & (yte <= pred[:, 2]))
def pinball(y, q, tau):
    d = y - q
    return np.mean(np.maximum(tau * d, (tau - 1) * d))

# NGBoost
from ngboost import NGBRegressor
from ngboost.distns import Normal
ngb = NGBRegressor(Dist=Normal, n_estimators=500, learning_rate=0.03).fit(Xtr, ytr)
dist = ngb.pred_dist(Xte)
mu, sigma = dist.params["loc"], dist.params["scale"]
lo, hi = dist.ppf(0.1), dist.ppf(0.9)
```

## 评估与使用

1.  **覆盖率**：名义 80% 区间的实际覆盖应接近 80%，按 horizon 与时段分组；
2.  **锐度**：覆盖达标前提下区间越窄越好；
3.  **分位数损失与 CRPS**：综合评价，见 [分位数损失 覆盖率 与
    CRPS](1312_ML_Tasks_TimeSeries_Metrics_QuantileCoverage.md)；
4.  时序验证防泄漏，见 [时序交叉验证与泄漏](1254_ML_Tasks_TimeSeries_ML_TimeSeriesCV.md)；
5.  数据量大且需要多个分位数时，LightGBM 分位数 + 共形校准是性价比高的组合；
6.  间歇需求用 Tweedie 或零膨胀分布，见 [间歇需求 Croston 与
    TSB](1248_ML_Tasks_TimeSeries_Classical_Croston.md)；
7.  概率预测的组合用**分位数平均**，见
    [预测组合](1250_ML_Tasks_TimeSeries_Classical_Combination.md)。

## Reference

  - [Koenker & Bassett, Regression Quantiles
    (Econometrica, 1978)](https://doi.org/10.2307/1913643)
  - [Duan et al., NGBoost: Natural Gradient Boosting for Probabilistic
    Prediction (ICML 2020,
    arXiv 1910.03225)](https://arxiv.org/abs/1910.03225)
  - [Meinshausen, Quantile Regression Forests
    (JMLR, 2006)](https://jmlr.org/papers/v7/meinshausen06a.html)
  - [LightGBMLSS](https://github.com/StatMixedML/LightGBMLSS)
