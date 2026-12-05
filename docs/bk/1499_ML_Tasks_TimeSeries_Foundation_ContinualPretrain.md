-----

| Title     | ML Tasks TimeSeries Foundation ContinualPretrain       |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T04:55:24Z`                                 |
| Updated @ | `2026-12-05T04:55:24Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1499) |

-----

# 持续预训练与遗忘

基础模型发布后，数据分布会变化：新的传感器、新的业务模式、新的经济周期。**持续预训练（continual
pre-training）**在原模型基础上用**新数据继续训练**，目标是**适应新分布**，同时**不遗忘旧能力**。神经网络的**灾难性遗忘**使这件事并不简单：只用新数据训练会让模型在旧领域上显著退步。

## 遗忘从何而来

对旧任务损失 $L\_{\\text{old}}$ 与新任务损失 $L\_{\\text{new}}$，在新数据上更新参数 $\\theta$
会偏离旧最优点 $\\theta^{\*}$：

$$ \\Delta
L\_{\\text{old}}\\approx\\tfrac12(\\theta-\\theta^{*})^{\\top}H\_{\\text{old}}(\\theta-\\theta^{*}),\\qquad
\\theta\\leftarrow\\theta-\\eta\\nabla L\_{\\text{new}} $$

其中：

  - $H\_{\\text{old}}$：旧任务损失在 $\\theta^{\*}$ 处的
    Hessian，沿其大特征值方向的移动会显著增大旧任务损失
  - $\\eta$：学习率；新数据梯度不考虑旧任务，因此参数沿"对旧任务敏感"的方向漂移

## 缓解方法

| 方法               | 做法                         | 取舍                                                                   |
| ---------------- | -------------------------- | -------------------------------------------------------------------- |
| 经验回放             | 混入一部分旧数据                   | 简单有效；需要保留旧数据                                                         |
| 小学习率 + 预热        | 减小参数漂移                     | 适应速度变慢                                                               |
| 正则化（EWC）         | 对重要参数加二次惩罚，权重由 Fisher 信息给出 | 需要估计重要性                                                              |
| 参数高效微调（LoRA/适配器） | 冻结主干，仅训练少量参数               | 遗忘小；适应能力有限，见 [微调](1295_ML_Tasks_TimeSeries_Foundation_FineTuning.md) |
| 模型融合             | 对新旧权重做插值/平均                | 无需旧数据，需验证                                                            |

## 实践流程

1.  建立**旧领域保留集**与**新领域评估集**，两者都要监控。
2.  先尝试 LoRA 或线性探测，不够再考虑全量继续预训练。
3.  评估要用
    [滚动回测](1314_ML_Tasks_TimeSeries_Eval_Backtesting.md)，避免新数据的时间泄漏到旧评估集。
4.  在 [概念漂移与再训练策略](1329_ML_Tasks_TimeSeries_Engineering_Drift.md)
    的框架下决定触发条件与频率。

## Reference

  - Kirkpatrick et al., *Overcoming catastrophic forgetting in neural
    networks (EWC)*, PNAS, 2017
  - Ke et al., *Continual Pre-training of Language Models*, ICLR 2023
  - Hu et al., *LoRA: Low-Rank Adaptation of Large Language Models*,
    ICLR 2022
