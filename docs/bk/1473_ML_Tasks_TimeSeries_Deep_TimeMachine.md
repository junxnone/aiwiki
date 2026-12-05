-----

| Title     | ML Tasks TimeSeries Deep TimeMachine                   |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T04:49:17Z`                                 |
| Updated @ | `2026-12-05T04:49:17Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1473) |

-----

# TimeMachine

**TimeMachine** 用 **4 个 Mamba
模块**做多变量长期预测：认为时序的关键属性是**长程依赖**与**高维通道关系**，所以先把序列整理成**多尺度**表示，再用
Mamba 在线性复杂度下建模。核心是一个"**集成式四
Mamba**"设计：同时处理**通道混合**与**通道独立**两种情形，并在两个尺度上分别建模。

## 结构概述

``` mermaid
flowchart LR
    X["多变量输入"] --> N["归一化"]
    N --> E1["线性嵌入 尺度 1"]
    N --> E2["线性嵌入 尺度 2"]
    E1 --> M1["Mamba 通道混合"]
    E1 --> M2["Mamba 通道独立"]
    E2 --> M3["Mamba 通道混合"]
    E2 --> M4["Mamba 通道独立"]
    M1 --> H["拼接 + 线性头"]
    M2 --> H
    M3 --> H
    M4 --> H
    H --> Y["预测"]
```

图中：输入归一化后生成两个尺度的嵌入；每个尺度上各有一个"通道混合"与一个"通道独立"的 Mamba
模块，共四个；四路输出拼接后由线性头给出预测。结论：同一模型同时覆盖变量交互与单变量动态，并兼顾粗、细两种分辨率。

## 设计取舍

| 设计        | 作用                                                                                              |
| --------- | ----------------------------------------------------------------------------------------------- |
| 线性复杂度     | Mamba 对序列长度线性，适合长回看窗口，见 [Mamba](0643_ML_Tasks_TimeSeries_Deep_Mamba.md)                         |
| 通道混合 + 独立 | 在不同数据集上自适应：变量相关时混合更好，否则独立更稳，见 [通道独立与通道混合](1270_ML_Tasks_TimeSeries_Deep_ChannelIndependence.md) |
| 双尺度       | 一个尺度处理细节，一个处理更长依赖                                                                               |
| 归一化       | 用 RevIN 缓解分布漂移，见 [RevIN](1229_ML_Tasks_TimeSeries_Data_RevIN.md)                                |

## 与相关工作

  - 对比 [S-Mamba](0644_ML_Tasks_TimeSeries_Deep_SMamba.md)：S-Mamba
    在变量维度上用双向 Mamba，TimeMachine 则用多尺度与混合/独立并联。
  - 需要提醒的是：[单层 Mamba](0687_ML_Tasks_TimeSeries_Deep_MambaSingleLayer.md)
    的结论说明"Mamba 是否必要"仍需在统一协议下用消融验证。

## Reference

  - Ahamed & Cheng, *TimeMachine: A Time Series is Worth 4 Mambas for
    Long-term Forecasting*, ECAI 2024
  - Gu & Dao, *Mamba: Linear-Time Sequence Modeling with Selective State
    Spaces*, 2023
