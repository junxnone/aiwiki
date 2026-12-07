-----

| Title     | CV Math Projective                                     |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-07T14:10:17Z`                                 |
| Updated @ | `2026-12-07T14:10:17Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1636) |

-----

# 射影几何：齐次坐标与消失点

相机成像是一个把三维空间映射到二维平面的射影变换。齐次坐标让平移、旋转、透视都能写成矩阵乘法，并自然地表示“无穷远点”和“消失点”。刚体变换见
[刚体变换与齐次坐标](https://junxnone.github.io/math/#/0136_线性代数_线性变换_刚体变换与齐次坐标)。

## 齐次坐标

二维点 $(x,y)$ 用三元组 $(x', y', w)$ 表示，满足：

$$ x = \\frac{x'}{w},\\qquad y = \\frac{y'}{w} $$

其中：

  - $(x',y',w)$：齐次坐标，整体乘以任意非零常数表示同一个点
  - $w$：齐次尺度；$w=0$ 表示无穷远点

## 射影变换（单应）

平面到平面的射影变换用 3×3 矩阵 $H$ 表示：

$$ \\begin{bmatrix}x'\\y'\\w'\\end{bmatrix} =
H\\begin{bmatrix}x\\y\\1\\end{bmatrix},\\qquad
H=\\begin{bmatrix}h\_{11}\&h\_{12}\&h\_{13}\\h\_{21}\&h\_{22}\&h\_{23}\\h\_{31}\&h\_{32}\&h\_{33}\\end{bmatrix}
$$

其中：

  - $H$：单应矩阵，自由度 8（整体尺度不定）
  - 输出需除以 $w'$ 得到图像坐标

| 变换          | 自由度 | 保持的性质  |
| ----------- | --- | ------ |
| 平移 + 旋转（刚体） | 3   | 长度、角度  |
| 相似          | 4   | 角度、长度比 |
| 仿射          | 6   | 平行性    |
| 射影（透视）      | 8   | 共线性、交比 |

表中从上到下约束依次放宽，对应 [Affine 仿射变换](0786_Media_Image_Affine.md) 与
[透视变换](0345_Media_Image_PT.md)。

## 无穷远点与消失点

  - 两条平行线在齐次坐标下交于一个 $w=0$ 的点，即无穷远点，方向由 $(x',y')$ 决定。
  - 空间中一组平行线，经透视投影后在图像上汇聚于一点，称为消失点；一个方向对应一个消失点。
  - 同一平面上所有方向的消失点位于同一条直线，称为地平线（消失线）。

消失点的用途：

  - 估计相机朝向和焦距（三个正交方向的消失点可以标定内参）。
  - 从单张图像恢复平面几何、做透视矫正。
  - 道路车道线检测中利用消失点约束。

## Reference

  - [Multiple View Geometry in Computer Vision (Hartley &
    Zisserman)](https://www.robots.ox.ac.uk/~vgg/hzbook/)
  - [Homogeneous coordinates -
    Wikipedia](https://en.wikipedia.org/wiki/Homogeneous_coordinates)
