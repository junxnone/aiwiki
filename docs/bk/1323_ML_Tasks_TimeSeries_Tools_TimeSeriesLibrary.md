-----

| Title     | ML Tasks TimeSeries Tools TimeSeriesLibrary            |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-03T04:21:16Z`                                 |
| Updated @ | `2026-12-03T04:21:16Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1323) |

-----

# Time-Series-Library 复现

**Time-Series-Library（TSLib）**（清华大学 THUML）是目前最常用的**深度时序模型统一代码库**：把
Informer、Autoformer、FEDformer、DLinear、PatchTST、TimesNet、iTransformer、TimeMixer、TimeXer、Mamba
变体等数十种模型，放进**同一套训练/评估框架**，覆盖**长短期预测、插补、异常检测、分类**五类任务。它几乎是 LTSF
论文复现与对比的**事实标准**。使用 TSLib
复现时，必须注意协议与陷阱（drop-last、标准化空间、超参数），见
[长期预测基准协议 与 Drop-last
陷阱](1316_ML_Tasks_TimeSeries_Eval_LTSFProtocol.md)。

## 结构与任务

| 任务   | 参数 `--task_name`      | 数据                                           | 指标                                                                               |
| ---- | --------------------- | -------------------------------------------- | -------------------------------------------------------------------------------- |
| 长期预测 | `long_term_forecast`  | ETT、Electricity、Traffic、Weather、Exchange、ILI | MSE、MAE（标准化空间）                                                                   |
| 短期预测 | `short_term_forecast` | M4（6 种频率）                                    | sMAPE、MASE、OWA，见 [MAPE sMAPE MASE](1311_ML_Tasks_TimeSeries_Metrics_MAPEMASE.md) |
| 插补   | `imputation`          | ETT、Electricity、Weather                      | MSE、MAE（随机掩码比例）                                                                  |
| 异常检测 | `anomaly_detection`   | SMD、MSL、SMAP、SWaT、PSM                        | 精确率/召回率/F1（**含点调整**，需注意）                                                         |
| 分类   | `classification`      | UEA 30 个数据集                                  | 准确率                                                                              |

``` mermaid
flowchart LR
    S["scripts 脚本 模型 任务 数据"] --> R["run.py 入口"]
    R --> E["exp 实验类 long_term_forecast anomaly ..."]
    E --> D["data_provider 数据加载 划分 标准化"]
    E --> M["models 模型库 统一接口 forward"]
    E --> T["训练 早停 学习率调度"]
    T --> O["checkpoints 与 results 指标"]
```

图中：脚本传参 → `run.py` → 实验类组织数据、模型与训练 → 输出结果。结论：新增模型只需在 `models/` 下实现统一的
`forward` 接口并在 `exp` 中注册。

## 快速上手

``` bash
git clone https://github.com/thuml/Time-Series-Library
cd Time-Series-Library && pip install -r requirements.txt
# 下载数据到 ./dataset/（官方提供 Google Drive / 百度网盘 链接）

python -u run.py \
  --task_name long_term_forecast --is_training 1 \
  --root_path ./dataset/ETT-small/ --data_path ETTh1.csv --data ETTh1 \
  --model_id ETTh1_96_96 --model PatchTST \
  --features M --seq_len 96 --label_len 48 --pred_len 96 \
  --e_layers 2 --d_model 128 --n_heads 8 --d_ff 256 --enc_in 7 --dec_in 7 --c_out 7 \
  --batch_size 32 --learning_rate 0.0001 --train_epochs 10 --patience 3 --itr 1
```

| 参数                                     | 含义                                                                                             |
| -------------------------------------- | ---------------------------------------------------------------------------------------------- |
| `--features`                           | `M` 多变量→多变量；`S` 单变量；`MS` 多变量→单变量                                                               |
| `--seq_len / --label_len / --pred_len` | 回看长度、解码器起始引导长度（Informer 系）、预测长度，见 [回看窗口长度的选择](1271_ML_Tasks_TimeSeries_Deep_LookbackWindow.md) |
| `--enc_in / --dec_in / --c_out`        | 输入/输出变量数                                                                                       |
| `--itr`                                | 重复实验次数（不同种子），**报告均值±标准差**                                                                      |
| `--patience`                           | 早停耐心，见 [学习率调度与早停](1275_ML_Tasks_TimeSeries_Deep_LRScheduleEarlyStop.md)                        |
| `--lradj`                              | 学习率调整策略（`type1` 每轮减半等）                                                                         |
| `--use_amp`                            | 混合精度                                                                                           |

## 复现时的检查清单

| 项             | 说明                                                                                                                                                          |
| ------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **数据划分**      | ETT 为 12/4/4 个月，其他 7/1/2；确认 `data_provider/data_loader.py` 的 `border1s/border2s`                                                                            |
| **标准化**       | 用训练集统计量 `StandardScaler`；指标在**标准化空间**                                                                                                                       |
| **Drop-last** | TSLib 部分版本的测试 loader 使用 `drop_last=True`（取决于 `flag`）；复现与比较时**改为 `False`** 或确认其行为，见 [长期预测基准协议 与 Drop-last 陷阱](1316_ML_Tasks_TimeSeries_Eval_LTSFProtocol.md) |
| **超参数**       | 各论文提供的超参不同；TSLib 的 `scripts/` 内为该库统一设置，**与原论文不一定一致**                                                                                                        |
| **种子**        | 固定 `--seed`，多种子重复，见 [可复现实验与随机种子](1209_ML_Tasks_TimeSeries_Intro_Reproduction.md)                                                                            |
| **早停使用验证集**   | 确认没有用测试损失选 epoch                                                                                                                                            |
| **回看长度**      | 对比时对齐 `seq_len`                                                                                                                                             |
| **异常检测协议**    | TSLib 的异常检测默认用**点调整**，勿直接引用 F1，见 [点调整 PA 的陷阱与 VUS 指标](1306_ML_Tasks_TimeSeries_Anomaly_PointAdjust.md)                                                      |
| **版本**        | 记录 commit，依赖版本                                                                                                                                              |

## 添加自己的模型

``` python
# models/MyModel.py
import torch.nn as nn

class Model(nn.Module):
    def __init__(self, configs):
        super().__init__()
        self.task_name, self.pred_len = configs.task_name, configs.pred_len
        self.linear = nn.Linear(configs.seq_len, configs.pred_len)
    def forecast(self, x_enc, x_mark_enc, x_dec, x_mark_dec):
        mean, std = x_enc.mean(1, keepdim=True), x_enc.std(1, keepdim=True) + 1e-5       # RevIN 简化
        out = self.linear(((x_enc - mean) / std).permute(0, 2, 1)).permute(0, 2, 1)
        return out * std + mean
    def forward(self, x_enc, x_mark_enc, x_dec, x_mark_dec, mask=None):
        if self.task_name in ("long_term_forecast", "short_term_forecast"):
            return self.forecast(x_enc, x_mark_enc, x_dec, x_mark_dec)[:, -self.pred_len:, :]
        raise NotImplementedError
# 在 exp/exp_basic.py 的 model_dict 中注册 "MyModel"，再用 --model MyModel 运行
```

## 常见问题

| 问题                      | 原因/处理                                                                                                                        |
| ----------------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| 复现结果与论文差异               | 回看长度、超参、划分、drop-last、种子；差异小于种子标准差属正常                                                                                         |
| 显存不足                    | 减小 `batch_size`、`d_model`，开启 `--use_amp`，选用 patch 化模型，见 [复杂度对比 RNN CNN 注意力 SSM](1272_ML_Tasks_TimeSeries_Deep_Complexity.md) |
| Traffic/Electricity 训练慢 | 通道多；减小通道或用通道独立批处理，见 [通道独立与通道混合](1270_ML_Tasks_TimeSeries_Deep_ChannelIndependence.md)                                        |
| M4 短期预测指标               | 使用官方 sMAPE/MASE/OWA，需要对应频率的季节周期                                                                                              |
| 分类/异常检测数据格式             | 按 UEA/异常检测数据加载器要求准备                                                                                                          |
| 用于自有数据                  | 编写 `Dataset` 并在 `data_provider` 注册；注意时间特征 `timeenc`                                                                          |

## 更公平的比较

仅使用 TSLib 默认脚本可能偏向某些模型。更严格的做法：

1.  **每个模型在相同预算下搜索超参**，见 [超参数搜索与
    Optuna](1276_ML_Tasks_TimeSeries_Deep_HPOOptuna.md)；
2.  **统一回看窗口或各自最优**并公布；
3.  **多种子**，报告均值与标准差；
4.  包含**线性基线与统计基线**，见 [朴素 季节朴素
    漂移基线](1233_ML_Tasks_TimeSeries_Classical_Baselines.md)；
5.  参考 **TFB** 基准的统一评估管线，见
    [消融实验与超参数公平比较](1318_ML_Tasks_TimeSeries_Eval_Ablation.md)。

## Reference

  - [Wang et al., Deep Time Series Models: A Comprehensive Survey and
    Benchmark (2024,
    arXiv 2407.13278)](https://arxiv.org/abs/2407.13278)
  - [Wu et al., TimesNet: Temporal 2D-Variation Modeling for General
    Time Series Analysis (ICLR 2023,
    arXiv 2210.02186)](https://arxiv.org/abs/2210.02186)
  - [Time-Series-Library
    (GitHub)](https://github.com/thuml/Time-Series-Library)
  - [Qiu et al., TFB (VLDB 2024,
    arXiv 2403.20150)](https://arxiv.org/abs/2403.20150)
