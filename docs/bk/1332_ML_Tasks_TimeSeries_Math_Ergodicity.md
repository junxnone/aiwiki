-----

| Title     | ML Tasks TimeSeries Math Ergodicity                    |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-04T02:52:31Z`                                 |
| Updated @ | `2026-12-04T02:52:31Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1332) |

-----

# 遍历性与单条序列估计

统计推断想估计的是**总体**量：均值 $\\mu=\\mathbb E\[X\_t\]$、自协方差 $\\gamma(h)$
等，它们是对"所有可能的世界"取期望。但时间序列通常**只有一条**历史轨迹，没有第二个平行世界可以重复实验。\*\*遍历性（ergodicity）\*\*回答的就是：\*\*能不能用一条序列的时间平均，代替总体期望？\*\*如果不能，再长的单条数据也估不准。本文在
[平稳性 弱平稳与严平稳](1212_ML_Tasks_TimeSeries_Math_Stationarity.md)
的基础上，把遍历性、样本均值的方差、有效样本量、长期方差估计和块自助法讲清楚。

## 时间平均与总体平均

设序列 ${X\_t}$ 平稳，均值 $\\mu$。我们能算的是**时间平均**：

$$ \\bar X\_n=\\frac1n\\sum\_{t=1}^{n}X\_t,\\qquad \\text{想估计的是总体平均
}\\mu=\\mathbb E\[X\_t\] $$

其中 $n$ 为样本长度；$\\bar X\_n$ 由一条轨迹得到，$\\mu$ 是对"所有轨迹"取期望。

**遍历性**（对均值）：当 $n\\to\\infty$ 时 $\\bar
X\_n\\to\\mu$（均方意义或几乎必然）。满足它，单条长序列就"足够有代表性"。

``` mermaid
flowchart LR
    A["平稳"] --> B{"遍历吗"}
    B -- "是" --> C["时间平均 收敛 到 总体平均 单条序列够用"]
    B -- "否" --> D["时间平均 收敛到 随机变量 不同轨迹结果不同"]
```

图中：平稳只保证分布不随时间变，遍历性才保证时间平均收敛到总体均值。结论：**平稳 ≠ 遍历**，二者要分开检验。

## 平稳但不遍历的例子

令 $X\_t=A$ 对所有 $t$，其中 $A$ 是随机变量（如 $A\\sim\\mathcal N(0,1)$
在序列开始时抽取一次）。此序列严平稳（分布不随 $t$ 变），均值
$\\mu=0$。但每一条轨迹是常数 $A$，时间平均 $\\bar X\_n=A\\ne0$——**永远不收敛到
$\\mu$**。每条轨迹只携带"一个样本"的信息。

另一个例子：$X\_t=A\\cos(\\omega t)+B\\sin(\\omega t)$，$A,B$
为随机振幅且被一次抽定：平稳（协方差只依赖滞后），但时间平均给出的是**该轨迹的振幅**，不是总体性质。

## 均值遍历定理

对弱平稳序列，**均值遍历**（$\\bar X\_n\\to\\mu$ 的均方收敛）成立当且仅当：

$$ \\frac1n\\sum\_{h=0}^{n-1}\\gamma(h)\\ \\longrightarrow\\
0\\qquad(n\\to\\infty) $$

其中 $\\gamma(h)=\\text{Cov}(X\_t,X\_{t+h})$
为自协方差。**充分条件**：$\\gamma(h)\\to0$（相关性随距离衰减）。直觉：只要相隔足够远的观测近似不相关，一条长序列就等价于很多近似独立的"片段"。AR、MA、ARMA
平稳过程都满足；**常数随机变量、带随机相位振幅的周期过程**不满足。

## 样本均值的方差

有了遍历性，还需要知道估计的精度。弱平稳序列的样本均值方差为：

$$ \\text{Var}\\bigl(\\bar
X\_n\\bigr)=\\frac{1}{n}\\sum\_{h=-(n-1)}^{n-1}\\Bigl(1-\\frac{\\lvert
h\\rvert}{n}\\Bigr)\\gamma(h)\\ \\approx\\
\\frac{\\sigma\_{\\text{LR}}^{2}}{n},\\qquad
\\sigma\_{\\text{LR}}^{2}=\\sum\_{h=-\\infty}^{\\infty}\\gamma(h) $$

其中：

  - $\\gamma(h)$：滞后 $h$ 的自协方差，$\\gamma(0)=\\sigma^2$ 为方差；
  - $\\sigma\_{\\text{LR}}^{2}$：**长期方差**（long-run variance），也是谱密度在频率 0
    处的值（乘 $2\\pi$）；
  - 对独立同分布数据，$\\sigma\_{\\text{LR}}^2=\\sigma^2$，退化为熟悉的 $\\sigma^2/n$；
  - **正自相关**使
    $\\sigma\_{\\text{LR}}^2\>\\sigma^2$，均值估计比独立情形**更不准**；负自相关则相反。

由此定义**有效样本量**：

$$ n\_{\\text{eff}}=n,\\frac{\\sigma^{2}}{\\sigma\_{\\text{LR}}^{2}} $$

其中 $n\_{\\text{eff}}$ 表示"与这 $n$ 个相关观测等价的独立观测个数"。例：AR(1) 系数
$\\phi=0.9$，$\\sigma\_{\\text{LR}}^2/\\sigma^2=\\dfrac{1+\\phi}{1-\\phi}=19$，则
$n\_{\\text{eff}}=n/19$——1900 个点只相当于 100 个独立样本。

| $\\phi$（AR(1)） | $\\sigma\_{\\text{LR}}^2/\\sigma^2$ | $n=1000$ 的 $n\_{\\text{eff}}$ |
| -------------- | ----------------------------------- | ----------------------------- |
| 0              | 1                                   | 1000                          |
| 0.5            | 3                                   | 333                           |
| 0.9            | 19                                  | 53                            |
| 0.99           | 199                                 | 5                             |

表后说明：自相关越强，单条序列包含的独立信息越少；强持久性序列（如利率、长记忆过程）几乎无法精确估计均值，见
[长记忆与分数差分](1213_ML_Tasks_TimeSeries_Math_LongMemory.md)。

## 长期方差的估计

直接把样本自协方差全部相加会得到不一致估计（高滞后噪声大）。常用**核估计（HAC，Newey-West）**：

$$
\\hat\\sigma\_{\\text{LR}}^{2}=\\hat\\gamma(0)+2\\sum\_{h=1}^{M}w\!\\Bigl(\\frac{h}{M}\\Bigr)\\hat\\gamma(h),\\qquad
w(u)=1-u\\ \\ (0\\le u\\le1) $$

其中 $\\hat\\gamma(h)$ 为样本自协方差，$M$ 为带宽（截断滞后，随 $n$ 缓慢增长，如 $M\\approx
n^{1/3}$），$w$ 为 Bartlett 权重，保证估计非负。HAC 标准误用于回归、检验里**修正自相关与异方差**，见
[序列相关与异方差检验](1333_ML_Tasks_TimeSeries_Math_SerialCorrelationTests.md)。

## 块自助法：不假设模型的区间

时间序列不能做普通 bootstrap（会破坏相关性）。**移动块自助（moving block bootstrap）**：把序列切成长度
$b$ 的重叠块，对块有放回抽样并拼接，保留块内相关性；块长选 $b\\approx
n^{1/3}$。用重抽样得到统计量（均值、回归系数、预测）的分布与置信区间，常配合
[共形预测与预测区间校准](1251_ML_Tasks_TimeSeries_Classical_Conformal.md) 或
[合成数据与数据增强](1292_ML_Tasks_TimeSeries_Generative_SyntheticData.md)
使用。

## 对预测与建模的意义

| 场景                   | 遍历性/有效样本量的含义                                                                                           |
| -------------------- | ------------------------------------------------------------------------------------------------------ |
| 估计均值、方差              | 精度由 $n\_{\\text{eff}}$ 而非 $n$ 决定                                                                       |
| 做假设检验、算置信区间          | 要用 HAC 标准误或块自助，不能用 i.i.d. 公式                                                                           |
| 训练/验证划分              | 相邻窗口高度相关，验证样本的独立信息远少于样本数，见 [时序交叉验证与泄漏](1254_ML_Tasks_TimeSeries_ML_TimeSeriesCV.md)                    |
| 模型比较                 | 误差序列自相关，用 DM 检验的长期方差，见 [基线对比与显著性检验 Diebold-Mariano](1315_ML_Tasks_TimeSeries_Eval_SignificanceTest.md) |
| 非遍历数据（如结构性改变、不同"状态"） | 不同时段不能合并估计，需分段或建模状态，见 [异常值与突变点处理](1225_ML_Tasks_TimeSeries_Data_Outliers.md)                           |
| 面板/多序列               | 每条序列是一个独立样本，**用序列间平均**代替时间平均，是缓解非遍历的办法                                                                 |

## 代码

``` python
import numpy as np
from statsmodels.tsa.stattools import acf

def long_run_var(x, M=None):
    x = np.asarray(x, float); n = len(x)
    M = M or int(n ** (1 / 3))
    g = acf(x, nlags=M, fft=True, adjusted=False) * x.var()
    w = 1 - np.arange(1, M + 1) / (M + 1)
    return g[0] + 2 * np.sum(w * g[1:])

def n_eff(x):
    return len(x) * np.var(x) / long_run_var(x)

def block_bootstrap_mean(x, b=None, B=2000, seed=0):
    rng = np.random.default_rng(seed); n = len(x); b = b or int(n ** (1 / 3))
    k = int(np.ceil(n / b)); means = []
    for _ in range(B):
        starts = rng.integers(0, n - b + 1, k)
        means.append(np.concatenate([x[s:s + b] for s in starts])[:n].mean())
    return np.percentile(means, [2.5, 97.5])

# AR(1) phi=0.9 的例子
rng = np.random.default_rng(0); e = rng.normal(size=5000); x = np.zeros(5000)
for t in range(1, 5000): x[t] = 0.9 * x[t - 1] + e[t]
print(n_eff(x), block_bootstrap_mean(x))
```

## 实务建议

1.  报告任何由单条序列得到的均值/相关系数时，**同时给出基于 HAC 或块自助的区间**；
2.  先检查是否有**结构突变、状态切换**，它们会让序列"不遍历"，见 [单位根检验 ADF 与
    KPSS](1214_ML_Tasks_TimeSeries_Math_UnitRoot.md)；
3.  强持久序列（$\\phi\\to1$）的统计结论要打折，必要时差分后分析，见 [平稳性
    弱平稳与严平稳](1212_ML_Tasks_TimeSeries_Math_Stationarity.md)；
4.  评估预测误差时，用有效样本量衡量显著性；
5.  数据不足时，考虑**多序列联合**（全局模型）借力，见
    [全局模型与局部模型](1255_ML_Tasks_TimeSeries_ML_GlobalLocal.md)。

## Reference

  - [Hamilton, Time Series Analysis, Ch. 7 Asymptotic Distribution
    Theory
    (Princeton, 1994)](https://press.princeton.edu/books/hardcover/9780691042893/time-series-analysis)
  - [Newey & West, A Simple, Positive Semi-Definite, Heteroskedasticity
    and Autocorrelation Consistent Covariance Matrix
    (Econometrica, 1987)](https://doi.org/10.2307/1913610)
  - [Künsch, The Jackknife and the Bootstrap for General Stationary
    Observations (Annals of
    Statistics, 1989)](https://doi.org/10.1214/aos/1176347265)
  - [Brockwell & Davis, Introduction to Time Series and Forecasting,
    Ch. 2 (Springer)](https://doi.org/10.1007/b97391)
