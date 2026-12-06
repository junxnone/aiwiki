-----

| Title     | ML Tasks TimeSeries RoadMap                            |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-03T02:31:23Z`                                 |
| Updated @ | `2026-12-06T03:33:16Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1194) |

-----

# [TimeSeries RoadMap](https://junxnone.github.io/jstools/mdfishbone/?md=https://junxnone.github.io/aiwiki/1194_ML_Tasks_TimeSeries_RoadMap.md&base=https://junxnone.github.io/aiwiki/%23)

> 时间序列的学习路线，按「入门 → 进阶 →
> 专家」渐进，再到任务、行业与工程。章标题后的括号是阶段：入门（1–7，能独立完成并严谨评估一个预测项目）→
> 进阶（8–13，深度学习与概率建模）→ 专家（14–15，表示学习、生成式与基础模型）→ 任务（16–20）→ 行业（21–23）→
> 工程（24–26）。每章内部由浅入深；主题名带「（进阶）」的是按需补充，可在学到对应章节前再回头补。已有文章直接链接，`[ ]`
> 是规划中尚未成文的内容。
> 
> 建议主线：1 入门 → 2 数学（先学必修主题）→ 3 数据 → 4 评估（先于模型，避免数据泄漏与不公平对比）→ 5 经典统计 → 6
> 机器学习 → 7 通用技术 → 8–12 深度模型 → 13 概率与不确定性 → 14–15 表示学习与基础模型 → 按需进入
> 16–23 的任务与行业专题 → 24 工程 → 25–26 实践与研究。

## 1 入门与全局（入门）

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
  - 预测工作流与基本概念
      - [ ] 预测工作流总览 问题定义 数据 基线 建模 评估 部署
      - [ ] 时间序列成分 趋势 季节 周期 噪声 与加法乘法模型
      - [ ] 时间序列 EDA 与可视化 时序图 季节图 滞后图 ACF 图
      - [x] [点预测与概率预测的区别](/1196_ML_Tasks_TimeSeries_Intro_ProbForecast)
      - [x] [短期 中期 长期预测的划分](/1197_ML_Tasks_TimeSeries_Intro_Horizon)
      - [x] [单变量 多变量 与协变量](/1198_ML_Tasks_TimeSeries_Intro_Variates)
  - 任务与场景
      - [x] [预测 异常检测 分类 填补
        的任务对照](/1195_ML_Tasks_TimeSeries_Intro_TaskMap)
      - [x] [零售与供应链需求预测](/1199_ML_Tasks_TimeSeries_Scenario_Retail)
      - [x] [能源负荷与新能源出力预测](/1200_ML_Tasks_TimeSeries_Scenario_Energy)
      - [x] [金融波动率与风险](/1201_ML_Tasks_TimeSeries_Scenario_Finance)
      - [x] [工业设备预测性维护](/1202_ML_Tasks_TimeSeries_Scenario_Maintenance)
      - [x] [云运维与容量规划](/1203_ML_Tasks_TimeSeries_Scenario_AIOps)
      - [x] [医疗信号 ECG EEG
        分类](/1204_ML_Tasks_TimeSeries_Scenario_Medical)
  - 工具环境
      - [x] [Pandas](https://junxnone.github.io/xwiki/#/0181_Pandas)
      - [x] [Pandas
        DataFrame](https://junxnone.github.io/xwiki/#/0182_Pandas_DataFrame)
      - [x] [Pandas
        Series](https://junxnone.github.io/xwiki/#/0184_Pandas_Series)
      - [x] [Pandas
        可视化](https://junxnone.github.io/xwiki/#/0189_Pandas_Visualization)
      - [x]
        [JupyterLab](https://junxnone.github.io/xwiki/#/0065_Tools_Jupyter_JupyterLab)
  - 学习路径与项目
      - [ ] 学习阶段与最小主线 入门 进阶 专家 的检查点
      - [x] [任务选型决策树 统计 机器学习 深度
        基础模型](/1205_ML_Tasks_TimeSeries_Intro_ModelSelection)
      - [x] [入门项目 电力负荷预测](/1206_ML_Tasks_TimeSeries_Project_Energy)
      - [x] [进阶项目 多变量长期预测基准复现](/1207_ML_Tasks_TimeSeries_Project_LTSF)
      - [x] [工业项目 设备异常检测](/1208_ML_Tasks_TimeSeries_Project_Anomaly)
      - [x] [论文复现与消融实验方法](/1209_ML_Tasks_TimeSeries_Intro_Reproduction)
  - 实战案例与阅读
      - [x] [项目
        零售需求预测与补货仿真](/1350_ML_Tasks_TimeSeries_Project_RetailForecast)
      - [x] [项目
        交通流量时空预测](/1351_ML_Tasks_TimeSeries_Project_TrafficForecast)
      - [x] [项目
        金融波动率预测与回测](/1352_ML_Tasks_TimeSeries_Project_VolatilityBacktest)
      - [x] [项目
        基础模型零样本对比实验](/1353_ML_Tasks_TimeSeries_Project_FoundationModelCompare)
      - [x] [项目 时序分类 UCR
        基准](/1354_ML_Tasks_TimeSeries_Project_UCRClassification)
      - [x] [时序术语表与符号约定](/1355_ML_Tasks_TimeSeries_Intro_Glossary)
      - [x] [综述与经典论文阅读清单](/1356_ML_Tasks_TimeSeries_Intro_ReadingList)

## 2 数学与统计基础（入门，必修在前）

  - 概率与时序基础
      - [x] [概率论](https://junxnone.github.io/math/#/0059_概率论)
      - [x]
        [白噪声与随机游走](/1210_ML_Tasks_TimeSeries_Math_WhiteNoiseRandomWalk)
      - [x] [随机过程初步](https://junxnone.github.io/math/#/0067_概率论_随机过程初步)
      - [x] [自协方差与自相关函数](/1211_ML_Tasks_TimeSeries_Math_ACF)
      - [ ] 互相关函数与时滞估计
      - [x] [平稳性 弱平稳与严平稳](/1212_ML_Tasks_TimeSeries_Math_Stationarity)
      - [ ] 线性过程 Wold 分解 因果性与可逆性
      - [x] [遍历性与单条序列估计](/1332_ML_Tasks_TimeSeries_Math_Ergodicity)
  - 统计推断基础
      - [x] [数理统计](https://junxnone.github.io/math/#/0068_数理统计)
      - [x] [点估计](https://junxnone.github.io/math/#/0070_数理统计_点估计)
      - [x] [区间估计](https://junxnone.github.io/math/#/0071_数理统计_区间估计)
      - [x] [假设检验](https://junxnone.github.io/math/#/0072_数理统计_假设检验)
      - [x] [回归分析](https://junxnone.github.io/math/#/0073_数理统计_回归分析)
      - [x] [单位根检验 ADF 与 KPSS](/1214_ML_Tasks_TimeSeries_Math_UnitRoot)
      - [ ] 伪回归与非平稳回归陷阱
      - [x] [Ljung-Box
        白噪声检验](/1215_ML_Tasks_TimeSeries_Math_ResidualTests)
      - [x]
        [序列相关与异方差检验](/1333_ML_Tasks_TimeSeries_Math_SerialCorrelationTests)
      - [x]
        [重采样与非参数方法](https://junxnone.github.io/math/#/0075_数理统计_重采样与非参数方法)
  - 信号处理基础
      - [x] [信号与傅里叶变换](https://junxnone.github.io/math/#/0098_信号与傅里叶变换)
      - [x] [卷积](https://junxnone.github.io/math/#/0100_信号与傅里叶变换_卷积)
      - [x] [离散傅里叶变换与
        FFT](https://junxnone.github.io/math/#/0102_信号与傅里叶变换_离散傅里叶变换与FFT)
      - [x] [采样定理](https://junxnone.github.io/math/#/0103_信号与傅里叶变换_采样定理)
      - [x] [滤波器](https://junxnone.github.io/math/#/0104_信号与傅里叶变换_滤波器)
      - [x] [功率谱与周期图](/1216_ML_Tasks_TimeSeries_Math_Spectrum)
  - 线性代数与优化基础
      - [x]
        [矩阵分解](https://junxnone.github.io/math/#/0040_线性代数_Matrix_矩阵分解)
      - [x]
        [特征值与特征向量](https://junxnone.github.io/math/#/0036_线性代数_特征值与特征向量)
      - [x]
        [一阶方法与随机梯度](https://junxnone.github.io/math/#/0081_优化理论_一阶方法与随机梯度)
  - 概率与随机过程（进阶）
      - [x]
        [高斯分布进阶](https://junxnone.github.io/math/#/0005_概率论_常见分布_高斯分布进阶)
      - [x]
        [随机过程进阶](https://junxnone.github.io/math/#/0013_概率论_随机过程初步_随机过程进阶)
      - [x]
        [马尔可夫过程进阶](https://junxnone.github.io/math/#/0018_概率论_随机过程初步_马尔可夫过程进阶)
      - [x]
        [高斯过程进阶](https://junxnone.github.io/math/#/0020_概率论_随机过程初步_高斯过程进阶)
      - [x]
        [隐马尔可夫模型](https://junxnone.github.io/math/#/0142_概率论_随机过程初步_隐马尔可夫模型)
      - [x] [长记忆与分数差分](/1213_ML_Tasks_TimeSeries_Math_LongMemory)
      - [x] [马尔可夫链与平稳分布](/1357_ML_Tasks_TimeSeries_Math_MarkovChain)
      - [x] [泊松过程与点过程](/1358_ML_Tasks_TimeSeries_Math_PoissonProcess)
      - [x] [极值理论 GEV 与
        GPD](/1359_ML_Tasks_TimeSeries_Math_ExtremeValue)
      - [x] [鞅与随机游走检验](/1360_ML_Tasks_TimeSeries_Math_Martingale)
      - [x] [信息论
        熵与互信息](/1361_ML_Tasks_TimeSeries_Math_InformationTheory)
  - 贝叶斯与统计推断（进阶）
      - [x] [贝叶斯统计](https://junxnone.github.io/math/#/0074_数理统计_贝叶斯统计)
      - [x] [EM
        算法](https://junxnone.github.io/math/#/0144_数理统计_点估计_EM算法)
      - [x] [MCMC
        采样](https://junxnone.github.io/math/#/0145_数理统计_贝叶斯统计_MCMC采样)
      - [x]
        [变分推断](https://junxnone.github.io/math/#/0146_数理统计_贝叶斯统计_变分推断)
      - [x] [贝叶斯层次模型](/1363_ML_Tasks_TimeSeries_Math_BayesHierarchical)
      - [x] [块自助法与时序自助法](/1362_ML_Tasks_TimeSeries_Math_BlockBootstrap)
      - [x] [格兰杰因果检验](/1364_ML_Tasks_TimeSeries_Math_GrangerTest)
      - [x] [因果推断基础
        潜在结果](/1365_ML_Tasks_TimeSeries_Math_PotentialOutcomes)
      - [x] [非参数核回归与
        LOESS](/1366_ML_Tasks_TimeSeries_Math_KernelRegressionLOESS)
  - 时频分析与分解（进阶）
      - [x]
        [短时傅里叶与小波](https://junxnone.github.io/math/#/0105_信号与傅里叶变换_短时傅里叶与小波)
      - [x]
        [卡尔曼滤波](https://junxnone.github.io/math/#/0147_信号与傅里叶变换_滤波器_卡尔曼滤波)
      - [x] [拉普拉斯变换与 Z
        变换](https://junxnone.github.io/math/#/0148_信号与傅里叶变换_拉普拉斯变换与Z变换)
      - [x] [自适应滤波与平滑](/1217_ML_Tasks_TimeSeries_Math_AdaptiveFilter)
      - [x] [经验模态分解 EMD 与 VMD](/1367_ML_Tasks_TimeSeries_Math_EMDVMD)
      - [x] [小波变换与多分辨率分析](/1368_ML_Tasks_TimeSeries_Math_Wavelet)
      - [x] [奇异谱分析 SSA](/1369_ML_Tasks_TimeSeries_Math_SSA)
      - [x] [希尔伯特变换与包络](/1370_ML_Tasks_TimeSeries_Math_HilbertTransform)
      - [x] [数字滤波器设计 FIR
        IIR](/1371_ML_Tasks_TimeSeries_Math_DigitalFilter)
      - [x] [谱图与时频图](/1372_ML_Tasks_TimeSeries_Math_Spectrogram)
      - [x] [动态模态分解 DMD 与 Koopman
        视角](/1218_ML_Tasks_TimeSeries_Math_DMDKoopman)
  - 优化与矩阵（进阶）
      - [x] [低秩近似与张量分解](/1373_ML_Tasks_TimeSeries_Math_LowRankTensor)
      - [x] [稀疏表示与 Lasso 路径](/1374_ML_Tasks_TimeSeries_Math_SparseLasso)
      - [x] [最优传输与 Wasserstein
        距离](/1375_ML_Tasks_TimeSeries_Math_OptimalTransport)
      - [x] [ADMM 与凸优化](/1376_ML_Tasks_TimeSeries_Math_ADMM)

## 3 数据与预处理（入门）

  - 清洗与对齐
      - [x] [数据泄漏与前视偏差](/1227_ML_Tasks_TimeSeries_Data_Leakage)
      - [x] [重采样 对齐与时区处理](/1223_ML_Tasks_TimeSeries_Data_Resampling)
      - [x] [缺失值与不规则采样](/1224_ML_Tasks_TimeSeries_Data_Missing)
      - [x] [异常值与突变点处理](/1225_ML_Tasks_TimeSeries_Data_Outliers)
      - [x] [节假日与日历特征](/1226_ML_Tasks_TimeSeries_Data_Calendar)
      - [x]
        [多源数据时间对齐与融合](/1384_ML_Tasks_TimeSeries_Data_MultiSourceFusion)
      - [x]
        [采样率转换与抗混叠](/1385_ML_Tasks_TimeSeries_Data_SampleRateConversion)
      - [x] [传感器漂移与校准](/1386_ML_Tasks_TimeSeries_Data_SensorDrift)
      - [x] [日志与事件数据转时序](/1387_ML_Tasks_TimeSeries_Data_LogsToSeries)
      - [x] [数据质量评分与监控](/1388_ML_Tasks_TimeSeries_Data_QualityScore)
  - 变换与特征
      - [x] [数据归一化](/0251_ML_PreP_DataNorm)
      - [x] [差分与对数变换 Box-Cox](/1228_ML_Tasks_TimeSeries_Data_Transform)
      - [x] [趋势估计与去趋势](/1389_ML_Tasks_TimeSeries_Data_Detrending)
      - [x] [季节 趋势分解 STL](/1230_ML_Tasks_TimeSeries_Data_STL)
      - [x]
        [周期检测与季节长度估计](/1391_ML_Tasks_TimeSeries_Data_PeriodDetection)
      - [x] [滑窗与样本构造](/1231_ML_Tasks_TimeSeries_Data_Windowing)
      - [x] [RevIN 可逆实例归一化](/1229_ML_Tasks_TimeSeries_Data_RevIN)
      - [x]
        [分位数变换与经验分布](/1390_ML_Tasks_TimeSeries_Data_QuantileTransform)
      - [x]
        [多尺度分解与特征](/1392_ML_Tasks_TimeSeries_Data_MultiScaleFeatures)
      - [x] [分层 分组序列的组织方式](/1232_ML_Tasks_TimeSeries_Data_Hierarchy)
  - 数据集与基准（按需查阅）
      - [x] [时间序列数据集](/0623_Datasets_TS)
      - [x] [UCR 与 UEA 分类档案](/1219_ML_Tasks_TimeSeries_Data_UCRUEA)
      - [x] [M3 M4 M5
        预测竞赛数据](/1220_ML_Tasks_TimeSeries_Data_MCompetitions)
      - [x] [ETT Electricity Weather Traffic
        长期预测基准](/1221_ML_Tasks_TimeSeries_Data_LTSFBenchmarks)
      - [x] [异常检测基准 SMD MSL SWaT
        UCR-Anomaly](/1222_ML_Tasks_TimeSeries_Data_AnomalyBenchmarks)
      - [x] [能源 气象
        交通公开数据集](/1377_ML_Tasks_TimeSeries_Data_PublicDatasets)
      - [x] [医疗生理信号数据集
        PhysioNet](/1378_ML_Tasks_TimeSeries_Data_PhysioNet)
      - [x] [金融行情数据源](/1379_ML_Tasks_TimeSeries_Data_MarketData)
      - [x] [工业退化数据集 C-MAPSS](/1380_ML_Tasks_TimeSeries_Data_CMAPSS)
      - [x] [时空数据集 METR-LA 与
        PEMS](/1381_ML_Tasks_TimeSeries_Data_METRLAPEMS)
  - 存储与增强（进阶）
      - [x] [时序数据库 InfluxDB 与
        TimescaleDB](/1382_ML_Tasks_TimeSeries_Data_TimeSeriesDatabase)
      - [x] [Parquet
        与时序数据存储](/1383_ML_Tasks_TimeSeries_Data_ParquetStorage)
      - [x]
        [增强管线设计](/1393_ML_Tasks_TimeSeries_Data_AugmentationPipeline)

## 4 评估与实验方法（入门）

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
      - [ ] 跨序列指标聚合与加权
      - [x] [分层预测的一致性指标](/1313_ML_Tasks_TimeSeries_Metrics_Hierarchical)
  - 协议
      - [x] [交叉验证](/0249_ML_Metrics_CrossValidation)
      - [x] [滚动起点回测 expanding
        rolling](/1314_ML_Tasks_TimeSeries_Eval_Backtesting)
      - [x] [基线对比与显著性检验
        Diebold-Mariano](/1315_ML_Tasks_TimeSeries_Eval_SignificanceTest)
      - [x] [长期预测基准协议 与 Drop-last
        陷阱](/1316_ML_Tasks_TimeSeries_Eval_LTSFProtocol)
      - [x] [消融实验与超参数公平比较](/1318_ML_Tasks_TimeSeries_Eval_Ablation)
  - 概率与校准评估（进阶）
      - [ ] 严格适当评分规则 Proper Scoring Rules
      - [x] [PIT
        直方图与可靠性图](/1394_ML_Tasks_TimeSeries_Metrics_PITReliability)
      - [x]
        [分位数交叉与修正](/1395_ML_Tasks_TimeSeries_Metrics_QuantileCrossing)
      - [x] [多变量能量得分与
        Variogram](/1396_ML_Tasks_TimeSeries_Metrics_EnergyScore)
      - [x] [区间评分 Winkler 与
        MSIS](/1397_ML_Tasks_TimeSeries_Metrics_WinklerMSIS)
  - 评估框架（进阶）
      - [x] [预测价值
        FVA](/1398_ML_Tasks_TimeSeries_Eval_ForecastValueAdded)
      - [x] [模型置信集
        MCS](/1399_ML_Tasks_TimeSeries_Eval_ModelConfidenceSet)
      - [x] [Friedman Nemenyi 与 CD
        图](/1400_ML_Tasks_TimeSeries_Eval_FriedmanNemenyi)
      - [x] [鲁棒性评估 噪声与扰动](/1401_ML_Tasks_TimeSeries_Eval_Robustness)
      - [x] [评估数据污染检查](/1402_ML_Tasks_TimeSeries_Eval_Contamination)
      - [x] [因果评估 A/B 与
        Uplift](/1403_ML_Tasks_TimeSeries_Eval_ABTestUplift)
      - [x] [可解释性评估](/1404_ML_Tasks_TimeSeries_Eval_ExplainabilityEval)

## 5 经典统计模型（入门）

  - 基线与分解
      - [x] [经典统计模型全景](/0604_ML_Tasks_TimeSeries_Classical)
      - [x] [朴素 季节朴素
        漂移基线](/1233_ML_Tasks_TimeSeries_Classical_Baselines)
      - [x]
        [移动平均与加权平滑](/1234_ML_Tasks_TimeSeries_Classical_MovingAverage)
      - [x] [X-13 与 MSTL 分解](/1334_ML_Tasks_TimeSeries_Data_X13MSTL)
      - [ ] HP 滤波与趋势-周期分解
  - 指数平滑与成分模型
      - [x] [简单 Holt Holt-Winters
        指数平滑](/1239_ML_Tasks_TimeSeries_Classical_ExpSmoothing)
      - [x] [ETS
        状态空间框架](/1335_ML_Tasks_TimeSeries_Classical_ETSStateSpace)
      - [x] [Theta 方法](/1240_ML_Tasks_TimeSeries_Classical_Theta)
      - [x] [TBATS 与多季节](/1241_ML_Tasks_TimeSeries_Classical_TBATS)
      - [x] [Prophet 与可加模型](/1242_ML_Tasks_TimeSeries_Classical_Prophet)
      - [ ] GAM 广义可加模型
  - 线性随机模型
      - [x] [AR MA ARMA
        的识别与估计](/1235_ML_Tasks_TimeSeries_Classical_ARMA)
      - [x] [模型定阶 ACF PACF
        与信息准则](/1237_ML_Tasks_TimeSeries_Classical_OrderSelection)
      - [x] [ARIMA](/0624_ML_Tasks_TimeSeries_Classical_ARIMA)
      - [x] [SARIMA 与
        SARIMAX](/1236_ML_Tasks_TimeSeries_Classical_SARIMA)
      - [ ] 动态回归与 ARIMA 误差 动态谐波回归
      - [x] [残差诊断](/1238_ML_Tasks_TimeSeries_Classical_Diagnostics)
  - 状态空间与多变量
      - [x] [状态空间与 Kalman
        滤波预测](/1243_ML_Tasks_TimeSeries_Classical_StateSpace)
      - [x] [结构时间序列](/1336_ML_Tasks_TimeSeries_Classical_StructuralTS)
      - [x] [VAR 向量自回归](/1244_ML_Tasks_TimeSeries_Classical_VAR)
      - [x] [VAR
        脉冲响应与方差分解](/1340_ML_Tasks_TimeSeries_Classical_VARImpulseResponse)
      - [x] [协整与
        VECM](/1245_ML_Tasks_TimeSeries_Classical_Cointegration)
      - [x] [动态因子模型](/1246_ML_Tasks_TimeSeries_Classical_DynamicFactor)
      - [ ] 粒子滤波与序贯蒙特卡洛
  - 波动率与计数数据
      - [x] [ARCH 与 GARCH
        波动率](/1247_ML_Tasks_TimeSeries_Classical_GARCH)
      - [x] [随机波动率模型
        SV](/1415_ML_Tasks_TimeSeries_Classical_StochasticVolatility)
      - [x] [DCC 与 BEKK 多元
        GARCH](/1338_ML_Tasks_TimeSeries_Classical_MultivariateGARCH)
      - [ ] 计数时间序列 Poisson NB INAR
  - 变点与区制（进阶）
      - [x] [变点检测 PELT 与
        BOCPD](/1405_ML_Tasks_TimeSeries_Classical_ChangePoint)
      - [x] [结构突变检验 Chow 与
        Bai-Perron](/1406_ML_Tasks_TimeSeries_Classical_StructuralBreakTests)
      - [x] [Markov switching
        区制转换](/1407_ML_Tasks_TimeSeries_Classical_MarkovSwitching)
      - [x] [阈值自回归 TAR 与
        STAR](/1408_ML_Tasks_TimeSeries_Classical_ThresholdAR)
      - [x]
        [隐半马尔可夫模型](/1409_ML_Tasks_TimeSeries_Classical_HiddenSemiMarkov)
  - 贝叶斯与因果（进阶）
      - [x] [贝叶斯结构时间序列
        BSTS](/1410_ML_Tasks_TimeSeries_Classical_BayesianStructuralTS)
      - [x] [贝叶斯 VAR](/1411_ML_Tasks_TimeSeries_Classical_BayesianVAR)
      - [x]
        [干预分析与传递函数模型](/1412_ML_Tasks_TimeSeries_Classical_InterventionAnalysis)
      - [x] [CausalImpact
        与合成控制](/1413_ML_Tasks_TimeSeries_Classical_CausalImpact)
      - [x] [双重差分 DiD
        与事件研究](/1414_ML_Tasks_TimeSeries_Classical_DiffInDiff)
  - 长记忆与面板（进阶）
      - [x] [ARFIMA 分数整合](/1416_ML_Tasks_TimeSeries_Classical_ARFIMA)
      - [x]
        [门限协整](/1417_ML_Tasks_TimeSeries_Classical_ThresholdCointegration)
      - [x]
        [面板时间序列](/1418_ML_Tasks_TimeSeries_Classical_PanelTimeSeries)
  - 鲁棒与自动化（进阶）
      - [x] [鲁棒 ARIMA
        与异常值调整](/1419_ML_Tasks_TimeSeries_Classical_RobustARIMA)
      - [x] [自动预测流程
        auto.arima](/1420_ML_Tasks_TimeSeries_Classical_AutoForecasting)
      - [x] [预测区间的
        bootstrap](/1421_ML_Tasks_TimeSeries_Classical_BootstrapIntervals)
      - [x] [非参数预测 核回归与
        LOESS](/1422_ML_Tasks_TimeSeries_Classical_NonparametricForecast)

## 6 机器学习方法（入门）

  - 监督学习化
      - [x] [机器学习时间序列模型](/0605_ML_Tasks_TimeSeries_ML)
      - [x] [滑窗与多步预测四种策略](/1252_ML_Tasks_TimeSeries_ML_Multistep)
      - [x] [滞后 滚动 日历 傅里叶特征](/1253_ML_Tasks_TimeSeries_ML_Features)
      - [x] [时序交叉验证与泄漏](/1254_ML_Tasks_TimeSeries_ML_TimeSeriesCV)
      - [x] [全局模型与局部模型](/1255_ML_Tasks_TimeSeries_ML_GlobalLocal)
      - [x] [树模型为何不会外推](/1256_ML_Tasks_TimeSeries_ML_Extrapolation)
      - [ ] 多序列归一化与序列采样
      - [ ] 时间衰减样本权重
  - 线性与树模型
      - [x] [线性回归](/0722_ML_OML_LinearRegression)
      - [x] [岭回归与 SVR](/1259_ML_Tasks_TimeSeries_ML_RidgeSVR)
      - [x] [随机森林](/0114_ML_OML_RandomForest)
      - [x] [GBDT 集成](/0727_ML_OML_Ensemble_GBDT)
      - [x] [GBDT 预测](/0658_ML_Tasks_TimeSeries_ML_GBDT)
      - [x] [XGBoost](/0728_ML_OML_Ensemble_XGBoost)
      - [x] [XGBoost 时序实战](/1427_ML_Tasks_TimeSeries_ML_XGBoost)
      - [x] [LightGBM 全局预测实战](/1257_ML_Tasks_TimeSeries_ML_LightGBM)
      - [x] [CatBoost 预测](/1428_ML_Tasks_TimeSeries_ML_CatBoost)
      - [x] [分位数回归与
        NGBoost](/1258_ML_Tasks_TimeSeries_ML_QuantileRegression)
      - [x] [分位数随机森林与
        ExtraTrees](/1429_ML_Tasks_TimeSeries_ML_QuantileForest)
      - [ ] 计数与零膨胀目标 Poisson Tweedie 回归
  - 特征与可解释
      - [x] [tsfresh 与 catch22
        特征](/1263_ML_Tasks_TimeSeries_ML_TsfreshCatch22)
      - [x] [PCA](/0731_ML_OML_PCA)
      - [x] [特征选择与滚动重要性](/1423_ML_Tasks_TimeSeries_ML_FeatureSelection)
      - [x] [目标编码与类别特征](/1425_ML_Tasks_TimeSeries_ML_TargetEncoding)
      - [x] [实体嵌入与序列 ID
        嵌入](/1426_ML_Tasks_TimeSeries_ML_EntityEmbedding)
      - [x] [SHAP 与时序可解释](/1424_ML_Tasks_TimeSeries_ML_SHAP)
  - 更多模型（进阶）
      - [x] [高斯过程回归预测](/1430_ML_Tasks_TimeSeries_ML_GPR)
      - [x] [核方法与随机傅里叶特征](/1431_ML_Tasks_TimeSeries_ML_KernelRFF)
      - [x] [贝叶斯线性与动态回归](/1432_ML_Tasks_TimeSeries_ML_BayesianLinear)
  - 自动化与元学习（进阶）
      - [x]
        [AutoGluon-TimeSeries](/1433_ML_Tasks_TimeSeries_ML_AutoGluonTS)
      - [x] [FFORMA 模型自动加权](/1434_ML_Tasks_TimeSeries_ML_FFORMA)
      - [x] [元学习与模型选择](/1435_ML_Tasks_TimeSeries_ML_MetaLearning)
      - [x] [神经架构搜索 时序](/1436_ML_Tasks_TimeSeries_ML_NAS)

## 7 预测通用技术（入门）

  - 可预测性与后处理
      - [ ] 可预测性分析 谱熵 排列熵
      - [ ] 预测反变换与偏差修正
      - [ ] 预测约束 非负 整数 与总量一致
  - 组合与层级
      - [x] [预测组合](/1250_ML_Tasks_TimeSeries_Classical_Combination)
      - [x] [层级预测与协调](/1249_ML_Tasks_TimeSeries_Classical_Hierarchical)
      - [ ] 时间聚合与时间层级预测
  - 不确定性与校准
      - [x] [共形预测与预测区间校准](/1251_ML_Tasks_TimeSeries_Classical_Conformal)
      - [x] [时序共形 ACI 与
        EnbPI](/1339_ML_Tasks_TimeSeries_Classical_ConformalTimeSeries)
  - 特殊需求
      - [x] [间歇需求 Croston 与
        TSB](/1248_ML_Tasks_TimeSeries_Classical_Croston)
      - [ ] 冷启动与新序列预测
      - [ ] 事件 促销 节假日效应建模
  - 在线与人工（进阶）
      - [ ] 在线学习与自适应预测
      - [ ] 人工干预与预测调整

## 8 深度学习基础（进阶）

  - 神经网络基础（前置）
      - [x] [线性层](/0612_ML_Op_Linear)
      - [x] [激活函数](/0279_ML_Op_AF)
      - [x] [反向传播与梯度](/0914_LM_Basics_Backprop)
      - [x] [优化器 SGD 与 Adam](/0915_LM_Basics_Optimizers)
      - [x] [学习率与调度](/0265_ML_Arch_LR)
      - [x] [正则化](/0252_ML_Op_Regularization)
      - [x] [Dropout](/0258_ML_Op_Dropout)
      - [x] [BatchNorm](/0614_ML_Op_Norm_BatchNorm)
  - 基础算子
      - [x] [循环算子 RNN LSTM GRU](/0618_ML_Op_Recurrent)
      - [x] [因果卷积与膨胀卷积](/1267_ML_Tasks_TimeSeries_Deep_CausalDilated)
      - [x] [注意力机制](/0210_ML_Attention)
      - [x] [多头注意力 MHA](/0500_ML_Attention_MHA)
      - [x] [位置编码](/0213_ML_Attention_PE)
      - [x] [LayerNorm](/0615_ML_Op_Norm_LayerNorm)
      - [x] [Transformer](/0229_ML_Transformer)
  - 时序特有设计
      - [x] [Token 化 点 token patch token 变量
        token](/1269_ML_Tasks_TimeSeries_Deep_Tokenization)
      - [x]
        [通道独立与通道混合](/1270_ML_Tasks_TimeSeries_Deep_ChannelIndependence)
      - [x] [回看窗口长度的选择](/1271_ML_Tasks_TimeSeries_Deep_LookbackWindow)
      - [x] [时间嵌入与日历嵌入](/1445_ML_Tasks_TimeSeries_Deep_TimeEmbedding)
      - [ ] 归一化与分布偏移处理 Dish-TS SAN
      - [x] [复杂度对比 RNN CNN 注意力
        SSM](/1272_ML_Tasks_TimeSeries_Deep_Complexity)
      - [x] [小数据与过拟合](/1273_ML_Tasks_TimeSeries_Deep_SmallData)
      - [ ] 有效样本量 自相关与泛化
  - 损失与训练目标
      - [x] [损失函数](/0281_ML_Arch_Func_LossFunction)
      - [x] [损失函数选择 MSE MAE
        Huber](/1446_ML_Tasks_TimeSeries_Deep_LossSelection)
      - [x]
        [分位数损失与概率输出头](/1268_ML_Tasks_TimeSeries_Deep_ProbabilisticHead)
      - [x]
        [多步预测的训练目标](/1448_ML_Tasks_TimeSeries_Deep_MultiStepObjective)
      - [x]
        [课程学习与多任务训练](/1447_ML_Tasks_TimeSeries_Deep_CurriculumMultiTask)
  - 训练与工程
      - [ ] 时序 Dataset 与 DataLoader 滑窗采样
      - [x] [滚动起点训练与验证集划分](/1274_ML_Tasks_TimeSeries_Deep_TrainingSplit)
      - [x]
        [学习率调度与早停](/1275_ML_Tasks_TimeSeries_Deep_LRScheduleEarlyStop)
      - [x] [超参数搜索与 Optuna](/1276_ML_Tasks_TimeSeries_Deep_HPOOptuna)
      - [x] [随机种子与方差评估](/1449_ML_Tasks_TimeSeries_Deep_SeedVariance)
      - [x] [PyTorch 工具总览](/0168_Tools_Pytorch)
      - [x] [PyTorch AMP 混合精度](/0596_Tools_Pytorch_Speed_AMP)
      - [x] [PyTorch 多卡 DDP](/0597_Tools_Pytorch_mGPUs_DDP)

## 9 深度学习 循环与卷积（进阶）

  - RNN 系列
      - [x] [LSTM 与 GRU 预测基线](/1277_ML_Tasks_TimeSeries_Deep_LSTMGRU)
      - [x] [编码器解码器与 Seq2Seq](/1453_ML_Tasks_TimeSeries_Deep_Seq2Seq)
      - [x] [DeepAR](/0625_ML_Tasks_TimeSeries_Deep_DeepAR)
      - [x] [ES-RNN 统计与深度混合](/1278_ML_Tasks_TimeSeries_Deep_ESRNN)
      - [x] [SegRNN](/0666_ML_Tasks_TimeSeries_Deep_SegRNN)
      - [x] [层次 RNN 与 Clockwork
        RNN](/1452_ML_Tasks_TimeSeries_Deep_HierarchicalRNN)
      - [x] [xLSTM 与时序](/1455_ML_Tasks_TimeSeries_Deep_xLSTM)
  - CNN 系列
      - [x] [WaveNet](/1279_ML_Tasks_TimeSeries_Deep_WaveNet)
      - [x] [TCN](/0626_ML_Tasks_TimeSeries_Deep_TCN)
      - [x] [LSTNet](/1280_ML_Tasks_TimeSeries_Deep_LSTNet)
      - [x] [SCINet](/0674_ML_Tasks_TimeSeries_Deep_SCINet)
      - [x] [MICN](/0683_ML_Tasks_TimeSeries_Deep_MICN)
      - [x] [TimesNet](/0631_ML_Tasks_TimeSeries_Deep_TimesNet)
      - [x] [LightTS](/0667_ML_Tasks_TimeSeries_Deep_LightTS)
      - [x] [ModernTCN](/1451_ML_Tasks_TimeSeries_Deep_ModernTCN)

## 10 深度学习 MLP 与线性（进阶）

  - 线性与分解
      - [x] [DLinear](/0630_ML_Tasks_TimeSeries_Deep_DLinear)
      - [x] [RLinear 与
        NLinear](/1459_ML_Tasks_TimeSeries_Deep_RLinearNLinear)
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
  - 近年轻量模型（进阶）
      - [x] [FITS 频域低参数模型](/1456_ML_Tasks_TimeSeries_Deep_FITS)
      - [x] [SparseTSF](/1457_ML_Tasks_TimeSeries_Deep_SparseTSF)
      - [x] [CycleNet 周期建模](/1458_ML_Tasks_TimeSeries_Deep_CycleNet)
      - [x] [TimeBase 极简基线](/1460_ML_Tasks_TimeSeries_Deep_TimeBase)
      - [x] [TimeKAN 与 KAN 时序](/1461_ML_Tasks_TimeSeries_Deep_TimeKAN)

## 11 深度学习 Transformer（进阶）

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
  - 反思与技术基础
      - [x] [Transformer
        预测的失败案例](/1471_ML_Tasks_TimeSeries_Deep_TransformerFailure)
      - [x] [MLP 与 Transformer
        之争](/1281_ML_Tasks_TimeSeries_Deep_MLPvsTransformer)
      - [x] [稀疏与线性注意力
        时序](/1467_ML_Tasks_TimeSeries_Deep_SparseLinearAttention)
      - [x] [RoPE 与相对位置编码](/1469_ML_Tasks_TimeSeries_Deep_RoPE)
      - [x] [变量位置编码](/1470_ML_Tasks_TimeSeries_Deep_VariablePE)
      - [x] [FlashAttention
        与长序列训练](/1468_ML_Tasks_TimeSeries_Deep_FlashAttention)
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
  - 多尺度与近期改进（进阶）
      - [x] [Pathformer 多尺度](/1462_ML_Tasks_TimeSeries_Deep_Pathformer)
      - [x] [TimeBridge](/1463_ML_Tasks_TimeSeries_Deep_TimeBridge)
      - [x] [PDF 周期解耦](/1464_ML_Tasks_TimeSeries_Deep_PDF)
      - [x] [CATS 与交叉注意力](/1465_ML_Tasks_TimeSeries_Deep_CATS)
      - [x] [Basisformer](/1466_ML_Tasks_TimeSeries_Deep_Basisformer)
  - 协变量与可解释
      - [x] [TFT](/0634_ML_Tasks_TimeSeries_Deep_TFT)
      - [x] [MSGNet](/0675_ML_Tasks_TimeSeries_Deep_MSGNet)

## 12 状态空间与 Mamba（进阶）

  - SSM 基础
      - [ ] SSM 基础 连续系统 离散化 HiPPO
      - [x] [S4](/0642_ML_Tasks_TimeSeries_Deep_S4)
      - [x] [S5 与 LRU](/1284_ML_Tasks_TimeSeries_Deep_S5LRU)
      - [x] [LRU 线性循环单元](/1348_ML_Tasks_TimeSeries_Deep_LRU)
  - Mamba 家族
      - [x] [Mamba](/0643_ML_Tasks_TimeSeries_Deep_Mamba)
      - [x] [S-Mamba](/0644_ML_Tasks_TimeSeries_Deep_SMamba)
      - [x] [单层 Mamba](/0687_ML_Tasks_TimeSeries_Deep_MambaSingleLayer)
      - [x] [LM 前沿 Mamba](/1169_LM_Frontier_Mamba)
      - [x] [Mamba-2 与 SSD](/1472_ML_Tasks_TimeSeries_Deep_Mamba2SSD)
      - [x] [TimeMachine](/1473_ML_Tasks_TimeSeries_Deep_TimeMachine)
      - [x] [双向 Mamba
        与变量扫描](/1474_ML_Tasks_TimeSeries_Deep_BiMambaVariableScan)
  - 线性 RNN 与混合（进阶）
      - [x] [混合 SSM
        与注意力](/1475_ML_Tasks_TimeSeries_Deep_HybridSSMAttention)
      - [x] [RWKV 与线性 RNN
        预测](/1476_ML_Tasks_TimeSeries_Deep_RWKVLinearRNN)
      - [x] [SSM 的不规则采样](/1477_ML_Tasks_TimeSeries_Deep_SSMIrregular)
      - [x] [SSM 与 Transformer
        的取舍](/1285_ML_Tasks_TimeSeries_Deep_SSMvsTransformer)

## 13 概率与不确定性深度专题（进阶）

  - 不确定性估计
      - [x] [MC Dropout
        与贝叶斯神经网络](/1440_ML_Tasks_TimeSeries_Deep_MCDropoutBNN)
      - [x] [深度集成与不确定性](/1441_ML_Tasks_TimeSeries_Deep_DeepEnsemble)
      - [x] [证据学习 Evidential](/1442_ML_Tasks_TimeSeries_Deep_Evidential)
      - [x] [神经过程 Neural
        Process](/1438_ML_Tasks_TimeSeries_Deep_NeuralProcess)
      - [x] [深度高斯过程与深度核](/1439_ML_Tasks_TimeSeries_Deep_DeepGPKernel)
  - 连续时间与物理混合
      - [x] [Neural ODE 与 Neural
        CDE](/1437_ML_Tasks_TimeSeries_Deep_NeuralODECDE)
      - [ ] 物理信息与机理混合建模 PINN
  - 检索与记忆
      - [x]
        [检索增强时序预测](/1443_ML_Tasks_TimeSeries_Deep_RetrievalAugmented)
      - [x] [记忆网络与外部知识](/1444_ML_Tasks_TimeSeries_Deep_MemoryNetwork)
  - 非平稳与分布偏移
      - [ ] 时序域适应与分布偏移

## 14 表示学习与生成式模型（专家）

  - 生成式与自监督基础（前置）
      - [x] [VAE 基础](/1136_LM_Diffusion_VAE)
      - [x]
        [变分推断](https://junxnone.github.io/math/#/0146_数理统计_贝叶斯统计_变分推断)
      - [ ] 对比学习基础 InfoNCE
      - [ ] 掩码预训练基础 MAE 与 BERT
      - [ ] GAN 基础
      - [x] [扩散模型基础](/0445_LM_VLM_StableDiffusion_Algos)
  - 表示学习
      - [x] [TS2Vec](/0646_ML_Tasks_TimeSeries_Generative_TS2Vec)
      - [x] [CoST 与 TNC](/1286_ML_Tasks_TimeSeries_Generative_CoSTTNC)
      - [x] [TNC 时间邻域编码](/1349_ML_Tasks_TimeSeries_Generative_TNC)
      - [x] [TS-TCC 对比学习](/1478_ML_Tasks_TimeSeries_Generative_TSTCC)
      - [x] [TF-C 时频一致性对比](/1287_ML_Tasks_TimeSeries_Generative_TFC)
      - [x] [TimesURL
        通用表示](/1479_ML_Tasks_TimeSeries_Generative_TimesURL)
      - [x] [掩码预训练
        TST](/1480_ML_Tasks_TimeSeries_Generative_MaskedPretrainTST)
      - [x] [SimMTM
        掩码重构预训练](/1288_ML_Tasks_TimeSeries_Generative_SimMTM)
      - [x] [时序图像化 GAF 与
        RP](/1481_ML_Tasks_TimeSeries_Generative_ImagingGAFRP)
      - [x] [表示评估
        线性探测](/1482_ML_Tasks_TimeSeries_Generative_LinearProbe)
  - 生成式预测与填补
      - [x] [生成式总览](/0607_ML_Tasks_TimeSeries_Generative)
      - [x] [TimeVAE 与
        TimeGAN](/1289_ML_Tasks_TimeSeries_Generative_TimeVAETimeGAN)
      - [x] [TimeGrad](/0645_ML_Tasks_TimeSeries_Generative_TimeGrad)
      - [x] [CSDI](/0647_ML_Tasks_TimeSeries_Generative_CSDI)
      - [x] [扩散模型 TSDiff 与
        DiffusionTS](/1290_ML_Tasks_TimeSeries_Generative_DiffusionTS)
      - [x] [TimeDiff
        非自回归扩散](/1484_ML_Tasks_TimeSeries_Generative_TimeDiff)
      - [x] [SSSD 结构化状态空间扩散](/1485_ML_Tasks_TimeSeries_Generative_SSSD)
      - [x]
        [流匹配与时间序列](/1291_ML_Tasks_TimeSeries_Generative_FlowMatching)
      - [x] [归一化流 Real NVP 与
        MAF](/1483_ML_Tasks_TimeSeries_Generative_NormalizingFlow)
  - 生成式应用与评估
      - [x]
        [条件生成与情景模拟](/1486_ML_Tasks_TimeSeries_Generative_ConditionalGeneration)
      - [x]
        [合成数据与数据增强](/1292_ML_Tasks_TimeSeries_Generative_SyntheticData)
      - [x] [合成数据评估 TSTR](/1488_ML_Tasks_TimeSeries_Generative_TSTR)
      - [x] [差分隐私合成](/1487_ML_Tasks_TimeSeries_Generative_DPSynthetic)
      - [x] [概率预测评估 CRPS](/1293_ML_Tasks_TimeSeries_Generative_CRPS)

## 15 基础模型与大模型（专家）

  - 概览与评估
      - [x] [基础模型总览](/0608_ML_Tasks_TimeSeries_Foundation)
      - [x] [零样本评估与基准
        GIFT-Eval](/1294_ML_Tasks_TimeSeries_Foundation_ZeroShotBenchmark)
      - [x] [GIFT-Eval
        基准详解](/1347_ML_Tasks_TimeSeries_Foundation_GIFTEval)
      - [x]
        [污染与评估泄漏](/1501_ML_Tasks_TimeSeries_Foundation_PretrainContamination)
      - [x]
        [基础模型选型与部署成本](/1298_ML_Tasks_TimeSeries_Foundation_SelectionCost)
  - 模型家族（从零预训练）
      - [x] [TimesFM](/0654_ML_Tasks_TimeSeries_Foundation_TimesFM)
      - [x] [TimesFM
        2.5](/1489_ML_Tasks_TimeSeries_Foundation_TimesFM25)
      - [x] [Chronos](/0660_ML_Tasks_TimeSeries_Foundation_Chronos)
      - [x]
        [Chronos-Bolt](/1495_ML_Tasks_TimeSeries_Foundation_ChronosBolt)
      - [x] [Chronos-2](/0682_ML_Tasks_TimeSeries_Foundation_Chronos2)
      - [x] [Moirai](/0657_ML_Tasks_TimeSeries_Foundation_Moirai)
      - [x] [Moirai-MoE 与 Moirai
        2](/1490_ML_Tasks_TimeSeries_Foundation_MoiraiMoE)
      - [x] [Timer](/0656_ML_Tasks_TimeSeries_Foundation_Timer)
      - [x] [Time-MoE](/0662_ML_Tasks_TimeSeries_Foundation_TimeMoE)
      - [x] [Sundial](/0663_ML_Tasks_TimeSeries_Foundation_Sundial)
      - [x] [MOMENT](/0659_ML_Tasks_TimeSeries_Foundation_MOMENT)
      - [x] [TTM](/0655_ML_Tasks_TimeSeries_Foundation_TTM)
      - [x] [TiRex](/0681_ML_Tasks_TimeSeries_Foundation_TiRex)
      - [x] [Lag-Llama](/0653_ML_Tasks_TimeSeries_Foundation_LagLlama)
      - [x] [TimeGPT-1](/0652_ML_Tasks_TimeSeries_Foundation_TimeGPT1)
      - [x] [Toto](/1491_ML_Tasks_TimeSeries_Foundation_Toto)
      - [x] [Kairos](/1492_ML_Tasks_TimeSeries_Foundation_Kairos)
      - [x] [TabPFN-TS](/1493_ML_Tasks_TimeSeries_Foundation_TabPFNTS)
      - [x] [ForecastPFN
        与先验预训练](/1494_ML_Tasks_TimeSeries_Foundation_ForecastPFN)
  - 适配与使用
      - [x] [微调 全参数 LoRA
        线性探测](/1295_ML_Tasks_TimeSeries_Foundation_FineTuning)
      - [x] [协变量与多变量支持](/1296_ML_Tasks_TimeSeries_Foundation_Covariates)
      - [x]
        [上下文长度与概率输出](/1297_ML_Tasks_TimeSeries_Foundation_ContextProbOutput)
      - [x]
        [上下文学习与时序](/1510_ML_Tasks_TimeSeries_Foundation_InContextLearning)
  - 复用大语言模型
      - [x] [LLM
        对时序预测有用吗](/0661_ML_Tasks_TimeSeries_Foundation_LLMUseful)
      - [x] [GPT4TS](/0650_ML_Tasks_TimeSeries_Foundation_GPT4TS)
      - [x] [Time-LLM](/0651_ML_Tasks_TimeSeries_Foundation_TimeLLM)
      - [x] [文本与时序对齐
        TimeCMA](/1507_ML_Tasks_TimeSeries_Foundation_TimeCMA)
      - [x] [Tokenizer](/0822_LM_Train_Tokenizer)
      - [x] [LoRA](/0406_LM_FT_LoRA)
  - 预训练数据与方法（进阶）
      - [x] [LOTSA
        与大规模预训练语料](/1496_ML_Tasks_TimeSeries_Foundation_LOTSA)
      - [x] [KernelSynth
        合成预训练](/1497_ML_Tasks_TimeSeries_Foundation_KernelSynth)
      - [x] [时序基础模型扩展律](/1498_ML_Tasks_TimeSeries_Foundation_ScalingLaw)
      - [x]
        [持续预训练与遗忘](/1499_ML_Tasks_TimeSeries_Foundation_ContinualPretrain)
      - [x] [蒸馏与小型化](/1500_ML_Tasks_TimeSeries_Foundation_Distillation)
  - 领域基础模型（进阶）
      - [x] [电力与能源基础模型](/1502_ML_Tasks_TimeSeries_Foundation_EnergyFM)
      - [x] [气象 GraphCast 与
        Pangu](/1503_ML_Tasks_TimeSeries_Foundation_WeatherFM)
      - [x] [医疗 ECG EEG
        基础模型](/1504_ML_Tasks_TimeSeries_Foundation_MedicalFM)
      - [x] [金融基础模型](/1505_ML_Tasks_TimeSeries_Foundation_FinanceFM)
      - [x] [云运维基础模型](/1506_ML_Tasks_TimeSeries_Foundation_AIOpsFM)
  - LLM 与 Agent 应用（进阶）
      - [x] [时序问答与推理](/1508_ML_Tasks_TimeSeries_Foundation_TimeSeriesQA)
      - [x]
        [提示设计与数值文本化](/1509_ML_Tasks_TimeSeries_Foundation_PromptDesign)
      - [x] [LLM Agent
        预测](/1511_ML_Tasks_TimeSeries_Foundation_LLMAgent)
      - [x]
        [预测报告自动生成](/1512_ML_Tasks_TimeSeries_Foundation_ReportGeneration)

## 16 异常检测（任务）

  - 问题与评估基础
      - [x] [异常检测总览](/0609_ML_Tasks_TimeSeries_Anomaly)
      - [ ] 异常类型 点 上下文 集体异常 与问题设定
      - [x] [异常检测评估指标](/0711_ML_Metrics_Anomaly)
      - [x] [点调整 PA 的陷阱与 VUS
        指标](/1306_ML_Tasks_TimeSeries_Anomaly_PointAdjust)
      - [x] [基准 TSB-AD 与数据质量问题](/1308_ML_Tasks_TimeSeries_Anomaly_TSBAD)
  - 统计与传统方法
      - [ ] 稳健统计检测 Z-score MAD IQR
      - [ ] 基于分解的检测 STL 残差与 ESD
      - [x] [控制图 3σ CUSUM
        EWMA](/1299_ML_Tasks_TimeSeries_Anomaly_ControlChart)
      - [x] [距离与密度方法 LOF
        kNN](/1300_ML_Tasks_TimeSeries_Anomaly_DistanceDensity)
      - [x] [PCA 与残差方法](/1301_ML_Tasks_TimeSeries_Anomaly_PCAResidual)
      - [x] [Isolation Forest](/0733_ML_OML_IsolationForest)
      - [ ] One-Class SVM
      - [x] [Matrix Profile
        子序列异常](/1302_ML_Tasks_TimeSeries_Anomaly_MatrixProfile)
  - 深度方法
      - [x] [重构类 USAD 与
        LSTM-AE](/1303_ML_Tasks_TimeSeries_Anomaly_Reconstruction)
      - [x] [预测类 与
        对比学习类](/1304_ML_Tasks_TimeSeries_Anomaly_PredictionContrastive)
      - [x] [Anomaly
        Transformer](/0648_ML_Tasks_TimeSeries_Anomaly_AnomalyTransformer)
      - [x] [TranAD](/0649_ML_Tasks_TimeSeries_Anomaly_TranAD)
      - [x] [KANAD](/0680_ML_Tasks_TimeSeries_Anomaly_KANAD)
      - [x] [DCdetector
        对比检测](/1527_ML_Tasks_TimeSeries_Anomaly_DCdetector)
      - [x]
        [扩散与流模型异常检测](/1529_ML_Tasks_TimeSeries_Anomaly_DiffusionFlowAnomaly)
      - [x] [基础模型异常检测
        MOMENT](/1528_ML_Tasks_TimeSeries_Anomaly_MOMENTAnomaly)
      - [x] [LLM 零样本异常检测](/1305_ML_Tasks_TimeSeries_Anomaly_LLMZeroShot)
  - 多变量与定位
      - [x]
        [多变量异常的变量定位](/1513_ML_Tasks_TimeSeries_Anomaly_VariableLocalization)
      - [x] [图异常检测 GDN](/1514_ML_Tasks_TimeSeries_Anomaly_GDN)
      - [x]
        [因果异常传播](/1515_ML_Tasks_TimeSeries_Anomaly_CausalPropagation)
      - [x] [变量级归因](/1516_ML_Tasks_TimeSeries_Anomaly_Attribution)
  - 变点与漂移检测
      - [x] [在线变点检测 BOCPD](/1517_ML_Tasks_TimeSeries_Anomaly_BOCPD)
      - [x] [漂移检测 ADWIN
        DDM](/1518_ML_Tasks_TimeSeries_Anomaly_DriftDetection)
      - [x]
        [变点评估指标](/1519_ML_Tasks_TimeSeries_Anomaly_ChangePointMetrics)
  - 弱监督与合成异常（进阶）
      - [x] [半监督异常检测](/1520_ML_Tasks_TimeSeries_Anomaly_SemiSupervised)
      - [x] [主动学习与标注](/1521_ML_Tasks_TimeSeries_Anomaly_ActiveLearning)
      - [x]
        [合成异常注入方法](/1522_ML_Tasks_TimeSeries_Anomaly_SyntheticInjection)
      - [x] [少样本异常检测](/1523_ML_Tasks_TimeSeries_Anomaly_FewShot)
      - [x] [弱监督与 PU
        学习](/1524_ML_Tasks_TimeSeries_Anomaly_WeakSupervisionPU)
  - 流式 解释与落地
      - [x] [流式异常检测 RRCF 与
        HTM](/1525_ML_Tasks_TimeSeries_Anomaly_StreamingRRCFHTM)
      - [x] [异常解释 SHAP
        与规则](/1526_ML_Tasks_TimeSeries_Anomaly_Explanation)
      - [x] [阈值选择 POT
        与动态阈值](/1307_ML_Tasks_TimeSeries_Anomaly_Threshold)
      - [x]
        [告警降噪与根因分析](/1309_ML_Tasks_TimeSeries_Anomaly_AlertReduction)

## 17 时序分类 回归与聚类（任务）

  - 任务与评估
      - [x] [分类 回归
        聚类的任务定义](/1530_ML_Tasks_TimeSeries_Classification_TaskDefinition)
      - [x] [UCR UEA 评估协议与 CD
        图](/1531_ML_Tasks_TimeSeries_Classification_UCRUEAProtocol)
      - [x]
        [多变量分类数据与基准](/1532_ML_Tasks_TimeSeries_Classification_MultivariateBenchmarks)
      - [x]
        [早期分类](/1533_ML_Tasks_TimeSeries_Classification_EarlyClassification)
      - [x]
        [类别不平衡与代价敏感](/1534_ML_Tasks_TimeSeries_Classification_ImbalanceCostSensitive)
  - 经典与相似性方法
      - [ ] 时序相似性度量总览 Euclidean DTW LCSS EDR
      - [x] [kNN 与 DTW](/1260_ML_Tasks_TimeSeries_ML_DTW)
      - [x] [DTW 算法与约束](/1337_ML_Tasks_TimeSeries_ML_DTWAlgorithm)
      - [x] [Matrix Profile 与
        Shapelet](/1264_ML_Tasks_TimeSeries_ML_MatrixProfile)
      - [x] [符号化 SAX 与 BOSS](/1265_ML_Tasks_TimeSeries_ML_SAX)
      - [ ] 子序列检索与索引 iSAX
      - [x] [Shapelet
        学习](/1538_ML_Tasks_TimeSeries_Classification_ShapeletLearning)
      - [x] [区间方法 CIF 与
        DrCIF](/1344_ML_Tasks_TimeSeries_ML_IntervalClassifiers)
      - [x] [字典方法 TDE 与
        WEASEL](/1345_ML_Tasks_TimeSeries_ML_DictionaryClassifiers)
      - [x] [ROCKET](/0627_ML_Tasks_TimeSeries_ML_ROCKET)
      - [x] [MiniRocket 与
        MultiRocket](/1261_ML_Tasks_TimeSeries_ML_MiniRocket)
      - [x] [MultiRocket
        多池化算子](/1346_ML_Tasks_TimeSeries_ML_MultiRocket)
      - [x] [Hydra 与 ROCKET
        变体](/1537_ML_Tasks_TimeSeries_Classification_HydraRocketVariants)
      - [x] [HIVE-COTE 与区间 字典方法](/1262_ML_Tasks_TimeSeries_ML_HIVECOTE)
  - 深度分类方法
      - [x]
        [InceptionTime](/1450_ML_Tasks_TimeSeries_Deep_InceptionTime)
      - [x] [InceptionTime 与 ResNet
        分类](/1535_ML_Tasks_TimeSeries_Classification_InceptionResNet)
      - [x] [Transformer 分类
        TST](/1536_ML_Tasks_TimeSeries_Classification_TSTClassification)
  - 聚类
      - [x] [聚类与原型](/1266_ML_Tasks_TimeSeries_ML_Clustering)
      - [ ] k-Shape 与 DBA 聚类
      - [ ] 深度时序聚类
      - [x] [聚类评估指标](/0719_ML_Metrics_Clustering)
  - 回归与迁移
      - [x] [时序外生回归 TSER](/1539_ML_Tasks_TimeSeries_Classification_TSER)
      - [x]
        [预训练迁移分类](/1540_ML_Tasks_TimeSeries_Classification_PretrainTransfer)
      - [x]
        [半监督分类](/1541_ML_Tasks_TimeSeries_Classification_ClsSemiSupervised)
      - [x]
        [分类数据增强](/1542_ML_Tasks_TimeSeries_Classification_Augmentation)
  - 应用与可解释
      - [ ] 传感器活动识别 HAR 管线
      - [x] [CAM 与关键子序列](/1543_ML_Tasks_TimeSeries_Classification_CAM)
      - [x] [SHAP
        分类解释](/1544_ML_Tasks_TimeSeries_Classification_SHAPClassification)
      - [x]
        [反事实解释](/1545_ML_Tasks_TimeSeries_Classification_Counterfactual)

## 18 插补与补全（任务）

  - 缺失机制与评估
      - [x] [MCAR MAR MNAR
        缺失机制](/1546_ML_Tasks_TimeSeries_Imputation_MissingMechanism)
      - [x]
        [插补评估与掩码协议](/1547_ML_Tasks_TimeSeries_Imputation_EvalMasking)
      - [x]
        [插补对下游任务的影响](/1548_ML_Tasks_TimeSeries_Imputation_DownstreamImpact)
  - 传统插补
      - [x]
        [线性与样条插值](/1549_ML_Tasks_TimeSeries_Imputation_Interpolation)
      - [x]
        [卡尔曼平滑插补](/1550_ML_Tasks_TimeSeries_Imputation_KalmanSmoothing)
      - [x]
        [低秩与矩阵补全](/1551_ML_Tasks_TimeSeries_Imputation_LowRankCompletion)
      - [x] [EM
        与多重插补](/1552_ML_Tasks_TimeSeries_Imputation_EMMultipleImputation)
  - 深度插补
      - [x] [双向模型与填补](/1454_ML_Tasks_TimeSeries_Deep_Bidirectional)
      - [x] [GRU-D 与
        BRITS](/1553_ML_Tasks_TimeSeries_Imputation_GRUDBRITS)
      - [x] [SAITS](/1554_ML_Tasks_TimeSeries_Imputation_SAITS)
      - [x] [GP-VAE](/1555_ML_Tasks_TimeSeries_Imputation_GPVAE)
      - [x] [扩散插补 CSDI
        进阶](/1556_ML_Tasks_TimeSeries_Imputation_CSDIAdvanced)
      - [x]
        [基础模型插补](/1557_ML_Tasks_TimeSeries_Imputation_FoundationImputation)
  - 重构与超分
      - [x]
        [时间序列超分辨率](/1558_ML_Tasks_TimeSeries_Imputation_SuperResolution)
      - [x]
        [虚拟传感器与重构](/1559_ML_Tasks_TimeSeries_Imputation_VirtualSensor)
      - [x] [去噪自编码器](/1560_ML_Tasks_TimeSeries_Imputation_DenoisingAE)

## 19 因果与可解释（任务）

  - 因果基础
      - [ ] 因果图 DAG 与结构因果模型 do 算子
  - 因果发现
      - [x] [格兰杰因果进阶](/1561_ML_Tasks_TimeSeries_Causal_GrangerAdvanced)
      - [x] [PCMCI 与 tigramite](/1562_ML_Tasks_TimeSeries_Causal_PCMCI)
      - [x] [传递熵](/1563_ML_Tasks_TimeSeries_Causal_TransferEntropy)
      - [x] [VAR-LiNGAM](/1564_ML_Tasks_TimeSeries_Causal_VARLiNGAM)
      - [x] [神经格兰杰](/1565_ML_Tasks_TimeSeries_Causal_NeuralGranger)
  - 因果推断
      - [x]
        [干预效应与反事实预测](/1566_ML_Tasks_TimeSeries_Causal_InterventionCounterfactual)
      - [x] [合成控制进阶](/1567_ML_Tasks_TimeSeries_Causal_SyntheticControl)
      - [x]
        [时变处理效应](/1568_ML_Tasks_TimeSeries_Causal_TimeVaryingTreatment)
      - [x]
        [因果表示与不变性](/1569_ML_Tasks_TimeSeries_Causal_CausalRepresentation)
  - 可解释预测
      - [x]
        [分解式可解释预测](/1572_ML_Tasks_TimeSeries_Causal_DecompositionInterpretable)
      - [x] [特征归因 IG 与 SHAP
        时序](/1570_ML_Tasks_TimeSeries_Causal_FeatureAttribution)
      - [x]
        [注意力解释的局限](/1571_ML_Tasks_TimeSeries_Causal_AttentionExplanation)
      - [x] [概念与规则提取](/1573_ML_Tasks_TimeSeries_Causal_ConceptRule)

## 20 时空与多模态（任务）

  - 时空预测
      - [x] [时空数据基础](/1574_ML_Tasks_TimeSeries_Spatiotemporal_Basics)
      - [ ] 图神经网络基础 GCN GAT 消息传递
      - [x] [ConvLSTM 与
        PredRNN](/1575_ML_Tasks_TimeSeries_Spatiotemporal_ConvLSTMPredRNN)
      - [x] [图时空模型 STGCN 与 Graph
        WaveNet](/1283_ML_Tasks_TimeSeries_Deep_STGNN)
      - [x] [交通预测 DCRNN MTGNN
        AGCRN](/1577_ML_Tasks_TimeSeries_Spatiotemporal_TrafficGNN)
      - [x]
        [Earthformer](/1576_ML_Tasks_TimeSeries_Spatiotemporal_Earthformer)
      - [x] [空间插值与克里金](/1578_ML_Tasks_TimeSeries_Spatiotemporal_Kriging)
      - [x]
        [神经气象模型](/1579_ML_Tasks_TimeSeries_Spatiotemporal_NeuralWeather)
  - 事件序列与点过程
      - [x] [Hawkes 过程](/1580_ML_Tasks_TimeSeries_Spatiotemporal_Hawkes)
      - [x]
        [神经点过程](/1581_ML_Tasks_TimeSeries_Spatiotemporal_NeuralPointProcess)
      - [x]
        [事件序列预测](/1582_ML_Tasks_TimeSeries_Spatiotemporal_EventSequence)
  - 多模态融合
      - [x]
        [文本与时序融合](/1583_ML_Tasks_TimeSeries_Spatiotemporal_TextTSFusion)
      - [x] [图像与时序 卫星](/1584_ML_Tasks_TimeSeries_Spatiotemporal_ImageTS)
      - [x] [日志 指标
        追踪联合](/1585_ML_Tasks_TimeSeries_Spatiotemporal_LogMetricTrace)
      - [x]
        [时序问答基准](/1586_ML_Tasks_TimeSeries_Spatiotemporal_TSQABenchmark)

## 21 预测性维护与 RUL（行业）

  - 退化与健康
      - [x] [退化轨迹与 Wiener
        过程](/1587_ML_Tasks_TimeSeries_Maintenance_DegradationWiener)
      - [x]
        [健康指标构造](/1588_ML_Tasks_TimeSeries_Maintenance_HealthIndicator)
      - [x] [振动分析
        包络谱](/1589_ML_Tasks_TimeSeries_Maintenance_VibrationEnvelope)
      - [x]
        [故障诊断与分类](/1590_ML_Tasks_TimeSeries_Maintenance_FaultDiagnosis)
  - 剩余寿命预测
      - [x] [RUL
        经典模型](/1591_ML_Tasks_TimeSeries_Maintenance_RULClassical)
      - [x] [深度 RUL 预测](/1592_ML_Tasks_TimeSeries_Maintenance_RULDeep)
      - [x] [RUL
        不确定性](/1593_ML_Tasks_TimeSeries_Maintenance_RULUncertainty)
      - [x] [C-MAPSS
        基准复现](/1594_ML_Tasks_TimeSeries_Maintenance_CMAPSSRepro)
  - 维护决策
      - [x]
        [维护策略与成本优化](/1595_ML_Tasks_TimeSeries_Maintenance_MaintenancePolicy)
      - [x]
        [备件需求与库存联动](/1596_ML_Tasks_TimeSeries_Maintenance_SparePartsInventory)

## 22 金融与经济时序（行业）

  - 金融时序基础
      - [x] [收益率风格化事实](/1597_ML_Tasks_TimeSeries_Finance_StylizedFacts)
      - [x] [HAR-RV 已实现波动率](/1598_ML_Tasks_TimeSeries_Finance_HARRV)
      - [x] [高频数据与微观结构](/1599_ML_Tasks_TimeSeries_Finance_HighFrequency)
      - [x] [风险度量 VaR 与 ES](/1600_ML_Tasks_TimeSeries_Finance_VaRES)
  - 宏观经济预测
      - [ ] 混频数据 MIDAS 与 Nowcasting
  - 策略与回测
      - [x]
        [回测框架与过拟合陷阱](/1601_ML_Tasks_TimeSeries_Finance_BacktestOverfit)
      - [x] [因子模型与 Alpha](/1602_ML_Tasks_TimeSeries_Finance_FactorAlpha)
      - [x] [配对交易与协整](/1603_ML_Tasks_TimeSeries_Finance_PairsTrading)
      - [x] [组合优化
        Markowitz](/1604_ML_Tasks_TimeSeries_Finance_Markowitz)
      - [x]
        [深度金融预测的局限](/1605_ML_Tasks_TimeSeries_Finance_DeepFinanceLimits)

## 23 能源与需求预测专题（行业）

  - 能源负荷与新能源
      - [ ] 负荷预测的分类与特征 短期 中期 长期
      - [ ] 光伏风电功率预测与数值天气预报协变量
      - [ ] 概率负荷预测与分位数
      - [ ] 极端天气与节假日对负荷的影响
  - 需求与零售
      - [ ] 价格弹性与促销提升建模
      - [ ] 替代效应与蚕食
      - [ ] 库存优化 服务水平与报童模型
      - [ ] 需求感知 Demand Sensing

## 24 工程与部署（工程）

  - 库与框架
      - [x] [statsmodels 与
        pmdarima](/1319_ML_Tasks_TimeSeries_Tools_statsmodels)
      - [x] [statsforecast 与
        NeuralForecast](/1320_ML_Tasks_TimeSeries_Tools_Nixtla)
      - [x] [statsforecast
        详解](/1341_ML_Tasks_TimeSeries_Tools_statsforecast)
      - [x] [mlforecast 详解](/1342_ML_Tasks_TimeSeries_Tools_mlforecast)
      - [x] [neuralforecast
        详解](/1343_ML_Tasks_TimeSeries_Tools_neuralforecast)
      - [x] [sktime 与
        Darts](/1321_ML_Tasks_TimeSeries_Tools_sktimeDarts)
      - [x] [GluonTS 与 PyTorch
        Forecasting](/1322_ML_Tasks_TimeSeries_Tools_GluonTSPTF)
      - [x] [Time-Series-Library
        复现](/1323_ML_Tasks_TimeSeries_Tools_TimeSeriesLibrary)
      - [x] [tsai 与
        tslearn](/1324_ML_Tasks_TimeSeries_Tools_tsaitslearn)
  - 实验与版本管理
      - [x] [MLflow 实验追踪](/1606_ML_Tasks_TimeSeries_Engineering_MLflow)
      - [x]
        [模型注册与版本](/1607_ML_Tasks_TimeSeries_Engineering_ModelRegistry)
      - [x] [数据与模型 CI CD](/1608_ML_Tasks_TimeSeries_Engineering_CICD)
      - [x] [影子部署与 A/B](/1609_ML_Tasks_TimeSeries_Engineering_ShadowAB)
      - [x] [预测服务 API
        设计](/1610_ML_Tasks_TimeSeries_Engineering_ServingAPI)
  - 推理与优化
      - [x] [PyTorch 模型导出](/0600_Tools_Pytorch_Export)
      - [x] [量化总览](/0312_MO_Quantization)
      - [x] [训练后量化 PTQ](/0702_MO_Quantization_PTQ)
      - [x] [OpenVINO
        部署时序模型](/1325_ML_Tasks_TimeSeries_Engineering_OpenVINO)
      - [x] [ONNX Runtime 与
        TensorRT](/1611_ML_Tasks_TimeSeries_Engineering_ONNXTensorRT)
      - [x] [TinyML 与 MCU
        部署](/1612_ML_Tasks_TimeSeries_Engineering_TinyML)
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
  - 分布式与成本
      - [x] [Spark 与 Ray
        分布式预测](/1613_ML_Tasks_TimeSeries_Engineering_SparkRay)
      - [x] [流处理 Flink 与
        Kafka](/1614_ML_Tasks_TimeSeries_Engineering_FlinkKafka)
      - [x] [成本与能耗核算](/1615_ML_Tasks_TimeSeries_Engineering_CostEnergy)
  - 安全与隐私
      - [x] [联邦学习与时序](/1616_ML_Tasks_TimeSeries_Engineering_Federated)
      - [x]
        [差分隐私与时序](/1617_ML_Tasks_TimeSeries_Engineering_DPTimeSeries)
      - [x]
        [对抗攻击与鲁棒预测](/1618_ML_Tasks_TimeSeries_Engineering_Adversarial)
      - [x] [数据合规与审计](/1619_ML_Tasks_TimeSeries_Engineering_Compliance)

## 25 竞赛与案例（工程）

  - 竞赛方案复盘
      - [x] [M4 M5 竞赛复盘](/1317_ML_Tasks_TimeSeries_Eval_MCompetitions)
      - [x] [M5 冠军方案 LightGBM
        复盘](/1620_ML_Tasks_TimeSeries_Competition_M5LightGBM)
      - [x] [Web Traffic 预测 WaveNet
        方案](/1621_ML_Tasks_TimeSeries_Competition_WebTraffic)
      - [x] [Rossmann 与 Favorita
        零售](/1622_ML_Tasks_TimeSeries_Competition_RossmannFavorita)
      - [x] [GEFCom 能源预测](/1623_ML_Tasks_TimeSeries_Competition_GEFCom)
      - [x] [电价预测 EPF](/1624_ML_Tasks_TimeSeries_Competition_EPF)
  - 案例与复盘方法
      - [x] [PhysioNet
        挑战案例](/1625_ML_Tasks_TimeSeries_Competition_PhysioNetCases)
      - [x] [AIOps
        竞赛案例](/1626_ML_Tasks_TimeSeries_Competition_AIOpsCases)
      - [x] [案例复盘模板](/1627_ML_Tasks_TimeSeries_Competition_CaseTemplate)

## 26 研究方法与前沿跟进（专家）

  - 基准与评测
      - [ ] 时序基准库 TFB BasicTS TSLib
      - [ ] 基准饱和与评测局限
  - 研究实践
      - [ ] 开放问题与研究选题 通用时序模型 因果 长上下文
      - [ ] 如何跟进前沿 论文 代码 与社区

## 27 相关 RoadMap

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
