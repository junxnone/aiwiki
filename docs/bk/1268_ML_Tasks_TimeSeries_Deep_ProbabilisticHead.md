-----

| Title     | ML Tasks TimeSeries Deep ProbabilisticHead             |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-03T03:47:45Z`                                 |
| Updated @ | `2026-12-04T03:50:40Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1268) |

-----

# 分位数损失与概率输出头

> **概率预测系列**：[点预测与概率预测的区别](1196_ML_Tasks_TimeSeries_Intro_ProbForecast.md)（概念）→
> [分位数回归与
> NGBoost](1258_ML_Tasks_TimeSeries_ML_QuantileRegression.md)（GBDT）→
> [分位数损失与概率输出头](1268_ML_Tasks_TimeSeries_Deep_ProbabilisticHead.md)（深度模型）→
> [上下文长度与概率输出](1297_ML_Tasks_TimeSeries_Foundation_ContextProbOutput.md)（基础模型）→
> [分位数损失 覆盖率 与
> CRPS](1312_ML_Tasks_TimeSeries_Metrics_QuantileCoverage.md)（实用指标）→
> [概率预测评估
> CRPS](1293_ML_Tasks_TimeSeries_Generative_CRPS.md)（评分规则）→
> [共形预测与预测区间校准](1251_ML_Tasks_TimeSeries_Classical_Conformal.md)（校准）。

深度预测模型默认输出**一个数**（均值），用 MSE
训练。要让模型给出**不确定性**，有两条路线：①**分位数输出头**：同时输出若干分位数，用分位数损失（pinball）训练；②**分布输出头**：输出某种分布的**参数**（高斯
$\\mu,\\sigma$、Student-t、负二项……），用负对数似然训练。两者是
DeepAR、TFT、N-HiTS（可选）、TimeGrad、Chronos 等模型的共同基础。概念见
[点预测与概率预测的区别](1196_ML_Tasks_TimeSeries_Intro_ProbForecast.md)，GBDT
版本见 [分位数回归与 NGBoost](1258_ML_Tasks_TimeSeries_ML_QuantileRegression.md)。

## 路线一：分位数输出头

模型对每个预测步输出 $Q$ 个分位数 $\\hat q\_{\\tau\_1},\\dots,\\hat q\_{\\tau\_Q}$（如
0.1, 0.5, 0.9），总损失为各分位数 pinball 损失之和：

$$ \\mathcal
L=\\frac1{HQ}\\sum\_{h=1}^{H}\\sum\_{q=1}^{Q}\\rho\_{\\tau\_q}\\bigl(y\_{t+h}-\\hat
q\_{\\tau\_q,t+h}\\bigr),\\qquad \\rho\_\\tau(u)=\\max\\bigl(\\tau u,\\
(\\tau-1)u\\bigr) $$

其中：

  - $H$：预测步数；$Q$：分位数个数；
  - $\\rho\_\\tau(u)$：pinball 损失，$u=y-\\hat q$，$\\tau$ 越大越惩罚**低估**；
  - 最小化它使 $\\hat q\_\\tau$ 收敛到真实条件分布的 $\\tau$ 分位数；
  - 加权 pinball 的归一化形式（除以真实值之和）即常用的 **WQL**（weighted quantile loss）。

| 方面   | 说明                                                                  |
| ---- | ------------------------------------------------------------------- |
| 优点   | **无需假设分布形状**；多峰、偏态也能表达；实现简单（输出维度 ×Q）                                |
| 缺点   | **分位数交叉**（$\\hat q\_{0.9}\<\\hat q\_{0.5}$）；只给固定的几个分位数，不能采样；极端分位数不稳 |
| 改进   | 事后排序；用**累积增量参数化**（输出 $\\hat q\_{0.5}$ 与非负增量）保证单调；分位数函数网络（IQN）       |
| 典型模型 | TFT、N-BEATS/N-HiTS（分位数头）、Informer 变种、Chronos-Bolt                   |

``` mermaid
flowchart LR
    X["编码器 输出 h"] --> Q["线性头 输出 H 乘 Q 个分位数"]
    X --> P["分布头 输出分布参数 mu sigma"]
    Q --> L1["pinball 损失"]
    P --> L2["负对数似然 NLL"]
```

图中：同一个编码器表示，可接分位数头（用 pinball
损失）或分布头（用负对数似然）。结论：两种头可互换，选择取决于**数据分布形状**与**下游需要**（分位数
vs 采样）。

## 路线二：分布输出头

假设 $y\_{t+h}\\sim p(\\cdot\\mid\\theta\_{t+h})$，网络输出参数
$\\theta$，用**负对数似然**训练：

$$ \\mathcal L\_{\\text{NLL}}=-\\sum\_{t}\\log
p\\bigl(y\_t\\mid\\theta\_t\\bigr),\\qquad \\text{高斯：}\\ \\ -\\log
p=\\frac12\\log(2\\pi\\sigma\_t^2)+\\frac{(y\_t-\\mu\_t)^2}{2\\sigma\_t^2}
$$

其中：

  - $\\theta\_t=(\\mu\_t,\\sigma\_t)$：网络输出的均值与标准差（对 $\\sigma$ 用 softplus
    或 exp 保证为正）；
  - 高斯 NLL：第一项惩罚大方差，第二项是按方差加权的平方误差——**不确定性大时容忍更大误差**，从而学到**异方差**；
  - 预测时可**解析求分位数**或**采样**多条路径。

| 分布                | 适用                    | 参数                                                                                                                                            |
| ----------------- | --------------------- | --------------------------------------------------------------------------------------------------------------------------------------------- |
| 高斯                | 连续、近似对称               | $\\mu,\\sigma$                                                                                                                                |
| **Student-t**     | 厚尾、有极端值               | $\\mu,\\sigma,\\nu$                                                                                                                           |
| 对数正态 / Gamma      | 正值、右偏（流量、价格）          |                                                                                                                                               |
| **负二项**           | **计数**数据（销量、事件数），过度离散 | 均值、离散度                                                                                                                                        |
| 泊松                | 计数，均值=方差              | $\\lambda$                                                                                                                                    |
| **零膨胀 / Tweedie** | 大量 0                  | 见 [间歇需求 Croston 与 TSB](1248_ML_Tasks_TimeSeries_Classical_Croston.md)                                                                         |
| **混合分布（MDN）**     | 多峰                    | 各成分权重、均值、方差                                                                                                                                   |
| 归一化流 / 扩散         | 任意复杂分布                | 见 [扩散模型 TSDiff 与 DiffusionTS](1290_ML_Tasks_TimeSeries_Generative_DiffusionTS.md)、[TimeGrad](0645_ML_Tasks_TimeSeries_Generative_TimeGrad.md) |

**DeepAR** 即"RNN + 分布输出头 + 祖先采样"，见
[DeepAR](0625_ML_Tasks_TimeSeries_Deep_DeepAR.md)。

## 两种头的比较

| 维度     | 分位数头             | 分布头                                                                           |
| ------ | ---------------- | ----------------------------------------------------------------------------- |
| 分布假设   | 无                | 需要选对分布族                                                                       |
| 采样多步路径 | 难（分位数不构成联合分布）    | 可（尤其自回归）                                                                      |
| 数据量需求  | 稍大（估计多个分位数）      | 参数少，样本利用高效                                                                    |
| 分布选错   | 无影响              | 严重影响区间校准                                                                      |
| 训练稳定性  | 稳定（pinball 有界梯度） | NLL 对 $\\sigma$ 敏感，可能不稳                                                       |
| 评估     | WQL / 覆盖率        | NLL / CRPS / 覆盖率，见 [概率预测评估 CRPS](1293_ML_Tasks_TimeSeries_Generative_CRPS.md) |

## 训练技巧

1.  **数值稳定**：对 $\\sigma$ 设下界（如 $10^{-4}$）；先用 MSE 预热再切换 NLL；
2.  **缩放**：每条序列按尺度归一化，分布头预测归一化空间的参数后再还原，见 [归一化
    RevIN](1229_ML_Tasks_TimeSeries_Data_RevIN.md)；
3.  **多步联合**：非自回归模型的各步独立分布会丢失步间相关；需要路径采样时选自回归或联合分布模型；
4.  **校准检查**：覆盖率与 PIT 直方图；覆盖不足用共形校准，见
    [共形预测与预测区间校准](1251_ML_Tasks_TimeSeries_Classical_Conformal.md)；
5.  概率输出常比点预测**更难训练**，注意学习率与早停，见
    [学习率调度与早停](1275_ML_Tasks_TimeSeries_Deep_LRScheduleEarlyStop.md)；
6.  组合多个概率模型时用**分位数平均**，见
    [预测组合](1250_ML_Tasks_TimeSeries_Classical_Combination.md)。

## 代码

``` python
import torch, torch.nn as nn

class QuantileHead(nn.Module):
    def __init__(self, d, horizon, quantiles=(0.1, 0.5, 0.9)):
        super().__init__()
        self.q = torch.tensor(quantiles)
        self.proj = nn.Linear(d, horizon * len(quantiles))
        self.h, self.nq = horizon, len(quantiles)
    def forward(self, z):                                    # z: (B, d)
        return self.proj(z).view(-1, self.h, self.nq)        # (B, H, Q)

def pinball(pred, y, q):                                     # pred (B,H,Q), y (B,H)
    d = y.unsqueeze(-1) - pred
    return torch.maximum(q * d, (q - 1) * d).mean()

class GaussianHead(nn.Module):
    def __init__(self, d, horizon):
        super().__init__()
        self.mu, self.sig = nn.Linear(d, horizon), nn.Linear(d, horizon)
    def forward(self, z):
        return self.mu(z), nn.functional.softplus(self.sig(z)) + 1e-4

def gaussian_nll(mu, sigma, y):
    return (0.5 * torch.log(2 * torch.pi * sigma ** 2) + (y - mu) ** 2 / (2 * sigma ** 2)).mean()

# 负二项：torch.distributions.NegativeBinomial(total_count, logits=...).log_prob(y)
```

## Reference

  - [Salinas et al., DeepAR: Probabilistic forecasting with
    autoregressive recurrent networks (IJF, 2020,
    arXiv 1704.04110)](https://arxiv.org/abs/1704.04110)
  - [Wen et al., A Multi-Horizon Quantile Recurrent Forecaster (2017,
    arXiv 1711.11053)](https://arxiv.org/abs/1711.11053)
  - [Lim et al., Temporal Fusion Transformers (IJF, 2021,
    arXiv 1912.09363)](https://arxiv.org/abs/1912.09363)
  - [Gneiting & Raftery, Strictly Proper Scoring Rules, Prediction, and
    Estimation (JASA, 2007)](https://doi.org/10.1198/016214506000001437)
