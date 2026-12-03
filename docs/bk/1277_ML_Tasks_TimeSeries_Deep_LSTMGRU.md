-----

| Title     | ML Tasks TimeSeries Deep LSTMGRU                       |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-03T03:53:30Z`                                 |
| Updated @ | `2026-12-03T03:53:30Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1277) |

-----

# LSTM 与 GRU 预测基线

在 Transformer 流行之前，**LSTM / GRU**
是时间序列深度学习的主力。今天它们仍是**必备的神经网络基线**：实现简单、参数少、推理状态小、对短中序列表现稳健，并且是
DeepAR 等概率模型的骨架。很多"新模型比 LSTM 好"的论文，其 LSTM 基线其实没调好——**正确地实现与调优 LSTM
基线**本身就是一门学问。RNN 基础见 [循环神经网络](0618_ML_Op_Recurrent.md)，DeepAR 见
[DeepAR](0625_ML_Tasks_TimeSeries_Deep_DeepAR.md)。

## 结构

**LSTM**（Hochreiter & Schmidhuber, 1997）用**门控**缓解梯度消失：

$$ \\begin{aligned} \\mathbf f\_t&=\\sigma(W\_f\[\\mathbf
h\_{t-1},\\mathbf x\_t\]+\\mathbf b\_f),\\quad \\mathbf
i\_t=\\sigma(W\_i\[\\mathbf h\_{t-1},\\mathbf x\_t\]+\\mathbf
b\_i),\\quad \\mathbf o\_t=\\sigma(W\_o\[\\mathbf h\_{t-1},\\mathbf
x\_t\]+\\mathbf b\_o)\\ \\tilde{\\mathbf c}*t&=\\tanh(W\_c\[\\mathbf
h*{t-1},\\mathbf x\_t\]+\\mathbf b\_c),\\quad \\mathbf c\_t=\\mathbf
f\_t\\odot\\mathbf c\_{t-1}+\\mathbf i\_t\\odot\\tilde{\\mathbf
c}\_t,\\quad \\mathbf h\_t=\\mathbf o\_t\\odot\\tanh(\\mathbf c\_t)
\\end{aligned} $$

其中：

  - $\\mathbf x\_t$：时刻 $t$ 的输入；$\\mathbf h\_t$：隐状态（输出）；$\\mathbf
    c\_t$：**细胞状态**（长期记忆）；
  - $\\mathbf f\_t,\\mathbf i\_t,\\mathbf o\_t$：**遗忘门、输入门、输出门**，取值在
    $(0,1)$；
  - $\\odot$：逐元素乘；$\\sigma$：sigmoid；
  - 细胞状态通过**加法**更新（$\\mathbf f\_t\\odot\\mathbf
    c\_{t-1}+\\dots$），梯度可沿细胞状态较稳定地回传，缓解梯度消失。

**GRU**（Cho et al., 2014）把遗忘门与输入门合并为**更新门**，并省去独立的细胞状态：参数约少
25%，速度更快，精度常与 LSTM 相近。

| 项   | LSTM                    | GRU          |
| --- | ----------------------- | ------------ |
| 门数  | 3（遗忘、输入、输出）             | 2（更新、重置）     |
| 状态  | $\\mathbf h,\\mathbf c$ | $\\mathbf h$ |
| 参数量 | 较多                      | 约少 25%       |
| 速度  | 较慢                      | 较快           |
| 长依赖 | 略强                      | 相近           |

## 用于预测的三种用法

``` mermaid
flowchart TD
    A["序列到向量 再 MLP 输出 H 步"] --> O["多输出 MIMO"]
    B["编码器 解码器 Seq2Seq"] --> O2["自回归解码 或 一次解码"]
    C["逐步自回归 每步预测下一点"] --> O3["递归 DeepAR 风格"]
```

图中：三种范式分别对应不同的多步策略。结论：**编码最后隐状态 + 线性/MLP 头一次输出 $H$ 步**最简单稳健，是基线首选。

| 范式                      | 做法                                  | 优缺点                                                                            |
| ----------------------- | ----------------------------------- | ------------------------------------------------------------------------------ |
| **Encoder + 线性头（MIMO）** | LSTM 编码回看窗口，最后隐状态 → 全连接 → $H$ 步     | 简单，无误差累积，**推荐基线**                                                              |
| **Seq2Seq**             | 编码器-解码器，解码器自回归                      | 灵活，有曝光偏差（teacher forcing）                                                      |
| **自回归 + 分布头（DeepAR）**   | 每步输入上一步值，输出分布参数；训练时 teacher forcing | 概率预测、多序列共享，见 [分位数损失与概率输出头](1268_ML_Tasks_TimeSeries_Deep_ProbabilisticHead.md) |

多步策略的对比见 [滑窗与多步预测策略](1252_ML_Tasks_TimeSeries_ML_Multistep.md)。

## 如何调出一个像样的基线

| 项       | 建议                                                                                                                                  |
| ------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| **归一化** | 每条序列/窗口归一化（z-score、RevIN），否则 LSTM 极易训练失败，见 [归一化 RevIN](1229_ML_Tasks_TimeSeries_Data_RevIN.md)                                      |
| 输入特征    | 加入日历、协变量、静态特征嵌入                                                                                                                     |
| 隐藏维度    | 64~~256；层数 1~~2（更深未必更好）                                                                                                             |
| dropout | 0.1\~0.3（层间/循环 dropout）                                                                                                             |
| 优化器     | AdamW，$10^{-3}$，梯度裁剪 1.0，见 [学习率调度与早停](1275_ML_Tasks_TimeSeries_Deep_LRScheduleEarlyStop.md)                                         |
| 回看窗口    | 与周期匹配；过长梯度难传，见 [回看窗口长度的选择](1271_ML_Tasks_TimeSeries_Deep_LookbackWindow.md)                                                         |
| 损失      | MSE / MAE / pinball / NLL                                                                                                           |
| 初始化     | 遗忘门偏置初始化为 1，帮助早期保留记忆                                                                                                                |
| 多种子     | 5 次均值，报告方差                                                                                                                          |
| 超参数     | 与对比模型同等预算搜索，见 [超参数搜索与 Optuna](1276_ML_Tasks_TimeSeries_Deep_HPOOptuna.md)、[消融实验与超参数公平比较](1318_ML_Tasks_TimeSeries_Eval_Ablation.md) |

## 局限

  - **训练不能沿时间并行**，长序列慢，见 [复杂度对比 RNN CNN 注意力
    SSM](1272_ML_Tasks_TimeSeries_Deep_Complexity.md)；
  - 长依赖仍有衰减，周期很长（如年季节的日数据）难以直接捕获；
  - 在 LTSF 基准上常不如线性模型与 patch Transformer，见 [MLP 与 Transformer
    之争](1281_ML_Tasks_TimeSeries_Deep_MLPvsTransformer.md)；
  - 自回归解码有**曝光偏差**与误差累积；
  - 对未归一化的、尺度差异大的数据敏感。

## 代码

``` python
import torch, torch.nn as nn

class LSTMForecaster(nn.Module):
    def __init__(self, n_in, hidden=128, layers=2, horizon=24, dropout=0.2):
        super().__init__()
        self.rnn = nn.LSTM(n_in, hidden, layers, batch_first=True, dropout=dropout)
        self.head = nn.Sequential(nn.Linear(hidden, hidden), nn.ReLU(), nn.Linear(hidden, horizon))
    def forward(self, x):                           # x: (B, L, n_in)
        mu = x[:, :, :1].mean(1, keepdim=True)      # 实例归一化（简版 RevIN）
        sd = x[:, :, :1].std(1, keepdim=True) + 1e-5
        xn = x.clone(); xn[:, :, :1] = (x[:, :, :1] - mu) / sd
        out, _ = self.rnn(xn)
        y = self.head(out[:, -1])                   # 最后时刻隐状态 → H 步
        return y * sd.squeeze(-1) + mu.squeeze(-1)  # 反归一化

model = LSTMForecaster(n_in=1)
```

## 实务建议

1.  做基线时**至少**包含：季节朴素、线性模型、LSTM/GRU（正确归一化）、再上复杂模型，见 [朴素 季节朴素
    漂移基线](1233_ML_Tasks_TimeSeries_Classical_Baselines.md)；
2.  序列短且数据少时，GRU 比 LSTM 更不易过拟合，见
    [小数据与过拟合](1273_ML_Tasks_TimeSeries_Deep_SmallData.md)；
3.  需要概率输出时用 DeepAR 式分布头；
4.  在线/流式推理，LSTM 状态小、每步恒定成本，适合边缘端，见
    [边缘端与流式推理](1327_ML_Tasks_TimeSeries_Engineering_EdgeStreaming.md)；
5.  混合：统计模型 + RNN，见 [ES-RNN
    统计与深度混合](1278_ML_Tasks_TimeSeries_Deep_ESRNN.md)。

## Reference

  - [Hochreiter & Schmidhuber, Long Short-Term Memory (Neural
    Computation, 1997)](https://doi.org/10.1162/neco.1997.9.8.1735)
  - [Cho et al., Learning Phrase Representations using RNN
    Encoder-Decoder for Statistical Machine Translation (EMNLP 2014,
    arXiv 1406.1078)](https://arxiv.org/abs/1406.1078)
  - [Hewamalage, Bergmeir, Bandara, Recurrent Neural Networks for Time
    Series Forecasting: Current status and future directions (IJF, 2021,
    arXiv 1909.00590)](https://arxiv.org/abs/1909.00590)
  - [Salinas et al., DeepAR (IJF, 2020,
    arXiv 1704.04110)](https://arxiv.org/abs/1704.04110)
