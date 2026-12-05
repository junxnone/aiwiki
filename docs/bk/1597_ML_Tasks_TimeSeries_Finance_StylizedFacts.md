-----

| Title     | ML Tasks TimeSeries Finance StylizedFacts              |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T05:27:35Z`                                 |
| Updated @ | `2026-12-05T05:27:35Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1597) |

-----

# 收益率风格化事实

不同市场、不同资产的**收益率序列**表现出一系列**稳健的统计规律**，称为**风格化事实（stylized
facts）**。任何金融时序模型（GARCH、随机波动率、深度生成模型）都应当**能复现这些性质**，否则就是错设。Cont（2001）系统总结了其中最重要的几条。它们也解释了为什么**直接套用通用时序预测模型**到价格上通常无效，见
[金融基础模型](1505_ML_Tasks_TimeSeries_Foundation_FinanceFM.md)。

## 主要事实

| 事实         | 含义                | 度量与含义                   |
| ---------- | ----------------- | ----------------------- |
| 收益率几乎无自相关  | 价格收益**不可线性预测**    | 收益 ACF 接近 0，与弱式有效市场一致   |
| **波动聚集**   | 大波动后跟大波动，小波动后跟小波动 | **绝对/平方收益有显著且缓慢衰减的自相关** |
| **重尾**     | 极端收益比正态预测的更频繁     | 峰度远大于 3；尾部指数约 3 到 5     |
| **杠杆效应**   | 价格下跌后波动率上升更多      | 收益与未来波动率**负相关**         |
| 聚合高斯性      | 持有期越长，收益分布越接近正态   | 日 → 月，峰度下降              |
| 增益/损失不对称   | 大跌比大涨更常见（偏度为负）    | 指数收益尤其明显                |
| 成交量与波动率正相关 | 交易活跃时波动大          | 成交量也有长记忆                |
| 波动率的长记忆    | $                 | r\_t                    |

## 重尾与波动聚集的度量

**对数收益**与**峰度**：

$$ r\_t=\\ln\\frac{P\_t}{P\_{t-1}},\\qquad
\\mathrm{Kurt}=\\frac{\\mathbb{E}\\bigl\[(r-\\mu)^4\\bigr\]}{\\sigma^4},\\qquad
\\rho\_{|r|}(k)=\\mathrm{corr}\\bigl(|r\_t|,\\ |r\_{t+k}|\\bigr)\>0\\ \\
\\text{(缓慢衰减)} $$

其中：

  - $P\_t$：价格；$r\_t$：对数收益率；$\\mu,\\sigma$：其均值与标准差
  - 正态分布峰度为 3，金融收益常达 5 到 20 甚至更高（**超额峰度**为正）
  - $\\rho\_{|r|}(k)$：绝对收益的自相关，在数十个滞后内显著为正，这就是**波动聚集**的统计表现

## 对建模的含义

1.  **用 Student-T 等重尾分布**而非高斯，见
    [概率输出头](1268_ML_Tasks_TimeSeries_Deep_ProbabilisticHead.md)。
2.  **条件异方差模型**（GARCH、随机波动率）建模波动聚集，见
    [GARCH](1247_ML_Tasks_TimeSeries_Classical_GARCH.md)、[随机波动率](1415_ML_Tasks_TimeSeries_Classical_StochasticVolatility.md)。
3.  **预测目标要对**：收益率的**均值**几乎不可预测，但**波动率**可预测——这是风险管理的基础，见
    [HAR-RV](1598_ML_Tasks_TimeSeries_Finance_HARRV.md)、[风险度量 VaR 与
    ES](1600_ML_Tasks_TimeSeries_Finance_VaRES.md)。
4.  **评估生成模型**时检查模型能否复现上述性质，见 [合成数据评估
    TSTR](1488_ML_Tasks_TimeSeries_Generative_TSTR.md)。
5.  **使用对数收益并平稳化**，而不是价格水平，见
    [差分与对数变换](1228_ML_Tasks_TimeSeries_Data_Transform.md)。

## Reference

  - Cont, *Empirical properties of asset returns: stylized facts and
    statistical issues*, Quantitative Finance, 2001
  - Mandelbrot, *The Variation of Certain Speculative Prices*, Journal
    of Business, 1963
  - Engle, *Autoregressive Conditional Heteroscedasticity with Estimates
    of the Variance of United Kingdom Inflation*, Econometrica, 1982
