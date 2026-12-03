-----

| Title     | ML Tasks TimeSeries Data Transform                     |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-03T03:19:05Z`                                 |
| Updated @ | `2026-12-03T03:19:05Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1228) |

-----

# 差分与对数变换 Box-Cox

经典统计模型（ARMA/ETS）要求序列**平稳、方差稳定**；机器学习模型也更容易学习"变化量"而不是"水平值"。**变换**（transformation）就是在建模之前把序列整理成更易建模的形式：**差分**去趋势与季节，**对数/Box-Cox**稳定方差，预测后再**逆变换**回原尺度。平稳性背景见
[平稳性](1212_ML_Tasks_TimeSeries_Math_Stationarity.md)。

## 差分

| 操作   | 公式                                             | 作用                                                              |
| ---- | ---------------------------------------------- | --------------------------------------------------------------- |
| 一阶差分 | $\\Delta y\_t=y\_t-y\_{t-1}$                   | 去除线性趋势、随机游走的单位根                                                 |
| 二阶差分 | $\\Delta^2 y\_t=\\Delta y\_t-\\Delta y\_{t-1}$ | 去除二次趋势（很少需要）                                                    |
| 季节差分 | $\\Delta\_m y\_t=y\_t-y\_{t-m}$                | 去除周期为 $m$ 的季节性                                                  |
| 分数差分 | $(1-B)^d y\_t$，$0\<d\<1$                       | 保留长记忆，见 [长记忆与分数差分](1213_ML_Tasks_TimeSeries_Math_LongMemory.md) |

其中 $B$ 是滞后算子（$By\_t=y\_{t-1}$），$m$ 是季节周期（月度数据 12，小时数据
24）。差分次数的选择：**先做季节差分**再判断是否需要一阶差分，用 [单位根检验
ADF 与 KPSS](1214_ML_Tasks_TimeSeries_Math_UnitRoot.md)
确认，**够用即可**——过度差分会引入负自相关、放大噪声方差。

``` python
import pandas as pd
d1 = y.diff()                          # 一阶差分，首个值为 NaN
ds = y.diff(24)                        # 季节差分（周期 24）
dd = y.diff(24).diff()                 # 先季节后一阶
# 逆变换：预测差分后累加回水平值
y_hat = last_value + dhat.cumsum()     # 一阶差分的还原
```

**逆差分**要用**预测起点的真实水平值**作为累加起点；多步预测的区间也要对应累加（方差会累积），见
[白噪声与随机游走](1210_ML_Tasks_TimeSeries_Math_WhiteNoiseRandomWalk.md)。ARIMA
中的"I"就是内置的差分，见 [ARIMA](0624_ML_Tasks_TimeSeries_Classical_ARIMA.md)。

## 稳定方差：对数与幂变换

很多序列的波动随水平增大（乘法季节性）：销量越高，涨落越大。此时变换使方差近似恒定：

| 变换           | 公式                             | 适用                            |
| ------------ | ------------------------------ | ----------------------------- |
| 对数           | $w\_t=\\ln y\_t$（要求 $y\_t\>0$） | 波动与水平成比例；使乘法关系变加法             |
| $\\log(1+y)$ | $w\_t=\\ln(1+y\_t)$            | 含零值的计数/销量                     |
| 平方根          | $w\_t=\\sqrt{y\_t}$            | 计数数据（泊松）方差稳定                  |
| **Box-Cox**  | 见下                             | 把对数、平方根统一，参数 $\\lambda$ 由数据决定 |
| Yeo-Johnson  | Box-Cox 的推广，支持负值               | 含负值的序列                        |

**Box-Cox 变换**：

$$ w\_t=\\begin{cases}\\dfrac{y\_t^{\\lambda}-1}{\\lambda}, &
\\lambda\\neq 0\\\[2mm\] \\ln y\_t, & \\lambda=0\\end{cases} $$

其中：

  - $y\_t\>0$：原始观测；$w\_t$：变换后的值；
  - $\\lambda$：变换参数：$\\lambda=1$ 近似不变换（仅平移），$\\lambda=0.5$
    类似平方根，$\\lambda=0$ 为对数，$\\lambda=-1$ 为倒数；
  - $\\lambda$ 通过最大化对数似然，或使方差最稳定（Guerrero 方法）估计。

<!-- end list -->

``` python
import numpy as np
from scipy import stats
from sklearn.preprocessing import PowerTransformer

w, lam = stats.boxcox(y[y > 0])                          # 估计 lambda
y_back = stats.inv_boxcox(w, lam)                        # 逆变换

pt = PowerTransformer(method="yeo-johnson", standardize=False)   # 支持零和负值
w2 = pt.fit_transform(y.values.reshape(-1, 1))
w3 = np.log1p(y); y3 = np.expm1(w3)                      # 对数 + 逆变换
```

## 逆变换的偏差问题

对数尺度上预测的是**条件均值的对数**，直接 $\\exp$ 回去得到的是原尺度上的**中位数**，而不是均值：

$$ \\mathbb
E\[y\_t\]=\\exp\!\\left(\\mu\_w+\\tfrac12\\sigma\_w^2\\right)\\ \\
\\text{（对数正态）},\\qquad \\text{median}(y\_t)=\\exp(\\mu\_w) $$

其中：

  - $\\mu\_w$：变换后尺度上的预测均值；$\\sigma\_w^2$：变换后预测方差；
  - 对数正态下均值比中位数大 $\\exp(\\sigma\_w^2/2)$ 倍；
  - **点预测要中位数还是均值**取决于目标；**分位数预测**可以直接逆变换（单调变换保持分位数），这是对数变换做概率区间的好处，见
    [点预测与概率预测的区别](1196_ML_Tasks_TimeSeries_Intro_ProbForecast.md)。

## 在不同模型中的使用

| 模型        | 建议                                                                                                                     |
| --------- | ---------------------------------------------------------------------------------------------------------------------- |
| ARIMA/ETS | 先 Box-Cox/对数稳定方差，再用模型内差分；预测后逆变换，见 [简单 Holt Holt-Winters 指数平滑与 ETS](1239_ML_Tasks_TimeSeries_Classical_ExpSmoothing.md) |
| GBDT      | 对**目标**取对数或做差分/比值，可缓解不会外推的问题，见 [树模型为何不会外推](1256_ML_Tasks_TimeSeries_ML_Extrapolation.md)                               |
| 深度模型      | 实例归一化（RevIN）更常用，见 [RevIN 可逆实例归一化](1229_ML_Tasks_TimeSeries_Data_RevIN.md)                                              |
| 间歇需求      | 不建议对数（零值多），用 Tweedie 或 Croston，见 [间歇需求 Croston 与 TSB](1248_ML_Tasks_TimeSeries_Classical_Croston.md)                   |

目标变换还有两种常用形式：**差分目标**（预测 $y\_{t+h}-y\_t$，再加回 $y\_t$）和**比率目标**（预测
$y\_{t+h}/\\bar y\_{t-6:t}$，对尺度差异大的多序列有效）。

## 注意事项

1.  **变换参数只用训练集估计**（$\\lambda$、均值、方差），再应用到验证/测试集，见
    [数据泄漏与前视偏差](1227_ML_Tasks_TimeSeries_Data_Leakage.md)；
2.  **评估要在原尺度上进行**（先逆变换再算 MAE/MAPE），否则不同变换的指标不可比，见 [MAE MSE RMSE
    与尺度问题](1310_ML_Tasks_TimeSeries_Metrics_MAEMSE.md)；
3.  对数要求正值；`log1p` 处理零；负值用 Yeo-Johnson 或平移；
4.  差分会放大噪声，且丢失水平信息，需要时保留原水平作为特征；
5.  变换后做残差诊断，见
    [残差诊断](1238_ML_Tasks_TimeSeries_Classical_Diagnostics.md)；
6.  变换不是万能药：季节与趋势明显时先分解，见 [季节 趋势分解
    STL](1230_ML_Tasks_TimeSeries_Data_STL.md)。

## Reference

  - [Box & Cox, An analysis of transformations (JRSS
    B, 1964)](https://doi.org/10.1111/j.2517-6161.1964.tb00553.x)
  - [Forecasting: Principles and Practice - Transformations and
    adjustments](https://otexts.com/fpp3/transformations.html)
  - [scikit-learn -
    PowerTransformer](https://scikit-learn.org/stable/modules/generated/sklearn.preprocessing.PowerTransformer.html)
