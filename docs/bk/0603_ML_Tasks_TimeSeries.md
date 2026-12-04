-----

| Title     | ML Tasks TimeSeries                                   |
| --------- | ----------------------------------------------------- |
| Created @ | `2026-11-10T09:17:17Z`                                |
| Updated @ | `2026-12-04T02:55:27Z`                                |
| Labels    | \`\`                                                  |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/603) |

-----

# 时间序列模型

**文档导航**：本文是总览，各类方法的细化专文如下（格式一致：原理与公式、发展脉络、方法详解、对比、趋势、实践建议、来源核对）。

| 专文                                                | 内容                                                   |
| ------------------------------------------------- | ---------------------------------------------------- |
| [classical](0604_ML_Tasks_TimeSeries_Classical)   | 经典统计模型：ARIMA、ETS、状态空间、VAR、GARCH、层级、共形预测              |
| [ml](0605_ML_Tasks_TimeSeries_ML)                 | 机器学习：GBDT 全局模型、ROCKET 系分类、特征式方法、异常检测基线               |
| [deep](0606_ML_Tasks_TimeSeries_Deep)             | 深度学习：RNN、CNN、MLP/线性、Transformer、SSM、表示学习、异常检测        |
| [generative](0607_ML_Tasks_TimeSeries_Generative) | 生成式：参数化分布、VAE、GAN、流、扩散、流匹配、合成数据                      |
| [foundation](0608_ML_Tasks_TimeSeries_Foundation) | 基础模型：TimesFM、Chronos、Moirai、Timer、TTM、Sundial、LLM 路线 |
| [anomaly](0609_ML_Tasks_TimeSeries_Anomaly)       | 异常检测：控制图、距离/密度、深度重构与预测、关联/对比、LLM 零样本、评估与基准           |
| [metrics](0610_ML_Tasks_TimeSeries_Metrics)       | 评估指标与评估协议                                            |
| [timeline](0611_ML_Tasks_TimeSeries_Timeline)     | 发展时间线（timelinemd 格式）                                 |

表中：「专文」是各专题文章的链接，「内容」概括其覆盖范围；本文为总览，需要公式推导与详细对比时跳转到对应专文。

-----

## 专题文章导航

完整学习路线见 [TimeSeries
RoadMap](1194_ML_Tasks_TimeSeries_RoadMap.md)。各部分的详细文章：

**入门与场景**

  - [时间序列任务对照](1195_ML_Tasks_TimeSeries_Intro_TaskMap.md)
  - [点预测与概率预测](1196_ML_Tasks_TimeSeries_Intro_ProbForecast.md)
  - [短期 中期 长期预测](1197_ML_Tasks_TimeSeries_Intro_Horizon.md)
  - [单变量 多变量 与协变量](1198_ML_Tasks_TimeSeries_Intro_Variates.md)
  - [零售与供应链需求预测](1199_ML_Tasks_TimeSeries_Scenario_Retail.md)
  - [能源负荷与新能源出力预测](1200_ML_Tasks_TimeSeries_Scenario_Energy.md)
  - [金融波动率与风险](1201_ML_Tasks_TimeSeries_Scenario_Finance.md)
  - [工业设备预测性维护](1202_ML_Tasks_TimeSeries_Scenario_Maintenance.md)
  - [云运维与容量规划](1203_ML_Tasks_TimeSeries_Scenario_AIOps.md)
  - [医疗信号 ECG EEG 分类](1204_ML_Tasks_TimeSeries_Scenario_Medical.md)
  - [模型选型决策树](1205_ML_Tasks_TimeSeries_Intro_ModelSelection.md)
  - [入门项目 电力负荷预测](1206_ML_Tasks_TimeSeries_Project_Energy.md)
  - [进阶项目 多变量长期预测基准复现](1207_ML_Tasks_TimeSeries_Project_LTSF.md)
  - [工业项目 设备异常检测](1208_ML_Tasks_TimeSeries_Project_Anomaly.md)
  - [论文复现与消融实验方法](1209_ML_Tasks_TimeSeries_Intro_Reproduction.md)

**数学基础**

  - [白噪声与随机游走](1210_ML_Tasks_TimeSeries_Math_WhiteNoiseRandomWalk.md)
  - [自协方差与自相关函数](1211_ML_Tasks_TimeSeries_Math_ACF.md)
  - [平稳性 弱平稳与严平稳](1212_ML_Tasks_TimeSeries_Math_Stationarity.md)
  - [长记忆与分数差分](1213_ML_Tasks_TimeSeries_Math_LongMemory.md)
  - [单位根检验 ADF 与 KPSS](1214_ML_Tasks_TimeSeries_Math_UnitRoot.md)
  - [Ljung-Box
    白噪声检验与序列相关检验](1215_ML_Tasks_TimeSeries_Math_ResidualTests.md)
  - [功率谱与周期图](1216_ML_Tasks_TimeSeries_Math_Spectrum.md)
  - [自适应滤波与平滑](1217_ML_Tasks_TimeSeries_Math_AdaptiveFilter.md)
  - [动态模态分解 DMD 与 Koopman
    视角](1218_ML_Tasks_TimeSeries_Math_DMDKoopman.md)
  - [遍历性与单条序列估计](1332_ML_Tasks_TimeSeries_Math_Ergodicity.md)
  - [序列相关与异方差检验](1333_ML_Tasks_TimeSeries_Math_SerialCorrelationTests.md)

**数据与预处理**

  - [UCR 与 UEA 分类档案](1219_ML_Tasks_TimeSeries_Data_UCRUEA.md)
  - [M3 M4 M5 预测竞赛数据](1220_ML_Tasks_TimeSeries_Data_MCompetitions.md)
  - [ETT Electricity Weather Traffic
    长期预测基准](1221_ML_Tasks_TimeSeries_Data_LTSFBenchmarks.md)
  - [异常检测基准 SMD MSL SWaT
    UCR-Anomaly](1222_ML_Tasks_TimeSeries_Data_AnomalyBenchmarks.md)
  - [重采样 对齐与时区处理](1223_ML_Tasks_TimeSeries_Data_Resampling.md)
  - [缺失值与不规则采样](1224_ML_Tasks_TimeSeries_Data_Missing.md)
  - [异常值与突变点处理](1225_ML_Tasks_TimeSeries_Data_Outliers.md)
  - [节假日与日历特征](1226_ML_Tasks_TimeSeries_Data_Calendar.md)
  - [数据泄漏与前视偏差](1227_ML_Tasks_TimeSeries_Data_Leakage.md)
  - [差分与对数变换 Box-Cox](1228_ML_Tasks_TimeSeries_Data_Transform.md)
  - [RevIN 可逆实例归一化](1229_ML_Tasks_TimeSeries_Data_RevIN.md)
  - [季节 趋势分解 STL](1230_ML_Tasks_TimeSeries_Data_STL.md)
  - [滑窗与样本构造](1231_ML_Tasks_TimeSeries_Data_Windowing.md)
  - [分层 分组序列的组织方式](1232_ML_Tasks_TimeSeries_Data_Hierarchy.md)
  - [X-13 与 MSTL 分解](1334_ML_Tasks_TimeSeries_Data_X13MSTL.md)

**工具与工程**

  - [statsmodels 与
    pmdarima](1319_ML_Tasks_TimeSeries_Tools_statsmodels.md)
  - [statsforecast 与
    NeuralForecast](1320_ML_Tasks_TimeSeries_Tools_Nixtla.md)
  - [sktime 与 Darts](1321_ML_Tasks_TimeSeries_Tools_sktimeDarts.md)
  - [GluonTS 与 PyTorch
    Forecasting](1322_ML_Tasks_TimeSeries_Tools_GluonTSPTF.md)
  - [Time-Series-Library
    复现](1323_ML_Tasks_TimeSeries_Tools_TimeSeriesLibrary.md)
  - [tsai 与 tslearn](1324_ML_Tasks_TimeSeries_Tools_tsaitslearn.md)
  - [OpenVINO 部署时序模型](1325_ML_Tasks_TimeSeries_Engineering_OpenVINO.md)
  - [批量预测与在线更新](1326_ML_Tasks_TimeSeries_Engineering_BatchOnline.md)
  - [边缘端与流式推理](1327_ML_Tasks_TimeSeries_Engineering_EdgeStreaming.md)
  - [特征管道与特征存储](1328_ML_Tasks_TimeSeries_Engineering_FeatureStore.md)
  - [概念漂移与再训练策略](1329_ML_Tasks_TimeSeries_Engineering_Drift.md)
  - [预测监控与回溯评估](1330_ML_Tasks_TimeSeries_Engineering_Monitoring.md)
  - [预测结果与业务决策的衔接](1331_ML_Tasks_TimeSeries_Engineering_Decision.md)

## 0\. 问题与分类

### 0.1 时间序列任务

| 任务              | 输入 → 输出        | 备注                    |
| --------------- | -------------- | --------------------- |
| 预测（forecasting） | 历史窗口 → 未来 H 步  | 本文主线；分点预测和概率预测        |
| 异常检测            | 序列 → 每点/每窗异常分数 | 多为无监督或半监督，标签稀缺且常有标注偏差 |
| 分类              | 整条序列 → 类别      | UCR/UEA 档案是标准基准       |
| 填补（imputation）  | 带缺失序列 → 补全序列   | 常与概率生成模型结合（CSDI）      |
| 表示学习            | 序列 → 向量        | 为下游任务提供特征（TS2Vec）     |

表中：「任务」是五类时序任务，「输入 → 输出」给出各任务的数据形态（H 为预测步数，即
horizon），「备注」说明典型特点与代表方法。本文主线是第一行的预测任务。

各任务的典型行业应用如下。这些是场景类别的归纳 \[经验\]，不是具体案例或效果数字。

**预测**

| 行业        | 预测对象              | 常见做法与关注点                                                               |
| --------- | ----------------- | ---------------------------------------------------------------------- |
| 零售 / 电商   | SKU×门店的日/周销量、促销影响 | 序列条数极多，适合全局模型（LightGBM、TFT、N-HiTS）；价格、促销、节假日是已知未来协变量；常需分层一致性（门店→区域→总量） |
| 能源 / 电力   | 负荷、风电光伏出力、电价      | 短期（小时–日）负荷预测对调度最关键；新能源出力强依赖气象协变量；常需概率预测（分位数）支撑备用容量决策                   |
| 供应链 / 物流  | 需求、库存、运量、到货时间     | 间歇性需求（大量零值）要用专门方法；决策目标是服务水平，应评估分位数而非 MSE                               |
| 金融        | 波动率、现金流、交易量       | 信噪比低，点预测难；GARCH 类波动率模型与风险度量（VaR）结合；注意回测中的前视泄漏                          |
| 交通 / 出行   | 路网流量、网约车需求、客流     | 空间-时间依赖强，常用图结构模型（本文未展开）；节假日和天气影响大                                      |
| 云 / IT 运维 | 容量、QPS、资源用量       | 用于弹性伸缩和容量规划；多周期（日/周）季节明显，统计模型与 Prophet 类方法常够用                          |
| 医疗 / 公共卫生 | 门诊量、床位占用、传染病发病    | 样本量小、分布漂移大；需要不确定性区间，可解释性要求高                                            |
| 气象 / 水文   | 温度、降水、径流          | 物理模型（数值预报）为主，数据驱动模型用于后处理或补充                                            |

表中：「行业」是应用领域，「预测对象」是典型的预测目标，「常见做法与关注点」概括模型选择与业务约束（如协变量、分层一致性、分位数评估）。各行是场景类别归纳，不是具体案例。

**异常检测**

| 行业               | 检测对象                     | 备注                         |
| ---------------- | ------------------------ | -------------------------- |
| 制造 / 流程工业        | 设备传感器（振动、温度、电流）的异常，预测性维护 | 故障样本极少，多为无监督；需要容忍工况切换导致的漂移 |
| 云 / IT 运维（AIOps） | 服务指标（延迟、错误率）、日志计数        | 告警疲劳是主要痛点，误报率比召回率更影响落地     |
| 金融风控             | 交易流水中的欺诈、异常资金流           | 常与图和规则系统结合；标签延迟            |
| 网络安全             | 流量、登录行为的异常               | 对抗性强，攻击者会适应检测器             |
| 医疗监护             | ICU 生命体征、可穿戴设备心率         | 需要低延迟和个体化基线                |

表中：「行业」是应用领域，「检测对象」是被监控的信号，「备注」是落地时的主要难点（标签稀缺、告警疲劳、对抗性等）。

**分类**

| 行业           | 任务                               |
| ------------ | -------------------------------- |
| 医疗           | 心电（ECG）、脑电（EEG）的心律失常/癫痫发作分类；睡眠分期 |
| 可穿戴 / 消费电子   | 加速度计信号的人体活动识别（走、跑、跌倒）            |
| 制造           | 振动波形的故障类型诊断（轴承、齿轮箱），工况识别         |
| 语音 / 声学 / 遥感 | 声音事件分类；卫星时间序列的作物类型或土地利用分类        |

表中：「行业」是应用领域，「任务」是该领域典型的整条序列分类问题，输入是一段信号、输出是类别标签。

**填补**

| 行业      | 缺失来源                              |
| ------- | --------------------------------- |
| 医疗      | 电子病历中检验指标测量稀疏、不规则（常是"未测"而非"随机丢失"） |
| 环境 / 气象 | 站点传感器故障、通信中断导致的空气质量、气温缺失          |
| 工业      | 传感器掉线、PLC 通信丢包                    |
| 交通      | 路段检测器缺数据                          |

表中：「行业」是应用领域，「缺失来源」说明数据为何缺失；不同来源对应不同的缺失机制，决定应选哪种填补方法（见下段）。

填补要先分清缺失机制：随机丢失可用插值或 CSDI 一类生成式模型；信息性缺失（"没测"本身含义）直接填补会引入偏差，应把缺失掩码作为特征
\[经验\]。

**表示学习**

| 行业        | 用途                      |
| --------- | ----------------------- |
| 医疗 / 可穿戴  | 标注昂贵时，用自监督表示配合少量标签做下游分类 |
| 制造        | 设备运行状态的聚类与相似工况检索，跨设备迁移  |
| 零售 / 用户行为 | 序列嵌入用于客户分群、相似商品检索       |

表中：「行业」是应用领域，「用途」是表示学习在该领域的典型用法，共同点是"标签少、需要通用特征"。

### 0.2 几组关键区分

下面用一个贯穿的小场景来解释：一家连锁便利店，有 500 家门店、每家 2000 个 SKU，每天记录销量，要为补货做预测。

#### 单变量 vs 多变量

  - **单变量**：每个时间点只有一个数。例如"A 店可乐的日销量"，只用它自己的历史预测未来。
  - **多变量**：每个时间点是一个向量，多个变量同时记录。例如 A 店同一天的"可乐销量、气温、客流量、促销标记"。
  - **要问的问题**：预测可乐时，要不要利用雪碧的销量？气温高时两者通常一起涨，这是**变量间依赖**，用上可能更准；但变量一多（2000
    个 SKU），两两建模成本高，还容易过拟合。
  - **反直觉的事实**：把多变量拆成一条条单变量、共享同一套参数分别预测（通道独立，如
    PatchTST），在不少基准上并不输给显式建模变量关系的模型。因此"是不是多变量数据"不等于"必须用多变量模型"，详见
    §4.6。

#### 局部模型 vs 全局模型

  - **局部模型**：一条序列一个模型。给"A 店可乐"拟合一个 ETS，再给"A 店雪碧"拟合另一个，共 100
    万个模型，每个只用自己那条历史。
  - **全局模型**：所有序列共用一个模型，用"门店、品类、价格、星期几"等特征区分个体。LightGBM、DeepAR、N-BEATS、基础模型都是这种。
  - **差别在哪**：新品上架只有两周历史，局部模型没法拟合，全局模型却能借用"同类饮料新品通常怎么爬坡"的经验（冷启动）。反过来，如果每条序列各有独特规律、又很长（如
    5 年日数据），局部模型简单稳妥。序列多而每条短，全局模型通常更有利 \[经验\]。
  - **代价**：全局模型要把所有序列放在一起训练，对尺度差异大的序列（日销 5 件与 5000 件）需要做归一化。

#### 点预测 vs 概率预测

  - **点预测**：给一个数。"明天可乐卖 120 瓶"。
  - **概率预测**：给分布或分位数。"明天 P10=95、P50=120、P90=160"。
  - **为什么决策需要后者**：补货要在"缺货损失"与"积压损失"之间权衡。假如缺货一瓶亏 3 元、积压一瓶亏 1 元，最优备货量应取
    P75 附近（临界比 3/(3+1)），而不是 P50 的
    120。只有点预测，就无法算这个量。能源调度的备用容量、云资源的容量规划同理。
  - **怎么评估**：点预测看 MAE/MASE；概率预测看分位数损失、CRPS，以及**校准**，即标称 80% 的区间是否真有 80%
    的时候覆盖实际值（§5）。

#### 短期 vs 长期

  - **短期**：提前几步到几十步，如"未来 24 小时的用电负荷"。
  - **长期（LTSF）**：论文里常见 96、192、336、720 步，如"用过去 336 小时预测未来 720 小时（30 天）"。
  - **注意两点**：一是预测越远越不确定，长期预测的价值往往在趋势和季节形状，而不是逐点精度；二是 LTSF
    基准（ETT、Electricity、Traffic
    等）上的结果与真实业务有距离——业务里真正难的往往是促销、节假日、突发事件这类**未来事件**，仅靠历史外推的模型对此无能为力（§8.3、§10）。
  - **与"多步策略"的关系**：多步预测可以递归（预测一步、把结果喂回去再预测下一步，误差会累积）或直接（一次输出全部
    horizon，PatchTST、DLinear、N-BEATS 属此类）。

#### 协变量

协变量是"除了目标序列自身历史之外"的输入。仍以便利店为例：

| 类型      | 例子                   | 特点                         |
| ------- | -------------------- | -------------------------- |
| 静态协变量   | 门店所在城市、门店面积、SKU 所属品类 | 不随时间变；帮助模型区分个体，是全局模型的"身份证" |
| 已知未来协变量 | 未来的节假日、已排定的促销、计划降价   | 预测时就知道未来取值，信息量最大，务必用上      |
| 仅历史协变量  | 过去的客流、过去的气温、竞品历史价格   | 未来值未知；若要用，需先预测它，或只用历史部分    |

表中：「类型」是协变量的可得性类别，「例子」取自便利店场景，「特点」说明其对建模的意义。关键区别在于预测时"未来值是否已知"：静态与已知未来协变量可直接作为输入，仅历史协变量则不能直接用于未来时段。

  - **为什么是选型的硬指标**：同样是"双十一前一周预测销量"，不带"促销标记"的纯历史模型几乎必然低估；而
    ARIMA（基础形式）、N-BEATS（基础形式）、大多数零样本基础模型对已知未来协变量的支持有限或没有，TFT、LightGBM、DeepAR、TimeXer
    则明确支持。选模型前先列出自己有哪几类协变量，再看模型是否吃得下 \[经验\]。

### 0.3 模型谱系

这张图**按方法族**分类，不是按时间；括号里是首次公开的年份（arXiv 论文取首次提交年份
\[V\]，更早的经典方法为大致年份，待核实）。各层大体按出现先后排列，但新方法没有取代旧方法：统计模型和
GBDT 至今仍是默认基线。逐条的时间顺序见 [timeline](0611_ML_Tasks_TimeSeries_Timeline)，可用
timelinemd 渲染。

    统计模型  ARIMA(1970s) / ETS / Theta / GARCH / 状态空间(Kalman) / Prophet(2017-18)
       │
    机器学习  特征工程 + GBDT(2010s)；ROCKET(2019)（分类）
       │
    深度学习  RNN: DeepAR(2017), ES-RNN(约2018)
             CNN: TCN(2018), TimesNet(2022)
             MLP: N-BEATS(2019), N-HiTS(2022), DLinear(2022), TSMixer(2023), TimeMixer(2024)
             Transformer: TFT(2019), Informer(2020), Autoformer(2021), FEDformer(2022),
                          PatchTST(2022), iTransformer(2023), TimeXer(2024)
             SSM: S4(2021), Mamba(2023), 时序应用(2024)
       │
    生成式    TimeGrad(2021), CSDI(2021)（扩散）；归一化流等
       │
    基础模型  从头预训练: Lag-Llama(2023), TimesFM(2023), TimeGPT(2023), TTM(2024), Moirai(2024),
                        Timer(2024), MOMENT(2024), Chronos(2024), Time-MoE(2024), Sundial(2025)
             复用 LLM: One Fits All(2023), Time-LLM(2023)

图中：

  - 每一层（统计模型 → 机器学习 → 深度学习 → 生成式 → 基础模型）是一个方法族，竖线 `│`
    表示大体的出现先后，并非"后者取代前者"。
  - 括号内数字是首次公开年份；深度学习层按 RNN / CNN / MLP / Transformer / SSM 子类分行。
  - 基础模型层分为"从头预训练"和"复用 LLM"两类，是后文 §7 的两条路线。
  - 阅读重点：统计模型和 GBDT 至今仍是默认基线；越往下越新，但不等于越适合你的问题。

注意两处与时间顺序不一致：DLinear（2022）是对 Transformer 路线的反思，晚于 Informer 系列而早于
PatchTST；ES-RNN 是统计与深度的混合，放在深度学习一栏只是便于对照。

-----

## 1\. 经典统计模型

本节是概览；各方法的公式、直觉、优缺点与发展脉络见专文
[classical](0604_ML_Tasks_TimeSeries_Classical)。

这一层在工业界依然是**默认基线**，且在 M 系列预测比赛中长期表现稳健。以下为编者对标准教材内容的归纳，文献细节待核实。

| 模型                   | 核心思想                                                                                 | 适用                  | 局限                                 |
| -------------------- | ------------------------------------------------------------------------------------ | ------------------- | ---------------------------------- |
| **ARIMA / SARIMA**   | 差分使序列平稳后，用自回归（AR）和滑动平均（MA）项建模；SARIMA 加季节项。Box–Jenkins 方法论（1970 年专著，待核实）：识别 → 估计 → 诊断 | 单序列、线性、短期           | 手工定阶或 auto-ARIMA；多季节、非线性弱；每条序列单独拟合 |
| **指数平滑 / ETS**       | 水平、趋势、季节分量按指数衰减权重更新；Holt–Winters 是经典形式；状态空间化后可得预测区间                                  | 趋势 + 季节明显的业务数据      | 对突变和外生变量不敏感                        |
| **Theta**            | 把序列分解为不同曲率的"theta 线"外推后组合                                                            | 作为 M 系列比赛中的强基线（待核实） | 功能单一                               |
| **状态空间 / Kalman 滤波** | 隐状态按线性高斯动力学演化，观测为其带噪投影；结构时间序列模型（STS）由此而来                                             | 在线滤波、缺失值、传感器融合      | 非线性需 EKF/UKF/粒子滤波                  |
| **VAR / VECM**       | 多变量自回归，协整关系用误差修正                                                                     | 少量宏观/经济变量           | 参数随变量数平方增长                         |
| **GARCH 族**          | 对条件方差建模                                                                              | 金融波动率               | 只管二阶矩                              |
| **Prophet**          | 趋势 + 傅里叶季节 + 节假日的可加回归（Taylor & Letham，2017/2018，待核实）                                 | 业务指标、分析师可调参         | 非深度基线对比里常被更强方法超越 \[经验\]            |

表中：「模型」是方法名称，「核心思想」是建模方式，「适用」是它最擅长的场景，「局限」是主要短板。可据此快速判断：单序列且有季节用
ETS/ARIMA，多变量用 VAR，波动率用 GARCH，在线滤波用 Kalman，业务分析师调参用 Prophet。

工具：statsmodels、statsforecast（高性能 ETS/ARIMA/Theta
实现）、sktime、darts（待核实具体版本与接口）。

**为什么必须先跑它们**：Audibert 等人在异常检测上、TFB/DLinear 在预测上都表明，简单方法常能打平甚至胜过复杂深度模型（见
§7）。

-----

## 2\. 机器学习与全局模型

本节是概览；详解见专文 [ml](0605_ML_Tasks_TimeSeries_ML)。

### 2.1 梯度提升树 + 特征工程

把预测变成表格回归：滞后值、滚动统计、日历特征、协变量作为列，用 LightGBM / XGBoost 训练，多步预测用递归、直接（每个
horizon 一个模型）或多输出策略。M5 比赛前列方案多以 LightGBM 为主（待核实）。

  - 优点：快、对异构协变量和类别特征友好、可解释（特征重要性）、CPU 即可 \[经验\]。
  - 缺点：外推能力弱（树模型不能预测训练范围之外的趋势，需先去趋势/差分）；特征工程靠人。

### 2.2 ROCKET 系（分类）

ROCKET \[V: 1910.13051\]：大量随机卷积核提取特征，再接线性分类器；训练极快，在 UCR
档案上精度很强。MiniRocket 等后续版本进一步提速。适合作为时序**分类**的第一选择。

### 2.3 ES-RNN（M4 冠军）

Smyl 的 ES-RNN 把指数平滑的分层参数与 RNN 混合，获 M4 比赛冠军（IJF 2020，待核实）。它是"统计 +
深度混合"路线的早期里程碑，也是 N-BEATS 等纯深度方法证明自己的对照点。

-----

## 3\. 深度学习之前的铺垫：RNN 与 CNN

深度学习各架构的原理、公式与对比见专文 [deep](0606_ML_Tasks_TimeSeries_Deep)（§3 与 §4
的内容在该文中按架构重新组织）。

### 3.1 RNN / LSTM / GRU 与 DeepAR

RNN 逐步更新隐状态，LSTM/GRU 用门控缓解梯度消失。**DeepAR** \[V: 1704.04110\]
是该路线最有影响的工作：自回归 RNN
输出每步的分布参数（如高斯、负二项），在大量相关序列上训练**一个全局模型**，直接给出概率预测。

  - 优点：天然概率预测、支持协变量、冷启动序列可借用全局参数。
  - 缺点：顺序计算难并行；自回归推理的误差累积；长序列上依赖建模不及 Transformer/线性模型 \[经验\]。

### 3.2 TCN

Bai 等人的实证研究 \[V: 1803.01271\] 表明，因果膨胀卷积的通用 TCN 架构在多种序列建模任务上可与典型 RNN
相当或更好，且可并行、感受野可控。之后 CNN 路线在时序上的代表是 TimesNet（§5.3）。

-----

## 4\. 现代深度预测模型

详解见 [deep](0606_ML_Tasks_TimeSeries_Deep)（MLP/线性见其 §3.3，Transformer 见
§3.4，状态空间见 §3.5）。

### 4.1 纯 MLP 路线：N-BEATS / N-HiTS

  - **N-BEATS** \[V:
    1905.10437\]：全连接块堆叠，双重残差；每块输出"回看补偿"（backcast）和预测（forecast）；有可解释版本（趋势/季节基函数）。纯深度、无时间序列专用组件，却在
    M 系列数据上竞争力强。
  - **N-HiTS** \[V: 2201.12886\]：在 N-BEATS
    上加入多速率输入池化与层级插值，让不同块负责不同频率，降低长
    horizon 的计算量并改善精度。
  - 适用：单变量或弱协变量、需要强基线的场景；工程上易训练 \[经验\]。

### 4.2 Transformer 路线：从"高效注意力"到"patch"

**第一阶段（2020–2022）：为长序列降低注意力复杂度。**

  - **Informer** \[V: 2012.07436\]：ProbSparse
    自注意力、蒸馏操作、一次性生成式解码器，用于长序列预测（LSTF）。
  - **Autoformer** \[V:
    2106.13008\]：序列分解模块内置于网络，用自相关（Auto-Correlation）机制替代点对点注意力。
  - **FEDformer** \[V: 2201.12740\]：在频域做增强的分解 Transformer，利用傅里叶/小波变换。

**转折点：DLinear 质疑。** *Are Transformers Effective for Time Series
Forecasting?* \[V: 2205.13504\] 提出 DLinear / NLinear 这类极简的单层线性模型（分解 +
线性），在其选定的长期预测基准上优于当时的 Transformer
方法；作者推测自注意力的置换不变性会丢失时序顺序信息。这篇论文改变了领域的叙事：**后续论文几乎都必须与线性基线对比**。

**第二阶段（2022 年后）：重新设计 token。**

  - **PatchTST** \[V: 2211.14730\]：把序列切成 **patch** 作为
    token，并采用**通道独立**（每个变量作为单独序列、共享权重）。patch
    化缩短注意力序列长度、保留局部语义；通道独立降低过拟合。
  - **iTransformer** \[V: 2310.06625\]：**倒置**——把每个变量的整条序列嵌入为一个
    token，注意力在变量之间做，前馈网络沿时间做；不改 Transformer 结构，只改输入组织。
  - **TimeXer** \[V: 2402.19072\]：把外生变量与内生序列分别处理，用于带外生变量的预测。
  - **SOFTS** \[V: 2404.14197\]：用"序列核心"（series-core）融合替代变量间的两两注意力，降低复杂度。
  - **TFT** \[V: 1912.09363\]：Temporal Fusion Transformer，针对**多
    horizon、含静态/已知未来/观测协变量**的预测，带变量选择与注意力可解释性，是业务预测里最常被引用的
    Transformer 变体之一。

### 4.3 混合 MLP 路线：TSMixer / TimeMixer

  - **TSMixer** \[V: 2303.06053\]：全 MLP，交替做时间混合与特征（变量）混合，强调简单高效。
  - **TimeMixer** \[V: 2405.14616\]：可分解的多尺度混合，把季节和趋势分量在不同尺度上分别混合再汇总。

### 4.4 通用骨干：TimesNet

**TimesNet** \[V: 2210.02186\]：用傅里叶变换找主周期，把一维序列按周期折叠成二维张量，用 2D
卷积同时捕捉周期内与周期间变化。目标是预测、填补、分类、异常检测的**统一骨干**。

### 4.5 状态空间模型（SSM）与 Mamba

  - **S4** \[V: 2111.00396\]：结构化状态空间层，对长序列建模高效。
  - **Mamba** \[V: 2312.00752\]：让 SSM
    参数依赖输入（选择性），配合硬件感知的扫描算法，实现线性时间序列建模。
  - 时序应用：S-Mamba 等 \[V: 2403.11144 *Is Mamba Effective for Time Series
    Forecasting?*\]。该方向的结论目前**并不统一**：在部分基准上有竞争力，但相对强 MLP/Transformer
    基线的稳定优势仍需更多独立验证 \[经验\]。

### 4.6 多变量建模：通道独立 vs 通道混合

这是近年最核心的设计争议：

| 策略          | 代表                                 | 直觉                     | 风险            |
| ----------- | ---------------------------------- | ---------------------- | ------------- |
| 通道独立（CI）    | PatchTST、DLinear                   | 每个变量共享同一套参数各自预测，参数少、鲁棒 | 完全忽略变量间关系     |
| 通道混合/依赖（CD） | iTransformer、TSMixer、Crossformer 等 | 显式建模变量交互               | 变量多时容易过拟合、成本高 |

表中：「策略」是多变量处理方式（CI = Channel Independence，通道独立；CD = Channel
Dependence，通道依赖），「代表」是采用该策略的典型模型，「直觉」解释设计动机，「风险」是代价。结论：两者没有绝对优劣，变量间依赖弱、变量多时
CI 更稳，有明确耦合时可尝试 CD。

\[经验\] 常见情形：变量数多、每条序列相对独立时 CI 更稳；变量间有明确物理耦合（如多个传感器测同一设备）时值得试
CD。无论哪种，**用自己的验证集决定**，不要照搬论文结论。

### 4.7 一个实用训练细节：可逆归一化

非平稳序列的分布漂移问题常通过\*\*可逆实例归一化（RevIN，ICLR
2022，待核实）\*\*缓解：输入按每个样本做标准化，输出再反归一化。PatchTST
等众多近期模型都采用类似做法 \[经验\]。

-----

## 5\. 概率预测与生成式模型

生成式模型（VAE、GAN、流、扩散、流匹配）的详解见专文
[generative](0607_ML_Tasks_TimeSeries_Generative)；区间与共形预测见 [classical
§3.15](0604_ML_Tasks_TimeSeries_Classical)。

点预测不足以支撑决策时，需要预测分布：

| 方法族     | 代表                                                        | 说明                                                      |
| ------- | --------------------------------------------------------- | ------------------------------------------------------- |
| 参数化分布输出 | DeepAR \[V\]                                              | 输出分布参数，最大化似然                                            |
| 分位数回归   | TFT \[V\]、N-BEATS 变体                                      | 直接预测若干分位数，用分位数损失                                        |
| 扩散模型    | **TimeGrad** \[V: 2101.12072\]、**CSDI** \[V: 2107.03502\] | TimeGrad 为自回归去噪扩散做多变量概率预测；CSDI 为条件分数扩散，用于概率**填补**（也可预测） |
| 共形预测    | 通用后处理                                                     | 给任意点预测器包上覆盖率保证的区间（待核实具体方法选型）                            |

表中：「方法族」是概率预测的实现思路，「代表」是典型模型，「说明」给出输出形式与训练目标。前两行直接学习分布参数或分位数，推理快；扩散模型表达力强但推理需多步去噪，成本更高；共形预测不改模型，只在预测器之外补一层覆盖率保证。

\[经验\] 评估概率预测要看**校准**（区间覆盖率是否名副其实）与**锐度**（区间多窄），常用指标是 CRPS / 加权分位数损失；只看
MSE 会把概率模型的价值埋没。指标定义与例子见 [metrics
§2](0610_ML_Tasks_TimeSeries_Metrics)。扩散模型推理成本高，需要权衡。

-----

## 6\. 表示学习与异常检测

表示学习见 [deep §3.6](0606_ML_Tasks_TimeSeries_Deep)，异常检测的完整专文见
[anomaly](0609_ML_Tasks_TimeSeries_Anomaly)，另见 [deep
§3.7](0606_ML_Tasks_TimeSeries_Deep) 与 [ml
§3.6](0605_ML_Tasks_TimeSeries_ML)。

### 6.1 表示学习

**TS2Vec** \[V:
2106.10466\]：在多个层级上做对比学习，得到任意子序列粒度的通用表示，用于分类、预测、异常检测。自监督预训练的价值在**标签少**的场景。

### 6.2 异常检测

  - **重构类**：自编码器、LSTM-AE，以重构误差为分数。
  - **预测类**：预测下一步，偏差作为异常分数。
  - **关联/注意力类**：**Anomaly Transformer** \[V: 2110.02642\]
    提出"关联差异"（association
    discrepancy）：异常点难以和整条序列建立强关联，而更多关注邻近点；**TranAD**
    \[V: 2201.07284\] 用深度 Transformer 加对抗训练与自条件机制处理多变量异常。
  - **评测陷阱**：point-adjust 等宽松评估协议会虚高指标；部分基准标签质量有问题。结论上，简单方法往往不输深度模型（如
    Audibert et al., *Pattern Recognition* 2022 对 16
    种方法的比较，arXiv:2204.01637，本次未核对，待核实；TSB-AD
    基准也有类似结论，待核实）。

-----

## 7\. 时序基础模型

各模型的设计、预训练数据、评估陷阱与选型见专文
[foundation](0608_ML_Tasks_TimeSeries_Foundation)。

目标：**预训练一次，零样本或少样本用于新数据集**，类似 NLP 的 LLM 范式。

### 7.1 从头预训练的时序基础模型

| 模型                        | arXiv             | 要点                                                                                                                     |
| ------------------------- | ----------------- | ---------------------------------------------------------------------------------------------------------------------- |
| **TimesFM**（Google）       | \[V: 2310.10688\] | 仅解码器（decoder-only）Transformer，以 patch 为输入，大规模真实 + 合成数据预训练，零样本预测                                                        |
| **Chronos**（Amazon）       | \[V: 2403.07815\] | 把数值**缩放并量化为离散 token**，直接用语言模型架构（T5 系）训练，输出概率样本                                                                         |
| **Moirai**（Salesforce）    | \[V: 2402.02592\] | "Unified Training of Universal Time Series Forecasting Transformers"：多 patch 尺寸、any-variate 注意力、混合分布输出，依托 LOTSA 大规模数据集 |
| **Lag-Llama**             | \[V: 2310.08278\] | 以滞后特征为 token 的 decoder-only 概率预测基础模型                                                                                   |
| **Timer**                 | \[V: 2402.02368\] | 生成式预训练 Transformer，提出把多种任务统一为序列生成                                                                                      |
| **Time-MoE**              | \[V: 2409.16040\] | 混合专家（MoE）架构扩展到十亿参数规模                                                                                                   |
| **Sundial**               | \[V: 2502.00816\] | 一族时序基础模型（2025），摘要主打生成式、可输出多种预测样本                                                                                       |
| **Tiny Time Mixers（TTM）** | \[V: 2401.03955\] | 小型（MLP-Mixer 系）预训练模型，强调**轻量**零/少样本，适合 CPU/边缘                                                                           |
| **MOMENT**                | \[V: 2402.03885\] | 开源的"通用"基础模型家族，覆盖预测、分类、异常检测、填补                                                                                          |
| **TimeGPT-1**（Nixtla）     | \[V: 2310.03589\] | 商业 API 形式的预测基础模型                                                                                                       |

表中：「模型」是名称及其所属机构，「arXiv」是核对过的论文编号，「要点」概括该模型的核心设计（如 decoder-only、量化
token、MoE 等）。比较时可抓三个维度：输入如何表示（patch / token /
滞后特征）、输出是点预测还是概率样本、模型规模（轻量或大型）。

注：以上一栏仅概括各文标题所示方向和编者了解的主要设计；具体参数量、训练数据规模、基准上的分数请读原文，**本文不转引**。模型版本迭代很快（2025–2026
年多个模型已有更新版本），实际使用前请核对最新发布 \[待核实\]。

### 7.2 复用 LLM 的路线

  - **One Fits All / GPT4TS** \[V: 2302.11939\]：冻结大部分预训练 GPT-2
    参数，仅微调少量层，用于多类时序任务。
  - **Time-LLM** \[V: 2310.01728\]：把时序"重编程"（reprogram）为文本原型，用提示引导冻结的
    LLM。
  - **质疑**：*Are Language Models Actually Useful for Time Series
    Forecasting?* \[V: 2406.16964\] 通过消融实验质疑 LLM 在这类方法中的实际贡献——去掉 LLM
    常常不降甚至提升效果，且计算成本小得多。结论：**"借 LLM 做时序"的收益需要谨慎看待**；真正有说服力的是
    §7.1 里用时序数据**专门预训练**的模型 \[经验，基于该文结论的归纳\]。

### 7.3 基础模型何时值得用

\[经验\]

  - 适合：序列短或历史不足（冷启动）、没有精力为每个场景训练模型、需要快速基线。零样本结果是**强的免训练基线**，应与
    ETS/ARIMA/LightGBM 一起作为起点。
  - 不适合或需谨慎：强业务特定的协变量依赖、领域极特殊的信号（如高频振动波形）、对延迟/资源敏感（大模型）、预训练数据可能与测试集有**泄漏**（评估时务必看模型方的泄漏声明与
    GIFT-Eval 的处理方式）。
  - 微调通常能进一步提升，但要对比"微调后的基础模型 vs 直接训练的小模型 + 同等调参预算"。

-----

## 8\. 评测与基准

### 8.1 常用数据集

| 数据集                                      | 任务   | 说明                                        |
| ---------------------------------------- | ---- | ----------------------------------------- |
| ETT（h1/h2/m1/m2）                         | 长期预测 | 变压器油温，Informer 引入；体量小，可被过拟合               |
| Electricity、Traffic、Weather、Exchange、ILI | 长期预测 | LTSF 论文的标准套件                              |
| M3 / M4 / M5                             | 预测比赛 | 单变量业务数据（M5 为零售层级销量）；覆盖面比 LTSF 套件更宽（待核实细节） |
| UCR / UEA 档案                             | 分类   | ROCKET 系的主要战场                             |
| SMD / SMAP / MSL / SWaT / WADI           | 异常检测 | 评估协议问题多                                   |

表中：「数据集」是常用数据集名称（ETT 的 h/m
表示小时/分钟粒度，数字为不同变压器），「任务」是该数据集主要用于的任务，「说明」给出来源与使用注意事项。读表时要注意：LTSF
套件体量小、领域窄，结论不宜直接外推到业务。

### 8.2 综合基准

  - **TFB** \[V:
    2403.20150\]：覆盖多领域的预测基准，强调**公平比较**，并指出已有基准对传统方法存在"刻板偏见"。
  - **GIFT-Eval** \[V: 2410.10393\]：面向**通用/基础模型**的预测评测基准，覆盖多个领域、频率、预测长度。

### 8.3 评估中的常见陷阱 \[经验\]

指标的定义、公式与例子单独成文：[metrics](0610_ML_Tasks_TimeSeries_Metrics)。下面只列陷阱清单。

1.  **只报 MSE/MAE**：对尺度敏感，跨序列比较请用 MASE、sMAPE（有已知缺陷）、或 CRPS（概率）。
2.  **回看窗口不统一**：有的论文给自己调长回看窗口，却给基线用默认值；对比时应对每个方法都搜索回看长度。
3.  **"drop-last"类实现细节**：测试集最后不足一个 batch 的样本被丢弃，会导致指标不可比（TFB
    讨论了类似的评测不一致，具体表述请读原文）。
4.  **数据泄漏**：标准化用了全量统计量、训练/测试窗口重叠、基础模型的预训练集包含测试集。
5.  **单次种子**：深度模型方差不小，至少多种子并报均值与标准差。
6.  **滚动起点评估**：真实业务应使用 rolling-origin 交叉验证，而不是单一切分。
7.  **基准饱和**：ETT 等小数据集上，新模型的差距常落在噪声范围内，不足以支撑"SOTA"结论。

-----

## 9\. 选型建议 \[经验\]

| 场景              | 建议起点                                         | 理由                             |
| --------------- | -------------------------------------------- | ------------------------------ |
| 序列条数少、单变量、有明显季节 | ETS / ARIMA / Theta（statsforecast）           | 便宜、稳、可解释，常不被深度模型显著超越           |
| 大量相关序列（零售、能源节点） | LightGBM 全局模型 + 特征工程；或 N-HiTS / DeepAR / TFT | 全局模型借用跨序列信息；需要协变量时 GBDT/TFT 均可 |
| 需要概率预测/区间       | DeepAR、TFT（分位数）、Chronos 或 Moirai；统计模型自带区间    | 评估 CRPS 与校准                    |
| 长期预测、变量多        | DLinear、PatchTST、iTransformer、TimeMixer      | 先线性，再看复杂模型是否有增益                |
| 冷启动、历史短         | 时序基础模型零样本（TimesFM / Chronos / Moirai / TTM）  | 免训练基线                          |
| CPU/边缘部署        | DLinear、N-HiTS、TTM、统计模型                      | 小、快                            |
| 分类              | ROCKET 系 → 再考虑深度（TimesNet 等）                 | 基线强且极快                         |
| 异常检测            | 统计 + Isolation Forest + 重构/预测类，再上深度；评估协议要严格  | 深度模型优势不稳                       |
| 缺失值填补           | 线性插值/Kalman → CSDI 一类生成式                     | 先看缺失机制与比例                      |

表中：「场景」是你手头问题的特征，「建议起点」是首先应尝试的方法，「理由」说明为何从它开始。结论是：没有放之四海皆准的最优模型，每行给出的都是"便宜且强的基线"，应据此先建立基线，再决定是否上更复杂的模型。

**通用流程** \[经验\]：

1.  先做**朴素基线**（季节朴素、均值）和**统计基线**（ETS/ARIMA）；
2.  加 **LightGBM** 全局模型；
3.  加一个**线性/MLP 深度模型**（DLinear、N-HiTS）；
4.  试一个**基础模型零样本**；
5.  只有当上述在 rolling-origin 评估下仍有明显差距时，才投入更复杂的 Transformer / 混合模型；
6.  每一步用统一的数据切分、窗口、多个种子与合适指标比较。

-----

## 10\. 趋势与开放问题

  - **基础模型的真实增益**：零样本是否持续优于调好的局部/全局模型，在不同领域差异大；评估泄漏与基准代表性是核心问题（GIFT-Eval
    等在推进）。
  - **LLM 的作用**：从"拿 LLM 当骨干"转向"LLM 做解释、推理、与文本协变量融合"；骨干层面的收益被质疑（§7.2）。
  - **多变量依赖**：何时建模变量关系有益，缺少统一结论（§4.6）。
  - **外生变量与因果**：真实业务的预测很大程度由已知未来事件驱动，纯历史外推模型不够；TimeXer、TFT 属于该方向。
  - **效率与可部署性**：小模型（TTM、线性模型）与大模型的取舍；MoE 与 SSM 提供新的算力曲线。
  - **评测协议标准化**：TFB、GIFT-Eval 是起点，异常检测领域的评估仍待规范。
  - **不确定性与决策**：从概率预测到下游决策（库存、调度）的端到端优化。

-----

[ts
timeline](https://junxnone.github.io/jstools/timelinemd/?md=https://raw.githubusercontent.com/junxnone/aiwiki/refs/heads/main/docs/0611_ML_Tasks_TimeSeries_Timeline.md ":include :type=iframe width=100% height=500px")

## 附：论文核对表（均经 arXiv API 核对编号、标题、年份）

| 编号                                             | 年    | 简称                                                      |
| ---------------------------------------------- | ---- | ------------------------------------------------------- |
| [1905.10437](https://arxiv.org/abs/1905.10437) | 2019 | N-BEATS                                                 |
| [1910.13051](https://arxiv.org/abs/1910.13051) | 2019 | ROCKET                                                  |
| [1912.09363](https://arxiv.org/abs/1912.09363) | 2019 | Temporal Fusion Transformer                             |
| [1704.04110](https://arxiv.org/abs/1704.04110) | 2017 | DeepAR                                                  |
| [1803.01271](https://arxiv.org/abs/1803.01271) | 2018 | TCN 实证评估                                                |
| [2012.07436](https://arxiv.org/abs/2012.07436) | 2020 | Informer                                                |
| [2101.12072](https://arxiv.org/abs/2101.12072) | 2021 | TimeGrad                                                |
| [2106.13008](https://arxiv.org/abs/2106.13008) | 2021 | Autoformer                                              |
| [2106.10466](https://arxiv.org/abs/2106.10466) | 2021 | TS2Vec                                                  |
| [2107.03502](https://arxiv.org/abs/2107.03502) | 2021 | CSDI                                                    |
| [2110.02642](https://arxiv.org/abs/2110.02642) | 2021 | Anomaly Transformer                                     |
| [2111.00396](https://arxiv.org/abs/2111.00396) | 2021 | S4                                                      |
| [2201.07284](https://arxiv.org/abs/2201.07284) | 2022 | TranAD                                                  |
| [2201.12740](https://arxiv.org/abs/2201.12740) | 2022 | FEDformer                                               |
| [2201.12886](https://arxiv.org/abs/2201.12886) | 2022 | N-HiTS                                                  |
| [2202.07125](https://arxiv.org/abs/2202.07125) | 2022 | Transformers in Time Series: A Survey                   |
| [2205.13504](https://arxiv.org/abs/2205.13504) | 2022 | DLinear（Are Transformers Effective…）                    |
| [2210.02186](https://arxiv.org/abs/2210.02186) | 2022 | TimesNet                                                |
| [2211.14730](https://arxiv.org/abs/2211.14730) | 2022 | PatchTST                                                |
| [2302.11939](https://arxiv.org/abs/2302.11939) | 2023 | One Fits All (GPT4TS)                                   |
| [2303.06053](https://arxiv.org/abs/2303.06053) | 2023 | TSMixer                                                 |
| [2310.01728](https://arxiv.org/abs/2310.01728) | 2023 | Time-LLM                                                |
| [2310.03589](https://arxiv.org/abs/2310.03589) | 2023 | TimeGPT-1                                               |
| [2310.06625](https://arxiv.org/abs/2310.06625) | 2023 | iTransformer                                            |
| [2310.08278](https://arxiv.org/abs/2310.08278) | 2023 | Lag-Llama                                               |
| [2310.10688](https://arxiv.org/abs/2310.10688) | 2023 | TimesFM                                                 |
| [2312.00752](https://arxiv.org/abs/2312.00752) | 2023 | Mamba                                                   |
| [2401.03955](https://arxiv.org/abs/2401.03955) | 2024 | Tiny Time Mixers                                        |
| [2402.02368](https://arxiv.org/abs/2402.02368) | 2024 | Timer                                                   |
| [2402.02592](https://arxiv.org/abs/2402.02592) | 2024 | Moirai                                                  |
| [2402.03885](https://arxiv.org/abs/2402.03885) | 2024 | MOMENT                                                  |
| [2402.19072](https://arxiv.org/abs/2402.19072) | 2024 | TimeXer                                                 |
| [2403.07815](https://arxiv.org/abs/2403.07815) | 2024 | Chronos                                                 |
| [2403.11144](https://arxiv.org/abs/2403.11144) | 2024 | Is Mamba Effective for TS Forecasting?                  |
| [2403.14735](https://arxiv.org/abs/2403.14735) | 2024 | Foundation Models for TS Analysis: Tutorial & Survey    |
| [2403.20150](https://arxiv.org/abs/2403.20150) | 2024 | TFB                                                     |
| [2404.14197](https://arxiv.org/abs/2404.14197) | 2024 | SOFTS                                                   |
| [2405.14616](https://arxiv.org/abs/2405.14616) | 2024 | TimeMixer                                               |
| [2406.16964](https://arxiv.org/abs/2406.16964) | 2024 | Are Language Models Actually Useful for TS Forecasting? |
| [2409.16040](https://arxiv.org/abs/2409.16040) | 2024 | Time-MoE                                                |
| [2410.10393](https://arxiv.org/abs/2410.10393) | 2024 | GIFT-Eval                                               |
| [2502.00816](https://arxiv.org/abs/2502.00816) | 2025 | Sundial                                                 |

表中：「编号」是 arXiv
编号（点击可到原文），「年」是首次提交年份，「简称」是正文中使用的模型或论文简称；表按编号的字面顺序排列，不代表重要性。该表用于核对正文引用，使用某个模型前请回到原文确认细节。

延伸阅读（综述）：[2202.07125](https://arxiv.org/abs/2202.07125) 梳理 Transformer
在时序中的应用；[2403.14735](https://arxiv.org/abs/2403.14735) 是基础模型的教程与综述。

## 来源

  - 本文所有 arXiv 条目：2026-11-04 通过
    `https://export.arxiv.org/api/query?id_list=…` 核对编号、标题、年份 \[V\]。
  - 未联网核对（标"待核实"）：Box–Jenkins
    专著、Theta、Prophet、RevIN、ES-RNN/M4/M5、statsforecast
    等工具现状、共形预测、各基础模型的最新版本。
