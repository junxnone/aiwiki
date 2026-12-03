-----

| Title     | ML Tasks TimeSeries RoadMap                            |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-03T02:31:23Z`                                 |
| Updated @ | `2026-12-03T04:26:31Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1194) |

-----

# [TimeSeries RoadMap](https://junxnone.github.io/jstools/mdfishbone/?md=https://junxnone.github.io/aiwiki/1194_ML_Tasks_TimeSeries_RoadMap.md&base=https://junxnone.github.io/aiwiki/%23)

> 时间序列模型的学习路线：从任务与数学基础，到经典统计、机器学习、深度学习（RNN/CNN、MLP、Transformer、SSM）、生成式与基础模型，再到异常检测、评估协议与工程部署。已有文章直接链接，`[
> ]` 是规划中尚未成文的内容。

## 1 入门与全局

  - 总览
      - [x] [时间序列模型](/0603_ML_Tasks_TimeSeries)
      - [x] [经典统计模型总览](/0604_ML_Tasks_TimeSeries_Classical)
      - [x] [机器学习模型总览](/0605_ML_Tasks_TimeSeries_ML)
      - [x] [深度学习模型总览](/0606_ML_Tasks_TimeSeries_Deep)
      - [x] [生成式模型总览](/0607_ML_Tasks_TimeSeries_Generative)
      - [x] [基础模型总览](/0608_ML_Tasks_TimeSeries_Foundation)
      - [x] [异常检测总览](/0609_ML_Tasks_TimeSeries_Anomaly)
      - [x] [评估指标与协议](/0610_ML_Tasks_TimeSeries_Metrics)
      - [x] [发展时间线](/0611_ML_Tasks_TimeSeries_Timeline)
      - [x] [LM 前沿 时间序列](/1188_LM_Frontier_TimeSeries)
  - 任务与场景
      - [x] [预测 异常检测 分类 填补
        的任务对照](/1195_ML_Tasks_TimeSeries_Intro_TaskMap)
      - [x] [点预测与概率预测的区别](/1196_ML_Tasks_TimeSeries_Intro_ProbForecast)
      - [x] [短期 中期 长期预测的划分](/1197_ML_Tasks_TimeSeries_Intro_Horizon)
      - [x] [单变量 多变量 与协变量](/1198_ML_Tasks_TimeSeries_Intro_Variates)
      - [x] [零售与供应链需求预测](/1199_ML_Tasks_TimeSeries_Scenario_Retail)
      - [x] [能源负荷与新能源出力预测](/1200_ML_Tasks_TimeSeries_Scenario_Energy)
      - [x] [金融波动率与风险](/1201_ML_Tasks_TimeSeries_Scenario_Finance)
      - [x] [工业设备预测性维护](/1202_ML_Tasks_TimeSeries_Scenario_Maintenance)
      - [x] [云运维与容量规划](/1203_ML_Tasks_TimeSeries_Scenario_AIOps)
      - [x] [医疗信号 ECG EEG
        分类](/1204_ML_Tasks_TimeSeries_Scenario_Medical)
  - 学习路径与项目
      - [x] [任务选型决策树 统计 机器学习 深度
        基础模型](/1205_ML_Tasks_TimeSeries_Intro_ModelSelection)
      - [x] [入门项目 电力负荷预测](/1206_ML_Tasks_TimeSeries_Project_Energy)
      - [x] [进阶项目 多变量长期预测基准复现](/1207_ML_Tasks_TimeSeries_Project_LTSF)
      - [x] [工业项目 设备异常检测](/1208_ML_Tasks_TimeSeries_Project_Anomaly)
      - [x] [论文复现与消融实验方法](/1209_ML_Tasks_TimeSeries_Intro_Reproduction)

## 2 数学与统计基础

  - 概率与随机过程
      - [x] [概率论](https://junxnone.github.io/math/#/0059_概率论)
      - [x]
        [高斯分布进阶](https://junxnone.github.io/math/#/0005_概率论_常见分布_高斯分布进阶)
      - [x] [随机过程初步](https://junxnone.github.io/math/#/0067_概率论_随机过程初步)
      - [x]
        [随机过程进阶](https://junxnone.github.io/math/#/0013_概率论_随机过程初步_随机过程进阶)
      - [x]
        [马尔可夫过程进阶](https://junxnone.github.io/math/#/0018_概率论_随机过程初步_马尔可夫过程进阶)
      - [x]
        [高斯过程进阶](https://junxnone.github.io/math/#/0020_概率论_随机过程初步_高斯过程进阶)
      - [x]
        [隐马尔可夫模型](https://junxnone.github.io/math/#/0142_概率论_随机过程初步_隐马尔可夫模型)
      - [x]
        [白噪声与随机游走](/1210_ML_Tasks_TimeSeries_Math_WhiteNoiseRandomWalk)
      - [x] [自协方差与自相关函数](/1211_ML_Tasks_TimeSeries_Math_ACF)
      - [x] [平稳性 弱平稳与严平稳](/1212_ML_Tasks_TimeSeries_Math_Stationarity)
      - [x] [遍历性与单条序列估计](/1212_ML_Tasks_TimeSeries_Math_Stationarity)
      - [x] [长记忆与分数差分](/1213_ML_Tasks_TimeSeries_Math_LongMemory)
  - 数理统计
      - [x] [数理统计](https://junxnone.github.io/math/#/0068_数理统计)
      - [x] [点估计](https://junxnone.github.io/math/#/0070_数理统计_点估计)
      - [x] [EM
        算法](https://junxnone.github.io/math/#/0144_数理统计_点估计_EM算法)
      - [x] [区间估计](https://junxnone.github.io/math/#/0071_数理统计_区间估计)
      - [x] [假设检验](https://junxnone.github.io/math/#/0072_数理统计_假设检验)
      - [x] [回归分析](https://junxnone.github.io/math/#/0073_数理统计_回归分析)
      - [x] [贝叶斯统计](https://junxnone.github.io/math/#/0074_数理统计_贝叶斯统计)
      - [x] [MCMC
        采样](https://junxnone.github.io/math/#/0145_数理统计_贝叶斯统计_MCMC采样)
      - [x]
        [变分推断](https://junxnone.github.io/math/#/0146_数理统计_贝叶斯统计_变分推断)
      - [x]
        [重采样与非参数方法](https://junxnone.github.io/math/#/0075_数理统计_重采样与非参数方法)
      - [x] [单位根检验 ADF 与 KPSS](/1214_ML_Tasks_TimeSeries_Math_UnitRoot)
      - [x] [Ljung-Box
        白噪声检验](/1215_ML_Tasks_TimeSeries_Math_ResidualTests)
      - [x] [序列相关与异方差检验](/1215_ML_Tasks_TimeSeries_Math_ResidualTests)
  - 信号处理
      - [x] [信号与傅里叶变换](https://junxnone.github.io/math/#/0098_信号与傅里叶变换)
      - [x] [卷积](https://junxnone.github.io/math/#/0100_信号与傅里叶变换_卷积)
      - [x] [离散傅里叶变换与
        FFT](https://junxnone.github.io/math/#/0102_信号与傅里叶变换_离散傅里叶变换与FFT)
      - [x] [采样定理](https://junxnone.github.io/math/#/0103_信号与傅里叶变换_采样定理)
      - [x] [滤波器](https://junxnone.github.io/math/#/0104_信号与傅里叶变换_滤波器)
      - [x]
        [短时傅里叶与小波](https://junxnone.github.io/math/#/0105_信号与傅里叶变换_短时傅里叶与小波)
      - [x]
        [卡尔曼滤波](https://junxnone.github.io/math/#/0147_信号与傅里叶变换_滤波器_卡尔曼滤波)
      - [x] [拉普拉斯变换与 Z
        变换](https://junxnone.github.io/math/#/0148_信号与傅里叶变换_拉普拉斯变换与Z变换)
      - [x] [功率谱与周期图](/1216_ML_Tasks_TimeSeries_Math_Spectrum)
      - [x] [自适应滤波与平滑](/1217_ML_Tasks_TimeSeries_Math_AdaptiveFilter)
  - 线性代数与优化
      - [x]
        [矩阵分解](https://junxnone.github.io/math/#/0040_线性代数_Matrix_矩阵分解)
      - [x]
        [特征值与特征向量](https://junxnone.github.io/math/#/0036_线性代数_特征值与特征向量)
      - [x]
        [一阶方法与随机梯度](https://junxnone.github.io/math/#/0081_优化理论_一阶方法与随机梯度)
      - [x] [动态模态分解 DMD 与 Koopman
        视角](/1218_ML_Tasks_TimeSeries_Math_DMDKoopman)

## 3 数据与预处理

  - 数据集与工具
      - [x] [时间序列数据集](/0623_Datasets_TS)
      - [x] [Pandas](https://junxnone.github.io/xwiki/#/0181_Pandas)
      - [x] [Pandas
        DataFrame](https://junxnone.github.io/xwiki/#/0182_Pandas_DataFrame)
      - [x] [Pandas
        Series](https://junxnone.github.io/xwiki/#/0184_Pandas_Series)
      - [x] [Pandas
        可视化](https://junxnone.github.io/xwiki/#/0189_Pandas_Visualization)
      - [x]
        [JupyterLab](https://junxnone.github.io/xwiki/#/0065_Tools_Jupyter_JupyterLab)
      - [x] [UCR 与 UEA 分类档案](/1219_ML_Tasks_TimeSeries_Data_UCRUEA)
      - [x] [M3 M4 M5
        预测竞赛数据](/1220_ML_Tasks_TimeSeries_Data_MCompetitions)
      - [x] [ETT Electricity Weather Traffic
        长期预测基准](/1221_ML_Tasks_TimeSeries_Data_LTSFBenchmarks)
      - [x] [异常检测基准 SMD MSL SWaT
        UCR-Anomaly](/1222_ML_Tasks_TimeSeries_Data_AnomalyBenchmarks)
  - 清洗与对齐
      - [x] [重采样 对齐与时区处理](/1223_ML_Tasks_TimeSeries_Data_Resampling)
      - [x] [缺失值与不规则采样](/1224_ML_Tasks_TimeSeries_Data_Missing)
      - [x] [异常值与突变点处理](/1225_ML_Tasks_TimeSeries_Data_Outliers)
      - [x] [节假日与日历特征](/1226_ML_Tasks_TimeSeries_Data_Calendar)
      - [x] [数据泄漏与前视偏差](/1227_ML_Tasks_TimeSeries_Data_Leakage)
  - 变换与归一化
      - [x] [数据归一化](/0251_ML_PreP_DataNorm)
      - [x] [差分与对数变换 Box-Cox](/1228_ML_Tasks_TimeSeries_Data_Transform)
      - [x] [RevIN 可逆实例归一化](/1229_ML_Tasks_TimeSeries_Data_RevIN)
      - [x] [季节 趋势分解 STL](/1230_ML_Tasks_TimeSeries_Data_STL)
      - [x] [滑窗与样本构造](/1231_ML_Tasks_TimeSeries_Data_Windowing)
      - [x] [分层 分组序列的组织方式](/1232_ML_Tasks_TimeSeries_Data_Hierarchy)

## 4 经典统计模型

  - 基线与分解
      - [x] [经典统计模型全景](/0604_ML_Tasks_TimeSeries_Classical)
      - [x] [朴素 季节朴素
        漂移基线](/1233_ML_Tasks_TimeSeries_Classical_Baselines)
      - [x]
        [移动平均与加权平滑](/1234_ML_Tasks_TimeSeries_Classical_MovingAverage)
      - [x] [STL 与 X-13 分解](/1230_ML_Tasks_TimeSeries_Data_STL)
  - 线性随机模型
      - [x] [ARIMA](/0624_ML_Tasks_TimeSeries_Classical_ARIMA)
      - [x] [AR MA ARMA
        的识别与估计](/1235_ML_Tasks_TimeSeries_Classical_ARMA)
      - [x] [SARIMA 与
        SARIMAX](/1236_ML_Tasks_TimeSeries_Classical_SARIMA)
      - [x] [模型定阶 ACF PACF
        与信息准则](/1237_ML_Tasks_TimeSeries_Classical_OrderSelection)
      - [x] [残差诊断](/1238_ML_Tasks_TimeSeries_Classical_Diagnostics)
  - 指数平滑与成分模型
      - [x] [简单 Holt Holt-Winters
        指数平滑](/1239_ML_Tasks_TimeSeries_Classical_ExpSmoothing)
      - [x] [ETS
        状态空间框架](/1239_ML_Tasks_TimeSeries_Classical_ExpSmoothing)
      - [x] [Theta 方法](/1240_ML_Tasks_TimeSeries_Classical_Theta)
      - [x] [TBATS 与多季节](/1241_ML_Tasks_TimeSeries_Classical_TBATS)
      - [x] [Prophet 与可加模型](/1242_ML_Tasks_TimeSeries_Classical_Prophet)
  - 状态空间与多变量
      - [x] [状态空间与 Kalman
        滤波预测](/1243_ML_Tasks_TimeSeries_Classical_StateSpace)
      - [x] [结构时间序列](/1243_ML_Tasks_TimeSeries_Classical_StateSpace)
      - [x] [VAR 向量自回归](/1244_ML_Tasks_TimeSeries_Classical_VAR)
      - [x] [协整与
        VECM](/1245_ML_Tasks_TimeSeries_Classical_Cointegration)
      - [x] [动态因子模型](/1246_ML_Tasks_TimeSeries_Classical_DynamicFactor)
  - 特殊数据与不确定性
      - [x] [ARCH 与 GARCH
        波动率](/1247_ML_Tasks_TimeSeries_Classical_GARCH)
      - [x] [间歇需求 Croston 与
        TSB](/1248_ML_Tasks_TimeSeries_Classical_Croston)
      - [x] [层级预测与协调](/1249_ML_Tasks_TimeSeries_Classical_Hierarchical)
      - [x] [预测组合](/1250_ML_Tasks_TimeSeries_Classical_Combination)
      - [x] [共形预测与预测区间校准](/1251_ML_Tasks_TimeSeries_Classical_Conformal)

## 5 机器学习方法

  - 监督学习化
      - [x] [机器学习时间序列模型](/0605_ML_Tasks_TimeSeries_ML)
      - [x] [滑窗与多步预测四种策略](/1252_ML_Tasks_TimeSeries_ML_Multistep)
      - [x] [滞后 滚动 日历 傅里叶特征](/1253_ML_Tasks_TimeSeries_ML_Features)
      - [x] [时序交叉验证与泄漏](/1254_ML_Tasks_TimeSeries_ML_TimeSeriesCV)
      - [x] [全局模型与局部模型](/1255_ML_Tasks_TimeSeries_ML_GlobalLocal)
      - [x] [树模型为何不会外推](/1256_ML_Tasks_TimeSeries_ML_Extrapolation)
  - 集成与线性
      - [x] [GBDT 预测](/0658_ML_Tasks_TimeSeries_ML_GBDT)
      - [x] [GBDT 集成](/0727_ML_OML_Ensemble_GBDT)
      - [x] [XGBoost](/0728_ML_OML_Ensemble_XGBoost)
      - [x] [随机森林](/0114_ML_OML_RandomForest)
      - [x] [线性回归](/0722_ML_OML_LinearRegression)
      - [x] [LightGBM 全局预测实战](/1257_ML_Tasks_TimeSeries_ML_LightGBM)
      - [x] [分位数回归与
        NGBoost](/1258_ML_Tasks_TimeSeries_ML_QuantileRegression)
      - [x] [岭回归与 SVR](/1259_ML_Tasks_TimeSeries_ML_RidgeSVR)
  - 分类与表示
      - [x] [ROCKET](/0627_ML_Tasks_TimeSeries_ML_ROCKET)
      - [x] [kNN 与 DTW](/1260_ML_Tasks_TimeSeries_ML_DTW)
      - [x] [MiniRocket 与
        MultiRocket](/1261_ML_Tasks_TimeSeries_ML_MiniRocket)
      - [x] [HIVE-COTE 与区间 字典方法](/1262_ML_Tasks_TimeSeries_ML_HIVECOTE)
      - [x] [tsfresh 与 catch22
        特征](/1263_ML_Tasks_TimeSeries_ML_TsfreshCatch22)
  - 相似度与模式
      - [x] [动态时间规整 DTW](/1260_ML_Tasks_TimeSeries_ML_DTW)
      - [x] [Matrix Profile 与
        Shapelet](/1264_ML_Tasks_TimeSeries_ML_MatrixProfile)
      - [x] [符号化 SAX 与 BOSS](/1265_ML_Tasks_TimeSeries_ML_SAX)
      - [x] [聚类与原型](/1266_ML_Tasks_TimeSeries_ML_Clustering)
      - [x] [Isolation Forest](/0733_ML_OML_IsolationForest)
      - [x] [PCA](/0731_ML_OML_PCA)

## 6 深度学习基础

  - 基础算子
      - [x] [循环算子 RNN LSTM GRU](/0618_ML_Op_Recurrent)
      - [x] [注意力机制](/0210_ML_Attention)
      - [x] [多头注意力 MHA](/0500_ML_Attention_MHA)
      - [x] [位置编码](/0213_ML_Attention_PE)
      - [x] [Transformer](/0229_ML_Transformer)
      - [x] [LayerNorm](/0615_ML_Op_Norm_LayerNorm)
      - [x] [损失函数](/0281_ML_Arch_Func_LossFunction)
      - [x] [因果卷积与膨胀卷积](/1267_ML_Tasks_TimeSeries_Deep_CausalDilated)
      - [x]
        [分位数损失与概率输出头](/1268_ML_Tasks_TimeSeries_Deep_ProbabilisticHead)
  - 时序特有设计
      - [x] [Token 化 点 token patch token 变量
        token](/1269_ML_Tasks_TimeSeries_Deep_Tokenization)
      - [x]
        [通道独立与通道混合](/1270_ML_Tasks_TimeSeries_Deep_ChannelIndependence)
      - [x] [回看窗口长度的选择](/1271_ML_Tasks_TimeSeries_Deep_LookbackWindow)
      - [x] [复杂度对比 RNN CNN 注意力
        SSM](/1272_ML_Tasks_TimeSeries_Deep_Complexity)
      - [x] [小数据与过拟合](/1273_ML_Tasks_TimeSeries_Deep_SmallData)
  - 训练与工程
      - [x] [PyTorch 工具总览](/0168_Tools_Pytorch)
      - [x] [PyTorch AMP 混合精度](/0596_Tools_Pytorch_Speed_AMP)
      - [x] [PyTorch 多卡 DDP](/0597_Tools_Pytorch_mGPUs_DDP)
      - [x] [滚动起点训练与验证集划分](/1274_ML_Tasks_TimeSeries_Deep_TrainingSplit)
      - [x]
        [学习率调度与早停](/1275_ML_Tasks_TimeSeries_Deep_LRScheduleEarlyStop)
      - [x] [超参数搜索与 Optuna](/1276_ML_Tasks_TimeSeries_Deep_HPOOptuna)

## 7 深度学习 循环与卷积

  - RNN 系列
      - [x] [DeepAR](/0625_ML_Tasks_TimeSeries_Deep_DeepAR)
      - [x] [SegRNN](/0666_ML_Tasks_TimeSeries_Deep_SegRNN)
      - [x] [LSTM 与 GRU 预测基线](/1277_ML_Tasks_TimeSeries_Deep_LSTMGRU)
      - [x] [ES-RNN 统计与深度混合](/1278_ML_Tasks_TimeSeries_Deep_ESRNN)
  - CNN 系列
      - [x] [TCN](/0626_ML_Tasks_TimeSeries_Deep_TCN)
      - [x] [SCINet](/0674_ML_Tasks_TimeSeries_Deep_SCINet)
      - [x] [MICN](/0683_ML_Tasks_TimeSeries_Deep_MICN)
      - [x] [TimesNet](/0631_ML_Tasks_TimeSeries_Deep_TimesNet)
      - [x] [LightTS](/0667_ML_Tasks_TimeSeries_Deep_LightTS)
      - [x] [WaveNet](/1279_ML_Tasks_TimeSeries_Deep_WaveNet)
      - [x] [LSTNet](/1280_ML_Tasks_TimeSeries_Deep_LSTNet)

## 8 深度学习 MLP 与线性

  - 线性与分解
      - [x] [DLinear](/0630_ML_Tasks_TimeSeries_Deep_DLinear)
      - [x] [FreTS](/0673_ML_Tasks_TimeSeries_Deep_FreTS)
      - [x] [FiLM](/0676_ML_Tasks_TimeSeries_Deep_FiLM)
      - [x] [Koopa](/0672_ML_Tasks_TimeSeries_Deep_Koopa)
  - MLP 架构
      - [x] [N-BEATS](/0628_ML_Tasks_TimeSeries_Deep_NBEATS)
      - [x] [N-HiTS](/0629_ML_Tasks_TimeSeries_Deep_NHiTS)
      - [x] [TiDE](/0671_ML_Tasks_TimeSeries_Deep_TiDE)
      - [x] [TSMixer](/0632_ML_Tasks_TimeSeries_Deep_TSMixer)
      - [x] [TimeMixer](/0633_ML_Tasks_TimeSeries_Deep_TimeMixer)
      - [x] [WPMixer](/0677_ML_Tasks_TimeSeries_Deep_WPMixer)
      - [x] [MLP 与 Transformer
        之争](/1281_ML_Tasks_TimeSeries_Deep_MLPvsTransformer)

## 9 深度学习 Transformer

  - 早期长序列 Transformer
      - [x] [Informer](/0635_ML_Tasks_TimeSeries_Deep_Informer)
      - [x] [Autoformer](/0636_ML_Tasks_TimeSeries_Deep_Autoformer)
      - [x] [FEDformer](/0637_ML_Tasks_TimeSeries_Deep_FEDformer)
      - [x] [ETSformer](/0668_ML_Tasks_TimeSeries_Deep_ETSformer)
      - [x] [Reformer](/0670_ML_Tasks_TimeSeries_Deep_Reformer)
      - [x] [Pyraformer](/0684_ML_Tasks_TimeSeries_Deep_Pyraformer)
      - [x] [Non-stationary
        Transformer](/0669_ML_Tasks_TimeSeries_Deep_NonstationaryTransformer)
      - [x] [LogTrans](/1282_ML_Tasks_TimeSeries_Deep_LogTrans)
  - Patch 与通道建模
      - [x] [PatchTST](/0638_ML_Tasks_TimeSeries_Deep_PatchTST)
      - [x] [Crossformer](/0685_ML_Tasks_TimeSeries_Deep_Crossformer)
      - [x]
        [MultiPatchFormer](/0686_ML_Tasks_TimeSeries_Deep_MultiPatchFormer)
      - [x] [PAttn](/0679_ML_Tasks_TimeSeries_Deep_PAttn)
      - [x] [iTransformer](/0639_ML_Tasks_TimeSeries_Deep_iTransformer)
      - [x] [TimeXer](/0640_ML_Tasks_TimeSeries_Deep_TimeXer)
      - [x] [SOFTS](/0641_ML_Tasks_TimeSeries_Deep_SOFTS)
      - [x] [TimeFilter](/0678_ML_Tasks_TimeSeries_Deep_TimeFilter)
  - 协变量与可解释
      - [x] [TFT](/0634_ML_Tasks_TimeSeries_Deep_TFT)
      - [x] [MSGNet](/0675_ML_Tasks_TimeSeries_Deep_MSGNet)
      - [x] [图时空模型 STGCN 与 Graph
        WaveNet](/1283_ML_Tasks_TimeSeries_Deep_STGNN)

## 10 状态空间与 Mamba

  - SSM 家族
      - [x] [S4](/0642_ML_Tasks_TimeSeries_Deep_S4)
      - [x] [Mamba](/0643_ML_Tasks_TimeSeries_Deep_Mamba)
      - [x] [S-Mamba](/0644_ML_Tasks_TimeSeries_Deep_SMamba)
      - [x] [单层 Mamba](/0687_ML_Tasks_TimeSeries_Deep_MambaSingleLayer)
      - [x] [LM 前沿 Mamba](/1169_LM_Frontier_Mamba)
      - [x] [S5 与 LRU](/1284_ML_Tasks_TimeSeries_Deep_S5LRU)
      - [x] [SSM 与 Transformer
        的取舍](/1285_ML_Tasks_TimeSeries_Deep_SSMvsTransformer)

## 11 表示学习与生成式模型

  - 表示学习
      - [x] [生成式总览](/0607_ML_Tasks_TimeSeries_Generative)
      - [x] [TS2Vec](/0646_ML_Tasks_TimeSeries_Generative_TS2Vec)
      - [x] [CoST 与 TNC](/1286_ML_Tasks_TimeSeries_Generative_CoSTTNC)
      - [x] [TF-C 时频一致性对比](/1287_ML_Tasks_TimeSeries_Generative_TFC)
      - [x] [SimMTM
        掩码重构预训练](/1288_ML_Tasks_TimeSeries_Generative_SimMTM)
  - 生成式预测与填补
      - [x] [TimeGrad](/0645_ML_Tasks_TimeSeries_Generative_TimeGrad)
      - [x] [CSDI](/0647_ML_Tasks_TimeSeries_Generative_CSDI)
      - [x] [VAE 基础](/1136_LM_Diffusion_VAE)
      - [x]
        [变分推断](https://junxnone.github.io/math/#/0146_数理统计_贝叶斯统计_变分推断)
      - [x] [TimeVAE 与
        TimeGAN](/1289_ML_Tasks_TimeSeries_Generative_TimeVAETimeGAN)
      - [x] [扩散模型 TSDiff 与
        DiffusionTS](/1290_ML_Tasks_TimeSeries_Generative_DiffusionTS)
      - [x]
        [流匹配与时间序列](/1291_ML_Tasks_TimeSeries_Generative_FlowMatching)
      - [x]
        [合成数据与数据增强](/1292_ML_Tasks_TimeSeries_Generative_SyntheticData)
      - [x] [概率预测评估 CRPS](/1293_ML_Tasks_TimeSeries_Generative_CRPS)

## 12 基础模型与大模型

  - 从零预训练的时序基础模型
      - [x] [基础模型总览](/0608_ML_Tasks_TimeSeries_Foundation)
      - [x] [TimesFM](/0654_ML_Tasks_TimeSeries_Foundation_TimesFM)
      - [x] [Chronos](/0660_ML_Tasks_TimeSeries_Foundation_Chronos)
      - [x] [Chronos-2](/0682_ML_Tasks_TimeSeries_Foundation_Chronos2)
      - [x] [Moirai](/0657_ML_Tasks_TimeSeries_Foundation_Moirai)
      - [x] [Timer](/0656_ML_Tasks_TimeSeries_Foundation_Timer)
      - [x] [TTM](/0655_ML_Tasks_TimeSeries_Foundation_TTM)
      - [x] [MOMENT](/0659_ML_Tasks_TimeSeries_Foundation_MOMENT)
      - [x] [Time-MoE](/0662_ML_Tasks_TimeSeries_Foundation_TimeMoE)
      - [x] [Sundial](/0663_ML_Tasks_TimeSeries_Foundation_Sundial)
      - [x] [TiRex](/0681_ML_Tasks_TimeSeries_Foundation_TiRex)
      - [x] [Lag-Llama](/0653_ML_Tasks_TimeSeries_Foundation_LagLlama)
      - [x] [TimeGPT-1](/0652_ML_Tasks_TimeSeries_Foundation_TimeGPT1)
  - 复用大语言模型
      - [x] [GPT4TS](/0650_ML_Tasks_TimeSeries_Foundation_GPT4TS)
      - [x] [Time-LLM](/0651_ML_Tasks_TimeSeries_Foundation_TimeLLM)
      - [x] [LLM
        对时序预测有用吗](/0661_ML_Tasks_TimeSeries_Foundation_LLMUseful)
      - [x] [Tokenizer](/0822_LM_Train_Tokenizer)
      - [x] [LoRA](/0406_LM_FT_LoRA)
      - [x] [零样本评估与基准
        GIFT-Eval](/1294_ML_Tasks_TimeSeries_Foundation_ZeroShotBenchmark)
      - [x] [微调 全参数 LoRA
        线性探测](/1295_ML_Tasks_TimeSeries_Foundation_FineTuning)
      - [x] [协变量与多变量支持](/1296_ML_Tasks_TimeSeries_Foundation_Covariates)
      - [x]
        [上下文长度与概率输出](/1297_ML_Tasks_TimeSeries_Foundation_ContextProbOutput)
      - [x]
        [基础模型选型与部署成本](/1298_ML_Tasks_TimeSeries_Foundation_SelectionCost)

## 13 异常检测

  - 传统方法
      - [x] [异常检测总览](/0609_ML_Tasks_TimeSeries_Anomaly)
      - [x] [Isolation Forest](/0733_ML_OML_IsolationForest)
      - [x] [异常检测评估指标](/0711_ML_Metrics_Anomaly)
      - [x] [控制图 3σ CUSUM
        EWMA](/1299_ML_Tasks_TimeSeries_Anomaly_ControlChart)
      - [x] [距离与密度方法 LOF
        kNN](/1300_ML_Tasks_TimeSeries_Anomaly_DistanceDensity)
      - [x] [PCA 与残差方法](/1301_ML_Tasks_TimeSeries_Anomaly_PCAResidual)
      - [x] [Matrix Profile
        子序列异常](/1302_ML_Tasks_TimeSeries_Anomaly_MatrixProfile)
  - 深度方法
      - [x] [Anomaly
        Transformer](/0648_ML_Tasks_TimeSeries_Anomaly_AnomalyTransformer)
      - [x] [TranAD](/0649_ML_Tasks_TimeSeries_Anomaly_TranAD)
      - [x] [KANAD](/0680_ML_Tasks_TimeSeries_Anomaly_KANAD)
      - [x] [重构类 USAD 与
        LSTM-AE](/1303_ML_Tasks_TimeSeries_Anomaly_Reconstruction)
      - [x] [预测类 与
        对比学习类](/1304_ML_Tasks_TimeSeries_Anomaly_PredictionContrastive)
      - [x] [LLM 零样本异常检测](/1305_ML_Tasks_TimeSeries_Anomaly_LLMZeroShot)
  - 评估与落地
      - [x] [点调整 PA 的陷阱与 VUS
        指标](/1306_ML_Tasks_TimeSeries_Anomaly_PointAdjust)
      - [x] [阈值选择 POT
        与动态阈值](/1307_ML_Tasks_TimeSeries_Anomaly_Threshold)
      - [x] [基准 TSB-AD 与数据质量问题](/1308_ML_Tasks_TimeSeries_Anomaly_TSBAD)
      - [x]
        [告警降噪与根因分析](/1309_ML_Tasks_TimeSeries_Anomaly_AlertReduction)

## 14 评估与实验方法

  - 指标
      - [x] [评估指标总览](/0610_ML_Tasks_TimeSeries_Metrics)
      - [x] [回归指标](/0710_ML_Metrics_Regression)
      - [x] [统计指标](/0720_ML_Metrics_Statistics)
      - [x] [MAE MSE RMSE
        与尺度问题](/1310_ML_Tasks_TimeSeries_Metrics_MAEMSE)
      - [x] [MAPE sMAPE
        MASE](/1311_ML_Tasks_TimeSeries_Metrics_MAPEMASE)
      - [x] [分位数损失 覆盖率 与
        CRPS](/1312_ML_Tasks_TimeSeries_Metrics_QuantileCoverage)
      - [x] [分层预测的一致性指标](/1313_ML_Tasks_TimeSeries_Metrics_Hierarchical)
  - 协议
      - [x] [交叉验证](/0249_ML_Metrics_CrossValidation)
      - [x] [滚动起点回测 expanding
        rolling](/1314_ML_Tasks_TimeSeries_Eval_Backtesting)
      - [x] [基线对比与显著性检验
        Diebold-Mariano](/1315_ML_Tasks_TimeSeries_Eval_SignificanceTest)
      - [x] [长期预测基准协议 与 Drop-last
        陷阱](/1316_ML_Tasks_TimeSeries_Eval_LTSFProtocol)
      - [x] [M4 M5 竞赛复盘](/1317_ML_Tasks_TimeSeries_Eval_MCompetitions)
      - [x] [消融实验与超参数公平比较](/1318_ML_Tasks_TimeSeries_Eval_Ablation)

## 15 工程与部署

  - 库与框架
      - [x] [statsmodels 与
        pmdarima](/1319_ML_Tasks_TimeSeries_Tools_statsmodels)
      - [x] [statsforecast 与
        NeuralForecast](/1320_ML_Tasks_TimeSeries_Tools_Nixtla)
      - [x] [sktime 与
        Darts](/1321_ML_Tasks_TimeSeries_Tools_sktimeDarts)
      - [x] [GluonTS 与 PyTorch
        Forecasting](/1322_ML_Tasks_TimeSeries_Tools_GluonTSPTF)
      - [x] [Time-Series-Library
        复现](/1323_ML_Tasks_TimeSeries_Tools_TimeSeriesLibrary)
      - [x] [tsai 与
        tslearn](/1324_ML_Tasks_TimeSeries_Tools_tsaitslearn)
  - 推理与优化
      - [x] [PyTorch 模型导出](/0600_Tools_Pytorch_Export)
      - [x] [训练后量化 PTQ](/0702_MO_Quantization_PTQ)
      - [x] [量化总览](/0312_MO_Quantization)
      - [x] [OpenVINO
        部署时序模型](/1325_ML_Tasks_TimeSeries_Engineering_OpenVINO)
      - [x]
        [批量预测与在线更新](/1326_ML_Tasks_TimeSeries_Engineering_BatchOnline)
      - [x]
        [边缘端与流式推理](/1327_ML_Tasks_TimeSeries_Engineering_EdgeStreaming)
  - 生产运行
      - [x]
        [特征管道与特征存储](/1328_ML_Tasks_TimeSeries_Engineering_FeatureStore)
      - [x] [概念漂移与再训练策略](/1329_ML_Tasks_TimeSeries_Engineering_Drift)
      - [x]
        [预测监控与回溯评估](/1330_ML_Tasks_TimeSeries_Engineering_Monitoring)
      - [x]
        [预测结果与业务决策的衔接](/1331_ML_Tasks_TimeSeries_Engineering_Decision)

## 16 相关 RoadMap

  - 相关路线
      - [x] [AI RoadMap](/0855_RoadMap)
      - [x] [LM RoadMap](/0858_LM_RoadMap)
      - [x] [CV RoadMap](/0857_CV_RoadMap)
      - [x] [Math
        RoadMap](https://junxnone.github.io/math/#/0161_RoadMap)
      - [x] [Pandas
        RoadMap](https://junxnone.github.io/xwiki/#/0338_Pandas_RoadMap)
      - [x] [性能优化
        RoadMap](https://junxnone.github.io/opt/#/0077_RoadMap)
