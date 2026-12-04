-----

| Title     | ML Tasks TimeSeries Anomaly AlertReduction             |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-03T04:14:18Z`                                 |
| Updated @ | `2026-12-04T03:49:47Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1309) |

-----

# 告警降噪与根因分析

> **异常检测评估与落地系列**：[异常检测基准 SMD MSL SWaT
> UCR-Anomaly](1222_ML_Tasks_TimeSeries_Data_AnomalyBenchmarks.md)（数据集清单）→
> [基准 TSB-AD 与数据质量问题](1308_ML_Tasks_TimeSeries_Anomaly_TSBAD.md)（基准缺陷）→
> [点调整 PA 的陷阱与 VUS
> 指标](1306_ML_Tasks_TimeSeries_Anomaly_PointAdjust.md)（指标）→
> [阈值选择 POT
> 与动态阈值](1307_ML_Tasks_TimeSeries_Anomaly_Threshold.md)（阈值）→
> [告警降噪与根因分析](1309_ML_Tasks_TimeSeries_Anomaly_AlertReduction.md)（告警）。

异常检测模型产出的是**异常分数/异常点**，而运维、产线需要的是**可行动的告警**：数量少、不重复、不抖动，并能指出\*\*"哪里出了问题、为什么"**。把检测结果直接变成告警，往往导致**告警风暴\*\*（一个故障触发数百条告警）、**告警疲劳**（人们开始忽略告警），以及**无法定位根因**。本文介绍从"分数"到"可行动告警"的后处理：**降噪（去抖、聚合、抑制）**与**根因分析（RCA）**。阈值见
[阈值选择 POT 与动态阈值](1307_ML_Tasks_TimeSeries_Anomaly_Threshold.md)，场景见
[AIOps 与运维指标](1203_ML_Tasks_TimeSeries_Scenario_AIOps.md)。

## 从分数到告警的流水线

``` mermaid
flowchart LR
    S["异常分数 每指标"] --> T["阈值 与 持续时间"]
    T --> D["去抖 滞回 冷却"]
    D --> A["聚合 时间窗 与 同源"]
    A --> C["关联 拓扑 依赖 相关性"]
    C --> R["根因候选 排序"]
    R --> N["通知 分级 路由"]
    N --> F["反馈 人工确认 回流 优化"]
```

图中：逐级把原始分数变成聚合后的、带根因线索的、分级的通知，并回收反馈。结论：**检测、降噪、定位、通知**是一个闭环，单独优化其中一环收益有限。

## 告警降噪

| 技术                          | 做法                            | 解决的问题              |
| --------------------------- | ----------------------------- | ------------------ |
| **持续时间/多数表决**               | 连续 $n$ 个点或 $m$ 次中 $k$ 次超阈才报   | 单点毛刺               |
| **滞回（hysteresis）**          | 触发阈值高、恢复阈值低                   | 阈值附近反复抖动（flapping） |
| **冷却/抑制（cooldown / dedup）** | 同一告警一段时间内只发一次，相同指纹合并          | 重复告警               |
| **时间聚合**                    | 将时间窗内的告警合并为一个**事件**（incident） | 一次故障多条告警           |
| **同源聚合**                    | 同主机/服务/集群的告警合并                | 范围爆炸               |
| **静默/维护窗口**                 | 变更、发布、演练期间屏蔽                  | 已知引起的告警            |
| **依赖抑制**                    | 上游故障时抑制下游症状告警（如宕机时抑制其上的应用告警）  | 级联告警               |
| **告警相关性聚类**                 | 按相似度（共现、指标相关）聚类               | 症状告警归并             |
| **动态严重度**                   | 依据影响面、持续时间、业务重要度分级            | 优先级                |
| **异常评分校准**                  | 把分数映射到"误报概率"或"置信度"            | 排序依据               |

聚合的核心度量——**告警压缩比**与**漏掉真实事件**的权衡：

$$ \\text{压缩比}=\\frac{\\text{原始告警数}}{\\text{事件数}},\\qquad
\\text{事件召回}=\\frac{\\text{被检出的真实事件数}}{\\text{真实事件总数}} $$

其中：压缩比越大，值班人员负担越小；事件召回衡量降噪是否"误杀"了真实事件。两者应同时报告，**不能只追求压缩**。

## 多指标异常的汇总

一个服务有上百个指标，各自检测后需要**汇总到实体层**：

| 方式                 | 说明                                                                                                                                                                          |
| ------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **加权投票**           | 按指标重要性（延迟、错误率权重高）加权                                                                                                                                                         |
| **取 top-$k$ 异常指标** | 只保留分数最高的若干个                                                                                                                                                                 |
| **多变量模型**          | 直接用多变量检测（PCA、USAD 等）得到实体级分数，并给出变量贡献，见 [PCA 与残差方法](1301_ML_Tasks_TimeSeries_Anomaly_PCAResidual.md)、[重构类 USAD 与 LSTM-AE](1303_ML_Tasks_TimeSeries_Anomaly_Reconstruction.md) |
| **黄金信号**           | 以延迟、流量、错误、饱和度（USE/RED/Golden signals）为主                                                                                                                                     |

## 根因分析（RCA）

目标：在告警或异常事件发生后，**找出最可能的根因**（哪个服务/实例/指标/变更）。

| 方法               | 原理                                  | 说明                                                                                   |
| ---------------- | ----------------------------------- | ------------------------------------------------------------------------------------ |
| **变量贡献**         | 多变量检测的重构误差贡献图                       | 快速给出"哪些指标异常最大"，但有污染效应，见 [PCA 与残差方法](1301_ML_Tasks_TimeSeries_Anomaly_PCAResidual.md) |
| **时间先后**         | 先异常的指标更可能靠近根因                       | 需异常起点精确，见 [异常值与突变点处理](1225_ML_Tasks_TimeSeries_Data_Outliers.md)                     |
| **拓扑/依赖图传播**     | 沿调用链/依赖图向上游追溯；**PageRank / 随机游走**打分 | 需要拓扑（服务依赖、网络）                                                                        |
| **因果发现**         | **格兰杰因果**、PCMCI、PC 算法，找指标间因果方向      | 时序对因果发现有帮助，但假设强；可只用于缩小范围                                                             |
| **相关性分析**        | 与目标指标最相关的异常指标                       | 相关不等于因果                                                                              |
| **变更关联**         | 把异常与发布/配置/扩缩容事件的时间对齐                | 工程上很有效                                                                               |
| **日志/追踪融合**      | 结合 trace 错误、日志模式                    | 多模态 RCA                                                                              |
| **LLM/Agent 辅助** | 汇总指标、日志、变更，生成根因假设并给证据               | 可解释，需验证，见 [LLM 零样本异常检测](1305_ML_Tasks_TimeSeries_Anomaly_LLMZeroShot.md)             |
| **规则/知识库**       | 专家规则、故障案例库（CBR）匹配                   | 对已知故障快                                                                               |

格兰杰因果的检验（指标 $x$ 是否对 $y$ 有预测增益）：

$$
y\_t=\\sum\_{i=1}^{p}a\_i,y\_{t-i}+\\sum\_{i=1}^{p}b\_i,x\_{t-i}+\\epsilon\_t,\\qquad
H\_0:\\ b\_1=\\dots=b\_p=0 $$

其中：$p$ 为滞后阶数；若拒绝 $H\_0$（F 检验），说明 $x$ 的过去对预测 $y$ 有额外帮助，称 $x$ **格兰杰引起**
$y$。它基于预测意义的"因果"，不等同于真正的因果，需结合拓扑与领域知识；与向量自回归相关，见 [向量自回归
VAR](1244_ML_Tasks_TimeSeries_Classical_VAR.md)。

## 评估与反馈

| 指标                     | 说明                         |
| ---------------------- | -------------------------- |
| **精确率（Precision）**     | 告警中真实需处理的比例（避免疲劳）          |
| **事件召回**               | 真实事件被检出的比例                 |
| **检测延迟（TTD）**          | 故障发生到首次告警的时间               |
| **平均修复时间（MTTR）**       | RCA 是否缩短定位时间               |
| **告警量 / 值班负担**         | 每人每天告警数                    |
| **RCA 命中率（Top-k 准确率）** | 根因出现在前 $k$ 个候选中的比例         |
| **人工反馈回流**             | 处理人员标记"误报/有效"，更新阈值、抑制规则、模型 |

## 代码（简化示例）

``` python
import numpy as np, pandas as pd

def to_events(alarm_ts, gap="10min"):
    """把告警时间戳按间隔聚合为事件"""
    s = pd.Series(1, index=pd.to_datetime(alarm_ts)).sort_index()
    grp = (s.index.to_series().diff() > pd.Timedelta(gap)).cumsum()
    return s.groupby(grp.values).apply(lambda g: (g.index[0], g.index[-1], len(g)))

def hysteresis(score, hi, lo):
    on, out = False, np.zeros(len(score), bool)
    for t, v in enumerate(score):
        on = (v > hi) or (on and v > lo)
        out[t] = on
    return out

# 格兰杰因果（statsmodels）
from statsmodels.tsa.stattools import grangercausalitytests
# res = grangercausalitytests(df[["y", "x"]], maxlag=5)       # 看 F 检验 p 值

# 贡献排序：对重构误差按变量排序，取 top-3 作为根因候选
contrib = (X_test - X_recon) ** 2
top = np.argsort(-contrib.mean(0))[:3]
```

## 实务建议

1.  **先做降噪再追求更准的检测**：去抖 + 聚合 + 抑制通常能把告警量降一个数量级；
2.  告警必须**可行动**：附带指标曲线、近期变更、相关指标与根因候选；
3.  建立**反馈闭环**：人工确认结果用于调阈值与白名单；
4.  区分**症状**与**根因**告警，仅对根因级通知；
5.  基准评估时关注事件级、延迟指标，见 [点调整 PA 的陷阱与 VUS
    指标](1306_ML_Tasks_TimeSeries_Anomaly_PointAdjust.md)；
6.  上线后监控告警质量与漂移，见
    [预测监控与回溯评估](1330_ML_Tasks_TimeSeries_Engineering_Monitoring.md)。

## Reference

  - [Pham et al., Root Cause Analysis for Microservices based on Causal
    Inference: How Far Are We? (ASE 2024,
    arXiv 2408.13729)](https://arxiv.org/abs/2408.13729)
  - [Soldani & Brogi, Anomaly Detection and Failure Root Cause Analysis
    in (Micro)Service-Based Cloud Applications: A Survey (ACM
    CSUR, 2022, arXiv 2105.12378)](https://arxiv.org/abs/2105.12378)
  - [Granger, Investigating Causal Relations by Econometric Models and
    Cross-spectral Methods
    (Econometrica, 1969)](https://doi.org/10.2307/1912791)
  - [Google SRE Book - Monitoring Distributed
    Systems](https://sre.google/sre-book/monitoring-distributed-systems/)
