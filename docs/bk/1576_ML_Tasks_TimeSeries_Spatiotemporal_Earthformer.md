-----

| Title     | ML Tasks TimeSeries Spatiotemporal Earthformer         |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T05:19:09Z`                                 |
| Updated @ | `2026-12-05T05:19:09Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1576) |

-----

# Earthformer

**Earthformer** 是面向**地球系统时空预测**（降水临近预报、ENSO 预测）的 **时空
Transformer**。核心创新是 **Cuboid Attention（立方体注意力）**：把 $T\\times
H\\times W$
的时空张量分解为许多**不重叠的小立方体**，**只在每个立方体内**做注意力，以降低复杂度；再用**全局向量（global
vectors）**汇总整体信息，补回被切断的**长程相关**。

## 为什么需要立方体注意力

时空张量的 token 数是 $N=THW$，全局自注意力复杂度为 $O(N^2)$，对高分辨率网格不可承受。立方体注意力把张量切成大小
$(b\_t,b\_h,b\_w)$ 的块：

$$ \\text{复杂度：}\\ O\\bigl(N\\cdot b\_tb\_hb\_w\\bigr)\\ \\ \\text{而非}\\
\\ O(N^2),\\qquad
\\text{立方体个数}=\\frac{T}{b\_t}\\cdot\\frac{H}{b\_h}\\cdot\\frac{W}{b\_w}
$$

其中：

  - $N=THW$：token 总数；$(b\_t,b\_h,b\_w)$：立方体在时间、高、宽三个方向的大小
  - 注意力只在立方体内部，计算量与立方体体积成正比，对总长度**线性**
  - 不同的**立方体划分模式**（如时间步长拉伸、空间局部、跨距）可以并联，使信息在多个方向流动

## 结构要点

| 模块               | 作用                                        |
| ---------------- | ----------------------------------------- |
| 层次化编码器-解码器       | 像 U-Net/Swin，逐层下采样提取多尺度特征                 |
| Cuboid Attention | 局部三维窗口内的注意力；多种划分（local、dilated、axial 等）组合 |
| Global Vectors   | 少量可学习的全局 token，与所有立方体交互，传递全局信息            |
| 解码器              | 以一次性（非自回归）方式输出未来帧，降低误差累积                  |

## 评价与应用

| 任务      | 数据              | 指标              |
| ------- | --------------- | --------------- |
| 降水临近预报  | SEVIR 雷达/卫星数据   | CSI、POD、FAR、MSE |
| ENSO 预测 | 海表温度（ICAR-ENSO） | Niño3.4 指数相关性   |

要点：**强回波阈值下的 CSI** 是评估重点；与 [ConvLSTM 与
PredRNN](1575_ML_Tasks_TimeSeries_Spatiotemporal_ConvLSTMPredRNN.md)
相比，Earthformer 在多数指标上更优，也更易并行。注意与基于大规模再分析数据预训练的
[神经气象模型](1579_ML_Tasks_TimeSeries_Spatiotemporal_NeuralWeather.md)
属于不同量级：Earthformer 通常在**任务特定数据集**上训练。

## 局限

1.  立方体边界处存在信息割裂，需要不同划分的堆叠来缓解。
2.  与其他生成式方法相比，**确定性预测仍倾向平滑**，强事件被低估；概率版本需另外设计，见
    [条件生成与情景模拟](1486_ML_Tasks_TimeSeries_Generative_ConditionalGeneration.md)。
3.  基础概念见
    [时空数据基础](1574_ML_Tasks_TimeSeries_Spatiotemporal_Basics.md)，注意力效率相关见
    [稀疏与线性注意力](1467_ML_Tasks_TimeSeries_Deep_SparseLinearAttention.md)、[FlashAttention](1468_ML_Tasks_TimeSeries_Deep_FlashAttention.md)。

## Reference

  - Gao et al., *Earthformer: Exploring Space-Time Transformers for
    Earth System Forecasting*, NeurIPS 2022
  - Veillette, Samsi & Mattioli, *SEVIR: A Storm Event Imagery Dataset
    for Deep Learning Applications in Radar and Satellite Meteorology*,
    NeurIPS 2020
  - Liu et al., *Swin Transformer: Hierarchical Vision Transformer using
    Shifted Windows*, ICCV 2021
