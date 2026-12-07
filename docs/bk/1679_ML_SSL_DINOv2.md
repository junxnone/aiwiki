-----

| Title     | ML SSL DINOv2                                          |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-07T14:21:59Z`                                 |
| Updated @ | `2026-12-07T14:56:45Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1679) |

-----

# DINO 与 DINOv2

DINO（Self-Distillation with No labels）与 DINOv2 是 Meta
提出的自监督视觉表示学习方法。注意区分：DINO 在检测领域也指
[DETR 变体 DINO](0483_paper_DINO.md)，本文讲的是自监督的 DINO。

## DINO：无标签自蒸馏

``` mermaid
flowchart LR
    X[图像] --> G["全局裁剪 x2"]
    X --> L["局部裁剪 x多个"]
    G --> T[教师网络 EMA]
    G --> S[学生网络]
    L --> S
    T -->|"centering + sharpening"| PT[教师分布]
    S --> PS[学生分布]
    PS -->|"交叉熵: 与教师分布一致"| PT
```

图中：学生网络接收全局和局部裁剪，教师网络只接收全局裁剪；学生的输出分布要逼近教师的输出分布。教师参数是学生参数的指数滑动平均（EMA），不通过梯度更新。

$$ \\min\_{\\theta\_s}\\ \\sum\_{x\\in{x\_1^g,x\_2^g}}\\
\\sum\_{\\substack{x'\\in V\\x'\\ne x}}-P\_t(x)\\log P\_s(x') $$

其中：

  - $V$：所有裁剪（全局 + 局部）；$x^g$：全局裁剪
  - $P\_t,P\_s$：教师、学生输出的 softmax 概率分布
  - “局部到全局”的对应关系促使网络学习语义一致的表示

防止坍塌：对教师输出做中心化（减去滑动均值）以避免某一维度主导，并用低温度锐化避免均匀分布，两者平衡。

重要发现：使用 ViT 的 DINO 自注意力图能清晰地分割出前景物体，没有任何分割监督，也适合 k-NN 分类（ImageNet 上
ViT-S/8 达到约 78% k-NN）。

## DINOv2

DINOv2（2023）把这条路线扩展到大规模，目标是学到“开箱即用”的通用视觉特征：

| 改进 | 说明                                                      |
| -- | ------------------------------------------------------- |
| 数据 | 自动构建 1.42 亿张的 LVD-142M 精选数据集：用检索从海量未标注图中挑选与精选集相似的图并去重   |
| 目标 | 图像级 DINO 损失 + patch 级 iBOT 掩码预测 + KoLeo 正则（让特征在空间中分散均匀） |
| 训练 | 更大模型（ViT-g，11 亿参数）、Sinkhorn-Knopp 居中、高分辨率阶段             |
| 蒸馏 | 把大模型蒸馏到 ViT-S/B/L，小模型也有很好的质量                            |

表中四项是相对 DINO 的主要改进。

## 使用

冻结主干，仅训练线性头或轻量解码器，即可在多种任务上取得很强的结果：

``` python
import torch
model = torch.hub.load("facebookresearch/dinov2", "dinov2_vits14")
feats = model(img)                       # CLS 特征
patch = model.forward_features(img)["x_norm_patchtokens"]   # patch 特征
```

典型应用：

  - 图像检索 / 相似度（直接用 CLS 特征，见 [图像检索](0278_ML_Tasks_Image_Retrieval.md)）。
  - 语义分割、深度估计（冻结骨干 + 线性/DPT 头）。
  - 异常检测中作为特征提取器；[Depth Anything](1711_ML_Tasks_Image_Depth.md) 的编码器也是
    DINOv2。
  - 少样本分类与检索，见 [线性探测](1676_ML_Transfer_Finetune.md)。

## 与其他自监督方法

对比学习见 [SimCLR 与 MoCo](1677_ML_SSL_Contrastive.md)，掩码重建见
[MAE](1678_ML_SSL_MAE.md)。DINOv2 的特点：不依赖负样本、线性可分性好、密集特征质量高，而 MAE 更适合微调。

## Reference

  - [Caron et al., Emerging Properties in Self-Supervised Vision
    Transformers (DINO)](https://arxiv.org/abs/2104.14294)
  - [Oquab et al., DINOv2: Learning Robust Visual Features without
    Supervision](https://arxiv.org/abs/2304.07193)
  - [facebookresearch/dinov2](https://github.com/facebookresearch/dinov2)
