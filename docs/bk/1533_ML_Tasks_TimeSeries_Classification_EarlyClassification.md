-----

| Title     | ML Tasks TimeSeries Classification EarlyClassification |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T05:06:23Z`                                 |
| Updated @ | `2026-12-05T05:06:23Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1533) |

-----

# 早期分类

很多应用需要**在序列还没结束时就给出判断**：心电监护要尽早发现心梗，设备监测要在故障完全显现前报警。**早期时间序列分类（ETSC）**要在**准确率**与\*\*earliness（越早越好）\*\*之间权衡：看得越多越准，但等得越久价值越低。

## 目标

设序列长度为 $T$，在时刻 $\\tau$ 做出决策（观察了前 $\\tau$ 个点），则：

$$ \\mathrm{Earliness}=\\frac{\\tau}{T},\\qquad
\\mathrm{HM}=\\frac{2,(1-\\mathrm{Earliness})\\cdot
\\mathrm{Acc}}{(1-\\mathrm{Earliness})+\\mathrm{Acc}} $$

其中：

  - $\\tau$：做出决策的时刻；$\\mathrm{Earliness}\\in(0,1\]$，**越小越早**
  - $\\mathrm{Acc}$：此时的分类准确率；$\\mathrm{HM}$：对"（1 −
    earliness）"与准确率的调和平均，同时奖励早与准
  - 另一种做法是用**代价函数**：$\\mathrm{Cost}=\\alpha,\\mathrm{Err}+(1-\\alpha),\\mathrm{Earliness}$，$\\alpha$
    反映业务对准确与及时的偏好

## 方法

| 方法               | 做法                              | 特点       |
| ---------------- | ------------------------------- | -------- |
| 最小预测长度（ECTS）     | 对每个训练序列找到分类稳定的最短前缀              | 早期经典方法   |
| 概率阈值（TEASER）     | 用一个"一类 SVM"判断当前预测是否可信，连续多次一致才输出 | 兼顾稳定性，可调 |
| 强化学习/停止规则        | 学习"继续观察还是停止"的策略                 | 灵活，训练复杂  |
| 深度方法（如 EARLIEST） | 联合训练分类器与停止决策                    | 端到端      |

TEASER 的核心思想：在多个固定观察长度上训练分类器，**只有当置信度足够高且连续 $v$ 次预测一致时才触发**：

$$ \\text{触发条件：}\\ \\ \\max\_k P(y=k\\mid
X\_{1:\\tau\_i})\\ge\\theta\_i\\ \\ \\text{且}\\ \\ \\hat y\_{i}=\\hat
y\_{i-1}=\\cdots=\\hat y\_{i-v+1} $$

其中：

  - $\\tau\_i$：第 $i$ 个观察长度；$P(y=k\\mid X\_{1:\\tau\_i})$：基于前 $\\tau\_i$
    个点的类别后验；$\\theta\_i$：置信阈值
  - $v$：要求连续一致的次数，用于抑制早期的偶然波动

## 实践建议

1.  评估要同时报告**准确率与 earliness**，并画**准确率—earliness 曲线**，避免只展示一个有利的工作点。
2.  类别区分度往往集中在序列的**某段**（如 QRS 波），早期分类可借助
    [可解释性](1543_ML_Tasks_TimeSeries_Classification_CAM.md)
    定位关键位置。
3.  与 [在线异常检测](1525_ML_Tasks_TimeSeries_Anomaly_StreamingRRCFHTM.md)
    的差异：后者无标签、检测偏离；早期分类有标签，目标是识别类别。
4.  不等长与流式输入的处理，见
    [任务定义](1530_ML_Tasks_TimeSeries_Classification_TaskDefinition.md)。

## Reference

  - Xing, Pei & Yu, *Early Classification on Time Series*, Knowledge and
    Information Systems, 2012
  - Schäfer & Leser, *TEASER: early and accurate time series
    classification*, Data Mining and Knowledge Discovery, 2020
  - Hartvigsen et al., *Adaptive-Halting Policy Network for Early
    Classification*, KDD 2019
