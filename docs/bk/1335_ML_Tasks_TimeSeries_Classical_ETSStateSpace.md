-----

| Title     | ML Tasks TimeSeries Classical ETSStateSpace            |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-04T02:52:46Z`                                 |
| Updated @ | `2026-12-04T03:50:13Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1335) |

-----

# ETS 状态空间框架

[指数平滑 ETS](1239_ML_Tasks_TimeSeries_Classical_ExpSmoothing.md)
里的简单、Holt、Holt-Winters 常被当成"一组公式"。Hyndman 等（2002,
2008）把它们统一到**创新状态空间（innovations state
space）**框架：每个模型有明确的**数据生成过程**，因此能用**极大似然**估计参数、用**AICc
自动选模型**、给出**严格的预测分布与区间**。这个框架就是 `forecast::ets`、statsforecast 的
`AutoETS`、statsmodels 的 `ETSModel` 背后的东西。

## 状态空间形式

所有 ETS 模型共享"观测方程 + 状态转移"的结构，且误差项 $\\varepsilon\_t$ 只有一个（**单一误差源**，故称
innovations）：

$$ y\_t=w(\\mathbf x\_{t-1})+r(\\mathbf
x\_{t-1}),\\varepsilon\_t,\\qquad \\mathbf x\_t=f(\\mathbf
x\_{t-1})+g(\\mathbf x\_{t-1}),\\varepsilon\_t $$

其中：

  - $\\mathbf x\_t=(\\ell\_t,b\_t,s\_t,\\dots,s\_{t-m+1})$：状态向量，含水平
    $\\ell$、趋势 $b$、季节 $s$；
  - $\\varepsilon\_t\\sim\\mathcal N(0,\\sigma^2)$：唯一的创新；
  - $w,r,f,g$：由模型类型决定的函数；**加性误差**时 $r=1$，**乘性误差**时 $r=w(\\mathbf
    x\_{t-1})$（误差按水平缩放）。

## 三个字母：ETS(Error, Trend, Seasonal)

| 成分           | 选项                               | 含义        |
| ------------ | -------------------------------- | --------- |
| **E**rror    | A（加性）、M（乘性）                      | 噪声是否随水平变大 |
| **T**rend    | N（无）、A（加性）、$A\_d$（加性阻尼）、M、$M\_d$ | 趋势形态      |
| **S**easonal | N、A、M                            | 季节是加性还是乘性 |

共 $2\\times5\\times3=30$ 种组合，常用的约 15 种（排除数值不稳的 M 误差配无季节等）。

### 例 1：ETS(A,N,N)——简单指数平滑

$$ y\_t=\\ell\_{t-1}+\\varepsilon\_t,\\qquad
\\ell\_t=\\ell\_{t-1}+\\alpha,\\varepsilon\_t $$

其中 $\\ell\_t$ 为水平，$\\alpha\\in(0,1)$ 平滑系数。把
$\\varepsilon\_t=y\_t-\\ell\_{t-1}$ 代入第二式，即 $\\ell\_t=\\alpha
y\_t+(1-\\alpha)\\ell\_{t-1}$，正是简单指数平滑——但现在它有了**噪声模型**。

### 例 2：ETS(A,A,N)——Holt 线性趋势

$$ y\_t=\\ell\_{t-1}+b\_{t-1}+\\varepsilon\_t,\\quad
\\ell\_t=\\ell\_{t-1}+b\_{t-1}+\\alpha\\varepsilon\_t,\\quad
b\_t=b\_{t-1}+\\beta\\varepsilon\_t $$

其中 $b\_t$ 为趋势（斜率），$\\beta$ 为趋势平滑系数（常用 $\\beta=\\alpha\\beta^{\*}$
的参数化）。阻尼版把 $b\_{t-1}$ 换成 $\\phi
b\_{t-1}$，$\\phi\\in(0,1)$，使长期预测趋于平坦。

### 例 3：ETS(M,A,M)——乘性误差 + 加性趋势 + 乘性季节

$$ y\_t=(\\ell\_{t-1}+b\_{t-1}),s\_{t-m},(1+\\varepsilon\_t),\\quad
\\ell\_t=(\\ell\_{t-1}+b\_{t-1})(1+\\alpha\\varepsilon\_t),\\quad
s\_t=s\_{t-m}(1+\\gamma\\varepsilon\_t) $$

其中 $m$ 为季节周期，$\\gamma$ 为季节平滑系数。乘性误差使**噪声与水平成比例**，适合销量、流量类数据。

``` mermaid
flowchart TD
    E["Error A 或 M"] --> M["ETS E T S 模型"]
    T["Trend N A Ad M Md"] --> M
    S["Season N A M"] --> M
    M --> L["极大似然估计 参数 alpha beta gamma phi 与 初始状态"]
    L --> I["AICc 比较 选最优"]
    I --> F["预测 点预测 加 预测分布 区间"]
```

图中：三个字母定义模型空间，用似然估计参数并用信息准则选择，最后得到点预测与分布。结论：ETS 框架让指数平滑**可比较、可检验、可给区间**。

## 估计与选择

**似然**：对高斯误差，条件于初始状态，

$$ -2\\ln
L=n\\ln\\Bigl(\\sum\_{t=1}^{n}\\varepsilon\_t^{2}\\Bigr)+2\\sum\_{t=1}^{n}\\ln\\lvert
r(\\mathbf x\_{t-1})\\rvert+c $$

其中 $\\varepsilon\_t$ 为递推得到的一步预测误差，第二项是乘性误差带来的 Jacobian 修正（加性误差时为 0），$c$
为常数。最小化它同时估计 $\\alpha,\\beta,\\gamma,\\phi$ 与初始状态 $\\mathbf x\_0$。

**参数约束**：需满足**可容许域**（admissibility），保证状态方程稳定，如
$0\<\\alpha\<1$、$0\<\\beta\<\\alpha$、$0\<\\gamma\<1-\\alpha$（"通常"约束）。

**模型选择**用 AICc：

$$ \\text{AICc}=-2\\ln L+2k+\\frac{2k(k+1)}{n-k-1} $$

其中 $k$ 为参数个数（含初始状态），$n$ 样本数。AICc 小者优；因为似然包含 $y$ 的变换，**不同变换的模型不可比较**。

## 预测分布与区间

  - **点预测**：加性误差模型的点预测等于递推预测（把 $\\varepsilon$ 置 0）；乘性模型的点预测是**条件均值的近似**；
  - **预测方差**：对线性（加性）模型有闭式。例：ETS(A,N,N)的 $h$ 步预测方差：

$$ \\sigma\_h^{2}=\\sigma^{2}\\bigl\[1+(h-1)\\alpha^{2}\\bigr\] $$

其中 $\\sigma^2$ 为误差方差，$h$ 为预测步长，$\\alpha$ 平滑系数。方差随 $h$
**线性增长**（水平是随机游走），区间随之变宽；

  - 乘性模型无闭式，用**模拟**（从模型采样未来路径）得到分位数，见
    [共形预测与预测区间校准](1251_ML_Tasks_TimeSeries_Classical_Conformal.md)
    对比。

## 与 ARIMA 的关系

| ETS                | 等价的 ARIMA                        |
| ------------------ | -------------------------------- |
| ETS(A,N,N)         | ARIMA(0,1,1)，$\\theta=\\alpha-1$ |
| ETS(A,A,N)         | ARIMA(0,2,2)                     |
| ETS(A,Ad,N)        | ARIMA(1,1,2)                     |
| ETS(A,N,A)/(A,A,A) | 季节 ARIMA 的特例                     |
| 乘性模型               | 无线性 ARIMA 对应（非线性）                |

结论：加性 ETS 是 ARIMA 的子类，但**ETS 能表达乘性结构，ARIMA 能表达 AR
结构**，二者互补；它们都属于状态空间模型，见 [状态空间与
Kalman
滤波预测](1243_ML_Tasks_TimeSeries_Classical_StateSpace.md)、[ARIMA](0624_ML_Tasks_TimeSeries_Classical_ARIMA.md)。

## 代码

``` python
from statsmodels.tsa.exponential_smoothing.ets import ETSModel
import numpy as np

# 手动指定 ETS(M,Ad,M)
mod = ETSModel(y, error="mul", trend="add", damped_trend=True, seasonal="mul", seasonal_periods=12)
res = mod.fit(disp=False)
print(res.summary())                                   # 参数、AIC、AICc
sim = res.simulate(nsimulations=12, repetitions=500, anchor="end")      # 模拟未来路径
lo, hi = np.percentile(sim, [10, 90], axis=1)          # 80% 预测区间

# 自动选择（statsforecast）
from statsforecast import StatsForecast
from statsforecast.models import AutoETS
sf = StatsForecast(models=[AutoETS(season_length=12, model="ZZZ")], freq="MS")   # Z=自动
fc = sf.forecast(df=Y_df, h=12, level=[80])
```

## 实务建议

1.  默认用**自动选择（ZZZ）**+ AICc，再检查残差，见
    [残差诊断](1238_ML_Tasks_TimeSeries_Classical_Diagnostics.md)；
2.  序列含 0 或负值时不能用乘性成分；
3.  季节周期很大（如日数据 $m=365$）时 ETS 状态太多，改用 MSTL + ETS，见 [X-13 与 MSTL
    分解](1334_ML_Tasks_TimeSeries_Data_X13MSTL.md)；
4.  作为强基线与 ARIMA、Theta 一起做组合，见
    [预测组合](1250_ML_Tasks_TimeSeries_Classical_Combination.md)；
5.  批量序列用 statsforecast，见 [statsforecast 与
    NeuralForecast](1320_ML_Tasks_TimeSeries_Tools_Nixtla.md)。

## Reference

  - [Hyndman, Koehler, Snyder, Grose, A state space framework for
    automatic forecasting using exponential smoothing methods
    (IJF, 2002)](https://doi.org/10.1016/S0169-2070%2801%2900110-8)
  - [Hyndman, Koehler, Ord, Snyder, Forecasting with Exponential
    Smoothing: The State Space Approach
    (Springer, 2008)](https://doi.org/10.1007/978-3-540-71918-2)
  - [Hyndman & Athanasopoulos, FPP3 - Exponential
    smoothing](https://otexts.com/fpp3/expsmooth.html)
  - [Hyndman & Khandakar, Automatic Time Series Forecasting: The
    forecast Package for R
    (JSS, 2008)](https://doi.org/10.18637/jss.v027.i03)
