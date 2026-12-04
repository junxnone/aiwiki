-----

| Title     | ML Tasks TimeSeries Metrics PITReliability             |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-04T09:53:41Z`                                 |
| Updated @ | `2026-12-04T09:53:41Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1394) |

-----

# PIT 直方图与可靠性图

概率预测是否"可信"，首先要看**校准（calibration）**：预测说"有 80% 概率落在这个区间"，实际是否约 80%
的时候真的落在区间内？**PIT（概率积分变换）直方图**与**可靠性图**是诊断校准的两个核心图形工具，能指出模型是**过度自信、过于保守、偏高、偏低**。本文给出定义、读图方法、数值检验、多步与多变量的处理，以及校准失败后的修正。指标见
[分位数损失 覆盖率 与
CRPS](1312_ML_Tasks_TimeSeries_Metrics_QuantileCoverage.md)，修正见
[共形预测与预测区间校准](1251_ML_Tasks_TimeSeries_Classical_Conformal.md)。

## PIT 的定义与原理

设预测分布的累积分布函数为 $F\_t$，实现值为 $y\_t$。**PIT 值**：

$$ p\_t=F\_t(y\_t) $$

其中 $p\_t\\in\[0,1\]$ 表示"真值在预测分布中的分位位置"。**若预测分布与真实条件分布一致**（理想校准），则
${p\_t}$ 独立同服从 $U(0,1)$。因此检查 $p\_t$ 的直方图是否**平坦**，就是在检验校准。对离散分布（计数）用**随机化
PIT** 或非随机化 PIT 校正。

## 直方图的读法

``` mermaid
flowchart TD
    H["PIT 直方图"] --> U["U 形 两端偏高 中间低"]
    H --> I["倒 U 形 中间偏高 两端低"]
    H --> L["向右倾斜 靠近 1 偏多"]
    H --> R["向左倾斜 靠近 0 偏多"]
    H --> F["平坦 校准良好"]
    U --> U1["预测过窄 过度自信 真值常落在区间外"]
    I --> I1["预测过宽 过于保守"]
    L --> L1["预测偏低 低估 真值经常高于预测"]
    R --> R1["预测偏高 高估"]
```

图中：直方图形状对应不同的校准偏差。结论：U 形是实践中最常见的问题（区间太窄）；倾斜说明有**系统偏差**，需要先去偏。

| 形状      | 解读            | 常见原因                  |
| ------- | ------------- | --------------------- |
| 平坦      | 校准良好          | —                     |
| **U 形** | 过度自信（分布方差被低估） | 忽略参数不确定性、模型误设、厚尾被当作正态 |
| 倒 U 形   | 过于保守          | 方差高估、为鲁棒而放宽           |
| 向右倾斜    | 预测系统性**偏低**   | 趋势低估、未捕捉增长            |
| 向左倾斜    | 预测系统性**偏高**   | 过度外推                  |
| 单侧尖峰    | 极端事件          | 尾部失效                  |

注意：直方图的**柱数**要与样本量匹配（每柱期望至少 $\\sim$20\~50 个点），否则噪声大；并画出理论等高线（二项置信带）。

## 可靠性图（Reliability / Calibration Plot）

对一组名义分位水平 $\\tau\\in{0.1,\\dots,0.9}$，计算**实际覆盖频率**：

$$ \\hat c(\\tau)=\\frac{1}{n}\\sum\_{t=1}^{n}\\mathbb
1\\bigl\[y\_t\\le\\hat q\_{\\tau,t}\\bigr\] $$

其中 $\\hat q\_{\\tau,t}$ 为预测的 $\\tau$ 分位数。把 $(\\tau,\\hat c(\\tau))$
画出，理想为对角线 $\\hat c=\\tau$。

| 偏离                             | 含义                 |
| ------------------------------ | ------------------ |
| 曲线在对角线**上方**（$\\hat c\>\\tau$） | 预测分位数偏高（真值经常低于分位数） |
| 曲线在**下方**                      | 预测分位数偏低            |
| S 形（低分位偏低、高分位偏高）               | 分布过窄（过度自信）         |
| 反 S 形                          | 分布过宽               |

它与 PIT 直方图等价（对 PIT 的 ECDF
作图），可靠性图的优势是**直接显示偏差大小与方向**，适合做汇总报告。**区间覆盖率表**是其特例：对名义
50/80/90/95% 区间的实际覆盖。

## 数值检验

| 检验                                      | 对象                                                             | 说明                                                           |
| --------------------------------------- | -------------------------------------------------------------- | ------------------------------------------------------------ |
| KS 检验                                   | $p\_t$ 与 $U(0,1)$ 的最大距离                                        | 简单，但对相关序列的 p 值不严格                                            |
| **Anderson-Darling / Cramér-von Mises** | 对尾部更敏感                                                         |                                                              |
| 卡方检验                                    | 直方图各柱频数                                                        | 柱数选择影响                                                       |
| **Berkowitz 检验**                        | 把 $z\_t=\\Phi^{-1}(p\_t)$ 检验是否 i.i.d. $\\mathcal N(0,1)$（含自相关） | 同时检查**独立性**                                                  |
| 覆盖率检验（Kupiec、Christoffersen）            | 区间违例率与独立性                                                      | 见 [风险度量 VaR 与 ES](1600_ML_Tasks_TimeSeries_Finance_VaRES.md) |

**独立性**：PIT 值应**无自相关**。若 $p\_t$ 序列自相关（如 ACF
显著），说明误差有未建模的结构，即便边际分布均匀。多步预测的
PIT 天然相关（相邻起点的预测窗口重叠），应分步长分别检验，不要混在一起。

## 多步、多变量与条件校准

| 场景        | 做法                                                                                                           |
| --------- | ------------------------------------------------------------------------------------------------------------ |
| **多步**    | 对每个步长 $h$ 单独画 PIT/可靠性图；误差常随 $h$ 增大而欠覆盖                                                                       |
| **多变量**   | 逐维边际 PIT；联合校准用**多元排序（rank）直方图**或能量得分，见 [多变量能量得分与 Variogram](1396_ML_Tasks_TimeSeries_Metrics_EnergyScore.md) |
| **条件校准**  | 按条件分组（高/低波动、工作日/节假日、序列类型）分别画图；边际校准好不代表各子集都好                                                                  |
| **样本预测**  | 若只有样本路径，用 $p\_t=\\frac1M\\sum\_m\\mathbb 1\[x\_t^{(m)}\\le y\_t\]$                                           |
| **分位数模型** | 只有若干分位数，用分段插值得近似 CDF                                                                                         |

## 校准失败后的修正

| 问题                | 修正                                                                                          |
| ----------------- | ------------------------------------------------------------------------------------------- |
| 系统性偏差             | 先**去偏**（对预测加偏移），或在训练时纠正                                                                     |
| 方差不足/过大           | **重新校准**：对预测区间按经验分位数缩放，用最近一段校准集                                                             |
| 厚尾                | 用 t 分布/分位数模型                                                                                |
| 分布形状误设            | 更灵活的分布（混合、非参数）                                                                              |
| 随时间漂移             | 在线校准：共形 ACI，见 [时序共形 ACI 与 EnbPI](1339_ML_Tasks_TimeSeries_Classical_ConformalTimeSeries.md) |
| 分位数交叉             | 排序/单调约束，见 [分位数交叉与修正](1395_ML_Tasks_TimeSeries_Metrics_QuantileCrossing.md)                  |
| 后验重校准（Kuleshov 等） | 学习一个单调映射 $R$ 使 $R(F\_t(y))$ 均匀                                                              |

重校准的做法：用校准集的 PIT 值经验分布 $\\hat G$ 作映射，新的校准 CDF 为 $\\tilde F\_t=\\hat
G(F\_t)$，使得 $\\tilde F\_t(y\_t)$ 近似均匀。

## 实务建议

1.  报告概率预测时**至少给**：PIT 直方图（或可靠性图）+ 区间覆盖率表 + CRPS/WQL；
2.  按**步长与分组**分别画；
3.  校准在**与测试同分布的最近数据**上进行，不要用训练期；
4.  校准与锐度要一起看：重新校准不应使区间无意义地变宽，见 [区间评分 Winkler 与
    MSIS](1397_ML_Tasks_TimeSeries_Metrics_WinklerMSIS.md)；
5.  线上持续监控覆盖率，见
    [预测监控与回溯评估](1330_ML_Tasks_TimeSeries_Engineering_Monitoring.md)。

## Reference

  - [Dawid, Statistical theory: The prequential approach (JRSS
    A, 1984)](https://doi.org/10.2307/2981683)
  - [Gneiting, Balabdaoui, Raftery, Probabilistic forecasts, calibration
    and sharpness (JRSS
    B, 2007)](https://doi.org/10.1111/j.1467-9868.2007.00587.x)
  - [Diebold, Gunther, Tay, Evaluating Density Forecasts with
    Applications to Financial Risk Management (International Economic
    Review, 1998)](https://doi.org/10.2307/2527342)
  - [Berkowitz, Testing Density Forecasts, With Applications to Risk
    Management (Journal of Business & Economic
    Statistics, 2001)](https://doi.org/10.1198/073500101316970395)
  - [Kuleshov, Fenner, Ermon, Accurate Uncertainties for Deep Learning
    Using Calibrated Regression (ICML 2018,
    arXiv 1807.00263)](https://arxiv.org/abs/1807.00263)
