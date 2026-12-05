-----

| Title     | ML Tasks TimeSeries Deep CurriculumMultiTask           |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T04:43:02Z`                                 |
| Updated @ | `2026-12-05T04:43:02Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1447) |

-----

# 课程学习与多任务训练

**课程学习**按"由易到难"安排训练样本或任务；**多任务训练**让一个模型同时学习多个相关目标。两者在时序里的意义是：长预测步比短预测步难、噪声大的序列比平滑序列难，而预测、插补、异常检测共享相同的表示。它们能缓解过拟合、提高小数据下的泛化。

## 课程学习

| 课程维度  | 做法                           |
| ----- | ---------------------------- |
| 预测长度  | 先训练短 horizon，逐步加长到目标 horizon |
| 回看长度  | 先短窗口，再延长                     |
| 噪声/难度 | 先训练平滑、规律性强的序列，再加入噪声序列        |
| 采样权重  | 按当前损失或"可学习性"动态调整样本权重（自步学习）   |

注意：对 horizon 的课程要保证**最终阶段与评估设置一致**，并避免在验证期混入未来信息，见
[训练验证划分](1274_ML_Tasks_TimeSeries_Deep_TrainingSplit.md)。

## 多任务训练

联合损失通常为加权和：

$$ \\mathcal{L}=\\sum\_{k=1}^{K}\\lambda\_k,\\mathcal{L}\_k,\\qquad
\\mathcal{L}\_k\\in{\\text{预测},\\ \\text{掩码重构},\\ \\text{分类},\\
\\text{分位数}} $$

其中：

  - $K$：任务数；$\\mathcal{L}\_k$：第 $k$ 个任务的损失
  - $\\lambda\_k$：任务权重，可固定、按不确定性自动学习（Kendall
    等）、或用梯度冲突消解（PCGrad、GradNorm）
  - 共享编码器 + 各任务头，是
    [MOMENT](0659_ML_Tasks_TimeSeries_Foundation_MOMENT.md)、[TimesNet](0631_ML_Tasks_TimeSeries_Deep_TimesNet.md)
    这类通用模型的做法

## 典型组合

  - **预测 + 掩码重构**：重构任务起到正则作用，见
    [SimMTM](1288_ML_Tasks_TimeSeries_Generative_SimMTM.md)。
  - **点预测 + 分位数**：同一骨干输出均值与多个分位数。
  - **多 horizon 联合**：同时监督多个步长，见
    [多步预测的训练目标](1448_ML_Tasks_TimeSeries_Deep_MultiStepObjective.md)。

负迁移是主要风险：任务冲突时先单独训练基线，再逐个加入任务，并监控每个任务的验证指标。

## Reference

  - Bengio et al., *Curriculum Learning*, ICML 2009
  - Kendall, Gal & Cipolla, *Multi-Task Learning Using Uncertainty to
    Weigh Losses*, CVPR 2018
  - Yu et al., *Gradient Surgery for Multi-Task Learning (PCGrad)*,
    NeurIPS 2020
