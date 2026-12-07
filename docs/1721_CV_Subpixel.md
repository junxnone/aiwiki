---
Title | CV Subpixel
-- | --
Created @ | `2026-12-07T14:35:47Z`
Updated @| `2026-12-07T15:00:05Z`
Labels | ``
Edit @| [here](https://github.com/junxnone/aiwiki/issues/1721)

---
# 亚像素边缘与角点

图像由离散像素组成，但目标边缘通常落在像素之间。亚像素（sub-pixel）方法通过插值与拟合，把定位精度提升到像素的 1/10 甚至 1/50，是高精度测量的基础。

## 为什么能做到亚像素

边缘跨越几个像素形成渐变（受镜头点扩散函数影响）。灰度值包含了边缘位置的连续信息，用拟合方法可以估计出比整数像素更精确的位置。

## 梯度峰值抛物线插值

沿垂直于边缘的方向取一维梯度剖面，找到梯度幅值最大的整数位置 $x_0$，用其左右邻点拟合抛物线求峰值：

$$
\delta=\frac{g(x_0-1)-g(x_0+1)}{2\big(g(x_0-1)-2g(x_0)+g(x_0+1)\big)},\qquad x^{*}=x_0+\delta
$$

其中：

- $g(x)$：位置 $x$ 的梯度幅值；$x_0$：整数位置的梯度极大值点
- $\delta\in[-0.5,0.5]$：峰值相对 $x_0$ 的亚像素偏移；$x^{*}$：亚像素边缘位置

简单快速，精度可达约 0.1 像素。梯度见 [Sobel](0443_OpenCV_IP_Filter_Sobel.md)，边缘检测流程见 [Canny](0101_CV_Edge_Canny.md)。

## 其他方法

| 方法 | 原理 | 特点 |
|---|---|---|
| 灰度矩（Moment） | 利用边缘模型的前三阶灰度矩求边缘位置 | 解析解，精度较高 |
| 空间矩 | 在二维窗口内计算空间矩 | 对噪声更稳健 |
| 曲线/误差函数拟合 | 把边缘剖面拟合为 S 形曲线（高斯积分 / erf / logistic） | 精度最高，计算量较大 |
| 插值法 | 对图像做上采样后再检测边缘 | 简单，精度受插值质量限制 |
| 相关/模板匹配亚像素 | 对匹配得分峰值做抛物线或高斯拟合，见 [模板匹配](0433_OpenCV_IP_MatchTemplate.md) | 配准、定位常用 |

表中列出常用亚像素技术。

## 亚像素角点与圆

- 角点：`cv2.cornerSubPix` 利用角点处“角点到邻点的向量与图像梯度正交”这一性质迭代求解，用于标定板角点：

$$
\sum_{p_i\in W}\nabla I(p_i)\,\nabla I(p_i)^{\top}\,(q-p_i)=0
$$

其中：$q$ 为亚像素角点位置，$p_i$ 为窗口内像素，$\nabla I(p_i)$ 为该点图像梯度；该方程对 $q$ 解线性方程组，迭代到收敛。标定应用见 [标定精度评估](1646_Media_Image_Camera_Calibration_Accuracy.md)。

- 圆与椭圆：对边缘点做椭圆拟合（`cv2.fitEllipse`），用大量边缘点平均可获得远优于像素的圆心精度；孔位、圆点标定板常用。
- 直线：对多个亚像素边缘点做最小二乘直线拟合，精度随点数提高。

## 影响精度的因素

| 因素 | 影响 | 对策 |
|---|---|---|
| 噪声 | 抖动边缘位置 | 平均、适度平滑（不要过度） |
| 光照变化、照明不均匀 | 边缘偏移 | 稳定光源、背光、远心照明 |
| 镜头畸变 | 位置系统偏差 | 标定与去畸变，见 [畸变](1644_Media_Image_Camera_Distortion.md) |
| 边缘模糊度（离焦） | 剖面形状变化 | 聚焦准确，景深内 |
| 像素填充率与 ADC 量化 | 灰度分辨率不足 | 高位深相机 |

表中列出影响因素与对策。亚像素精度的前提是图像质量稳定；在不稳定成像上做亚像素往往只是增加噪声，要用重复测量验证真实精度，见 [测量不确定度](1722_CV_Measurement.md)。

## 使用示例

```python
corners = cv2.cornerSubPix(gray, np.float32(corners), (5, 5), (-1, -1),
                           (cv2.TERM_CRITERIA_EPS + cv2.TERM_CRITERIA_MAX_ITER, 30, 0.001))
```

## Reference

- [Steger, An Unbiased Detector of Curvilinear Structures](https://ieeexplore.ieee.org/document/659930)
- [OpenCV cornerSubPix](https://docs.opencv.org/4.x/dd/d1a/group__imgproc__feature.html)


