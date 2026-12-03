---
Title | ML Tasks TimeSeries Intro Reproduction
-- | --
Created @ | `2026-12-03T02:59:41Z`
Updated @| `2026-12-03T02:59:41Z`
Labels | ``
Edit @| [here](https://github.com/junxnone/aiwiki/issues/1209)

---
# 论文复现与消融实验方法

读懂论文不等于能复现它，更不等于理解它为什么有效。**复现**（reproduction）确认"结果是否成立"，**消融**（ablation）回答"哪个部件起作用"。时间序列领域尤其需要这两种能力，因为基准容易被协议细节左右，**论文里的提升有相当比例来自调参预算、窗口长度或评估细节而非模型本身**。本文给出一套系统方法。实战见 [进阶项目 多变量长期预测基准复现](1207_ML_Tasks_TimeSeries_Project_LTSF.md)。

## 复现的层次

| 层次 | 含义 | 做法 |
| -- | -- | -- |
| 精确复现 | 用同一代码、数据、种子得到相同数字 | 官方仓库 + 锁定环境 |
| 结果复现 | 相同协议下数字在随机方差内 | 多种子，报告均值与标准差 |
| 独立复现 | 自己重写实现并得到相近结果 | 理解细节，发现论文没写的隐含设置 |
| 泛化复现 | 换数据集、换设置依然成立 | 检验结论的稳健性 |

表后说明：从上到下要求越来越高，也越有价值。日常至少做到"结果复现"；要写论文或工程选型，应做到"泛化复现"。

## 复现流程

```mermaid
flowchart TD
    A["精读论文 摘录 协议 超参数 指标"] --> B["找官方代码 对照论文逐项核对"]
    B --> C["搭环境 锁定版本 固定种子"]
    C --> D["跑通一个小设置 如 ETTh1 horizon 96"]
    D --> E{"数字对得上?"}
    E -->|"是"| F["扩展到全部数据集 与 horizon"]
    E -->|"否"| G["按清单排查 划分 归一化 窗口 指标 种子"]
    G --> D
    F --> H["记录差异 写复现报告"]
```

图中：先小后大，先用最小的设置跑通；对不上时按固定清单排查，而不是盲目调超参数。结论：**排查清单**比运气更重要。

### 论文里要摘录的信息

- 数据集版本、划分比例、归一化方式（统计量来源）；
- 输入窗口 $L$、预测步长 $H$、通道设置（独立/混合）；
- 指标定义与尺度（标准化 / 原尺度）；
- 训练设置：优化器、学习率与调度、batch size、epoch、早停、种子；
- 基线是如何调参的；
- 是否使用了 `drop_last`、是否在测试集上选 epoch。

### 常见的"隐含设置"

| 隐含设置 | 影响 |
| -- | -- |
| 测试集 `drop_last=True` | 丢弃末尾样本，指标偏好，见 [长期预测基准协议 与 Drop-last 陷阱](1316_ML_Tasks_TimeSeries_Eval_LTSFProtocol.md) |
| 在测试集上选最佳 epoch | 等同使用测试集调参，高估 |
| 每个模型各自搜索最佳回看窗口 | 对比时对基线不公平 |
| 数据泄漏：归一化用了全数据 | 高估 |
| 随机种子单次 | 小差异可能只是噪声 |

这些细节在 [数据泄漏与前视偏差](1227_ML_Tasks_TimeSeries_Data_Leakage.md) 与 [基线对比与显著性检验 Diebold-Mariano](1315_ML_Tasks_TimeSeries_Eval_SignificanceTest.md) 里有更系统的讨论。

## 消融实验

**消融实验**通过移除或替换模型的某个部件，观察性能变化，以验证该部件的作用。

### 设计原则

1. **一次只改一个因素**（控制变量）；
2. **同预算**：每个变体用同样的调参预算、训练步数、数据；
3. **多种子**：报告均值与标准差，判断差异是否在噪声内；
4. **从完整模型逐个去掉**（leave-one-out）和**从最简基线逐个加上**（additive）两种都做，因为部件之间可能有交互；
5. **同时报告成本**：参数量、训练/推理耗时、显存；
6. **解释结果**：不只是列表，要回答"为什么这个部件有用或无用"。

### 时间序列常见的消融因素

| 因素 | 变体 |
| -- | -- |
| 归一化 | 有/无 RevIN，见 [RevIN 可逆实例归一化](1229_ML_Tasks_TimeSeries_Data_RevIN.md) |
| 输入 token 化 | 点 token / patch / 变量 token，见 [Token 化 点 token patch token 变量 token](1269_ML_Tasks_TimeSeries_Deep_Tokenization.md) |
| 通道策略 | 独立 / 混合，见 [通道独立与通道混合](1270_ML_Tasks_TimeSeries_Deep_ChannelIndependence.md) |
| 回看窗口 | 96 / 336 / 720，见 [回看窗口长度的选择](1271_ML_Tasks_TimeSeries_Deep_LookbackWindow.md) |
| 分解 | 有/无趋势季节分解 |
| 模型容量 | 层数、隐维、patch 大小 |
| 训练设置 | 学习率调度、早停、损失函数，见 [学习率调度与早停](1275_ML_Tasks_TimeSeries_Deep_LRScheduleEarlyStop.md) |
| 位置/时间特征 | 有/无时间戳嵌入 |

### 结果呈现

| 变体 | ETTh1-96 MSE | ETTh1-336 MSE | 参数量 | 备注 |
| -- | -- | -- | -- | -- |
| 完整模型 | 均值 ± 标准差 | 均值 ± 标准差 | — | |
| 去掉组件 A | — | — | — | 下降 x% |
| 替换组件 B | — | — | — | |

表后说明：数值请填入你自己的实验；每行都应含标准差，并在备注中写出**相对完整模型的变化**与结论。

## 一个强烈建议：加上"傻"基线

在任何消融或对比里加入：

- **季节朴素 / 最近值**；
- **线性模型**（DLinear、岭回归）；
- **去掉所有花哨部件的最简版本**。

如果复杂模型的优势小于随机方差，或被线性基线逼近，说明"提升"可能是假象，见 [MLP 与 Transformer 之争](1281_ML_Tasks_TimeSeries_Deep_MLPvsTransformer.md)。

## 实验管理

- 固定并记录：代码提交号、配置文件、随机种子、依赖版本；
- 使用实验跟踪（MLflow、Weights & Biases、TensorBoard）；
- 脚本化一键运行，结果自动汇总成表；
- 把负面结果也记录下来，它们是下一次不踩坑的依据。

## 写复现报告

1. 复现目标与论文版本；
2. 协议清单（数据、窗口、指标）与与论文的差异；
3. 结果表（含方差）与论文数字对比；
4. 失败的尝试与排查结论；
5. 结论：能复现到什么程度、推荐的使用方式。

## Reference

- [Pineau et al., Improving Reproducibility in Machine Learning Research (JMLR 2021, arXiv 2003.12206)](https://arxiv.org/abs/2003.12206)
- [Time-Series-Library](https://github.com/thuml/Time-Series-Library)
- [Are Transformers Effective for Time Series Forecasting? (arXiv 2205.13504)](https://arxiv.org/abs/2205.13504)

