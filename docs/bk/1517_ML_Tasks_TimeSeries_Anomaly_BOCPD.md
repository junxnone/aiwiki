-----

| Title     | ML Tasks TimeSeries Anomaly BOCPD                      |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T05:00:57Z`                                 |
| Updated @ | `2026-12-05T05:00:57Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1517) |

-----

# 在线变点检测 BOCPD

**变点**是序列统计性质（均值、方差、斜率、分布）发生突变的时刻。**在线变点检测**要在数据**逐点到达**时实时判断"是否刚刚发生了变点"。\*\*BOCPD（Bayesian
Online Changepoint Detection）\*\*用贝叶斯方法维护"**距离上一个变点已过去多少步（run
length）**"的后验分布，每来一个新点就递推更新，是最经典的在线方法。离线方法见
[变点检测](1405_ML_Tasks_TimeSeries_Classical_ChangePoint.md)。

## Run length 递推

设 $r\_t$ 为时刻 $t$ 的运行长度（自上次变点起的点数）。每来一个观测 $x\_t$：

$$ P(r\_t=r+1,\\ x\_{1:t})=P(r\_{t-1}=r,\\
x\_{1:t-1}),\\pi\_r,(1-H),\\qquad P(r\_t=0,\\
x\_{1:t})=\\sum\_{r}P(r\_{t-1}=r,\\ x\_{1:t-1}),\\pi\_r,H $$

其中：

  - $\\pi\_r=P(x\_t\\mid r\_{t-1}=r,\\ x\_{t-r}^{(r)})$：在当前运行长度 $r$
    下的**预测概率**（用共轭先验的预测分布，如正态—逆伽马）
  - $H$：**危险函数**（hazard），即每步发生变点的先验概率，常取常数 $1/\\lambda$，$\\lambda$ 为期望段长
  - 第一式表示"没有变点，运行长度 $+1$"；第二式表示"有变点，运行长度归零"，把所有旧的 $r$ 累加
  - 归一化后得到 $P(r\_t\\mid x\_{1:t})$；若 $P(r\_t=0)$ 或最大概率的 $r\_t$
    突然变小，则判定变点

## 特点

| 方面   | 说明                                        |
| ---- | ----------------------------------------- |
| 在线   | 每步 $O(\\text{活跃 run length 数})$，可剪枝使其近似常数 |
| 不确定性 | 输出变点位置的**后验分布**，而非单点                      |
| 模型   | 需要给出段内的生成模型（高斯、泊松、AR 等）；可使用共轭先验保证闭式更新     |
| 局限   | 对 hazard 与先验超参数敏感；非共轭模型需近似；多变量扩展计算量增加     |

## 与相关概念的区别

  - **变点**是分布的**永久性**变化；**异常**是点或短时偏离，见
    [异常检测总览](0609_ML_Tasks_TimeSeries_Anomaly.md)。
  - 与**概念漂移**检测相关但对象不同：漂移针对**预测误差**流，见 [漂移检测 ADWIN
    DDM](1518_ML_Tasks_TimeSeries_Anomaly_DriftDetection.md)。
  - 评估变点检测要使用专门指标（检测延迟、容忍窗口内的 F1），见
    [变点评估指标](1519_ML_Tasks_TimeSeries_Anomaly_ChangePointMetrics.md)。

## Reference

  - Adams & MacKay, *Bayesian Online Changepoint Detection*, 2007
  - Aminikhanghahi & Cook, *A Survey of Methods for Time Series Change
    Point Detection*, Knowledge and Information Systems, 2017
  - van den Burg & Williams, *An Evaluation of Change Point Detection
    Algorithms*, 2020
