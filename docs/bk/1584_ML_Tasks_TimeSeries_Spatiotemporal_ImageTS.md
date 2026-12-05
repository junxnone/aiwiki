-----

| Title     | ML Tasks TimeSeries Spatiotemporal ImageTS             |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T05:21:08Z`                                 |
| Updated @ | `2026-12-05T05:21:08Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1584) |

-----

# 图像与时序 卫星

很多问题同时有**图像（空间信息）**与**时间序列（动态信息）**：卫星遥感影像序列用于**作物产量预测**与**土地利用变化**，摄像头画面与交通流量，医学影像与生理信号，红外图像与设备温度。**图像—时序融合**要同时处理**高维空间特征**与**时间演化**。本文以**卫星遥感时序**为主线。

## 数据与任务

| 数据                                 | 特点                               | 任务                     |
| ---------------------------------- | -------------------------------- | ---------------------- |
| 卫星影像时间序列（Sentinel-2、Landsat、MODIS） | 多光谱波段、**重访周期 5 到 16 天**，受**云遮挡** | 作物分类、产量估计、变化检测、洪水/火灾监测 |
| 植被指数序列（如 NDVI）                     | 每个像元一条时间序列                       | 物候提取、干旱监测              |
| 监控视频 + 流量传感器                       | 画面 + 计数序列                        | 交通预测、人流计数              |
| 医学影像序列 + 生理信号                      | 多模态                              | 病程预测                   |

**NDVI** 是常用的由多光谱波段计算的植被指数序列：

$$
\\mathrm{NDVI}=\\frac{\\rho\_{\\text{NIR}}-\\rho\_{\\text{Red}}}{\\rho\_{\\text{NIR}}+\\rho\_{\\text{Red}}}\\in\[-1,1\]
$$

其中：

  - $\\rho\_{\\text{NIR}},\\rho\_{\\text{Red}}$：近红外与红光波段的反射率；绿色植被在近红外高反射、红光强吸收，NDVI
    高
  - 对每个像元逐期计算得到 NDVI 时间序列，其季节曲线反映作物生长周期（物候）

## 建模方式

| 范式              | 做法                                                                                                      | 说明                  |
| --------------- | ------------------------------------------------------------------------------------------------------- | ------------------- |
| 像元级时序模型         | 每个像元作一条（多变量）时间序列，用 LSTM/Transformer/[TST](1536_ML_Tasks_TimeSeries_Classification_TSTClassification.md) | 忽略空间邻域，简单有效，可做大规模分类 |
| 时空卷积 / ConvLSTM | 保持空间结构，见 [ConvLSTM 与 PredRNN](1575_ML_Tasks_TimeSeries_Spatiotemporal_ConvLSTMPredRNN.md)               | 利用空间上下文             |
| 时空 Transformer  | 影像 patch × 时间 token，见 [Earthformer](1576_ML_Tasks_TimeSeries_Spatiotemporal_Earthformer.md)             | 长程时空依赖              |
| 基础模型            | 遥感基础模型（如 Prithvi、SatMAE 的时序版本）预训练后微调                                                                    | 少标注场景               |
| 与协变量融合          | 影像 + 气象 + 土壤时序                                                                                          | 产量等任务需要             |

## 关键难点

1.  **云遮挡与不规则重访**：时间序列**缺失且不规则**，需要缺失感知的模型，见
    [缺失机制](1546_ML_Tasks_TimeSeries_Imputation_MissingMechanism.md)、[SSM
    的不规则采样](1477_ML_Tasks_TimeSeries_Deep_SSMIrregular.md)、[GRU-D 与
    BRITS](1553_ML_Tasks_TimeSeries_Imputation_GRUDBRITS.md)。
2.  **标注稀缺**：地面真值昂贵 → 自监督预训练，见 [掩码预训练
    TST](1480_ML_Tasks_TimeSeries_Generative_MaskedPretrainTST.md)。
3.  **空间自相关与泄漏**：相邻像元/田块高度相关；按随机像元划分会严重高估精度，须**按地块/区域划分**，见
    [时空数据基础](1574_ML_Tasks_TimeSeries_Spatiotemporal_Basics.md)。
4.  **分布漂移**：跨年、跨区域的气候差异，见
    [因果表示与不变性](1569_ML_Tasks_TimeSeries_Causal_CausalRepresentation.md)。
5.  图像化的另一方向（时序→图像）见 [时序图像化 GAF 与
    RP](1481_ML_Tasks_TimeSeries_Generative_ImagingGAFRP.md)，方向相反：这里是**天然的图像序列**。

## Reference

  - Rußwurm & Körner, *Self-attention for raw optical Satellite Time
    Series Classification*, ISPRS Journal of Photogrammetry and Remote
    Sensing, 2020
  - Garnot et al., *Satellite Image Time Series Classification with
    Pixel-Set Encoders and Temporal Self-Attention*, CVPR 2020
  - Jakubik et al., *Foundation Models for Generalist Geospatial
    Artificial Intelligence (Prithvi)*, 2023
  - Rouse et al., *Monitoring vegetation systems in the Great Plains
    with ERTS*, NASA SP-351, 1974
