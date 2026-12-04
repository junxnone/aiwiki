-----

| Title     | ML Tasks TimeSeries Math ExtremeValue                  |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-04T09:28:20Z`                                 |
| Updated @ | `2026-12-04T09:28:20Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1359) |

-----

# 极值理论 GEV 与 GPD

时间序列里最让人关心的往往是**极端事件**：最大负荷、洪水位、最糟糕的一天亏损、延迟尖峰。正态分布和样本经验分布都不擅长描述尾部。**极值理论（EVT）**专门研究**最大值与超阈值**的渐近分布，提供两套互补方法：**区块最大值
→ GEV 分布**、**超阈值 → GPD 分布**。它是风险管理（VaR/ES）、异常检测阈值（POT/SPOT）的数学基础，见 [阈值选择
POT 与动态阈值](1307_ML_Tasks_TimeSeries_Anomaly_Threshold.md)。

## 区块最大值与 GEV

把序列切成等长区块（如每年），取每块最大值 $M\_n$。**Fisher-Tippett-Gnedenko
定理**：若归一化后的最大值有非退化极限，则极限必为**广义极值分布（GEV）**：

$$
G(z)=\\exp\\Bigl{-\\Bigl\[1+\\xi,\\frac{z-\\mu}{\\sigma}\\Bigr\]\_{+}^{-1/\\xi}\\Bigr},\\qquad
1+\\xi\\frac{z-\\mu}{\\sigma}\>0 $$

其中：

  - $\\mu$：位置参数；$\\sigma\>0$：尺度参数；
  - $\\xi$：**形状参数**，决定尾部类型；
  - $\\xi=0$ 取极限为 Gumbel：$G(z)=\\exp{-\\exp\[-(z-\\mu)/\\sigma\]}$。

| $\\xi$    | 分布族     | 尾部     | 例子           |
| --------- | ------- | ------ | ------------ |
| $\\xi\>0$ | Fréchet | 厚尾（幂律） | 金融收益、洪峰、网络流量 |
| $\\xi=0$  | Gumbel  | 指数尾    | 正态、指数分布的最大值  |
| $\\xi\<0$ | Weibull | 有界尾    | 有上限的量（如温度上限） |

**重现水平**：重现期 $R$（如 100 年一遇）对应的水平：

$$
z\_R=\\mu-\\frac{\\sigma}{\\xi}\\Bigl\[1-\\bigl(-\\ln(1-1/R)\\bigr)^{-\\xi}\\Bigr\]
$$

即 GEV 的 $1-1/R$ 分位数。含义：平均每 $R$ 个区块出现一次超过 $z\_R$ 的极端。

## 超阈值与 GPD

区块最大值浪费数据（每块只用一个点）。**超阈值（POT）**取所有超过高阈值 $u$ 的观测。**Pickands-Balkema-de
Haan 定理**：当 $u$ 足够高，超出量 $Y=X-u\\mid X\>u$ 近似服从**广义帕累托分布（GPD）**：

$$
H(y)=1-\\Bigl(1+\\frac{\\xi,y}{\\tilde\\sigma}\\Bigr)^{-1/\\xi},\\qquad
y\>0 $$

其中 $\\tilde\\sigma\>0$ 为尺度，$\\xi$ 为形状，与 GEV 的 $\\xi$
**相同**。尾部分位数（外推到样本之外）：

$$
x\_p=u+\\frac{\\tilde\\sigma}{\\xi}\\Bigl\[\\Bigl(\\frac{n}{N\_u}(1-p)\\Bigr)^{-\\xi}-1\\Bigr\]
$$

其中 $n$ 为总样本数，$N\_u$ 为超过 $u$ 的样本数，$p$ 为分位水平（如 0.999）；该式把经验尾部外推到更极端水平。风险度量
**ES（期望损失）**：

$$ \\text{ES}\_p=\\frac{x\_p}{1-\\xi}+\\frac{\\tilde\\sigma-\\xi
u}{1-\\xi},\\qquad \\xi\<1 $$

其中 $\\xi\<1$ 保证期望有限。

``` mermaid
flowchart LR
    A["序列"] --> B{"选择方法"}
    B --> C["区块最大值 GEV 数据少 用于年极值"]
    B --> D["超阈值 POT GPD 数据利用率高"]
    D --> E["选阈值 u 平均剩余寿命图 参数稳定性"]
    E --> F["估计 xi sigma 与 尾部分位数 ES"]
```

图中：两条路线，实际常用 POT。结论：**阈值选择**是关键——太低偏差大，太高方差大。

## 阈值选择与诊断

| 方法          | 做法                                                                        |
| ----------- | ------------------------------------------------------------------------- |
| **平均剩余寿命图** | 画 $e(u)=\\mathbb E\[X-u\\mid X\>u\]$ 对 $u$：GPD 下应为 $u$ 的线性函数，选线性开始的最小 $u$ |
| **参数稳定性图**  | 对一系列 $u$ 估计 $\\xi,\\tilde\\sigma^{\*}$，选估计稳定的区间                           |
| 经验分位数       | 常取 90%\~98% 分位作为起点                                                        |
| 诊断          | QQ 图、概率图、重现水平图                                                            |

## 时间序列中的两个问题

1.  **极值聚集**：时间序列的极端值常成簇（波动聚集），违反独立假设。处理：**去簇（decluster）**——只取每簇的最大值，用**极值指数
    $\\theta\\in(0,1\]$** 衡量聚集程度（平均簇大小约 $1/\\theta$）；
2.  **非平稳**：阈值或参数随时间/协变量变化。处理：协变量化的 GEV/GPD，或先对序列做 GARCH 标准化再对残差做
    EVT（**条件 EVT**），见 [ARCH 与 GARCH
    波动率](1247_ML_Tasks_TimeSeries_Classical_GARCH.md)。

## 应用

| 场景     | 用法                                                                                                     |
| ------ | ------------------------------------------------------------------------------------------------------ |
| 风险管理   | 尾部 VaR、ES，见 [风险度量 VaR 与 ES](1600_ML_Tasks_TimeSeries_Finance_VaRES.md)                                 |
| 异常检测阈值 | SPOT/DSPOT：用 GPD 拟合分数尾部，按风险 $q$ 外推阈值，见 [阈值选择 POT 与动态阈值](1307_ML_Tasks_TimeSeries_Anomaly_Threshold.md) |
| 容量规划   | 峰值负荷的重现水平，见 [云运维与容量规划](1203_ML_Tasks_TimeSeries_Scenario_AIOps.md)                                     |
| 气象水文   | 洪水、极端降雨重现期                                                                                             |
| 可靠性    | 材料强度的下尾                                                                                                |

## 局限

  - 外推到远超样本范围的极端有很大不确定性，要给置信区间（轮廓似然、自助法）；
  - 阈值与块长选择主观；
  - 厚尾（$\\xi\\ge1/2$）时方差无限，常规矩估计失效；
  - 样本中极值数量少（几十个）时估计不稳。

## Reference

  - [Coles, An Introduction to Statistical Modeling of Extreme Values
    (Springer, 2001)](https://doi.org/10.1007/978-1-4471-3675-0)
  - [Pickands, Statistical Inference Using Extreme Order Statistics
    (Annals of
    Statistics, 1975)](https://doi.org/10.1214/aos/1176343003)
  - [Davison & Smith, Models for Exceedances over High Thresholds (JRSS
    B, 1990)](https://doi.org/10.1111/j.2517-6161.1990.tb01796.x)
  - [McNeil & Frey, Estimation of tail-related risk measures for
    heteroscedastic financial time series (Journal of Empirical
    Finance, 2000)](https://doi.org/10.1016/S0927-5398%2800%2900012-8)
  - [Siffer et al., Anomaly Detection in Streams with Extreme Value
    Theory (KDD 2017)](https://doi.org/10.1145/3097983.3098144)
