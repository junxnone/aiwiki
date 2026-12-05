-----

| Title     | ML Tasks TimeSeries Finance PairsTrading               |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T05:28:07Z`                                 |
| Updated @ | `2026-12-05T05:28:07Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1603) |

-----

# 配对交易与协整

**配对交易**是经典的**统计套利**：找到两只**价格长期联动**的资产，当它们的**价差偏离长期均衡**时，做空偏高者、做多偏低者，赌价差**回归**。统计基础是**协整**——两个非平稳价格序列的某个线性组合是**平稳**的。它与方向无关（市场中性），但**价差可能永不回归**，是其核心风险。协整理论见
[协整与 VECM](1245_ML_Tasks_TimeSeries_Classical_Cointegration.md)。

## 协整与价差

若两个价格对数 $p^A\_t,p^B\_t$ 均为 $I(1)$，存在 $\\beta$ 使价差平稳：

$$ s\_t=p^A\_t-\\beta,p^B\_t-c,\\qquad s\_t\\sim I(0),\\qquad
ds\_t=\\kappa(\\theta-s\_t),dt+\\sigma,dW\_t\\ \\ \\text{(OU 过程)} $$

其中：

  - $\\beta$：对冲比率（协整系数）；$c$：常数项；$s\_t$：价差
  - OU（Ornstein-Uhlenbeck）过程刻画均值回归：$\\theta$ 为长期均值，$\\kappa$
    为**回归速度**，$\\sigma$ 为波动
  - **半衰期** $\\ln 2/\\kappa$ 表示价差回归一半所需时间，决定交易节奏；半衰期过长则资金占用与风险高

## 流程

``` mermaid
flowchart LR
    U["候选配对 同行业 相关性筛选"] --> T["协整检验 Engle-Granger Johansen"]
    T --> H["估计对冲比率 beta 与价差"]
    H --> Z["标准化价差 z 分数"]
    Z --> S["开平仓规则 阈值 止损"]
    S --> B["含成本回测"]
```

图中：先在候选集中筛配对，用协整检验确认长期关系，估计对冲比率得到价差并做标准化，再按 z
分数阈值开仓平仓，最后含成本回测。结论：统计检验只是起点，规则与成本决定实盘表现。

## 交易规则

用滚动窗口的**z 分数**：

$$ z\_t=\\frac{s\_t-\\mu\_s}{\\sigma\_s},\\qquad \\text{开仓：}\\
z\_t\>z\_{\\text{in}}\\ \\text{做空价差};\\ \\ z\_t\<-z\_{\\text{in}}\\
\\text{做多价差};\\qquad \\text{平仓：}\\ |z\_t|\<z\_{\\text{out}};\\ \\
\\text{止损：}\\ |z\_t|\>z\_{\\text{stop}} $$

其中：

  - $\\mu\_s,\\sigma\_s$：价差的滚动均值与标准差；典型阈值
    $z\_{\\text{in}}=2$、$z\_{\\text{out}}=0$ 到
    0.5、$z\_{\\text{stop}}=3$ 到 4
  - 做空价差 = 做空资产 A、做多 $\\beta$ 倍资产 B；两腿金额按 $\\beta$ 配平以保持市场中性

## 检验方法

| 方法                | 说明                                                                                  |
| ----------------- | ----------------------------------------------------------------------------------- |
| Engle-Granger 两步法 | 先回归得残差，再对残差做 ADF 单位根检验（用协整专用临界值）                                                    |
| Johansen          | 多变量，可找出多个协整向量，见 [协整与 VECM](1245_ML_Tasks_TimeSeries_Classical_Cointegration.md)     |
| 距离法               | 标准化价格序列的距离，不显式检验协整                                                                  |
| 阈值/状态依赖协整         | 价差只在偏离较大时才回归，见 [阈值协整](1417_ML_Tasks_TimeSeries_Classical_ThresholdCointegration.md) |

## 风险与陷阱

1.  **关系破裂**：协整关系可能随基本面变化而失效（结构性变化），要**持续检验**并设止损，见
    [结构突变检验](1406_ML_Tasks_TimeSeries_Classical_StructuralBreakTests.md)。
2.  **样本内选配对的偏差**：在同一段数据里筛配对再回测，会高估收益；需要**形成期/交易期**严格分离，见
    [回测框架与过拟合陷阱](1601_ML_Tasks_TimeSeries_Finance_BacktestOverfit.md)。
3.  **交易成本**：双腿交易、买卖价差、卖空成本（融券费用与可借性）。
4.  **多重检验**：从上千个候选里选"协整"的配对，大量是假阳性。
5.  **拥挤**：策略广为人知后收益下降。

## Reference

  - Engle & Granger, *Co-Integration and Error Correction*,
    Econometrica, 1987
  - Gatev, Goetzmann & Rouwenhorst, *Pairs Trading: Performance of a
    Relative-Value Arbitrage Rule*, Review of Financial Studies, 2006
  - Vidyamurthy, *Pairs Trading: Quantitative Methods and Analysis*,
    Wiley, 2004
  - Krauss, *Statistical Arbitrage Pairs Trading Strategies: Review and
    Outlook*, Journal of Economic Surveys, 2017
