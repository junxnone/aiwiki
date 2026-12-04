-----

| Title     | ML Tasks TimeSeries Math WhiteNoiseRandomWalk          |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-03T02:59:46Z`                                 |
| Updated @ | `2026-12-04T03:51:39Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1210) |

-----

# 白噪声与随机游走

**白噪声**（white noise）和**随机游走**（random
walk）是时间序列里最基础的两个随机过程：前者是"完全不可预测的噪声"，后者是它的累加。几乎所有的模型都以它们为构件——ARIMA
的误差项是白噪声，"积分"（I）对应随机游走，金融价格常被近似为随机游走。理解它们，才能理解**平稳 /
非平稳、差分、残差诊断**等概念。数学背景见
[随机过程初步](https://junxnone.github.io/math/#/0067_概率论_随机过程初步)。

## 白噪声

序列 ${\\varepsilon\_t}$ 是白噪声，若满足：

$$ \\mathbb E\[\\varepsilon\_t\]=0,\\qquad
\\text{Var}(\\varepsilon\_t)=\\sigma^2,\\qquad
\\text{Cov}(\\varepsilon\_t,\\varepsilon\_s)=0\\ \\ (t\\neq s) $$

其中：

  - $\\varepsilon\_t$：时刻 $t$ 的随机扰动；
  - $\\mathbb E\[\\cdot\]$：期望，零均值表示没有系统偏移；
  - $\\sigma^2$：常数方差，不随时间变化；
  - $\\text{Cov}(\\varepsilon\_t,\\varepsilon\_s)=0$：不同时刻互不相关，**这是"白"的含义**——过去对未来没有线性预测力。

常见的两个强化版本：

| 名称              | 条件                                                    | 说明           |
| --------------- | ----------------------------------------------------- | ------------ |
| 弱白噪声            | 仅要求不相关                                                | 上式           |
| 独立同分布（i.i.d.）噪声 | 相互独立、同分布                                              | 比不相关更强       |
| 高斯白噪声           | $\\varepsilon\_t\\sim\\mathcal N(0,\\sigma^2)$ i.i.d. | 不相关 ⇔ 独立，最常用 |

"白"来自频域：白噪声的功率谱在所有频率上**均匀**（像白光包含所有颜色），见
[功率谱与周期图](1216_ML_Tasks_TimeSeries_Math_Spectrum.md)。

### 它在模型中的角色

  - **ARIMA/ETS 的误差项**：模型的目标就是把序列拆成"可预测结构 + 白噪声"；
  - **残差诊断**：模型拟合得好，残差应像白噪声（无自相关、零均值、方差稳定），见
    [残差诊断](1238_ML_Tasks_TimeSeries_Classical_Diagnostics.md)、[Ljung-Box
    白噪声检验](1215_ML_Tasks_TimeSeries_Math_ResidualTests.md)；
  - **不可预测的下限**：序列若本身就是白噪声，任何模型的最佳预测都是均值——这是预测误差的理论下界参照。

## 随机游走

对白噪声逐步累加得到随机游走：

$$ y\_t = y\_{t-1} + \\varepsilon\_t = y\_0 +
\\sum\_{i=1}^{t}\\varepsilon\_i $$

其中：

  - $y\_t$：时刻 $t$ 的值；$y\_0$：起点；
  - $\\varepsilon\_i$：白噪声增量，方差为 $\\sigma^2$；
  - $\\sum$：累加使得扰动的影响**永久保留**——没有"回归均值"的力量。

带漂移项（drift）的版本：$y\_t = \\delta + y\_{t-1}+\\varepsilon\_t$，其中 $\\delta$
是每步的平均增量。

### 关键性质

| 量         | 结果                                           | 含义                    |
| --------- | -------------------------------------------- | --------------------- |
| 均值        | $\\mathbb E\[y\_t\]=y\_0$                    | 无漂移时均值不变              |
| 方差        | $\\text{Var}(y\_t)=t,\\sigma^2$              | **随时间线性增大**，不平稳       |
| $h$ 步预测   | $\\hat y\_{t+h\\mid t}=y\_t$                 | 最优预测就是**最后一个值**（朴素预测） |
| $h$ 步预测方差 | $h,\\sigma^2$                                | 区间随 $h$ 一直变宽          |
| 差分        | $\\Delta y\_t=y\_t-y\_{t-1}=\\varepsilon\_t$ | 差分后是白噪声，平稳            |

表后说明：各行依次为统计量、结果和含义。最重要的是两点：**随机游走不平稳**（方差随时间发散），**一次差分即可平稳**——这正是 ARIMA
中"I"的来源，见
[数据差分与对数变换](1228_ML_Tasks_TimeSeries_Data_Transform.md)、[平稳性](1212_ML_Tasks_TimeSeries_Math_Stationarity.md)。

``` mermaid
flowchart LR
    W["白噪声 epsilon 平稳 不可预测"] -->|"累加 积分"| R["随机游走 y 非平稳 方差随 t 增大"]
    R -->|"一次差分"| W
```

图中：白噪声与随机游走通过**累加 /
差分**互相转换。结论：看到序列非平稳，先试一次差分，若差分后像白噪声，说明原序列接近随机游走，**最好的预测就是朴素预测**，见
[朴素 季节朴素 漂移基线](1233_ML_Tasks_TimeSeries_Classical_Baselines.md)。

## 模拟与观察

``` python
import numpy as np
rng = np.random.default_rng(0)
eps = rng.normal(0, 1, 1000)         # 高斯白噪声
rw  = np.cumsum(eps)                 # 随机游走
# 观察：eps 的 ACF 在所有滞后上都接近 0；rw 的 ACF 缓慢衰减、接近 1
from statsmodels.tsa.stattools import acf
print(acf(eps, nlags=5).round(2))    # [1.  -0.0 0.0 ...]
print(acf(rw,  nlags=5).round(2))    # [1.  0.99 0.99 ...]
```

随机游走的样本 ACF 缓慢衰减是**非平稳**的典型信号，见
[自协方差与自相关函数](1211_ML_Tasks_TimeSeries_Math_ACF.md)、[单位根检验
ADF 与 KPSS](1214_ML_Tasks_TimeSeries_Math_UnitRoot.md)。

## 随机游走 vs AR(1)

AR(1)：$y\_t=\\phi y\_{t-1}+\\varepsilon\_t$。当 $|\\phi|\<1$
时平稳，序列围绕均值波动；当 $\\phi=1$
时就是随机游走（**单位根**）。区分两者靠**单位根检验**，两者的预测行为也不同：

|      | 平稳 AR(1)，$|\\phi|\<1$ | 随机游走，$\\phi=1$ |
| ---- | --------------------- | -------------- |
| 长期预测 | 回归到均值                 | 保持最后一个值        |
| 预测方差 | 趋于上界                  | 线性增长           |
| 冲击影响 | 逐渐消失                  | 永久             |

## 现实中的例子与陷阱

  - **金融价格**常近似随机游走，因此"预测价格"困难；其**波动率**却可预测，见
    [金融波动率与风险](1201_ML_Tasks_TimeSeries_Scenario_Finance.md)；
  - **伪回归**：两条独立的随机游走做回归，常得到"显著"的相关与很高的 $R^2$（Granger &
    Newbold，1974）；因此非平稳序列间的回归要先差分或检验协整，见 [协整与
    VECM](1245_ML_Tasks_TimeSeries_Classical_Cointegration.md)；
  - **趋势平稳 vs 差分平稳**：确定性趋势 + 平稳噪声与随机游走加漂移在短样本上难以区分，影响应该"去趋势"还是"差分"。

## Reference

  - [Forecasting: Principles and Practice - Stationarity and
    differencing](https://otexts.com/fpp3/stationarity.html)
  - [Granger & Newbold, Spurious regressions in econometrics (Journal of
    Econometrics, 1974)](https://doi.org/10.1016/0304-4076%2874%2990034-7)
  - [经典统计时间序列模型](0604_ML_Tasks_TimeSeries_Classical.md)
