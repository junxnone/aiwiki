-----

| Title     | Media Image Camera Distortion                          |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-07T14:12:51Z`                                 |
| Updated @ | `2026-12-07T14:54:34Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1644) |

-----

# 镜头畸变与去畸变

真实镜头不满足理想针孔模型，直线在图像里会弯曲。相机内参见
[相机内参](0547_Media_Image_Camera_相机内参.md)，标定流程见
[Calibration 标定](0787_Media_Image_Camera_Calibration.md)。

## 径向与切向畸变

设归一化相机坐标 $(x,y)$，$r^2=x^2+y^2$，畸变后：

$$ \\begin{aligned} x\_d &= x(1+k\_1r^2+k\_2r^4+k\_3r^6) + 2p\_1xy +
p\_2(r^2+2x^2)\\ y\_d &= y(1+k\_1r^2+k\_2r^4+k\_3r^6) + p\_1(r^2+2y^2) +
2p\_2xy \\end{aligned} $$

其中：

  - $(x,y)$：理想无畸变的归一化坐标；$(x\_d,y\_d)$：畸变后的坐标
  - $k\_1,k\_2,k\_3$：径向畸变系数；$k\_1\<0$ 为桶形畸变，$k\_1\>0$ 为枕形畸变
  - $p\_1,p\_2$：切向畸变系数，由镜头与传感器不平行引起
  - 畸变在图像边缘最大，因为 $r$ 越大影响越强

OpenCV 的畸变向量排列为 `(k1, k2, p1, p2, k3)`。

## 标定与去畸变

1.  用棋盘格或圆点标定板，从多个角度拍 15–30 张图。
2.  检测角点，调用 `cv2.calibrateCamera` 同时求内参矩阵和畸变系数。
3.  评估重投影误差（见
    [标定精度评估](1646_Media_Image_Camera_Calibration_Accuracy.md)）。
4.  去畸变：`cv2.undistort`，或先用 `cv2.initUndistortRectifyMap` 预计算映射表，再对每帧
    `cv2.remap`，速度更快。

要点：

  - 标定板要布满视野，特别是边缘，否则边缘畸变估计不准。
  - 同一镜头更换焦距或对焦后，需要重新标定。
  - 去畸变会裁掉或留黑边，用 `getOptimalNewCameraMatrix` 的 alpha 参数控制保留多少。

## 鱼眼相机模型

视场角超过约 100° 的镜头，多项式畸变模型难以拟合，常用等距投影等模型：

$$ r\_d = f,\\theta\_d,\\qquad
\\theta\_d=\\theta,(1+k\_1\\theta^2+k\_2\\theta^4+k\_3\\theta^6+k\_4\\theta^8)
$$

其中：

  - $\\theta$：入射光线与光轴的夹角
  - $r\_d$：成像点到主点的距离；$f$：焦距
  - $k\_1\\ldots k\_4$：鱼眼畸变系数（OpenCV `fisheye` 模块）

普通针孔模型成像半径为 $f\\tan\\theta$，当 $\\theta\\to90^\\circ$ 时发散，所以无法表示超广角；鱼眼模型使
$r$ 与 $\\theta$ 近似线性，可覆盖 180° 以上。

OpenCV 使用
`cv2.fisheye.calibrate`、`cv2.fisheye.undistortImage`；去畸变后视野会被裁剪，应根据应用选择保留中心区域还是展开成柱面/全景图。

## Reference

  - [OpenCV Camera
    Calibration](https://docs.opencv.org/4.x/dc/dbb/tutorial_py_calibration.html)
  - [OpenCV Fisheye Camera
    Model](https://docs.opencv.org/4.x/db/d58/group__calib3d__fisheye.html)
