-----

| Title     | ML Tasks TimeSeries Deep HierarchicalRNN               |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T04:45:01Z`                                 |
| Updated @ | `2026-12-05T04:45:01Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1452) |

-----

# 层次 RNN 与 Clockwork RNN

普通 RNN 在每个时间步都更新全部隐状态，长序列上既慢又难以建模长依赖。**层次 RNN** 与 **Clockwork
RNN（CW-RNN）**让不同部分以**不同时间尺度**更新：高层/慢模块更新稀疏、负责长期趋势，低层/快模块每步更新、负责短期波动。这与时序"多尺度"本质一致，也是后来
[SegRNN](0666_ML_Tasks_TimeSeries_Deep_SegRNN.md) 分段循环的思想前身。

## Clockwork RNN

隐层分成 $g$ 个模块，模块 $i$ 的时钟周期为 $T\_i$（如 1、2、4、8…），仅在 $t \\bmod T\_i = 0$
时更新：

$$ h^{(i)}\_t=\\begin{cases}\\sigma\!\\bigl(W^{(i)}*h h*{t-1}^{(\\ge
i)}+W^{(i)}*x x\_t\\bigr),& t \\bmod T\_i=0\\\[2pt\] h^{(i)}*{t-1},&
\\text{否则}\\end{cases} $$

其中：

  - $h^{(i)}\_t$：第 $i$ 个模块在时刻 $t$ 的状态；$T\_i$：该模块的更新周期
  - $h^{(\\ge i)}\_{t-1}$：只接收**周期不短于自己**的模块状态（慢模块不依赖快模块的细节，快模块可读慢模块）
  - 未到更新时刻时状态**直接复制**，因此慢模块的有效序列长度被压缩为 $1/T\_i$

## 层次化变体

| 模型                       | 做法              | 收益                                                                    |
| ------------------------ | --------------- | --------------------------------------------------------------------- |
| Clockwork RNN            | 固定的多周期时钟        | 参数更少、训练更快                                                             |
| 层次 RNN（Hierarchical RNN） | 下层处理片段，上层处理片段摘要 | 缩短依赖路径                                                                |
| Dilated RNN              | 层间使用递增的跳连       | 多尺度的长依赖，见 [因果卷积与膨胀卷积](1267_ML_Tasks_TimeSeries_Deep_CausalDilated.md) |
| SegRNN                   | 分段输入，段间递归       | 长期预测上高效                                                               |

## 使用建议

先用 [LSTM 与 GRU 基线](1277_ML_Tasks_TimeSeries_Deep_LSTMGRU.md)
确认任务确实受长依赖困扰；周期结构明确（日、周）时，层次/时钟设计更自然；否则线性模型或
patch 化 Transformer 更简单。

## Reference

  - Koutník et al., *A Clockwork RNN*, ICML 2014
  - Chang et al., *Dilated Recurrent Neural Networks*, NeurIPS 2017
  - Lin et al., *SegRNN: Segment Recurrent Neural Network for Long-Term
    Time Series Forecasting*, 2023
