-----

| Title     | OpenCV ImgProc Filter                                  |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-08T10:46:42Z`                                 |
| Updated @ | `2026-12-09T09:24:56Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1806) |

-----

# 滤波内部：FilterEngine、filter2D 与边界处理

`imgproc` 里的 `blur`、`GaussianBlur`、`Sobel`、`filter2D`、`sepFilter2D`
等线性滤波函数，最终都落在同一套基础设施上：`FilterEngine`
负责按行驱动滤波、维护带边界的环形缓冲，行滤波器与列滤波器负责真正的乘加，`borderInterpolate`
决定越界像素取哪里的值。本文基于 4.15-dev
源码（`modules/imgproc/src/filter.dispatch.cpp`、`filter.simd.hpp`、`filterengine.hpp`，以及
`core/src/copy.cpp`），讲三件事：FilterEngine 与行列分离、`filter2D` 的路径选择与大核
DFT、边界处理。各滤波算子的外部用法见 [Image Filtering
总览](0363_OpenCV_IP_Filter.md)，路线见 [OpenCV
RoadMap](1758_OpenCV_RoadMap.md)。

## FilterEngine 与行列分离实现

**三类滤波器接口**（`filterengine.hpp`）：

| 类                  | 作用                                                                                                     |
| ------------------ | ------------------------------------------------------------------------------------------------------ |
| `BaseRowFilter`    | 对一行做一维滤波：`operator()(const uchar* src, uchar* dst, int width, int cn)`，水平方向的边界在它**外部**已经处理好（输入行已含左右扩展） |
| `BaseColumnFilter` | 对若干行做垂直方向的滤波，输入是多行的指针数组                                                                                |
| `BaseFilter`       | 通用二维滤波，一次处理 `ksize.height` 行的指针数组                                                                      |

`FilterEngine` 持有这三者中的合适组合：可分离核用「行滤波器 + 列滤波器」，不可分离核用 `BaseFilter`。工厂函数
`createSeparableLinearFilter`、`createLinearFilter`、`createBoxFilter`
等根据类型、核、锚点构造它们，内部再通过 `CV_CPU_DISPATCH` 选对应 ISA 的实现（如
`getLinearRowFilter`），见 [CPU
特性检测与多版本分派](1762_OpenCV_SIMD_CPUDispatch.md)。

**处理流程**（`FilterEngine::start / proceed / apply`）：

1.  `start(wholeSize, roiSize, ofs)`：按核尺寸与锚点分配缓冲：
      - 环形的行缓冲 `rows`，行数约为 `max(ksize.height + 3, 2*...)`
        量级，保存经行滤波后的中间结果；
      - `srcRow`：把一行扩展到 `maxWidth + ksize.width - 1` 的临时行，用来放水平方向的边界扩展；
      - `constBorderRow`：常量边界时的预填充行；
      - `borderTab`：越界索引到合法索引的映射表，预先算好。
2.  `proceed(src, srcstep, count, dst,
    dststep)`：每次喂进若干输入行，输出已经就绪的若干输出行。对每一个输入行：先做水平边界扩展，再调用行滤波器写入环形缓冲；当缓冲里凑够
    `ksize.height` 行时，调用列滤波器（或二维滤波器）产生一行输出；
3.  `apply(src, dst, wholeSize, ofs)`：把整幅图（或 ROI）循环送入
    `proceed`，是上层调用的入口；`wholeSize` 与 `ofs` 让 ROI
    能读到它周围「在整图内」的真实像素而不是做边界补全，这就用到了 `Mat::locateROI`，见 [Mat
    内存模型：头与数据分离、step、分配器与 TLS](1799_OpenCV_Core_Mat.md)。

**为什么这样设计**：

  - 一次只缓存 `ksize.height` 附近的几行，工作集小，能留在 L1 或 L2
    里，不必为整幅图的行滤波中间结果分配与整图同大的临时图，这是「按行流水」的核心收益，与
    [访存优化：对齐、分块、滑动窗口与定点](1771_OpenCV_CPUOpt_Memory.md) 里的滑动窗口一致；
  - 可分离性：二维 $k \\times k$ 核若可写成列向量与行向量的外积，则复杂度从 $O(k^2)$ 降到 $O(2k)$
    每像素，见 [卷积与互相关
    可分离性](1634_CV_Math_Convolution.md)；`GaussianBlur`、`boxFilter`、`sepFilter2D`
    都走这条路；
  - 行滤波器的输出类型（`bufType`）通常比输入宽（如 `uchar` 输入用 `int` 或 `ushort`
    缓冲），避免两个阶段间溢出，列滤波器再饱和回目标类型；
  - 滤波器对象本身可以是「无状态」的（`isStateless()`），这样多个线程可以共享同一对象而不互相干扰，`FilterEngine`
    的并行 `apply` 依赖这一性质，否则每个线程要各自克隆。

位精确变体：`createSeparableLinearFilter` 里有 `bit-exact`
分支（用定点系数做行列滤波），条件不满足（如核长超出支持范围）时会用
`CV_LOG_DEBUG` 记录「bit-exact row-kernel can't be
applied」并退回浮点路径；这解释了为什么同一个
`GaussianBlur` 对 8 位输入的结果在不同核尺寸下的数值行为不同，见 [数值与精度：浮点、定点、饱和与
bit-exact](1787_OpenCV_Prerequisite_Numeric.md)。

## filter2D 与大核的 DFT 实现

`cv::filter2D` 是任意核的二维相关（注意不是卷积，需要翻转核的话要自己翻转并调整锚点）。内部函数
`filter2D(...)`（`filter.dispatch.cpp`）的路径依次是：

1.  **OpenCL**：输出为 `UMat` 且是二维时 `CV_OCL_RUN(... ocl_filter2D ...)`，见
    [算子如何走到 OpenCL](1774_OpenCV_OpenCL_Dispatch.md)；
2.  **HAL 替换**：`replacementFilter2D(...)` 把参数交给 HAL（`cv_hal_filterInit`
    等一组接口，由 `hal_replacement.hpp` 声明），外部库接管则直接返回，见 [HAL
    函数级替换接口](1770_OpenCV_HAL_Replacement.md)；
3.  **DFT 滤波**：`dftFilter2D(...)`：核足够大时，把相关变成频域逐点乘，用 `cv::dft` 与
    `mulSpectrums` 完成；
4.  **直接滤波**：`ocvFilter2D(...)`：用 `FilterEngine` 与 `BaseFilter` 做空间域计算。

进入 DFT 路径的条件（取自 `dftFilter2D`）：

| 条件                                      | 说明                                                                   |
| --------------------------------------- | -------------------------------------------------------------------- |
| 核面积 `kernel_width * kernel_height` 达到阈值 | 阈值是 **130**（当 CPU 支持 SSE3 且 `8U→8U`、`8U→16S` 或 `32F→32F`），否则是 **50** |
| 不是 ROI 子矩阵                              | `offset_x`、`offset_y` 必须为 0                                          |
| 处理区域是整幅图                                | `width == full_width` 且 `height == full_height`                      |

理由：空间域直接计算的代价约为 $N \\cdot k\_w k\_h$，而频域方法约为 $O(N \\log N)$
加上变换开销，核面积越大频域越划算；阈值是工程折中（与硬件和实现相关，所以有两个值）。`dftFilter2D`
内部调用 `crossCorr`，并且当 `delta` 非零且多通道时有特殊处理（源码注释写明 `crossCorr` 不接受多通道非零
`delta`，所以先算再单独加）。DFT 的实现与尺寸补齐见 [数值算法：矩阵运算、DFT 与 kmeans PCA
RNG](1802_OpenCV_Core_Numeric.md)。

实践含义：

  - 大核（如 15×15 以上的任意核）自动走 DFT，你不需要手动选；
  - 可分离的大核仍然应该用 `sepFilter2D`，它是 $O(k)$ 每像素，比 DFT 更快；
  - 传入 ROI 时不会走 DFT，性能可能比整图更差，必要时先 `clone` 出连续的整图。

## 边界处理 BorderInterpolate 的实现

`cv::borderInterpolate(p, len, borderType)`（`core/src/copy.cpp`）把越界的下标
`p` 映射到合法下标，是所有滤波、`copyMakeBorder`、`remap` 边界处理的基础：

| `borderType`             | 映射规则                             | 示例（`len=5`，`p=-1` 与 `p=5`） |
| ------------------------ | -------------------------------- | -------------------------- |
| `BORDER_REPLICATE`       | 钳位到端点：`p<0 → 0`，`p>=len → len-1` | 0、4                        |
| `BORDER_REFLECT`         | 以边缘为镜面（边缘像素重复），周期 $2 \\cdot len$ | 0、4                        |
| `BORDER_REFLECT_101`（默认） | 以边缘像素为轴（边缘不重复），周期 $2(len-1)$     | 1、3                        |
| `BORDER_WRAP`            | 循环：取模                            | 4、0                        |
| `BORDER_CONSTANT`        | 返回 -1，由调用者填常数                    | \-1、-1                     |

反射类的实现用 64 位取模避免溢出，$period = 2 \\cdot (len - delta)$，其中：$delta$ 对
`REFLECT_101` 为 1，对 `REFLECT` 为 0，`len` 为该维大小；当 `len == 1` 时直接返回
0。`BORDER_ISOLATED` 标志（未在上面表里）让 ROI 不去读自己周围真实存在的像素，而是把 ROI
当作独立图像做边界补全。

使用方式：

  - 不是每个像素调用一次，而是**预先算一张索引表**（`borderTab`，`FilterEngine::start` 里按
    `borderInterpolate` 逐个填充），每行扩展时查表，开销摊到整幅图；`copyMakeBorder`
    的实现类似（`tab[i*cn+k]`）；
  - 默认边界是 `BORDER_REFLECT_101`，所以 `GaussianBlur`、`filter2D` 等在图像边缘的结果与
    MATLAB、`scipy` 等的默认（常数补零或 `reflect`）不同，对比数值时要统一边界类型；
  - 新写一个带窗口的算子时，直接用现有的 `copyMakeBorder` 或 `borderInterpolate`
    做预扩展，不要自己实现一遍。

## Reference

  - OpenCV
    源码：`modules/imgproc/src/filterengine.hpp`、`filter.dispatch.cpp`、`filter.simd.hpp`、`filter.hpp`、`modules/core/src/copy.cpp`
  - OpenCV 文档：Basic concepts of border extrapolation（`imgproc.hpp` 中
    `BorderTypes`）
