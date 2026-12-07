-----

| Title     | OpenCV Python NumPy                                    |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-07T14:18:01Z`                                 |
| Updated @ | `2026-12-07T14:18:01Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1665) |

-----

# OpenCV Python：Mat 与 ndarray、BGR 与 RGB

OpenCV 的 Python 接口把 C++ 的 `cv::Mat` 直接暴露为 NumPy 的
`ndarray`。理解它们共享内存的方式，和 BGR 的通道顺序，是避免许多隐蔽
bug 的基础。Mat 的 C++ 细节见 [Mat](0473_OpenCV_IO_Mat.md)。

## Mat 与 ndarray 共享内存

`cv2.imread` 返回的是 `uint8` 数组，形状 `(H, W, C)`。转换时通常不复制内存：

``` python
import cv2, numpy as np
img = cv2.imread("a.png")            # (H, W, 3) uint8, BGR
roi = img[10:50, 20:60]               # 切片是视图，不复制
roi[:] = 0                            # 会同时修改 img
copy = img.copy()                     # 显式拷贝
```

要点：

  - 切片是视图：修改切片会改变原图，需要独立副本时必须 `.copy()`。
  - 内存连续性：`img[:, ::-1]` 之类的反向切片会产生非连续数组，传给 OpenCV C++ 函数时会报错（`Layout of
    the output array is incompatible`），用 `np.ascontiguousarray` 修复。
  - 转置：`img.transpose(2, 0, 1)` 得到 CHW 格式，同样是非连续视图，送入推理引擎前要
    `ascontiguousarray`。
  - 函数通常返回新数组，也可以通过 `dst=` 参数复用已有内存，减少分配：`cv2.resize(img, size,
    dst=buf)`。
  - 与 PyTorch 共享：`torch.from_numpy(arr)` 与数组共享内存，不复制；而
    `torch.tensor(arr)` 会复制。

数据类型也是陷阱：

| 场景         | 要求                                            |
| ---------- | --------------------------------------------- |
| 大部分图像处理函数  | `uint8` 或 `float32`，`float64` 不少函数不支持         |
| 数值运算后转回图像  | `np.clip(x, 0, 255).astype(np.uint8)`，否则溢出回绕  |
| `uint8` 加法 | NumPy 会回绕（250+10=4），OpenCV `cv2.add` 会饱和（255） |

表中描述了三个常见类型陷阱，尤其是 NumPy 与 OpenCV 对溢出的处理不同。

## BGR 与 RGB

OpenCV 历史上采用 BGR 通道顺序，而 Matplotlib、PIL、PyTorch 预训练模型、大多数标注与深度学习工具都是 RGB。

``` python
rgb = cv2.cvtColor(bgr, cv2.COLOR_BGR2RGB)
rgb = bgr[:, :, ::-1]         # 视图，非连续，需要时再 ascontiguousarray
```

常见症状与原因：

| 症状                                   | 原因                                         |
| ------------------------------------ | ------------------------------------------ |
| 用 `plt.imshow(cv2.imread(...))` 显示发蓝 | BGR 被当 RGB 显示                              |
| 模型精度莫名偏低                             | 训练是 RGB，推理喂了 BGR，通道错位导致归一化均值不对应            |
| 保存后颜色异常                              | 用 PIL 保存 BGR 数组                            |
| 颜色阈值（如 HSV 红色）不对                     | 转换时用了错误的 `COLOR_RGB2HSV` / `COLOR_BGR2HSV` |

表中每行是一个典型症状及其原因。处理原则：

1.  在读入后立即统一转成一种顺序，并在代码里注明。
2.  部署时核对模型预处理：均值、方差、通道顺序、是否缩放到 0–1，要与训练一致。
3.  带 alpha 通道的 PNG 用 `cv2.IMREAD_UNCHANGED` 读，得到 BGRA。

通道顺序在颜色空间中的意义见 [RGB](0127_Media_Image_Color_RGB.md) 和
[色彩空间转换](0120_Media_Image_Color_Space_Transform.md)。

## Reference

  - [OpenCV-Python Tutorials: Basic Operations on
    Images](https://docs.opencv.org/4.x/d3/df2/tutorial_py_basic_ops.html)
  - [NumPy: Copies and
    views](https://numpy.org/doc/stable/user/basics.copies.html)
