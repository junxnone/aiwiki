-----

| Title     | ML SSL Contrastive                                     |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-07T14:21:51Z`                                 |
| Updated @ | `2026-12-07T14:56:36Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1677) |

-----

# 对比学习：SimCLR 与 MoCo

自监督学习不需要标注，通过设计“代理任务”学到表示。对比学习让同一图像的不同增强视图（正样本对）在特征空间靠近，不同图像（负样本）远离。

## 核心：InfoNCE 损失

$$
\\mathcal{L}*i=-\\log\\frac{\\exp(\\mathrm{sim}(z\_i,z\_j)/\\tau)}{\\sum*{k\\ne
i}\\exp(\\mathrm{sim}(z\_i,z\_k)/\\tau)} $$

其中：

  - $z\_i,z\_j$：同一图像的两个增强视图的特征（正样本对），$z\_k$：其他图像的特征（负样本）
  - $\\mathrm{sim}(u,v)=u^{\\top}v/(\\lVert u\\rVert\\lVert
    v\\rVert)$：余弦相似度
  - $\\tau$：温度系数，越小越强调困难负样本

直觉：这是一个 $N$ 路分类，要在所有候选中把正样本选出来。

## SimCLR

``` mermaid
flowchart LR
    X[图像 x] --> A1[增强 t1] --> E1[编码器 f] --> P1[投影头 g] --> Z1[z_i]
    X --> A2[增强 t2] --> E2[编码器 f] --> P2[投影头 g] --> Z2[z_j]
    Z1 <-->|最大化相似| Z2
```

图中：同一图像生成两个增强视图，经共享的编码器和投影头得到两个向量，使二者相似，同批次其他样本视为负样本。

关键发现：

  - 增强组合至关重要：随机裁剪 + 颜色抖动最重要。
  - 加非线性投影头 $g$，下游用投影头之前的表示 $f$，效果明显更好。
  - 需要很大的批量（4096–8192）来提供足够的负样本，对算力要求高。

## MoCo

MoCo 用队列和动量编码器解决“大批量”的问题：

  - 字典队列：保存最近若干批次的 key 特征（如 65536 个）作为负样本，与批大小解耦。
  - 动量编码器：key 编码器不通过反向传播，而是用 query 编码器的指数滑动平均更新：

$$ \\theta\_k\\leftarrow m,\\theta\_k+(1-m),\\theta\_q $$

其中：

  - $\\theta\_q$：query 编码器参数（梯度更新）；$\\theta\_k$：key 编码器参数
  - $m$：动量系数，如 0.999，使 key 特征缓慢变化，队列内的特征保持一致

| 方法                                     | 负样本来源           | 批量要求 |
| -------------------------------------- | --------------- | ---- |
| SimCLR                                 | 同批次其他样本         | 很大   |
| MoCo v1/v2                             | 动量编码器队列         | 普通   |
| BYOL / SimSiam                         | 无负样本（预测器 + 停梯度） | 普通   |
| [DINO / DINOv2](1679_ML_SSL_DINOv2.md) | 自蒸馏，无负样本        | 普通   |

表中展示发展方向：逐渐去掉对大批量负样本的依赖。

## 使用

  - 预训练后在 ImageNet 上线性评估，SimCLR / MoCo v3 可达到接近有监督的精度。
  - 下游迁移（检测、分割）时通常微调整个网络，见 [迁移学习](1676_ML_Transfer_Finetune.md)。
  - 生成式自监督的另一路线见 [MAE](1678_ML_SSL_MAE.md)。
  - 多模态对比学习：[CLIP](0448_paper_CLIP.md) 把图像与文本作为正样本对。

## Reference

  - [Chen et al., A Simple Framework for Contrastive Learning of Visual
    Representations](https://arxiv.org/abs/2002.05709)
  - [He et al., Momentum Contrast for Unsupervised Visual Representation
    Learning](https://arxiv.org/abs/1911.05722)
  - [Grill et al., BYOL](https://arxiv.org/abs/2006.07733)
