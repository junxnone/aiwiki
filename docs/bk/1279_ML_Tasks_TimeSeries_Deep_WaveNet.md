-----

| Title     | ML Tasks TimeSeries Deep WaveNet                       |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-03T03:53:40Z`                                 |
| Updated @ | `2026-12-03T03:53:40Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1279) |

-----

# WaveNet

**WaveNet**（van den Oord et al., DeepMind,
2016）最初用于**原始音频波形生成**（语音合成），是**膨胀因果卷积**的奠基性工作。其核心思想——因果卷积、指数增长的膨胀、门控激活、残差与跳跃连接、对**离散化**的值做分类——被广泛迁移到时间序列预测、生成与异常检测（也是
TCN 的前身之一）。基础模块见
[因果卷积与膨胀卷积](1267_ML_Tasks_TimeSeries_Deep_CausalDilated.md)，近亲见
[TCN](0626_ML_Tasks_TimeSeries_Deep_TCN.md)。

## 自回归概率模型

WaveNet 把序列的联合分布分解为条件分布的乘积：

$$ p(\\mathbf x)=\\prod\_{t=1}^{T}p\\bigl(x\_t\\mid
x\_1,\\dots,x\_{t-1}\\bigr) $$

其中 $x\_t$ 为第 $t$
个采样点；每个条件分布由一个**膨胀因果卷积网络**对过去的点建模，生成时逐点采样、回填，形成自回归。训练阶段因为所有点的上下文都已知，可以**整条序列并行**计算（teacher
forcing），这是 CNN 相比 RNN 的优势；**生成阶段仍需逐点**，非常慢（后续有 Parallel WaveNet 加速）。

## 网络结构

``` mermaid
flowchart TD
    I["输入 x"] --> C0["因果卷积 1x1 嵌入"]
    C0 --> R1["残差块 膨胀 1"]
    R1 --> R2["残差块 膨胀 2"]
    R2 --> R3["残差块 膨胀 4 ... 512"]
    R1 --> S["跳跃连接 求和"]
    R2 --> S
    R3 --> S
    S --> O["ReLU 1x1 卷积 softmax"]
    O --> P["下一点的概率分布"]
```

图中：多层膨胀残差块，每层输出通过**跳跃连接**求和送到输出头。结论：深层与浅层信息**同时**参与预测，兼顾短期细节与长期依赖。

### 残差块里的门控激活

$$ \\mathbf z=\\tanh\\bigl(W\_{f}*\\mathbf
x\\bigr)\\odot\\sigma\\bigl(W\_{g}*\\mathbf x\\bigr) $$

其中：

  - $\*$：膨胀因果卷积；$W\_f$：滤波卷积核，$W\_g$：门卷积核；
  - $\\odot$：逐元素乘；$\\sigma$：sigmoid；
  - 门控类似 LSTM 的门，决定哪些特征通过，比 ReLU 在音频与时序上表现更好；
  - 输出再经 $1\\times1$ 卷积，分别送入残差支路与跳跃支路。

### 感受野

$L$ 层、核大小 2、膨胀 $1,2,4,\\dots,2^{L-1}$ 的感受野为 $2^{L}$。WaveNet 通常把
$1\\sim512$ 的膨胀循环堆叠若干次（如 3 组），总感受野数千点。

## μ-law 与分类输出

对原始音频 16 位（65536 个取值），直接做 softmax 太大。WaveNet 用 **$\\mu$-law 压扩**把取值量化到
256 级再做分类，用交叉熵训练：

$$ f(x)=\\operatorname{sign}(x)\\frac{\\ln\\bigl(1+\\mu\\lvert
x\\rvert\\bigr)}{\\ln(1+\\mu)},\\qquad \\mu=255 $$

其中 $x\\in\[-1,1\]$ 为归一化信号，$\\mu$ 控制压扩强度；先压扩再均匀量化，使小幅度区域分辨率更高。这是一种**离散
token 化**，与 Chronos 的"量化为词表"思想相同，见 [Token 化 点 token patch token 变量
token](1269_ML_Tasks_TimeSeries_Deep_Tokenization.md)。

## 用于时间序列

| 用途            | 做法                                                                                      |
| ------------- | --------------------------------------------------------------------------------------- |
| **概率预测**      | 输出分布头（如混合逻辑、高斯）而非分类，见 [分位数损失与概率输出头](1268_ML_Tasks_TimeSeries_Deep_ProbabilisticHead.md) |
| **多变量 / 协变量** | 全局条件（说话人 ID → 序列静态特征）与局部条件（时变协变量，通过 $1\\times1$ 卷积加入每层）                                 |
| **Kaggle 竞赛** | Web Traffic Forecasting 的获奖方案使用 WaveNet 风格 CNN                                          |
| **异常检测**      | 预测误差作为异常信号，见 [预测类 与 对比学习类](1304_ML_Tasks_TimeSeries_Anomaly_PredictionContrastive.md)   |
| **生成**        | 模拟传感器信号                                                                                 |

条件化的门控形式：

$$ \\mathbf z=\\tanh\\bigl(W\_f\*\\mathbf x+V\_f\*\\mathbf
y\\bigr)\\odot\\sigma\\bigl(W\_g\*\\mathbf x+V\_g\*\\mathbf y\\bigr) $$

其中 $\\mathbf y$ 为条件输入（协变量或嵌入），$V\_f,V\_g$ 为对条件的投影；条件通过加到门控的预激活项中影响每一层。

## 优缺点

| 优点              | 缺点                     |
| --------------- | ---------------------- |
| 训练可并行（相比 RNN 快） | **自回归生成慢**（逐点）         |
| 感受野大（指数增长）      | 参数/显存随感受野与通道增加         |
| 对原始高频信号有效       | 对低频、小数据的普通业务序列未必优于简单模型 |
| 因果性天然           | 感受野有固定上限               |
| 支持条件化与概率输出      | 实现比 TCN 稍复杂            |

## 代码

``` python
import torch, torch.nn as nn

class ResBlock(nn.Module):
    def __init__(self, ch, k, dilation, cond_ch=0):
        super().__init__()
        self.pad = (k - 1) * dilation
        self.f = nn.Conv1d(ch, ch, k, dilation=dilation)
        self.g = nn.Conv1d(ch, ch, k, dilation=dilation)
        self.cf = nn.Conv1d(cond_ch, ch, 1) if cond_ch else None
        self.cg = nn.Conv1d(cond_ch, ch, 1) if cond_ch else None
        self.res, self.skip = nn.Conv1d(ch, ch, 1), nn.Conv1d(ch, ch, 1)
    def forward(self, x, cond=None):
        xp = nn.functional.pad(x, (self.pad, 0))                 # 因果：仅左补零
        f, g = self.f(xp), self.g(xp)
        if self.cf is not None: f, g = f + self.cf(cond), g + self.cg(cond)
        z = torch.tanh(f) * torch.sigmoid(g)                     # 门控激活
        return x + self.res(z), self.skip(z)

class WaveNet(nn.Module):
    def __init__(self, cin=1, ch=32, k=2, dilations=(1, 2, 4, 8, 16, 32, 64, 128) * 2, horizon=24, cond_ch=0):
        super().__init__()
        self.inp = nn.Conv1d(cin, ch, 1)
        self.blocks = nn.ModuleList([ResBlock(ch, k, d, cond_ch) for d in dilations])
        self.head = nn.Sequential(nn.ReLU(), nn.Conv1d(ch, ch, 1), nn.ReLU(), nn.Conv1d(ch, horizon, 1))
    def forward(self, x, cond=None):                              # x: (B, cin, T)
        h, skips = self.inp(x), 0
        for b in self.blocks:
            h, s = b(h, cond); skips = skips + s
        return self.head(skips)[:, :, -1]                         # (B, horizon)
```

## 实务建议

1.  业务序列预测通常直接用 TCN 或 patch 模型，WaveNet 适合**高频、复杂波形**；
2.  感受野要覆盖主要周期，见
    [回看窗口长度的选择](1271_ML_Tasks_TimeSeries_Deep_LookbackWindow.md)；
3.  输入先归一化，见 [归一化 RevIN](1229_ML_Tasks_TimeSeries_Data_RevIN.md)；
4.  与 LSTM/Transformer 比较请在同等预算下，见 [复杂度对比 RNN CNN 注意力
    SSM](1272_ML_Tasks_TimeSeries_Deep_Complexity.md)。

## Reference

  - [van den Oord et al., WaveNet: A Generative Model for Raw Audio
    (2016, arXiv 1609.03499)](https://arxiv.org/abs/1609.03499)
  - [Borovykh, Bohte, Oosterlee, Conditional Time Series Forecasting
    with Convolutional Neural Networks (2017,
    arXiv 1703.04691)](https://arxiv.org/abs/1703.04691)
  - [van den Oord et al., Parallel WaveNet (ICML 2018,
    arXiv 1711.10433)](https://arxiv.org/abs/1711.10433)
