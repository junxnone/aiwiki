-----

| Title     | Media Image Camera HandEye                             |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-07T14:12:55Z`                                 |
| Updated @ | `2026-12-07T14:12:55Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1645) |

-----

# 手眼标定

机器人抓取需要把“相机看到的坐标”转换成“机械臂的坐标”。手眼标定就是求相机与机器人之间固定的变换矩阵。坐标系和齐次变换见
[相机坐标系](0548_Media_Image_Camera_相机坐标系.md)、[刚体变换与齐次坐标](https://junxnone.github.io/math/#/0136_线性代数_线性变换_刚体变换与齐次坐标)。

## 两种配置

``` mermaid
flowchart LR
    subgraph eye-in-hand
    B1[基座] --> T1[末端] --> C1[相机固定在末端]
    end
    subgraph eye-to-hand
    B2[基座] -.固定关系.- C2[相机固定在外部]
    B2 --> T2[末端]
    end
```

图中：左侧相机装在机械臂末端，随机械臂运动，待求的是相机相对末端的固定变换；右侧相机固定在工作台上，待求的是相机相对基座的固定变换。

| 配置          | 相机位置 | 待求                 | 特点              |
| ----------- | ---- | ------------------ | --------------- |
| eye-in-hand | 末端   | 相机到末端 $^{t}T\_{c}$ | 视野随臂移动，可近距离精看   |
| eye-to-hand | 固定外部 | 相机到基座 $^{b}T\_{c}$ | 视野固定，可同时看到整个工作区 |

## AX = XB 问题

以 eye-in-hand 为例。机械臂在两个位姿之间运动，末端变换为 $A$（由机器人正运动学给出），相机观察标定板得到相机运动
$B$（由图像求出），未知的手眼变换为 $X$：

$$ AX = XB $$

其中：

  - $A$：机械臂末端在两次位姿间的相对变换（4×4 齐次矩阵），来自机器人读数
  - $B$：相机在同样两次位姿间的相对变换，来自标定板位姿估计
  - $X$：待求的固定变换（相机到末端）

求解方法：

  - 将 $X=\\begin{bmatrix}R\_X\&t\_X\\0&1\\end{bmatrix}$
    拆开，旋转与平移分别列方程：$R\_AR\_X=R\_XR\_B$ 与
    $R\_At\_X+t\_A=R\_Xt\_B+t\_X$。
  - 至少需要两组旋转轴不平行的运动才有唯一解；实践中采 10–20 组不同姿态。
  - 经典算法：Tsai-Lenz、Park、Daniilidis（对偶四元数）、Horaud；OpenCV 提供
    `cv2.calibrateHandEye`，可选上述多种方法。
  - 先求旋转再求平移（Tsai），旋转误差会传递到平移；同时求解的方法（Daniilidis）更稳。

## 实践注意

  - 位姿多样：绕不同轴旋转、位置分散，避免只做平移（平移不含旋转信息，无法求解）。
  - 先完成相机内参与畸变标定，再做手眼标定。
  - 标定板靠近目标工作距离；板的位姿估计误差是主要误差来源。
  - 验证：让机械臂末端移动到视觉给出的点，测量实际偏差。

## Reference

  - [OpenCV
    calibrateHandEye](https://docs.opencv.org/4.x/d9/d0c/group__calib3d.html#gaebfc1c9f7434196a374c382abf43439b)
  - [Tsai & Lenz, A New Technique for Fully Autonomous and Efficient 3D
    Robotics Hand/Eye
    Calibration](https://ieeexplore.ieee.org/document/34770)
