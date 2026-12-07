-----

| Title     | ML Tasks Image LongTail                                |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-07T14:29:04Z`                                 |
| Updated @ | `2026-12-07T14:58:41Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1701) |

-----

# 长尾识别

真实数据的类别分布往往呈长尾：少数头部类拥有大量样本，大量尾部类只有很少样本（缺陷类型、野生动物、iNaturalist）。直接训练会让模型偏向头部类，尾部类召回率很低。

## 问题刻画

  - 不平衡因子 $\\rho=N\_{max}/N\_{min}$，如 CIFAR-100-LT 取 10–200。
  - 评估时需要在类别均衡的测试集上，按头部（many）、中部（medium）、尾部（few）三段分别报告精度。
  - 常用 [分类指标](0137_ML_Metrics_Classification.md) 中的宏平均
    F1、平衡准确率（各类召回率的均值）。

## 重采样（Re-sampling）

调整训练时每类的采样概率：

| 方法     | 做法                       | 风险        |
| ------ | ------------------------ | --------- |
| 过采样    | 重复尾部类样本                  | 过拟合尾部少量样本 |
| 欠采样    | 丢弃头部类样本                  | 丢失头部信息    |
| 类别平衡采样 | 先均匀采样类别再采样样本             | 同上        |
| 平方根采样  | 概率正比于 $n\_c^{q}$，$q=0.5$ | 折中        |

表中四种方式；采样概率统一为：

$$ p\_c=\\frac{n\_c^{,q}}{\\sum\_{j}n\_j^{,q}} $$

其中：

  - $n\_c$：类别 $c$ 的样本数；$q$ 取 1 为实例平衡（原始分布），$q=0$ 为类别平衡，$q=0.5$ 为平方根采样

结合数据增强（尤其对尾部类使用更强增强）与 Mixup / CutMix 能缓解过采样的过拟合。

## 重加权（Re-weighting）

在损失中给不同类别不同权重：

  - 逆频率：$w\_c\\propto1/n\_c$，权重过大会使训练不稳。
  - 有效样本数（Class-Balanced Loss）：

$$ E\_n=\\frac{1-\\beta^{n}}{1-\\beta},\\qquad
w\_c=\\frac{1-\\beta}{1-\\beta^{n\_c}} $$

其中：

  - $n\_c$：类别 $c$ 的样本数；$\\beta\\in\[0,1)$：控制重叠程度（常取 0.99–0.9999）
  - $E\_n$：有效样本数，考虑到样本间存在信息重叠，增长会饱和，比简单逆频率更平缓

## 长尾损失函数

| 损失               | 思路                                                                            |
| ---------------- | ----------------------------------------------------------------------------- |
| Focal Loss       | 降低易分类样本权重，见 [Focal Loss](0284_ML_Arch_Func_LossFunction_FocalLoss.md)，间接关注难样本 |
| LDAM             | 为尾部类设置更大的间隔：$\\Delta\_c\\propto n\_c^{-1/4}$                                  |
| Logit Adjustment | 按类先验调整 logit，训练时加 $\\tau\\log\\pi\_c$ 或测试时减去                                  |
| Balanced Softmax | 在 softmax 中引入类别先验：$\\frac{n\_c e^{z\_c}}{\\sum\_j n\_je^{z\_j}}$              |

表中后两种理论上等价于对先验偏差做校正。Logit Adjustment 的损失为：

$$
\\mathcal{L}=-\\log\\frac{e^{z\_y+\\tau\\log\\pi\_y}}{\\sum\_{c}e^{z\_c+\\tau\\log\\pi\_c}}
$$

其中 $z\_c$ 为类别 $c$ 的 logit，$\\pi\_c=n\_c/N$ 为类先验，$\\tau$
为调节系数；训练时加上先验，预测时直接用
$z\_c$，相当于给尾部类“补偿”。

## 解耦训练

Kang 等发现：表示学习用原始分布（实例平衡）训练效果最好，只是分类器带有偏差。因此：

1.  阶段一：用实例平衡采样训练骨干网络学习表示。
2.  阶段二：冻结骨干，用类别平衡采样重新训练分类器（cRT）或对分类器权重范数归一化（τ-normalization、LWS）。

此外还有：迁移头部类知识给尾部（OLTR）、多专家模型（RIDE、SADE）、自监督预训练缓解不平衡（见
[对比学习](1677_ML_SSL_Contrastive.md)）、基于 CLIP 的方法（见
[少样本](1702_ML_Tasks_Image_FewShot.md)）。

## 目标检测与工业场景

检测里的长尾（LVIS 数据集，见
[LVIS](0094_Datasets_Image2D_Segmentation_LVIS.md)）常用重复因子采样（RFS）、Equalization
Loss；工业缺陷数据尤为不平衡，常用重采样 + 缺陷合成（见
[异常缺陷生成](0517_ML_Tasks_Image_Anomaly_Synthesis.md)）+ 异常检测。

## Reference

  - [Cui et al., Class-Balanced Loss Based on Effective Number of
    Samples](https://arxiv.org/abs/1901.05555)
  - [Cao et al., Learning Imbalanced Datasets with
    Label-Distribution-Aware Margin
    Loss](https://arxiv.org/abs/1906.07413)
  - [Kang et al., Decoupling Representation and Classifier for
    Long-Tailed Recognition](https://arxiv.org/abs/1910.09217)
  - [Menon et al., Long-tail Learning via Logit
    Adjustment](https://arxiv.org/abs/2007.07314)
