-----

| Title     | ML Tasks TimeSeries Finance Markowitz                  |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T05:28:13Z`                                 |
| Updated @ | `2026-12-05T05:28:13Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1604) |

-----

# 组合优化 Markowitz

**Markowitz
均值—方差组合理论**（1952）把投资决策形式化为：**在给定风险下最大化期望收益**，或**在给定收益下最小化风险（方差）**。预测在其中的作用是提供**期望收益
$\\mu$ 与协方差 $\\Sigma$**
的估计。但优化会**放大估计误差**，所以实践里**协方差估计、收缩与约束**比优化器本身更重要。风险度量见
[风险度量 VaR 与 ES](1600_ML_Tasks_TimeSeries_Finance_VaRES.md)。

## 优化问题

$$ \\max\_{w}\\ \\
w^{\\top}\\mu-\\frac{\\lambda}{2},w^{\\top}\\Sigma,w\\qquad \\text{s.t.
}\\ \\mathbf 1^{\\top}w=1,\\ \\ w\\in\\mathcal{C} $$

其中：

  - $w$：资产权重向量；$\\mu$：期望收益向量；$\\Sigma$：收益协方差矩阵；$\\lambda$：风险厌恶系数
  - $\\mathcal{C}$：约束集（如 $w\\ge0$ 禁止卖空、单资产上限、行业暴露、换手限制）
  - 无约束时有闭式解 $w^{\*}\\propto\\Sigma^{-1}\\mu$；**最小方差组合**为
    $w=\\dfrac{\\Sigma^{-1}\\mathbf 1}{\\mathbf
    1^{\\top}\\Sigma^{-1}\\mathbf 1}$；所有最优组合构成**有效前沿**

## 估计误差问题

| 问题            | 说明                                    |
| ------------- | ------------------------------------- |
| $\\mu$ 难估且噪声大 | 优化对 $\\mu$ 极其敏感，常产生极端、集中的权重（"误差最大化器"） |
| $\\Sigma$ 病态  | 资产数 $N$ 与样本数 $T$ 接近时，样本协方差**奇异或不稳定**  |
| 样本外表现差        | 简单的 $1/N$ 等权组合常不输给复杂优化（DeMiguel 等）    |

## 稳健化的方法

| 方法                 | 思路                                                                                                                         |
| ------------------ | -------------------------------------------------------------------------------------------------------------------------- |
| 协方差收缩（Ledoit-Wolf） | 把样本协方差向结构化目标（如单位阵或因子模型）收缩                                                                                                  |
| 因子协方差模型            | $\\Sigma=B\\Sigma\_fB^{\\top}+D$，大幅减少参数，见 [因子模型与 Alpha](1602_ML_Tasks_TimeSeries_Finance_FactorAlpha.md)                   |
| 波动率预测输入            | 用 [GARCH](1247_ML_Tasks_TimeSeries_Classical_GARCH.md)、[HAR-RV](1598_ML_Tasks_TimeSeries_Finance_HARRV.md) 的**条件波动**替代历史波动 |
| 风险平价 / 最小方差        | 不依赖 $\\mu$，只用 $\\Sigma$                                                                                                    |
| Black-Litterman    | 把主观观点与市场均衡先验贝叶斯融合，得到稳定的 $\\mu$                                                                                             |
| 层次风险平价（HRP）        | 用聚类树分配权重，不需求逆 $\\Sigma$                                                                                                    |
| 加入正则/换手惩罚          | $\\ell\_1$ 惩罚、交易成本项，见 [稀疏与 Lasso](1374_ML_Tasks_TimeSeries_Math_SparseLasso.md)                                            |

**Ledoit-Wolf 收缩**：

$$ \\hat\\Sigma\_{\\text{shrink}}=\\delta,F+(1-\\delta),S,\\qquad
\\delta\\in\[0,1\] $$

其中：

  - $S$：样本协方差；$F$：收缩目标（如对角阵、常相关矩阵）；$\\delta$：收缩强度，由解析公式或交叉验证给出
  - 收缩在偏差—方差间折中：以少量偏差换取更小的估计方差与良好条件数

## 与预测的联系

1.  **预测收益的价值有限**：因 $\\mu$ 噪声大，多数收益来自**更好的风险（$\\Sigma$）预测**与**成本控制**。
2.  把预测的不确定性纳入优化（鲁棒优化、贝叶斯），而非把点预测当真。
3.  评估要看**样本外**夏普、换手与成本，见
    [回测框架与过拟合陷阱](1601_ML_Tasks_TimeSeries_Finance_BacktestOverfit.md)。
4.  多资产时的协方差预测可参考 [多变量
    GARCH](1338_ML_Tasks_TimeSeries_Classical_MultivariateGARCH.md)。

## Reference

  - Markowitz, *Portfolio Selection*, Journal of Finance, 1952
  - DeMiguel, Garlappi & Uppal, *Optimal Versus Naive Diversification:
    How Inefficient is the 1/N Portfolio Strategy?*, Review of Financial
    Studies, 2009
  - Ledoit & Wolf, *A well-conditioned estimator for large-dimensional
    covariance matrices*, Journal of Multivariate Analysis, 2004
  - López de Prado, *Building Diversified Portfolios that Outperform Out
    of Sample (HRP)*, Journal of Portfolio Management, 2016
