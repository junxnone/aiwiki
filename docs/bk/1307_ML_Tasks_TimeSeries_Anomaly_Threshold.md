-----

| Title     | ML Tasks TimeSeries Anomaly Threshold                  |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-03T04:14:07Z`                                 |
| Updated @ | `2026-12-04T03:49:57Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1307) |

-----

# 阈值选择 POT 与动态阈值

> **异常检测评估与落地系列**：[异常检测基准 SMD MSL SWaT
> UCR-Anomaly](1222_ML_Tasks_TimeSeries_Data_AnomalyBenchmarks.md)（数据集清单）→
> [基准 TSB-AD 与数据质量问题](1308_ML_Tasks_TimeSeries_Anomaly_TSBAD.md)（基准缺陷）→
> [点调整 PA 的陷阱与 VUS
> 指标](1306_ML_Tasks_TimeSeries_Anomaly_PointAdjust.md)（指标）→
> [阈值选择 POT
> 与动态阈值](1307_ML_Tasks_TimeSeries_Anomaly_Threshold.md)（阈值）→
> [告警降噪与根因分析](1309_ML_Tasks_TimeSeries_Anomaly_AlertReduction.md)（告警）。

异常检测方法给每个时间点一个**异常分数**；要产生告警，必须选一个**阈值**。阈值太低 → 告警风暴；太高 → 漏报。经验阈值（"分数的
99 分位数""均值 + 3σ"）简单但**缺乏理论依据**，且在分数**分布随时间漂移**时失效。本文介绍基于**极值理论的
POT/SPOT**与**动态阈值**，使阈值既有统计含义又能自适应。分数评估见 [点调整 PA 的陷阱与 VUS
指标](1306_ML_Tasks_TimeSeries_Anomaly_PointAdjust.md)。

## 常见阈值策略

| 策略                   | 做法                          | 优点                                                                              | 缺点                    |
| -------------------- | --------------------------- | ------------------------------------------------------------------------------- | --------------------- |
| **固定经验分位数**          | 训练期分数的 99% 分位               | 简单                                                                              | 假设分布稳定；无尾部理论          |
| **$\\mu+k\\sigma$**  | 均值加 $k$ 倍标准差                | 简单，见 [控制图 3σ CUSUM EWMA](1299_ML_Tasks_TimeSeries_Anomaly_ControlChart.md)      | 假设正态；对厚尾不可靠           |
| **稳健 MAD**           | 中位数 ± $k\\cdot$MAD          | 抗异常污染                                                                           | 仍假设对称                 |
| **最优 F1 阈值（用标签）**    | 在验证标签上扫描                    | 精度高                                                                             | **泄漏**测试标签则不公平；实际常无标签 |
| **POT/SPOT/DSPOT**   | 极值理论拟合尾部                    | 有理论，控制误报概率                                                                      | 需参数，假设尾部独立            |
| **动态阈值（滑窗/EWMA）**    | 随最近分数分布更新                   | 适应漂移                                                                            | 对缓慢漂移的异常可能"适应掉"       |
| **非参数动态阈值（Hundman）** | 误差 EWMA + 搜索 $z$            | 经验有效，见 [预测类 与 对比学习类](1304_ML_Tasks_TimeSeries_Anomaly_PredictionContrastive.md) | 需选候选 $z$              |
| **按数据集/分位数先验**       | 异常率 $\\pi$ 已知，取 $1-\\pi$ 分位 | 简单                                                                              | 需要先验异常率               |

## POT：极值理论

**Pickands–Balkema–de Haan 定理**：对足够高的阈值 $u$，**超出量** $Y=X-u\\mid X\>u$
近似服从**广义帕累托分布（GPD）**：

$$ F\_{u}(y)\\approx
1-\\Bigl(1+\\frac{\\xi,y}{\\sigma}\\Bigr)^{-1/\\xi},\\qquad y\>0,\\ \\
1+\\xi y/\\sigma\>0 $$

其中：

  - $u$：初始高阈值（如分数的 98% 分位）；$y=x-u$：超出量；
  - $\\xi$：**形状参数**（尾部厚度；$\\xi\>0$ 厚尾，$\\xi=0$ 指数尾，$\\xi\<0$
    有界尾）；$\\sigma\>0$：尺度参数；
  - 用极大似然/矩估计在超出量上拟合 $(\\xi,\\sigma)$。

由 GPD 外推**极端分位数**：要使**误报概率**为 $q$（如 $10^{-4}$），阈值为

$$
z\_q=u+\\frac{\\sigma}{\\xi}\\Bigl\[\\Bigl(\\frac{q,n}{N\_u}\\Bigr)^{-\\xi}-1\\Bigr\]
$$

其中 $n$ 为观测总数，$N\_u$ 为超过 $u$ 的个数，$q$ 为目标风险（一个正常点超过 $z\_q$
的概率）。含义：**阈值直接对应一个可解释的误报概率 $q$**，而不是任意的"99
分位"。

``` mermaid
flowchart LR
    S["异常分数序列"] --> U["取初始阈值 u 高分位"]
    U --> G["对超出 u 的部分 拟合 GPD"]
    G --> Z["按目标风险 q 外推阈值 z_q"]
    Z --> D["超过 z_q 报警"]
    D --> UP["未报警的点 更新峰值集合 SPOT 流式更新"]
    UP --> G
```

图中：用 GPD 拟合分数的尾部，按风险 $q$ 外推阈值；流式版本不断用新的正常点更新拟合。结论：**POT 给出基于风险的阈值**，是
OmniAnomaly 等方法采用的标准方式。

## SPOT 与 DSPOT

| 方法                                   | 做法                                                        | 适用          |
| ------------------------------------ | --------------------------------------------------------- | ----------- |
| **POT**                              | 离线：对历史分数拟合 GPD，得到固定阈值                                     | 分布平稳        |
| **SPOT**（Streaming POT, Siffer 2017） | 流式：遇到超出 $z\_q$ 的点判异常并**不更新**；落在 $(u,z\_q\]$ 的点加入峰值集合并重新拟合 | 数据流，分布平稳    |
| **DSPOT**（Drift SPOT）                | 对**滑动窗口内的局部均值去漂移**后再做 SPOT：对 $x\_t-\\bar x\_{t}^{(d)}$ 建模 | **有缓慢漂移**的流 |
| **bi-SPOT**                          | 同时考虑上、下两侧极值                                               | 双侧异常        |

SPOT 优点：**只需极少参数**（风险 $q$、初始分位 $u$），无分布假设（只假设尾部），对流式数据高效。

## 动态阈值的设计

| 设计                 | 说明                                                                                                                                                                                              |
| ------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **滑动分位数**          | 最近 $W$ 个分数的 $p$ 分位数，$W$ 要够长以含周期                                                                                                                                                                 |
| **按时段分层**          | 小时/星期分别估阈值（负载有日周期，夜间阈值应更低）                                                                                                                                                                      |
| **条件于预测方差**        | 阈值 = 预测值 ± $k\\hat\\sigma\_t$，$\\hat\\sigma\_t$ 来自 GARCH 或预测区间，见 [ARCH 与 GARCH 波动率](1247_ML_Tasks_TimeSeries_Classical_GARCH.md)、[共形预测与预测区间校准](1251_ML_Tasks_TimeSeries_Classical_Conformal.md) |
| **滞回（hysteresis）** | 触发阈值 \> 恢复阈值，避免抖动                                                                                                                                                                               |
| **持续时间**           | 需连续超过阈值 $n$ 个点或 $m$ 次中 $k$ 次才报警                                                                                                                                                                 |
| **冷却/抑制**          | 报警后一段时间内不重复报警，见 [告警降噪与根因分析](1309_ML_Tasks_TimeSeries_Anomaly_AlertReduction.md)                                                                                                                 |
| **多阈值分级**          | warning / critical 两级                                                                                                                                                                           |

动态阈值的风险：**异常本身被"适应"**——如果漂移的是异常（持续故障），动态窗口会把它学成"新正常"。需要限制自适应速度，或用较长参考窗口/冻结基线。

## 代码

``` python
import numpy as np
from scipy.stats import genpareto

def pot_threshold(scores, init_q=0.98, risk=1e-4):
    u = np.quantile(scores, init_q)
    exc = scores[scores > u] - u
    xi, loc, sigma = genpareto.fit(exc, floc=0)           # 拟合 GPD（loc 固定为 0）
    n, nu = len(scores), len(exc)
    if abs(xi) < 1e-8:
        return u - sigma * np.log(risk * n / nu)          # 指数尾极限
    return u + sigma / xi * ((risk * n / nu) ** (-xi) - 1)

thr = pot_threshold(train_scores)                          # 仅用正常期分数
alarm = test_scores > thr

# 滑动分位数动态阈值
import pandas as pd
dyn = pd.Series(test_scores).rolling(2000, min_periods=500).quantile(0.995).shift(1)   # shift：不含当前点
alarm_dyn = test_scores > dyn.values

# 持续 n 点才报警
def persist(flags, n=3):
    from numpy.lib.stride_tricks import sliding_window_view
    ok = np.zeros_like(flags); w = sliding_window_view(flags, n).all(1); ok[n - 1:] = w
    return ok
```

## 实务建议

1.  阈值只用**训练/正常期**分数估计，**绝不要用测试标签**选阈值再报告 F1；
2.  首选 **SPOT/DSPOT** 或"滑动分位数 + 持续时间 + 冷却"组合；
3.  风险 $q$ 与业务容忍度对应：每天允许几次误报 → $q=\\text{允许误报数}/\\text{每天点数}$；
4.  分数先做**平滑**（EWMA）再取阈值，降低单点噪声；
5.  区分**阈值评估**与**分数评估**：分数质量看 VUS，阈值看延迟/误报/漏报，见 [点调整 PA 的陷阱与 VUS
    指标](1306_ML_Tasks_TimeSeries_Anomaly_PointAdjust.md)；
6.  上线后持续监控误报率并重估，见
    [概念漂移与再训练策略](1329_ML_Tasks_TimeSeries_Engineering_Drift.md)。

## Reference

  - [Siffer, Fouque, Termier, Largouet, Anomaly Detection in Streams
    with Extreme Value Theory
    (KDD 2017)](https://doi.org/10.1145/3097983.3098144)
  - [Su et al., Robust Anomaly Detection for Multivariate Time Series
    through Stochastic Recurrent Neural Network (OmniAnomaly,
    KDD 2019)](https://doi.org/10.1145/3292500.3330672)
  - [Hundman et al., Detecting Spacecraft Anomalies Using LSTMs and
    Nonparametric Dynamic Thresholding (KDD 2018,
    arXiv 1802.04431)](https://arxiv.org/abs/1802.04431)
  - [Coles, An Introduction to Statistical Modeling of Extreme Values
    (Springer, 2001)](https://doi.org/10.1007/978-1-4471-3675-0)
