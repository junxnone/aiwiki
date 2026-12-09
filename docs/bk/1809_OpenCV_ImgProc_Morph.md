-----

| Title     | OpenCV ImgProc Morph                                   |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-08T10:47:03Z`                                 |
| Updated @ | `2026-12-09T09:25:17Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1809) |

-----

# 形态学、直方图与积分图的优化

这一组算子都是「窗口内聚合」或「全图统计」：形态学是窗口内取最大最小，直方图是全图计数，积分图是全图前缀和，`boxFilter`
是窗口求和。它们的共同点是**天真的实现代价与窗口大小或像素数成正比，聪明的实现可以把代价降到与窗口大小无关**。本文基于
4.15-dev
源码（`modules/imgproc/src/morph.dispatch.cpp`、`morph.simd.hpp`、`histogram.cpp`、`sumpixels.dispatch.cpp`、`box_filter.simd.hpp`），讲形态学的实现与分解、直方图的并行化、积分图与
box 类算子的优化。用法见
[膨胀腐蚀](0344_OpenCV_IP_Filter_morphology.md)、[boxFilter](0319_OpenCV_IP_Filter_boxFilter.md)，路线见
[OpenCV RoadMap](1758_OpenCV_RoadMap.md)。

## 形态学的 van Herk 与分解优化

**OpenCV 实际怎么做**（`morph.dispatch.cpp`）：

  - 形态学滤波仍建立在 `FilterEngine` 上，见 [滤波内部：FilterEngine、filter2D
    与边界处理](1806_OpenCV_ImgProc_Filter.md)。`createMorphologyFilter`
    判断结构元素：
      - **矩形核**（`MORPH_RECT`，也含被识别为全 1 矩形的自定义核）：拆成**行滤波器**（宽
        `kernel.cols`）与**列滤波器**（高 `kernel.rows`），即
        `getMorphologyRowFilter` 与 `getMorphologyColumnFilter`，每个都是取
        `min` 或 `max`；
      - **其他形状**（十字、椭圆、菱形或自定义）：用二维滤波器
        `getMorphologyFilter`，逐个核位置比较，复杂度与核内非零点数成正比。
  - 行、列滤波器的 SIMD 向量化在
    `morph.simd.hpp`：`MorphRowVec`、`MorphColumnVec`、`MorphVec` 用
    `v_min`、`v_max`
    并行处理一个向量宽度的像素；`MorphRowFilter`、`MorphColumnFilter`、`MorphFilter`
    负责循环骨架与尾部处理。
  - **多次迭代**：参数 `iterations` 用「同一个滤波器反复作用」实现（`ocvMorph` 里 `for (int i
    = 1; i < iterations; i++)` 再次 `apply`）。
  - **组合运算**：开、闭、梯度、顶帽、黑帽由 `erode` 与 `dilate` 组合而成。

**矩形核的行列分离是第一级分解**：$k\_w \\times k\_h$ 的矩形窗口 max，等于先沿行取 $k\_w$ 个最大，再沿列取
$k\_h$ 个最大，每像素比较次数从 $k\_w k\_h$ 降为 $k\_w + k\_h$。

**van Herk / Gil-Werman 算法**是进一步的优化：对任意长度 $k$ 的一维滑动窗口最大值，把序列按 $k$
分块，预先算每块的前缀最大和后缀最大，然后每个窗口的结果 $= \\max(\\text{后缀}\[i\],\\
\\text{前缀}\[i+k-1\])$，每像素只需约 **3 次比较，与 $k$ 无关**。

$$ y\_i = \\max\\left( S\_i,\\ P\_{i+k-1} \\right) $$

其中：$y\_i$ 为位置 $i$ 开始的窗口最大值，$S\_i$ 为块内从 $i$ 到块尾的后缀最大，$P\_{i+k-1}$ 为块内从块首到
$i+k-1$ 的前缀最大，$k$ 为窗口长度。

在 4.x 的主线源码里，行列滤波器采用的是**对窗口逐个元素比较的直接做法**（`MorphRowFilter` 的内层循环按 `ksize`
遍历），并没有实现 van Herk；窗口很大（几十像素以上）时，van Herk 的收益才明显，这也是对 OpenCV
做算子级优化的一个可选方向（实现时要同时处理边界、不同数据类型与 SIMD 化，向量化后每像素约
3 次 `v_max` 加两次缓冲读写，需要用 perf 数据证明收益，见
[性能分析方法](1805_OpenCV_Profile_Method.md)）。

**其他分解思路**：

  - **结构元素分解**：大的椭圆或圆形核可以近似为若干个小核的迭代（`dilate` 迭代 $n$ 次 3×3 核，等价于
    $(2n+1)$ 的方核），用多次小核代替一次大核；矩形核迭代 $n$ 次与单次大核结果相同，但代价上单次大核的行列分离通常更省；
  - **IPP 与 HAL**：源码里 `ippMorph`（`HAVE_IPP_IW`）直接调 IPP
    的形态学函数，并写明「小核多次迭代、原地处理的 3×3 在
    IPP 集成里不高效」，因此对 `iterations > 1` 或原地且核面积小于 25 的情况会放弃 IPP；HAL 通过
    `cv_hal_morph_stateless`、`cv_hal_morphInit`、`cv_hal_morph`、`cv_hal_morphFree`
    一组接口接管，见 [HAL 函数级替换接口](1770_OpenCV_HAL_Replacement.md)；
  - **二值图**：二值图可以用位运算与按位移位实现，更适合用位平面加 SIMD；这不是 OpenCV 当前做的优化。

## 直方图与 calcHist 的并行化

直方图 $H\[b\] = \#{ p : \\text{bin}(I\_p) = b }$
的难点是**多个线程会同时更新同一个计数器**，直接并行要么加锁（慢）要么用原子操作（也慢），而且还有伪共享问题，见
[体系结构：cache、对齐、伪共享与多线程可见性](1786_OpenCV_Prerequisite_Arch.md)。

`histogram.cpp` 的 `calcHistRunParallel` 用**每线程局部直方图再合并**解决：

1.  图像太小（像素数 `N < 256 * 1024`）直接串行，并行的调度开销不划算；
2.  估算条带数：`nstripes = clamp(cvRound(N * 1e-3 / M), 1, 8)`，其中：$N$
    为像素总数，$M$ 为直方图的 bin 总数（`hist.total()`）。直方图越大（$M$
    越大），条带越少，因为每个条带都要分配并最后合并一份 $M$ 大小的局部直方图，合并的代价随 $M$
    增长；再 `min(nstripes, getNumThreads())` 并限制最多 8 个；
3.  按行（图像高度大于 1 时）或按列切分，每个条带有自己的指针偏移与尺寸；
4.  `parallel_for_` 里每个条带 `Mat::zeros` 一个局部直方图，调用同一个计算函数（如
    `calcHist_8u`）；
5.  所有条带结束后，主线程把局部直方图逐个 `hist += local_hists[s]` 累加。

这是典型的 **map-reduce**：局部累加（无共享写）加最后一次规约，不需要任何锁。与之对比，`equalizeHist`
的实现（`EqualizeHistCalcHist_Invoker`）用**全局直方图加互斥锁**，每个条带算完局部结果后在锁内累加，同样是局部加合并的思路，只是合并这一步用锁保护。

其他优化点：

  - **8 位单通道的特化**：`calcHist_8u` 针对 `dims == 1` 有专门路径，直接用 `uchar`
    值作下标，省去区间计算；通用路径对任意类型要用 `ranges` 与均匀（`uniform`）/非均匀
    bin 计算每个像素的 bin 下标，均匀情况用预计算的缩放因子；
  - **分派顺序**：OpenVX（`CV_OVX_RUN`，需要开启 OpenVX）、HAL 的 `cv_hal_calcHist`（仅
    1 幅图、1 维、无掩码、`ranges` 给定的简单情形）、OpenCL（`CV_OCL_RUN`，单图单通道）；
  - **掩码与多通道**：掩码使每个像素多一次判断，难以向量化；
  - **直方图计数的向量化**：计数本质是 scatter（对不同地址的读改写），SIMD
    难以直接加速，常见技巧是用多份子直方图交错累加以打破「同一
    bin 连续更新」的数据依赖，再合并；
  - **应用**：`equalizeHist`、CLAHE（见 [CLAHE](0341_OpenCV_CLAHE.md)）、Otsu
    阈值都建立在直方图之上。

## 积分图与 box 类算子的优化

**积分图**（summed-area table）：

$$ S(x, y) = \\sum\_{i \\le x,\\ j \\le y} I(i, j) $$

其中：$S(x, y)$ 为从左上角到 $(x, y)$ 的矩形内所有像素之和，$I(i, j)$ 为像素值。计算：$S(x,y) =
I(x,y) + S(x-1,y) + S(x,y-1) - S(x-1,y-1)$，一次遍历
$O(N)$。有了积分图，**任意矩形的和**只需 4 次查表：

$$ \\sum\_{\\text{rect}} I = S(x\_2, y\_2) - S(x\_1-1, y\_2) - S(x\_2,
y\_1-1) + S(x\_1-1, y\_1-1) $$

其中：$(x\_1, y\_1)$ 与 $(x\_2, y\_2)$ 为矩形的左上与右下角。所以窗口求和的代价与窗口大小无关，这是 Haar
级联（见 [Haar 与 LBP 级联检测器
的实现](1818_OpenCV_ObjDetect_Cascade.md)）、局部自适应阈值、SURF
的箱式滤波的基础。

**`cv::integral` 的实现**（`sumpixels.dispatch.cpp`）：

  - 输出比输入多一行一列（第 0 行与第 0 列为 0），所以大小是 $(H+1) \\times (W+1)$；还可以同时算平方积分图
    `sqsum`（用于方差）与倾斜积分图 `tilted`；
  - 分派：HAL（`cv_hal_integral`）→ IPP（`ipp_integral`，8 位到 32
    位整数、平方积分有多种输出类型的 IPP 函数）→
    OpenCL（`CV_OCL_RUN(_sum.isUMat() && !_tilted.needed(),
    ...)`，kernel 为 `integral_sum_cols` 与 `integral_sum_rows` 两遍）→ 多
    ISA 的 `integral_SIMD`（`sumpixels.simd.hpp`，对 AVX-512 SKX 有专门的
    `calculate_integral_avx512`）→ 通用的 `integral_` 模板；
  - 数据类型：8 位输入的和用 `int`（`CV_32S`）或 `float`、`double`，因为 8 位图很大时和会超过 16
    位；平方和需要 `double` 以避免精度损失；
  - 实现难点：积分图的递推有**数据依赖**（每个值依赖左边和上边），难以直接向量化；常见做法是**先做行内前缀和（用 SIMD
    的移位加）再按行累加到上一行**，也就是把二维依赖拆成「行内前缀和」与「逐行相加」两步；
  - 用积分图要小心**溢出**与**精度**：浮点积分图在大图上会丢失精度，所以对 `float` 图常用 `double` 类型的积分图。

**box 类算子**（`boxFilter`、`blur`、`sqrBoxFilter`、`normalize`
后的均值）的实现并不用积分图，而是**滑动窗口的行列和**（`box_filter.simd.hpp`）：

  - `boxFilter` 的 `createBoxFilter` 用 `RowSum`（行方向滑动求和）与
    `ColumnSum`（列方向）这两个滤波器，每前进一个像素，新和 = 旧和 + 新进入窗口的像素 −
    离开窗口的像素，每像素 $O(1)$，与窗口大小无关；
  - 优点：不需要额外的整幅积分图内存，一次小窗口缓冲，适合流水；输出可直接 `normalize`（除以 $k\_w k\_h$，8
    位用定点或浮点乘）；
  - 积分图适合需要对**同一幅图做大量不同位置、不同大小窗口查询**的场景（检测、自适应阈值）；滑动窗口适合**对整幅图做固定窗口的滤波**；
  - 分派：OpenCL（`ocl_boxFilter`）、HAL（`cv_hal_boxFilter`）、`CV_CPU_DISPATCH`
    的多 ISA 实现；
  - 位精度：整数的滑动和是精确的，浮点的滑动和会累积舍入误差，所以浮点版本有时用较高精度累加器。

## Reference

  - OpenCV
    源码：`modules/imgproc/src/morph.dispatch.cpp`、`morph.simd.hpp`、`histogram.cpp`、`sumpixels.dispatch.cpp`、`sumpixels.simd.hpp`、`box_filter.simd.hpp`、`box_filter.dispatch.cpp`
  - van Herk, *A fast algorithm for local minimum and maximum filters on
    rectangular and octagonal kernels*, 1992；Gil & Werman, 1993
  - Viola & Jones, *Rapid Object Detection using a Boosted Cascade of
    Simple Features*（积分图）
