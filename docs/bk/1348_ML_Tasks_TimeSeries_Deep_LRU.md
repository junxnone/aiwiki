-----

| Title     | ML Tasks TimeSeries Deep LRU                           |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-04T03:46:42Z`                                 |
| Updated @ | `2026-12-04T03:46:42Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1348) |

-----

# LRU 线性循环单元

[S5 与 LRU](1284_ML_Tasks_TimeSeries_Deep_S5LRU.md) 把 S5 与 LRU
放在一起介绍。本文专讲 **LRU（Linear Recurrent
Unit）**：它回答一个简洁而深刻的问题——**状态空间模型（S4、S5）的成功，究竟来自复杂的
HiPPO 结构，还是来自"线性循环 + 良好的参数化与初始化"？**Orvieto 等（2023）通过一系列消融，从最普通的线性 RNN
出发，一步步加入对角化、复数、稳定指数参数化、环形初始化与输入归一化，最终**匹配 S4/S5 在长序列基准上的性能**。理解
LRU 就理解了 SSM 类模型的本质。

## 从线性 RNN 出发

最朴素的循环层 $\\mathbf x\_k=\\sigma(W\\mathbf x\_{k-1}+U\\mathbf u\_k)$
难以训练长依赖（梯度消失/爆炸）。**去掉非线性**后：

$$ \\mathbf x\_k=\\Lambda,\\mathbf x\_{k-1}+B,\\mathbf u\_k,\\qquad
\\mathbf y\_k=\\text{Re}(C,\\mathbf x\_k)+D,\\mathbf u\_k $$

其中：

  - $\\mathbf x\_k\\in\\mathbb C^{N}$：隐状态；$\\mathbf u\_k$：输入；$\\mathbf
    y\_k$：输出；
  - $\\Lambda$：状态转移矩阵（见下，取对角）；$B,C,D$：可学习投影；
  - 线性递归的好处：**可展开成卷积/可并行扫描**，训练可并行；**状态传播可解析分析**：$\\mathbf
    x\_k=\\sum\_{j\\le k}\\Lambda^{k-j}B\\mathbf u\_j$。

长依赖的关键是 $\\Lambda^{m}$ 在大 $m$ 时既不爆炸也不过快消失——所以\*\*$\\Lambda$
的特征值要稳定地接近单位圆\*\*。

## LRU 的五个设计步骤

``` mermaid
flowchart LR
    A["线性 RNN 去掉 非线性 非线性放在层间"] --> B["对角化 Lambda 为对角 N 个特征值"]
    B --> C["复数特征值 能表示 振荡"]
    C --> D["稳定指数参数化 模长小于 1"]
    D --> E["环形初始化 模长在 r_min 到 r_max"]
    E --> F["输入归一化 gamma 抑制方差爆炸"]
```

图中：LRU 的五个递进步骤，每一步都对应一个让线性 RNN 可训练的关键因素。结论：**不需要 HiPPO**，这五项即可达到 S4 水平。

### 1\. 对角化

对任何可对角化矩阵
$\\Lambda=P,\\text{diag}(\\lambda\_1,\\dots,\\lambda\_N)P^{-1}$，换基后状态各分量**独立演化**。所以直接让
$\\Lambda$ 为对角阵（在复数域），不损失表达能力（可吸收到 $B,C$ 中），而每步计算降为 $O(N)$。

### 2\. 复数特征值

实对角阵只能表示指数衰减/增长；**复特征值** $\\lambda=\\lvert\\lambda\\rvert e^{i\\theta}$
同时表示**衰减速率 $\\lvert\\lambda\\rvert$** 与**振荡频率
$\\theta$**，这是建模周期性的必要条件。输出取实部。

### 3\. 稳定指数参数化

要求 $\\lvert\\lambda\_j\\rvert\<1$。直接约束困难，LRU 用：

$$ \\lambda\_j=\\exp\\bigl(-e^{\\nu\_j}+i,\\theta\_j\\bigr),\\qquad
\\lvert\\lambda\_j\\rvert=\\exp\\bigl(-e^{\\nu\_j}\\bigr)\\in(0,1) $$

其中 $\\nu\_j\\in\\mathbb R$ 控制衰减（可无约束优化），$\\theta\_j$
控制相位；**任意参数值都保证稳定**。双重指数还让梯度在
$\\lvert\\lambda\\rvert\\to1$（长记忆）附近有较好缩放。

### 4\. 环形初始化

把特征值初始化在单位圆内的**环带**上：模长从 $\[r\_{\\min},r\_{\\max}\]$ 内均匀采样（常
$0.9\\sim0.999$），相位在 $\[0,2\\pi)$（或 $\[0,\\pi/10\]$ 用于需要平滑的任务）：

$$
\\nu\_j=\\ln\\Bigl(-\\tfrac12\\ln\\bigl(u\_1(r\_{\\max}^2-r\_{\\min}^2)+r\_{\\min}^2\\bigr)\\Bigr),\\qquad
\\theta\_j=2\\pi u\_2,\\quad u\_1,u\_2\\sim\\mathcal U(0,1) $$

其中 $u\_1,u\_2$ 为均匀随机数；该式使 $\\lvert\\lambda\\rvert^2$ 在
$\[r\_{\\min}^2,r\_{\\max}^2\]$ 上均匀分布。**初始化使不同状态覆盖从短到长的记忆尺度**，是长序列任务（如
Path-X）能训练起来的关键。

### 5\. 输入归一化

当 $\\lvert\\lambda\\rvert\\to1$ 时，线性递归会累加许多输入，状态方差随
$1/(1-\\lvert\\lambda\\rvert^2)$ 增长。LRU 引入归一化因子：

$$ \\mathbf x\_k=\\Lambda\\mathbf x\_{k-1}+\\Gamma,B,\\mathbf
u\_k,\\qquad \\Gamma=\\text{diag}(\\gamma\_j),\\quad
\\gamma\_j=\\sqrt{1-\\lvert\\lambda\_j\\rvert^{2}} $$

其中 $\\Gamma$ 使稳态状态方差与 $\\lvert\\lambda\\rvert$ 无关（对白噪声输入）。这一项缓解了接近 1
的特征值带来的尺度问题，对性能提升显著。

## 完整块结构

一个 LRU 层 = 线性循环 + **非线性在层间**：

| 组成               | 作用         |
| ---------------- | ---------- |
| LRU 线性循环         | 时间混合，保留长依赖 |
| 门控线性单元（GLU）或 MLP | 通道混合与非线性   |
| LayerNorm / 残差   | 稳定深层训练     |
| 双向（可选）           | 对非因果任务使用   |

表后说明：循环内部没有非线性，非线性由层之间的 MLP/GLU 提供；这与 Transformer 的"注意力 + MLP"层结构类似。

## 与 S4、S5、Mamba 的关系

| 模型                                              | 转移矩阵             | 初始化                | 是否输入依赖     | 计算        |
| ----------------------------------------------- | ---------------- | ------------------ | ---------- | --------- |
| S4                                              | NPLR 结构（正规 + 低秩） | **HiPPO**          | 否          | FFT 卷积    |
| [S5](1284_ML_Tasks_TimeSeries_Deep_S5LRU.md)    | 对角（HiPPO 对角化后）   | HiPPO              | 否          | 并行扫描，MIMO |
| **LRU**                                         | **对角（复）+ 稳定参数化** | **环形初始化（无 HiPPO）** | 否          | 并行扫描      |
| [Mamba](0643_ML_Tasks_TimeSeries_Deep_Mamba.md) | 对角               | 类 HiPPO            | **是**（选择性） | 硬件感知扫描    |

结论：LRU 把 SSM 的"魔法"还原为线性 RNN 的**数值稳定性问题**；Mamba
则在此基础上加入**输入依赖**以提高内容选择能力。

## 在时间序列中的意义

1.  **超长依赖**：对序列长度上万的信号分类/预测，线性循环 + 并行训练是可行的；
2.  **不规则采样**：特征值可以随时间间隔 $\\Delta t$ 幂次变化 $\\lambda^{\\Delta t}$，自然处理，见
    [缺失值与不规则采样](1224_ML_Tasks_TimeSeries_Data_Missing.md)；
3.  **流式推理**：每步 $O(N)$ 常数成本与常数状态，见
    [边缘端与流式推理](1327_ML_Tasks_TimeSeries_Engineering_EdgeStreaming.md)；
4.  **骨架选择**：与 Transformer 的取舍见 [SSM 与 Transformer
    的取舍](1285_ML_Tasks_TimeSeries_Deep_SSMvsTransformer.md)；
5.  对**中短回看窗口的 LTSF 任务**，LRU/SSM 通常**没有压倒性优势**，线性与 patch 模型已够强，见 [MLP 与
    Transformer 之争](1281_ML_Tasks_TimeSeries_Deep_MLPvsTransformer.md)。

## 局限

  - **非输入依赖**：对"需要依据内容选择性记忆/遗忘"的任务不如选择性 SSM；
  - 复数运算在某些硬件/框架上支持不佳，需要用实数对表示；
  - 并行扫描的高效实现依赖定制 kernel；
  - 参数 $r\_{\\min},r\_{\\max}$ 与相位范围需要根据任务（周期性强弱）选择。

## 实务建议

1.  想理解 SSM，先读 LRU：它的设计每一步都有清晰动机；
2.  做时序实验时，把 LRU 层作为"线性 RNN 基线"，与 Mamba、S5 对比时**对齐参数量**，见
    [消融实验与超参数公平比较](1318_ML_Tasks_TimeSeries_Eval_Ablation.md)；
3.  输入先做实例归一化，见 [归一化 RevIN](1229_ML_Tasks_TimeSeries_Data_RevIN.md)。

## Reference

  - [Orvieto et al., Resurrecting Recurrent Neural Networks for Long
    Sequences (ICML 2023,
    arXiv 2303.06349)](https://arxiv.org/abs/2303.06349)
  - [Gu, Goel, Ré, Efficiently Modeling Long Sequences with Structured
    State Spaces (ICLR 2022,
    arXiv 2111.00396)](https://arxiv.org/abs/2111.00396)
  - [Smith, Warrington, Linderman, Simplified State Space Layers for
    Sequence Modeling (ICLR 2023,
    arXiv 2208.04933)](https://arxiv.org/abs/2208.04933)
  - [Gu & Dao, Mamba (2023,
    arXiv 2312.00752)](https://arxiv.org/abs/2312.00752)
