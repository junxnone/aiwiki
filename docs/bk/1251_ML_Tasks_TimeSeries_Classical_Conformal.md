-----

| Title     | ML Tasks TimeSeries Classical Conformal                |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-03T03:34:12Z`                                 |
| Updated @ | `2026-12-04T03:50:07Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1251) |

-----

# 共形预测与预测区间校准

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

预测区间的承诺是"**未来值有 $1-\\alpha$
的概率落在区间内**"。但很多模型给出的区间**并不可靠**：深度模型根本没有区间；ARIMA
的高斯区间在残差厚尾时失效；GBDT 的分位数回归常常**覆盖不足**。**共形预测**（conformal
prediction）是一种**模型无关、分布无关**的方法：给任意点预测器加上区间，并在**有限样本**下提供**覆盖率保证**（在数据可交换的假设下）。它是目前最实用的区间校准手段之一。区间概念见
[点预测与概率预测的区别](1196_ML_Tasks_TimeSeries_Intro_ProbForecast.md)。

> **延伸阅读**：针对时间序列的自适应共形推断（ACI）、EnbPI 与加权共形，见 [时序共形 ACI 与
> EnbPI](1339_ML_Tasks_TimeSeries_Classical_ConformalTimeSeries.md)。

## 核心思想：分裂共形（Split Conformal）

1.  把数据分为**训练集**与**校准集**（calibration set）；
2.  在训练集上训练任意模型 $\\hat f$；
3.  在校准集上计算**非一致性得分**（nonconformity score），常用绝对残差：$s\_i=\\lvert
    y\_i-\\hat f(x\_i)\\rvert$；
4.  取这些得分的 $\\lceil(1-\\alpha)(n+1)\\rceil/n$ 分位数 $\\hat q$；
5.  对新样本，预测区间为 $\[\\hat f(x)-\\hat q,\\ \\hat f(x)+\\hat q\]$。

公式：

$$ \\hat
q=\\text{Quantile}\_{\\lceil(1-\\alpha)(n+1)\\rceil/n}\\bigl(s\_1,\\dots,s\_n\\bigr),\\qquad
C(x)=\\bigl\[\\hat f(x)-\\hat q,\\ \\hat f(x)+\\hat q\\bigr\] $$

其中：

  - $n$：校准样本数；$s\_i$：第 $i$ 个校准样本的非一致性得分（模型"有多出乎意料"）；
  - $\\alpha$：目标错误率（如 0.1 对应 90% 覆盖）；
  - $\\hat q$：得分分布的修正分位数，**$(n+1)$ 的修正**保证有限样本覆盖；
  - 保证：若校准样本与新样本**可交换**，则 $P\\bigl(y\\in
    C(x)\\bigr)\\ge1-\\alpha$，**与模型好坏、数据分布无关**。

<!-- end list -->

``` mermaid
flowchart TD
    D["数据"] --> T["训练集 训练任意模型 f"]
    D --> C["校准集 计算残差得分 s"]
    C --> Q["取 1 减 alpha 的修正分位数 q"]
    T --> P["新样本 点预测 f of x"]
    Q --> I["区间 f of x 加减 q"]
    P --> I
```

图中：训练集训练模型，校准集给出得分分位数，新样本的区间就是点预测加减该分位数。结论：**模型与区间解耦**——换模型不需要换区间方法，只要重新校准。

## 时间序列的难点：可交换性

经典共形预测要求**可交换**，而时间序列**违反**这一假设（自相关、非平稳、分布漂移）。后果：校准集上的得分分布与未来不同，覆盖率保证失效。解决方法：

| 方法                                     | 思路                                                                         |
| -------------------------------------- | -------------------------------------------------------------------------- |
| **按时间切分校准**                            | 校准集取训练之后、测试之前的**最近**一段，贴近未来分布                                              |
| **加权共形**                               | 给近期得分更高权重（指数衰减），适应漂移                                                       |
| **自适应共形推断（ACI）**（Gibbs & Candès, 2021） | 在线调整 $\\alpha\_t$：若最近覆盖不足就把 $\\alpha$ 调小（区间变宽），反之调大；对任意分布漂移给出**长期平均覆盖率**保证 |
| **EnbPI**（Xu & Xie, 2021）              | 用集成（bootstrap）的 out-of-bag 残差作为得分，**无需单独校准集**，滑动更新                         |
| **按步长分组**                              | 每个预测 horizon $h$ 单独计算得分分位数（误差随 $h$ 增大）                                     |
| **共形分位数回归（CQR）**（Romano et al., 2019）  | 在分位数回归预测的区间上**校准**，得到**自适应宽度**（异方差）的区间                                     |
| 多变量/序列联合                               | 对多步路径的联合覆盖，用最大绝对得分                                                         |

自适应共形推断的更新规则：

$$
\\alpha\_{t+1}=\\alpha\_t+\\gamma\\bigl(\\alpha-\\text{err}\_t\\bigr),\\qquad
\\text{err}\_t=\\mathbb 1\\bigl\[y\_t\\notin C\_t(x\_t)\\bigr\] $$

其中：

  - $\\alpha$：目标错误率；$\\alpha\_t$：第 $t$ 步实际使用的错误率；
  - $\\text{err}\_t$：当前区间是否未覆盖真值（1 表示未覆盖）；
  - $\\gamma\>0$：步长；若连续未覆盖，$\\text{err}*t=1\>\\alpha$ → $\\alpha*{t+1}$
    变小 → 区间变宽，反之变窄；
  - 保证：无论分布怎样变，**长期平均未覆盖率收敛到 $\\alpha$**。

## 代码

``` python
import numpy as np

# 分裂共形（残差绝对值），按 horizon 分别校准
def conformal_interval(model_preds_cal, y_cal, model_preds_new, alpha=0.1):
    """model_preds_cal: (n_cal, H) 校准期的预测; y_cal: (n_cal, H) 真值"""
    scores = np.abs(y_cal - model_preds_cal)                    # (n_cal, H)
    n = scores.shape[0]
    level = min(1.0, np.ceil((1 - alpha) * (n + 1)) / n)
    q = np.quantile(scores, level, axis=0, method="higher")     # 每个 horizon 一个 q
    return model_preds_new - q, model_preds_new + q

# 用 MAPIE / Nixtla 现成实现
# pip install mapie
from mapie.regression import MapieTimeSeriesRegressor
from mapie.subsample import BlockBootstrap
cv = BlockBootstrap(n_resamplings=20, length=48, overlapping=True, random_state=0)
mapie = MapieTimeSeriesRegressor(estimator=model, method="enbpi", cv=cv, agg_function="mean", n_jobs=-1)
mapie.fit(X_train, y_train)
y_pred, y_pis = mapie.predict(X_test, alpha=0.1, ensemble=True, optimize_beta=True)
# Nixtla：statsforecast / neuralforecast 的 ConformalIntervals
from statsforecast.utils import ConformalIntervals
from statsforecast.models import AutoETS
models = [AutoETS(season_length=12, prediction_intervals=ConformalIntervals(n_windows=3, h=12))]
```

## 评估区间

| 指标                           | 说明                                      |
| ---------------------------- | --------------------------------------- |
| **经验覆盖率**                    | 真值落入区间的比例，应接近目标（如 90%）；按 horizon、按时段分组看 |
| **平均区间宽度**                   | 在覆盖达标的前提下**越窄越好**（锐度）                   |
| 区间得分（Winkler/Interval score） | 宽度 + 未覆盖惩罚                              |
| **条件覆盖**                     | 区间在不同情形（高波动期、节假日）下是否都达标                 |
| 覆盖率随时间的变化                    | 检查漂移                                    |

关键：**边际覆盖**（平均覆盖）有保证，但**条件覆盖**（对每个具体输入）没有保证；区间宽度恒定（残差绝对值法）会在高波动期覆盖不足、低波动期过宽。改进：用**归一化得分**（残差除以局部尺度）、CQR
或让模型预测方差，见 [概率预测评估
CRPS](1293_ML_Tasks_TimeSeries_Generative_CRPS.md)、[分位数损失 覆盖率 与
CRPS](1312_ML_Tasks_TimeSeries_Metrics_QuantileCoverage.md)。

## 与其他方法比较

| 方法                | 假设                | 保证            | 备注                                                                    |
| ----------------- | ----------------- | ------------- | --------------------------------------------------------------------- |
| 高斯残差区间（ARIMA/ETS） | 残差正态、白噪声          | 无（依赖假设）       | 见 [残差诊断](1238_ML_Tasks_TimeSeries_Classical_Diagnostics.md)           |
| 分位数回归 / 分位数损失     | 无分布假设             | 无有限样本保证，常覆盖不足 | 见 [分位数回归与 NGBoost](1258_ML_Tasks_TimeSeries_ML_QuantileRegression.md) |
| 自助法（bootstrap）    | 残差可重抽样            | 近似            | 计算重                                                                   |
| 贝叶斯可信区间           | 先验与似然正确           | 依赖模型          |                                                                       |
| **共形预测**          | **可交换**（时序需自适应变体） | **有限样本覆盖**    | 模型无关，易加到任何预测器上                                                        |

## 使用建议

1.  **任何点预测模型**（含深度、基础模型）都可以加共形区间，见
    [上下文长度与概率输出](1297_ML_Tasks_TimeSeries_Foundation_ContextProbOutput.md)；
2.  校准集要**时间上靠近测试期**，且**不能与训练集重叠**；
3.  按预测 horizon 分别校准；
4.  漂移明显时用 **ACI / 加权共形 / EnbPI**；
5.  在线运行时持续用最新实际值更新得分库，见
    [预测监控与回溯评估](1330_ML_Tasks_TimeSeries_Engineering_Monitoring.md)；
6.  报告覆盖率与宽度，并在多个时段验证，见
    [滚动起点回测](1314_ML_Tasks_TimeSeries_Eval_Backtesting.md)；
7.  分层预测的区间要与协调结合，见
    [层级预测与协调](1249_ML_Tasks_TimeSeries_Classical_Hierarchical.md)。

## Reference

  - [Angelopoulos & Bates, A Gentle Introduction to Conformal Prediction
    and Distribution-Free Uncertainty Quantification
    (arXiv 2107.07511)](https://arxiv.org/abs/2107.07511)
  - [Gibbs & Candès, Adaptive Conformal Inference Under Distribution
    Shift (NeurIPS 2021,
    arXiv 2106.00170)](https://arxiv.org/abs/2106.00170)
  - [Xu & Xie, Conformal prediction interval for dynamic time-series
    (ICML 2021, arXiv 2010.09107)](https://arxiv.org/abs/2010.09107)
  - [Romano, Patterson, Candès, Conformalized Quantile Regression
    (NeurIPS 2019, arXiv 1905.03222)](https://arxiv.org/abs/1905.03222)
  - [MAPIE](https://mapie.readthedocs.io/)
