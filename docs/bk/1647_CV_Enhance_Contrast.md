-----

| Title     | CV Enhance Contrast                                    |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-07T14:14:16Z`                                 |
| Updated @ | `2026-12-07T14:14:16Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1647) |

-----

# 对比度拉伸、自动曝光与白平衡

点运算只依赖单个像素的值，是最简单的增强手段。本文覆盖线性对比度调整，以及相机端的自动曝光与白平衡。非线性调整见
[Gamma](0783_Media_Image_Color_Gamma.md)，基于直方图的方法见
[直方图均衡](0100_CV_HE.md)、[CLAHE](0341_OpenCV_CLAHE.md)。

## 线性变换

$$ g(x,y)=\\alpha, f(x,y)+\\beta $$

其中：

  - $f$：输入像素；$g$：输出像素（需截断到 0–255）
  - $\\alpha$：增益，$\\alpha\>1$ 提高对比度，$0\<\\alpha\<1$ 降低
  - $\\beta$：偏置，控制整体亮度

OpenCV：`cv2.convertScaleAbs(img, alpha=1.5, beta=10)`。

## 对比度拉伸（min-max）

把图像实际的灰度范围线性拉到整个动态范围：

$$ g=\\frac{f-f\_{min}}{f\_{max}-f\_{min}}\\times 255 $$

其中：

  - $f\_{min},f\_{max}$：图像的最小、最大灰度；为抵抗离群噪声，常取 1% 与 99% 分位数代替

适合低对比度图像（雾天、暗光），但对光照不均无效；不均匀时用 CLAHE 等局部方法。

## 自动曝光（AE）

目标：让画面平均亮度接近目标值（如 18% 灰、约 118/255）。

1.  统计测光区域的平均亮度或直方图。
2.  与目标亮度比较，按比例调整曝光时间、增益、光圈。
3.  反馈迭代，防止振荡，加入收敛阈值。

要点：

  - 优先调曝光时间，再调增益（增益放大噪声）。
  - 逆光等高对比场景，平均测光会让主体过暗，需用区域测光或人脸/目标加权。
  - 工业视觉里通常固定曝光，保证图像一致性，自动曝光会导致算法阈值失效。曝光原理见
    [Exposure](0789_Media_Image_Camera_Exposure.md)。

## 自动白平衡（AWB）

目标：消除光源色温造成的整体偏色，让白色物体呈现为白色。

| 方法   | 假设       | 做法                                    |
| ---- | -------- | ------------------------------------- |
| 灰度世界 | 场景平均颜色为灰 | 按通道均值调整增益，使 $\\bar R=\\bar G=\\bar B$ |
| 完美反射 | 最亮点应为白   | 以最亮区域的颜色为白点                           |
| 学习方法 | 数据驱动     | 网络估计光源颜色                              |

表中右列概述每种方法如何得到通道增益。灰度世界的增益：

$$ k\_c=\\frac{\\bar G}{\\bar C},\\quad C\\in{R,B} $$

其中：

  - $\\bar C$：通道 $c$ 的均值；$\\bar G$：绿通道均值（以 G 为基准）
  - $k\_c$：该通道的乘性增益

缺点：场景中本身有大片单一颜色（如大片绿草地）时灰度世界会失效。白平衡处于 [ISP](0785_Media_Image_ISP.md)
流程早期，RAW 域做效果更好；色彩空间背景见 [色彩空间](0041_Media_Image_Color_Space.md)。

## Reference

  - [OpenCV Changing the contrast and brightness of an
    image](https://docs.opencv.org/4.x/d3/dc1/tutorial_basic_linear_transform.html)
  - [Gray world assumption -
    Wikipedia](https://en.wikipedia.org/wiki/Color_balance)
