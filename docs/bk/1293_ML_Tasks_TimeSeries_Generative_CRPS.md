-----

| Title     | ML Tasks TimeSeries Generative CRPS                    |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-03T04:00:31Z`                                 |
| Updated @ | `2026-12-03T04:00:31Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1293) |

-----

# 概率预测评估 CRPS

概率预测给出的是**一个分布**而不是一个数，评估它要同时考虑两点：**校准（calibration）**——预测的"90% 区间"是否真的在
90%
的情况下包含真值；**锐度（sharpness）**——在校准的前提下，分布应尽量**窄**（提供有信息的预测）。**适当评分规则（proper
scoring rule）**——当预测分布等于真实分布时得分最优——是这类评估的数学基础，**CRPS**（Continuous Ranked
Probability Score）是其中最常用的一个。点预测概念见
[点预测与概率预测的区别](1196_ML_Tasks_TimeSeries_Intro_ProbForecast.md)，更多指标见
[分位数损失 覆盖率 与
CRPS](1312_ML_Tasks_TimeSeries_Metrics_QuantileCoverage.md)。

## CRPS 的定义

设预测的累积分布函数为 $F$，真实观测为 $y$：

$$ \\text{CRPS}(F,y)=\\int\_{-\\infty}^{\\infty}\\bigl(F(x)-\\mathbb
1\[x\\ge y\]\\bigr)^2,\\mathrm dx $$

其中：

  - $F(x)$：预测分布在 $x$ 处的 CDF；
  - $\\mathbb 1\[x\\ge y\]$：真值对应的"阶跃函数"（完美确定性预测的 CDF）；
  - CRPS 度量预测 CDF 与阶跃 CDF 之间的**面积差**，**单位与 $y$ 相同**，越小越好；
  - 当 $F$ 退化为点预测（阶跃函数在 $\\hat y$）时，CRPS 退化为 **绝对误差** $\\lvert\\hat
    y-y\\rvert$，因此 **CRPS 是 MAE 对概率预测的推广**，可与点预测公平比较。

等价形式（基于样本期望）：

$$ \\text{CRPS}(F,y)=\\mathbb E\\lvert X-y\\rvert-\\tfrac12,\\mathbb
E\\lvert X-X'\\rvert,\\qquad X,X'\\overset{\\text{iid}}{\\sim}F $$

其中第一项是预测样本到真值的平均距离（**准确性**），第二项是预测样本之间的平均距离的一半（**多样性/展宽**，惩罚过窄且偏离的预测的同时奖励"合理的离散度"）。用样本
$x\_1,\\dots,x\_M$ 估计：

$$ \\widehat{\\text{CRPS}}=\\frac1M\\sum\_{i}\\lvert
x\_i-y\\rvert-\\frac1{2M^2}\\sum\_{i,j}\\lvert x\_i-x\_j\\rvert $$

其中 $M$ 为样本数；这是用蒙特卡洛样本（如扩散模型、DeepAR 采样路径）计算 CRPS 的标准方法。

## 与分位数损失的关系

CRPS 可以表示为**所有分位水平的 pinball 损失之积分**：

$$
\\text{CRPS}(F,y)=2\\int\_{0}^{1}\\rho\_\\tau\\bigl(y-F^{-1}(\\tau)\\bigr),\\mathrm
d\\tau,\\qquad \\rho\_\\tau(u)=\\max(\\tau u,(\\tau-1)u) $$

其中 $F^{-1}(\\tau)$ 为 $\\tau$ 分位数。实际中常用有限个分位数（如 0.1, 0.2, …,
0.9）的\*\*加权分位数损失（WQL）\*\*近似 CRPS，见
[分位数损失与概率输出头](1268_ML_Tasks_TimeSeries_Deep_ProbabilisticHead.md)。

| 指标                           | 定义                                                    | 说明                                                                       |
| ---------------------------- | ----------------------------------------------------- | ------------------------------------------------------------------------ |
| **CRPS**                     | 完整分布                                                  | 适当评分规则，单位与 $y$ 同                                                         |
| **WQL / wQuantileLoss**      | 若干分位的 pinball 损失，除以真值绝对值之和                            | CRPS 的离散近似，**无量纲**，便于跨序列汇总                                               |
| **sCRPS**                    | CRPS / 真值尺度                                           | 尺度化                                                                      |
| **MSIS**                     | 区间评分：宽度 + 未覆盖惩罚，按朴素误差归一                               | M4 概率预测指标                                                                |
| **Winkler / Interval score** | $(u-l)+\\tfrac2\\alpha(l-y)*++\\tfrac2\\alpha(y-u)*+$ | 单个区间的得分                                                                  |
| **对数得分（NLL）**                | $-\\log p(y)$                                         | 适当，但对尾部极敏感，对分布误设很严苛                                                      |
| **覆盖率 / PICP**               | 落入区间的比例                                               | 校准，不看宽度，见 [共形预测与预测区间校准](1251_ML_Tasks_TimeSeries_Classical_Conformal.md) |
| **PIT 直方图**                  | $F(y)$ 的分布应近似均匀                                       | 诊断校准偏差（U 形=过窄，倒 U=过宽，偏斜=有偏）                                              |
| **能量得分 / Variogram score**   | 多元 CRPS 推广                                            | 评估联合分布，见下文                                                               |

``` mermaid
flowchart TD
    P["概率预测 分布 F"] --> C["校准 覆盖率 PIT"]
    P --> S["锐度 区间宽度"]
    P --> R["综合 CRPS WQL 对数得分 区间得分"]
    C --> D["诊断 偏高 偏低 过宽 过窄"]
    R --> M["模型比较 与 显著性检验"]
```

图中：先分别看校准与锐度做诊断，再用适当评分规则做综合比较。结论：**覆盖率不是唯一指标**——无限宽的区间也能 100%
覆盖，必须配合宽度或综合评分。

## 多变量与多步

| 场景  | 做法                                                                                                |
| --- | ------------------------------------------------------------------------------------------------- |
| 多步  | 对每个 horizon 计算 CRPS 再平均；或对整条路径用能量得分                                                               |
| 多变量 | **CRPS-sum**（先对变量求和再算 CRPS）、**能量得分**、**Variogram score**（对相关结构敏感）                                 |
| 多序列 | 用 WQL（归一化）或 sCRPS 汇总，避免大尺度序列主导，见 [MAE MSE RMSE 与尺度问题](1310_ML_Tasks_TimeSeries_Metrics_MAEMSE.md) |
| 层级  | 分别在各层评估并报告一致性，见 [分层预测的一致性指标](1313_ML_Tasks_TimeSeries_Metrics_Hierarchical.md)                    |

注意：CRPS-sum 只评估**边缘之和**，对变量间相关性的错误不敏感，可能高估多变量模型质量，需要配合能量得分。

## 代码

``` python
import numpy as np

def crps_samples(samples, y):
    """samples: (M,) 预测样本；y: 标量真值。"""
    t1 = np.mean(np.abs(samples - y))
    t2 = 0.5 * np.mean(np.abs(samples[:, None] - samples[None, :]))
    return t1 - t2

def pinball(y, q, tau):
    d = y - q
    return np.maximum(tau * d, (tau - 1) * d)

def wql(y, qpred, taus):
    """y: (N,)，qpred: (N, K) 各分位预测；WQL = 2 * Σ pinball / Σ |y|。"""
    loss = sum(pinball(y, qpred[:, k], t).sum() for k, t in enumerate(taus))
    return 2 * loss / (len(taus) * np.abs(y).sum())

def pit(samples, y):
    return np.mean(samples <= y)                 # 对所有测试点收集后画直方图

# 覆盖率与区间宽度
cover = np.mean((y >= lo) & (y <= hi)); width = np.mean(hi - lo)
# 现成实现：properscoring.crps_ensemble(y, samples)、gluonts.evaluation.Evaluator
```

## 实务建议

1.  报告 **CRPS（或 WQL）+ 覆盖率 + 区间宽度**三件套；
2.  用 PIT/可靠性图诊断校准问题，再决定是否需要共形校准，见
    [共形预测与预测区间校准](1251_ML_Tasks_TimeSeries_Classical_Conformal.md)；
3.  样本数 $M$ 要足够（≥ 100），固定随机种子，见
    [可复现实验与随机种子](1209_ML_Tasks_TimeSeries_Intro_Reproduction.md)；
4.  比较多个概率模型用 Diebold-Mariano 或类似检验，见 [基线对比与显著性检验
    Diebold-Mariano](1315_ML_Tasks_TimeSeries_Eval_SignificanceTest.md)；
5.  业务上更关心**特定分位**（如 P90 库存），用对应分位的 pinball；
6.  点预测模型加共形区间后，也用同样指标与概率模型对比，见 [分位数回归与
    NGBoost](1258_ML_Tasks_TimeSeries_ML_QuantileRegression.md)。

## Reference

  - [Gneiting & Raftery, Strictly Proper Scoring Rules, Prediction, and
    Estimation (JASA, 2007)](https://doi.org/10.1198/016214506000001437)
  - [Matheson & Winkler, Scoring Rules for Continuous Probability
    Distributions (Management
    Science, 1976)](https://doi.org/10.1287/mnsc.22.10.1087)
  - [Gneiting, Balabdaoui, Raftery, Probabilistic forecasts, calibration
    and sharpness (JRSS
    B, 2007)](https://doi.org/10.1111/j.1467-9868.2007.00587.x)
  - [Jordan, Krüger, Lerch, Evaluating Probabilistic Forecasts with
    scoringRules (2019)](https://doi.org/10.18637/jss.v090.i12)
