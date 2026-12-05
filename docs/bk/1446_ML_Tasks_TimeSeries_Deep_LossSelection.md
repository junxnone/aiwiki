-----

| Title     | ML Tasks TimeSeries Deep LossSelection                 |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T04:42:57Z`                                 |
| Updated @ | `2026-12-05T04:42:57Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1446) |

-----

# 损失函数选择 MSE MAE Huber

训练损失决定模型**预测的是分布的哪个统计量**，也决定对异常值的敏感程度。时序预测里最常用的是 MSE、MAE、Huber
与分位数损失；选错损失会出现"评估看 MAE，训练却用 MSE"之类的目标不一致。评估指标见 [MAE
MSE RMSE 与尺度问题](1310_ML_Tasks_TimeSeries_Metrics_MAEMSE.md)，通用损失见
[损失函数](0281_ML_Arch_Func_LossFunction.md)。

## 常用损失

$$ \\mathcal{L}*{\\text{MSE}}=\\tfrac1n\\sum e\_i^2,\\quad
\\mathcal{L}*{\\text{MAE}}=\\tfrac1n\\sum |e\_i|,\\quad
\\mathcal{L}\_{\\delta}=\\tfrac1n\\sum\\begin{cases}\\tfrac12
e\_i^2,&|e\_i|\\le\\delta\\
\\delta\\bigl(|e\_i|-\\tfrac12\\delta\\bigr),&|e\_i|\>\\delta\\end{cases}
$$

其中：

  - $e\_i=y\_i-\\hat y\_i$：预测误差
  - $\\delta$：Huber 的阈值，小于 $\\delta$ 的误差按平方（光滑），大于则按线性（抗异常值）
  - MSE 的最优解是**条件均值**；MAE 的最优解是**条件中位数**；分位数损失给出任意分位数

## 选择指南

| 损失         | 对异常值        | 最优预测        | 适用                                                                                |
| ---------- | ----------- | ----------- | --------------------------------------------------------------------------------- |
| MSE        | 敏感          | 均值          | 需要无偏均值、误差近似高斯                                                                     |
| MAE        | 稳健          | 中位数         | 有尖峰/异常值、间歇需求、评估看 MAE                                                              |
| Huber      | 折中          | 介于二者        | 想兼顾可导与鲁棒                                                                          |
| 分位数损失      | 取决于 $\\tau$ | $\\tau$ 分位数 | 概率预测、库存服务水平                                                                       |
| MASE/尺度化损失 | —           | —           | 多序列量纲不同，需要尺度归一化，见 [MAPE sMAPE MASE](1311_ML_Tasks_TimeSeries_Metrics_MAPEMASE.md) |

## 实践建议

1.  **训练损失与评估指标尽量一致**；若业务看 MAE，就用 MAE 或 Huber 训练。
2.  多序列混合训练时先做 [RevIN](1229_ML_Tasks_TimeSeries_Data_RevIN.md)
    或尺度化，否则大量纲序列主导梯度。
3.  间歇需求用 MSE 会被零值拖向均值；考虑 Tweedie 或分位数目标。
4.  报告结果前，对 MSE 与 MAE **同时**汇报，避免只挑有利指标。

## Reference

  - Huber, *Robust Estimation of a Location Parameter*, Annals of
    Mathematical Statistics, 1964
  - Koenker & Bassett, *Regression Quantiles*, Econometrica, 1978
  - Hyndman & Koehler, *Another look at measures of forecast accuracy*,
    International Journal of Forecasting, 2006
