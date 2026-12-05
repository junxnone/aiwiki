-----

| Title     | ML Tasks TimeSeries Spatiotemporal ConvLSTMPredRNN     |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T05:19:03Z`                                 |
| Updated @ | `2026-12-05T05:19:03Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1575) |

-----

# ConvLSTM 与 PredRNN

**ConvLSTM** 把 LSTM
里的**全连接换成卷积**，使记忆单元保留**空间结构**，用于**降水临近预报**等网格化时空预测。**PredRNN**
系列在此基础上指出：ConvLSTM 的记忆**只沿时间传递**，层与层之间不共享；PredRNN
引入**时空记忆流**，让记忆也**沿层向上传递**，更好地捕捉复杂的时空变化。它们是**视频预测/临近预报**的经典骨架。网格数据基础见
[时空数据基础](1574_ML_Tasks_TimeSeries_Spatiotemporal_Basics.md)。

## ConvLSTM

用卷积（$\*$）代替 LSTM 门里的矩阵乘，状态是**三维张量**（通道 × 高 × 宽）：

$$ \\begin{aligned}
i\_t&=\\sigma(W\_{xi}\*X\_t+W\_{hi}\*H\_{t-1}+b\_i),\\quad
f\_t=\\sigma(W\_{xf}\*X\_t+W\_{hf}\*H\_{t-1}+b\_f)\\ C\_t&=f\_t\\odot
C\_{t-1}+i\_t\\odot\\tanh(W\_{xc}\*X\_t+W\_{hc}\*H\_{t-1}+b\_c)\\
o\_t&=\\sigma(W\_{xo}\*X\_t+W\_{ho}\*H\_{t-1}+b\_o),\\quad
H\_t=o\_t\\odot\\tanh(C\_t) \\end{aligned} $$

其中：

  - $X\_t$：时刻 $t$ 的输入帧（如雷达回波图）；$H\_t$：隐状态（特征图）；$C\_t$：记忆单元（特征图）
  - $\*$：卷积；$\\odot$：逐元素乘；$i\_t,f\_t,o\_t$：输入门、遗忘门、输出门（均为特征图）
  - 卷积核大小决定"一步可见的空间邻域"，**核越大，能捕捉的运动速度越快**

## PredRNN：时空记忆

PredRNN 的 **ST-LSTM** 在原有的时间记忆 $C\_t^{l}$ 之外增加**时空记忆
$M\_t^{l}$**，它**沿"之字形"路径**：在时刻 $t$ 自下而上穿过各层，并在下一时刻回到底层：

$$ M\_t^{l}=f'\_t\\odot M\_t^{l-1}+i'\_t\\odot g'*t,\\qquad
H\_t^{l}=o\_t\\odot\\tanh\\bigl(W*{1\\times1}\*\[C\_t^{l},\\
M\_t^{l}\]\\bigr) $$

其中：

  - $M\_t^{l}$：第 $l$ 层、时刻 $t$ 的时空记忆；底层的 $M\_t^{0}$ 取自上一时刻**顶层**的
    $M\_{t-1}^{L}$（形成之字形）
  - $f'\_t,i'\_t,g'*t$：时空记忆的遗忘门、输入门与候选；$\[\\cdot,\\cdot\]$：通道拼接，$W*{1\\times1}$：$1\\times1$
    卷积融合两种记忆
  - 效果：底层的**空间细节**可传到高层，高层的**时间语义**也可回传，缓解长期依赖下的细节丢失

## 家族对比

| 模型                  | 记忆传递                | 特点                                                                            |
| ------------------- | ------------------- | ----------------------------------------------------------------------------- |
| ConvLSTM            | 仅沿时间                | 简单，是基线                                                                        |
| PredRNN             | 时间 + 之字形时空记忆        | 视频预测、降水预报更好                                                                   |
| PredRNN++           | 因果 LSTM + 梯度高速公路    | 缓解梯度消失，更深                                                                     |
| E3D-LSTM            | 3D 卷积 + 记忆注意力       | 长程依赖                                                                          |
| SimVP、Earthformer 等 | 纯卷积/Transformer，非循环 | 并行、更快，见 [Earthformer](1576_ML_Tasks_TimeSeries_Spatiotemporal_Earthformer.md) |

## 实践

1.  **模糊与失真**：MSE 训练会让预测越往后越模糊（对降水即**低估强回波**）；可配合对抗损失或专门的加权损失、概率方法。
2.  **评估**：除 MSE/SSIM 外，降水预报用 **CSI/POD/FAR** 等分类技能分数，强回波阈值下评估。
3.  **输入帧数与外推长度**需与业务一致；自回归滚动的误差累积见
    [多步预测的训练目标](1448_ML_Tasks_TimeSeries_Deep_MultiStepObjective.md)。
4.  与图结构方法的比较：规则网格用卷积合适，不规则站点用
    [图方法](1577_ML_Tasks_TimeSeries_Spatiotemporal_TrafficGNN.md)。

## Reference

  - Shi et al., *Convolutional LSTM Network: A Machine Learning Approach
    for Precipitation Nowcasting*, NeurIPS 2015
  - Wang et al., *PredRNN: Recurrent Neural Networks for Predictive
    Learning using Spatiotemporal LSTMs*, NeurIPS 2017
  - Wang et al., *PredRNN++: Towards A Resolution of the Deep-in-Time
    Dilemma in Spatiotemporal Predictive Learning*, ICML 2018
  - Gao et al., *SimVP: Simpler yet Better Video Prediction*, CVPR 2022
