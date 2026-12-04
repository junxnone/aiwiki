-----

| Title     | ML Tasks TimeSeries Math KernelRegressionLOESS         |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-04T09:34:10Z`                                 |
| Updated @ | `2026-12-04T09:34:10Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1366) |

-----

# 非参数核回归与 LOESS

参数模型（线性、ARIMA）假设了函数形式。**非参数回归**让数据"自己决定形状"：在每个点附近，用邻近观测加权平均或局部拟合来估计趋势函数。**核回归**与
\*\*LOESS/LOWESS（局部加权回归）\*\*是最常用的两种，也是 **STL
分解的内核**、趋势估计、平滑与预测基线的基础。本文说明它们的原理、带宽选择、边界问题与在时序中的使用。分解应用见
[STL 季节分解](1230_ML_Tasks_TimeSeries_Data_STL.md)，非参数预测见 [非参数预测 核回归与
LOESS](1422_ML_Tasks_TimeSeries_Classical_NonparametricForecast.md)。

## 核回归（Nadaraya-Watson）

估计 $m(x)=\\mathbb E\[Y\\mid X=x\]$：

$$ \\hat
m\_h(x)=\\frac{\\sum\_{i=1}^{n}K\!\\bigl(\\frac{x-x\_i}{h}\\bigr),y\_i}{\\sum\_{i=1}^{n}K\!\\bigl(\\frac{x-x\_i}{h}\\bigr)}
$$

其中：

  - $K(\\cdot)$：核函数（高斯、Epanechnikov、三立方等），权重随距离衰减；
  - $h\>0$：**带宽**，决定平滑程度；
  - 这是对邻近观测的**加权平均**，权重和为 1。

对时间序列，$x$ 通常取时间 $t$，核回归即是**可变形状的移动平均**，见
[移动平均与加权平滑](1234_ML_Tasks_TimeSeries_Classical_MovingAverage.md)。

## 局部多项式与 LOESS

核回归在边界与曲率大处有偏差。**局部多项式回归**在每个点 $x\_0$ 附近，用加权最小二乘拟合一个低阶多项式：

$$ \\min\_{\\beta\_0,\\dots,\\beta\_p}\\
\\sum\_{i=1}^{n}K\!\\Bigl(\\frac{x\_i-x\_0}{h}\\Bigr)\\Bigl\[y\_i-\\sum\_{j=0}^{p}\\beta\_j(x\_i-x\_0)^{j}\\Bigr\]^{2},\\qquad
\\hat m(x\_0)=\\hat\\beta\_0 $$

其中 $p$ 为多项式阶数（$p=0$ 是核回归，$p=1$ 局部线性，$p=2$ 局部二次），拟合值取常数项
$\\hat\\beta\_0$。**LOESS**（Cleveland 1979/1988）是其一个流行实现：

| 特点                   | 说明                                              |
| -------------------- | ----------------------------------------------- |
| 邻域按**最近邻比例 span** 定义 | span $=\\alpha$ 表示每个点用最近的 $\\alpha n$ 个观测，自适应带宽 |
| 三立方核                 | $K(u)=(1-\\lvert u\\rvert^3)^3$                 |
| 局部线性或二次              | 减少边界偏差                                          |
| **稳健迭代（LOWESS）**     | 用残差大小重新加权，下调异常值权重                               |

``` mermaid
flowchart LR
    A["目标点 x0"] --> B["选 邻域 span 或 带宽 h"]
    B --> C["按距离给权重 核函数"]
    C --> D["加权最小二乘 局部多项式"]
    D --> E["取 x0 处的拟合值"]
    E --> F["对所有 x0 重复 得到 平滑曲线"]
```

图中：对每个目标点重复"取邻域-加权-局部拟合"。结论：LOESS 对每个点都拟合一个小回归，因此计算量大于全局回归，但形状灵活。

## 偏差-方差与带宽选择

带宽（或 span）是**最关键的超参数**：

| 带宽 | 偏差 | 方差 | 外观       |
| -- | -- | -- | -------- |
| 太小 | 小  | 大  | 过拟合，曲线抖动 |
| 太大 | 大  | 小  | 过平滑，丢失细节 |

选择方法：

| 方法             | 说明                                                                                      |
| -------------- | --------------------------------------------------------------------------------------- |
| **留一交叉验证**     | $\\text{CV}(h)=\\frac1n\\sum\_i\\bigl(y\_i-\\hat m\_h^{(-i)}(x\_i)\\bigr)^2$；线性平滑器有快速公式 |
| **AICc / GCV** | 对有效自由度惩罚                                                                                |
| 经验法则（plug-in）  | Silverman 类公式                                                                           |
| **时序注意**       | 相关误差会使交叉验证偏向**过小**带宽，需要块交叉验证或留出时间块                                                      |

线性平滑器 $\\hat{\\mathbf y}=S\_h\\mathbf y$ 的**有效自由度**为
$\\text{tr}(S\_h)$，用来在不同方法间公平比较复杂度。

## 在时间序列中的用途

| 用途         | 说明                                                                                     |
| ---------- | -------------------------------------------------------------------------------------- |
| **趋势估计**   | 对 $y\_t$ 关于 $t$ 做 LOESS 得到趋势，见 [趋势估计与去趋势](1389_ML_Tasks_TimeSeries_Data_Detrending.md) |
| **STL 分解** | 趋势与季节子序列平滑均用 LOESS，见 [STL 季节分解](1230_ML_Tasks_TimeSeries_Data_STL.md)                  |
| **非线性自回归** | 对 $y\_t$ 关于 $y\_{t-1},\\dots$ 做核回归（NAR），描述非线性动态                                        |
| **异方差建模**  | 对 $e\_t^2$ 做平滑估计条件方差                                                                   |
| **预测**     | 外推趋势（边界处不稳），或对多条相似窗口做核加权预测（类似 kNN）                                                     |
| **缺失插补**   | 用邻近点局部拟合                                                                               |

## 局限

  - **边界效应**：端点只有单侧数据，估计方差大；预测时恰好在边界，所以 LOESS **不适合直接外推**；
  - **维数灾难**：多维 $x$ 时需要的样本数急剧增加；
  - 对相关误差敏感（带宽选择、置信带）；
  - 计算成本 $O(n^2)$（朴素），可用 kd-tree/插值加速；
  - 无解析形式，解释性弱于参数模型。

## 实务建议

1.  做趋势/去趋势用 LOESS 或 STL，span 取覆盖若干季节周期；
2.  用稳健版本抵抗异常值，见 [异常值与突变点处理](1225_ML_Tasks_TimeSeries_Data_Outliers.md)；
3.  带宽用块交叉验证，不要用随机 K 折；
4.  预测起点处不要依赖端点估计；
5.  对比参数模型（线性趋势、多项式）检验非参数是否真有增益。

## Reference

  - [Cleveland, Robust Locally Weighted Regression and Smoothing
    Scatterplots
    (JASA, 1979)](https://doi.org/10.1080/01621459.1979.10481038)
  - [Fan & Gijbels, Local Polynomial Modelling and Its Applications
    (Chapman & Hall, 1996)](https://doi.org/10.1201/9780203748725)
  - [Cleveland, Grosse, Shyu, Local Regression Models (in Statistical
    Models in
    S, 1992)](https://www.routledge.com/Statistical-Models-in-S/Chambers-Hastie/p/book/9780412830402)
  - [Cleveland et al., STL (Journal of Official
    Statistics, 1990)](https://www.scb.se/contentassets/ca21efb41fee47d293bbee5bf7be7fb3/stl-a-seasonal-trend-decomposition-procedure-based-on-loess.pdf)
