-----

| Title     | ML Tasks TimeSeries Foundation LOTSA                   |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T04:55:07Z`                                 |
| Updated @ | `2026-12-05T04:55:07Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1496) |

-----

# LOTSA 与大规模预训练语料

**LOTSA（Large-scale Open Time Series Archive）**是随 Moirai
一同发布的**开源大规模时序预训练语料**，汇集了来自多个领域的数据集，总计约
**270
亿个观测点**（论文给出的规模），涵盖能源、交通、气候、销售、经济金融、医疗、云运维等。它回答了基础模型的基础问题：**预训练数据从哪来、怎么组织、怎么避免与评测集重叠**。

## 数据组成（概述）

| 来源领域         | 示例           |
| ------------ | ------------ |
| 能源           | 电力负荷、光伏风电    |
| 交通           | 道路流量、出行      |
| 气候 / 环境      | 气象、空气质量      |
| 销售 / 经济 / 金融 | 零售需求、宏观指标、行情 |
| 医疗           | 生理信号         |
| 云运维          | 监控指标         |

数据覆盖多种采样频率（从秒到年），变量数与序列长度差异很大。

## 构建预训练语料的要点

1.  **统一格式**：按"变量 × 时间"组织，记录频率、起止时间与领域元数据。
2.  **采样权重**：数据集大小悬殊，直接均匀采样会被大数据集淹没，需要对**数据集**加权：

$$ P(d)\\propto n\_d^{\\alpha},\\qquad \\alpha\\in\[0,1\] $$

其中：

  - $n\_d$：数据集 $d$ 的样本（或观测）数；$\\alpha=1$ 对应按规模采样，$\\alpha=0$ 对应数据集间均匀采样
  - 取中间值（如 0.5 左右）可兼顾覆盖面与规模，具体取值依各模型实现

<!-- end list -->

3.  **去重与泄漏控制**：预训练集与评测基准的重叠会使零样本成绩失真，见
    [预训练污染与评估泄漏](1501_ML_Tasks_TimeSeries_Foundation_PretrainContamination.md)、[评估数据污染检查](1402_ML_Tasks_TimeSeries_Eval_Contamination.md)。
4.  **合成数据补充**：见 [KernelSynth
    合成预训练](1497_ML_Tasks_TimeSeries_Foundation_KernelSynth.md)。

## 其他预训练语料

| 语料                                     | 特点                                                                   |
| -------------------------------------- | -------------------------------------------------------------------- |
| Monash Time Series Forecasting Archive | 多领域预测数据集合，常被用作评测与预训练                                                 |
| Chronos 训练语料                           | 公开数据 + 合成数据                                                          |
| Time-300B（Time-MoE）                    | 规模更大的语料，见 [Time-MoE](0662_ML_Tasks_TimeSeries_Foundation_TimeMoE.md) |
| Timer 的 UTSD                           | 单变量时序数据集，见 [Timer](0656_ML_Tasks_TimeSeries_Foundation_Timer.md)     |

## Reference

  - Woo et al., *Unified Training of Universal Time Series Forecasting
    Transformers*, ICML 2024（LOTSA 的发布）
  - Godahewa et al., *Monash Time Series Forecasting Archive*, NeurIPS
    Datasets and Benchmarks 2021
  - Salesforce LOTSA 数据集（Hugging Face：Salesforce/lotsa\_data）
