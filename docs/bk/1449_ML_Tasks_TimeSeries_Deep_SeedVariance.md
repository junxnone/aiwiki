-----

| Title     | ML Tasks TimeSeries Deep SeedVariance                  |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T04:43:13Z`                                 |
| Updated @ | `2026-12-05T04:43:13Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1449) |

-----

# 随机种子与方差评估

深度时序模型的结果会因**随机初始化、数据顺序、Dropout、GPU 非确定性**而波动。很多论文的榜单差距（例如 MSE 相差
0.002）**小于种子方差**，不报告方差就无法判断改进是否真实。本文给出如何固定种子、估计方差、并做公平比较。

## 方差的来源

| 来源             | 说明                                                                 |
| -------------- | ------------------------------------------------------------------ |
| 参数初始化          | 影响最终收敛点                                                            |
| 数据打乱与批划分       | 改变梯度路径                                                             |
| Dropout / 数据增强 | 随机采样                                                               |
| 非确定性算子         | cuDNN、原子加导致浮点顺序不同                                                  |
| 划分与窗口          | 滚动窗口的起点选择，见 [滚动起点回测](1314_ML_Tasks_TimeSeries_Eval_Backtesting.md) |

## 估计与报告

对 $S$ 个不同种子得到指标 $m\_1,\\dots,m\_S$，报告均值与标准误：

$$ \\bar m=\\frac1S\\sum\_{s=1}^{S}m\_s,\\qquad
\\mathrm{SE}=\\frac{1}{\\sqrt
S}\\sqrt{\\frac{1}{S-1}\\sum\_{s=1}^{S}(m\_s-\\bar m)^2} $$

其中：

  - $S$：种子数，建议至少 3，最好 5 到 10
  - $\\bar m$：指标均值；$\\mathrm{SE}$：标准误，反映均值的估计精度
  - 若两个模型的均值差小于约 2 个 $\\mathrm{SE}$，应视为**无显著差别**，再用
    [显著性检验](1315_ML_Tasks_TimeSeries_Eval_SignificanceTest.md)
    验证

## 公平比较清单

1.  **相同的数据划分、标准化、回看窗口、早停规则**；超参数预算相当，见
    [消融与公平比较](1318_ML_Tasks_TimeSeries_Eval_Ablation.md)。
2.  固定 `torch`、`numpy`、`random` 种子与
    `cudnn.deterministic`，但仍要多种子运行（固定种子不等于消除方差）。
3.  报告**均值 ± 标准差**与最差值，不挑选最优种子。
4.  用 [深度集成](1441_ML_Tasks_TimeSeries_Deep_DeepEnsemble.md)
    可以降低对单个种子的敏感度。

## Reference

  - Henderson et al., *Deep Reinforcement Learning that Matters*, AAAI
    2018（方差与可复现性的经典讨论）
  - Bouthillier et al., *Accounting for Variance in Machine Learning
    Benchmarks*, MLSys 2021
  - Qiu et al., *TFB: Towards Comprehensive and Fair Benchmarking of
    Time Series Forecasting Methods*, VLDB 2024
