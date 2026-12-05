-----

| Title     | ML Tasks TimeSeries Spatiotemporal NeuralPointProcess  |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T05:20:50Z`                                 |
| Updated @ | `2026-12-05T05:20:50Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1581) |

-----

# 神经点过程

经典 [Hawkes 过程](1580_ML_Tasks_TimeSeries_Spatiotemporal_Hawkes.md)
的激励核是**手工设定的参数形式**，且**只能表示激励**。**神经点过程**用神经网络（RNN、Transformer、神经
ODE）**从事件序列中学习强度函数**，能表达**抑制、复杂的长程依赖**以及**事件类型与标记**之间的交互，已成为事件序列建模的主流。代表模型有
**RMTPP、Neural Hawkes Process、THP（Transformer Hawkes）、SAHP、IFL**。

## 基本框架

事件序列 ${(t\_i,k\_i)}$：时间 $t\_i$ 与类型 $k\_i$。模型把历史编码为隐状态
$h\_i$，再给出**下一事件的时间与类型分布**：

$$ \\lambda\_k(t\\mid\\mathcal{H}*t)=f\_k\\bigl(h(t)\\bigr)\\ \\
\\text{(强度)};\\qquad \\log
L=\\sum*{i=1}^{N}\\log\\lambda\_{k\_i}(t\_i)-\\int\_0^{T}\\sum\_{k=1}^{K}\\lambda\_k(t),dt
$$

其中：

  - $\\lambda\_k(t)$：类型 $k$ 在时刻 $t$
    的条件强度；$h(t)$：由历史事件编码得到、**随时间连续演化**的隐状态
  - 对数似然的第二项是**积分项（补偿项）**，保证强度总量与观测事件数一致；这一项通常是计算难点
  - $f\_k$：通常用 softplus
    保证强度非负：$\\lambda\_k=\\mathrm{softplus}(w\_k^{\\top}h+b\_k)$

## 主要模型

| 模型                       | 编码器                       | 强度/分布的设计                                                                   | 特点                                                              |
| ------------------------ | ------------------------- | -------------------------------------------------------------------------- | --------------------------------------------------------------- |
| RMTPP                    | RNN                       | 指数形式的强度（解析积分），时间 + 标记联合                                                    | 简单，积分有闭式                                                        |
| Neural Hawkes（连续时间 LSTM） | 连续时间 LSTM：状态在事件之间**指数衰减** | 可表示抑制与更复杂依赖                                                                | 需数值积分                                                           |
| THP / SAHP               | Transformer 自注意力          | 自注意力 + 时间编码                                                                | 并行、长依赖，见 [时间嵌入](1445_ML_Tasks_TimeSeries_Deep_TimeEmbedding.md) |
| IFL / 强度无关方法             | 直接对**间隔时间**建模（如混合对数正态）    | 避免积分，可解析采样与似然                                                              | 灵活、易训练                                                          |
| 神经 ODE/SDE 点过程           | 连续时间隐状态方程                 | 见 [Neural ODE 与 Neural CDE](1437_ML_Tasks_TimeSeries_Deep_NeuralODECDE.md) | 表达强，计算重                                                         |

## 训练与评估

1.  **积分项**：用蒙特卡洛采样近似，或选用有闭式积分的参数形式（RMTPP）、或**强度无关**方法绕开。
2.  **评估指标**：测试集对数似然、**下一事件类型准确率**、**下一事件时间预测 MAE/RMSE**；概率评估见
    [CRPS](1293_ML_Tasks_TimeSeries_Generative_CRPS.md)。
3.  **拟合优度**：同 Hawkes，用**时间重标定**检验残差是否近似单位指数分布，见 [Hawkes
    过程](1580_ML_Tasks_TimeSeries_Spatiotemporal_Hawkes.md)。
4.  基线：**一定要和调好的 Hawkes、简单的泊松/频率基线对比**，复杂模型并不总是更好。

## 实践

1.  序列很长时，Transformer 的注意力需截断窗口；事件类型很多时用嵌入。
2.  外生协变量与时间周期（日内节律）需要显式加入，否则被误当作自激励，见
    [协变量支持](1296_ML_Tasks_TimeSeries_Foundation_Covariates.md)。
3.  下游任务见
    [事件序列预测](1582_ML_Tasks_TimeSeries_Spatiotemporal_EventSequence.md)；时序基础模型如何处理事件数据见
    [基础模型总览](0608_ML_Tasks_TimeSeries_Foundation.md)。

## Reference

  - Du et al., *Recurrent Marked Temporal Point Processes (RMTPP)*, KDD
    2016
  - Mei & Eisner, *The Neural Hawkes Process: A Neurally Self-Modulating
    Multivariate Point Process*, NeurIPS 2017
  - Zuo et al., *Transformer Hawkes Process*, ICML 2020
  - Shchur, Biloš & Günnemann, *Intensity-Free Learning of Temporal
    Point Processes*, ICLR 2020
