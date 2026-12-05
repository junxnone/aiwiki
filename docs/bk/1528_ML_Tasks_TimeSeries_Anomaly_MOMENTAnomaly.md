-----

| Title     | ML Tasks TimeSeries Anomaly MOMENTAnomaly              |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T05:04:20Z`                                 |
| Updated @ | `2026-12-05T05:04:20Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1528) |

-----

# 基础模型异常检测 MOMENT

**MOMENT**
是通过**掩码重构**预训练的开源时序基础模型，天然适合**重构式异常检测**：用预训练模型重构输入，**重构误差大的位置**即异常。它支持**零样本**异常检测（无需在目标数据上训练），也可以做少量微调。模型本身见
[MOMENT](0659_ML_Tasks_TimeSeries_Foundation_MOMENT.md)。

## 做法

MOMENT 以 patch 为单位，用**掩码重构**预训练；做异常检测时对输入做重构，逐点计算误差：

$$ s\_t=\\bigl(x\_t-\\hat x\_t\\bigr)^2,\\qquad \\hat
x=\\mathrm{MOMENT}\\bigl(x\\bigr),\\qquad \\text{异常：}\\ s\_t\>\\tau $$

其中：

  - $x\_t$：输入窗口里第 $t$ 点的值；$\\hat x\_t$：预训练模型的重构值
  - $s\_t$：该点的重构误差（异常得分）；$\\tau$：阈值，可由正常期分数分位数确定，见
    [阈值选择](1307_ML_Tasks_TimeSeries_Anomaly_Threshold.md)
  - 预训练使模型学到"典型模式"，异常点无法被良好重构

## 使用要点

| 要点      | 说明                                                                                     |
| ------- | -------------------------------------------------------------------------------------- |
| 输入长度    | 固定窗口（如 512），长序列需滑窗，并对重叠区域的误差取平均                                                        |
| 零样本     | 无需训练，开箱即用；在不同领域效果差异大                                                                   |
| 少量微调    | 可对目标领域的**正常数据**做轻量微调，提升重构贴合度，见 [微调](1295_ML_Tasks_TimeSeries_Foundation_FineTuning.md) |
| 与专用模型对比 | 在统一基准下零样本性能中等，微调后更有竞争力，需要 [TSB-AD](1308_ML_Tasks_TimeSeries_Anomaly_TSBAD.md) 验证       |

## 局限

1.  **泛化过强**：基础模型能重构很多"非典型"片段，导致漏检；与
    [重构类](1303_ML_Tasks_TimeSeries_Anomaly_Reconstruction.md)
    的通病相同。
2.  噪声大或周期强的序列需要**归一化**，见
    [RevIN](1229_ML_Tasks_TimeSeries_Data_RevIN.md)。
3.  评估避免 PA 虚高，见 [点调整的陷阱与
    VUS](1306_ML_Tasks_TimeSeries_Anomaly_PointAdjust.md)。
4.  也可考虑**预测式**检测：用
    [Chronos](0660_ML_Tasks_TimeSeries_Foundation_Chronos.md)
    等预测下一段，预测误差作为异常得分，二者互补。

## Reference

  - Goswami et al., *MOMENT: A Family of Open Time-series Foundation
    Models*, ICML 2024
  - Schmidl, Wenig & Papenbrock, *Anomaly Detection in Time Series: A
    Comprehensive Evaluation*, PVLDB, 2022
  - Liu & Paparrizos, *The Elephant in the Room: Towards A Reliable
    Time-Series Anomaly Detection Benchmark (TSB-AD)*, NeurIPS 2024
