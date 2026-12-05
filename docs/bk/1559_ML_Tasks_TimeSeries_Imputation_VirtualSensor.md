-----

| Title     | ML Tasks TimeSeries Imputation VirtualSensor           |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T05:13:10Z`                                 |
| Updated @ | `2026-12-05T05:13:10Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1559) |

-----

# 虚拟传感器与重构

**虚拟传感器（软测量，Soft
Sensor）**用**易测的变量**去**估计难测或昂贵的变量**：例如用温度、压力、流量估计**产品质量**、**化学成分**、**轴承内部温度**。它本质是**时序回归/重构**——给定相关传感器的时间序列，输出目标变量的序列。它的价值是**降低成本、补偿传感器故障、提高测量频率**（实验室化验可能一天一次，而过程变量是秒级）。

## 任务形式

| 类型        | 输入 → 输出                | 例子                                                                         |
| --------- | ---------------------- | -------------------------------------------------------------------------- |
| 软测量（推断）   | 易测过程变量 → 难测质量变量        | 由炉温压力推断产品纯度                                                                |
| 传感器重构（容错） | 其他传感器 → 故障传感器的读数       | 某温度探头失效时的替代                                                                |
| 状态估计      | 带噪测量 → 系统内部状态          | 卡尔曼滤波，见 [卡尔曼滤波](https://junxnone.github.io/math/#/0147_信号与傅里叶变换_滤波器_卡尔曼滤波) |
| 高频化       | 低频化验 + 高频过程变量 → 高频质量预测 | 见 [时间序列超分辨率](1558_ML_Tasks_TimeSeries_Imputation_SuperResolution.md)       |

**动态软测量**需要考虑**时滞**：目标变量对输入的响应有延迟，需包含滞后窗口：

$$ \\hat y\_t=f\_\\theta\\bigl(x\_{t-d},\\ x\_{t-d-1},\\dots,\\
x\_{t-d-L+1}\\bigr),\\qquad d=\\arg\\max\_{\\tau}\\
\\rho\\bigl(x\_{t-\\tau},y\_t\\bigr) $$

其中：

  - $x\_t$：易测过程变量向量；$y\_t$：目标变量；$d$：输入到输出的**传输时滞**，常用互相关估计或由工艺知识给出
  - $L$：回看窗口长度；$f\_\\theta$：回归模型（偏最小二乘、GBDT、LSTM/TCN 等）
  - 忽略时滞会让模型误把"未来输入"当作"当前输入"，造成**前视泄漏**，见
    [数据泄漏](1227_ML_Tasks_TimeSeries_Data_Leakage.md)

## 方法

| 方法                       | 特点                                                                                               |
| ------------------------ | ------------------------------------------------------------------------------------------------ |
| 偏最小二乘（PLS）、岭回归           | 线性、稳定，工业界基线                                                                                      |
| GBDT（带滞后特征）              | 非线性，易用，见 [滞后/滚动/日历/傅里叶特征](1253_ML_Tasks_TimeSeries_ML_Features.md)                               |
| LSTM / TCN / Transformer | 建模动态与时滞，需要较多数据                                                                                   |
| 物理 + 数据混合                | 机理模型提供结构，数据驱动修正残差                                                                                |
| 半监督                      | 标签（化验值）稀少，大量未标注过程数据可做预训练，见 [半监督分类](1541_ML_Tasks_TimeSeries_Classification_ClsSemiSupervised.md) |

## 工程要点

1.  **标签稀疏且不规则**：化验值稀少，要按真实采样时间对齐，见
    [重采样与对齐](1223_ML_Tasks_TimeSeries_Data_Resampling.md)。
2.  **漂移**：传感器老化、工况变化使模型退化，需要在线更新与监控，见
    [概念漂移与再训练策略](1329_ML_Tasks_TimeSeries_Engineering_Drift.md)、[传感器漂移](1386_ML_Tasks_TimeSeries_Data_SensorDrift.md)。
3.  **不确定性**：给出区间，便于控制决策使用，见
    [概率输出头](1268_ML_Tasks_TimeSeries_Deep_ProbabilisticHead.md)。
4.  与回归基准 [时序外生回归 TSER](1539_ML_Tasks_TimeSeries_Classification_TSER.md)
    同属"序列 → 数值"的范畴。

## Reference

  - Kadlec, Gabrys & Strandt, *Data-driven Soft Sensors in the process
    industry*, Computers & Chemical Engineering, 2009
  - Fortuna et al., *Soft Sensors for Monitoring and Control of
    Industrial Processes*, Springer, 2007
  - Sun & Ge, *Deep learning for industrial KPI prediction: When
    ensemble learning meets semi-supervised data*, IEEE TII, 2021
