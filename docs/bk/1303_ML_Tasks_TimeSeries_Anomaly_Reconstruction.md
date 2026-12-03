-----

| Title     | ML Tasks TimeSeries Anomaly Reconstruction             |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-03T04:07:46Z`                                 |
| Updated @ | `2026-12-03T04:07:46Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1303) |

-----

# 重构类 USAD 与 LSTM-AE

**重构类方法**是深度时序异常检测的主流范式之一：只用（几乎）**正常**数据训练一个**自编码器**，让它学会重构正常模式；测试时，**重构误差大**的窗口意味着"模型没见过这种模式"，判为异常。思想与
PCA 残差法一脉相承（线性 → 非线性），见 [PCA
与残差方法](1301_ML_Tasks_TimeSeries_Anomaly_PCAResidual.md)。典型代表：**LSTM-AE、USAD、OmniAnomaly、TranAD、Anomaly
Transformer**。

## 基本框架

``` mermaid
flowchart LR
    W["滑动窗口 x"] --> E["编码器 压缩为潜在 z"]
    E --> D["解码器 重构 x_hat"]
    D --> S["重构误差 作为异常分数"]
    W --> S
    S --> T["阈值 判定异常"]
```

图中：窗口经编码-解码得到重构，误差即异常分数。结论：**瓶颈（低维潜在）+
仅用正常数据训练**使模型只擅长重构正常模式，异常因无法被压缩而误差大。

异常分数：

$$ s\_t=\\frac1{m}\\sum\_{i}\\lVert x\_{t-m+i}-\\hat
x\_{t-m+i}\\rVert^2,\\qquad \\hat x=D\\bigl(E(x)\\bigr) $$

其中 $m$ 为窗口长度，$E,D$ 为编码器与解码器；分数可取均值或最大值，再映射回时间点。训练只用正常（或近似正常）数据。

## LSTM-AE 及变体

| 模型                                   | 要点                                                                                                |
| ------------------------------------ | ------------------------------------------------------------------------------------------------- |
| **LSTM-AE**                          | LSTM 编码器把窗口压缩为最后隐状态，LSTM 解码器重构；简单基线，见 [LSTM 与 GRU 预测基线](1277_ML_Tasks_TimeSeries_Deep_LSTMGRU.md) |
| **LSTM-VAE / OmniAnomaly**（KDD 2019） | 随机 RNN + VAE + 平面归一化流，对多变量建模**随机性与时间依赖**，用重构概率作分数；含 POT 阈值                                        |
| **卷积 AE / TCN-AE**                   | 因果/膨胀卷积编码，速度快，见 [因果卷积与膨胀卷积](1267_ML_Tasks_TimeSeries_Deep_CausalDilated.md)                       |
| **Transformer-AE**                   | 注意力重构，见下                                                                                          |
| **DAGMM**                            | AE + 高斯混合估计潜在密度                                                                                   |
| **MAD-GAN / BeatGAN**                | GAN 生成/重构，判别器参与评分                                                                                 |

## USAD

**USAD**（UnSupervised Anomaly Detection on multivariate time
series，Audibert et al., KDD
2020）：两个**共享编码器**的解码器，通过**对抗式两阶段训练**稳定自编码器，使其对异常**更敏感**。

结构：编码器 $E$，解码器 $D\_1,D\_2$。

$$ AE\_1(W)=D\_1(E(W)),\\quad AE\_2(W)=D\_2(E(W)),\\quad
AE\_2\\bigl(AE\_1(W)\\bigr)=D\_2\\bigl(E(D\_1(E(W)))\\bigr) $$

训练目标（第 $n$ 个 epoch）：

$$ \\mathcal L\_{AE\_1}=\\frac1n\\lVert
W-AE\_1(W)\\rVert^2+\\Bigl(1-\\frac1n\\Bigr)\\lVert
W-AE\_2\\bigl(AE\_1(W)\\bigr)\\rVert^2 $$

$$ \\mathcal L\_{AE\_2}=\\frac1n\\lVert
W-AE\_2(W)\\rVert^2-\\Bigl(1-\\frac1n\\Bigr)\\lVert
W-AE\_2\\bigl(AE\_1(W)\\bigr)\\rVert^2 $$

其中：

  - $W$：输入窗口；$n$：当前 epoch 序号（权重随训练推移变化）；
  - 第一项：各自**重构真实输入**（自编码阶段）；
  - 第二项：$AE\_1$ 要**欺骗** $AE\_2$——让 $AE\_1$ 的重构输出经 $AE\_2$ 再重构后仍接近
    $W$；$AE\_2$ 则相反，要**区分**真实输入与 $AE\_1$ 的输出（符号相反，对抗）；
  - 对抗训练使 $AE\_1$ 重构更精确，同时让**异常输入**的重构残差被放大。

推理分数：

$$ \\text{score}(W)=\\alpha,\\lVert W-AE\_1(W)\\rVert^2+\\beta,\\lVert
W-AE\_2\\bigl(AE\_1(W)\\bigr)\\rVert^2,\\qquad \\alpha+\\beta=1 $$

其中 $\\alpha,\\beta$ 控制两项权重（$\\alpha$ 大 → 降低假阳性，$\\beta$ 大 → 降低假阴性）。USAD
训练快、参数少，在多个多变量基准上有竞争力。

## 重构类的共同问题

| 问题          | 说明                    | 对策                                                                                              |
| ----------- | --------------------- | ----------------------------------------------------------------------------------------------- |
| **"泛化过强"**  | AE 能力太强，连异常也能重构（恒等映射） | 缩小瓶颈、加噪（去噪 AE）、正则、稀疏、VAE                                                                        |
| **训练数据含异常** | 无监督训练集常有污染            | 清洗、稳健损失、对抗训练（USAD）、迭代剔除                                                                         |
| **点调整评估虚高** | 许多论文用 PA 评估，得到夸大的 F1  | 用无 PA 指标与 VUS，见 [点调整 PA 的陷阱与 VUS 指标](1306_ML_Tasks_TimeSeries_Anomaly_PointAdjust.md)           |
| **与简单基线比较** | 深度模型常不如简单方法           | 对比 PCA、kNN、孤立森林、Matrix Profile，见 [基准 TSB-AD 与数据质量问题](1308_ML_Tasks_TimeSeries_Anomaly_TSBAD.md) |
| **窗口长度**    | 太短看不到上下文，太长稀释         | 与异常长度/周期匹配                                                                                      |
| **阈值**      | 重构误差分布因工况而变           | 动态阈值，见 [阈值选择 POT 与动态阈值](1307_ML_Tasks_TimeSeries_Anomaly_Threshold.md)                          |
| **多变量误差汇总** | 各变量误差量纲不同             | 按变量标准化（用正常期误差的均值方差）                                                                             |
| **时序缺失与漂移** | 模型随时间失效               | 定期再训练，见 [概念漂移与再训练策略](1329_ML_Tasks_TimeSeries_Engineering_Drift.md)                             |

## 重构 vs 预测

| 范式     | 学习的目标                      | 优点                                                                                     | 缺点                 |
| ------ | -------------------------- | -------------------------------------------------------------------------------------- | ------------------ |
| **重构** | 窗口内重构自身                    | 对整体形状异常敏感                                                                              | 可能学恒等映射            |
| **预测** | 用过去预测未来，误差为分数              | 有因果性，利用时间依赖，见 [预测类 与 对比学习类](1304_ML_Tasks_TimeSeries_Anomaly_PredictionContrastive.md) | 对窗口内异常不敏感；预测误差随噪声大 |
| **混合** | TranAD、Anomaly Transformer | 综合                                                                                     | 复杂                 |

## 代码

``` python
import torch, torch.nn as nn

class USAD(nn.Module):
    def __init__(self, d_in, z=16, h=64):
        super().__init__()
        self.E = nn.Sequential(nn.Linear(d_in, h), nn.ReLU(), nn.Linear(h, z), nn.ReLU())
        self.D1 = nn.Sequential(nn.Linear(z, h), nn.ReLU(), nn.Linear(h, d_in), nn.Sigmoid())
        self.D2 = nn.Sequential(nn.Linear(z, h), nn.ReLU(), nn.Linear(h, d_in), nn.Sigmoid())
    def losses(self, w, n):                               # w: (B, m*d) 展平窗口（已归一化到 [0,1]）
        z = self.E(w); w1, w2 = self.D1(z), self.D2(z)
        w2_1 = self.D2(self.E(w1))
        l1 = (1 / n) * ((w - w1) ** 2).mean() + (1 - 1 / n) * ((w - w2_1) ** 2).mean()
        l2 = (1 / n) * ((w - w2) ** 2).mean() - (1 - 1 / n) * ((w - w2_1) ** 2).mean()
        return l1, l2
    def score(self, w, a=0.5, b=0.5):
        w1 = self.D1(self.E(w)); w2_1 = self.D2(self.E(w1))
        return a * ((w - w1) ** 2).mean(1) + b * ((w - w2_1) ** 2).mean(1)

# 训练：每个 epoch n，l1 更新 (E, D1)，l2 更新 (E, D2)；用正常期数据，验证集选阈值
```

## 实务建议

1.  先做 **PCA / 孤立森林 / Matrix Profile** 基线，再上 AE；
2.  窗口长度、瓶颈维度用验证集（含少量已知异常或合成异常）选择；
3.  对每个变量做归一化，误差按变量标准化后汇总；
4.  评估：区间/事件级指标 + VUS，**不要用 PA**；
5.  上线需要持续监控分数分布漂移与再训练，见
    [预测监控与回溯评估](1330_ML_Tasks_TimeSeries_Engineering_Monitoring.md)；
6.  报警降噪与根因（按变量的重构误差贡献）见
    [告警降噪与根因分析](1309_ML_Tasks_TimeSeries_Anomaly_AlertReduction.md)。

## Reference

  - [Audibert et al., USAD: UnSupervised Anomaly Detection on
    Multivariate Time Series
    (KDD 2020)](https://doi.org/10.1145/3394486.3403392)
  - [Su et al., Robust Anomaly Detection for Multivariate Time Series
    through Stochastic Recurrent Neural Network (OmniAnomaly,
    KDD 2019)](https://doi.org/10.1145/3292500.3330672)
  - [Malhotra et al., LSTM-based Encoder-Decoder for Multi-sensor
    Anomaly Detection (2016,
    arXiv 1607.00148)](https://arxiv.org/abs/1607.00148)
  - [Tuli et al., TranAD (VLDB 2022,
    arXiv 2201.07284)](https://arxiv.org/abs/2201.07284)
  - [Xu et al., Anomaly Transformer (ICLR 2022,
    arXiv 2110.02642)](https://arxiv.org/abs/2110.02642)
