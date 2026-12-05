-----

| Title     | ML Tasks TimeSeries Maintenance HealthIndicator        |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T05:23:48Z`                                 |
| Updated @ | `2026-12-05T05:23:48Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1588) |

-----

# 健康指标构造

**健康指标（Health
Indicator，HI）**是把多路原始传感器信号**压缩成一条随时间单调变化的退化曲线**，用来刻画设备健康状态，是
RUL 预测的**关键中间量**。原始信号（振动、温度、电流）往往噪声大、非单调，直接建模效果差；好的 HI
应具备**单调性、趋势性、鲁棒性**，并且**跨设备可比**。

## 好的 HI 的标准

| 指标   | 含义             | 定义                     |
| ---- | -------------- | ---------------------- |
| 单调性  | 随时间只增（或只减）     | $\\mathrm{Mon}=\\frac{ |
| 趋势性  | 与时间线性相关        | $\\mathrm{Tre}=\\bigl  |
| 鲁棒性  | 对噪声不敏感         | 平滑趋势与原曲线的残差小           |
| 可预测性 | 终值（失效时）在各设备间一致 | 失效点 HI 的方差小            |

其中 $h$ 是 HI 序列，$N$ 为长度，$t$ 为时间。

## 构造方法

| 方法      | 做法                                                                                           | 特点                                                                    |
| ------- | -------------------------------------------------------------------------------------------- | --------------------------------------------------------------------- |
| 物理/统计特征 | 振动的 RMS、峭度、谱峭度、包络谱特征，见 [振动分析 包络谱](1589_ML_Tasks_TimeSeries_Maintenance_VibrationEnvelope.md) | 可解释，依赖领域                                                              |
| 降维融合    | PCA 第一主成分、核 PCA、局部线性嵌入，把多特征融合为一个 HI                                                          | 简单，需保证单调                                                              |
| 回归构造    | 用 RUL（或失效时间归一化）作为目标，训练回归器输出 HI                                                               | 与最终任务对齐，需要失效数据                                                        |
| 自编码器    | 重构误差/潜变量作为 HI（偏离正常越大越差）                                                                      | 无需失效样本，见 [去噪自编码器](1560_ML_Tasks_TimeSeries_Imputation_DenoisingAE.md) |
| 距离度量    | 当前特征与**健康基线**的马氏距离/KL 散度                                                                     | 常用于无标签场景                                                              |

**用距离构造 HI**（相对健康期基线 $\\mathcal{N}(\\mu\_0,\\Sigma\_0)$）：

$$ h\_t=\\sqrt{(z\_t-\\mu\_0)^{\\top}\\Sigma\_0^{-1}(z\_t-\\mu\_0)} $$

其中：

  - $z\_t$：时刻 $t$ 的特征向量；$\\mu\_0,\\Sigma\_0$：**健康期**（早期正常运行）特征的均值与协方差
  - $h\_t$：马氏距离，退化越严重偏离越大，因此通常单调上升；用健康期协方差归一化，使不同量纲特征可比

## 后处理

1.  **平滑**：移动平均、Savitzky-Golay、指数平滑；或用状态空间模型去噪，见
    [卡尔曼平滑插补](1550_ML_Tasks_TimeSeries_Imputation_KalmanSmoothing.md)。
2.  **强制单调**：累计最大（cummax）或保序回归，但会引入滞后与偏差，使用时要权衡。
3.  **归一化**：把 HI 缩放到 $\[0,1\]$（健康为 0、失效为 1），使不同设备可比。
4.  **划分**：特征选择与阈值只能用**训练设备**确定，防止泄漏，见
    [数据泄漏](1227_ML_Tasks_TimeSeries_Data_Leakage.md)。

## 后续

HI 序列可以接 [Wiener
过程](1587_ML_Tasks_TimeSeries_Maintenance_DegradationWiener.md) 做统计
RUL，或作为深度模型输入，见 [RUL
经典模型](1591_ML_Tasks_TimeSeries_Maintenance_RULClassical.md)、[深度
RUL 预测](1592_ML_Tasks_TimeSeries_Maintenance_RULDeep.md)。

## Reference

  - Lei et al., *Machinery health prognostics: A systematic review from
    data acquisition to RUL prediction*, Mechanical Systems and Signal
    Processing, 2018
  - Coble & Hines, *Identifying Optimal Prognostic Parameters from Data:
    A Genetic Algorithms Approach*, PHM Society, 2009
  - Lei et al., *A Model-Based Method for Remaining Useful Life
    Prediction of Machinery*, IEEE Transactions on Reliability, 2016
