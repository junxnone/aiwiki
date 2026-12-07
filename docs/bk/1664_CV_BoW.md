-----

| Title     | CV BoW                                                 |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-07T14:17:56Z`                                 |
| Updated @ | `2026-12-07T14:55:44Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1664) |

-----

# 视觉词袋 BoW

把文本领域的“词袋”思想搬到图像：局部特征相当于“单词”，一张图就是“单词出现次数”的统计，从而可以用经典分类器做图像分类与检索。

## 基本思想

``` mermaid
flowchart LR
    A[训练图像] --> B[提取局部特征 SIFT]
    B --> C[聚类得到视觉词典]
    C --> D[每张图统计词频直方图]
    D --> E[训练分类器 SVM]
    F[新图像] --> G[特征 -> 最近视觉词 -> 直方图]
    G --> E
    E --> H[类别]
```

图中：离线阶段用聚类生成视觉词典，并把每张训练图编码成直方图训练分类器；在线阶段把新图同样编码后送入分类器。

## 步骤

1.  提取特征：对每张图提取局部描述子，如 [SIFT](0069_CV_Feature_SIFT.md)（也可密集采样）。
2.  建词典：把所有训练描述子用 k-means 聚成 $K$ 个簇（常取 500–5000），簇中心称为“视觉单词”。
3.  编码：对一张图的每个描述子找最近的视觉单词，统计各单词出现次数，得到 $K$ 维直方图。
4.  归一化：L1 / L2 归一化，使不同描述子数量的图可比较；常用 TF-IDF 加权降低高频无信息单词的权重：

$$ \\text{tf-idf}*{i}=\\frac{n*{i}}{n}\\cdot\\ln\\frac{N}{N\_i} $$

其中：

  - $n\_i$：该图中单词 $i$ 的出现次数；$n$：该图的总单词数
  - $N$：图像库总数；$N\_i$：包含单词 $i$ 的图像数
  - 越是只在少数图中出现的单词，权重越大

<!-- end list -->

5.  分类：用 SVM（线性核或直方图交叉核 / χ² 核）训练，见 [SVM](0115_ML_OML_SVM.md)。

## 局限与改进

| 局限        | 改进                                                                                 |
| --------- | ---------------------------------------------------------------------------------- |
| 丢失空间位置信息  | 空间金字塔匹配（SPM）：在多个网格层级分别统计直方图再拼接                                                     |
| 硬分配造成量化误差 | 软分配、稀疏编码、VLAD / Fisher Vector，见 [VLAD](0154_ML_Tasks_Image_Retrieval_CBIR_VLAD.md) |
| 词典大小难选    | 层次 k-means（词汇树）                                                                    |

表中每行对应一个缺点及改进方法，VLAD、Fisher 是 BoW 的直接后续。

## 检索中的应用

BoW 同样用于图像检索：以倒排索引存储“视觉单词 → 图片列表”，查询时仅比较共享单词的图片，非常高效；这也是 SLAM
中回环检测（DBoW2）的基础，见 [回环检测](1728_3D_Algos_SLAM.md)。更现代的检索见
[CBIR](0155_ML_Tasks_Image_Retrieval_CBIR.md)。

深度学习之后，BoW + SVM 的分类精度被 CNN 超越，但这种“局部特征聚合成全局描述”的思路仍然延续在 NetVLAD 等方法中。

## Reference

  - [Csurka et al., Visual Categorization with Bags of
    Keypoints](https://www.xrce.xerox.com/Publications/Attachments/2004-010/2004_010.pdf)
  - [Sivic & Zisserman, Video
    Google](https://www.robots.ox.ac.uk/~vgg/publications/papers/sivic03.pdf)
  - [OpenCV
    BOWKMeansTrainer](https://docs.opencv.org/4.x/d2/d6e/classcv_1_1BOWKMeansTrainer.html)
