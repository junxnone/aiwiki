-----

| Title     | CV Geometry Homography                                 |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-07T14:16:23Z`                                 |
| Updated @ | `2026-12-07T14:55:18Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1657) |

-----

# 单应性估计与分解

单应矩阵 $H$ 描述两个平面之间的射影映射，用于图像拼接、平面标定、文档矫正、AR 贴图。射影基础见
[射影几何](1636_CV_Math_Projective.md)。

## 单应性模型

$$
s\\begin{bmatrix}x'\\y'\\1\\end{bmatrix}=H\\begin{bmatrix}x\\y\\1\\end{bmatrix}
$$

其中：

  - $(x,y)$、$(x',y')$：两幅图中的对应点；$s$：齐次尺度
  - $H$：3×3 矩阵，8 个自由度，所以至少需要 4 对点（任意三点不共线）

适用条件：场景近似平面，或相机只做纯旋转（不平移）。

## DLT 线性求解

每对点给出两个线性方程，$n$ 对点堆成 $A\\mathbf{h}=0$（$\\mathbf{h}$ 为 $H$ 的 9 维向量）。对 $A$
做 SVD，取最小奇异值对应的右奇异向量即为 $\\mathbf{h}$。求解前要对点坐标做归一化（平移到质心、缩放到平均距离
$\\sqrt2$），否则数值不稳定。

## RANSAC 鲁棒估计

匹配中含外点，最小二乘会被带偏，用 [RANSAC](0595_3D_Algos_Registration_RANSAC.md) 鲁棒拟合：

1.  随机取 4 对匹配，计算 $H$。
2.  统计重投影误差小于阈值的点数（内点）。
3.  重复 $K$ 次，保留内点最多的模型，再用全部内点重估。

所需迭代次数：

$$ K=\\frac{\\ln(1-p)}{\\ln(1-w^{m})} $$

其中：

  - $p$：希望至少有一次全是内点的置信度（如 0.99）
  - $w$：内点比例；$m$：每次采样点数（单应性为 4）
  - 内点比例 50% 时 $K\\approx72$；30% 时 $K\\approx570$

<!-- end list -->

``` python
H, mask = cv2.findHomography(src_pts, dst_pts, cv2.RANSAC, ransacReprojThreshold=3.0)
```

可替换为 `cv2.USAC_MAGSAC`，精度和稳定性更好。重投影阈值通常取 1–5 像素。匹配的获取见
[特征匹配](1656_CV_Matching.md)。

## 单应性分解

对于平面场景，$H$ 包含相机运动与平面参数：

$$ H=K\\left(R+\\frac{\\mathbf{t},\\mathbf{n}^{\\top}}{d}\\right)K^{-1}
$$

其中：

  - $K$：相机内参（见 [相机内参](0547_Media_Image_Camera_相机内参.md)）
  - $R,\\mathbf{t}$：两个视角之间的旋转和平移
  - $\\mathbf{n}$：平面法向量；$d$：相机到平面的距离（平移只能恢复到 $\\mathbf{t}/d$ 的尺度）

`cv2.decomposeHomographyMat(H, K)` 返回最多 4 组
$(R,\\mathbf{t},\\mathbf{n})$ 解，需要用可见性约束（点在相机前方）、法向量方向等筛选唯一解。应用：平面 AR
的位姿估计、基于单应的视觉里程计。

## Reference

  - [OpenCV Basic concepts of the homography explained with
    code](https://docs.opencv.org/4.x/d9/dab/tutorial_homography.html)
  - [Hartley & Zisserman, Multiple View Geometry,
    Ch.4](https://www.robots.ox.ac.uk/~vgg/hzbook/)
