-----

| Title     | OpenCV ImgProc Warp                                    |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-08T10:46:49Z`                                 |
| Updated @ | `2026-12-09T09:25:03Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1807) |

-----

# 几何变换内部：resize、warpAffine、remap 与定点插值表

`resize`、`warpAffine`、`warpPerspective`、`remap` 是 `imgproc`
里使用频率最高、也最典型的「坐标映射 +
插值」算子。它们的实现把一个共同的问题——**对每个目标像素算出源坐标，再按插值权重取周围像素加权**——用定点坐标和预计算插值表做成了高效的流水。本文基于
4.15-dev
源码（`modules/imgproc/src/resize.cpp`、`imgwarp.cpp`、`imgwarp.simd.hpp`、`hal_replacement.hpp`），讲
resize 的路径与优化、warpAffine 与 remap 的实现与向量化、定点坐标与插值表。插值原理见
[图像插值](1640_Media_Image_Interpolation.md)，路线见 [OpenCV
RoadMap](1758_OpenCV_RoadMap.md)。

## resize 源码解析与优化

**入口与分派**（`cv::resize` → `hal::resize`）：

1.  计算目标尺寸 `dsize` 与两个缩放比 `inv_scale_x`、`inv_scale_y`；尺寸与源相同时直接
    `copyTo`；
2.  `INTER_LINEAR_EXACT` 对 `CV_32F`、`CV_64F` 不支持，降级为 `INTER_LINEAR`；
3.  **OpenCL**：输出是 `UMat`、二维、宽高都大于 10 时 `CV_OCL_RUN(... ocl_resize
    ...)`，见 [算子如何走到 OpenCL](1774_OpenCV_OpenCL_Dispatch.md)；
4.  **HAL**：`hal::resize(...)` 首先 `CALL_HAL(resize, cv_hal_resize,
    ...)`，被外部库（如 KleidiCV、FastCV 等）接管则直接返回，见 [HAL
    函数级替换接口](1770_OpenCV_HAL_Replacement.md)；
5.  否则进入 OpenCV 自己的实现，根据 `interpolation` 选函数表里的实现。

**各插值模式的实现**：

| 模式                             | 实现要点                                                                                                                                                                                                  |
| ------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `INTER_NEAREST`                | `resizeNN`：预算每个目标列对应的源列偏移表 `x_ofs`，按行复制；有 AVX2、SSE4.1、LASX 的专用分支处理 2 字节与 4 字节元素（`resizeNN2_AVX2`、`resizeNN4_AVX2` 等）；`INTER_NEAREST_EXACT` 是位精确的另一实现                                                  |
| `INTER_LINEAR`                 | 通用路径：预算水平方向的 `xofs` 与权重 `alpha`、垂直方向的 `yofs` 与 `beta`，对 8 位图用 **11 位定点权重**（`INTER_RESIZE_COEF_BITS = 11`），分「水平先行缩放进环形缓冲，垂直再合成」两步；放大和一般缩小都用它                                                           |
| `INTER_LINEAR_EXACT`           | 位精确实现 `resize_bitExact`：用 `ufixedpoint16`、`ufixedpoint32` 等定点类型，水平方向有按通道数（1 到 4）特化的 `hlineResizeCn`，垂直方向 `vlineSet` 完成取整，结果跨平台完全一致，见 [数值与精度：浮点、定点、饱和与 bit-exact](1787_OpenCV_Prerequisite_Numeric.md) |
| `INTER_AREA`                   | 缩小（`scale_x >= 1` 且 `scale_y >= 1`）才是真正的区域平均；整数倍缩小走 `resizeAreaFast_`（带 SIMD 的 `ResizeAreaFastVec`，按类型特化 8u、16u、16s、32f），非整数倍走 `resizeArea_`；其他情况用线性插值模拟                                              |
| `INTER_CUBIC`、`INTER_LANCZOS4` | 4 点与 8 点的核，权重按相同的预计算方式生成                                                                                                                                                                              |

源码里的两个等价关系：缩放比恰为 2 时，`INTER_AREA`（快速版）等价于 `INTER_LINEAR`（`resize.cpp`
里直接把 `INTER_LINEAR` 改写成 `INTER_AREA` 走快路径）；`INTER_LINEAR_EXACT`
在缩放比 0.5 时同样走 `INTER_AREA`。

**优化手法**：

  - **预计算偏移与权重**：每列的源位置与权重只与列号有关，不随行变化，所以算一次反复用；
  - **水平垂直分离**：和可分离滤波相同的思路，见 [滤波内部：FilterEngine、filter2D
    与边界处理](1806_OpenCV_ImgProc_Filter.md)；
  - **行缓冲**：水平结果放进几行的环形缓冲，垂直合成时从缓冲取，不分配整图中间结果；
  - **并行**：`parallel_for_(range, invoker,
    dst.total()/(double)(1<<16))`，`nstripes` 按目标像素数除以 $2^{16}$
    估算，保证每个任务至少处理约 6.5 万个像素，避免任务过细，见
    [为串行算子加并行](1768_OpenCV_ParallelFor_Practice.md)；
  - **SIMD 与多
    ISA**：`resize.avx2.cpp`、`resize.sse4_1.cpp`、`resize.lasx.cpp`
    是按 ISA 单独编译的文件，运行时按 `checkHardwareSupport` 选择，见 [CPU
    特性检测与多版本分派](1762_OpenCV_SIMD_CPUDispatch.md)。

## warpAffine 与 remap 的实现与向量化

**remap**
是最通用的：给定每个目标像素的源坐标（`map1`、`map2`），逐像素插值。**warpAffine**、**warpPerspective**
可以看成「由矩阵生成映射」的 remap，OpenCV 的做法是**分块生成映射再复用 remap 的插值内核**。

**warpAffine**（`imgwarp.cpp` 的 `WarpAffineInvoker`）：

  - 对目标图按块处理，块大小 `BLOCK_SZ = 64`（约 64×64 像素，行高不超过 32），每块先生成坐标再插值；
  - 反向映射：对目标 $(x, y)$，源坐标 $x\_s = M\_{00} x + M\_{01} y + M\_{02}$，$y\_s
    = M\_{10} x + M\_{11} y + M\_{12}$，其中：$M$ 是**已求逆的仿射矩阵**（函数内部对 `M`
    取逆，用户没有指定 `WARP_INVERSE_MAP` 时）；
  - **增量计算的定点化**：沿行方向 $x$ 每走一步，源坐标增加常量，所以预先算好每列的偏移
    `adelta[x]`、`bdelta[x]`（`AB_BITS` 位定点），每行只需要算一个起点
    `X0`、`Y0`，再加上偏移得到每个像素的源坐标，`warpAffineBlockline`
    完成这个批量加法（它也是 HAL
    接口，`hal::warpAffineBlockline`、`warpAffineBlocklineNN` 可被替换）；
  - 生成的坐标放进 `short` 的 `XY` 缓冲（整数部分）与 `ushort` 的 `A` 缓冲（小数部分的索引），然后调用
    `remap` 的插值内核；
  - 整个 `warpAffine` 在最前面先 `CALL_HAL(warpAffine, cv_hal_warpAffine,
    ...)`，外部库可整体接管。

**remap 的内核**：

  - 按插值类型有 `remapNearest`、`remapBilinear`、`remapBicubic`、`remapLanczos4`
    四类模板，再按数据类型实例化（8u、16u、16s、32f、64f）；
  - 对 8 位图的双线性，用 `RemapVec_8u` 做 SIMD 向量化；`imgwarp.simd.hpp` 里给出多 ISA 的
    `remapBilinearC1_simd`、`remapBicubicC1wp_simd`、`remapLanczos4C1_simd`，通过
    `CV_CPU_DISPATCH` 选择；
  - 分块：`RemapInvoker` 把目标图切成块，对每块把 `map1`、`map2` 转换成「`short` 坐标对 +
    小数索引」（`CV_16SC2` 的
    `bufxy`），再调用内核；如果传入的映射已经是这种紧凑格式（`convertMaps`
    的输出），则直接使用，省掉转换；
  - 边界处理：每个块先判断是否整块都在源图内（`remapBilinearSameRun`
    找连续的「内点」段），内点段走无边界检查的快速路径，边缘像素才按
    `borderType` 处理；
  - HAL：`remap32f`、`remap32fc2`、`remap16s` 三个入口也能被 `CALL_HAL` 接管。

使用建议：对同一个映射反复 `remap`（视频去畸变），先 `cv::convertMaps` 把浮点映射转成定点格式（`CV_16SC2`
加 `CV_16UC1`），能显著提速并减小内存；`initUndistortRectifyMap` 的 `m1type` 参数可以直接选
`CV_16SC2`，见 [镜头畸变与去畸变](1644_Media_Image_Camera_Distortion.md)。

## 几何变换的定点坐标与插值表

**定点坐标**：把源坐标用整数表示，低 `INTER_BITS`（=5）位是小数，所以小数精度是 $1/32$ 像素：

$$ x\_{fix} = \\operatorname{round}(x \\cdot 2^{5}), \\quad x\_{int} =
x\_{fix} \\gg 5, \\quad f = x\_{fix} ,&, (2^{5}-1) $$

其中：$x\_{fix}$ 为定点坐标，$x\_{int}$ 为整数部分（取像素用），$f$ 为小数部分的索引（查表用，取值 0 到
31）。`INTER_TAB_SIZE = 32`，二维的小数组合共 $32 \\times 32 = 1024$ 种，即
`INTER_TAB_SIZE2`。

**插值系数表**（`imgwarp.cpp` 的 `initInterTab2D` 与 `initInterTab1D`）：

| 表                                 | 形状             | 用途                      |
| --------------------------------- | -------------- | ----------------------- |
| `BilinearTab_f` / `BilinearTab_i` | `[1024][2][2]` | 双线性的浮点与定点系数             |
| `BicubicTab_f` / `BicubicTab_i`   | `[1024][4][4]` | 双三次                     |
| `Lanczos4Tab_f` / `Lanczos4Tab_i` | `[1024][8][8]` | Lanczos4                |
| `NNDeltaTab_i`                    | `[1024][2]`    | 最近邻的取整修正（小数部分大于等于半格则进位） |

定点版本的系数用 **15 位**定点（`INTER_REMAP_COEF_BITS = 15`，`INTER_REMAP_COEF_SCALE
= 32768`）：生成时把浮点系数乘 `32768` 取 `short`，然后**修正累计误差**：如果某组系数之和不等于
`INTER_REMAP_COEF_SCALE`，就在中心 2×2 的四个系数里挑一个修正：和偏小（`diff
< 0`）时加在最大的系数上，和偏大时从最小的系数里减掉，使权重和恰为
1，避免亮度整体偏移。

对一个像素的实际计算：

$$ I\_{dst} = \\frac{1}{2^{15}} \\sum\_{i,j} w\_{ij},
I\_{src}(y\_{int}+i,; x\_{int}+j) $$

其中：$w\_{ij}$ 是按 $f\_x, f\_y$ 查表得到的 15 位定点权重，求和范围是 $2 \\times 2$（双线性）、$4
\\times 4$（双三次）或 $8 \\times 8$（Lanczos4），除以 $2^{15}$ 用右移加舍入偏置实现。

为什么这样设计：

  - 精度：1/32 像素的坐标量化对大多数视觉应用足够，换来**整数运算与查表**，避免逐像素的浮点乘除；
  - 速度：权重一次查表得到，不用逐像素计算 $(1-f)$、$f$ 的组合；表的总大小为 1024 × 16 个 `short`
    等量级，能放进 L1 或 L2；
  - 对 `warpAffine` 的 `AB_BITS = max(10, INTER_BITS)`：行内增量坐标用至少 10
    位小数，保证连续累加不产生可见的漂移；
  - 代价：对大图或大缩放比，1/32 像素量化会带来可见误差，需要高精度时用浮点映射并选浮点的内核（`float` 图像用
    `Cast<float, float>` 内核，权重是 `float` 表）；
  - 与 `resize` 的差别：`resize` 用 11 位权重（`INTER_RESIZE_COEF_BITS`）按列预计算，而
    `remap` 与 `warp` 用 15 位权重查 1024 项表，原因是 `resize` 每列的权重只依赖列号，可以直接算，而
    `remap` 的源坐标无规律只能查表。

## Reference

  - OpenCV
    源码：`modules/imgproc/src/resize.cpp`、`imgwarp.cpp`、`imgwarp.simd.hpp`、`imgwarp.hpp`、`hal_replacement.hpp`、`modules/imgproc/include/opencv2/imgproc.hpp`（`InterpolationFlags`、`INTER_BITS`）
