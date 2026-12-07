-----

| Title     | ML Generative GAN                                      |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-07T14:42:08Z`                                 |
| Updated @ | `2026-12-07T15:01:12Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1738) |

-----

# GAN 基础

生成对抗网络（Generative Adversarial Network，Goodfellow 等 2014）由生成器 $G$ 与判别器
$D$ 通过对抗训练学习数据分布：$G$ 试图生成以假乱真的样本，$D$ 试图区分真假。扩散模型流行之前，GAN 是图像生成的主流。扩散模型见
[Diffusion Model](0512_x_DM.md)。

## 对抗博弈

``` mermaid
flowchart LR
    Z["噪声 z ~ p(z)"] --> G[生成器 G]
    G --> X["假样本 G(z)"]
    R[真样本 x] --> D[判别器 D]
    X --> D
    D --> Y["真/假概率"]
    Y -->|"更新 D: 分得准"| D
    Y -->|"更新 G: 骗过 D"| G
```

图中：生成器把随机噪声映射为假样本，判别器同时看到真样本与假样本并输出真假概率；判别器被训练成分得更准，生成器被训练成让判别器分不出来。

$$ \\min\_G\\max\_D\\ V(D,G)=\\mathbb E\_{x\\sim p\_{data}}\[\\log
D(x)\]+\\mathbb E\_{z\\sim p\_z}\[\\log(1-D(G(z)))\] $$

其中：

  - $p\_{data}$：真实数据分布；$p\_z$：噪声先验（通常高斯）；$G(z)$：生成样本
  - $D(x)\\in(0,1)$：判别器认为 $x$ 是真实样本的概率
  - $D$ 最大化该式（真样本给高分、假样本给低分）；$G$ 最小化该式（让 $D(G(z))$ 变大）

理论结果：对固定 $G$，最优判别器 $D^{\*}=\\frac{p\_{data}}{p\_{data}+p\_g}$；此时目标等价于最小化
$p\_{data}$ 与生成分布 $p\_g$ 之间的 JS 散度，达到全局最优时 $p\_g=p\_{data}$。

实践中 $G$ 常用非饱和损失：最大化 $\\log D(G(z))$，避免训练初期 $D$ 太强时梯度消失。

## 训练技巧与难点

| 问题    | 现象           | 常用对策                                             |
| ----- | ------------ | ------------------------------------------------ |
| 训练不稳定 | 损失震荡、不收敛     | Adam（β1=0.5）、谱归一化、双时间尺度更新（TTUR）、适当的学习率           |
| 模式崩溃  | 生成样本种类单一     | Minibatch 判别、Wasserstein 损失、Unrolled GAN、更多多样性正则 |
| 梯度消失  | 判别器太强，生成器无梯度 | 非饱和损失、WGAN、给判别器输入加噪声                             |
| 评估困难  | 损失不反映质量      | 使用 FID、IS、精度/召回等指标                               |

表中是 GAN 训练的典型问题，其根源是极小极大博弈无保证收敛。

## 重要变体

| 变体                        | 贡献                                                                  |
| ------------------------- | ------------------------------------------------------------------- |
| DCGAN                     | 卷积结构设计准则：用步长卷积替代池化、BN、去全连接，使训练稳定                                    |
| cGAN / Pix2Pix / CycleGAN | 条件生成与图像翻译：Pix2Pix 需配对数据；CycleGAN 用循环一致性做无配对翻译                       |
| WGAN / WGAN-GP            | 用 Wasserstein 距离代替 JS 散度，判别器（critic）加 Lipschitz 约束（权重裁剪或梯度惩罚），训练更稳定 |
| LSGAN                     | 最小二乘损失                                                              |
| ProGAN / StyleGAN 系列      | 渐进式生长；StyleGAN 用风格调制与映射网络，实现高质量人脸生成与属性解耦                            |
| BigGAN                    | 大规模类别条件生成                                                           |
| SRGAN / ESRGAN            | 超分辨率，见 [图像超分](1707_ML_Tasks_Image_SuperResolution.md)               |

WGAN 的目标：

$$ \\min\_G\\max\_{\\lVert f\\rVert\_L\\le1}\\ \\mathbb E\_{x\\sim
p\_{data}}\[f(x)\]-\\mathbb E\_{z}\[f(G(z))\] $$

其中 $f$ 是 1-Lipschitz 的评价函数（critic），其输出不再是概率；两期望之差近似估计 Wasserstein-1
距离，而且在分布不重叠时依然有有意义的梯度。

## 评价指标

  - IS（Inception Score）：生成质量与多样性，不使用真实数据。
  - FID（Fréchet Inception Distance）：比较真实与生成图像在 Inception
    特征空间的高斯分布距离，越低越好：

$$
\\mathrm{FID}=\\lVert\\mu\_r-\\mu\_g\\rVert^2+\\mathrm{Tr}\\big(\\Sigma\_r+\\Sigma\_g-2(\\Sigma\_r\\Sigma\_g)^{1/2}\\big)
$$

其中 $\\mu\_r,\\Sigma\_r$ 与 $\\mu\_g,\\Sigma\_g$
分别为真实、生成图像特征的均值与协方差；样本数要足够（通常
5 万），否则估计有偏。更多见 [图像质量指标](1744_ML_Metrics_Image_Quality.md)。

## 在视觉任务中的应用

  - 数据增强与缺陷合成：生成罕见缺陷图像，见
    [缺陷图片生成](0403_x_DefectGen.md)、[异常缺陷生成](0517_ML_Tasks_Image_Anomaly_Synthesis.md)；
  - 异常检测：GANomaly、AnoGAN 利用重建误差；
  - 图像翻译、风格迁移、超分、修复；
  - 与 [VAE](1136_LM_Diffusion_VAE.md)、扩散模型对比：GAN
    采样快（单次前向）、画质锐，但训练不稳、覆盖面（多样性）较差；扩散模型稳定且多样，但采样慢。目前图像生成已大量转向扩散与自回归模型，GAN
    仍用于实时、轻量场景（超分、人脸）。

## 最小例子

``` python
for real in loader:
    # 1) 训练 D
    fake = G(torch.randn(B, z_dim)).detach()
    loss_d = bce(D(real), ones) + bce(D(fake), zeros)
    opt_d.zero_grad(); loss_d.backward(); opt_d.step()
    # 2) 训练 G (非饱和损失)
    loss_g = bce(D(G(torch.randn(B, z_dim))), ones)
    opt_g.zero_grad(); loss_g.backward(); opt_g.step()
```

## Reference

  - [Goodfellow et al., Generative Adversarial
    Networks](https://arxiv.org/abs/1406.2661)
  - [Radford et al., DCGAN](https://arxiv.org/abs/1511.06434)
  - [Arjovsky et al., Wasserstein GAN](https://arxiv.org/abs/1701.07875)
  - [Karras et al., A Style-Based Generator Architecture for GANs
    (StyleGAN)](https://arxiv.org/abs/1812.04948)
