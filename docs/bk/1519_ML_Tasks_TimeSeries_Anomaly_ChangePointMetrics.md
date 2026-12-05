-----

| Title     | ML Tasks TimeSeries Anomaly ChangePointMetrics         |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T05:01:08Z`                                 |
| Updated @ | `2026-12-05T05:01:08Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1519) |

-----

# 变点评估指标

变点检测的评估不能直接套用分类指标：真实变点只有**一个时刻**，检测结果几乎不可能**精确命中**，也要考虑**检测延迟**与**误报数量**。因此需要**容忍窗口（margin）**的匹配式指标，以及度量**分割质量**的指标。参考基准评测见
*An Evaluation of Change Point Detection Algorithms*。

## 容忍窗口内的精确率与召回率

设真实变点集合 $\\mathcal{T}^{\*}$，预测集合 $\\hat{\\mathcal{T}}$，容忍边距
$M$。一个预测点与某个**尚未被匹配**的真实点相差不超过 $M$，则算命中（一对一匹配）：

$$ \\mathrm{Prec}=\\frac{|\\mathrm{TP}|}{|\\hat{\\mathcal{T}}|},\\qquad
\\mathrm{Rec}=\\frac{|\\mathrm{TP}|}{|\\mathcal{T}^{\*}|},\\qquad
F\_1=\\frac{2,\\mathrm{Prec},\\mathrm{Rec}}{\\mathrm{Prec}+\\mathrm{Rec}}
$$

其中：

  - $\\mathrm{TP}$：匹配成功的预测变点集合（每个真实变点至多匹配一次）
  - $M$：容忍边距（点数）；$M$ 越大指标越宽松，**必须与结果一起报告**
  - 常把"起点 $t=0$"当作一个必有的变点加入两侧集合，使无变点的序列也能评分

## 其他指标

| 指标                           | 含义                                                                               | 用途         |
| ---------------------------- | -------------------------------------------------------------------------------- | ---------- |
| 检测延迟                         | 预测时刻 − 真实变点时刻（在线场景只算延后）                                                          | 在线检测的核心指标  |
| 平均检测时间 / 平均误报间隔              | 在线 CUSUM 类的 ARL 指标：$\\mathrm{ARL}\_0$（无变点时的平均报警间隔）、$\\mathrm{ARL}\_1$（有变点时的平均延迟） | 阈值设定的理论权衡  |
| Hausdorff / Annotation Error | 预测与真值之间最远的距离 / 平均偏差                                                              | 位置误差       |
| Rand 指数 / 覆盖度 Covering       | 度量**分段**与真实分段的重合程度                                                               | 评估整体分割而非单点 |

**覆盖度**定义（对每个真实段，找到与其重合度最高的预测段）：

$$
\\mathrm{Cover}=\\frac1T\\sum\_{S\\in\\mathcal{S}^{\*}}|S|\\cdot\\max\_{S'\\in\\hat{\\mathcal{S}}}\\frac{|S\\cap
S'|}{|S\\cup S'|} $$

其中：

  - $\\mathcal{S}^{\*},\\hat{\\mathcal{S}}$：真实与预测的分段集合；$|S|$：段长度；$T$：序列总长度
  - 分数在 0 到 1 之间，越大越好；对"漏检/多检"的惩罚按段长度加权

## 实践建议

1.  同时报告 **F1、延迟和误报率**，只看一个会被调参策略"刷分"。
2.  多个标注者对变点位置有分歧，应使用多标注者的平均或取"任一匹配"，见基准评测。
3.  点调整（point adjustment）一类的做法会虚高指标，见 [点调整的陷阱与
    VUS](1306_ML_Tasks_TimeSeries_Anomaly_PointAdjust.md)。
4.  算法见 [在线变点检测
    BOCPD](1517_ML_Tasks_TimeSeries_Anomaly_BOCPD.md)、[变点检测](1405_ML_Tasks_TimeSeries_Classical_ChangePoint.md)。

## Reference

  - van den Burg & Williams, *An Evaluation of Change Point Detection
    Algorithms*, 2020
  - Truong, Oudre & Vayatis, *Selective review of offline change point
    detection methods*, Signal Processing, 2020
  - Page, *Continuous Inspection Schemes*, Biometrika, 1954
