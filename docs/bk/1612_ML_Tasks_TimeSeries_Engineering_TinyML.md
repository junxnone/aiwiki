-----

| Title     | ML Tasks TimeSeries Engineering TinyML                 |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T05:30:39Z`                                 |
| Updated @ | `2026-12-05T05:30:39Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1612) |

-----

# TinyML 与 MCU 部署

**TinyML** 指在**微控制器（MCU）**等资源极度受限的设备上运行机器学习：内存常常只有**几十到几百 KB**、主频几十到几百
MHz、功耗毫瓦级。时序任务（**异常检测、关键词/动作识别、预测性维护、简单预测**）非常适合这类设备——传感器就在身边，**本地推理**能避免上传原始数据、降低延迟与带宽、保护隐私。

## 资源约束

| 资源         | MCU 典型值      | 对模型的影响                          |
| ---------- | ------------ | ------------------------------- |
| Flash（存模型） | 256 KB 到数 MB | 模型参数需 \< 数百 KB（INT8 下 ≈ 参数个数字节） |
| SRAM（运行时）  | 32 到 512 KB  | \*\*激活（中间张量）\*\*峰值内存是瓶颈         |
| 算力         | 无 GPU，常无 FPU | 需要整数运算，见量化                      |
| 功耗         | 电池/能量采集      | 推理能耗决定续航                        |

模型占用可粗估：

$$ \\text{Flash}\\approx N\_{\\text{param}}\\cdot b/8,\\qquad
\\text{SRAM}*{\\text{peak}}\\approx\\max*{\\ell}\\bigl(\\text{in}*\\ell+\\text{out}*\\ell\\bigr)\\cdot
b/8 $$

其中：

  - $N\_{\\text{param}}$：参数个数；$b$：每个数的位宽（INT8 取
    8）；$\\mathrm{in}*\\ell,\\mathrm{out}*\\ell$：第 $\\ell$ 层输入/输出的元素数
  - **峰值 SRAM** 取决于相邻层的输入输出同时驻留，而不是参数量；这就是为什么 CNN 的**特征图尺寸**比参数更致命

## 适合 MCU 的时序模型

| 模型                     | 参数量级            | 适用                                                                                                                                                          |
| ---------------------- | --------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 线性 / NLinear           | $10^2$ 到 $10^4$ | 预测，见 [RLinear 与 NLinear](1459_ML_Tasks_TimeSeries_Deep_RLinearNLinear.md)                                                                                   |
| 极轻量模型                  | $10^3$          | [FITS](1456_ML_Tasks_TimeSeries_Deep_FITS.md)、[SparseTSF](1457_ML_Tasks_TimeSeries_Deep_SparseTSF.md)、[TimeBase](1460_ML_Tasks_TimeSeries_Deep_TimeBase.md) |
| 小型 1D-CNN / TCN        | $10^4$ 到 $10^5$ | 分类、异常检测                                                                                                                                                     |
| 自编码器（小）                | $10^4$          | 异常检测                                                                                                                                                        |
| 决策树 / 随机森林（裁剪）         | KB 级            | 手工特征分类                                                                                                                                                      |
| 小型 Transformer / Mamba | 难以放入            | 通常不适合 MCU                                                                                                                                                   |

## 部署流程

``` mermaid
flowchart LR
    T["训练 FP32 模型"] --> Q["量化 INT8 PTQ 或 QAT"]
    Q --> C["转换 TFLite Micro 或 CMSIS-NN"]
    C --> F["烧录 MCU"]
    F --> M["实测 延迟 内存 能耗 精度"]
```

图中：先训练浮点模型，再量化为 INT8，转换成 MCU 运行时格式（TensorFlow Lite for
Microcontrollers、CMSIS-NN、Edge Impulse
等）并烧录，最后在真机测量延迟、内存、能耗与精度。结论：必须**真机评估**，仿真器数值不能代表实际。

## 实践要点

1.  **量化**是关键：INT8 缩小 4 倍；精度损失用回测验收，量化细节见 [训练后量化
    PTQ](0702_MO_Quantization_PTQ.md)；**尖峰数据**动态范围大，可能需要量化感知训练。
2.  **窗口与特征**：在设备上做\*\*滑窗 + 轻量特征（如 RMS、FFT 能量）\*\*常比端到端深度更省；FFT 可用定点实现。
3.  **功耗管理**：唤醒策略（低功耗阈值触发再运行 ML）、降低采样率，见
    [采样定理](https://junxnone.github.io/math/#/0103_信号与傅里叶变换_采样定理)。
4.  **在线适应**：设备上难以重训；可采用**云端训练 + OTA 更新**，并做
    [漂移监测](1518_ML_Tasks_TimeSeries_Anomaly_DriftDetection.md)。
5.  评估指标要含**能耗（µJ/推理）**，见
    [成本与能耗核算](1615_ML_Tasks_TimeSeries_Engineering_CostEnergy.md)；与流式推理的关系见
    [边缘与流式推理](1327_ML_Tasks_TimeSeries_Engineering_EdgeStreaming.md)。

## Reference

  - Warden & Situnayake, *TinyML: Machine Learning with TensorFlow Lite
    on Arduino and Ultra-Low-Power Microcontrollers*, O'Reilly, 2019
  - David et al., *TensorFlow Lite Micro: Embedded Machine Learning on
    TinyML Systems*, MLSys 2021
  - Lin et al., *MCUNet: Tiny Deep Learning on IoT Devices*, NeurIPS
    2020
