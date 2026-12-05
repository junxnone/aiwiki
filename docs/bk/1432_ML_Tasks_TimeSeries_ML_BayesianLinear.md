-----

| Title     | ML Tasks TimeSeries ML BayesianLinear                  |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T04:39:04Z`                                 |
| Updated @ | `2026-12-05T04:39:04Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1432) |

-----

# 贝叶斯线性与动态回归

**贝叶斯线性回归**对回归系数给出先验并输出后验分布；**动态线性模型（Dynamic Linear
Model，DLM）**进一步让系数随时间演化，使"效应随时间变化"成为模型的一部分。它们适合**协变量重要、样本少、需要不确定性、系数会漂移**的场景，例如营销效应、需求对价格的弹性。DLM
与 [状态空间与 Kalman 滤波](1243_ML_Tasks_TimeSeries_Classical_StateSpace.md)
本质相同。

## 静态贝叶斯线性回归

$$ y=X\\beta+\\epsilon,\\quad \\epsilon\\sim\\mathcal{N}(0,\\sigma^2
I),\\quad \\beta\\sim\\mathcal{N}(m\_0,S\_0) $$

后验仍为高斯：

$$ S\_n^{-1}=S\_0^{-1}+\\sigma^{-2}X^{\\top}X,\\qquad
m\_n=S\_n\\bigl(S\_0^{-1}m\_0+\\sigma^{-2}X^{\\top}y\\bigr) $$

其中：

  - $\\beta$：回归系数向量；$m\_0,S\_0$：先验均值与协方差，起到正则化作用（先验方差小 ≈ 岭回归）
  - $m\_n,S\_n$：后验均值与协方差，$S\_n$ 的对角线给出每个系数的不确定性
  - 预测分布为 $\\mathcal{N}(x\_*^{\\top}m\_n,\\
    \\sigma^2+x\_*^{\\top}S\_nx\_\*)$，已包含参数不确定性

## 动态回归（时变系数）

$$ y\_t=x\_t^{\\top}\\beta\_t+\\epsilon\_t,\\qquad
\\beta\_t=\\beta\_{t-1}+\\eta\_t,\\quad \\eta\_t\\sim\\mathcal{N}(0,W)
$$

其中：

  - $\\beta\_t$：时刻 $t$ 的系数；随机游走假设意味着"系数缓慢漂移"
  - $W$：系数演化噪声协方差，控制漂移速度：$W\\to 0$ 退化为静态回归，$W$ 大则系数快速适应
  - 用 Kalman 滤波递推更新 $\\beta\_t$ 的均值与协方差，复杂度与数据长度线性相关

## 使用要点

| 问题            | 建议                                                                     |
| ------------- | ---------------------------------------------------------------------- |
| 先验怎么设         | 标准化后的协变量用 $\\mathcal{N}(0,1)$ 左右的弱信息先验；业务上已知符号时用截断先验                   |
| 漂移速度怎么定       | 把 $W$ 作超参数，用 [滚动起点回测](1314_ML_Tasks_TimeSeries_Eval_Backtesting.md) 选择 |
| 与 Prophet 的关系 | Prophet 是带贝叶斯先验的可加回归；DLM 是更一般的递推形式                                     |
| 工具            | PyMC、Stan、`statsmodels` 的 `UnobservedComponents`、TFP `sts`             |

## Reference

  - West & Harrison, *Bayesian Forecasting and Dynamic Models*,
    Springer, 1997
  - Petris, Petrone & Campagnoli, *Dynamic Linear Models with R*,
    Springer, 2009
  - Bishop, *Pattern Recognition and Machine Learning*, 第 3 章, 2006
