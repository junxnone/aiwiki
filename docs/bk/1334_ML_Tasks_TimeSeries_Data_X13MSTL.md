-----

| Title     | ML Tasks TimeSeries Data X13MSTL                       |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-04T02:52:41Z`                                 |
| Updated @ | `2026-12-04T02:52:41Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1334) |

-----

# X-13 与 MSTL 分解

[STL 季节分解](1230_ML_Tasks_TimeSeries_Data_STL.md)
把序列拆成趋势、季节、残差，适合**单一季节周期**与通用场景。官方统计（GDP、CPI、零售额、就业）与**多重季节**的高频数据（小时用电、分钟流量）则需要更专业的工具：**X-13ARIMA-SEATS**（美国普查局与欧央行等统计机构的季节调整标准）与
**MSTL**（多季节 STL 的扩展）。本文说明它们的原理、能处理的复杂情形（交易日、节假日、异常值）与选择建议。

## 两类问题

| 问题              | 特征                                                | 工具                                                                              |
| --------------- | ------------------------------------------------- | ------------------------------------------------------------------------------- |
| **官方月度/季度经济数据** | 周期 12 或 4；受**工作日数量、移动节假日（春节、复活节）、闰年**影响；有异常值、水平突变 | **X-13ARIMA-SEATS**                                                             |
| **高频多季节**       | 日内 24 + 周内 168 + 年内                               | **MSTL**、TBATS、傅里叶项，见 [TBATS 与多季节](1241_ML_Tasks_TimeSeries_Classical_TBATS.md) |
| 通用单季节、稳健、快速     |                                                   | **STL**，见 [STL 季节分解](1230_ML_Tasks_TimeSeries_Data_STL.md)                      |

## X-13ARIMA-SEATS 的结构

``` mermaid
flowchart LR
    Y["原始序列"] --> P["regARIMA 预调整 回归变量 加 ARIMA 误差"]
    P --> E["向前向后外推 补足两端"]
    E --> D1["X-11 迭代滤波分解"]
    E --> D2["SEATS 基于模型的信号提取"]
    D1 --> O["趋势 季节 不规则 调整后序列"]
    D2 --> O
    P --> Q["质量诊断 稳定性 M 统计量 修订"]
```

图中：先用 regARIMA 剔除日历效应与异常值并外推，再选 X-11（滤波）或
SEATS（模型）分解，最后做诊断。结论：**regARIMA 预调整**是
X-13 区别于 STL 的关键。

### regARIMA：日历与异常值预调整

对（常取对数的）序列拟合带回归变量的 ARIMA：

$$ y\_t=\\sum\_{i}\\beta\_i x\_{it}+z\_t,\\qquad
\\phi(B)\\Phi(B^{s}),(1-B)^{d}(1-B^{s})^{D}z\_t=\\theta(B)\\Theta(B^{s}),a\_t
$$

其中：

  - $x\_{it}$：回归变量，包括**交易日**（每月周一到周日的天数）、**闰年**、**移动节假日**（春节、复活节前窗口）、**异常值**（AO
    加性异常、LS 水平突变、TC 暂时变化、RP 斜坡）、趋势常数；
  - $z\_t$：回归误差，服从季节 ARIMA；$B$ 为滞后算子，$s$ 季节周期；$a\_t$ 为白噪声；
  - 估计后**扣除**日历与异常值效应，再对调整后的序列做季节分解；也用它向前/后外推，减少端点处移动平均的偏差。

### X-11：迭代滤波

用一串移动平均交替估计趋势与季节：

1.  用中心 $2\\times12$ 移动平均估计初始趋势；
2.  原序列除（或减）趋势得季节-不规则成分，用**季节滤波器**（$3\\times3$、$3\\times5$ 等）估季节；
3.  去季节后用 **Henderson 移动平均**（9/13/23 项）估趋势；
4.  迭代数次，并用 σ 限识别、替换极端不规则值。

### SEATS：基于模型的信号提取

先把序列的 ARIMA 模型**分解为各成分的 ARIMA 表示**（趋势、季节、不规则的 ARIMA 模型之和），再用
Wiener-Kolmogorov 滤波提取最小均方误差的成分估计。优点：可得**成分估计的方差与区间**；缺点：对模型设定敏感。

| 对比  | X-11  | SEATS    |
| --- | ----- | -------- |
| 方法  | 经验滤波  | 模型分解     |
| 参数  | 滤波器长度 | ARIMA 模型 |
| 区间  | 近似    | 有模型区间    |
| 稳健性 | 较稳健   | 模型不适时较差  |

### 质量诊断

| 诊断                 | 说明                          |
| ------------------ | --------------------------- |
| **M1–M11 与 Q 统计量** | X-11 的 11 个质量统计量，Q\<1 通常可接受 |
| 残留季节性检验            | 调整后序列 ACF/谱中不应有季节峰          |
| **滑动区间/修订历史**      | 比较不同数据截止点的结果，修订大说明不稳        |
| **谱图**             | 调整后序列在季节频率与交易日频率无峰          |
| 过调整检验              | 季节被过度去除                     |

## MSTL：多重季节的 STL

**MSTL**（Bandara, Hyndman, Bergmeir, 2021）对周期 $m\_1\<m\_2\<\\dots\<m\_K$
依次运行 STL：

$$ y\_t=T\_t+\\sum\_{k=1}^{K}S\_t^{(k)}+R\_t $$

其中 $T\_t$ 趋势，$S\_t^{(k)}$ 第 $k$ 个季节成分（如日内 24、周内 168），$R\_t$
残差。算法：对季节成分迭代——每轮先减去其他季节成分，再对剩余序列做周期 $m\_k$ 的
STL 更新 $S^{(k)}$；通常从最短周期开始，迭代 2 次即可收敛。

| 特点      | 说明                                                                                  |
| ------- | ----------------------------------------------------------------------------------- |
| 周期可任意多个 | 小时数据 24+168+8760                                                                    |
| 速度快     | 比 TBATS 快得多                                                                         |
| 稳健      | 继承 STL 的稳健选项                                                                        |
| 用于预测    | 把季节成分外推（季节朴素或 ETS/ARIMA 建模去季节序列），见 [STL 季节分解](1230_ML_Tasks_TimeSeries_Data_STL.md) |
| 局限      | 季节形状随时间缓变，不支持非整数周期（先重采样）                                                            |

## 选择指南

| 数据                           | 推荐                                                                                |
| ---------------------------- | --------------------------------------------------------------------------------- |
| 官方月度/季度，需要符合规范的调整结果、有交易日/节假日 | **X-13ARIMA-SEATS**                                                               |
| 单一季节、含异常，要快速稳健               | STL                                                                               |
| 多季节（日内+周内）                   | MSTL / TBATS / 傅里叶回归                                                              |
| 要对预测同时输出分解                   | MSTL + 预测器（statsforecast `MSTL`）                                                  |
| 季节强度随时间变化                    | 状态空间/ETS/Prophet，见 [Prophet 与可加模型](1242_ML_Tasks_TimeSeries_Classical_Prophet.md) |

## 代码

``` python
import numpy as np, pandas as pd
from statsmodels.tsa.seasonal import STL, MSTL

# MSTL：小时数据，日内 24 与周内 168
res = MSTL(y_hourly, periods=(24, 24 * 7), stl_kwargs={"seasonal_deg": 0}).fit()
trend, seas_day, seas_week, resid = res.trend, res.seasonal.iloc[:, 0], res.seasonal.iloc[:, 1], res.resid

# X-13：statsmodels 需外部 x13as 二进制；Python 包 `seasonal` 封装更方便
# pip install seasonal ; 并安装 x13as（或设置 X13PATH）
from seasonal import seasonal
x = pd.Series(...)                                         # 月度，带 DatetimeIndex
s = seasonal(x, x11=True, transform_function="log",        # 对数 + X-11
             regression_variables=["td", "easter[8]", "ao2020.Apr"])   # 交易日、复活节、异常点
# 结果对象含季节调整序列与各成分，具体属性名以所用版本的文档为准

# 或在 R 里使用 seasonal::seas（最成熟）
```

## 实务建议

1.  只要有**交易日/节假日**影响的官方数据，用 X-13；否则 STL 足够；
2.  分解前先判断**加法还是乘法**（方差随水平变化取对数），见 [差分与对数变换
    Box-Cox](1228_ML_Tasks_TimeSeries_Data_Transform.md)；
3.  分解的季节成分可作为**预测特征**，见 [滞后 滚动
    日历与傅里叶特征](1253_ML_Tasks_TimeSeries_ML_Features.md)；
4.  回测中**不要在全样本上分解再切分**（会泄漏未来），应只用训练期或滚动分解，见
    [数据泄漏与前视偏差](1227_ML_Tasks_TimeSeries_Data_Leakage.md)；
5.  季节调整数据常被**修订**，报告时说明所用版本；
6.  节假日特征的构造见 [节假日
    日历效应与特殊事件](1226_ML_Tasks_TimeSeries_Data_Calendar.md)。

## Reference

  - [U.S. Census Bureau, X-13ARIMA-SEATS Reference
    Manual](https://www.census.gov/data/software/x13as.html)
  - [Findley et al., New Capabilities and Methods of the X-12-ARIMA
    Seasonal-Adjustment Program
    (JBES, 1998)](https://doi.org/10.1080/07350015.1998.10524743)
  - [Bandara, Hyndman, Bergmeir, MSTL: A Seasonal-Trend Decomposition
    Algorithm for Time Series with Multiple Seasonal Patterns (2021,
    arXiv 2107.13462)](https://arxiv.org/abs/2107.13462)
  - [Sax & Eddelbuettel, Seasonal Adjustment by X-13ARIMA-SEATS in R
    (JSS, 2018)](https://doi.org/10.18637/jss.v087.i11)
  - [Cleveland et al., STL: A Seasonal-Trend Decomposition Procedure
    Based on Loess
    (JOS, 1990)](https://www.scb.se/contentassets/ca21efb41fee47d293bbee5bf7be7fb3/stl-a-seasonal-trend-decomposition-procedure-based-on-loess.pdf)
