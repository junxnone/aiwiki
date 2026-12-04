-----

| Title     | ML Tasks TimeSeries Data PublicDatasets                |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-04T09:41:15Z`                                 |
| Updated @ | `2026-12-04T09:41:15Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1377) |

-----

# 能源 气象 交通公开数据集

做时序研究与项目练习，首先要知道**去哪里找数据、数据有什么特点、有哪些坑**。本文汇总**能源、气象、交通**三大领域的常用公开数据：用途、规模、粒度、访问方式与使用注意。长期预测基准（ETT、Electricity、Weather、Traffic）与协议见
[ETT Electricity Weather Traffic
长期预测基准](1221_ML_Tasks_TimeSeries_Data_LTSFBenchmarks.md)；医疗、金融、工业见后续数据文章。

## 能源

| 数据集                                         | 内容                  | 粒度 / 规模              | 常见用途                                                                 | 注意             |
| ------------------------------------------- | ------------------- | -------------------- | -------------------------------------------------------------------- | -------------- |
| **UCI Electricity（ECL）**                    | 370 个客户的用电量         | 小时级（原 15 分钟聚合），约 2 年 | 多变量长期预测基准                                                            | 部分客户中途开始，早期为 0 |
| **ETDataset（ETT）**                          | 变压器油温与负荷（ETTh/ETTm） | 小时/15 分钟，2 年，7 变量    | LTSF 基准                                                              | 数据较简单、强季节      |
| **ENTSO-E Transparency**                    | 欧洲各国负荷、发电、跨境电价      | 15 分钟\~小时            | 负荷、价格、可再生预测                                                          | 需注册/下载；字段变更    |
| **Open Power System Data**                  | 欧洲负荷、风电光伏、价格        | 小时                   | 教学与研究                                                                | 版本化数据包         |
| **NREL Solar / Wind Integration Data Sets** | 美国光伏、风电模拟出力         | 5 分钟，多站点，多年          | 新能源出力预测                                                              | 数据模拟而非实测       |
| **GEFCom 2012/2014/2017**                   | 负荷、风电、光伏、电价竞赛数据     | 小时                   | 竞赛基准，见 [GEFCom 能源预测](1623_ML_Tasks_TimeSeries_Competition_GEFCom.md) | 各届任务不同         |
| **UK-DALE / REDD / REFIT**                  | 家庭电器级电力             | 1\~6 秒               | 非侵入式负荷分解                                                             | 高频，数据量大        |
| **PJM / ERCOT / CAISO**                     | 美国 ISO 系统负荷与电价      | 小时/5 分钟              | 负荷与电价预测                                                              | 官网下载           |
| 智能电表（Low Carbon London 等）                   | 住户半小时用电             | 30 分钟                | 个体负荷与分群                                                              | 隐私，匿名化         |

## 气象

| 数据集                                | 内容                     | 粒度 / 规模   | 用途               | 注意                                                                                |
| ---------------------------------- | ---------------------- | --------- | ---------------- | --------------------------------------------------------------------------------- |
| **Weather（MPI Jena）**              | 德国 Jena 站 21 个气象指标     | 10 分钟，1 年 | LTSF 基准          | 单站                                                                                |
| **ERA5 再分析（ECMWF/Copernicus）**     | 全球 0.25° 网格多变量，1940 至今 | 小时        | 天气预报、气候；神经气象模型训练 | 体量巨大（TB\~PB），见 [神经气象模型](1579_ML_Tasks_TimeSeries_SpatioTemporal_NeuralWeather.md) |
| **NOAA GHCN / ISD**                | 全球地面站日/时观测             | 日\~小时     | 站点级预报与气候统计       | 缺测多，质量标志                                                                          |
| **WeatherBench / WeatherBench 2**  | 基于 ERA5 的预报基准（含评估协议）   | 网格        | 数据驱动天气预报对比       | 见 [气象 GraphCast 与 Pangu](1503_ML_Tasks_TimeSeries_Foundation_WeatherFM.md)        |
| **CMIP6**                          | 气候模式输出                 | 月/日       | 气候预估             | 非观测                                                                               |
| **Solar radiation：NSRDB、SolarGIS** | 辐照度                    | 30 分钟\~小时 | 光伏预测             | 部分需许可                                                                             |

## 交通

| 数据集                                           | 内容            | 粒度 / 规模          | 用途      | 注意                                                                    |
| --------------------------------------------- | ------------- | ---------------- | ------- | --------------------------------------------------------------------- |
| **PeMS（加州）及 PEMS03/04/07/08**                 | 高速公路传感器流量/速度  | 5 分钟，数百个传感器      | 时空预测基准  | 见 [时空数据集 METR-LA 与 PEMS](1381_ML_Tasks_TimeSeries_Data_METRLAPEMS.md) |
| **METR-LA、PEMS-BAY**                          | 洛杉矶/湾区速度      | 5 分钟，207/325 传感器 | 同上      | 故障值为 0，需掩码                                                            |
| **Traffic（PeMS 聚合）**                          | 862 个传感器道路占用率 | 小时               | LTSF 基准 | 通道多                                                                   |
| **NYC Taxi / TLC Trip Record**                | 出租车行程         | 记录级，可聚合为网格流量     | 需求预测    | 需自行聚合                                                                 |
| **Bike sharing（Capital Bikeshare、Citi Bike）** | 借还车记录         | 记录级              | 需求预测    | 同上                                                                    |
| **Uber Movement / DiDi Gaia**                 | 出行时间、轨迹       | 区域级              | 路网分析    | 许可限制                                                                  |
| **Q-Traffic、Seattle Loop**                    | 路段速度          | 5 分钟             | 速度预测    |                                                                       |

## 通用/综合集合

| 集合                                         | 说明                                                                                            |
| ------------------------------------------ | --------------------------------------------------------------------------------------------- |
| **Monash Time Series Forecasting Archive** | 30 个预测数据集（含能源、交通、销售），统一格式，见 [M3 M4 M5 预测竞赛数据](1220_ML_Tasks_TimeSeries_Data_MCompetitions.md) |
| **UCR/UEA 档案**                             | 分类，见 [UCR 与 UEA 分类档案](1219_ML_Tasks_TimeSeries_Data_UCRUEA.md)                                |
| **GIFT-Eval 与 Pretrain**                   | 基础模型评测与预训练语料，见 [GIFT-Eval 基准详解](1347_ML_Tasks_TimeSeries_Foundation_GIFTEval.md)              |
| **LOTSA**                                  | Moirai 的大规模预训练语料，见 [LOTSA 与大规模预训练语料](1496_ML_Tasks_TimeSeries_Foundation_LOTSA.md)            |
| **Kaggle / UCI / Hugging Face Datasets**   | 零散但便利                                                                                         |

## 使用时的共同问题

| 问题         | 说明                  | 做法                                                                                |
| ---------- | ------------------- | --------------------------------------------------------------------------------- |
| **缺失与故障值** | 传感器断线常记为 0 或常数      | 区分真实 0 与缺失，使用掩码，见 [缺失值与不规则采样](1224_ML_Tasks_TimeSeries_Data_Missing.md)           |
| **时间戳与时区** | UTC/本地、夏令时造成重复/缺失小时 | 统一时区，见 [重采样 对齐与时区处理](1223_ML_Tasks_TimeSeries_Data_Resampling.md)                 |
| **版本与修订**  | 官方数据会修订             | 记录下载日期与版本                                                                         |
| **划分与泄漏**  | 基准数据的标准划分           | 沿用官方划分，见 [长期预测基准协议 与 Drop-last 陷阱](1316_ML_Tasks_TimeSeries_Eval_LTSFProtocol.md) |
| **许可**     | 部分仅限非商业或需引用         | 查阅许可与引用要求                                                                         |
| **代表性**    | 公开基准偏"干净"、强季节       | 不要把基准结论直接外推到业务数据，见 [消融实验与超参数公平比较](1318_ML_Tasks_TimeSeries_Eval_Ablation.md)      |

## 选数据的建议

1.  练习预测流程：从 ETT、Electricity 入手，再用 M5 / Monash 增加难度；
2.  时空建模：METR-LA / PEMS；
3.  多变量+协变量：ENTSO-E（负荷 + 气象 + 日历）；
4.  基础模型评测：GIFT-Eval；
5.  自行汇聚数据时先写**数据卡**：来源、时间范围、粒度、缺失率、许可。

## Reference

  - [Godahewa et al., Monash Time Series Forecasting Archive
    (NeurIPS 2021, arXiv 2105.06643)](https://arxiv.org/abs/2105.06643)
  - [Zhou et al., Informer (AAAI 2021,
    arXiv 2012.07436)](https://arxiv.org/abs/2012.07436)
  - [Hersbach et al., The ERA5 global reanalysis (Quarterly Journal of
    the Royal Meteorological
    Society, 2020)](https://doi.org/10.1002/qj.3803)
  - [Rasp et al., WeatherBench 2: A benchmark for the next generation of
    data-driven global weather models (2023,
    arXiv 2308.15560)](https://arxiv.org/abs/2308.15560)
  - [Hong et al., Probabilistic energy forecasting: Global Energy
    Forecasting Competition 2014 and beyond
    (IJF, 2016)](https://doi.org/10.1016/j.ijforecast.2016.02.001)
