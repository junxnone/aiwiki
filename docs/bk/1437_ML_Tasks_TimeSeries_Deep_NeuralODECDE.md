-----

| Title     | ML Tasks TimeSeries Deep NeuralODECDE                  |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T04:42:05Z`                                 |
| Updated @ | `2026-12-05T04:42:05Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1437) |

-----

# Neural ODE 与 Neural CDE

真实世界的时间序列常常**不规则采样、带缺失**，而 RNN 默认等间隔离散步。**Neural ODE**
把隐状态的演化写成由神经网络参数化的**常微分方程**，**Neural
CDE** 则进一步用**受控微分方程**让隐状态被观测序列"驱动"，是连续时间版本的
RNN。它们天然支持任意时间戳，但训练较慢、对步长与求解器较敏感。不规则采样的更多讨论见
[SSM 的不规则采样](1284_ML_Tasks_TimeSeries_Deep_S5LRU.md)。

## Neural ODE

$$ \\frac{dh(t)}{dt}=f\_\\theta\\bigl(h(t),t\\bigr),\\qquad
h(t\_1)=h(t\_0)+\\int\_{t\_0}^{t\_1}f\_\\theta(h(s),s),ds $$

其中：

  - $h(t)$：连续时间隐状态；$f\_\\theta$：神经网络给出的"变化率"
  - 积分由 ODE 求解器（Dopri5 等）数值完成；反向传播可用**伴随方法**，内存为 $O(1)$
  - **ODE-RNN / Latent ODE**：在两次观测之间用 ODE 演化隐状态，遇到观测时用 RNN 单元更新

## Neural CDE

$$ dz\_t=f\_\\theta(z\_t),dX\_t,\\qquad
z\_t=z\_0+\\int\_{0}^{t}f\_\\theta(z\_s),dX\_s $$

其中：

  - $X\_t$：对离散观测做插值（常用三次样条）得到的连续路径
  - $f\_\\theta(z\_t)$：输出一个矩阵，与路径增量 $dX\_t$ 相乘，使状态随**输入路径**变化
  - 观测一到，状态就被"驱动"更新，因此能在不规则、缺失数据上直接工作

## 对比

| 模型                   | 连续时间   | 处理新观测        | 典型用途     |
| -------------------- | ------ | ------------ | -------- |
| RNN/LSTM             | 否（离散步） | 逐步输入         | 规则采样     |
| Neural ODE / ODE-RNN | 是      | 在观测点用 RNN 更新 | 稀疏临床、插补  |
| Neural CDE           | 是      | 路径驱动，无需单独更新  | 不规则分类/预测 |

局限：每次前向需要多次函数评估，训练慢；对 stiff 动力学需要自适应求解器。

## Reference

  - Chen et al., *Neural Ordinary Differential Equations*, NeurIPS 2018
  - Rubanova, Chen & Duvenaud, *Latent ODEs for Irregularly-Sampled Time
    Series*, NeurIPS 2019
  - Kidger et al., *Neural Controlled Differential Equations for
    Irregular Time Series*, NeurIPS 2020
