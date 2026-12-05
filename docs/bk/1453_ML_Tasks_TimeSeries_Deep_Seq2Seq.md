-----

| Title     | ML Tasks TimeSeries Deep Seq2Seq                       |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T04:45:07Z`                                 |
| Updated @ | `2026-12-05T04:45:07Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1453) |

-----

# 编码器解码器与 Seq2Seq

**Seq2Seq（序列到序列）**用**编码器**把历史窗口压缩成上下文表示，再由**解码器**逐步或一次性生成未来序列。它是 DeepAR
之前深度时序预测的基本框架，也是 Transformer 预测模型（Informer
等）的骨架：只要输入长度与输出长度不同，就会用到编码器—解码器结构。

## 结构

$$ c=\\mathrm{Enc}(x\_{t-L+1:t}),\\qquad \\hat
y\_{t+h}=\\mathrm{Dec}\\bigl(c,\\ \\hat y\_{t+h-1},\\ z\_{t+h}\\bigr) $$

其中：

  - $x\_{t-L+1:t}$：长度为 $L$ 的历史窗口；$c$：编码得到的上下文（RNN 末态，或 Transformer
    的全部隐藏状态）
  - $\\hat y\_{t+h-1}$：上一步预测（自回归）或为空（非自回归）
  - $z\_{t+h}$：已知的未来协变量（日历、价格、促销），解码器需要它们

## 解码方式

| 方式                | 说明              | 取舍                                                                          |
| ----------------- | --------------- | --------------------------------------------------------------------------- |
| 自回归解码             | 每步依赖上一步输出       | 灵活、可采样；误差累积、推理慢                                                             |
| 一次性（多输出）解码        | 解码器同时输出 $H$ 步   | 快、无误差累积                                                                     |
| 注意力解码             | 每个输出步关注编码器的所有位置 | 缓解"单一向量瓶颈"，长序列更好                                                            |
| 带 teacher forcing | 训练时喂真值          | 稳定但有暴露偏差，见 [多步预测的训练目标](1448_ML_Tasks_TimeSeries_Deep_MultiStepObjective.md) |

## 与时序模型的关系

  - **MQRNN / MQCNN**：编码器一次给出上下文，多个分位数解码器并行输出（多地平线分位数预测）。
  - **TFT**：LSTM 编码器—解码器加可解释注意力，显式区分静态、历史、已知未来三类输入，见
    [TFT](0634_ML_Tasks_TimeSeries_Deep_TFT.md)。
  - **Informer**：一次性生成式解码器，避免逐步解码，见
    [Informer](0635_ML_Tasks_TimeSeries_Deep_Informer.md)。

## Reference

  - Sutskever, Vinyals & Le, *Sequence to Sequence Learning with Neural
    Networks*, NeurIPS 2014
  - Bahdanau, Cho & Bengio, *Neural Machine Translation by Jointly
    Learning to Align and Translate*, ICLR 2015
  - Wen et al., *A Multi-Horizon Quantile Recurrent Forecaster*, 2017
