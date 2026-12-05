-----

| Title     | ML Tasks TimeSeries Finance VaRES                      |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T05:27:51Z`                                 |
| Updated @ | `2026-12-05T05:27:51Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1600) |

-----

# 风险度量 VaR 与 ES

**风险度量**把一个资产或组合在未来的**潜在损失分布**压缩成一个数字，用于风险监控、资本计提与限额管理。最常用的是
**VaR（在险价值）**与 **ES（期望损失 /
CVaR）**。它们的核心是**对损失分布尾部的预测**——即**概率预测**，所以评估也要用专门的方法（回测）。波动率预测基础见
[HAR-RV](1598_ML_Tasks_TimeSeries_Finance_HARRV.md)、[GARCH](1247_ML_Tasks_TimeSeries_Classical_GARCH.md)。

## 定义

设损失 $L$（收益的负值），置信水平 $\\alpha$（如 99%）：

$$ \\mathrm{VaR}*\\alpha=\\inf{\\ell:\\
\\mathbb{P}(L\\le\\ell)\\ge\\alpha},\\qquad
\\mathrm{ES}*\\alpha=\\mathbb{E}\\bigl\[L\\mid
L\\ge\\mathrm{VaR}*\\alpha\\bigr\]=\\frac1{1-\\alpha}\\int*{\\alpha}^{1}\\mathrm{VaR}\_u,du
$$

其中：

  - $\\mathrm{VaR}\_\\alpha$：损失分布的 $\\alpha$ 分位数；含义是"以 $\\alpha$
    的把握，损失不会超过它"
  - $\\mathrm{ES}\_\\alpha$：**一旦超过 VaR，平均损失多大**，是尾部的均值；对尾部形状更敏感
  - 与 **相干风险度量**：ES 满足**次可加性**（组合风险 ≤ 各部分之和），VaR 不满足；因此监管（巴塞尔 FRTB）从 VaR
    转向 ES

## 估计方法

| 方法                     | 思路                                                             | 特点                                                               |
| ---------------------- | -------------------------------------------------------------- | ---------------------------------------------------------------- |
| 历史模拟                   | 用过去收益的经验分位数                                                    | 无分布假设；对窗口敏感，反应慢                                                  |
| 参数法（正态/t）              | $\\mathrm{VaR}=\\mu+\\sigma,z\_\\alpha$，$\\sigma$ 来自 GARCH/HAR | 快速；分布假设错则低估尾部                                                    |
| 过滤的历史模拟（FHS）           | 用 GARCH 标准化残差的经验分布，乘以当前波动                                      | 兼顾条件波动与经验尾部                                                      |
| 极值理论（EVT/POT）          | 对超过阈值的尾部拟合广义帕累托分布                                              | 极端分位数更可靠，见 [极值理论](1359_ML_Tasks_TimeSeries_Math_ExtremeValue.md) |
| 分位数回归 / CAViaR / 深度分位数 | 直接建模分位数                                                        | 灵活                                                               |

正态参数法与 ES：

$$ \\mathrm{VaR}*\\alpha=\\mu+\\sigma,\\Phi^{-1}(\\alpha),\\qquad
\\mathrm{ES}*\\alpha=\\mu+\\sigma,\\frac{\\varphi\\bigl(\\Phi^{-1}(\\alpha)\\bigr)}{1-\\alpha}
$$

其中：

  - $\\Phi,\\varphi$：标准正态的分布函数与密度；$\\mu,\\sigma$：条件均值与波动率预测
  - 重尾分布下正态假设会**严重低估**尾部风险，见
    [收益率风格化事实](1597_ML_Tasks_TimeSeries_Finance_StylizedFacts.md)

## 回测

**Kupiec 无条件覆盖检验**：违约次数应服从二项分布，期望违约率 $1-\\alpha$：

$$
\\mathrm{LR}\_{\\text{uc}}=-2\\ln\\Bigl\[\\frac{(1-p)^{N-x}p^{x}}{(1-\\hat
p)^{N-x}\\hat p^{x}}\\Bigr\]\\ \\sim\\ \\chi^2\_1,\\qquad p=1-\\alpha,\\
\\ \\hat p=\\frac{x}{N} $$

其中：

  - $N$：回测天数；$x$：损失超过 VaR 的**违约天数**；$\\hat p$：实际违约率
  - 超出过多说明风险被低估；**Christoffersen 检验**再检查违约是否**聚集**（条件覆盖）；ES
    的回测更难（需要专门检验）
  - 与 [PIT
    与可靠性图](1394_ML_Tasks_TimeSeries_Metrics_PITReliability.md)、[分位数评估](1312_ML_Tasks_TimeSeries_Metrics_QuantileCoverage.md)
    思想相同

## 实践要点

1.  **窗口与衰减**：反应速度与稳定性的权衡（EWMA 常用衰减 0.94）。
2.  **VaR 不是最坏情况**：越过 VaR 的损失可能远大于 VaR，要同时看 ES 与压力测试。
3.  回测必须用**样本外**的滚动预测，见
    [滚动起点回测](1314_ML_Tasks_TimeSeries_Eval_Backtesting.md)。

## Reference

  - Artzner, Delbaen, Eber & Heath, *Coherent Measures of Risk*,
    Mathematical Finance, 1999
  - Kupiec, *Techniques for verifying the accuracy of risk measurement
    models*, Journal of Derivatives, 1995
  - Christoffersen, *Evaluating Interval Forecasts*, International
    Economic Review, 1998
  - Acerbi & Tasche, *On the coherence of Expected Shortfall*, Journal
    of Banking & Finance, 2002
