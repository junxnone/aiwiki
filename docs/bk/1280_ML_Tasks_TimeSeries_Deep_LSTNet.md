-----

| Title     | ML Tasks TimeSeries Deep LSTNet                        |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-03T03:53:45Z`                                 |
| Updated @ | `2026-12-03T03:53:45Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1280) |

-----

# LSTNet

**LSTNet**（Long- and Short-term Time-series Network，Lai et al., SIGIR
2018）是早期专门面向**多变量时间序列**的深度模型，同时刻画**短期局部模式**与**长期周期依赖**，并加入一个**线性自回归通道**以应对输入尺度变化。它在
Electricity、Traffic、Solar-Energy、Exchange-rate 四个数据集上首次建立了后来 LTSF
论文通用的基准，是 Informer 等模型对比的"前辈"。基准协议见 [长期预测基准协议 与 Drop-last
陷阱](1316_ML_Tasks_TimeSeries_Eval_LTSFProtocol.md)，数据集见 [LTSF
长期预测基准数据集](1221_ML_Tasks_TimeSeries_Data_LTSFBenchmarks.md)。

## 结构

``` mermaid
flowchart TD
    X["多变量输入 窗口 L 乘 C"] --> CNN["卷积层 提取短期局部模式 跨变量"]
    CNN --> GRU["GRU 捕捉长期依赖"]
    CNN --> SKIP["Recurrent-skip GRU 按周期 p 跳跃连接"]
    X --> AR["自回归 AR 线性通道"]
    GRU --> FC["全连接合并"]
    SKIP --> FC
    FC --> ADD["加和"]
    AR --> ADD
    ADD --> Y["预测"]
```

图中：卷积提取局部模式，GRU 与周期跳跃 GRU 捕捉长/周期依赖，最后与线性 AR 通道相加。结论：LSTNet =
**非线性部分**（CNN+GRU+Skip）+ **线性部分**（AR），对不同频率与尺度的数据都有一条"保底"通路。

### 组成模块

| 模块                 | 作用                                      | 说明                                 |
| ------------------ | --------------------------------------- | ---------------------------------- |
| **卷积层**            | 在时间窗口上用宽度为 $k$ 的核，同时覆盖**所有变量**，提取短期局部模式 | 核形状 $k\\times C$（覆盖全部通道，混合通道信息）    |
| **循环层（GRU）**       | 对卷积输出建模时间依赖                             | 最后隐状态 $\\mathbf h\_t$              |
| **Recurrent-skip** | 跳跃连接：隐状态连接到**前一个周期同相位**的时刻              | 直接建模周期性（如 24 小时、7 天）：缓解 RNN 的长依赖难题 |
| **时间注意力（可选）**      | 对各时刻隐状态加权                               | 周期不固定时代替 skip                      |
| **自回归（AR）组件**      | 每个变量各自的**线性**自回归                        | 解决神经网络对**输入尺度**不敏感的问题              |

### Recurrent-skip 的形式

$$ \\mathbf h^{S}*t=\\text{GRU}\\bigl(\\mathbf c\_t,\\ \\mathbf
h^{S}*{t-p}\\bigr) $$

其中：

  - $\\mathbf c\_t$：时刻 $t$ 的卷积输出；
  - $\\mathbf h^{S}\_{t-p}$：**一个周期前**（$p$ 步）的隐状态，而不是前一步；
  - $p$：周期（如小时数据 $p=24$）；
  - 让信息在周期间"跳跃"传播，路径长度从 $p$ 步缩短为 1 步。

### 最终预测

$$ \\hat y\_{t+h}=\\underbrace{W\_{R}\\bigl\[\\mathbf h^{R}*t;\\
\\mathbf h^{S}*{t-p+1:t}\\bigr\]+\\mathbf
b}*{\\text{非线性部分}}+\\underbrace{\\sum*{k=0}^{q-1}w^{ar}*k,y*{t-k}+b^{ar}}\_{\\text{自回归线性部分}}
$$

其中：

  - $\\mathbf h^R\_t$：GRU 最后隐状态；$\\mathbf h^S$：skip-GRU
    的状态；$\[\\cdot;\\cdot\]$ 为拼接；
  - $q$：AR 部分使用的回看长度；$w^{ar}\_k$：每个变量的线性权重；
  - AR 项使输出对输入尺度**线性响应**，这对尺度变化大的数据（如电力需求）非常重要；
  - 与 DLinear 的线性通道思想相通，见
    [DLinear](0630_ML_Tasks_TimeSeries_Deep_DLinear.md)。

## 地位与评价

| 方面 | 说明                                                                                  |
| -- | ----------------------------------------------------------------------------------- |
| 贡献 | 提出 CNN + RNN + skip + AR 的混合；确立多变量长序列基准（后被 Informer 系列沿用）                           |
| 优点 | 同时处理短期模式、长期/周期依赖和尺度问题；参数较少                                                          |
| 局限 | 周期 $p$ 需要手动指定且固定；对不规则周期不灵；RNN 无法并行；卷积核覆盖所有变量（通道混合）                                  |
| 现状 | 已被 Transformer、MLP、patch 模型超越，但可作为**经典基线**；其"线性 AR 保底"设计在后来的 NLinear、DLinear 中被重新验证 |

与后续模型的关系：**Recurrent-skip** → 之后用 Autocorrelation（Autoformer）按周期聚合，见
[Autoformer](0636_ML_Tasks_TimeSeries_Deep_Autoformer.md)；**AR 通道** →
DLinear/NLinear；**通道混合**卷积 → 与
[通道独立与通道混合](1270_ML_Tasks_TimeSeries_Deep_ChannelIndependence.md)
的讨论相关。

## 数据与设置（原论文）

  - 数据：Traffic、Solar-Energy、Electricity、Exchange-Rate；
  - 划分 60%/20%/20%（训练/验证/测试）；
  - 评估：RRSE、相关系数（CORR）；预测 $h\\in{3,6,12,24}$ 步；
  - 注意：该协议与后来 LTSF（MSE/MAE，预测 96\~720）不同，对照时需注意设置，见
    [滚动起点训练与验证集划分](1274_ML_Tasks_TimeSeries_Deep_TrainingSplit.md)。

## 代码

``` python
import torch, torch.nn as nn

class LSTNet(nn.Module):
    def __init__(self, C, L=168, hid_c=50, hid_r=50, hid_s=5, k=6, p=24, ar_win=24, horizon=1):
        super().__init__()
        self.C, self.k, self.p, self.ar_win = C, k, p, ar_win
        self.conv = nn.Conv2d(1, hid_c, (k, C))                       # 覆盖全部变量
        self.gru = nn.GRU(hid_c, hid_r, batch_first=True)
        self.skip_gru = nn.GRU(hid_c, hid_s, batch_first=True)
        self.pt = (L - k + 1) // p
        self.fc = nn.Linear(hid_r + p * hid_s, C * horizon)
        self.ar = nn.Linear(ar_win, horizon)
        self.horizon = horizon
    def forward(self, x):                                              # x: (B, L, C)
        B = x.size(0)
        c = torch.relu(self.conv(x.unsqueeze(1))).squeeze(3)           # (B, hid_c, T')
        _, h = self.gru(c.permute(0, 2, 1)); r = h[-1]                 # (B, hid_r)
        s = c[:, :, -self.pt * self.p:].reshape(B, c.size(1), self.pt, self.p).permute(0, 3, 2, 1)
        s = s.reshape(B * self.p, self.pt, -1)
        _, hs = self.skip_gru(s); s = hs[-1].reshape(B, -1)            # 周期跳跃特征
        out = self.fc(torch.cat([r, s], 1)).view(B, self.horizon, self.C)
        ar = self.ar(x[:, -self.ar_win:, :].permute(0, 2, 1)).permute(0, 2, 1)   # 线性 AR
        return out + ar
```

## 实务建议

1.  复现 LSTNet 时务必保留 **AR 线性通道**，并用与基线相同的归一化；
2.  $p$ 设为主要季节周期，见 [自协方差与自相关函数](1211_ML_Tasks_TimeSeries_Math_ACF.md)；
3.  多变量强相关时可保留通道混合，弱相关时参考 CI，见
    [通道独立与通道混合](1270_ML_Tasks_TimeSeries_Deep_ChannelIndependence.md)；
4.  比较时与线性基线、PatchTST 并列，见 [MLP 与 Transformer
    之争](1281_ML_Tasks_TimeSeries_Deep_MLPvsTransformer.md)。

## Reference

  - [Lai, Chang, Yang, Liu, Modeling Long- and Short-Term Temporal
    Patterns with Deep Neural Networks (SIGIR 2018,
    arXiv 1703.07015)](https://arxiv.org/abs/1703.07015)
  - [LSTNet 官方实现](https://github.com/laiguokun/LSTNet)
  - [Time-Series-Library](https://github.com/thuml/Time-Series-Library)
