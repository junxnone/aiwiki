-----

| Title     | ML Tasks TimeSeries Finance FactorAlpha                |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T05:28:02Z`                                 |
| Updated @ | `2026-12-05T05:28:02Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1602) |

-----

# 因子模型与 Alpha

**因子模型**把资产收益分解为**对少数共同风险因子的暴露**与**特质部分**。**Alpha**
指无法被这些因子解释的**超额收益**——它是主动管理的目标。典型例子：**CAPM**（市场因子）、**Fama-French**（市场、规模、价值…）。在量化实践中，**因子**既是**风险模型**的组成，也是\*\*选股信号（alpha
因子）\*\*的来源，经常采用时间序列与截面两种视角。

## 模型

时间序列回归（对单个资产）：

$$
r\_{i,t}-r\_{f,t}=\\alpha\_i+\\sum\_{k=1}^{K}\\beta\_{i,k},f\_{k,t}+\\varepsilon\_{i,t}
$$

其中：

  - $r\_{i,t}$：资产 $i$ 的收益；$r\_{f,t}$：无风险利率；$f\_{k,t}$：第 $k$
    个因子的收益（如市场超额收益 MKT、规模 SMB、价值 HML）
  - $\\beta\_{i,k}$：资产 $i$ 对因子 $k$
    的暴露；$\\alpha\_i$：**截距，即超额收益**；$\\varepsilon\_{i,t}$：特质噪声
  - 若定价模型成立，$\\alpha\_i=0$；检验 $\\alpha$ 是否显著异于 0，就是检验**策略是否提供了因子之外的收益**

## 因子的来源与评价

| 类型       | 例子                                                                                |
| -------- | --------------------------------------------------------------------------------- |
| 风格因子     | 价值、动量、规模、质量、低波动、盈利                                                                |
| 基本面/量价因子 | 估值比率、盈利增长、换手率、价量相关                                                                |
| 另类数据因子   | 文本情绪、卫星、网络搜索，见 [文本与时序融合](1583_ML_Tasks_TimeSeries_Spatiotemporal_TextTSFusion.md) |
| 机器学习因子   | 用模型合成多特征的预测信号                                                                     |

**信息系数（IC）与分层回测**是评价因子的标准手段：

$$ \\mathrm{IC}*t=\\mathrm{corr}*{\\text{rank}}\\bigl(z\_{\\cdot,t},\\
r\_{\\cdot,t+1}\\bigr),\\qquad
\\mathrm{ICIR}=\\frac{\\overline{\\mathrm{IC}}}{\\mathrm{std}(\\mathrm{IC})}
$$

其中：

  - $z\_{\\cdot,t}$：时刻 $t$
    的**截面因子值**（各股票）；$r\_{\\cdot,t+1}$：下一期的**截面收益**；$\\mathrm{corr}\_{\\text{rank}}$：Spearman
    秩相关
  - $\\overline{\\mathrm{IC}}$：IC 的时间均值；$\\mathrm{ICIR}$：信号的稳定性（信息比率）
  - IC 往往只有 0.02 到 0.05；**分层**：按因子值分 5 或 10 组，看**单调性**与多空组合收益，扣除成本后才有意义

## 关键陷阱

1.  **因子拥挤与衰减**：发表后的因子收益下降；样本外往往只有样本内的一小部分。
2.  **多重检验**：因子动物园中大量因子是数据窥探的产物，要用更高的显著性门槛（t \> 3），见
    [回测框架与过拟合陷阱](1601_ML_Tasks_TimeSeries_Finance_BacktestOverfit.md)。
3.  **前视偏差**：财报公布日期、修订数据必须用**点时间**数据。
4.  **风险暴露**：高 alpha 若来自对某风格因子的暴露（如隐含的小盘偏向），就不是真正的 alpha；需要中性化处理（行业、市值）。
5.  **交易成本与容量**：高换手因子扣费后可能为负。

## 与时序方法的联系

  - 因子收益的时变性：**滚动回归 / 状态空间**估计时变 $\\beta$，见
    [卡尔曼滤波](https://junxnone.github.io/math/#/0147_信号与傅里叶变换_滤波器_卡尔曼滤波)、[状态空间](1243_ML_Tasks_TimeSeries_Classical_StateSpace.md)。
  - 深度学习用于截面预测的评估，见
    [深度金融预测的局限](1605_ML_Tasks_TimeSeries_Finance_DeepFinanceLimits.md)；组合构建见
    [组合优化 Markowitz](1604_ML_Tasks_TimeSeries_Finance_Markowitz.md)。

## Reference

  - Fama & French, *Common risk factors in the returns on stocks and
    bonds*, Journal of Financial Economics, 1993
  - Sharpe, *Capital Asset Prices: A Theory of Market Equilibrium under
    Conditions of Risk*, Journal of Finance, 1964
  - Kakushadze, *101 Formulaic Alphas*, Wilmott, 2016
  - Gu, Kelly & Xiu, *Empirical Asset Pricing via Machine Learning*,
    Review of Financial Studies, 2020
