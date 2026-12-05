-----

| Title     | ML Tasks TimeSeries Anomaly CausalPropagation          |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T05:00:45Z`                                 |
| Updated @ | `2026-12-05T05:00:45Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1515) |

-----

# 因果异常传播

在互联的系统里，一个**根因**故障会沿依赖关系**传播**，使很多下游变量一同变得异常。仅看异常得分排序会把**受害者**也当成根因。**因果异常传播**利用因果/依赖结构区分"**谁先出问题、谁被连累**"，从而做根因定位（Root
Cause Analysis，RCA）。

## 问题设定

给定变量间的有向依赖图 $G=(V,E)$（服务调用图或学出的因果图），以及异常发生时的各变量异常程度 $a\_i$，目标是找到根因集合
$R\\subseteq V$，使得**沿图传播后**能解释观察到的异常模式。

一个简化的传播模型：

$$ a\_i=\\varepsilon\_i+\\sum\_{j\\in\\mathrm{pa}(i)}w\_{ji},a\_j $$

其中：

  - $a\_i$：变量 $i$ 的异常程度；$\\varepsilon\_i$：自身的**内生**异常（只有根因变量不为 0）
  - $\\mathrm{pa}(i)$：$i$ 的父节点（上游依赖）；$w\_{ji}\\ge0$：传播强度
  - 根因就是 $\\varepsilon\_i$ 显著大于 0 的节点；其余节点的异常主要由父节点传来

## 方法分类

| 方法        | 思路                                                                                                                               | 备注                                                                                     |
| --------- | -------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| 基于图的随机游走  | 从异常节点沿反向边游走，访问频率高者为根因（如 MicroRCA、PageRank 类）                                                                                     | 依赖准确的依赖图                                                                               |
| 因果发现 + 打分 | 先学因果图（见 [PCMCI](1562_ML_Tasks_TimeSeries_Causal_PCMCI.md)、[格拉姆因果](1561_ML_Tasks_TimeSeries_Causal_GrangerAdvanced.md)），再沿图找最上游异常 | 因果图质量决定上限                                                                              |
| 反事实 / 干预  | 假设"把变量 $i$ 恢复正常"，看其他异常是否消失                                                                                                       | 需要结构因果模型，见 [干预效应与反事实预测](1566_ML_Tasks_TimeSeries_Causal_InterventionCounterfactual.md) |
| 时间先后      | 谁**最先**偏离正常（异常起始时间）                                                                                                              | 简单有效，对采样粒度敏感                                                                           |

## 实践要点

1.  **时间先后是强线索**：根因通常最先异常；对每个变量做在线变点检测（见 [在线变点检测
    BOCPD](1517_ML_Tasks_TimeSeries_Anomaly_BOCPD.md)）得到起始时间，再结合依赖图。
2.  **服务拓扑**可作为先验图，比纯数据学习更稳；不要完全信任学出的因果图，需要人工核对。
3.  **评估指标**：Top-$k$ 命中率（AC@k）与平均排名（Avg@k）；见
    [多变量异常的变量定位](1513_ML_Tasks_TimeSeries_Anomaly_VariableLocalization.md)
    中的 HitRate。
4.  与 [变量级归因](1516_ML_Tasks_TimeSeries_Anomaly_Attribution.md)
    的区别：归因解释"这个模型为什么给高分"，因果传播解释"系统里**故障怎样扩散**"。

## Reference

  - Wu et al., *MicroRCA: Root Cause Localization of Performance Issues
    in Microservices*, NOMS 2020
  - Meng et al., *Localizing Failure Root Causes in a Microservice
    through Causality Inference*, IWQoS 2020
  - Runge et al., *Detecting and quantifying causal associations in
    large nonlinear time series datasets (PCMCI)*, Science Advances,
    2019
