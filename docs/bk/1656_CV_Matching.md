-----

| Title     | CV Matching                                            |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-07T14:15:33Z`                                 |
| Updated @ | `2026-12-07T14:55:14Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1656) |

-----

# 特征匹配：暴力匹配与 Lowe ratio test

检测并描述两幅图的关键点后（见
[SIFT](0069_CV_Feature_SIFT.md)、[ORB](1654_CV_Feature_ORB.md)），下一步是找出对应关系。匹配质量直接决定后续单应性、三维重建的成败。

## 暴力匹配（Brute-Force）

对第一幅图的每个描述子，与第二幅图的所有描述子计算距离，取最近的作为匹配。

  - 浮点描述子（SIFT、SURF）用 L2 距离；二进制描述子（ORB、BRISK）用汉明距离。
  - 复杂度 $O(N\_1N\_2D)$，几千个特征点时仍可接受。
  - 特征点很多（几万以上）时用近似最近邻加速，如 [FLANN](0122_ML_NNS_KDTree_FLANN.md)。

<!-- end list -->

``` python
bf = cv2.BFMatcher(cv2.NORM_L2)
matches = bf.knnMatch(des1, des2, k=2)
```

## 交叉验证

`crossCheck=True`：只保留互为最近邻的匹配对（A 的最近邻是 B 且 B 的最近邻是 A）。简单有效，但会丢失不少正确匹配。

## Lowe ratio test

最近邻距离小并不一定是对的：重复纹理处，最近邻与次近邻的距离接近，说明匹配有歧义。Lowe 的判据：

$$ \\frac{d\_1}{d\_2} \< \\rho $$

其中：

  - $d\_1$：到最近邻描述子的距离；$d\_2$：到次近邻的距离
  - $\\rho$：比值阈值，Lowe 建议 0.8；越小越严格（0.7 左右常用）

该阈值在 Lowe 的实验中可以剔除约 90% 的错误匹配，同时只损失约 5% 的正确匹配。

``` python
good = [m for m, n in matches if m.distance < 0.75 * n.distance]
```

## 几何验证

即使通过 ratio test，仍会有外点。要用几何一致性进一步筛选：

| 阶段    | 方法                                                             |
| ----- | -------------------------------------------------------------- |
| 描述子匹配 | 最近邻 + ratio test / 交叉验证                                        |
| 几何验证  | [RANSAC](0595_3D_Algos_Registration_RANSAC.md) 拟合单应性或基础矩阵，保留内点 |
| 精化    | 用内点重新估计模型，可再做重投影误差筛选                                           |

表中描述三道过滤：先用描述子过滤，再用几何约束过滤，最后精化。具体见
[单应性估计](1657_CV_Geometry_Homography.md) 与
[对极几何](1658_CV_Geometry_Epipolar.md)。

## 可视化与评估

`cv2.drawMatches` 画出匹配线；评估指标常用正确匹配比例（inlier
ratio）和召回率-精度曲线。如果匹配线大量交叉，说明外点很多，应检查特征类型、阈值或图像本身的重叠度。

## Reference

  - [Lowe, Distinctive Image Features from Scale-Invariant
    Keypoints](https://www.cs.ubc.ca/~lowe/papers/ijcv04.pdf)
  - [OpenCV Feature
    Matching](https://docs.opencv.org/4.x/dc/dc3/tutorial_py_matcher.html)
