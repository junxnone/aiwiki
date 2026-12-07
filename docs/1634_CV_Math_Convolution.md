---
Title | CV Math Convolution
-- | --
Created @ | `2026-12-07T14:10:08Z`
Updated @| `2026-12-07T14:54:16Z`
Labels | ``
Edit @| [here](https://github.com/junxnone/aiwiki/issues/1634)

---
# 卷积与互相关

图像处理和深度学习里常说的“卷积”，在数学上严格说是互相关。二者只差一次核翻转，但理解这个区别能避免公式推导和库使用中的坑。

## 定义

连续一维卷积与互相关：

$$
(f * g)(t) = \int f(\tau)\, g(t-\tau)\, d\tau, \qquad (f \star g)(t) = \int f(\tau)\, g(t+\tau)\, d\tau
$$

其中：

- $f$：输入信号；$g$：核（滤波器）
- $\tau$：积分变量；$t$：输出位置
- 卷积中 $g$ 被翻转（$t-\tau$），互相关中不翻转（$t+\tau$）

二维离散图像上的互相关（深度学习框架中的“卷积”）：

$$
O(i,j) = \sum_{u}\sum_{v} I(i+u,\, j+v)\, K(u,v)
$$

其中：

- $I$：输入图像；$K$：卷积核；$O$：输出
- $(i,j)$：输出像素位置；$(u,v)$：核内偏移

## 区别与影响

| 项 | 卷积 | 互相关 |
|---|---|---|
| 核是否翻转 | 翻转 180° | 不翻转 |
| 交换律 / 结合律 | 满足 | 不满足交换律 |
| 与傅里叶变换的关系 | 时域卷积 = 频域乘积 | 频域为共轭乘积 |
| 使用场景 | 经典信号处理 | 深度学习、模板匹配 |

表中对比两者的数学性质。深度学习里核是学出来的，翻转与否只是核参数的重排，不影响表达能力，所以框架直接用互相关；而模板匹配（见 [模板匹配](0433_OpenCV_IP_MatchTemplate.md)）本质就是互相关。

OpenCV 的 `filter2D` 实际做的是相关而非卷积；需要真卷积时，先把核翻转。

## 可分离性

如果二维核可以写成两个一维向量的外积 $K = u v^{\top}$，则称它可分离：

$$
I * K = (I * u) * v^{\top}
$$

其中：

- $u$：列向量（垂直方向一维核）；$v^{\top}$：行向量（水平方向一维核）
- 先对每列做一维卷积，再对每行做一维卷积，结果与直接二维卷积相同

计算量从 $k^2$ 降到 $2k$（每像素乘加次数，$k$ 为核边长），核越大收益越大。

- 高斯核可分离，所以 [GaussianBlur](0320_OpenCV_IP_Filter_GaussianBlur.md) 实现为两次一维滤波。
- Sobel 核也可分离：平滑向量与差分向量的外积。
- 判断是否可分离：对核矩阵做 SVD，若秩为 1 则可分离；近似可分离时可保留前几个奇异值。
- 深度学习中的 [深度可分离卷积](1668_ML_Op_Convolution_Depthwise.md) 沿用了类似“分解以省算力”的思路，但分解的是通道维度。

## Reference

- [Convolution - Wikipedia](https://en.wikipedia.org/wiki/Convolution)
- [OpenCV filter2D](https://docs.opencv.org/4.x/d4/d86/group__imgproc__filter.html)


