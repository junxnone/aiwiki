-----

| Title     | ML Tasks TimeSeries Deep CausalDilated                 |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-03T03:47:39Z`                                 |
| Updated @ | `2026-12-03T03:47:39Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1267) |

-----

# 因果卷积与膨胀卷积

时间序列预测对卷积网络提出两个特殊要求：①**不能偷看未来**——输出 $y\_t$ 只能依赖 $x\_{\\le
t}$，这是**因果卷积**；②**要看得足够远**——需要很大的感受野，而卷积核通常很小，这靠**膨胀卷积**解决。两者组合成
WaveNet、TCN 的基础模块。模型见
[TCN](0626_ML_Tasks_TimeSeries_Deep_TCN.md)、[WaveNet](1279_ML_Tasks_TimeSeries_Deep_WaveNet.md)。

## 因果卷积

普通一维卷积（居中核）会同时使用 $t$ 之前与之后的点。**因果卷积**只对**过去**做卷积：通过在**序列左侧补 $k-1$
个零**（而不是两侧对称补），使输出长度与输入相同且 $y\_t$ 只依赖
$x\_{t-k+1},\\dots,x\_t$：

$$ y\_t=\\sum\_{i=0}^{k-1}w\_i,x\_{t-i}+b $$

其中：

  - $k$：卷积核大小；$w\_i$：核权重；$b$：偏置；
  - 求和只包含 $x\_t$ 及更早的值，**没有 $x\_{t+1}$ 以后**；
  - 与"居中卷积"的区别：后者在 $t$ 两侧各取 $(k-1)/2$ 个点，会造成**未来信息泄漏**，见
    [数据泄漏与前视偏差](1227_ML_Tasks_TimeSeries_Data_Leakage.md)。

<!-- end list -->

``` mermaid
flowchart LR
    X1["x t-2"] --> Y["y t"]
    X2["x t-1"] --> Y
    X3["x t"] --> Y
    X4["x t+1 不可见"] -.-> N["未来 被屏蔽"]
```

图中：输出 $y\_t$ 只连到当前及过去输入，未来点被屏蔽。结论：因果卷积与 RNN 一样只依赖过去，但可以**并行计算**整条序列。

## 感受野与问题

$L$ 层、核大小 $k$ 的普通卷积的感受野为 $1+L(k-1)$，**随深度线性增长**。要覆盖 1000 步历史，需要上百层——太深。

## 膨胀卷积

\*\*膨胀（dilation）\*\*在核元素之间插入间隔 $d$，使核"跳着看"：

$$ y\_t=\\sum\_{i=0}^{k-1}w\_i,x\_{t-d\\cdot i}+b $$

其中 $d$ 为膨胀率：$d=1$ 退化为普通卷积；$d=2$ 表示每隔一个点取一次。

典型做法是**逐层指数增长**膨胀率 $d\_\\ell=2^{\\ell-1}$（1,2,4,8,…），此时 $L$ 层的感受野：

$$ R=1+(k-1)\\sum\_{\\ell=1}^{L}d\_\\ell=1+(k-1)\\bigl(2^{L}-1\\bigr) $$

其中：

  - $R$：感受野（模型能看到的最长历史）；
  - $k$：核大小；$L$：层数；
  - 以 $k=3$、$L=8$ 为例：$R=1+2\\times255=511$，**8 层即可看 500
    多步**，感受野随深度**指数**增长；
  - 若重复若干组（如 WaveNet 的 3 个堆叠块），再乘以块数。

| 配置                              | 感受野    | 说明           |
| ------------------------------- | ------ | ------------ |
| 普通卷积，$k=3$，8 层                  | 17     | 线性增长，只看 17 步 |
| 膨胀卷积，$k=3$，$d=1,2,4,\\dots,128$ | 511    | 指数增长         |
| 两组膨胀块（重复）                       | 约 1021 | 增加容量，保持因果    |

## 残差块（TCN）

TCN 在膨胀因果卷积上加：

  - **残差连接**：$\\text{out}=\\text{Activation}(x+F(x))$，便于训练深网络；
  - **权重归一化**与 **dropout**；
  - 每个块含两层膨胀因果卷积；
  - 输入输出维度不同时用 $1\\times1$ 卷积对齐。

## 与其他结构对比

| 结构            | 并行性          | 感受野           | 长依赖  | 因果性   | 推理                                                                   |
| ------------- | ------------ | ------------- | ---- | ----- | -------------------------------------------------------------------- |
| RNN/LSTM      | 差（逐步）        | 理论无限，实际衰减     | 梯度消失 | 天然因果  | 逐步，状态小，见 [LSTM 与 GRU 预测基线](1277_ML_Tasks_TimeSeries_Deep_LSTMGRU.md) |
| **膨胀因果 CNN**  | **好**（整序列并行） | 指数增长，**固定上限** | 靠膨胀  | 需补零保证 | 需缓存最近 $R$ 个输入，可做流式                                                   |
| Transformer   | 好            | 全局            | 注意力  | 需因果掩码 | $O(L^2)$，见 [注意力机制](0210_ML_Attention.md)                             |
| SSM（S4、Mamba） | 训练并行，推理递归    | 理论长           | 状态空间 | 天然因果  | 小状态，见 [S4](0642_ML_Tasks_TimeSeries_Deep_S4.md)                      |

复杂度总览见 [复杂度对比 RNN CNN 注意力
SSM](1272_ML_Tasks_TimeSeries_Deep_Complexity.md)。

## 代码

``` python
import torch, torch.nn as nn, torch.nn.functional as F

class CausalConv1d(nn.Module):
    def __init__(self, cin, cout, k, dilation=1):
        super().__init__()
        self.pad = (k - 1) * dilation                     # 只在左侧补零
        self.conv = nn.Conv1d(cin, cout, k, dilation=dilation)
    def forward(self, x):                                  # x: (B, C, T)
        return self.conv(F.pad(x, (self.pad, 0)))

class TCNBlock(nn.Module):
    def __init__(self, c, k, d, p=0.1):
        super().__init__()
        self.c1, self.c2 = CausalConv1d(c, c, k, d), CausalConv1d(c, c, k, d)
        self.drop = nn.Dropout(p)
    def forward(self, x):
        h = self.drop(F.relu(self.c1(x)))
        h = self.drop(F.relu(self.c2(h)))
        return F.relu(x + h)

class TCN(nn.Module):
    def __init__(self, cin, c=64, k=3, levels=8, horizon=24):
        super().__init__()
        self.inp = nn.Conv1d(cin, c, 1)
        self.blocks = nn.Sequential(*[TCNBlock(c, k, 2 ** i) for i in range(levels)])
        self.out = nn.Linear(c, horizon)
    def forward(self, x):                                  # (B, T, C_in)
        h = self.blocks(self.inp(x.transpose(1, 2)))
        return self.out(h[:, :, -1])                       # 用最后时刻表示预测 H 步

# 因果性检验：改动未来输入，当前输出不应变化
```

## 实务建议

1.  **务必做因果性测试**：修改 $x\_{t+1}$ 看 $y\_t$ 是否变化；
2.  感受野至少覆盖**一个主要季节周期**；用公式 $R=1+(k-1)(2^L-1)$ 反推层数；
3.  输出多步用 MIMO 或自回归，见
    [滑窗与多步预测策略](1252_ML_Tasks_TimeSeries_ML_Multistep.md)；
4.  回看窗口与感受野一致，见
    [回看窗口长度的选择](1271_ML_Tasks_TimeSeries_Deep_LookbackWindow.md)；
5.  流式推理时缓存最近 $R$ 个输入（或每层的中间激活），见
    [边缘端与流式推理](1327_ML_Tasks_TimeSeries_Engineering_EdgeStreaming.md)；
6.  概率输出头可接分位数/分布参数，见
    [分位数损失与概率输出头](1268_ML_Tasks_TimeSeries_Deep_ProbabilisticHead.md)。

## Reference

  - [Bai, Kolter, Koltun, An Empirical Evaluation of Generic
    Convolutional and Recurrent Networks for Sequence Modeling (2018,
    arXiv 1803.01271)](https://arxiv.org/abs/1803.01271)
  - [van den Oord et al., WaveNet: A Generative Model for Raw Audio
    (2016, arXiv 1609.03499)](https://arxiv.org/abs/1609.03499)
  - [Yu & Koltun, Multi-Scale Context Aggregation by Dilated
    Convolutions (ICLR 2016)](https://arxiv.org/abs/1511.07122)
