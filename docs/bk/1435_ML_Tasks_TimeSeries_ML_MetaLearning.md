-----

| Title     | ML Tasks TimeSeries ML MetaLearning                    |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T04:39:29Z`                                 |
| Updated @ | `2026-12-05T04:39:29Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1435) |

-----

# 元学习与模型选择

时序预测没有"处处最优"的模型，因此需要回答：\*\*面对一条新序列，该用哪个模型、什么超参数？\*\*常见答案有三类：**交叉验证选择**（最可靠但最贵）、**基于特征的元学习**（便宜但依赖训练分布）、**少样本元学习**（用相似任务快速适应）。本文梳理它们的适用边界。具体实例见
[FFORMA](1250_ML_Tasks_TimeSeries_Classical_Combination.md) 的姊妹篇与
[任务选型决策树](1205_ML_Tasks_TimeSeries_Intro_ModelSelection.md)。

## 三种思路对比

| 思路      | 做法                                                                        | 成本              | 适用       |
| ------- | ------------------------------------------------------------------------- | --------------- | -------- |
| 滚动验证选择  | 对候选模型做 [滚动起点回测](1314_ML_Tasks_TimeSeries_Eval_Backtesting.md)，选误差最小者      | 每条序列 × 每个模型都要训练 | 序列少、预算充足 |
| 特征元学习   | 提取序列特征，学习"特征 → 模型/权重"映射（FFORMS、FFORMA）                                    | 训练一次，推理极便宜      | 序列海量、同质  |
| 少样本元学习  | 在大量相似任务上元训练（MAML 类），新序列少量样本微调                                             | 元训练贵，适应快        | 冷启动、新商品  |
| 基础模型零样本 | 直接用预训练模型，见 [基础模型选型](1298_ML_Tasks_TimeSeries_Foundation_SelectionCost.md) | 无训练             | 数据少、不想调参 |

## 元学习的形式化

把"模型选择"看作监督学习问题：

$$ \\hat m(x)=\\arg\\min\_{m\\in\\mathcal{M}} \\ \\mathbb{E},\[,L(m,\\
y\_{\\text{future}}\\mid x),\] $$

其中：

  - $\\mathcal{M}$：候选模型集合（含超参数配置）
  - $x$：序列的元特征（长度、频率、季节强度、趋势强度、缺失比例、间歇性等）
  - $L$：预测误差，需要在**元训练序列的未来窗口**上度量
  - 学得 $\\hat m(x)$ 后，对新序列只需提特征即可推荐模型

## 实践建议

1.  元特征要**与模型选择相关**：季节强度对 ETS/SARIMA 有用，对树模型意义不大。
2.  元训练集与目标分布越接近越好；跨领域迁移时先在小样本上做回测校验。
3.  优先用**组合**代替硬选择，鲁棒性更好，见
    [预测组合](1250_ML_Tasks_TimeSeries_Classical_Combination.md)。
4.  别忘了基线：季节朴素与 ETS 常常已经够用，元学习的收益应当用
    [显著性检验](1315_ML_Tasks_TimeSeries_Eval_SignificanceTest.md)
    验证。

## Reference

  - Talagala, Hyndman & Athanasopoulos, *Meta-learning how to forecast
    time series*, 2018
  - Prudêncio & Ludermir, *Meta-learning approaches to selecting time
    series models*, Neurocomputing, 2004
  - Finn, Abbeel & Levine, *Model-Agnostic Meta-Learning for Fast
    Adaptation of Deep Networks*, ICML 2017
  - Oreshkin et al., *Meta-learning framework with applications to
    zero-shot time-series forecasting*, AAAI 2021
