-----

| Title     | Media Image Pyramid                                    |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-07T14:11:35Z`                                 |
| Updated @ | `2026-12-07T14:54:29Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1641) |

-----

# 图像金字塔

目标在图像中大小不一，直接用固定尺度的窗口难以兼顾。图像金字塔把同一张图表示为一组分辨率逐级降低的图像，在多个尺度上统一处理。

## 高斯金字塔

每层先低通滤波，再隔点下采样：

$$ G\_{i+1} = \\mathrm{Down}\\big(G\_i \* g\\big) $$

其中：

  - $G\_i$：第 $i$ 层图像，$G\_0$ 为原图
  - $g$：高斯核（OpenCV `pyrDown` 使用 5×5 核）
  - $\\mathrm{Down}$：丢弃偶数行和偶数列，尺寸缩为一半

先模糊再降采样是为了避免混叠（见 [插值与抗混叠](1640_Media_Image_Interpolation.md)）。OpenCV 中用
`cv2.pyrDown` / `cv2.pyrUp`。

## 拉普拉斯金字塔

保存每层与“上采样后的下一层”的差，即各尺度的细节：

$$ L\_i = G\_i - \\mathrm{Up}(G\_{i+1}) $$

其中：

  - $L\_i$：第 $i$ 层拉普拉斯图（带通细节）
  - $\\mathrm{Up}$：上采样并用高斯核插值

重建时从最顶层开始，逐层上采样并加上对应的 $L\_i$，可以无损恢复原图。

``` mermaid
flowchart LR
    G0[G0 原图] --> G1[G1] --> G2[G2] --> G3[G3]
    G3 --> U2[Up] --> R2["L2 = G2 - Up(G3)"]
    G2 --> R2
```

图中：沿箭头方向做下采样得到高斯金字塔；用下一层上采样后去减当前层得到该层的拉普拉斯细节。

应用：

  - 图像融合：Burt-Adelson 多分辨率融合，在各层分别按掩码混合，再重建，消除接缝（见
    [图像拼接](1659_CV_Stitching.md)）。
  - 压缩与去噪：不同层采用不同量化或阈值。
  - 细节增强：放大特定层的 $L\_i$。

## 多尺度处理与检测

| 做法       | 说明                                                                                                           |
| -------- | ------------------------------------------------------------------------------------------------------------ |
| 图像金字塔    | 对缩放后的多张图分别检测（早期 HOG、SIFT、Haar 检测的做法），精度高但耗时                                                                  |
| 特征金字塔    | 一次前向，利用 CNN 不同层的特征，如 [FPN](0803_ML_Tasks_Image_Detection_FPN.md)、[SSD](0802_ML_Tasks_Image_Detection_SSD.md) |
| 多尺度训练/测试 | 训练随机缩放输入，测试融合多个尺度结果                                                                                          |

表中从上到下计算开销降低：特征金字塔把“多尺度”放到网络内部，是深度检测的主流选择。

SIFT 的尺度空间（见 [SIFT](0069_CV_Feature_SIFT.md)）本质也是高斯金字塔的细分版本（每组多层）。

## Reference

  - [OpenCV Image
    Pyramids](https://docs.opencv.org/4.x/dc/dff/tutorial_py_pyramids.html)
  - [Burt & Adelson, The Laplacian Pyramid as a Compact Image
    Code](https://persci.mit.edu/pub_pdfs/pyramid83.pdf)
