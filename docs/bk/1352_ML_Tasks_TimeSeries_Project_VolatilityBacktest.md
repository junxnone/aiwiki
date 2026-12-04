-----

| Title     | ML Tasks TimeSeries Project VolatilityBacktest         |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-04T09:27:41Z`                                 |
| Updated @ | `2026-12-04T09:27:41Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1352) |

-----

# 项目 金融波动率预测与回测

本项目预测**资产波动率**——这是金融时序中**真正可预测**的部分（价格方向几乎不可预测，但波动聚集明显）。流程是：构造日收益与已实现波动率，建立
GARCH 与 HAR 基线，再试机器学习模型，用 **QLIKE/MSE** 评估波动预测，用 **VaR
回测**检验风险度量，最后警惕回测里的各种陷阱。背景见
[金融波动率与风险](1201_ML_Tasks_TimeSeries_Scenario_Finance.md)。

## 项目目标

| 项  | 内容                                                        |
| -- | --------------------------------------------------------- |
| 任务 | 预测下一日（或未来 5/22 日）的波动率，并给出 1%/5% 的 VaR                     |
| 数据 | 日频 OHLC 与成交量；可选 5 分钟高频数据以构造已实现波动率                         |
| 基线 | 历史波动率、EWMA（RiskMetrics，$\\lambda=0.94$）、GARCH(1,1)、HAR-RV |
| 候选 | GJR-GARCH、EGARCH、GBDT/线性模型（以历史 RV 为特征）、深度模型               |
| 评估 | 波动预测的 QLIKE 与 MSE；VaR 违例率（Kupiec）与独立性（Christoffersen）     |
| 交付 | 模型对比表、VaR 回测图、模型选择结论与风险提示                                 |

## 分步流程

1.  **数据准备**：对价格取对数收益 $r\_t=\\ln P\_t-\\ln P\_{t-1}$；处理分红拆股；剔除停牌；
2.  **波动率代理**：日内数据可算已实现方差 $\\text{RV}*t=\\sum r*{t,i}^2$；仅有日频数据时用
    $r\_t^2$（噪声大）或 Parkinson/Garman-Klass 范围估计量；
3.  **基线**：EWMA 与 GARCH(1,1)，检查标准化残差（无自相关、无残余 ARCH），见 [ARCH 与 GARCH
    波动率](1247_ML_Tasks_TimeSeries_Classical_GARCH.md)；
4.  **HAR-RV**：用日/周/月 RV 均值回归，见 [HAR-RV
    已实现波动率](1598_ML_Tasks_TimeSeries_Finance_HARRV.md)；
5.  **扩展**：GJR 等非对称项；机器学习模型以滞后 RV、收益符号、成交量为特征；
6.  **滚动预测**：每日用截至当日的数据重新（或定期）估计，预测下一日；
7.  **评估与 VaR**：比较预测损失，并回测 VaR；
8.  **稳健性**：换资产、换时期（含危机期）、换估计窗口。

## 评估指标

波动预测的适当损失函数（对波动率代理的噪声稳健）：

$$
\\text{QLIKE}=\\frac{\\text{RV}\_t}{\\hat\\sigma\_t^{2}}-\\ln\\frac{\\text{RV}\_t}{\\hat\\sigma\_t^{2}}-1,\\qquad
\\text{MSE}=\\bigl(\\text{RV}\_t-\\hat\\sigma\_t^{2}\\bigr)^{2} $$

其中 $\\text{RV}\_t$ 为真实波动率代理，$\\hat\\sigma\_t^2$ 为预测方差；QLIKE
对低估惩罚更重，对代理噪声更稳健，是比较波动预测的常用选择。模型间用 DM 检验比较，见
[基线对比与显著性检验
Diebold-Mariano](1315_ML_Tasks_TimeSeries_Eval_SignificanceTest.md)。

VaR 回测见 [风险度量 VaR 与
ES](1600_ML_Tasks_TimeSeries_Finance_VaRES.md)：违例率应接近名义水平且**违例不成簇**。

## 预期结论与解读

| 观察                         | 解读                       |
| -------------------------- | ------------------------ |
| HAR-RV 通常优于 GARCH（在有高频数据时） | 已实现波动率信息更丰富              |
| 复杂模型相对 GARCH/HAR 增益小       | 波动率预测的信噪比有限，简单模型已接近可达上限  |
| 危机期所有模型都低估                 | 尾部风险与结构突变难以预测，需要更保守的风险度量 |
| 样本内优、样本外差                  | 过拟合，参数过多                 |

## 常见坑

1.  **前视偏差**：用全样本估计参数后再"预测"历史，必须滚动估计；
2.  **数据窥探**：在测试期上挑模型与超参，见
    [回测框架与过拟合陷阱](1601_ML_Tasks_TimeSeries_Finance_BacktestOverfitting.md)；
3.  **代理噪声**：用 $r\_t^2$ 做真值，MSE 会被极端值主导；
4.  **只看一个资产/一段时期**；
5.  **把波动预测等同于收益预测**。

## Reference

  - [Corsi, A Simple Approximate Long-Memory Model of Realized
    Volatility (J. Financial
    Econometrics, 2009)](https://doi.org/10.1093/jjfinec/nbp001)
  - [Bollerslev, Generalized autoregressive conditional
    heteroskedasticity (Journal of
    Econometrics, 1986)](https://doi.org/10.1016/0304-4076%2886%2990063-1)
  - [Patton, Volatility forecast comparison using imperfect volatility
    proxies (Journal of
    Econometrics, 2011)](https://doi.org/10.1016/j.jeconom.2010.03.034)
  - [Christoffersen, Evaluating Interval Forecasts (International
    Economic Review, 1998)](https://doi.org/10.2307/2527341)
