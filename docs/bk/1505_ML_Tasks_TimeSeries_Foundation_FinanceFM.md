-----

| Title     | ML Tasks TimeSeries Foundation FinanceFM               |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T04:57:57Z`                                 |
| Updated @ | `2026-12-05T04:57:57Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1505) |

-----

# 金融基础模型

金融时序与其他领域差异显著：**信噪比极低、重尾、波动聚集、非平稳、会被自身预测改变（反身性）**。因此金融基础模型的目标不同——不是追求点预测精度，而是学到**可迁移的表示**用于波动率、风险、因子与组合决策。**需要强调：通用时序基础模型在价格收益率预测上通常没有显著可交易的优势**，这与领域的效率与低信噪比有关。基础见
[收益率风格化事实](1597_ML_Tasks_TimeSeries_Finance_StylizedFacts.md)。

## 为什么金融更难

| 特点      | 影响                                                                               |
| ------- | -------------------------------------------------------------------------------- |
| 低信噪比    | 收益率几乎不可预测，$R^2$ 很低；模型易过拟合噪声                                                      |
| 重尾与波动聚集 | 高斯假设失败，需要 Student-T 等输出分布，见 [GARCH](1247_ML_Tasks_TimeSeries_Classical_GARCH.md) |
| 非平稳     | 市场状态/制度转换，历史规律失效                                                                 |
| 反身性与套利  | 公开可得的预测信号会被交易消耗                                                                  |
| 数据泄漏风险高 | 前视偏差、幸存者偏差，见 [数据泄漏](1227_ML_Tasks_TimeSeries_Data_Leakage.md)                    |

## 金融基础模型的做法

| 方向            | 说明                                                                        |
| ------------- | ------------------------------------------------------------------------- |
| 价格/订单流的自监督预训练 | 学习价格序列、订单簿的表示，用于下游波动率与风险预测                                                |
| 零样本通用模型迁移     | 把 Chronos、TimesFM 等用于波动率/价差预测，作为对照                                        |
| LLM + 文本      | 新闻、财报、研报与时序结合，见 [文本与时序对齐](1507_ML_Tasks_TimeSeries_Foundation_TimeCMA.md) |
| 专用金融 LLM      | 面向金融文本，非时序模型，见 [LM 前沿 金融法律](1190_LM_Frontier_FinanceLegal.md)             |

评价金融预测不能只看 MSE，重要的是**方向准确率与经济价值**，例如信息系数（IC）：

$$ \\mathrm{IC}=\\mathrm{corr}*{\\text{rank}}\\bigl(\\hat r*{t+1},\\
r\_{t+1}\\bigr),\\qquad
\\mathrm{IR}=\\frac{\\overline{\\mathrm{IC}}}{\\mathrm{std}(\\mathrm{IC})}
$$

其中：

  - $\\hat
    r\_{t+1}$：对下一期截面收益的预测；$r\_{t+1}$：真实收益；$\\mathrm{corr}\_{\\text{rank}}$：Spearman
    秩相关
  - $\\overline{\\mathrm{IC}}$：IC 的时间均值；IR：信息比率，度量信号稳定性
  - IC 通常只有 0.02 到 0.05 量级就已有价值，所以必须配合严格回测

## 实践提醒

1.  一律使用 [回测框架](1601_ML_Tasks_TimeSeries_Finance_BacktestOverfit.md)
    并考虑交易成本，避免
    [过拟合陷阱](1601_ML_Tasks_TimeSeries_Finance_BacktestOverfit.md)。
2.  对深度模型保持怀疑，见
    [深度金融预测的局限](1605_ML_Tasks_TimeSeries_Finance_DeepFinanceLimits.md)。
3.  数据来源与许可见 [金融行情数据](1379_ML_Tasks_TimeSeries_Data_MarketData.md)；合规见
    [数据合规与审计](1619_ML_Tasks_TimeSeries_Engineering_Compliance.md)。

## Reference

  - Cont, *Empirical properties of asset returns: stylized facts and
    statistical issues*, Quantitative Finance, 2001
  - Gu, Kelly & Xiu, *Empirical Asset Pricing via Machine Learning*,
    Review of Financial Studies, 2020
  - López de Prado, *Advances in Financial Machine Learning*, Wiley,
    2018
