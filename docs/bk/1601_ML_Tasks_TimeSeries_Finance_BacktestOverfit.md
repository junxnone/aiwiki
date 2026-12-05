-----

| Title     | ML Tasks TimeSeries Finance BacktestOverfit            |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T05:27:56Z`                                 |
| Updated @ | `2026-12-05T05:27:56Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1601) |

-----

# 回测框架与过拟合陷阱

量化策略的评估依赖**回测**：用历史数据模拟策略的盈亏。但回测极易**过拟合**——研究者尝试成百上千种参数/因子/模型，**总会找到一个在历史上"表现很好"的**，这并不代表未来有效。López
de Prado 等人系统论述了这类\*\*"回测过拟合"\*\*与多重检验问题。本文给出回测框架的组成与防止过拟合的方法。

## 回测框架的组成

| 环节      | 要点                                                |
| ------- | ------------------------------------------------- |
| 数据      | 点时间（point-in-time）数据，**避免前视偏差**与**幸存者偏差**（含已退市标的） |
| 信号 → 仓位 | 信号生成、仓位约束、再平衡频率                                   |
| 交易成本    | 手续费、**买卖价差、滑点、市场冲击**；高换手策略对成本极敏感                  |
| 执行假设    | 成交价（下一根 K 线开盘还是当根收盘）、可成交量约束                       |
| 绩效评估    | 年化收益、波动、**夏普比率**、最大回撤、换手率                         |

**夏普比率**：

$$
\\mathrm{SR}=\\frac{\\mathbb{E}\[R\_p-R\_f\]}{\\sigma(R\_p-R\_f)},\\qquad
\\mathrm{SR}*{\\text{annual}}=\\sqrt{T}\\cdot\\mathrm{SR}*{\\text{period}}
$$

其中：

  - $R\_p$：策略收益；$R\_f$：无风险利率；$\\sigma$：超额收益标准差
  - $T$：一年内的期数（日频取 252）；**假设收益独立同分布**才能按 $\\sqrt{T}$ 缩放，自相关会使年化夏普失真

## 常见偏差

| 偏差          | 说明                          |
| ----------- | --------------------------- |
| 前视偏差        | 使用了当时不可得的信息（如修订后的财报、全样本标准化） |
| 幸存者偏差       | 只用现存标的，漏掉退市/破产者，高估收益        |
| 数据窥探 / 多重检验 | 试了很多策略只报告最好的                |
| 过拟合         | 参数针对历史噪声优化，样本外失效            |
| 忽略成本        | 回测无摩擦，实盘亏损                  |

## 多重检验：缩水的夏普

试验 $N$ 个策略后，**最大的夏普**即使在无技能下也会偏高。\*\*Deflated Sharpe
Ratio（DSR）\*\*校正这一偏差：

$$
\\mathrm{DSR}=\\Phi\!\\Bigl(\\frac{(\\widehat{\\mathrm{SR}}-\\mathrm{SR}\_0)\\sqrt{T-1}}{\\sqrt{1-\\hat\\gamma\_3\\widehat{\\mathrm{SR}}+\\tfrac{\\hat\\gamma\_4-1}{4}\\widehat{\\mathrm{SR}}^2}}\\Bigr),\\qquad
\\mathrm{SR}\_0\\approx\\sqrt{V\[\\mathrm{SR}\]}\\Bigl((1-\\gamma)\\Phi^{-1}\\bigl(1-\\tfrac1N\\bigr)+\\gamma\\Phi^{-1}\\bigl(1-\\tfrac1{Ne}\\bigr)\\Bigr)
$$

其中：

  - $\\widehat{\\mathrm{SR}}$：被选中策略的夏普；$\\hat\\gamma\_3,\\hat\\gamma\_4$：收益的偏度与峰度；$T$：样本长度
  - $\\mathrm{SR}\_0$：**$N$
    次独立试验下、纯随机的期望最大夏普**；$V\[\\mathrm{SR}\]$：试验间夏普的方差；$\\gamma$：欧拉常数（约
    0.577）
  - DSR：校正了试验次数、非正态性后，夏普**显著大于随机**的概率；$N$ 越大，门槛越高，所以**必须诚实记录尝试过多少策略**

## 防过拟合的实践

1.  **留出**真正的样本外与**前向**（walk-forward）验证，而不是反复在同一段上调参，见
    [滚动起点回测](1314_ML_Tasks_TimeSeries_Eval_Backtesting.md)。
2.  **净化与禁运（Purged K-fold +
    embargo）**：当标签跨越多个时间点（如持有期收益），训练/测试之间要剔除重叠样本并留间隔，见
    [时序交叉验证与泄漏](1254_ML_Tasks_TimeSeries_ML_TimeSeriesCV.md)。
3.  **组合交叉验证（CPCV）**：生成多条回测路径，估计**回测过拟合概率（PBO）**。
4.  记录并校正试验次数（DSR）；对参数做稳健性（邻域平稳）检查。
5.  先建立**简单基线**，复杂模型要显著超越，见
    [深度金融预测的局限](1605_ML_Tasks_TimeSeries_Finance_DeepFinanceLimits.md)。

## Reference

  - Bailey, Borwein, López de Prado & Zhu, *The Probability of Backtest
    Overfitting*, Journal of Computational Finance, 2017
  - Bailey & López de Prado, *The Deflated Sharpe Ratio*, Journal of
    Portfolio Management, 2014
  - López de Prado, *Advances in Financial Machine Learning*, Wiley,
    2018
  - Harvey, Liu & Zhu, *…and the Cross-Section of Expected Returns*,
    Review of Financial Studies, 2016
