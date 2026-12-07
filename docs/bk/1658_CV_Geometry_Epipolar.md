-----

| Title     | CV Geometry Epipolar                                   |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-07T14:16:27Z`                                 |
| Updated @ | `2026-12-07T14:55:22Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1658) |

-----

# 对极几何与三角化

两个视角观察同一个三维点，对应的像点满足对极约束。利用它可以从匹配点估计相机相对位姿，再三角化出三维结构，这是 SfM 与立体视觉的基础。

## 对极约束

``` mermaid
flowchart LR
    X((三维点 X)) --> x1[像点 x1]
    X --> x2[像点 x2]
    C1[光心 C1] --- x1
    C2[光心 C2] --- x2
    C1 -. 基线 .- C2
```

图中：$C\_1,C\_2$ 是两个相机光心，$X$ 在两幅图中的投影为 $x\_1,x\_2$；$x\_2$ 必在由
$X,C\_1,C\_2$ 张成的对极平面与图像 2 的交线（对极线）上。

$$ \\mathbf{x}\_2^{\\top}F,\\mathbf{x}\_1=0,\\qquad
E=K\_2^{\\top}FK\_1,\\qquad
\\hat{\\mathbf{x}}\_2^{\\top}E,\\hat{\\mathbf{x}}\_1=0 $$

其中：

  - $\\mathbf{x}\_1,\\mathbf{x}\_2$：两个像点的齐次像素坐标；$\\hat{\\mathbf{x}}$：归一化相机坐标（已乘
    $K^{-1}$）
  - $F$：基础矩阵，3×3，秩 2，7 个自由度，不需要内参
  - $E=\[\\mathbf{t}\]\_\\times R$：本质矩阵，5 个自由度，包含相对旋转 $R$ 和平移方向
    $\\mathbf{t}$
  - $K\_1,K\_2$：两个相机内参

| 矩阵       | 自由度 | 输入坐标  | 是否需要内参 |
| -------- | --- | ----- | ------ |
| 基础矩阵 $F$ | 7   | 像素坐标  | 否      |
| 本质矩阵 $E$ | 5   | 归一化坐标 | 是      |

表中说明两者的区别：内参已知时用 $E$ 更好，因为约束更强。

## 八点法

每对匹配 $(u,v,1)\\leftrightarrow(u',v',1)$ 给出一个线性方程：

$$ u'u f\_{11}+u'v f\_{12}+u' f\_{13}+v'u f\_{21}+v'v f\_{22}+v'
f\_{23}+u f\_{31}+v f\_{32}+f\_{33}=0 $$

其中 $f\_{ij}$ 是 $F$ 的 9 个元素。步骤：

1.  点坐标归一化（均值 0，平均距离 $\\sqrt2$），这是“归一化八点法”，不做则数值很差。
2.  至少 8 对点，堆叠成 $A\\mathbf{f}=0$，SVD 求解。
3.  强制秩 2：对 $F$ 做 SVD，把最小奇异值置 0。
4.  反归一化。

OpenCV：`cv2.findFundamentalMat(pts1, pts2, cv2.FM_RANSAC)`；有内参时用
`cv2.findEssentialMat`（五点法 + RANSAC）再 `cv2.recoverPose` 恢复
$R,\\mathbf{t}$。$E$ 分解有 4
组解，需要用三角化点在两相机前方（cheirality）来选唯一解。注意平移只能恢复方向，尺度不可知。

## 三角化

已知两相机投影矩阵 $P\_1,P\_2$ 与像点，求三维点 $X$：

$$ \\mathbf{x}\\times(P\\mathbf{X})=0 $$

其中：

  - $\\mathbf{x}$：像点齐次坐标；$P$：3×4 投影矩阵；$\\mathbf{X}$：齐次三维点
  - 每个相机给 2 条独立方程，共 4 条，写成 $A\\mathbf{X}=0$，用 SVD 求最小二乘解（DLT 三角化）

`cv2.triangulatePoints(P1, P2, pts1, pts2)` 返回齐次坐标，需除以最后一维。

注意：

  - 基线太短（视差小）时深度误差极大，应选基线合适的帧对。
  - 线性解不是最优，一般用重投影误差做非线性优化（后续 BA 中统一优化）。
  - 此处的三角化是几何求点，与 PCL 里网格化的
    [GreedyProjectionTriangulation](0399_3D_Algos_triangulation.md)
    同名但不是一回事。

后续在多视图上联合优化见 [SfM](1727_3D_Algos_SfM.md)。

## Reference

  - [OpenCV Epipolar
    Geometry](https://docs.opencv.org/4.x/da/de9/tutorial_py_epipolar_geometry.html)
  - [Hartley, In Defense of the Eight-Point
    Algorithm](https://www.cs.ucf.edu/~dmarino/ucf/cap6411/papers/Hartley-8pt.pdf)
  - [Nistér, An efficient solution to the five-point relative pose
    problem](https://ieeexplore.ieee.org/document/1288525)
