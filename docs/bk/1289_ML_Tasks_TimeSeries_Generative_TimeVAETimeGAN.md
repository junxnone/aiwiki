-----

| Title     | ML Tasks TimeSeries Generative TimeVAETimeGAN          |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-03T04:00:10Z`                                 |
| Updated @ | `2026-12-03T04:00:10Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1289) |

-----

# TimeVAE 与 TimeGAN

**合成时间序列**的需求很常见：数据稀缺或涉及隐私（医疗、金融）、需要**数据增强**、**压力测试/情景模拟**、给下游模型提供更多训练样本。生成模型需要同时做到：①**分布保真**（边缘分布、自相关、跨变量相关像真实数据）；②**时间动态保真**（时间依赖不被破坏）；③**多样性**（不只是复制训练集）。**TimeGAN**（2019）与
**TimeVAE**（2021）是两类代表：对抗式与变分式。更先进的方法见 [扩散模型 TSDiff 与
DiffusionTS](1290_ML_Tasks_TimeSeries_Generative_DiffusionTS.md)，应用见
[合成数据与数据增强](1292_ML_Tasks_TimeSeries_Generative_SyntheticData.md)。

## TimeGAN

**TimeGAN**（Yoon, Jarrett, van der Schaar, NeurIPS 2019）的洞察：普通 GAN
只学**边缘分布** $p(x\_t)$ 或联合分布，缺乏对**条件时间动态** $p(x\_t\\mid x\_{\<t})$
的显式约束。TimeGAN 把**无监督对抗训练**与**有监督的逐步预测**结合，并在**潜在空间**中进行。

``` mermaid
flowchart TD
    X["真实序列 x"] --> E["嵌入网络 Embedder 得到潜在 h"]
    E --> R["恢复网络 Recovery 重构 x"]
    Z["随机噪声 z 序列"] --> G["生成器 Generator 在潜在空间生成 h_hat"]
    G --> S["监督器 Supervisor 预测 h 的下一步"]
    S --> D["判别器 Discriminator 区分 真实 h 与 生成 h_hat"]
    E --> D
    R --> XR["重构 x"]
    S --> XG["生成数据 经 Recovery 得到 x_hat"]
```

图中：嵌入与恢复网络构成**自编码器**（潜在空间），生成器在潜在空间产生序列，监督器强制**时间动态一致**，判别器做对抗。结论：**重构 +
监督 + 对抗**三类损失联合训练。

### 四个网络与三种损失

| 网络                    | 作用                                  |
| --------------------- | ----------------------------------- |
| **Embedder $e$**      | 把特征空间序列映射到潜在空间                      |
| **Recovery $r$**      | 把潜在序列映射回特征空间                        |
| **Generator $g$**     | 从噪声产生潜在序列                           |
| **Discriminator $d$** | 在潜在空间判别真/假                          |
| **Supervisor $s$**    | 用 $h\_{t-1}$ 预测 $h\_t$，学习**逐步条件分布** |

$$ \\mathcal L\_R=\\mathbb E\\lVert x\_{1:T}-\\tilde
x\_{1:T}\\rVert^2,\\qquad \\mathcal L\_S=\\mathbb E\\sum\_t\\lVert
h\_t-s(h\_{t-1})\\rVert^2,\\qquad \\mathcal L\_U=\\mathbb E\\bigl\[\\log
y\_{1:T}\\bigr\]+\\mathbb E\\bigl\[\\log(1-\\hat y\_{1:T})\\bigr\] $$

其中：

  - $\\mathcal L\_R$：**重构损失**，$\\tilde x=r(e(x))$ 为自编码重构；
  - $\\mathcal L\_S$：**监督损失**，要求潜在序列满足一阶转移 $h\_{t-1}\\to
    h\_t$，**约束时间动态**；
  - $\\mathcal L\_U$：**对抗损失**，$y,\\hat y$ 为判别器对真实/生成潜在序列的输出；
  - 总训练分阶段：先训练自编码器（$\\mathcal L\_R$），再训练监督器（$\\mathcal L\_S$），最后联合训练（对抗
    + 监督 + 重构）。

## TimeVAE

**TimeVAE**（Desai et al.,
2021）：基于**变分自编码器**，结构更简单、训练更稳定，并强调**可解释性**与**注入领域知识**。

| 项   | 说明                                                                |
| --- | ----------------------------------------------------------------- |
| 编码器 | 卷积网络把序列编码为潜在分布 $q(\\mathbf z\\mid x)=\\mathcal N(\\mu,\\sigma^2)$ |
| 解码器 | **可解释结构**：可加入**趋势块**（多项式）、**季节块**（周期基）与残差块，各自输出叠加                 |
| 损失  | 重构 + KL 散度（ELBO）                                                  |
| 生成  | 从先验 $\\mathcal N(0,I)$ 采样 $\\mathbf z$，经解码器得序列                    |
| 优点  | 训练稳定（无对抗）、可注入趋势/季节先验、少量数据也可用                                      |
| 缺点  | 样本偏**模糊/平滑**（VAE 通病）；多样性受限于先验                                     |

ELBO：

$$ \\mathcal L=\\underbrace{\\mathbb E\_{q(\\mathbf z\\mid
x)}\\bigl\[\\lVert x-\\hat x\\rVert^2\\bigr\]}*{\\text{重构}}+\\beta\\
\\underbrace{D*{\\text{KL}}\\bigl(q(\\mathbf z\\mid x)\\ \\Vert\\
\\mathcal N(0,I)\\bigr)}\_{\\text{正则}} $$

其中 $\\hat x$ 为解码重构，$\\beta$ 控制 KL 权重；KL 项让潜在分布靠近标准正态，使采样生成成为可能。

## 比较

| 维度     | TimeGAN  | TimeVAE       | 扩散模型                                                                                     |
| ------ | -------- | ------------- | ---------------------------------------------------------------------------------------- |
| 训练稳定性  | 差（对抗）    | **好**         | 好                                                                                        |
| 样本质量   | 好但可能模式坍塌 | 偏平滑           | **最好**，见 [扩散模型 TSDiff 与 DiffusionTS](1290_ML_Tasks_TimeSeries_Generative_DiffusionTS.md) |
| 多样性    | 中        | 中             | 高                                                                                        |
| 推理速度   | 快        | 快             | 慢（多步去噪）                                                                                  |
| 时间动态建模 | 监督器显式    | 解码器结构         | 去噪网络                                                                                     |
| 可解释性   | 低        | **高**（趋势/季节块） | 低                                                                                        |
| 适合     | 中等规模数据   | 小数据、需要可解释     | 高质量、条件生成                                                                                 |

## 评估合成数据

没有单一指标，常用三类：

| 评估             | 方法                                                                                                                         |
| -------------- | -------------------------------------------------------------------------------------------------------------------------- |
| **多样性/保真（分布）** | 用 PCA / t-SNE 把真实与合成样本画在一起，看分布是否重合；判别得分（训练分类器区分真假，准确率越接近 50% 越好）                                                           |
| **有用性（效用）**    | **TSTR**（Train on Synthetic, Test on Real）：用合成数据训练预测模型，在真实数据上测，与 TRTR 对比                                                   |
| **时间特性**       | 对比自相关函数、功率谱、边缘分布，见 [自协方差与自相关函数](1211_ML_Tasks_TimeSeries_Math_ACF.md)、[功率谱与周期图](1216_ML_Tasks_TimeSeries_Math_Spectrum.md) |
| **隐私**         | 成员推断、最近邻距离（是否记忆训练样本）                                                                                                       |

## 代码（TimeVAE 的最小化版本）

``` python
import torch, torch.nn as nn, torch.nn.functional as F

class TinyTimeVAE(nn.Module):
    def __init__(self, L, C, z=16, h=64):
        super().__init__()
        self.enc = nn.Sequential(nn.Conv1d(C, h, 3, 2, 1), nn.ReLU(), nn.Conv1d(h, h, 3, 2, 1), nn.ReLU(), nn.Flatten())
        self.mu, self.lv = nn.Linear(h * (L // 4), z), nn.Linear(h * (L // 4), z)
        self.dec = nn.Sequential(nn.Linear(z, h * (L // 4)), nn.ReLU(), nn.Unflatten(1, (h, L // 4)),
                                 nn.ConvTranspose1d(h, h, 4, 2, 1), nn.ReLU(), nn.ConvTranspose1d(h, C, 4, 2, 1))
    def forward(self, x):                                   # x: (B, L, C)
        h = self.enc(x.transpose(1, 2)); mu, lv = self.mu(h), self.lv(h)
        z = mu + torch.randn_like(mu) * (0.5 * lv).exp()
        return self.dec(z).transpose(1, 2), mu, lv
    def sample(self, n, L):
        return self.dec(torch.randn(n, self.mu.out_features)).transpose(1, 2)

def loss_fn(x, xh, mu, lv, beta=1.0):
    rec = F.mse_loss(xh, x, reduction="sum") / x.size(0)
    kl = -0.5 * torch.sum(1 + lv - mu ** 2 - lv.exp()) / x.size(0)
    return rec + beta * kl
```

## 实务建议

1.  **先问是否需要合成**：简单增强（抖动、缩放）常已够用，见
    [合成数据与数据增强](1292_ML_Tasks_TimeSeries_Generative_SyntheticData.md)；
2.  数据**很少**用 TimeVAE（含趋势/季节先验）；数据较多用扩散模型；
3.  一定做 **TSTR + 判别得分 + 统计特性** 三方面评估；
4.  对多变量要检查**变量间相关**是否保留；
5.  有隐私需求时验证"不记忆"，必要时差分隐私训练；
6.  概率预测里的生成/采样模型见
    [TimeGrad](0645_ML_Tasks_TimeSeries_Generative_TimeGrad.md)、[CSDI](0647_ML_Tasks_TimeSeries_Generative_CSDI.md)。

## Reference

  - [Yoon, Jarrett, van der Schaar, Time-series Generative Adversarial
    Networks
    (NeurIPS 2019)](https://papers.nips.cc/paper/2019/hash/c9efe5f26cd17ba6216bbe2a7d26d490-Abstract.html)
  - [Desai, Freeman, Wang, Beaver, TimeVAE: A Variational Auto-Encoder
    for Multivariate Time Series Generation (2021,
    arXiv 2111.08095)](https://arxiv.org/abs/2111.08095)
  - [Kingma & Welling, Auto-Encoding Variational Bayes (ICLR 2014,
    arXiv 1312.6114)](https://arxiv.org/abs/1312.6114)
  - [Goodfellow et al., Generative Adversarial Nets (NeurIPS 2014,
    arXiv 1406.2661)](https://arxiv.org/abs/1406.2661)
