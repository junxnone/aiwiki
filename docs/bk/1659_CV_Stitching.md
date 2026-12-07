-----

| Title     | CV Stitching                                           |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-07T14:16:32Z`                                 |
| Updated @ | `2026-12-07T14:55:27Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1659) |

-----

# 图像拼接

把多张有重叠的图像拼成一张大图（全景、航拍、工业大视野检测）。核心难点不是对齐，而是消除接缝、曝光差异和重影。

## 流程

``` mermaid
flowchart LR
    A[特征检测与匹配] --> B[估计单应/相机参数]
    B --> C[光束法平差]
    C --> D[球面/柱面投影变形]
    D --> E[曝光补偿]
    E --> F[接缝查找]
    F --> G[多频段融合]
```

图中：先通过特征匹配求变换，再整体优化相机参数，把图像投影到同一个曲面上，最后做曝光补偿、找最佳接缝并融合。OpenCV `Stitcher`
类按此流水线实现。

## 特征配准

1.  在重叠区域提取并匹配特征（SIFT/ORB，见 [特征匹配](1656_CV_Matching.md)）。
2.  用 [RANSAC](1657_CV_Geometry_Homography.md) 估计两两单应，过滤外点。
3.  光束法平差（Bundle
    Adjustment）：联合优化所有相机的旋转和焦距，使整体重投影误差最小，避免两两配准的误差累积造成大图弯曲。
4.  波形矫正（wave correction）：保持水平线水平，防止全景图整体倾斜。

纯旋转相机（手持全景）适合用单应模型；有平移且场景有深度时会出现视差重影，应使用多视角或局部变形（APAP）方法。

## 曝光补偿

相邻图像曝光、白平衡不同，直接拼会出现明显亮度台阶。对每幅图求增益 $g\_i$，使重叠区域内的亮度尽量一致：

$$ \\min\_{g}\\ \\sum\_{i,j}N\_{ij}\\left(g\_i\\bar I\_{ij}-g\_j\\bar
I\_{ji}\\right)^2+\\sigma\_N^{2}\\sum\_i N\_i,(1-g\_i)^2 $$

其中：

  - $\\bar I\_{ij}$：图像 $i$ 在与图像 $j$ 重叠区域内的平均亮度；$N\_{ij}$：重叠区域像素数
  - $g\_i$：图像 $i$ 的增益
  - 第二项是正则项，防止所有增益同时趋近于 0，$\\sigma\_N$ 控制其强度

块增益补偿（`BlocksGainCompensator`）对图像分块求增益，可处理渐晕。

## 接缝与融合

| 方法                   | 做法                                                | 特点            |
| -------------------- | ------------------------------------------------- | ------------- |
| 直接叠加 / 羽化            | 重叠区线性加权                                           | 简单，运动物体会产生鬼影  |
| 最佳接缝（Graph Cut / DP） | 在重叠区找代价最小的路径，每侧只取一幅图                              | 绕开运动物体和视差明显区域 |
| 多频段融合                | 在 [拉普拉斯金字塔](1641_Media_Image_Pyramid.md) 上分层按掩码混合 | 低频平滑过渡、高频保持细节 |

表中从上到下效果更好、耗时更长。常见组合：最佳接缝决定掩码，多频段融合消除接缝痕迹。

``` python
stitcher = cv2.Stitcher_create(cv2.Stitcher_PANORAMA)
status, pano = stitcher.stitch(images)
```

## 工业应用提示

大视野检测拼接常用平移台，位移已知，此时可以直接用标定的像素当量与平移量拼接，比特征配准更稳定；需要保证相机标定（见
[畸变](1644_Media_Image_Camera_Distortion.md)）和照明一致。

## Reference

  - [Brown & Lowe, Automatic Panoramic Image Stitching using Invariant
    Features](https://link.springer.com/article/10.1007/s11263-006-0002-3)
  - [OpenCV
    Stitching](https://docs.opencv.org/4.x/d1/d46/group__stitching.html)
