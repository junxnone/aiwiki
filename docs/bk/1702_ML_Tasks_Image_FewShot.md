-----

| Title     | ML Tasks Image FewShot                                 |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-07T14:29:08Z`                                 |
| Updated @ | `2026-12-07T14:58:45Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1702) |

-----

# 少样本学习：原型网络与 CLIP

少样本学习（Few-Shot Learning）要求模型只看每类 1–5 个标注样本就能识别新类别。典型设定为 N-way
K-shot：每个任务有 $N$ 个类别、每类 $K$ 个支持样本（support），对查询样本（query）分类。

## 元学习视角

训练时模拟测试：反复采样“小任务”（episode），让模型学会“如何从少量样本学习”，而不是记忆具体类别。训练类与测试类互不重叠。

## 原型网络（Prototypical Networks）

思想：学习一个嵌入空间，每个类别的表示是其支持样本嵌入的均值（原型），查询样本按到各原型的距离分类。

$$ c\_k=\\frac{1}{|S\_k|}\\sum\_{(x\_i,y\_i)\\in
S\_k}f\_\\phi(x\_i),\\qquad p(y=k\\mid
x)=\\frac{\\exp\\big(-d(f\_\\phi(x),c\_k)\\big)}{\\sum\_{k'}\\exp\\big(-d(f\_\\phi(x),c\_{k'})\\big)}
$$

其中：

  - $S\_k$：类别 $k$ 的支持集；$f\_\\phi$：嵌入网络（如 ResNet）；$c\_k$：类别 $k$ 的原型
  - $d$：距离，通常用欧氏距离的平方
  - 以上 softmax 对查询样本到各原型的距离分类，用交叉熵训练 $\\phi$

<!-- end list -->

``` mermaid
flowchart LR
    S[支持样本] --> E1[嵌入网络]
    E1 --> P["每类取均值: 原型 c_k"]
    Q[查询样本] --> E2[嵌入网络]
    E2 --> D["到各原型距离"]
    P --> D
    D --> Y[softmax 分类]
```

图中：支持集和查询集共用同一嵌入网络，原型由支持集嵌入求均值得到，查询样本与各原型比较距离。

特点：简单、无需在新类上微调、推理只需要一次前向；与度量学习方法（[Siamese
Network](0153_ML_Tasks_Image_Retrieval_CBIR_SiameseNetwork.md)、[Triplet
Network](0156_ML_Tasks_Image_Retrieval_CBIR_TripletNetwork.md)）一脉相承。其他代表：Matching
Networks、Relation Network、MAML（基于梯度的元学习）。

## 现代做法：预训练表示 + 简单分类器

大量研究（如 Chen 等的 *A Closer Look at Few-shot
Classification*）发现：一个在大数据上预训练好的骨干，配合简单的线性分类器或最近原型分类，往往优于复杂的元学习方法。表示质量比元学习算法更重要。

因此现在的少样本通常这样做：

1.  用 [DINOv2](1679_ML_SSL_DINOv2.md) / CLIP 等强预训练模型提取特征。
2.  对支持样本特征求原型或训练逻辑回归，对查询样本分类。

## 基于 CLIP 的少样本

[CLIP](0448_paper_CLIP.md) 把图像和文本映射到同一空间，使得即使没有图像样本也能零样本分类：把类别名写成提示词“a
photo of a {class}”，用文本嵌入作为分类器权重：

$$ p(y=k\\mid
x)=\\frac{\\exp\\big(\\cos(f\_{img}(x),f\_{txt}(t\_k))/\\tau\\big)}{\\sum\_{j}\\exp\\big(\\cos(f\_{img}(x),f\_{txt}(t\_j))/\\tau\\big)}
$$

其中：

  - $f\_{img},f\_{txt}$：CLIP 图像、文本编码器；$t\_k$：类别 $k$ 的文本提示
  - $\\tau$：温度；$\\cos$：余弦相似度

加入少量样本后的改进：

| 方法           | 做法                                                          |
| ------------ | ----------------------------------------------------------- |
| Linear Probe | 在冻结的图像特征上训练线性分类器                                            |
| CoOp         | 把提示词中的上下文词改为可学习向量，用少量样本训练，保持 CLIP 冻结                        |
| Tip-Adapter  | 构建支持样本的特征缓存模型，与零样本文本分类器的预测融合，无需训练                           |
| CLIP-Adapter | 在特征后加轻量残差适配器                                                |
| 微调           | 见 [CLIP Finetune](0487_paper_CLIP_Finetune.md)，需谨慎防止破坏预训练表示 |

表中各方法在使用的训练量上依次变化：Tip-Adapter 免训练，CoOp 只训少量提示参数。

## 应用建议

  - 样本极少且类别可用文字描述：直接用 CLIP 零样本，再用 1–4 张图增强。
  - 类别难以用文字描述（具体零件、缺陷）：用 DINOv2 特征 + 最近原型 / 线性头。
  - 少量数据 + 需要定位：用开放词汇检测（见
    [OWL-ViT](1688_ML_Tasks_Image_Detection_OWLViT.md)）或 SAM 辅助。
  - 微调策略见 [迁移学习](1676_ML_Transfer_Finetune.md)；类别不均衡见
    [长尾识别](1701_ML_Tasks_Image_LongTail.md)。

## Reference

  - [Snell et al., Prototypical Networks for Few-shot
    Learning](https://arxiv.org/abs/1703.05175)
  - [Chen et al., A Closer Look at Few-shot
    Classification](https://arxiv.org/abs/1904.04232)
  - [Zhou et al., Learning to Prompt for Vision-Language Models
    (CoOp)](https://arxiv.org/abs/2109.01134)
  - [Zhang et al., Tip-Adapter](https://arxiv.org/abs/2207.09519)
