-----

| Title     | ML Tasks TimeSeries Metrics QuantileCoverage           |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-03T04:14:34Z`                                 |
| Updated @ | `2026-12-04T03:52:18Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1312) |

-----

# 分位数损失 覆盖率 与 CRPS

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

当预测以**分位数或区间**的形式给出时，评估要回答三个问题：**每个分位数是否准确（分位数损失）**、**区间是否可靠（覆盖率/校准）**、**整体分布质量如何（CRPS）**。本文把三类指标放在一起，给出它们的定义、关系与使用方式。更深入的概率评分规则见
[概率预测评估 CRPS](1293_ML_Tasks_TimeSeries_Generative_CRPS.md)，输出头设计见
[分位数损失与概率输出头](1268_ML_Tasks_TimeSeries_Deep_ProbabilisticHead.md)。

## 分位数损失（Pinball Loss）

对分位水平 $\\tau\\in(0,1)$ 的预测 $\\hat q\_\\tau$：

$$ \\rho\_\\tau(y,\\hat q)=\\begin{cases}\\tau,(y-\\hat q),\&y\\ge\\hat
q\\(1-\\tau),(\\hat q-y),\&y\<\\hat q\\end{cases} $$

其中：

  - $y$：真实值；$\\hat q$：预测的 $\\tau$ 分位数；
  - $y\\ge\\hat q$（低估）时惩罚系数为 $\\tau$；$y\<\\hat q$（高估）时惩罚系数为 $1-\\tau$；
  - $\\tau$ 大 → 更不愿低估 → 预测偏高；$\\tau=0.5$ 时是 $\\tfrac12\\lvert e\\rvert$；
  - **适当评分规则**：期望损失在 $\\hat q$ 等于真实 $\\tau$ 分位数时最小。

多分位的**加权分位数损失（WQL）**：

$$
\\text{WQL}=\\frac{2\\sum\_{\\tau}\\sum\_{t}\\rho\_\\tau\\bigl(y\_t,\\hat
q\_{\\tau,t}\\bigr)}{\\lvert\\mathcal T\\rvert\\sum\_{t}\\lvert
y\_t\\rvert} $$

其中 $\\mathcal T$ 为分位集合（如 0.1,…,0.9）；除以真值绝对值之和使其**无量纲**，可跨序列比较；它是 CRPS
的离散近似，GluonTS、AutoGluon 常用 `mean_wQuantileLoss`。

## 覆盖率与校准

预测区间 $\[\\hat q\_{\\alpha/2},\\hat q\_{1-\\alpha/2}\]$（名义覆盖
$1-\\alpha$）：

$$ \\text{Coverage}=\\frac1n\\sum\_{t}\\mathbb 1\\bigl\[\\hat
q\_{\\alpha/2,t}\\le y\_t\\le\\hat q\_{1-\\alpha/2,t}\\bigr\],\\qquad
\\text{平均宽度}=\\frac1n\\sum\_t\\bigl(\\hat q\_{1-\\alpha/2,t}-\\hat
q\_{\\alpha/2,t}\\bigr) $$

其中：

  - Coverage（也称 PICP）：真值落入区间的比例，**应接近名义值**（如 80%）；
  - 平均宽度（锐度）：覆盖达标的前提下越窄越好；
  - **只看覆盖率会被"无限宽的区间"欺骗**，必须同时看宽度或综合得分。

诊断方法：

| 诊断                         | 做法                                               | 解读                                                                         |
| -------------------------- | ------------------------------------------------ | -------------------------------------------------------------------------- |
| **覆盖率表**                   | 对多个名义水平（50/80/90/95%）计算实际覆盖                      | 实际 \< 名义：过度自信（区间太窄）；\> 名义：过于保守                                             |
| **可靠性图（calibration plot）** | 横轴名义分位 $\\tau$，纵轴 $\\hat P(y\\le\\hat q\_\\tau)$ | 对角线=完美校准                                                                   |
| **PIT 直方图**                | 计算 $F(y\_t)$ 的分布，应均匀                             | U 形：过窄；倒 U：过宽；偏斜：有偏                                                        |
| **按步长/时段分组**               | 覆盖率随 horizon、季节、工况的变化                            | 条件覆盖是否达标                                                                   |
| **分位数交叉率**                 | $\\hat q\_{0.9}\<\\hat q\_{0.5}$ 的比例             | 应为 0，见 [分位数回归与 NGBoost](1258_ML_Tasks_TimeSeries_ML_QuantileRegression.md) |

## 区间得分（Winkler / Interval Score）

单个 $(1-\\alpha)$ 区间 $\[l,u\]$ 的得分：

$$
\\text{IS}*\\alpha=(u-l)+\\frac{2}{\\alpha},(l-y)*{+}+\\frac{2}{\\alpha},(y-u)\_{+}
$$

其中 $(x)\_{+}=\\max(x,0)$；第一项是区间宽度，后两项在真值落在区间外时按 $2/\\alpha$
倍惩罚。**越小越好**，同时奖励窄区间并惩罚未覆盖，是对区间预测的适当评分规则。M4
概率预测使用其缩放形式 **MSIS**（除以朴素预测的平均绝对误差）。

## CRPS

对完整预测分布 $F$：

$$
\\text{CRPS}(F,y)=2\\int\_0^1\\rho\_\\tau\\bigl(y,F^{-1}(\\tau)\\bigr),\\mathrm
d\\tau $$

即**对全部分位水平的 pinball 损失积分**；退化为点预测时等于绝对误差。常用有限分位数近似或用样本估计，见 [概率预测评估
CRPS](1293_ML_Tasks_TimeSeries_Generative_CRPS.md)。

## 指标对照

| 指标                     | 评估内容        | 阈值/分位依赖    | 适当评分规则     | 备注               |
| ---------------------- | ----------- | ---------- | ---------- | ---------------- |
| **Pinball（单分位）**       | 某个分位数的准确性   | 单一 $\\tau$ | 是          | 业务关心特定分位（如 P90）  |
| **WQL**                | 多个分位平均      | 分位集合       | 是（近似 CRPS） | 无量纲，跨序列          |
| **CRPS**               | 整个分布        | 无          | 是          | 点预测时=MAE，可与点预测比较 |
| **覆盖率 PICP**           | 校准          | 名义水平       | 否          | 必须配合宽度           |
| **平均宽度 MPIW**          | 锐度          | 名义水平       | 否          | 与覆盖率成对           |
| **Interval / Winkler** | 区间校准+锐度     | 名义水平       | 是          | 单区间              |
| **MSIS**               | 缩放的 Winkler | 名义水平       | 是          | M4               |
| **对数得分 NLL**           | 分布密度        | 无          | 是          | 对尾部极敏感           |
| **PIT / 可靠性图**         | 校准诊断        | 全部分位       | —          | 图形诊断             |

``` mermaid
flowchart TD
    A["概率预测评估"] --> B["校准 覆盖率 PIT 可靠性图"]
    A --> C["锐度 区间宽度"]
    A --> D["综合 WQL CRPS Winkler"]
    B --> E["不达标 则 共形校准 或 微调"]
    C --> E
    D --> F["模型选择 与 显著性检验"]
```

图中：校准与锐度分别诊断，综合得分用于排序模型。结论：**先保证校准，再比较锐度；综合得分用于最终排名。**

## 代码

``` python
import numpy as np

def pinball(y, q, tau):
    d = y - q
    return np.maximum(tau * d, (tau - 1) * d)

def wql(y, qpred, taus):
    """y: (N,), qpred: (N, K)"""
    tot = sum(pinball(y, qpred[:, k], t).sum() for k, t in enumerate(taus))
    return 2 * tot / (len(taus) * np.abs(y).sum())

def coverage_width(y, lo, hi):
    return np.mean((y >= lo) & (y <= hi)), np.mean(hi - lo)

def interval_score(y, lo, hi, alpha):
    return np.mean((hi - lo) + 2 / alpha * np.maximum(lo - y, 0) + 2 / alpha * np.maximum(y - hi, 0))

# 校准表：对 tau in 0.1..0.9，计算 mean(y <= q_tau)
taus = np.arange(1, 10) / 10
cal = [(t, np.mean(y <= qpred[:, k])) for k, t in enumerate(taus)]
```

## 实务建议

1.  报告 **WQL（或 CRPS）+ 覆盖率 + 平均宽度**；
2.  按**预测步长**与**关键时段**分别看覆盖率，见 [滚动起点回测 expanding
    rolling](1314_ML_Tasks_TimeSeries_Eval_Backtesting.md)；
3.  覆盖率不达标时，用共形预测校准，见
    [共形预测与预测区间校准](1251_ML_Tasks_TimeSeries_Classical_Conformal.md)；
4.  业务看某个分位（如库存取 P90），直接评估对应分位的 pinball；
5.  比较多个概率模型用 DM 检验，见 [基线对比与显著性检验
    Diebold-Mariano](1315_ML_Tasks_TimeSeries_Eval_SignificanceTest.md)；
6.  多层级预测需检查概率一致性，见
    [分层预测的一致性指标](1313_ML_Tasks_TimeSeries_Metrics_Hierarchical.md)。

## Reference

  - [Gneiting & Raftery, Strictly Proper Scoring Rules, Prediction, and
    Estimation (JASA, 2007)](https://doi.org/10.1198/016214506000001437)
  - [Koenker & Machado, Goodness of Fit and Related Inference Processes
    for Quantile Regression
    (JASA, 1999)](https://doi.org/10.1080/01621459.1999.10473882)
  - [Winkler, A decision-theoretic approach to interval estimation
    (JASA, 1972)](https://doi.org/10.1080/01621459.1972.10481224)
  - [Forecasting: Principles and Practice - Evaluating distributional
    forecast accuracy](https://otexts.com/fpp3/distaccuracy.html)
