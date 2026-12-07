-----

| Title     | ML Transfer Finetune                                   |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-07T14:21:47Z`                                 |
| Updated @ | `2026-12-07T14:56:32Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1676) |

-----

# 视觉迁移学习与微调

从头训练需要大量标注数据。迁移学习利用在大数据集（ImageNet、LAION
等）上预训练的模型，把已学到的通用特征迁移到目标任务，数据少时尤其有效。

## 三种使用方式

| 方式                 | 做法                                | 适用              |
| ------------------ | --------------------------------- | --------------- |
| 特征提取               | 冻结整个主干，只取其输出特征，训练外部分类器（如逻辑回归、SVM） | 数据极少，目标域与预训练域接近 |
| 线性探测（Linear Probe） | 冻结主干，仅训练新的线性分类头                   | 评估表示质量；数据少      |
| 微调（Fine-tuning）    | 解冻部分或全部层，用小学习率继续训练                | 数据中等，目标域有差异     |

表中从上到下可训练参数递增，对数据量的要求也递增，过拟合风险随之上升。

## 加载预训练权重与冻结策略

``` python
import torchvision, torch.nn as nn
m = torchvision.models.resnet50(weights="IMAGENET1K_V2")
m.fc = nn.Linear(m.fc.in_features, num_classes)        # 替换分类头
for p in m.parameters(): p.requires_grad = False        # 冻结全部
for p in m.fc.parameters(): p.requires_grad = True      # 只训练头
```

要点：

  - 预处理必须与预训练一致：输入尺寸、均值/方差、通道顺序（见 [BGR 与
    RGB](1665_OpenCV_Python_NumPy.md)）。
  - 替换分类头时随机初始化新层，其余载入预训练权重（`strict=False` 加载时注意打印缺失/多余键）。
  - BatchNorm：冻结主干时仍需 `model.eval()` 固定 BN 统计量，否则小批次下统计量漂移；微调时若 batch
    很小，建议冻结 BN 或使用 GroupNorm。
  - 常用策略是两阶段：先训练头若干个 epoch，再解冻全部或后几层以更低学习率微调，见
    [BatchNorm](0614_ML_Op_Norm_BatchNorm.md)。

## 分层学习率

浅层学到通用的边缘、纹理特征，深层偏任务特定，微调时应对深层用较大学习率、对浅层用较小学习率：

$$ \\eta\_l=\\eta\_{base}\\cdot\\gamma^{,L-l} $$

其中：

  - $\\eta\_l$：第 $l$ 层的学习率；$\\eta\_{base}$：最后一层（分类头）的学习率
  - $L$：总层数；$\\gamma\\in(0,1)$：层衰减系数（LLRD，Layer-wise LR Decay），ViT 微调常取
    0.65–0.85

PyTorch 通过 optimizer 的参数组实现：

``` python
opt = torch.optim.AdamW([
    {"params": backbone.parameters(), "lr": 1e-5},
    {"params": head.parameters(),     "lr": 1e-3}], weight_decay=0.05)
```

## 小数据集微调

  - 学习率：微调使用比从头训练小 10–100 倍的学习率（如 1e-4–1e-5），并用 warmup + 余弦衰减。
  - 数据增强：翻转、裁剪、颜色抖动，必要时用 Mixup / CutMix（见
    [AutoAugment](0256_ML_PreP_DataAug_AutoAugment.md)）。
  - 早停与验证：用验证集监控，避免过拟合。
  - 目标域差异大（医学、遥感、工业）：解冻更多层；差异小：仅训练头。
  - 数据极少（每类几张）：使用线性探测、k-NN 或基于 CLIP 的少样本方法（见
    [少样本](1702_ML_Tasks_Image_FewShot.md)）。
  - 更省资源：参数高效微调（LoRA、Adapter、VPT），冻结主干仅训练少量参数。

## 选择流程

``` mermaid
flowchart TD
    A[目标数据量] --> B{< 100 张/类?}
    B -- 是 --> C[特征提取 / 线性探测 / 少样本]
    B -- 否 --> D{目标域与预训练差异大?}
    D -- 小 --> E[冻结主干, 训练头, 再小学习率微调]
    D -- 大 --> F[全量微调 + 分层学习率]
```

图中：先看数据量，再看域差异，决定冻结和微调的深度。

## Reference

  - [Kornblith et al., Do Better ImageNet Models Transfer
    Better?](https://arxiv.org/abs/1805.08974)
  - [PyTorch Transfer Learning
    Tutorial](https://pytorch.org/tutorials/beginner/transfer_learning_tutorial.html)
  - [LoRA](0406_LM_FT_LoRA.md)
