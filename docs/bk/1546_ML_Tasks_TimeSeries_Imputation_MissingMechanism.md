-----

| Title     | ML Tasks TimeSeries Imputation MissingMechanism        |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T05:10:19Z`                                 |
| Updated @ | `2026-12-05T05:10:19Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1546) |

-----

# MCAR MAR MNAR 缺失机制

处理缺失值之前要先问：**数据为什么缺失？**Rubin（1976）把缺失机制分为三类，它们决定了**哪些插补方法是无偏的**。时序里常见的原因有传感器掉线、通信丢包、设备维护停机、人为不记录（如病人状况好时不再测）。工程层面的缺失处理见
[缺失值与不规则采样](1224_ML_Tasks_TimeSeries_Data_Missing.md)。

## 三类机制

设数据 $X=(X\_{\\text{obs}},X\_{\\text{mis}})$，缺失指示 $M$（1 表示缺失）：

$$ \\text{MCAR: }P(M\\mid X)=P(M),\\qquad \\text{MAR: }P(M\\mid
X)=P(M\\mid X\_{\\text{obs}}),\\qquad \\text{MNAR: }P(M\\mid X)\\
\\text{依赖 }X\_{\\text{mis}} $$

其中：

  - **MCAR（完全随机缺失）**：缺失与任何数据都无关，如随机丢包
  - **MAR（随机缺失）**：缺失只与**已观测**的数据有关，如夜间某传感器更易掉线（与时间这一已观测量相关）
  - **MNAR（非随机缺失）**：缺失与**缺失值本身**有关，如读数超出量程时传感器饱和而不记录、病人情况恶化时频繁测量

## 对比

| 机制   | 例子     | 删除/均值填补 | 常用插补                 | 难度                |
| ---- | ------ | ------- | -------------------- | ----------------- |
| MCAR | 随机丢包   | 无偏但损失信息 | 几乎所有方法               | 低                 |
| MAR  | 夜间离线   | 有偏      | 基于条件模型的插补（多重插补、深度插补） | 中                 |
| MNAR | 超量程不记录 | 有偏      | 需要建模缺失机制（选择模型、模式混合）  | 高，通常**无法由数据本身识别** |

## 时序里的缺失模式

| 模式       | 说明                                                                                   |
| -------- | ------------------------------------------------------------------------------------ |
| 点状随机缺失   | 孤立的点缺失，易插补                                                                           |
| 块状（区间）缺失 | 一段连续缺失，难插补，需要长程上下文                                                                   |
| 变量级缺失    | 某变量整段缺失，需靠变量间相关                                                                      |
| 不规则采样    | 观测时间不等间隔，本质是"其余时间点都缺失"，见 [SSM 的不规则采样](1477_ML_Tasks_TimeSeries_Deep_SSMIrregular.md) |

## 实践要点

1.  **缺失指示本身可能含信息**：在 MNAR 或"信息性缺失"下，把掩码 $M$ 作为特征输入模型常有帮助（GRU-D 即如此，见
    [GRU-D 与 BRITS](1553_ML_Tasks_TimeSeries_Imputation_GRUDBRITS.md)）。
2.  **评估插补**时，人为制造的缺失（通常是 MCAR）可能比真实缺失（MAR/MNAR）容易，要意识到差距，见
    [插补评估与掩码协议](1547_ML_Tasks_TimeSeries_Imputation_EvalMasking.md)。
3.  **不要默认 MCAR**：先检查缺失与时间、其他变量的关系（如缺失率按小时分布）。
4.  缺失如何影响下游任务，见
    [插补对下游任务的影响](1548_ML_Tasks_TimeSeries_Imputation_DownstreamImpact.md)。

## Reference

  - Rubin, *Inference and missing data*, Biometrika, 1976
  - Little & Rubin, *Statistical Analysis with Missing Data*, 3rd ed.,
    Wiley, 2019
  - van Buuren, *Flexible Imputation of Missing Data*, 2nd ed., CRC
    Press, 2018
