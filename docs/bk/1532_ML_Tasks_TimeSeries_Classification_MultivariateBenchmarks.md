-----

| Title     | ML Tasks TimeSeries Classification MultivariateBenchmarks |
| --------- | --------------------------------------------------------- |
| Created @ | `2026-12-05T05:06:17Z`                                    |
| Updated @ | `2026-12-05T05:06:17Z`                                    |
| Labels    | \`\`                                                      |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1532)    |

-----

# 多变量分类数据与基准

多变量时序分类（MTSC）的输入是 $C$ 个同步变量，如多导联心电、多个惯性传感器、多通道脑电。**UEA 档案**是标准基准（30
个多变量数据集，2018 年发布），此外还有来自 **PhysioNet、UCI、HAR**
等的实际数据。多变量的难点在于：**变量间的相关结构、不等长与缺失、变量数从几个到上千个**。

## 常见基准

| 基准                               | 内容                        | 特点                                                                |
| -------------------------------- | ------------------------- | ----------------------------------------------------------------- |
| UEA 多变量档案                        | 30 个数据集（动作识别、EEG、语音、传感器等） | 变量数 2 到 1345，长度几十到数千                                              |
| UCI HAR / WISDM / PAMAP2         | 可穿戴传感器的人类活动识别             | 按**受试者**划分是关键                                                     |
| PhysioNet 挑战（如 2017 AF、2021 ECG） | 多导联心电分类                   | 类别不平衡严重，见 [PhysioNet](1378_ML_Tasks_TimeSeries_Data_PhysioNet.md) |
| TSLib 分类任务                       | 在 UEA 子集上评估通用模型           | 用于 TimesNet 等通用架构的对比                                              |

## 方法分类

| 方法                                | 对变量的处理                                                                                                                                             |
| --------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| 通道独立                              | 每个变量单独提取特征后拼接（如 ROCKET 的 MultiROCKET 变体）                                                                                                           |
| 通道混合                              | 所有变量作为通道输入卷积/Transformer，见 [通道独立与通道混合](1270_ML_Tasks_TimeSeries_Deep_ChannelIndependence.md)                                                       |
| 维度依赖的 DTW                         | 依赖式 / 独立式 DTW，对多变量对齐的两种方式                                                                                                                          |
| 集成（HIVE-COTE 2、Hydra-MultiROCKET） | 多个表示的组合，见 [HIVE-COTE](1262_ML_Tasks_TimeSeries_ML_HIVECOTE.md)、[Hydra 与 ROCKET 变体](1537_ML_Tasks_TimeSeries_Classification_HydraRocketVariants.md) |

**多变量 DTW** 的两种距离：

$$
\\mathrm{DTW}*I(X,Y)=\\sum*{c=1}^{C}\\mathrm{DTW}\\bigl(x^{(c)},y^{(c)}\\bigr),\\qquad
\\mathrm{DTW}*D(X,Y)=\\mathrm{DTW}\\ \\text{with}\\
d(i,j)=\\sum*{c}\\bigl(x\_i^{(c)}-y\_j^{(c)}\\bigr)^2 $$

其中：

  - $\\mathrm{DTW}\_I$（独立式）：每个变量各自做对齐，再把距离相加，允许各变量采用**不同**的时间扭曲
  - $\\mathrm{DTW}\_D$（依赖式）：所有变量**共用同一条**扭曲路径，距离在每个时间点对所有变量求和
  - 哪种更好取决于数据：变量同步（如多导联）适合依赖式，变量各自节奏不同适合独立式

## 评估注意

1.  **按对象划分**训练与测试，避免同一受试者泄漏，见
    [数据泄漏](1227_ML_Tasks_TimeSeries_Data_Leakage.md)。
2.  **变量归一化**：每个变量单独标准化，并避免用测试集统计量。
3.  变量很多时先做**变量选择或降维**，见
    [特征选择](1423_ML_Tasks_TimeSeries_ML_FeatureSelection.md)。
4.  协议与统计检验见 [UCR UEA 评估协议与 CD
    图](1531_ML_Tasks_TimeSeries_Classification_UCRUEAProtocol.md)。

## Reference

  - Bagnall et al., *The UEA multivariate time series classification
    archive, 2018*, arXiv:1811.00075
  - Ruiz et al., *The Great Multivariate Time Series Classification Bake
    Off*, Data Mining and Knowledge Discovery, 2021
  - Shokoohi-Yekta et al., *Generalizing DTW to the multi-dimensional
    case requires an adaptive approach*, Data Mining and Knowledge
    Discovery, 2017
