-----

| Title     | ML SSL MAE                                             |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-07T14:21:55Z`                                 |
| Updated @ | `2026-12-07T14:56:41Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1678) |

-----

# MAE 掩码自编码器

MAE（Masked Autoencoder，He 等 2021）把 NLP 中 BERT 的“遮住再预测”搬到视觉：随机遮挡图像的大部分
patch，让模型重建被遮挡内容，从而学到好的表示。

## 结构

``` mermaid
flowchart LR
    I[图像] --> P[切分 patch]
    P --> M[随机遮挡 75%]
    M --> E["编码器 ViT: 只处理可见 25%"]
    E --> D["解码器: 加入 mask token, 轻量"]
    D --> R[重建像素]
```

图中：编码器只看可见的 patch，因此计算量大幅降低；轻量解码器把编码特征与 mask token
拼接后重建被遮挡的像素；预训练结束后丢弃解码器，只保留编码器用于下游。

## 设计要点

| 设计          | 原因                                      |
| ----------- | --------------------------------------- |
| 掩码比例很高（75%） | 图像冗余大，遮少了任务太简单，可由邻近插值得到；高比例迫使模型理解整体语义   |
| 编码器只处理可见块   | 不输入 mask token，训练加速约 3 倍以上，且训练-测试输入分布一致 |
| 轻量非对称解码器    | 解码器只用于预训练，可小很多                          |
| 以像素为目标      | 简单有效；可选对每个 patch 做归一化（均值方差归一化）提升表示质量    |

表中四行是 MAE 的主要设计及其理由。损失只在被遮挡的 patch 上计算：

$$
\\mathcal{L}=\\frac{1}{|\\mathcal{M}|}\\sum\_{i\\in\\mathcal{M}}\\lVert
\\hat x\_i-x\_i\\rVert\_2^2 $$

其中：

  - $\\mathcal{M}$：被遮挡 patch 的集合；$x\_i$：第 $i$ 个 patch 的（归一化后）真实像素
  - $\\hat x\_i$：解码器预测的像素；使用 MSE

## 与对比学习的比较

| 方面    | 对比学习（SimCLR / MoCo） | MAE               |
| ----- | ------------------- | ----------------- |
| 依赖    | 强数据增强、负样本           | 几乎不依赖增强           |
| 学到的表示 | 线性可分性更好             | 线性探测较弱，但微调后很强     |
| 训练成本  | 大批量或队列              | 高效（只编码 25% patch） |
| 适合    | 线性评估、少样本            | 微调、密集预测           |

表中说明：MAE 的特征线性探测不如对比学习，但微调后在 ImageNet 上可达 ViT-L 85.9%、ViT-H 87.8%（仅用
ImageNet-1K 数据）。对比见 [对比学习](1677_ML_SSL_Contrastive.md)。

## 扩展

  - VideoMAE：视频遮挡比例可达 90%，利用时间冗余。
  - SimMIM：更简单的掩码图像建模，直接线性解码。
  - ConvNeXt V2 的 FCMAE：把掩码预训练用于卷积网络，见
    [ConvNeXt](1671_ML_Tasks_Image_Classification_ConvNeXt.md)。
  - 作为骨干使用：[ViT](0223_ML_Transformer_ViT.md) 经 MAE 预训练后迁移到检测、分割。

## 代码要点

``` python
# 随机选取 25% 可见 patch
noise = torch.rand(B, N)
ids_shuffle = noise.argsort(dim=1)
ids_keep = ids_shuffle[:, :int(N * 0.25)]
x_visible = torch.gather(x, 1, ids_keep.unsqueeze(-1).expand(-1, -1, D))
```

## Reference

  - [He et al., Masked Autoencoders Are Scalable Vision
    Learners](https://arxiv.org/abs/2111.06377)
  - [Tong et al., VideoMAE](https://arxiv.org/abs/2203.12602)
  - [Xie et al., SimMIM](https://arxiv.org/abs/2111.09886)
