-----

| Title     | ML PreP DataAug MixMosaic                              |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-07T14:45:15Z`                                 |
| Updated @ | `2026-12-07T15:01:44Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1746) |

-----

# Mixup、CutMix 与 Mosaic

这三种增强把多张图像混合在一起，是强正则化手段，能明显缓解过拟合、提升泛化。Mixup 与 CutMix 主要用于分类，Mosaic
主要用于检测。基础增强见 [基础数据增强](1745_ML_PreP_DataAug_Geometric.md)。

## Mixup

对两个样本按比例线性混合图像与标签：

$$ \\tilde x=\\lambda x\_i+(1-\\lambda)x\_j,\\qquad \\tilde y=\\lambda
y\_i+(1-\\lambda)y\_j,\\quad
\\lambda\\sim\\mathrm{Beta}(\\alpha,\\alpha) $$

其中：

  - $x\_i,x\_j$：两张图像；$y\_i,y\_j$：对应的 one-hot 标签
  - $\\lambda\\in\[0,1\]$：混合系数，服从 Beta 分布，$\\alpha$ 常取 0.2–1.0（越大混合越均匀）
  - 标签成为软标签，模型被鼓励在样本之间线性变化，决策边界更平滑

效果：减少对错标样本的记忆、提升校准度与对对抗样本的鲁棒性。缺点：混合后的图像不自然（鬼影），对检测、分割不直接适用（检测可对框取并集，如
YOLOX 中使用）。

## CutMix

把一张图的矩形区域裁剪并粘贴到另一张图上，标签按面积比例混合：

$$ \\tilde x=M\\odot x\_i+(1-M)\\odot x\_j,\\qquad \\tilde y=\\lambda
y\_i+(1-\\lambda)y\_j,\\quad \\lambda=1-\\frac{r\_wr\_h}{WH} $$

其中：

  - $M\\in{0,1}^{W\\times H}$：二值掩码，粘贴区域为 0；$\\odot$：逐元素相乘
  - $r\_w,r\_h$：粘贴区域的宽高，中心随机；$W,H$：图像宽高；$\\lambda$：保留的 $x\_i$ 像素比例

与 Mixup 的区别：保持局部像素真实（无鬼影），迫使模型利用局部特征（不依赖最显著的部位）。ImageNet 上 CutMix 通常优于
Mixup 与 Cutout，并且提升了检测、定位任务的迁移表现。

``` python
import numpy as np, torch
def cutmix(x, y, alpha=1.0):
    lam = np.random.beta(alpha, alpha); idx = torch.randperm(x.size(0))
    H, W = x.shape[2:]; r = np.sqrt(1 - lam); h, w = int(H * r), int(W * r)
    cy, cx = np.random.randint(H), np.random.randint(W)
    y1, y2, x1, x2 = max(cy - h // 2, 0), min(cy + h // 2, H), max(cx - w // 2, 0), min(cx + w // 2, W)
    x[:, :, y1:y2, x1:x2] = x[idx, :, y1:y2, x1:x2]
    lam = 1 - (y2 - y1) * (x2 - x1) / (H * W)       # 按实际面积修正
    return x, y, y[idx], lam                          # 损失: lam*CE(out,y) + (1-lam)*CE(out,y[idx])
```

## Mosaic

Mosaic 把 4 张训练图像随机缩放、裁剪后拼成一张大图，同时拼接对应的标注框（YOLOv4 提出，Ultralytics YOLO
默认使用）。

``` mermaid
flowchart LR
    A[图 1] --> M["随机中心点 (xc, yc)"]
    B[图 2] --> M
    C[图 3] --> M
    D[图 4] --> M
    M --> O["拼成 2S x 2S 画布, 随机缩放/裁剪回 S x S, 框同步变换"]
```

图中：四张图围绕随机中心拼接到一张大画布，再随机仿射变换并裁剪回训练尺寸，框同步平移缩放，裁到边界外的框被截断或丢弃。

好处：

  - 一张图包含 4 个场景的物体，上下文多样，增加每批次的目标数量；
  - 目标被缩小，小目标更多，有利于检测小目标；
  - 批大小相同时，BN 的统计量见到更多样的内容（等效更大批量）；
  - 背景与目标位置多变，降低对位置的依赖。

局限与使用：

  - 拼接图不符合真实图像的统计，训练末期应关闭（Ultralytics 的 `close_mosaic=10` 最后 10 个 epoch
    关闭），让模型适应真实分布，常带来精度提升；
  - 对需要全局上下文的任务（如大目标、分割、全景）不一定有益；
  - 目标被切断的小碎片框需过滤（面积或宽高比阈值）；
  - 变体：MixUp + Mosaic 组合（YOLOX）、Mosaic-9、CopyPaste。

## 对比

| 方法         | 混合方式   | 标签处理    | 主要任务      | 特点              |
| ---------- | ------ | ------- | --------- | --------------- |
| Mixup      | 整图线性叠加 | 软标签（线性） | 分类（检测需适配） | 平滑决策边界，图像不自然    |
| CutMix     | 区域替换   | 按面积软标签  | 分类、定位     | 局部真实，鼓励利用多个区域   |
| Mosaic     | 4 图拼接  | 框同步变换   | 检测        | 增加目标数与上下文，小目标友好 |
| Copy-Paste | 目标实例粘贴 | 同步实例/框  | 实例分割、检测   | 增加稀有类别实例        |

表中对比各方法；实践中分类用 CutMix + Mixup，检测用 Mosaic + 基础增强，并在最后阶段关闭强增强。

## 注意事项

1.  强混合增强需要更长的训练轮数才能收敛（分类通常 300 epoch 以上），短训练可能反而降低精度；
2.  小数据或类别细微差别（细粒度，见 [细粒度识别](1700_ML_Tasks_Image_FineGrained.md)）任务需谨慎使用
    Mixup/CutMix，会混淆判别性局部；
3.  与标签平滑、随机深度等正则合用时注意总体正则强度；
4.  评估必须在无混合的原始验证集上进行。

## Reference

  - [Zhang et al., mixup: Beyond Empirical Risk
    Minimization](https://arxiv.org/abs/1710.09412)
  - [Yun et al., CutMix](https://arxiv.org/abs/1905.04899)
  - [Bochkovskiy et al., YOLOv4](https://arxiv.org/abs/2004.10934)
  - [Ghiasi et al., Simple Copy-Paste is a Strong Data Augmentation
    Method](https://arxiv.org/abs/2012.07177)
