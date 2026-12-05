-----

| Title     | ML Tasks TimeSeries Deep MCDropoutBNN                  |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T04:42:22Z`                                 |
| Updated @ | `2026-12-05T04:42:22Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1440) |

-----

# MC Dropout 与贝叶斯神经网络

点预测不足以支撑决策，需要**不确定性**。\*\*贝叶斯神经网络（BNN）\*\*把权重视为分布；**MC Dropout**
是其中成本最低的近似：推理时保持 Dropout
开启，多次随机前向，样本的均值和方差就是预测与不确定性。它几乎零改造成本，适合给已有时序网络快速加上不确定性。

## 两类不确定性

| 类型                | 来源      | 可否通过更多数据减少 |
| ----------------- | ------- | ---------- |
| 偶然不确定性（aleatoric） | 数据本身噪声  | 否          |
| 认知不确定性（epistemic） | 模型参数不确定 | 是          |

总方差分解：

$$ \\mathrm{Var}\[y\_*\]\\approx
\\underbrace{\\frac1T\\sum\_{t=1}^{T}\\sigma\_t^2(x\_*)}*{\\text{aleatoric}}+\\underbrace{\\frac1T\\sum*{t=1}^{T}\\mu\_t(x\_*)^2-\\Bigl(\\frac1T\\sum\_{t=1}^{T}\\mu\_t(x\_*)\\Bigr)^2}\_{\\text{epistemic}}
$$

其中：

  - $T$：MC 前向次数（常取 30 到 100）
  - $\\mu\_t,\\sigma\_t^2$：第 $t$ 次随机前向的预测均值与预测的噪声方差（网络需要同时输出方差，见
    [概率输出头](1268_ML_Tasks_TimeSeries_Deep_ProbabilisticHead.md)）
  - 第一项是平均噪声，第二项是各次均值的离散程度，反映认知不确定性

## 方法对比

| 方法                | 做法            | 优点     | 缺点                       |
| ----------------- | ------------- | ------ | ------------------------ |
| MC Dropout        | 推理时保留 Dropout | 极简     | 不确定性常**偏低**，依赖 dropout 率 |
| Bayes by Backprop | 变分近似权重分布      | 原理清晰   | 参数翻倍，训练难                 |
| SWAG              | 用 SGD 轨迹拟合高斯  | 事后可用   | 需要额外存储                   |
| 深度集成              | 多个独立训练的网络     | 效果通常最好 | 训练成本 $\\times M$         |

## 注意

RNN 中要使用**变分 Dropout**（同一序列各步共享同一个掩码），否则时序依赖被破坏；务必在验证集用 [覆盖率与
CRPS](1312_ML_Tasks_TimeSeries_Metrics_QuantileCoverage.md) 检验区间是否可靠。

## Reference

  - Gal & Ghahramani, *Dropout as a Bayesian Approximation*, ICML 2016
  - Blundell et al., *Weight Uncertainty in Neural Networks*, ICML 2015
  - Kendall & Gal, *What Uncertainties Do We Need in Bayesian Deep
    Learning?*, NeurIPS 2017
  - Maddox et al., *A Simple Baseline for Bayesian Uncertainty in Deep
    Learning*, NeurIPS 2019
