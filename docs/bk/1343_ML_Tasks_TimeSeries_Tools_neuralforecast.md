-----

| Title     | ML Tasks TimeSeries Tools neuralforecast               |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-04T03:44:59Z`                                 |
| Updated @ | `2026-12-04T03:44:59Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1343) |

-----

# neuralforecast 详解

**neuralforecast** 是 Nixtla 生态里的**深度学习预测库**：用统一的长表接口封装
N-BEATS、N-HiTS、TFT、PatchTST、iTransformer、TimesNet、DLinear、LSTM、TCN
等模型，基于 PyTorch Lightning，支持**多序列全局训练、概率损失、外生变量、自动调参与回测**。总览见
[statsforecast 与
NeuralForecast](1320_ML_Tasks_TimeSeries_Tools_Nixtla.md)；本文说明它的**模型分类、输入设置、损失与概率输出、自动调参、训练要点与局限**。

## 数据约定与三类协变量

neuralforecast 对协变量区分得很清楚：

| 类型       | 参数               | 含义       | 例子        |
| -------- | ---------------- | -------- | --------- |
| **静态**   | `stat_exog_list` | 每条序列不变   | 门店类别、地区   |
| **历史**   | `hist_exog_list` | 只有过去已知   | 实际天气、竞品价格 |
| **未来已知** | `futr_exog_list` | 过去和未来均已知 | 节假日、计划促销  |

表后说明：区分这三类能防止把"未来未知"的变量误当成"未来已知"而泄漏，见
[协变量与多变量支持](1296_ML_Tasks_TimeSeries_Foundation_Covariates.md)；不是每个模型都支持全部三类（如
N-BEATS 只用目标，TFT 支持全部）。

## 关键超参数

| 参数                           | 含义              | 建议                                                                                       |
| ---------------------------- | --------------- | ---------------------------------------------------------------------------------------- |
| `h`                          | 预测步长            | 与业务一致                                                                                    |
| `input_size`                 | 回看窗口长度          | 至少覆盖一个季节周期，常取 $2H\\sim5H$，见 [回看窗口长度的选择](1271_ML_Tasks_TimeSeries_Deep_LookbackWindow.md) |
| `max_steps`                  | 训练步数            | 配合早停，见 [学习率调度与早停](1275_ML_Tasks_TimeSeries_Deep_LRScheduleEarlyStop.md)                  |
| `scaler_type`                | 每个窗口的归一化        | `robust`/`standard`；对应 [归一化 RevIN](1229_ML_Tasks_TimeSeries_Data_RevIN.md) 的思想           |
| `loss`                       | 训练损失            | 点预测 `MAE/MSE/HuberLoss`；概率 `MQLoss`、`DistributionLoss`                                   |
| `learning_rate`、`batch_size` | 优化器设置           | 小数据时用较小 batch                                                                            |
| `windows_batch_size`         | 每个 batch 采样的窗口数 | 影响显存与方差                                                                                  |

## 模型分类

按模型的**预测方式**与**输入使用**，可以分成几类：

| 类别                | 代表模型                                                    | 特点                                                                                                               |
| ----------------- | ------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| **MLP 类**         | NBEATS、NHITS、DLinear、TiDE、TSMixer                       | 一次输出整段，训练快；见 [N-BEATS](0628_ML_Tasks_TimeSeries_Deep_NBEATS.md)、[N-HiTS](0629_ML_Tasks_TimeSeries_Deep_NHiTS.md) |
| **循环/卷积类**        | LSTM、GRU、DilatedRNN、TCN                                 | 自回归或多输出，见 [LSTM 与 GRU 预测基线](1277_ML_Tasks_TimeSeries_Deep_LSTMGRU.md)                                            |
| **Transformer 类** | TFT、Informer、Autoformer、FEDformer、PatchTST、iTransformer | 协变量与长序列能力强；见 [TFT](0634_ML_Tasks_TimeSeries_Deep_TFT.md)、[PatchTST](0638_ML_Tasks_TimeSeries_Deep_PatchTST.md)   |
| **多变量类**          | StemGNN、iTransformer、TSMixerx、SOFTS 等                   | 显式建模变量依赖，见 [通道独立与通道混合](1270_ML_Tasks_TimeSeries_Deep_ChannelIndependence.md)                                     |
| **概率/自回归类**       | DeepAR                                                  | 分布输出，见 [DeepAR](0625_ML_Tasks_TimeSeries_Deep_DeepAR.md)                                                         |

## 概率输出

| 损失                                                                      | 输出    | 说明                                                                              |
| ----------------------------------------------------------------------- | ----- | ------------------------------------------------------------------------------- |
| `MQLoss(level=[80,90])`                                                 | 多分位数  | 无分布假设，直接给区间，见 [分位数损失与概率输出头](1268_ML_Tasks_TimeSeries_Deep_ProbabilisticHead.md) |
| `DistributionLoss("Normal"/"StudentT"/"NegativeBinomial"/"Poisson"...)` | 分布参数  | 可采样路径、可算解析分位数；计数数据用负二项或泊松                                                       |
| `IQLoss`（隐式分位数）                                                         | 任意分位数 | 推理时可选分位                                                                         |
| 点损失                                                                     | 点预测   | MAE 得中位数，MSE 得均值                                                                |

概率损失需要与评估协调：用 WQL/CRPS 评估，并检查覆盖率，见 [分位数损失 覆盖率 与
CRPS](1312_ML_Tasks_TimeSeries_Metrics_QuantileCoverage.md)；必要时用共形校准，见
[时序共形 ACI 与
EnbPI](1339_ML_Tasks_TimeSeries_Classical_ConformalTimeSeries.md)。

## 自动调参

`Auto*` 版本（如 `AutoNHITS`、`AutoPatchTST`）内置搜索空间，后端可选 **Optuna** 或 **Ray
Tune**：

1.  为每个模型预设合理的超参数范围（学习率、`input_size`、隐藏维度等）；
2.  在**滚动验证窗口**上评估，指标可自定义；
3.  搜索预算由 `num_samples` 控制，对所有模型应**设置相同预算**才公平，见 [超参数搜索与
    Optuna](1276_ML_Tasks_TimeSeries_Deep_HPOOptuna.md)、[消融实验与超参数公平比较](1318_ML_Tasks_TimeSeries_Eval_Ablation.md)。

## 训练与回测

  - **训练样本**：按滑窗从每条序列采样；序列越多、越长，样本越多；
  - **验证**：`val_size` 设定留出长度，用于早停与调参；
  - **回测**：`cross_validation(n_windows, step_size)` 逐起点重训（可设 `refit` 为
    False 以复用模型，提速但相当于"固定模型"评估），语义见
    [滚动起点训练与验证集划分](1274_ML_Tasks_TimeSeries_Deep_TrainingSplit.md)；
  - **硬件**：支持 GPU 与混合精度；`windows_batch_size` 与 `batch_size` 是显存的主要来源；
  - **随机种子**：多次运行的方差不可忽略，对比模型要用多个种子，见
    [可复现实验与随机种子](1209_ML_Tasks_TimeSeries_Intro_Reproduction.md)。

## 局限与注意

| 项       | 说明                                                                                                          |
| ------- | ----------------------------------------------------------------------------------------------------------- |
| 小数据     | 深度模型易过拟合，要与统计基线比较，见 [小数据与过拟合](1273_ML_Tasks_TimeSeries_Deep_SmallData.md)                                   |
| 版本变动    | 接口与默认值随版本变化，需锁定版本                                                                                           |
| 协变量支持差异 | 各模型支持的协变量类型不同，要读文档                                                                                          |
| 评估口径    | 库内默认的归一化与评估口径与论文基准不一定一致，复现论文时需注意，见 [长期预测基准协议 与 Drop-last 陷阱](1316_ML_Tasks_TimeSeries_Eval_LTSFProtocol.md) |
| 部署      | 需导出模型并保证归一化一致，见 [OpenVINO 部署时序模型](1325_ML_Tasks_TimeSeries_Engineering_OpenVINO.md)                         |

## 实务建议

1.  与 [statsforecast
    详解](1341_ML_Tasks_TimeSeries_Tools_statsforecast.md)、[mlforecast
    详解](1342_ML_Tasks_TimeSeries_Tools_mlforecast.md)
    使用相同的长表与回测起点，三类结果并排；
2.  先用 N-HiTS/PatchTST/DLinear 三个"便宜强基线"，再试 TFT 等重模型；
3.  需要未来协变量时优先选支持 `futr_exog` 的模型；
4.  报告参数量与训练/推理时间，不只看精度，见 [复杂度对比 RNN CNN 注意力
    SSM](1272_ML_Tasks_TimeSeries_Deep_Complexity.md)。

## Reference

  - [Nixtla neuralforecast
    文档](https://nixtlaverse.nixtla.io/neuralforecast/)
  - [Challu, Olivares et al., N-HiTS: Neural Hierarchical Interpolation
    for Time Series Forecasting (AAAI 2023,
    arXiv 2201.12886)](https://arxiv.org/abs/2201.12886)
  - [Lim et al., Temporal Fusion Transformers (IJF, 2021,
    arXiv 1912.09363)](https://arxiv.org/abs/1912.09363)
  - [Akiba et al., Optuna (KDD 2019,
    arXiv 1907.10902)](https://arxiv.org/abs/1907.10902)
