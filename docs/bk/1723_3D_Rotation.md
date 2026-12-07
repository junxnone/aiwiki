-----

| Title     | 3D Rotation                                            |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-07T14:37:05Z`                                 |
| Updated @ | `2026-12-07T14:37:05Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1723) |

-----

# 旋转表示：欧拉角、万向锁与四元数

三维旋转有多种表示：旋转矩阵、欧拉角、轴角、四元数。每种在直观性、数值稳定性与插值上各有优劣。旋转矩阵基础见
[旋转矩阵](0234_3D_Cloud_RM.md)、[刚体变换与齐次坐标](https://junxnone.github.io/math/#/0136_线性代数_线性变换_刚体变换与齐次坐标)。

## 欧拉角

把旋转分解为绕三个轴依次旋转（如 Z-Y-X：偏航 yaw、俯仰 pitch、横滚 roll）：

$$ R=R\_z(\\psi),R\_y(\\theta),R\_x(\\phi) $$

其中：

  - $\\phi,\\theta,\\psi$：绕 x、y、z 轴的旋转角（横滚、俯仰、偏航）
  - 矩阵连乘的顺序决定旋转的先后（先绕 x，再 y，最后 z，针对固定/外在轴）；顺序不同结果不同，共有 12 种约定

优点：直观，只有 3 个参数，便于人读取。缺点：约定繁多（内旋/外旋、轴顺序）、奇异性、插值不平滑。

## 万向锁

当中间的角取到 $\\pm90^\\circ$（Z-Y-X 顺序中
$\\theta=\\pm90^\\circ$）时，第一轴与第三轴重合，旋转矩阵退化：

$$ R=\\begin{bmatrix}0&\\ast&\\ast\\0&\\ast&\\ast\\-1&0&0\\end{bmatrix}
$$

其中：$\\ast$ 为关于 $\\phi\\mp\\psi$ 的函数——只与二者之差（或和）有关，意味着 $\\phi$ 与 $\\psi$
不再独立，系统丢失一个自由度，这就是万向锁。

后果：

  - 无法区分某些不同的 $(\\phi,\\psi)$，由旋转矩阵反求欧拉角时不唯一；
  - 接近奇异点时，角速度与欧拉角速度的映射趋于无穷，数值不稳定，陀螺、姿态控制与动画中出现突然翻转。

因此姿态估计、SLAM、机器人内部通常用四元数或旋转矩阵，仅在显示/输入时转换为欧拉角。

## 轴角与旋转向量

任意旋转等价于绕单位轴 $\\mathbf{n}$ 转角度 $\\theta$。旋转向量
$\\boldsymbol{\\omega}=\\theta\\mathbf{n}$（3 参数）。罗德里格斯公式转为矩阵：

$$
R=\\cos\\theta,I+(1-\\cos\\theta),\\mathbf{n}\\mathbf{n}^{\\top}+\\sin\\theta,\[\\mathbf{n}\]\_\\times
$$

其中：

  - $I$：单位阵；$\\mathbf{n}$：单位旋转轴；$\\theta$：旋转角
  - $\[\\mathbf{n}\]\_\\times$：由 $\\mathbf{n}$ 构成的反对称矩阵（叉乘矩阵）

OpenCV 的 `cv2.Rodrigues` 即此转换，`solvePnP` 的 `rvec` 就是旋转向量。

## 四元数

单位四元数 $\\mathbf{q}=(w,x,y,z)$ 表示绕轴 $\\mathbf{n}$ 旋转 $\\theta$：

$$ \\mathbf{q}=\\Big(\\cos\\tfrac{\\theta}{2},\\
\\mathbf{n}\\sin\\tfrac{\\theta}{2}\\Big),\\qquad
\\lVert\\mathbf{q}\\rVert=1 $$

其中：

  - $w=\\cos\\frac\\theta2$：标量部分；$(x,y,z)=\\mathbf{n}\\sin\\frac\\theta2$：向量部分
  - 约束 $w^2+x^2+y^2+z^2=1$；$\\mathbf{q}$ 与 $-\\mathbf{q}$ 表示同一个旋转（双覆盖）

旋转一个向量
$\\mathbf{v}$：$\\mathbf{v}'=\\mathbf{q},\\mathbf{v},\\mathbf{q}^{-1}$（把
$\\mathbf{v}$ 视为纯四元数）。复合旋转即四元数乘法（不可交换）。

| 表示   | 参数数      | 奇异性                  | 插值       | 组合    |
| ---- | -------- | -------------------- | -------- | ----- |
| 旋转矩阵 | 9（6 个约束） | 无                    | 不能直接插值   | 矩阵乘法  |
| 欧拉角  | 3        | 有（万向锁）               | 差        | 麻烦    |
| 旋转向量 | 3        | $\\theta=\\pi$ 附近有歧义 | 一般       | 需转换   |
| 四元数  | 4（1 个约束） | 无                    | 好（Slerp） | 乘法，较快 |

表中比较了各表示。

## 旋转插值：Slerp

两个旋转 $\\mathbf{q}\_0,\\mathbf{q}\_1$ 间的平滑插值，等角速度地沿单位四元数球面的大圆弧：

$$
\\mathrm{Slerp}(\\mathbf{q}\_0,\\mathbf{q}\_1;t)=\\frac{\\sin((1-t)\\Omega)}{\\sin\\Omega}\\mathbf{q}\_0+\\frac{\\sin(t\\Omega)}{\\sin\\Omega}\\mathbf{q}\_1,\\quad
\\cos\\Omega=\\mathbf{q}\_0\\cdot\\mathbf{q}\_1 $$

其中：

  - $t\\in\[0,1\]$：插值参数；$\\Omega$：两个四元数之间的夹角（四维空间）
  - 若 $\\mathbf{q}\_0\\cdot\\mathbf{q}\_1\<0$，应取
    $-\\mathbf{q}\_1$，保证走最短路径；$\\Omega$
    很小时退化为线性插值再归一化（Nlerp）

直接对欧拉角做线性插值会出现路径弯曲、速度不均匀，甚至穿过万向锁；Slerp 没有这些问题，用于动画、相机路径、传感器时间同步（IMU
与相机位姿对齐）。

## 代码

``` python
from scipy.spatial.transform import Rotation as R, Slerp
r = R.from_euler("zyx", [30, 20, 10], degrees=True)
q = r.as_quat()                       # (x, y, z, w) 注意 SciPy 的顺序
mat = r.as_matrix(); rv = r.as_rotvec()
slerp = Slerp([0, 1], R.from_quat([q0, q1])); mid = slerp([0.5])
```

注意不同库四元数的元素顺序（Eigen 是 $(x,y,z,w)$ 存储，构造时为 $(w,x,y,z)$；SciPy 为
$(x,y,z,w)$；ROS 为 $(x,y,z,w)$），混用是常见 bug。机器人旋转相关见
[机器人旋转](0777_RL_Robot_Rotation.md)。

## Reference

  - [Euler angles -
    Wikipedia](https://en.wikipedia.org/wiki/Euler_angles)
  - [Shoemake, Animating Rotation with Quaternion
    Curves](https://dl.acm.org/doi/10.1145/325165.325242)
  - [Sola, Quaternion kinematics for the error-state Kalman
    filter](https://arxiv.org/abs/1711.02508)
