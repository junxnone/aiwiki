-----

| Title     | ML Tasks TimeSeries Anomaly SemiSupervised             |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T05:01:14Z`                                 |
| Updated @ | `2026-12-05T05:01:53Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1520) |

-----

# 半监督异常检测

异常检测的标注极其稀缺：**正常数据很多、异常样本很少甚至为
0**。完全无监督方法不知道"什么样的异常是业务关心的"；完全有监督又缺少标签。**半监督异常检测**在两者之间：假设\*\*只有正常数据（或少量标注异常）\*\*可用，学习"正常"的边界，偏离者即异常。

## 常见设定

| 设定               | 训练数据         | 代表方法                                |
| ---------------- | ------------ | ----------------------------------- |
| 仅正常样本（one-class） | 只有正常         | Deep SVDD、自编码器/预测模型（用正常数据训练，异常时误差大） |
| 少量标注异常           | 大量未标注 + 少量异常 | Deep SAD、异常暴露（Outlier Exposure）     |
| 部分标注             | 少量正常与异常      | 半监督学习、自训练                           |

## Deep SVDD 与 Deep SAD

**Deep SVDD** 把正常数据映射到特征空间中的一个球内，目标是让球尽量小：

$$ \\min\_{\\theta}\\
\\frac1n\\sum\_{i=1}^{n}\\bigl|\\phi\_\\theta(x\_i)-c\\bigr|^2\\
,\\qquad \\text{异常得分 }s(x)=|\\phi\_\\theta(x)-c|^2 $$

其中：

  - $\\phi\_\\theta$：神经网络特征映射；$c$：球心（通常取初始前向输出的均值，且网络无偏置以避免塌缩）
  - 得分越大，越远离正常球心，越可能是异常

**Deep SAD** 加入少量标注异常，使其**远离**球心：

$$ \\min\_\\theta\\
\\frac{1}{n+m}\\sum\_{i=1}^{n}|\\phi\_\\theta(x\_i)-c|^2+\\frac{\\eta}{n+m}\\sum\_{j=1}^{m}\\Bbigl(|phi\_
heta( ilde x\_j)-c|^2bigr)^{y\_j}|\\phi\_\\theta(\\tilde
x\_j)-c\\Bigr|^2\\Bigr)^{,y\_j} $$

其中：

  - $n$：未标注样本数；$m$：标注样本数；$\\tilde x\_j$：标注样本，$y\_j=+1$ 为正常、$y\_j=-1$ 为异常
  - 指数 $y\_j=-1$ 时，对异常样本最小化距离的**倒数**，即把它们推离球心
  - $\\eta$：已标注样本项的权重

## 时序中的应用要点

1.  用正常数据训练的**预测/重构模型**，是最常用的半监督形式，见
    [重构类](1303_ML_Tasks_TimeSeries_Anomaly_Reconstruction.md)、[预测类与对比学习类](1304_ML_Tasks_TimeSeries_Anomaly_PredictionContrastive.md)。
2.  训练集需要**干净**：若混入异常会被模型学成"正常"；可以先用
    [控制图](1299_ML_Tasks_TimeSeries_Anomaly_ControlChart.md) 初筛。
3.  少量标注异常时，可与
    [合成异常注入方法](1522_ML_Tasks_TimeSeries_Anomaly_SyntheticInjection.md)、[主动学习与标注](1521_ML_Tasks_TimeSeries_Anomaly_ActiveLearning.md)
    结合，扩大异常信号。
4.  评估避免 PA 的虚高，见 [点调整的陷阱与
    VUS](1306_ML_Tasks_TimeSeries_Anomaly_PointAdjust.md)。

## Reference

  - Ruff et al., *Deep One-Class Classification (Deep SVDD)*, ICML 2018
  - Ruff et al., *Deep Semi-Supervised Anomaly Detection (Deep SAD)*,
    ICLR 2020
  - Hendrycks, Mazeika & Dietterich, *Deep Anomaly Detection with
    Outlier Exposure*, ICLR 2019
