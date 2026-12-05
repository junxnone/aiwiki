-----

| Title     | ML Tasks TimeSeries Deep MultiStepObjective            |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T04:43:08Z`                                 |
| Updated @ | `2026-12-05T04:43:08Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1448) |

-----

# 多步预测的训练目标

多步预测可以用几种**训练目标**来组织：只监督下一步再递归，或一次监督整个未来窗口，或为每个步长训练独立头。目标选择会改变**误差累积、训练效率与推理一致性**。策略总览见
[滑窗与多步预测四种策略](1252_ML_Tasks_TimeSeries_ML_Multistep.md)，本文聚焦深度模型的训练目标。

## 目标形式

设预测窗口为 $H$ 步：

$$
\\mathcal{L}*{\\text{direct}}=\\frac1H\\sum*{h=1}^{H}\\ell\\bigl(y\_{t+h},\\
\\hat y\_{t+h\\mid t}\\bigr),\\qquad
\\mathcal{L}*{\\text{AR}}=\\sum*{h=1}^{H}\\ell\\bigl(y\_{t+h},\\ \\hat
y\_{t+h}\\bigr)\\ \\ \\text{其中 }\\hat y\_{t+h}=f(\\hat
y\_{t+h-1},\\dots) $$

其中：

  - $\\ell$：单步损失（MSE、MAE、分位数损失等）；$H$：预测步数
  - 直接目标 $\\mathcal{L}\_{\\text{direct}}$：一次前向输出全部 $H$
    步（DLinear、PatchTST 采用）
  - 自回归目标 $\\mathcal{L}\_{\\text{AR}}$：逐步生成，下一步输入可以是真值（teacher
    forcing）或自身预测

## 对比

| 目标                    | 优点        | 缺点                   |
| --------------------- | --------- | -------------------- |
| 直接多输出                 | 无误差累积、推理快 | 各步独立，缺少步间一致性约束       |
| 自回归 + teacher forcing | 训练稳定      | **暴露偏差**：训练用真值、推理用预测 |
| Scheduled Sampling    | 缓解暴露偏差    | 实现与调参更复杂             |
| 每步一个头（direct 策略）      | 各步专用      | 参数量随 $H$ 增长          |

## 实践建议

1.  长序列基准（96 到 720 步）多用**直接多输出**，简单且表现好。
2.  需要生成采样路径或可变长度预测时用自回归，并考虑
    [概率输出头](1268_ML_Tasks_TimeSeries_Deep_ProbabilisticHead.md)。
3.  对近期步长赋予更高权重（折扣损失）可提升短期精度；对整体评估仍应与测试指标一致，见
    [损失函数选择](1446_ML_Tasks_TimeSeries_Deep_LossSelection.md)。
4.  使用 Drop-last 等评估细节时务必遵循统一协议，见
    [长期预测基准协议](1316_ML_Tasks_TimeSeries_Eval_LTSFProtocol.md)。

## Reference

  - Bengio et al., *Scheduled Sampling for Sequence Prediction with
    Recurrent Neural Networks*, NeurIPS 2015
  - Taieb et al., *A review and comparison of strategies for multi-step
    ahead time series forecasting*, Expert Systems with Applications,
    2012
  - Zeng et al., *Are Transformers Effective for Time Series
    Forecasting?*, AAAI 2023
