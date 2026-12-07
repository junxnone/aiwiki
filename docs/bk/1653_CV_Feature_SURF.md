-----

| Title     | CV Feature SURF                                        |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-07T14:15:20Z`                                 |
| Updated @ | `2026-12-07T14:55:00Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1653) |

-----

# SURF 加速稳健特征

SURF（Speeded-Up Robust Features）是对 [SIFT](0069_CV_Feature_SIFT.md)
的加速版本，用积分图和盒式滤波近似高斯二阶导，速度约为 SIFT 的数倍，但有专利限制。

## 核心思路

| 步骤   | SIFT       | SURF                  |
| ---- | ---------- | --------------------- |
| 尺度空间 | 缩放图像 + DoG | 保持图像不变，放大滤波核          |
| 检测算子 | DoG        | Hessian 矩阵行列式（盒式滤波近似） |
| 加速手段 | 无          | 积分图，任意大小盒滤波 $O(1)$    |
| 描述子  | 128 维梯度直方图 | 64 维 Haar 小波响应        |

表中对比两者；SURF 的所有加速都来自积分图。

## 积分图

$$ I\_\\Sigma(x,y)=\\sum\_{i\\le x}\\sum\_{j\\le y} I(i,j) $$

其中：

  - $I\_\\Sigma(x,y)$：从原点到 $(x,y)$ 的矩形区域像素和
  - 任意矩形和仅需 4
    次查表：$S=I\_\\Sigma(D)-I\_\\Sigma(B)-I\_\\Sigma(C)+I\_\\Sigma(A)$，与矩形大小无关

## 检测：Hessian 行列式

$$ \\det(\\mathcal{H}*{approx})=D*{xx}D\_{yy}-(0.9,D\_{xy})^2 $$

其中：

  - $D\_{xx},D\_{yy},D\_{xy}$：用盒式滤波近似的高斯二阶偏导响应
  - $0.9$：补偿盒滤波近似误差的权重
  - 行列式的局部极大值（在空间与尺度上做 3×3×3 非极大抑制）即为关键点

## 描述子

1.  方向分配：在半径 $6s$ 的邻域内计算 Haar 小波响应，用滑动扇形窗口求最大响应方向（$s$ 为尺度）。
2.  沿主方向取 $20s\\times20s$ 窗口，分成 4×4 子区域。
3.  每个子区域统计 $(\\sum d\_x,\\sum|d\_x|,\\sum d\_y,\\sum|d\_y|)$，共
    $4\\times4\\times4=64$ 维。

另有 U-SURF（不计算方向，更快，适合不旋转的场景）和 128 维扩展版。

## 使用

SURF 在 OpenCV 中属于 `xfeatures2d` 非自由模块，需要编译 contrib 并开启非自由选项：

``` python
surf = cv2.xfeatures2d.SURF_create(hessianThreshold=400)
kp, des = surf.detectAndCompute(gray, None)
```

SIFT 专利已于 2020 年过期，现在直接在主库提供；对于需要速度的场景更常用二进制特征（见
[ORB](1654_CV_Feature_ORB.md)）。

## Reference

  - [Bay et al., SURF: Speeded Up Robust
    Features](https://people.ee.ethz.ch/~surf/eccv06.pdf)
  - [OpenCV Introduction to
    SURF](https://docs.opencv.org/3.4/df/dd2/tutorial_py_surf_intro.html)
