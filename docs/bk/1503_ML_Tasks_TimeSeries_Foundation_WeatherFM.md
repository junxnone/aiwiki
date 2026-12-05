-----

| Title     | ML Tasks TimeSeries Foundation WeatherFM               |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T04:57:45Z`                                 |
| Updated @ | `2026-12-05T04:57:45Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1503) |

-----

# 气象 GraphCast 与 Pangu

**神经气象模型**用深度学习直接学习大气状态的演化，在**中期天气预报**（1 到 10
天）上达到并在多项指标上超过传统**数值天气预报（NWP）**，而推理成本低几个数量级。代表是
DeepMind 的 **GraphCast**（图神经网络）、华为的 **Pangu-Weather**（3D
Transformer）、NVIDIA 的 **FourCastNet**（傅里叶神经算子）。它们本质是**在 ERA5
再分析数据上预训练的时空预测模型**，也是"领域基础模型"的典型。

## 共同范式

以 ERA5 再分析数据（0.25° 网格、多层大气变量）训练一个**单步预报器**，再**自回归滚动**得到更长预报：

$$ X\_{t+1}=f\_\\theta(X\_t,X\_{t-1}),\\qquad \\hat
X\_{t+k}=f\_\\theta\\circ\\cdots\\circ f\_\\theta(X\_t,X\_{t-1})\\ \\
(k\\text{ 次滚动}) $$

其中：

  - $X\_t$：时刻 $t$ 的全球大气状态（温度、风、位势、湿度、气压等，多层多变量）；$f\_\\theta$：神经网络，常用 6
    小时步长
  - 滚动 $k$ 次得到 $6k$ 小时预报；误差会累积，因此训练时常加入**多步滚动损失**

## 模型对比

| 模型            | 架构                                                  | 特点                                   |
| ------------- | --------------------------------------------------- | ------------------------------------ |
| GraphCast     | 编码—处理—解码的图神经网络，多尺度网格                                | 约 1 分钟内预报 10 天，多数指标优于业务系统 HRES（论文报告） |
| Pangu-Weather | 3D Earth-Specific Transformer，分层时间聚合（1/3/6/24 小时模型） | 减少滚动步数，降低误差累积                        |
| FourCastNet   | 自适应傅里叶神经算子（AFNO）                                    | 高分辨率、速度快                             |
| 其后续           | 概率与集合预报（如 GenCast 用扩散模型）                            | 给出集合与不确定性                            |

## 与一般时序预测的差异

1.  **强物理约束与空间结构**：球面几何、守恒律；模型需要空间归纳偏置，见
    [时空数据基础](1574_ML_Tasks_TimeSeries_Spatiotemporal_Basics.md)、[神经气象模型](1579_ML_Tasks_TimeSeries_Spatiotemporal_NeuralWeather.md)。
2.  **评估指标**：RMSE、异常相关系数（ACC）、按变量与预报时效的得分，而非通用 MAE；并且需要与业务 NWP 对比。
3.  **极端事件与尾部**：热带气旋、极端降水的预报要单独评估，平滑的 MSE 模型会"糊化"极端。
4.  对一般 [时序基础模型](0608_ML_Tasks_TimeSeries_Foundation.md)
    来说，气象是**空间维度很高的专门领域**，通用时序模型通常不直接适用。

## Reference

  - Lam et al., *Learning skillful medium-range global weather
    forecasting (GraphCast)*, Science, 2023
  - Bi et al., *Accurate medium-range global weather forecasting with 3D
    neural networks (Pangu-Weather)*, Nature, 2023
  - Pathak et al., *FourCastNet: A Global Data-driven High-resolution
    Weather Model using Adaptive Fourier Neural Operators*, 2022
  - Price et al., *GenCast: Diffusion-based ensemble forecasting for
    medium-range weather*, 2023
