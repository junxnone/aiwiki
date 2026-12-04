-----

| Title     | ML Tasks TimeSeries Scenario Finance                   |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-03T02:51:26Z`                                 |
| Updated @ | `2026-12-04T03:52:03Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1201) |

-----

# 金融波动率与风险

金融时间序列（股价、汇率、利率、收益率）的最大特点是：**信噪比极低**——价格变化接近随机游走，**点预测几乎没有可靠的信号**；但**波动率（风险）有强烈的可预测性**（聚集性）。因此金融里更成功的预测目标是**波动率、相关性、风险度量（VaR/ES）**，而不是"明天涨多少"。任务背景见
[时间序列任务对照](1195_ML_Tasks_TimeSeries_Intro_TaskMap.md)。

## 为什么价格难预测、波动率可预测

对价格 $P\_t$ 取对数收益 $r\_t=\\ln(P\_t/P\_{t-1})$。经验事实（"风格化事实"）：

| 事实        | 含义                 | 建模含义                                                                                            |
| --------- | ------------------ | ----------------------------------------------------------------------------------------------- |
| 收益几乎无自相关  | 过去收益对未来均值几乎无信息     | 均值预测意义有限                                                                                        |
| **波动率聚集** | 大波动后常跟大波动，小波动后跟小波动 | 平方收益 $r\_t^2$ 有显著自相关，可用 GARCH，见 [ARCH 与 GARCH 波动率](1247_ML_Tasks_TimeSeries_Classical_GARCH.md) |
| 厚尾        | 极端收益比正态分布预期更常见     | 用 t 分布或经验分布，不能假设高斯                                                                              |
| 杠杆效应      | 下跌常伴随更大的波动上升       | 非对称 GARCH（GJR、EGARCH）                                                                           |
| 非平稳       | 机制与相关性随市场状态变化      | 滚动估计、状态切换                                                                                       |

表后说明：左列是经验事实，中列是含义，右列是对建模的启示；核心是**收益近乎不可预测，二阶矩（波动）可预测**。

## 常见预测目标

| 目标         | 定义                                                      | 用途                      |
| ---------- | ------------------------------------------------------- | ----------------------- |
| 波动率        | $\\sigma\_t^2=\\text{Var}(r\_{t+1}\\mid\\mathcal F\_t)$ | 期权定价、仓位管理、风险预算          |
| VaR（风险价值）  | 收益的 $\\alpha$ 分位数的相反数                                   | 监管资本、日常风控               |
| ES（期望损失）   | 超过 VaR 时的平均损失                                           | 更稳健的尾部风险度量              |
| 协方差/相关矩阵   | 多资产间的联动                                                 | 组合优化、对冲                 |
| 已实现波动率（RV） | 日内高频收益平方和                                               | 作为波动率的"观测"，可以用 HAR 模型预测 |

VaR 的定义：

$$ \\text{VaR}*\\alpha = -\\inf{x:\\ P(r*{t+1}\\le x\\mid\\mathcal
F\_t)\\ge\\alpha} $$

其中：

  - $r\_{t+1}$：下一期收益；$\\mathcal F\_t$：时刻 $t$ 之前的所有信息；
  - $\\alpha$：显著性水平，例如 1% 或 5%，即收益的下分位数；
  - $\\text{VaR}\_\\alpha$：在 $1-\\alpha$ 的置信度下，一期内损失不会超过的数额（取正数表示损失）。

## 方法

``` mermaid
flowchart LR
    R["日收益 r"] --> G["GARCH 族 条件方差"]
    H["日内高频 已实现波动率"] --> A["HAR-RV 或 深度模型"]
    G --> V["波动率预测"]
    A --> V
    V --> K["VaR ES 仓位 风险预算"]
```

图中：波动率预测来自两条路线——基于日收益的 GARCH 族，或基于日内高频的已实现波动率模型；输出用于 VaR、ES
与仓位管理。结论：**金融预测的主战场是"估计风险"**，常用统计模型（GARCH）至今仍是强基线，深度模型在波动率上的增益有限且需严格验证。

  - **GARCH(1,1)**：$\\sigma\_t^2=\\omega+\\alpha\\varepsilon\_{t-1}^2+\\beta\\sigma\_{t-1}^2$，见
    [ARCH 与 GARCH 波动率](1247_ML_Tasks_TimeSeries_Classical_GARCH.md)；
  - **多变量**：DCC-GARCH、动态因子，见
    [动态因子模型](1246_ML_Tasks_TimeSeries_Classical_DynamicFactor.md)；
  - **协整与配对**：价格序列间的长期均衡关系，见 [协整与
    VECM](1245_ML_Tasks_TimeSeries_Classical_Cointegration.md)；
  - 深度学习 / 基础模型用于金融需要极其谨慎，信噪比低使过拟合非常容易。

## 评估与回测

  - **回测前视偏差**是金融中最常见的致命错误：用到未来才知道的信息（修订后的财报、复权价格）；
  - 必须用**滚动起点的样本外评估**，且**考虑交易成本、滑点**；
  - VaR 回测：检验超限次数是否与 $\\alpha$ 一致（Kupiec 检验、Christoffersen 条件覆盖检验）；
  - 不要用 MAPE（收益常接近零且有正负）；波动率常用 QLIKE、MSE；
  - 样本少、非平稳 → 做显著性检验并报告不确定性，见 [基线对比与显著性检验
    Diebold-Mariano](1315_ML_Tasks_TimeSeries_Eval_SignificanceTest.md)。

## 实用建议

1.  先做**朴素基线**：用前一天的已实现波动率或滚动标准差当作预测，常常很难被击败；
2.  目标选**波动率或分位数**，不是价格；
3.  用 t 分布或经验分布建模残差；
4.  注意**制度突变**（危机、政策），用滚动窗口或状态切换；
5.  严格防泄漏，见
    [数据泄漏与前视偏差](1227_ML_Tasks_TimeSeries_Data_Leakage.md)、[滚动起点回测](1314_ML_Tasks_TimeSeries_Eval_Backtesting.md)。

## 已实现波动率与 HAR 模型

用高频收益率直接构造**已实现波动率**（realized variance）：

$$ \\text{RV}*t=\\sum*{i=1}^{M}r\_{t,i}^{2} $$

其中 $r\_{t,i}$ 为第 $t$ 日第 $i$ 个日内收益率，$M$ 为日内采样数（如 5 分钟线
$M=78$）。**HAR-RV**（Corsi, 2009）用日、周、月三个尺度的平均 RV 回归：

$$
\\text{RV}\_{t+1}=\\beta\_0+\\beta\_d,\\text{RV}\_t+\\beta\_w,\\overline{\\text{RV}}^{(5)}\_t+\\beta\_m,\\overline{\\text{RV}}^{(22)}*t+\\epsilon*{t+1}
$$

其中 $\\overline{\\text{RV}}^{(5)}\_t,\\overline{\\text{RV}}^{(22)}\_t$
为最近 5 日与 22 日的平均已实现波动率；该线性模型能近似长记忆（见
[长记忆与分数差分](1213_ML_Tasks_TimeSeries_Math_LongMemory.md)），且简单稳健，常是波动率预测的强基线。

## VaR 的回测

风险价值 $\\text{VaR}*\\alpha$ 满足
$P(r\_t\<-\\text{VaR}*\\alpha)=\\alpha$。回测统计违例次数 $N$：

$$
\\text{LR}\_{uc}=-2\\ln\\frac{(1-\\alpha)^{T-N}\\alpha^{N}}{(1-N/T)^{T-N}(N/T)^{N}}\\
\\sim\\ \\chi^2(1) $$

其中 $T$ 为回测天数，$N$ 为违例天数，$\\alpha$ 为名义违例率；这是 **Kupiec 无条件覆盖检验**：违例频率应接近
$\\alpha$。还需检验违例是否**成簇**（Christoffersen 独立性检验）。

| 检验             | 检验内容              |
| -------------- | ----------------- |
| Kupiec         | 违例率是否等于 $\\alpha$ |
| Christoffersen | 违例是否独立（不成簇）       |
| 条件覆盖           | 两者联合              |

表后说明：只通过无条件检验的模型可能在高波动期连续违例，所以需同时检验独立性。更多方法见 [ARCH 与 GARCH
波动率](1247_ML_Tasks_TimeSeries_Classical_GARCH.md)。

## Reference

  - [Bollerslev, Generalized autoregressive conditional
    heteroskedasticity (Journal of
    Econometrics, 1986)](https://doi.org/10.1016/0304-4076%2886%2990063-1)
  - [Corsi, A simple approximate long-memory model of realized
    volatility (J. Financial
    Econometrics, 2009)](https://doi.org/10.1093/jjfinec/nbp001)
  - [Forecasting: Principles and Practice](https://otexts.com/fpp3/)
