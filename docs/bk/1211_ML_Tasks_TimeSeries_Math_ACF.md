-----

| Title     | ML Tasks TimeSeries Math ACF                           |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-03T02:59:51Z`                                 |
| Updated @ | `2026-12-03T02:59:51Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1211) |

-----

# 自协方差与自相关函数

**自相关**描述一条序列与它自己在不同时间滞后下的相似程度。它是时间序列分析的"听诊器"：从 ACF
图可以看出**季节周期、趋势、记忆长度**，并指导 ARIMA
的定阶、残差诊断和特征（滞后）选择。数学上的随机过程背景见
[随机过程初步](https://junxnone.github.io/math/#/0067_概率论_随机过程初步)。

## 定义

设 ${y\_t}$ 是（弱）平稳过程，均值为 $\\mu$。滞后 $k$ 的**自协方差**与**自相关系数**为

$$ \\gamma\_k = \\text{Cov}(y\_t, y\_{t-k}) = \\mathbb
E\\bigl\[(y\_t-\\mu)(y\_{t-k}-\\mu)\\bigr\],\\qquad \\rho\_k =
\\frac{\\gamma\_k}{\\gamma\_0} $$

其中：

  - $k$：滞后阶数（lag），表示两个时刻相隔多少步；
  - $\\gamma\_k$：自协方差；$\\gamma\_0=\\text{Var}(y\_t)$ 是方差；
  - $\\rho\_k\\in\[-1,1\]$：自相关系数，$\\rho\_0=1$；平稳性保证它只依赖滞后 $k$，与 $t$ 无关，见
    [平稳性](1212_ML_Tasks_TimeSeries_Math_Stationarity.md)。

样本版本（用观测 $y\_1,\\dots,y\_T$ 估计）：

$$ \\hat\\gamma\_k=\\frac1T\\sum\_{t=k+1}^{T}(y\_t-\\bar
y)(y\_{t-k}-\\bar y),\\qquad
\\hat\\rho\_k=\\frac{\\hat\\gamma\_k}{\\hat\\gamma\_0} $$

其中：

  - $T$：样本长度；$\\bar y$：样本均值；
  - 分母用 $T$ 而非 $T-k$，保证样本自协方差矩阵半正定（常用做法）；
  - 在白噪声假设下，$\\hat\\rho\_k$ 近似服从 $\\mathcal N(0,1/T)$，所以 ACF
    图里的**置信带**约为 $\\pm 1.96/\\sqrt T$，见
    [白噪声与随机游走](1210_ML_Tasks_TimeSeries_Math_WhiteNoiseRandomWalk.md)。

## 偏自相关函数（PACF）

**偏自相关** $\\phi\_{kk}$ 是在**剔除中间滞后 $1,\\dots,k-1$ 的影响后**，$y\_t$ 与
$y\_{t-k}$ 的相关。它等于用 $y\_{t-1},\\dots,y\_{t-k}$ 回归 $y\_t$ 时，最后一个系数
$\\phi\_{kk}$。

|    | ACF          | PACF                |
| -- | ------------ | ------------------- |
| 含义 | 总相关（含间接传递）   | 直接相关（扣除中间滞后）        |
| 计算 | 直接相关系数       | Yule-Walker 递推或逐阶回归 |
| 用于 | 识别 MA 阶数 $q$ | 识别 AR 阶数 $p$        |

## 如何读 ACF / PACF 图

``` mermaid
flowchart TD
    A["画 ACF 与 PACF"] --> B{"ACF 缓慢衰减 接近 1?"}
    B -->|"是"| C["非平稳 趋势或单位根 先差分"]
    B -->|"否"| D{"PACF 在 p 阶后截尾 ACF 拖尾?"}
    D -->|"是"| E["AR p"]
    D -->|"否"| F{"ACF 在 q 阶后截尾 PACF 拖尾?"}
    F -->|"是"| G["MA q"]
    F -->|"否 两者都拖尾"| H["ARMA p q 用信息准则选"]
    A --> I{"ACF 在季节滞后出现峰"}
    I -->|"是"| J["存在季节性 周期等于峰间隔"]
```

图中：自上而下的判别流程——ACF 缓慢衰减说明不平稳；平稳时看 PACF/ACF 谁截尾来判断 AR 还是
MA；季节滞后处的周期性峰值提示季节性。结论：这套"识别"规则只是起点，最终定阶应结合信息准则与残差检验，见
[模型定阶 ACF PACF
与信息准则](1237_ML_Tasks_TimeSeries_Classical_OrderSelection.md)。

典型形态：

| 过程          | ACF                 | PACF        |
| ----------- | ------------------- | ----------- |
| AR($p$)     | 拖尾（指数衰减或阻尼振荡）       | $p$ 阶后截尾    |
| MA($q$)     | $q$ 阶后截尾            | 拖尾          |
| ARMA($p,q$) | 拖尾                  | 拖尾          |
| 白噪声         | 全部近 0               | 全部近 0       |
| 随机游走        | 缓慢线性衰减，接近 1         | 一阶近 1，其后近 0 |
| 有周期 $s$     | 在 $s,2s,\\dots$ 处有峰 | —           |

AR(1) 的理论 ACF 为 $\\rho\_k=\\phi^{k}$（指数衰减，$\\phi\<0$ 时正负交替），这就是"拖尾"的含义。

## 代码

``` python
import statsmodels.api as sm
import matplotlib.pyplot as plt
fig, ax = plt.subplots(2, 1, figsize=(8, 6))
sm.graphics.tsa.plot_acf(y, lags=48, ax=ax[0])        # 蓝色带为 ±1.96/sqrt(T)
sm.graphics.tsa.plot_pacf(y, lags=48, ax=ax[1], method="ywm")
plt.show()
# 数值
from statsmodels.tsa.stattools import acf, pacf
rho = acf(y, nlags=48, fft=True)
```

## 实践用途

| 用途       | 说明                                                                                      |
| -------- | --------------------------------------------------------------------------------------- |
| 识别季节周期   | 小时数据在滞后 24、168 处出现峰 → 日、周季节，见 [TBATS 与多季节](1241_ML_Tasks_TimeSeries_Classical_TBATS.md) |
| ARIMA 定阶 | 见 [AR MA ARMA 的识别与估计](1235_ML_Tasks_TimeSeries_Classical_ARMA.md)                       |
| 残差诊断     | 残差的 ACF 应在带内，见 [残差诊断](1238_ML_Tasks_TimeSeries_Classical_Diagnostics.md)                |
| 选滞后特征    | 在 ACF/PACF 显著的滞后上构造滞后特征，见 [滞后 滚动 日历 傅里叶特征](1253_ML_Tasks_TimeSeries_ML_Features.md)     |
| 选回看窗口    | 自相关衰减的长度给出信息有效范围，见 [回看窗口长度的选择](1271_ML_Tasks_TimeSeries_Deep_LookbackWindow.md)         |
| 检验白噪声    | Ljung-Box 联合检验多个滞后，见 [Ljung-Box 白噪声检验](1215_ML_Tasks_TimeSeries_Math_ResidualTests.md)  |

## 注意事项

1.  ACF 的前提是**平稳**；趋势或水平漂移会让所有滞后看起来都显著相关，应先差分或去趋势；
2.  样本 ACF 在**长滞后**上估计不稳（有效样本少），一般只看到 $T/4$ 以内的滞后；
3.  多个滞后上同时看置信带，**5% 的滞后会"碰巧"越线**，不应过度解读个别越线；
4.  对非线性依赖（如 GARCH 的波动聚集），线性 ACF 看不出，应看**平方序列**的 ACF，见 [ARCH 与 GARCH
    波动率](1247_ML_Tasks_TimeSeries_Classical_GARCH.md)；
5.  互相关（cross-correlation）用于判断两条序列的领先-滞后关系，需先预白化。

## Reference

  - [Forecasting: Principles and Practice -
    Autocorrelation](https://otexts.com/fpp3/acf.html)
  - [Box, Jenkins, Reinsel, Time Series Analysis: Forecasting and
    Control (5th
    ed.)](https://www.wiley.com/en-us/Time+Series+Analysis%3A+Forecasting+and+Control%2C+5th+Edition-p-9781118675021)
  - [statsmodels - plot\_acf /
    plot\_pacf](https://www.statsmodels.org/stable/graphics.html)
