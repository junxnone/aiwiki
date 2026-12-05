-----

| Title     | ML Tasks TimeSeries Anomaly WeakSupervisionPU          |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T05:03:57Z`                                 |
| Updated @ | `2026-12-05T05:03:57Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1524) |

-----

# 弱监督与 PU 学习

**弱监督**指标签**不完整、不精确或不准确**：只有**区间级/序列级标签**而没有点级标签（不精确）、只标了一部分异常（不完整）、或标签来自规则/告警系统本身有噪声（不准确）。**PU
学习（Positive-Unlabeled
learning）**是其典型形式：只有**已标注的正例（异常）和大量未标注样本**——未标注里既有正常也混有未发现的异常。异常检测在现实里往往就是这种设定。

## 三种弱标注

| 类型        | 例子                 | 对策                    |
| --------- | ------------------ | --------------------- |
| 不精确（粗粒度）  | 只知道"这一天有异常"，不知道哪个点 | 多示例学习（MIL）：包里至少一个实例异常 |
| 不完整       | 只标了已发现的异常          | **PU 学习**，未标注不等于正常    |
| 不准确（噪声标签） | 告警规则产生的伪标签         | 标签噪声鲁棒训练、样本重加权        |

## PU 学习

把未标注样本视为正常会引入偏差。**nnPU** 用无偏风险估计，并对负风险做非负修正：

$$ \\hat R\_{\\text{nnPU}}(g)=\\pi,\\hat R\_P^{+}(g)+\\max\\Bigl{0,\\
\\hat R\_U^{-}(g)-\\pi,\\hat R\_P^{-}(g)\\Bigr} $$

其中：

  - $\\pi$：未标注数据中异常（正类）的**先验比例**，需要估计或由领域经验给出
  - $\\hat R\_P^{+}(g)$：把已标注正例判为正的经验风险；$\\hat
    R\_P^{-}(g)$：把已标注正例判为负的经验风险
  - $\\hat R\_U^{-}(g)$：把未标注样本全部判为负的经验风险；减去 $\\pi\\hat R\_P^{-}$
    以扣除其中混入的正例
  - $\\max{0,\\cdot}$：保证该项非负，避免深度模型过拟合时风险为负

## 多示例学习（区间级标签）

$$ \\hat y\_{\\text{bag}}=\\max\_{t\\in\\text{bag}}\\
f(x\_t)\\quad\\text{或}\\quad \\mathrm{TopK}\\text{-}\\mathrm{mean}*{t}\\
f(x\_t),\\qquad \\mathcal{L}=\\ell\\bigl(y*{\\text{bag}},\\hat
y\_{\\text{bag}}\\bigr) $$

其中：

  - 每个"包（bag）"是一段序列（如一天），含多个窗口 $x\_t$；$y\_{\\text{bag}}$：包是否含异常
  - $f(x\_t)$：窗口异常分数；包分数取最大值（或 Top-K 均值），仅用包标签训练

## 时序中的实践

1.  **先验 $\\pi$ 要保守估计**；错误的先验会使判定偏向一边。
2.  用 [半监督](1520_ML_Tasks_TimeSeries_Anomaly_SemiSupervised.md) 与
    [主动学习](1521_ML_Tasks_TimeSeries_Anomaly_ActiveLearning.md)
    逐步补全标签，让未标注集合更干净。
3.  评估时要意识到"测试集里的未标注异常"会被当成假阳性，指标偏低；用人工复核一部分误报。
4.  与 [合成异常注入](1522_ML_Tasks_TimeSeries_Anomaly_SyntheticInjection.md)
    联合使用：合成异常给出确定的正例，真实告警作为弱标签。

## Reference

  - Kiryo et al., *Positive-Unlabeled Learning with Non-Negative Risk
    Estimator (nnPU)*, NeurIPS 2017
  - Dietterich, Lathrop & Lozano-Pérez, *Solving the multiple instance
    problem with axis-parallel rectangles*, Artificial Intelligence,
    1997
  - Zhou, *A Brief Introduction to Weakly Supervised Learning*, National
    Science Review, 2018
