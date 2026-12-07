-----

| Title     | ML Tasks Image FineGrained                             |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-07T14:29:00Z`                                 |
| Updated @ | `2026-12-07T14:58:36Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1700) |

-----

# 细粒度图像识别

细粒度识别（Fine-Grained Visual Categorization,
FGVC）要区分同一大类下的子类，如鸟的品种、汽车型号、飞机型号、缺陷子类型。特点：类间差异细微、类内差异（姿态、光照）大，且标注昂贵（需要专家）。

## 难点

  - 判别信息集中在少数局部（鸟喙、翅膀纹理、车灯形状），全局特征容易被背景和姿态淹没。
  - 数据少、类别多，普通分类网络易过拟合。

## 解决思路：先找局部，再看细节

``` mermaid
flowchart LR
    I[整图] --> L["定位判别区域 (注意力/检测)"]
    L --> C["裁剪局部并放大"]
    C --> F[局部特征]
    I --> G[全局特征]
    F --> M[融合]
    G --> M
    M --> P[分类]
```

图中：先用定位模块找到最有判别力的局部区域，裁剪放大后再提特征，与全局特征融合后分类。

### 主要方法

| 类别                | 代表                    | 思路                                                          |
| ----------------- | --------------------- | ----------------------------------------------------------- |
| 强监督               | Part R-CNN            | 使用人工标注的部位框与关键点训练，精度高但标注代价大                                  |
| 弱监督定位             | RA-CNN、NTS-Net、WS-DAN | 只用类别标签，由网络自己学习找出判别区域                                        |
| 高阶特征              | Bilinear CNN          | 两个网络特征做外积，捕获局部特征的两两交互                                       |
| 注意力 / Transformer | TransFG、FFVT          | 利用 ViT 的注意力选择最重要的 patch，见 [ViT](0223_ML_Transformer_ViT.md) |
| 数据与训练             | 渐进式多粒度（PMG）、渐进拼图      | 先学习小局部再逐步扩大到全局                                              |

表中按监督强度与思路列出代表方法。

### 双线性池化

$$ B=\\sum\_{l}f\_A(l),f\_B(l)^{\\top} $$

其中：

  - $f\_A(l),f\_B(l)$：两个特征提取器在位置 $l$ 的特征（向量）；外积后对所有位置求和
  - $B$：二阶特征矩阵，编码两组特征通道之间的共现关系，再展平并做符号平方根与 L2 归一化

计算量与维度很大（$C^2$），后续有压缩双线性池化等降维。

### ViT 注意力选择 patch

TransFG 用各层注意力权重逐层相乘得到每个 patch 的重要性，选出最重要的若干 patch，在最后一层 Transformer
上单独处理，聚焦判别局部。也可用自监督特征（见
[DINOv2](1679_ML_SSL_DINOv2.md)）的注意力图作为定位线索。

## 实践建议

1.  先用强预训练模型迁移学习（见 [迁移学习](1676_ML_Transfer_Finetune.md)），提升输入分辨率（448 而非
    224），往往比换复杂结构更有效。
2.  数据增强以保持局部纹理为主：随机裁剪、轻度颜色抖动；谨慎使用会破坏纹理的增强。
3.  加入标签平滑或 Mixup 缓解过拟合；使用度量学习损失辅助区分近类。
4.  误差分析：看混淆矩阵，找最易混淆的类对，补充这些类别的数据或标注细粒度属性。
5.  数据集：CUB-200-2011（鸟）、Stanford Cars、FGVC-Aircraft、iNaturalist（长尾，见
    [长尾识别](1701_ML_Tasks_Image_LongTail.md)）。

## 工业场景

缺陷分级、零件型号识别本质是细粒度问题：局部放大（切块、高分辨率相机）+ 局部注意力往往比单纯加深网络更有效。

## Reference

  - [Fu et al., Look Closer to See Better:
    RA-CNN](https://arxiv.org/abs/1705.09215)
  - [He et al., TransFG: A Transformer Architecture for Fine-grained
    Recognition](https://arxiv.org/abs/2103.07976)
  - [Lin et al., Bilinear CNN Models for Fine-grained Visual
    Recognition](https://arxiv.org/abs/1504.07889)
