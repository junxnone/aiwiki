-----

| Title     | ML Tasks TimeSeries Classical ARMA                     |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-03T03:25:24Z`                                 |
| Updated @ | `2026-12-03T03:25:24Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1235) |

-----

# AR MA ARMA 的识别与估计

**ARMA**（自回归移动平均）是平稳时间序列最经典的参数模型：当前值由**过去的值**（AR 部分）和**过去的噪声**（MA
部分）线性组合而成。它是 ARIMA、SARIMA 的核心。本文讲清三件事：模型长什么样、如何**识别**阶数
$(p,q)$、如何**估计**参数。完整的差分版本见
[ARIMA](0624_ML_Tasks_TimeSeries_Classical_ARIMA.md)。

## 模型定义

设 $\\varepsilon\_t$ 为白噪声（见
[白噪声与随机游走](1210_ML_Tasks_TimeSeries_Math_WhiteNoiseRandomWalk.md)），$B$
为滞后算子。

**AR($p$)**：$y\_t=c+\\phi\_1y\_{t-1}+\\cdots+\\phi\_py\_{t-p}+\\varepsilon\_t$

**MA($q$)**：$y\_t=\\mu+\\varepsilon\_t+\\theta\_1\\varepsilon\_{t-1}+\\cdots+\\theta\_q\\varepsilon\_{t-q}$

**ARMA($p,q$)**：

$$ \\phi(B),(y\_t-\\mu)=\\theta(B),\\varepsilon\_t,\\qquad
\\phi(B)=1-\\sum\_{i=1}^{p}\\phi\_iB^i,\\quad
\\theta(B)=1+\\sum\_{j=1}^{q}\\theta\_jB^j $$

其中：

  - $\\phi\_i$：AR 系数，描述对**过去观测**的依赖；$p$ 为 AR 阶数；
  - $\\theta\_j$：MA 系数，描述对**过去冲击**的依赖；$q$ 为 MA 阶数；
  - $\\mu$：序列均值；$\\varepsilon\_t\\sim WN(0,\\sigma^2)$；
  - $\\phi(B)$、$\\theta(B)$：AR 与 MA 多项式。

**平稳性**要求 $\\phi(z)=0$ 的所有根**在单位圆外**；**可逆性**要求 $\\theta(z)=0$
的所有根在单位圆外（保证 MA 可写成无限 AR，估计唯一）。

| 模型                | 记忆特征          | 例子      |
| ----------------- | ------------- | ------- |
| AR(1)，$\\phi=0.8$ | 冲击指数衰减，影响持续较久 | 温度、库存水平 |
| MA(1)             | 冲击只影响当期与下一期   | 短暂的促销余波 |
| ARMA(1,1)         | 两者结合，用更少参数刻画  | 经济序列    |

## 识别：用 ACF 与 PACF 定阶

自相关函数（ACF）与偏自相关函数（PACF）的**截尾 / 拖尾**形态给出初步阶数，见
[自协方差与自相关函数](1211_ML_Tasks_TimeSeries_Math_ACF.md)：

| 模型          | ACF           | PACF         |
| ----------- | ------------- | ------------ |
| AR($p$)     | 拖尾（指数衰减或阻尼振荡） | $p$ 阶后**截尾** |
| MA($q$)     | $q$ 阶后**截尾**  | 拖尾           |
| ARMA($p,q$) | 拖尾            | 拖尾           |

表后说明：先看哪个函数"断崖式"截尾，另一个拖尾；两者都拖尾则是混合模型，需要用信息准则比较多个候选，见 [模型定阶 ACF PACF
与信息准则](1237_ML_Tasks_TimeSeries_Classical_OrderSelection.md)。

``` mermaid
flowchart TD
    A["平稳序列"] --> B["画 ACF 与 PACF"]
    B --> C{"PACF 截尾 ACF 拖尾"}
    C -->|"是"| D["AR p 由 PACF 截尾位置定 p"]
    B --> E{"ACF 截尾 PACF 拖尾"}
    E -->|"是"| F["MA q 由 ACF 截尾位置定 q"]
    B --> G{"两者都拖尾"}
    G -->|"是"| H["ARMA 候选集 p 0到3 q 0到3 用 AIC BIC 选"]
```

图中：自动流程——根据 ACF/PACF 形态判断模型类型；两者都拖尾时枚举候选并用信息准则挑选。注意这只是**起点**，最终需要残差检验，见
[残差诊断](1238_ML_Tasks_TimeSeries_Classical_Diagnostics.md)。

## 估计

| 方法              | 原理                            | 说明                      |
| --------------- | ----------------------------- | ----------------------- |
| Yule-Walker     | 用样本自协方差解 AR 系数的线性方程组          | 仅 AR；快、保证平稳；小样本偏差较大     |
| 条件最小二乘（CLS）     | 把前几个观测当已知，最小化残差平方和            | AR 即线性回归（闭式解）；含 MA 为非线性 |
| **最大似然（MLE）**   | 最大化（高斯）似然，用状态空间 + Kalman 滤波计算 | 统计性质最好；非凸，需要初始值         |
| 矩估计             | 匹配理论与样本的矩                     | 简单，效率较低                 |
| Hannan-Rissanen | 先高阶 AR 估计残差，再回归               | ARMA 的快速初值              |

对 AR($p$)，Yule-Walker 方程为

$$
\\begin{pmatrix}\\hat\\gamma\_0&\\hat\\gamma\_1&\\cdots&\\hat\\gamma\_{p-1}\\
\\hat\\gamma\_1&\\hat\\gamma\_0&\\cdots&\\hat\\gamma\_{p-2}\\
\\vdots&&\\ddots&\\vdots\\
\\hat\\gamma\_{p-1}&\\cdots&\\hat\\gamma\_1&\\hat\\gamma\_0\\end{pmatrix}
\\begin{pmatrix}\\phi\_1\\ \\phi\_2\\ \\vdots\\ \\phi\_p\\end{pmatrix}=
\\begin{pmatrix}\\hat\\gamma\_1\\ \\hat\\gamma\_2\\ \\vdots\\
\\hat\\gamma\_p\\end{pmatrix} $$

其中 $\\hat\\gamma\_k$ 是样本自协方差（见
[自协方差与自相关函数](1211_ML_Tasks_TimeSeries_Math_ACF.md)），$\\phi\_i$
为待求 AR 系数。含 MA 项时无法写成线性方程，用 MLE，其似然通过**预测误差分解**得到，即把序列写成状态空间形式用 Kalman
滤波递推，见 [状态空间与 Kalman
滤波预测](1243_ML_Tasks_TimeSeries_Classical_StateSpace.md)。

## 代码

``` python
import statsmodels.api as sm
from statsmodels.tsa.arima.model import ARIMA

# ARMA(2,1) = ARIMA(p=2, d=0, q=1)（序列需已平稳）
res = ARIMA(y, order=(2, 0, 1), trend="c").fit()
print(res.summary())                       # 系数、标准误、AIC/BIC、Ljung-Box 检验
fc = res.get_forecast(steps=24)
print(fc.predicted_mean, fc.conf_int(alpha=0.2))        # 点预测与 80% 区间

# 自动选阶（pmdarima）
import pmdarima as pm
auto = pm.auto_arima(y, d=0, seasonal=False, information_criterion="aic", stepwise=True)
print(auto.order)
```

## 预测

AR(1) 的 $h$ 步预测随 $h$ 增大**指数回归到均值**：

$$ \\hat y\_{T+h\\mid T}=\\mu+\\phi^{h}(y\_T-\\mu) $$

其中 $\\phi$ 为 AR(1) 系数（$\\lvert\\phi\\rvert\<1$），$h$ 为预测步长，$y\_T-\\mu$
是最近值偏离均值的量。偏离按 $\\phi^h$ 衰减，**长期预测收敛于均值**。MA($q$) 在超过 $q$
步后预测恒为均值；ARMA 兼具两者。

## 实务要点

1.  **先保证平稳**：非平稳要先差分（即 ARIMA 的 $d$），见
    [平稳性](1212_ML_Tasks_TimeSeries_Math_Stationarity.md)、[单位根检验
    ADF 与 KPSS](1214_ML_Tasks_TimeSeries_Math_UnitRoot.md)；
2.  **简约原则**：阶数越高越易过拟合，通常 $p,q\\le 3$；
3.  **参数冗余**：AR 与 MA 多项式有公共因子时（如 ARMA(1,1) 中 $\\phi=-\\theta$）模型退化；
4.  **均值与趋势项**：`trend="c"`（常数）、`"n"`（无）、`"t"`（线性趋势）要与数据匹配；
5.  **残差应像白噪声**，否则增加阶数或季节项，见
    [残差诊断](1238_ML_Tasks_TimeSeries_Classical_Diagnostics.md)、[Ljung-Box
    白噪声检验](1215_ML_Tasks_TimeSeries_Math_ResidualTests.md)；
6.  **季节序列**用 SARIMA，见 [SARIMA 与
    SARIMAX](1236_ML_Tasks_TimeSeries_Classical_SARIMA.md)；
7.  **外生变量**用 ARIMAX/SARIMAX；
8.  大批量序列时，用 `statsforecast` 的 AutoARIMA 更快，见 [statsforecast 与
    NeuralForecast](1320_ML_Tasks_TimeSeries_Tools_Nixtla.md)。

## Reference

  - [Box, Jenkins, Reinsel, Time Series Analysis: Forecasting and
    Control (5th
    ed.)](https://www.wiley.com/en-us/Time+Series+Analysis%3A+Forecasting+and+Control%2C+5th+Edition-p-9781118675021)
  - [Forecasting: Principles and Practice - Non-seasonal ARIMA
    models](https://otexts.com/fpp3/non-seasonal-arima.html)
  - [statsmodels -
    ARIMA](https://www.statsmodels.org/stable/generated/statsmodels.tsa.arima.model.ARIMA.html)
