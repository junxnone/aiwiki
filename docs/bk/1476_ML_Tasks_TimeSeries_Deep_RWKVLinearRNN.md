-----

| Title     | ML Tasks TimeSeries Deep RWKVLinearRNN                 |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T04:49:34Z`                                 |
| Updated @ | `2026-12-05T04:49:34Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1476) |

-----

# RWKV 与线性 RNN 预测

**线性 RNN** 去掉状态更新里的非线性依赖，使循环可以**并行训练**（像 Transformer）而**推理 $O(1)$**（像
RNN）。**RWKV** 是其中的代表：用 **WKV 机制**（带可学习衰减的加权键值累积）替代注意力，训练时并行、推理时按 RNN
逐步更新。**LRU、S5、Mamba、xLSTM** 都属于这一大家族，见 [LM 前沿
RWKV](1173_LM_Frontier_RWKV.md)、[S5 与
LRU](1284_ML_Tasks_TimeSeries_Deep_S5LRU.md)。

## WKV 机制

简化形式（单通道、省略数值稳定化）：

$$
\\mathrm{wkv}*t=\\frac{\\sum*{i\<t}e^{-(t-1-i)w+k\_i},v\_i+e^{u+k\_t}v\_t}{\\sum\_{i\<t}e^{-(t-1-i)w+k\_i}+e^{u+k\_t}}
$$

其中：

  - $k\_i,v\_i$：第 $i$ 步的键与值；$w\\ge 0$：**可学习的衰减率**，距离越远权重按指数衰减
  - $u$：当前 token 的额外奖励项；分子分母都可以递推更新，因此推理时每步只需保存常数大小的状态
  - 与注意力不同，这里没有 $\\mathrm{softmax}$ 的全局两两交互，所以是**线性**复杂度

## 线性 RNN 的家族对比

| 模型      | 状态更新            | 要点                                                            |
| ------- | --------------- | ------------------------------------------------------------- |
| LRU     | 对角复数线性递推        | 极简，稳定初始化，见 [S5 与 LRU](1284_ML_Tasks_TimeSeries_Deep_S5LRU.md) |
| S4 / S5 | 结构化连续 SSM 离散化   | 长程依赖，见 [S4](0642_ML_Tasks_TimeSeries_Deep_S4.md)              |
| Mamba   | **输入相关**（选择性）参数 | 内容感知，见 [Mamba](0643_ML_Tasks_TimeSeries_Deep_Mamba.md)        |
| RWKV    | WKV 指数衰减        | 类注意力的写法                                                       |
| xLSTM   | 指数门控与矩阵记忆       | 见 [xLSTM 与时序](1455_ML_Tasks_TimeSeries_Deep_xLSTM.md)         |

## 在时序预测中的实践

  - 研究（如 RWKV-TS）把 RWKV 用于时序预测与分类，主张**线性复杂度下的竞争力与低显存**。
  - 这类模型的价值主要是**效率与长上下文**；精度是否领先取决于是否做了 patch 化、归一化与回看窗口调优，见 [SSM 与
    Transformer 的取舍](1285_ML_Tasks_TimeSeries_Deep_SSMvsTransformer.md)。
  - 部署侧：常数大小的状态使其适合
    [流式推理](1327_ML_Tasks_TimeSeries_Engineering_EdgeStreaming.md)。

## Reference

  - Peng et al., *RWKV: Reinventing RNNs for the Transformer Era*, EMNLP
    Findings 2023
  - Hou & Yu, *RWKV-TS: Beyond Traditional Recurrent Neural Network for
    Time Series Tasks*, 2024
  - Orvieto et al., *Resurrecting Recurrent Neural Networks for Long
    Sequences (LRU)*, ICML 2023
