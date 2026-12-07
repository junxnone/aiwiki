-----

| Title     | Media Image Interpolation                              |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-07T14:11:31Z`                                 |
| Updated @ | `2026-12-07T14:11:31Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1640) |

-----

# 图像插值：双线性、双三次与抗混叠

缩放、旋转、透视变换后，目标像素对应源图中的非整数坐标，需要插值估计其值。最近邻见
[最近邻插值](0397_CV_NearestNeighborInterpolation.md)，缩放总览见
[Resize](0347_Media_Image_Resize.md)。

## 双线性插值

对目标点 $(x,y)$，取其周围四个整数邻点，先在 x 方向线性插值，再在 y 方向插值：

$$ f(x,y)=(1-a)(1-b)f\_{00}+a(1-b)f\_{10}+(1-a)b,f\_{01}+ab,f\_{11} $$

其中：

  - $a=x-\\lfloor x\\rfloor,; b=y-\\lfloor y\\rfloor$：目标点相对左上角邻点的小数偏移，取值
    $\[0,1)$
  - $f\_{00},f\_{10},f\_{01},f\_{11}$：左上、右上、左下、右下四个邻点的像素值
  - 每个邻点的权重等于它对面矩形的面积

特点：计算量小、结果平滑，是 OpenCV `resize` 的默认方式；缺点是会略微模糊边缘。

注意坐标对齐：OpenCV 采用像素中心对齐，源坐标 $x\_s=(x\_d+0.5)\\cdot s-0.5$（$s$ 为缩放比）；不同框架的
`align_corners` 选项会导致微小差异，在模型部署对齐时要核对。

## 双三次插值

使用周围 4×4 共 16 个邻点，每个方向用三次卷积核加权：

$$ W(t)=\\begin{cases}(a+2)|t|^3-(a+3)|t|^2+1 & |t|\\le1\\
a|t|^3-5a|t|^2+8a|t|-4a & 1\<|t|\<2\\ 0 & \\text{otherwise}\\end{cases}
$$

其中：

  - $t$：邻点到目标点的距离（单位：像素）
  - $a$：锐度参数，OpenCV 取 $-0.75$，常见的 Keys 核取 $-0.5$

特点：比双线性更锐利、细节更好，可能出现轻微过冲（振铃）；计算量约为双线性的数倍。

## 插值方法对比

| 方法              | 邻域   | 速度 | 质量    | 适合     |
| --------------- | ---- | -- | ----- | ------ |
| 最近邻             | 1    | 最快 | 有锯齿   | 掩码、类别图 |
| 双线性             | 2×2  | 快  | 平滑    | 通用缩放   |
| 双三次             | 4×4  | 中  | 更锐利   | 放大、照片  |
| Lanczos         | 8×8  | 慢  | 最锐利   | 高质量放大  |
| 面积（INTER\_AREA） | 覆盖区域 | 中  | 缩小无混叠 | 缩小     |

表中从上到下质量与耗时递增；缩小用 INTER\_AREA，放大用双三次或 Lanczos。

## 缩小中的抗混叠

缩小时若直接采样，高于新奈奎斯特频率的成分会折叠成假的低频纹理，这就是混叠（见
[采样定理](https://junxnone.github.io/math/#/0103_信号与傅里叶变换_采样定理)）。

  - 做法：缩小前先低通滤波（如 [高斯模糊](0320_OpenCV_IP_Filter_GaussianBlur.md)），或使用
    INTER\_AREA（本身相当于对像素区域取平均）。
  - 双线性缩小比例超过约 2 倍时，不先滤波会明显混叠；PyTorch 的 `interpolate` 需要
    `antialias=True` 才有抗混叠。
  - 摩尔纹、锯齿状细线即为混叠的典型表现。

## 对模型精度的影响

  - 训练和推理必须使用相同的插值方式：用 PIL 双线性训练、用 OpenCV
    双线性推理，因为实现和对齐方式不同，精度可能下降零点几到数个百分点。
  - 分割掩码和关键点热图要用最近邻或对应的坐标变换，不能对标签做双线性插值，否则产生不存在的类别值。
  - 小目标检测对缩放插值更敏感；缩小倍数大时抗混叠有助于保持小目标特征。

## Reference

  - [OpenCV Geometric Image
    Transformations](https://docs.opencv.org/4.x/da/d54/group__imgproc__transform.html)
  - [Keys, Cubic Convolution Interpolation for Digital Image
    Processing](https://ieeexplore.ieee.org/document/1163711)
