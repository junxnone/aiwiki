-----

| Title     | ML Tasks TimeSeries Project LTSF                       |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-03T02:59:31Z`                                 |
| Updated @ | `2026-12-04T03:52:01Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1207) |

-----

# 进阶项目 多变量长期预测基准复现

学术界的**长期时间序列预测基准**（ETTh1/h2、ETTm1/m2、Electricity、Weather、Traffic、Exchange
等）是比较深度模型的"考场"。复现一篇论文的数字、或在基准上评估自己的改进，是进阶必做的练手项目，同时也能理解为什么基准分数**不等于**业务效果。相关模型见
[深度学习时间序列模型](0606_ML_Tasks_TimeSeries_Deep.md)。

## 基准设定

| 项        | 常见设定                                                                                               |
| -------- | -------------------------------------------------------------------------------------------------- |
| 数据集      | ETTh1/ETTh2（小时）、ETTm1/ETTm2（15 分钟）、Electricity（321 通道）、Weather（21）、Traffic（862）、Exchange（8）、ILI（7） |
| 回看窗口 $L$ | 96（统一设定）或搜索 ${96,192,336,512,720}$                                                                 |
| 预测步长 $H$ | ${96,192,336,720}$（ILI 为 ${24,36,48,60}$）                                                          |
| 划分       | 按时间 7:1:2（ETT 为 12/4/4 个月），Electricity/Traffic 为 7:1:2                                             |
| 预处理      | 用**训练集**的均值与标准差做标准化（z-score），见 [数据归一化](0251_ML_PreP_DataNorm.md)                                   |
| 指标       | **标准化尺度上的 MSE 与 MAE**                                                                              |

数据集详情见 [ETT Electricity Weather Traffic
长期预测基准](1221_ML_Tasks_TimeSeries_Data_LTSFBenchmarks.md)；协议细节与陷阱见
[长期预测基准协议 与 Drop-last
陷阱](1316_ML_Tasks_TimeSeries_Eval_LTSFProtocol.md)。

## 使用开源库复现

最省力的方式是 **Time-Series-Library（TSLib）**：统一的数据加载、训练、评估脚本，内含数十个模型。

``` bash
git clone https://github.com/thuml/Time-Series-Library.git && cd Time-Series-Library
pip install -r requirements.txt
# 数据集下载后放到 ./dataset/ETT-small/ 等目录
python run.py --task_name long_term_forecast --is_training 1 \
  --root_path ./dataset/ETT-small/ --data_path ETTh1.csv --data ETTh1 \
  --model_id ETTh1_96_96 --model PatchTST \
  --features M --seq_len 96 --label_len 48 --pred_len 96 \
  --enc_in 7 --dec_in 7 --c_out 7 --e_layers 2 --d_model 128 --d_ff 128 --n_heads 8 \
  --batch_size 32 --learning_rate 0.0001 --train_epochs 10 --patience 3 --itr 1
```

| 参数                                     | 含义                                          |
| -------------------------------------- | ------------------------------------------- |
| `--features M/S/MS`                    | 多变量→多变量 / 单变量→单变量 / 多变量→单变量                 |
| `--seq_len`、`--pred_len`、`--label_len` | 回看长度、预测长度、解码器起始 token 长度（Encoder-Decoder 类） |
| `--enc_in`、`--c_out`                   | 输入与输出通道数                                    |
| `--itr`                                | 重复实验次数（不同随机种子）                              |

细节见 [Time-Series-Library
复现](1323_ML_Tasks_TimeSeries_Tools_TimeSeriesLibrary.md)；NeuralForecast
也提供部分模型的复现脚本，见 [statsforecast 与
NeuralForecast](1320_ML_Tasks_TimeSeries_Tools_Nixtla.md)。

## 复现的标准流程

``` mermaid
flowchart TD
    P["选论文 与 数据集"] --> R["读论文 定位 数据划分 归一化 指标 超参数"]
    R --> C["跑官方代码 或 TSLib 对齐设置"]
    C --> V{"与论文数字差距"}
    V -->|"在多次种子方差内"| A["复现成功 记录环境与种子"]
    V -->|"差距明显"| D["排查 划分 归一化 drop_last 种子 学习率 调度"]
    D --> C
    A --> E["做消融 与 换数据集验证泛化"]
```

图中：先从论文确定协议，再跑代码对齐；用多次随机种子的方差判断差距是否显著；不一致时按清单排查。结论：**复现失败的首要原因几乎总是协议不一致**，而不是模型本身。

### 排查清单

| 检查项         | 说明                                                                                                       |
| ----------- | -------------------------------------------------------------------------------------------------------- |
| 数据划分与归一化    | 统计量是否只来自训练集；是否与论文一致                                                                                      |
| `drop_last` | 测试集若丢弃最后不足一个 batch 的样本，会让指标虚好，见 [长期预测基准协议 与 Drop-last 陷阱](1316_ML_Tasks_TimeSeries_Eval_LTSFProtocol.md) |
| 回看窗口        | 论文有的固定 96，有的对每个模型搜索最佳 $L$，对比必须一致                                                                         |
| 随机种子与方差     | 报告均值±标准差，多种子                                                                                             |
| 学习率与早停      | 是否按论文设置；验证集选择                                                                                            |
| 指标尺度        | 标准化后还是原尺度                                                                                                |
| 超参数搜索预算     | 对比的基线是否被同等调参，见 [消融实验与超参数公平比较](1318_ML_Tasks_TimeSeries_Eval_Ablation.md)                                 |
| 环境          | PyTorch/CUDA 版本、混合精度差异                                                                                   |

## 要做的实验

1.  **对齐**：在 ETTh1 上复现 DLinear（简单、快）、PatchTST；
2.  **扩展**：增加 Electricity/Weather；
3.  **消融**：回看窗口长度、是否 RevIN（见 [RevIN
    可逆实例归一化](1229_ML_Tasks_TimeSeries_Data_RevIN.md)）、是否通道独立（见
    [通道独立与通道混合](1270_ML_Tasks_TimeSeries_Deep_ChannelIndependence.md)）；
4.  **基线**：加上季节朴素与线性模型，判断复杂模型的真实增益；
5.  **报告**：汇总成表，写明协议与种子。

## 结果解读：基准的局限

  - 基准分数在**标准化尺度**上，小数点后第二位的差异常在随机方差内；
  - 多个数据集（ETT 系）高度相关，不是独立证据；
  - 简单线性模型（DLinear）在这些基准上表现很强，说明基准里**可学习的结构有限**，见 [MLP 与 Transformer
    之争](1281_ML_Tasks_TimeSeries_Deep_MLPvsTransformer.md)；
  - 与业务场景（预测 24 小时、带协变量、需要概率）的差距很大，**不要把基准排名直接当选型依据**，见
    [模型选型决策树](1205_ML_Tasks_TimeSeries_Intro_ModelSelection.md)。

## 验收标准

| 检查项  | 达标线（建议）                                    |
| ---- | ------------------------------------------ |
| 协议   | 数据划分、回看窗口、预测长度与论文一致；评估使用 `drop_last=False` |
| 种子   | 至少 3 个种子，报告均值与标准差                          |
| 基线   | 含线性模型（DLinear/NLinear）和季节朴素                |
| 复现差距 | 与论文值的差距在种子方差之内，或给出明确的已知差异                  |
| 报告   | 对每个数据集与预测长度给出完整表格，不选择性展示                   |

表后说明：这些标准让复现结果可以被他人验证和比较。

## Reference

  - [Time-Series-Library
    (thuml)](https://github.com/thuml/Time-Series-Library)
  - [Are Transformers Effective for Time Series Forecasting? (DLinear,
    arXiv 2205.13504)](https://arxiv.org/abs/2205.13504)
  - [Qiu et al., TFB: Towards Comprehensive and Fair Benchmarking of
    Time Series Forecasting Methods
    (arXiv 2403.20150，待核实)](https://arxiv.org/abs/2403.20150)
