-----

| Title     | ML Tasks TimeSeries Math BlockBootstrap                |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-04T09:33:48Z`                                 |
| Updated @ | `2026-12-04T09:33:48Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1362) |

-----

# 块自助法与时序自助法

**自助法（bootstrap）**通过对数据重抽样来估计统计量的分布，不依赖分布假设。对独立同分布数据，直接有放回抽样即可；但时间序列**有相关结构**，逐点重抽样会破坏它，得到错误的方差。本文系统介绍时序自助法：**移动块、平稳块、环形块、残差自助、sieve
自助、wild 自助**，以及块长选择、区间构造和在预测中的应用。基础概念和对样本均值方差的讨论见
[遍历性与单条序列估计](1332_ML_Tasks_TimeSeries_Math_Ergodicity.md)。

## 为什么不能直接重抽样

对相关序列，样本均值的方差为 $\\sigma\_{\\text{LR}}^{2}/n$（长期方差），而逐点重抽样得到的是
$\\sigma^2/n$。正相关时后者**低估不确定性**，区间偏窄、检验过度拒绝。自助法必须**保留依赖结构**。

``` mermaid
flowchart TD
    A["时间序列 自助法"] --> B["基于块 不假设模型"]
    A --> C["基于模型 假设 参数 或 sieve"]
    A --> D["频域 自助"]
    B --> B1["移动块 MBB"]
    B --> B2["环形块 CBB"]
    B --> B3["平稳块 SB 随机块长"]
    C --> C1["残差自助 ARMA GARCH"]
    C --> C2["Sieve AR 自助"]
    C --> C3["Wild 自助 异方差"]
```

图中：块方法不依赖模型，模型方法效率更高但依赖设定。结论：**无法确定模型时用块自助；有可靠模型时用残差/Sieve 自助。**

## 块自助

### 移动块自助（MBB）

把长度 $n$ 的序列切成所有**重叠**的长度 $b$ 的块（共 $n-b+1$ 块），有放回抽取 $\\lceil n/b\\rceil$
个块，拼接并截断到长度 $n$。块内依赖得以保留，块间视为独立。**局限**：块边界处出现"人为跳变"，且序列两端的点被选中的概率偏低。

### 环形块自助（CBB）

把序列首尾相接成环，再取块，使每个点被选中的概率相同，消除端点偏差。

### 平稳块自助（SB）

块长取随机变量（几何分布，均值 $1/p$），使重抽样序列**本身是平稳的**；对块长选择更不敏感。

### 块长选择

块长 $b$ 在**偏差**（太短破坏依赖）与**方差**（太长有效块数少）之间折中。理论最优阶：

$$ b\_{\\text{opt}}\\propto n^{1/3}\\ \\
(\\text{估计方差、偏差})\\quad\\text{或}\\quad n^{1/4}\\
(\\text{单侧区间等}) $$

其中 $n$ 为样本量；比例常数取决于序列的自相关强度。实务中常用 Politis-White 的自动选择，或取 $b\\approx
n^{1/3}$ 起步再做敏感性分析。

| 方法  | 块长 | 优点          | 缺点        |
| --- | -- | ----------- | --------- |
| MBB | 固定 | 直观          | 端点偏差，块长敏感 |
| CBB | 固定 | 去端点偏差       | 同上        |
| SB  | 随机 | 重抽样序列平稳，较稳健 | 随机性略增方差   |

## 基于模型的自助

| 方法           | 做法                                  | 适用                 |
| ------------ | ----------------------------------- | ------------------ |
| **残差自助**     | 拟合 ARMA/ETS 等，对**残差**有放回抽样，再递推生成新序列 | 模型设定正确，残差近似 i.i.d. |
| **Sieve 自助** | 用 AR($p$) 逼近（$p$ 随 $n$ 增长），对残差重抽样   | 线性过程，不需要严格设定       |
| **Wild 自助**  | 残差乘以均值 0、方差 1 的随机权重（如 Rademacher）   | **异方差**回归/预测       |
| **GARCH 自助** | 对标准化残差重抽样，用 GARCH 递推生成              | 波动聚集的收益序列          |
| **频域自助**     | 对周期图的渐近独立性重抽样                       | 谱相关量               |

## 时间序列预测中的使用

| 目的             | 做法                                                                                                     |
| -------------- | ------------------------------------------------------------------------------------------------------ |
| **预测区间**       | 用残差自助模拟未来 $H$ 步路径，取各步分位数，见 [预测区间的 bootstrap](1421_ML_Tasks_TimeSeries_Classical_BootstrapIntervals.md) |
| **参数不确定性**     | 对序列自助后重新估计模型，得到参数分布（置信区间）                                                                              |
| **bagging 预测** | STL 分解后对残差块自助，生成多条序列各自预测再平均（Bergmeir 等）                                                                |
| **数据增强**       | 生成合成训练序列，见 [合成数据与数据增强](1292_ML_Tasks_TimeSeries_Generative_SyntheticData.md)                           |
| **检验的 p 值**    | 在原假设下重抽样，如检验季节性、方差比                                                                                    |
| **模型比较**       | 对预测误差差序列自助，替代 DM 检验的渐近近似                                                                               |

## 注意事项

1.  块长对结果影响大，务必做敏感性分析；
2.  序列**非平稳**（趋势、季节）时，先去趋势/季节再对残差自助，再加回；
3.  块自助的小样本区间覆盖率往往**偏低**，必要时用更长序列或更精细方法（如 studentized bootstrap）；
4.  多步预测路径要**保持路径的依赖**（对残差块抽样，或用模型递推），不能逐步独立重抽；
5.  评估用滚动起点，见 [滚动起点回测 expanding
    rolling](1314_ML_Tasks_TimeSeries_Eval_Backtesting.md)。

## Reference

  - [Künsch, The Jackknife and the Bootstrap for General Stationary
    Observations (Annals of
    Statistics, 1989)](https://doi.org/10.1214/aos/1176347265)
  - [Politis & Romano, The Stationary Bootstrap
    (JASA, 1994)](https://doi.org/10.1080/01621459.1994.10476870)
  - [Politis & White, Automatic Block-Length Selection for the Dependent
    Bootstrap (Econometric
    Reviews, 2004)](https://doi.org/10.1081/ETC-120028836)
  - [Bühlmann, Sieve bootstrap for time series
    (Bernoulli, 1997)](https://doi.org/10.2307/3318584)
  - [Bergmeir, Hyndman, Benítez, Bagging exponential smoothing methods
    using STL decomposition and Box-Cox transformation
    (IJF, 2016)](https://doi.org/10.1016/j.ijforecast.2015.07.002)
