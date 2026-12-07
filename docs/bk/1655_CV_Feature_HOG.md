-----

| Title     | CV Feature HOG                                         |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-07T14:15:29Z`                                 |
| Updated @ | `2026-12-07T14:55:09Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1655) |

-----

# HOG 特征与行人检测

HOG（Histogram of Oriented Gradients）用局部梯度方向的统计描述物体的外形，是 Dalal 与 Triggs
2005 年为行人检测提出的，直到深度学习之前一直是目标检测的主流特征。

## 计算流程

``` mermaid
flowchart LR
    A[灰度/伽马归一化] --> B[计算梯度]
    B --> C[8x8 cell 内方向直方图]
    C --> D[2x2 cell 组成 block 归一化]
    D --> E[拼接所有 block 得到特征向量]
```

图中：先算梯度，再在小格（cell）里统计方向直方图，把相邻的 cell 组成 block 做归一化以抵抗光照变化，最后串联成特征。

1.  梯度：用 $\[-1,0,1\]$ 核求 $G\_x,G\_y$：

$$ |G|=\\sqrt{G\_x^2+G\_y^2},\\qquad \\theta=\\arctan\\frac{G\_y}{G\_x}
$$

其中：

  - $G\_x,G\_y$：水平、垂直方向的梯度
  - $|G|$：梯度幅值；$\\theta$：梯度方向（行人检测用无符号方向 0–180°）

<!-- end list -->

2.  cell 直方图：每个 8×8 cell 内，把每个像素按方向投票到 9 个 bin，权重为梯度幅值（并在相邻 bin 间线性插值）。
3.  block 归一化：16×16（2×2 个 cell）为一个 block，步长 8，对 block 内 4×9=36 维向量做 L2
    归一化：

$$ v\\leftarrow \\frac{v}{\\sqrt{\\lVert v\\rVert\_2^2+\\epsilon^2}} $$

其中 $\\epsilon$ 是防止除零的小常数。block 之间重叠，每个 cell 会以不同归一化被多次编码。

4.  对 64×128 的检测窗口：横向 7 个 block、纵向 15 个 block，共
    $7\\times15\\times36=3780$ 维。

## HOG + SVM 行人检测

  - 训练：以行人窗口为正样本、不含行人的随机窗口为负样本，训练线性 [SVM](0115_ML_OML_SVM.md)。
  - 难例挖掘（bootstrapping）：用初步训练的模型扫描负样本图，把误检窗口加回负样本，再训练一轮，可显著降低误检。
  - 检测：在多尺度图像金字塔（见 [图像金字塔](1641_Media_Image_Pyramid.md)）上滑动窗口，对每个窗口的 HOG
    打分，超过阈值则保留，再用 [NMS](1692_ML_Tasks_Image_Detection_NMS.md) 去重。

OpenCV 内置行人检测器：

``` python
hog = cv2.HOGDescriptor()
hog.setSVMDetector(cv2.HOGDescriptor_getDefaultPeopleDetector())
rects, weights = hog.detectMultiScale(img, winStride=(8, 8), scale=1.05)
```

## 优缺点

| 优点           | 缺点            |
| ------------ | ------------- |
| 对光照和小的几何形变鲁棒 | 对大幅旋转、遮挡不鲁棒   |
| 计算简单，无需 GPU  | 滑窗 + 多尺度，速度较慢 |
| 可解释性好        | 精度远低于 CNN 检测器 |

表中为 HOG 的典型利弊。其思想（局部梯度方向统计 + 块归一化）后来被 CNN 的前几层自动学到，DPM 检测器也是在 HOG
基础上发展而来。

## Reference

  - [Dalal & Triggs, Histograms of Oriented Gradients for Human
    Detection](https://lear.inrialpes.fr/people/triggs/pubs/Dalal-cvpr05.pdf)
  - [OpenCV
    HOGDescriptor](https://docs.opencv.org/4.x/d5/d33/structcv_1_1HOGDescriptor.html)
