-----

| Title     | ML Tasks TimeSeries Classical ARFIMA                   |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-04T10:07:45Z`                                 |
| Updated @ | `2026-12-04T10:07:45Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1416) |

-----

# ARFIMA 分数整合

标准 ARIMA 中差分阶数 $d$ 只能是**整数**：$d=0$（平稳，自相关指数衰减）或
$d=1$（单位根，冲击永久）。但很多序列（波动率、利率、网络流量、水文、气温）呈现**长记忆**：自相关**极缓慢（幂律）衰减**，既不是短记忆的平稳序列，也不像随机游走。**ARFIMA（分数整合
ARMA）**允许 $d$ 为**分数**，在 0 与 1 之间连续地刻画记忆强度。概念见
[长记忆与分数差分](1213_ML_Tasks_TimeSeries_Math_LongMemory.md)；本文聚焦
**ARFIMA 的模型、估计、预测与检验**。

## 分数差分算子

分数差分 $(1-B)^{d}$ 由二项级数定义：

$$ (1-B)^{d}=\\sum\_{k=0}^{\\infty}\\pi\_k,B^{k},\\qquad
\\pi\_k=\\frac{\\Gamma(k-d)}{\\Gamma(k+1)\\Gamma(-d)}=\\prod\_{i=1}^{k}\\frac{i-1-d}{i}
$$

其中 $\\Gamma$ 为伽马函数，$\\pi\_0=1$。权重 $\\pi\_k$ **缓慢衰减**（$\\pi\_k\\sim
k^{-d-1}$），意味着当前值依赖**很远的过去**。当 $d=1$ 时 $\\pi\_1=-1$，$\\pi\_k=0\\
(k\\ge2)$，退化为一阶差分。

## ARFIMA($p,d,q$)

$$ \\phi(B),(1-B)^{d},(y\_t-\\mu)=\\theta(B),\\varepsilon\_t $$

其中 $\\phi(B),\\theta(B)$ 为 AR/MA 多项式（描述**短记忆**），$d\\in(-0.5,0.5)$
控制**长记忆**。

| $d$ 取值               | 性质                                              |
| -------------------- | ----------------------------------------------- |
| $d\<0$（$-0.5\<d\<0$） | **反持久（anti-persistent）**，自相关为负，过度差分的症状          |
| $d=0$                | 短记忆 ARMA，自相关指数衰减                                |
| $0\<d\<0.5$          | **平稳长记忆**，自相关幂律衰减 $\\rho(k)\\sim k^{2d-1}$，不可求和 |
| $0.5\\le d\<1$       | **非平稳但均值回复**（冲击逐渐消散但极慢）                         |
| $d=1$                | 单位根                                             |

**Hurst 指数联系**：$H=d+1/2$。$H\>0.5$ 持久，$H\<0.5$ 反持久，$H=0.5$ 白噪声。

``` mermaid
flowchart TD
    A["序列 自相关衰减慢"] --> B["估计 d"]
    B --> C{"d 的范围"}
    C -- "0 到 0.5" --> D["平稳长记忆 用 ARFIMA 直接建模"]
    C -- "0.5 到 1" --> E["非平稳 均值回复 对 序列 分数差分 d 减 0.5 再建模"]
    C -- "接近 1" --> F["单位根 一阶差分"]
    C -- "接近 0" --> G["短记忆 ARMA"]
```

图中：按 $d$ 的估计值选择处理方式。结论：ARFIMA 填补了"整数差分"的空缺：**既不过度差分，也不遗漏长记忆**。

## 估计

| 方法                              | 说明                                                                                                                     |
| ------------------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| **GPH（Geweke-Porter-Hudak）半参数** | 对低频周期图做对数回归：$\\ln I(\\omega\_j)=c-d\\ln\\bigl(4\\sin^2(\\omega\_j/2)\\bigr)+u\_j$，斜率估 $d$；只用最低 $m\\approx T^{0.5}$ 个频率 |
| **局部 Whittle（Robinson）**        | 在谱的低频局部极大化 Whittle 似然，更有效，渐近正态                                                                                         |
| **精确极大似然（Sowell）**              | 用 ARFIMA 的自协方差，需要 $O(T^3)$ 或 Durbin-Levinson 的 $O(T^2)$                                                                |
| **近似 MLE / Whittle 全谱**         | 快，适合长序列                                                                                                                |
| **R/S、DFA、小波方差**                | 估 Hurst 指数的非参数法，见 [小波变换与多分辨率分析](1368_ML_Tasks_TimeSeries_Math_Wavelet.md)                                              |
| 贝叶斯                             | MCMC                                                                                                                   |

半参数方法只需要谱在**零频率附近**的行为，对短记忆部分的设定稳健，但带宽选择影响大；全参数方法效率高，但对 $p,q$ 设定敏感。

## 预测

利用**无穷 AR
表示**：$\\pi(B)(y\_t-\\mu)=\\varepsilon\_t/\\ldots$。实际用**截断到有限窗口**（如最近
100\~1000 期）。**预测特点**：

  - 长记忆使预测**向均值回复的速度很慢**（对 $d$ 接近 0.5 时，几十步后仍能感觉到初始偏离）；
  - 预测方差增长较慢；
  - 对**短期预测**，ARFIMA 相对 ARMA 的增益有限，**对中长期**更明显。

## 与其他模型比较

| 模型           | 记忆              | 说明                                                                                       |
| ------------ | --------------- | ---------------------------------------------------------------------------------------- |
| ARMA         | 短记忆（指数衰减）       |                                                                                          |
| ARIMA（$d=1$） | 永久冲击            |                                                                                          |
| **ARFIMA**   | 长记忆，分数 $d$      |                                                                                          |
| HAR-RV       | **用多尺度平均近似**长记忆 | 简单、线性、稳健，见 [HAR-RV 已实现波动率](1598_ML_Tasks_TimeSeries_Finance_HARRV.md)                    |
| FIGARCH      | 波动率的分数整合 GARCH  | 长记忆波动，见 [ARCH 与 GARCH 波动率](1247_ML_Tasks_TimeSeries_Classical_GARCH.md)                  |
| 状态切换/结构突变    | 突变也会**伪装成长记忆**  | 见 [结构突变检验 Chow 与 Bai-Perron](1406_ML_Tasks_TimeSeries_Classical_StructuralBreakTests.md) |
| 长记忆 SV       | 对数波动率分数整合       | 见 [随机波动率模型 SV](1415_ML_Tasks_TimeSeries_Classical_StochasticVolatility.md)               |

**重要警告——虚假长记忆**：**结构突变、区制切换、非线性、趋势项误设**都会造成自相关缓慢衰减、周期图低频能量上升，被误判为长记忆。检验长记忆前先排除这些，并用对结构突变稳健的估计。

## 应用

| 领域    | 例                 |
| ----- | ----------------- |
| 金融    | 已实现波动率、交易量        |
| 水文/气候 | 河流流量（Hurst 效应）、温度 |
| 网络流量  | 自相似、重尾            |
| 生理信号  | 心率变异性             |
| 宏观    | 通胀、实际利率           |
| 运维    | 请求量               |

## 使用要点

1.  先用 ACF 观察衰减、周期图低频，再估计 $d$；
2.  用半参数（局部 Whittle）与全参数结果交叉验证；
3.  $d\>0.5$ 时先对序列做 $d-0.5$ 阶（或 1 阶）差分后建模；
4.  与 ARIMA/ETS/HAR 做**滚动回测**，是否值得复杂度，见 [滚动起点回测 expanding
    rolling](1314_ML_Tasks_TimeSeries_Eval_Backtesting.md)；
5.  统计检验的临界值与样本量相关，**长记忆估计需要长样本**（数百到数千点）；
6.  对预测，常用简化方案：**多尺度滞后特征**（日/周/月均值）+ 线性或 GBDT，已能近似长记忆，见 [滞后 滚动
    日历与傅里叶特征](1253_ML_Tasks_TimeSeries_ML_Features.md)。

## Reference

  - [Granger & Joyeux, An Introduction to Long-Memory Time Series Models
    and Fractional Differencing (Journal of Time Series
    Analysis, 1980)](https://doi.org/10.1111/j.1467-9892.1980.tb00297.x)
  - [Hosking, Fractional Differencing
    (Biometrika, 1981)](https://doi.org/10.1093/biomet/68.1.165)
  - [Geweke & Porter-Hudak, The Estimation and Application of Long
    Memory Time Series Models (Journal of Time Series
    Analysis, 1983)](https://doi.org/10.1111/j.1467-9892.1983.tb00371.x)
  - [Robinson, Gaussian Semiparametric Estimation of Long Range
    Dependence (Annals of
    Statistics, 1995)](https://doi.org/10.1214/aos/1176324317)
  - [Beran, Statistics for Long-Memory Processes (Chapman &
    Hall, 1994)](https://doi.org/10.1201/9780203738481)
