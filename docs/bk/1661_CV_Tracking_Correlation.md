-----

| Title     | CV Tracking Correlation                                |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-07T14:17:43Z`                                 |
| Updated @ | `2026-12-07T14:55:35Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1661) |

-----

# 相关滤波跟踪：KCF、CSRT 与 OTB 评测

单目标跟踪：第一帧给出目标框，之后逐帧预测其位置。相关滤波是深度学习之前最成功的一类实时跟踪方法。深度方法见 [孪生网络与
Transformer 跟踪](1704_ML_Tasks_Image_Tracking_SOT.md)。

## 相关滤波原理

训练一个滤波器 $w$，使它与目标图像块的相关响应是一个以目标中心为峰值的高斯，与背景的响应接近 0。这是一个岭回归问题：

$$ \\min\_{w}\\ \\sum\_{i}\\left\\lVert w\\star x\_i -
y\_i\\right\\rVert^2+\\lambda\\lVert w\\rVert^2 $$

其中：

  - $x\_i$：目标周围循环移位产生的训练样本；$y\_i$：对应的高斯标签，中心为 1
  - $\\star$：互相关；$\\lambda$：正则系数

利用循环矩阵可以在傅里叶域对角化，闭式解为（MOSSE）：

$$ \\hat W^{*}=\\frac{\\hat Y\\odot\\hat X^{*}}{\\hat X\\odot\\hat
X^{\*}+\\lambda} $$

其中：

  - $\\hat X,\\hat Y,\\hat W$：对应量的傅里叶变换；$^\*$ 表示复共轭；$\\odot$ 为逐元素乘
  - 全部计算只用 FFT 与逐点运算，复杂度 $O(N\\log N)$，因此速度可达数百 FPS

跟踪时：在上一帧位置附近的搜索窗里与新帧做相关，响应图峰值位置即新位置；随后用新位置的图像块对滤波器做加权滑动更新。可参考
[卷积与互相关](1634_CV_Math_Convolution.md) 理解“相关”。

## KCF

KCF（Kernelized Correlation Filter）在上述框架中加入：

  - 核技巧：用高斯核把特征映射到高维，提高判别能力，核矩阵同样是循环的，仍可在傅里叶域求解。
  - 多通道特征：用 HOG（见 [HOG](1655_CV_Feature_HOG.md)）代替原始灰度，对形变和光照更鲁棒。
  - 余弦窗：抑制循环移位引入的边界效应。

缺点：不处理尺度变化；目标被遮挡或快速运动超出搜索窗时易丢失；更新会被错误样本污染。

## CSRT

CSRT（Channel and Spatial Reliability Tracker）在相关滤波基础上：

  - 空间可靠性图：学习一个二值掩码，使滤波器只在目标内部区域起作用，能适应非矩形目标，缓解背景干扰。
  - 通道可靠性：给 HOG、颜色名等不同通道特征分配权重。
  - 估计尺度。

精度高于 KCF，速度较慢（几十 FPS）。

| 跟踪器   | 速度 | 精度 | 尺度自适应 |
| ----- | -- | -- | ----- |
| MOSSE | 极快 | 较低 | 否     |
| KCF   | 快  | 中  | 否     |
| CSRT  | 中  | 较高 | 是     |

表中三者在速度与精度间折中。OpenCV 用法：

``` python
tracker = cv2.TrackerCSRT_create()   # 或 cv2.TrackerKCF_create()
tracker.init(frame, bbox)
ok, bbox = tracker.update(next_frame)
```

## OTB 评测

OTB（Object Tracking Benchmark）包含 50/100
个序列，并标注了光照变化、尺度变化、遮挡、形变、运动模糊、快速运动等属性，用于分析跟踪器的优缺点。

  - One-Pass Evaluation（OPE）：第一帧初始化，一次性跑完整个序列。
  - 成功率图（Success Plot）：横轴为 IoU 阈值，纵轴为 IoU 大于阈值的帧比例，用曲线下面积（AUC）排名。IoU 见
    [IoU](0383_ML_Metrics_Detection_IoU.md)。
  - 精度图（Precision Plot）：预测中心与真值中心距离小于阈值（常取 20 像素）的帧比例。

后续的 VOT、LaSOT、GOT-10k 使用类似的思路，VOT 还引入了失败后重新初始化的机制。多目标跟踪指标见 [MOT
指标](1743_ML_Metrics_Tracking.md)。

## Reference

  - [Henriques et al., High-Speed Tracking with Kernelized Correlation
    Filters](https://arxiv.org/abs/1404.7584)
  - [Bolme et al., Visual Object Tracking using Adaptive Correlation
    Filters
    (MOSSE)](https://www.cs.colostate.edu/~draper/papers/bolme_cvpr10.pdf)
  - [Lukezic et al., Discriminative Correlation Filter with Channel and
    Spatial Reliability](https://arxiv.org/abs/1611.08461)
  - [Wu et al., Online Object Tracking: A Benchmark
    (OTB)](https://faculty.ucmerced.edu/mhyang/papers/cvpr13_benchmark.pdf)
