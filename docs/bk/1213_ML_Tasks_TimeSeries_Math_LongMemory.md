-----

| Title     | ML Tasks TimeSeries Math LongMemory                    |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-03T03:00:02Z`                                 |
| Updated @ | `2026-12-03T03:00:02Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1213) |

-----

# 长记忆与分数差分

多数 ARMA
类模型描述的是**短记忆**：自相关随滞后**指数衰减**，过去的冲击很快被遗忘。但许多真实序列（河流水位、网络流量、金融波动率、某些气象量）的自相关**衰减得非常慢**，呈**幂律**形式，这类行为称为**长记忆**（long
memory / long-range dependence）。**分数差分**（fractional
differencing）是刻画并处理它的标准工具，也是机器学习里"既要平稳、又要保留记忆"的一种特征构造方法。基础概念见
[自协方差与自相关函数](1211_ML_Tasks_TimeSeries_Math_ACF.md)。

## 短记忆与长记忆

|          | 短记忆（如 ARMA）                                | 长记忆                                       |
| -------- | ------------------------------------------ | ----------------------------------------- |
| 自相关衰减    | 指数：$\\rho\_k\\sim c,r^{k}$，$vert rvert\<1$ | 幂律：$\\rho\_k\\sim c,k^{2d-1}$，$0\<d\<0.5$ |
| 自相关之和    | 有限（可求和）                                    | **发散**（不可求和）                              |
| 谱密度在 0 频 | 有限                                         | **趋于无穷**（低频能量大）                           |
| 冲击影响     | 很快消失                                       | 缓慢衰减、长时间保留                                |
| 典型       | 一般经济指标的短期波动                                | 波动率、网络流量、河流径流                             |

表后说明：参数 $d$ 称为分数差分阶（记忆参数）；$d=0$ 对应短记忆，$0\<d\<0.5$ 对应平稳的长记忆，$d\\ge 0.5$
对应非平稳。幂律衰减比指数衰减慢得多，这是"长"的含义。

## 分数差分

整数差分把 $y\_t$ 变成 $(1-B)y\_t=y\_t-y\_{t-1}$，其中 $B$
是滞后算子（$By\_t=y\_{t-1}$）。**分数差分**把阶数推广到实数 $d$：

$$
(1-B)^d=\\sum\_{k=0}^{\\infty}\\binom{d}{k}(-B)^k=1-dB+\\frac{d(d-1)}{2\!}B^2-\\cdots
$$

权重递推形式（便于计算）：

$$ w\_0=1,\\qquad w\_k=-,w\_{k-1},\\frac{d-k+1}{k} $$

其中：

  - $B$：滞后算子；$d$：差分阶，可以是分数；
  - $w\_k$：第 $k$ 个滞后的权重，$(1-B)^d y\_t=\\sum\_{k\\ge 0}w\_k,y\_{t-k}$；
  - $d=1$ 时 $w\_0=1,w\_1=-1$，其余为 0，退化为普通一阶差分；
  - $0\<d\<1$ 时权重**缓慢衰减**，涉及很长的历史——这正是它保留长记忆的原因。

## ARFIMA 模型

**ARFIMA**$(p,d,q)$（分数积分 ARMA，Granger & Joyeux 1980、Hosking 1981）：

$$ \\phi(B),(1-B)^{d},(y\_t-\\mu)=\\theta(B),\\varepsilon\_t $$

其中：

  - $\\phi(B)$、$\\theta(B)$：AR 与 MA 多项式；
  - $d$：分数差分阶，可取实数；$d=0$ 是 ARMA，$d=1$ 是 ARIMA 的整数差分情形；
  - $\\varepsilon\_t$：白噪声，见
    [白噪声与随机游走](1210_ML_Tasks_TimeSeries_Math_WhiteNoiseRandomWalk.md)。

ARFIMA 用一个额外参数 $d$ 同时描述**短期动态**（$p,q$）和**长期依赖**（$d$）。它是
[ARIMA](0624_ML_Tasks_TimeSeries_Classical_ARIMA.md) 的推广。

## 机器学习里的分数差分（López de Prado）

金融 ML 中，整数差分虽然让序列平稳，却**丢失大量记忆**（价格水平信息）；不差分又不平稳，模型难学。**分数差分**用最小的 $d$
使序列刚好通过平稳性检验，从而在平稳性与记忆之间取得折中。

``` python
import numpy as np

def frac_diff_weights(d, size, thresh=1e-5):
    w = [1.0]
    for k in range(1, size):
        w_k = -w[-1] * (d - k + 1) / k
        if abs(w_k) < thresh:
            break
        w.append(w_k)
    return np.array(w)

def frac_diff(x, d, thresh=1e-5):
    w = frac_diff_weights(d, len(x), thresh)[::-1]       # 固定宽度窗口
    n = len(w)
    return np.array([w @ x[i - n + 1:i + 1] for i in range(n - 1, len(x))])
```

流程：对一组 $d\\in\[0,1\]$ 逐个做分数差分，用 ADF 检验，选**通过检验的最小 $d$**，见 [单位根检验 ADF 与
KPSS](1214_ML_Tasks_TimeSeries_Math_UnitRoot.md)。`fracdiff`、`mlfinlab`
等库提供实现。

## 估计与检验

| 方法                 | 说明                                     |
| ------------------ | -------------------------------------- |
| R/S 与 Hurst 指数 $H$ | $H=d+0.5$；$H\>0.5$ 表示长记忆，$H=0.5$ 无记忆   |
| GPH 估计             | 在低频区对周期图做对数回归得到 $d$                    |
| Whittle 估计         | 基于谱的最大似然                               |
| DFA（去趋势波动分析）       | 对非平稳序列稳健地估计标度指数                        |
| 数据驱动               | ARFIMA 的最大似然（如 R 的 `forecast::arfima`） |

Hurst 指数 $H$ 的解读：$H=0.5$ 随机游走式无记忆；$0.5\<H\<1$ 持续性（趋势延续）；$H\<0.5$
反持续性（均值回归）。

## 区分真长记忆与"伪长记忆"

很多现象看起来像长记忆，实际是**短记忆 + 其他结构**：

  - **结构突变**或水平漂移（均值切换）会产生慢衰减的 ACF；
  - **未去除的趋势或季节**；
  - **聚合效应**（大量短记忆过程聚合）；
  - **非平稳的单位根**（$d=1$）。

因此判断长记忆之前先排除趋势、季节和结构突变，见
[平稳性](1212_ML_Tasks_TimeSeries_Math_Stationarity.md)、[异常值与突变点处理](1225_ML_Tasks_TimeSeries_Data_Outliers.md)。

## 应用与相关内容

  - **波动率**：对数已实现波动率常表现为长记忆，HAR 模型是实用的近似，见
    [金融波动率与风险](1201_ML_Tasks_TimeSeries_Scenario_Finance.md)；
  - **网络流量与云指标**：自相似、重尾；
  - **与深度模型**：Koopa、FreTS 等从频域/动力学视角处理长依赖，见
    [Koopa](0672_ML_Tasks_TimeSeries_Deep_Koopa.md)、[FreTS](0673_ML_Tasks_TimeSeries_Deep_FreTS.md)；
  - **频域视角**：长记忆在 0 频附近谱密度发散，见
    [功率谱与周期图](1216_ML_Tasks_TimeSeries_Math_Spectrum.md)。

## 常见问题

1.  **差分阶用 1 还是分数？** 若整数差分后出现强负自相关（过度差分）或丢失信息，分数差分更合适；
2.  **分数差分的窗口**：权重要截断（固定阈值或固定宽度），否则需要无限历史；
3.  **预测**：ARFIMA 的预测需要长历史，计算比 ARMA 重，且多步预测区间的增长比短记忆慢；
4.  **模型选择**：不要仅凭 ACF 缓慢衰减就上 ARFIMA，先排除伪长记忆。

## Reference

  - [Granger & Joyeux, An introduction to long-memory time series models
    and fractional differencing (J. Time Series
    Analysis, 1980)](https://doi.org/10.1111/j.1467-9892.1980.tb00297.x)
  - [Hosking, Fractional differencing
    (Biometrika, 1981)](https://doi.org/10.1093/biomet/68.1.165)
  - [López de Prado, Advances in Financial Machine Learning (2018),
    Chapter 5](https://www.wiley.com/en-us/Advances+in+Financial+Machine+Learning-p-9781119482086)
