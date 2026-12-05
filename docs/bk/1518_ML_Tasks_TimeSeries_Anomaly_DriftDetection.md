-----

| Title     | ML Tasks TimeSeries Anomaly DriftDetection             |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T05:01:02Z`                                 |
| Updated @ | `2026-12-05T05:01:02Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1518) |

-----

# 漂移检测 ADWIN DDM

**概念漂移**指数据分布或"输入到输出的关系"随时间变化，导致**已部署模型的性能下降**。**漂移检测**通常监控模型的**错误率或预测误差流**，发现显著变化即触发报警或重新训练。**ADWIN**
与 **DDM** 是两个经典的**流式**检测器，常用于
[概念漂移与再训练策略](1329_ML_Tasks_TimeSeries_Engineering_Drift.md)。

## DDM（Drift Detection Method）

对二分类错误流，把错误率 $p\_t$ 当作伯努利过程，监控其均值与标准差，记录历史最小值：

$$ s\_t=\\sqrt{\\tfrac{p\_t(1-p\_t)}{t}},\\qquad \\text{警告：}\\
p\_t+s\_t\\ge p\_{\\min}+2s\_{\\min},\\qquad \\text{漂移：}\\ p\_t+s\_t\\ge
p\_{\\min}+3s\_{\\min} $$

其中：

  - $p\_t$：到 $t$ 时刻的累计错误率；$s\_t$：其标准差
  - $p\_{\\min},s\_{\\min}$：历史上 $p+s$ 取最小值时对应的值
  - 超过"警告"阈值开始缓存样本；超过"漂移"阈值则宣告漂移并重置

## ADWIN（Adaptive Windowing）

维护一个**可变长度窗口** $W$，每当窗口可以分成两个子窗口 $W\_0,W\_1$ 且均值差显著时，就丢弃旧的一半：

$$
\\bigl|\\hat\\mu\_{W\_0}-\\hat\\mu\_{W\_1}\\bigr|\>\\varepsilon\_{\\text{cut}},\\qquad
\\varepsilon\_{\\text{cut}}=\\sqrt{\\tfrac{1}{2m}\\ln\\tfrac{4|W|}{\\delta}},\\quad
m=\\tfrac{1}{1/|W\_0|+1/|W\_1|} $$

其中：

  - $\\hat\\mu\_{W\_0},\\hat\\mu\_{W\_1}$：两个子窗口的平均值（如误差均值）；$|W\_0|,|W\_1|$：子窗口长度
  - $\\delta$：置信参数（越小越保守）；$m$：两子窗口长度的调和均值
  - 当差超过阈值，认为分布已变，丢掉较旧的子窗口；窗口大小自动适应变化速度，且有理论保证

## 对比与选择

| 方法                   | 输入         | 优点                                                           | 局限          |
| -------------------- | ---------- | ------------------------------------------------------------ | ----------- |
| DDM / EDDM           | 错误率流（需要标签） | 简单、低开销                                                       | 对缓慢漂移不敏感    |
| ADWIN                | 任意数值流      | 自适应窗口、有理论保证                                                  | 内存与计算略高     |
| Page-Hinkley / CUSUM | 均值变化       | 轻量，见 [控制图](1299_ML_Tasks_TimeSeries_Anomaly_ControlChart.md) | 需调参数        |
| 无标签方法（分布距离 KS/MMD）   | 输入特征分布     | **无需标签**，适合标签延迟场景                                            | 输入漂移不一定影响性能 |

## 实践要点

1.  预测任务的标签（真实值）**滞后到达**，可用
    [滚动回测](1314_ML_Tasks_TimeSeries_Eval_Backtesting.md)
    的误差流作为输入。
2.  同时监控**输入分布**与**误差**：输入漂移是预警，误差漂移才是确认。
3.  触发后的动作：预警 → 微调/重训练 → 回滚，见
    [预测监控与回溯评估](1330_ML_Tasks_TimeSeries_Engineering_Monitoring.md)。
4.  与 [在线变点检测 BOCPD](1517_ML_Tasks_TimeSeries_Anomaly_BOCPD.md)
    的差异：BOCPD 针对**数据本身**的变点，这里针对**模型误差流**。

## Reference

  - Gama et al., *Learning with Drift Detection (DDM)*, SBIA 2004
  - Bifet & Gavaldà, *Learning from Time-Changing Data with Adaptive
    Windowing (ADWIN)*, SDM 2007
  - Gama et al., *A Survey on Concept Drift Adaptation*, ACM Computing
    Surveys, 2014
