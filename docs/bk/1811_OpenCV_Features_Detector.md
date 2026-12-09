-----

| Title     | OpenCV Features Detector                               |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-08T10:47:18Z`                                 |
| Updated @ | `2026-12-09T09:25:30Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1811) |

-----

# 特征点内部：FAST、ORB、SIFT 与 Feature2D 接口

`features2d` 里的检测器与描述子（FAST、ORB、SIFT、AKAZE、BRISK 等）共用一个基类
`Feature2D`，各自又有一套为速度做的实现技巧：FAST 的查表加 SIMD、ORB 的金字塔与定点旋转模式、SIFT
的尺度空间与多 ISA 极值检测。本文基于 4.15-dev
源码（`modules/features2d/src/fast.cpp`、`orb.cpp`、`sift.dispatch.cpp`、`sift.simd.hpp`、`include/opencv2/features2d.hpp`），讲
FAST 与 ORB 的实现与优化、SIFT 的实现与加速、新增一个 `Feature2D` 算法的接口规范。原理见 [Harris
Corner](0067_CV_Feature_Harris.md)、[SIFT](0069_CV_Feature_SIFT.md)、[FAST
BRIEF 与 ORB](1654_CV_Feature_ORB.md)，路线见 [OpenCV
RoadMap](1758_OpenCV_RoadMap.md)。5.x 里这些算法被移到 `features` 模块，见
[版本演进与仓库分工](1789_OpenCV_Overview_Versions.md)。

## FAST 与 ORB 的 OpenCV 实现与优化

### FAST

FAST 的判定：以候选点为圆心，取半径为 3 的 16 个邻点，若其中有连续 $n$ 个（常用 9）都比中心亮 $t$ 以上或暗 $t$
以上，则是角点。`FastFeatureDetector`
支持三种圆模式：`TYPE_5_8`、`TYPE_7_12`、`TYPE_9_16`（邻点数与连续数）。

`fast.cpp` 的实现要点：

  - **偏移表**：`makeOffsets` 预先算出圆周 16 个邻点相对中心的字节偏移（依赖图像
    `step`），后面用指针加偏移取值；
  - **阈值查表**：`threshold_tab[512]` 把「邻点与中心的差值」（范围 $-255$ 到 $255$）映射成
    0、1、2（相似、更暗、更亮），省掉大量比较与分支；
  - **快速排除**：先检查圆周上的 4 个点（正上、正右、正下、正左），不满足就可以直接丢弃大多数非角点，只有可能的点才进入完整的 16
    点检查；
  - **SIMD**：用 `v_uint8x16`（128 位）一次处理 16 个像素的候选判断：`delta = 0x80`
    偏置把无符号比较转成有符号比较，`v_setall_u8` 广播阈值；AVX2 有专门的
    `FAST_t_patternSize16_AVX2`（单独编译的 `fast.avx2.cpp`），按运行时 CPU 特性选择，见
    [CPU 特性检测与多版本分派](1762_OpenCV_SIMD_CPUDispatch.md)；
  - **角点打分与非极大值抑制**：`cornerScore<patternSize>`
    计算角点强度（使该点仍为角点的最大阈值），`nonmax_suppression`
    在 3×3 邻域里只保留得分最大的点；打分需要逐行缓冲三行得分，边流水边抑制；
  - **分派**：`FAST()` 入口先 `CV_OCL_RUN`（输入是 `UMat` 且 `TYPE_9_16`），再
    `CALL_HAL(fast_dense, hal_FAST, ...)`（HAL 的稠密接口 `cv_hal_FAST_dense`
    + `cv_hal_FAST_NMS`，阈值大于 20 时直接放弃 HAL）与
    `cv_hal_FASTv2`、`cv_hal_FAST`，最后才是自带实现，见 [HAL
    函数级替换接口](1770_OpenCV_HAL_Replacement.md)。

### ORB

ORB 把 FAST 检测、Harris 打分、质心法方向与旋转后的 BRIEF 描述子串在一起，由
`ORB_Impl`（`orb.cpp`）实现：

| 步骤    | 函数                                                      | 要点                                                                                                |
| ----- | ------------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| 图像金字塔 | 构造时按 `scaleFactor`、`nlevels` 缩放，每层加 `edgeThreshold` 的边界 | 各层图像拼进一个大缓冲，`getScale(level, firstLevel, scaleFactor) = scaleFactor^(level-firstLevel)`           |
| 检测    | 每层用 FAST（`fastThreshold`）                               | 每层分到的关键点配额按公比与 `scaleFactor` 相关的几何级数分配（层越高越少）                                                     |
| 打分    | `HarrisResponses`（`scoreType == HARRIS_SCORE`）或 FAST 得分 | 在 `blockSize × blockSize` 的窗口上算 Harris 响应（窗口大小是函数参数，源码限制其面积不超过 2048），对候选点重新排序、取前 `nfeatures` 个    |
| 方向    | `ICAngles`（**intensity centroid**）                      | 在半径为 `patchSize/2` 的圆形区域算一阶矩，$\\theta = \\operatorname{atan2}(m\_{01}, m\_{10})$                  |
| 描述子   | `computeOrbDescriptors`                                 | 用预定义的 256 个点对模式 `bit_pattern_31_`，按关键点方向旋转后比较点对亮度，每个比较产生 1 位，得 32 字节描述子；`WTA_K = 3 或 4` 时用更多点的序比较 |
| 平滑    | 取描述子前对图像用高斯模糊                                           | 降低噪声影响                                                                                            |

ORB 的计算量集中在三处：金字塔构建（`resize`）、Harris 打分与描述子采样。OpenCV 的优化手段：

  - 打分、方向、描述子三步都有 **OpenCL
    版本**（`ocl_HarrisResponses`、`ocl_ICAngles`、`ocl_computeOrbDescriptors`，kernel
    在 `orb.cl`，名字 `ORB_HarrisResponses`、`ORB_ICAngle`），输入为 `UMat` 时走
    GPU；
  - 旋转模式的采样用 `cos`、`sin` 乘以点对坐标得到旋转后的偏移，然后**取整**，用预算好的角度表避免逐点三角函数调用；
  - 描述子比较的结果按位打包（每 8 个比较组一个字节），匹配时用 Hamming 距离，见 [BFMatcher 与 FLANN
    的实现](1812_OpenCV_Features_Matcher.md)（距离函数用 `popcount` 或查表，可
    SIMD）；

调参影响：`nlevels` 与 `scaleFactor` 决定尺度覆盖与耗时；`fastThreshold`
低则关键点多、慢；`nfeatures` 限制最终数量。

## SIFT 的实现与加速

SIFT（`sift.dispatch.cpp`、`sift.simd.hpp`）按 Lowe 的流程分五步，OpenCV 的实现基于 Rob
Hess 的代码：

1.  **初始图像**（`createInitialImage`）：转灰度、转成内部浮点或定点类型（`SIFT_FIXPT_SCALE`
    缩放），可选先放大 2 倍（默认），再高斯模糊使初始尺度达到 `sigma`（默认
    1.6）。`enable_precise_upscale` 控制放大采用更精确的插值方式；
2.  **高斯金字塔**（`buildGaussianPyramid`）：每个 octave 有 `nOctaveLayers + 3`
    层，相邻层的尺度比 $k = 2^{1/s}$（$s$ 为 `nOctaveLayers`，默认 3）；层内的模糊量按
    $\\sigma\_i = \\sigma\_0\\sqrt{k^{2i} - k^{2(i-1)}}$
    逐层增量求，其中：$\\sigma\_0$ 是初始尺度，$i$ 是层号；下一个 octave
    的第一层由上一个 octave 倒数第三层降采样得到；
3.  **差分金字塔 DoG**（`buildDoGPyramid`）：相邻高斯层相减，每个 octave 有 `nOctaveLayers
    + 2` 层。用 `parallel_for_` 按「octave × 层」展平的下标并行（`o = a /
    (nOctaveLayers+2)`、`i = a % (nOctaveLayers+2)`）；
4.  **极值检测与精确定位**（`findScaleSpaceExtrema`，在 `sift.simd.hpp` 里，用
    `CV_CPU_DISPATCH` 选 ISA）：在 3×3×3 的 26 邻域里找极大或极小（源码里用 `v_min`、`v_max`
    做向量化比较，`v_check_any`
    判断是否有候选，减少标量处理），再用泰勒展开做亚像素与亚尺度插值，丢弃低对比度（`contrastThreshold`，默认
    0.04）与边缘响应（`edgeThreshold`，默认 10）的点，算主方向直方图并生成关键点；
5.  **描述子**（`calcSIFTDescriptor`）：在关键点的尺度与方向上取 $16\\times16$ 邻域，分
    $4\\times4$ 个子区域，每个子区域 8 个方向的梯度直方图，共 128 维，归一化、截断并再归一化；同样在
    `sift.simd.hpp` 里用 SIMD 实现，描述子类型可选 `CV_32F` 或
    `CV_8U`（`descriptorType` 参数）。

加速点：并行（DoG
与描述子计算按关键点并行）、SIMD（极值检测与描述子）、定点或浮点内部类型的选择、早期剔除（先用低成本判断过滤大部分点再做昂贵的插值）。SIFT
仍比 ORB 慢一到两个数量级，因为金字塔与浮点梯度直方图的计算量大。专利已过期，SIFT 在主仓库可直接使用（早期版本在 contrib 的
nonfree 里）。

## 新增一个 Feature2D 算法的接口规范

`Feature2D`（`features2d.hpp`）继承 `Algorithm`，核心接口：

| 方法                                                                            | 作用                                                                                           |
| ----------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| `detect(image, keypoints, mask)`                                              | 检测关键点，另有批量 `detect(images, keypoints, masks)`                                                |
| `compute(image, keypoints, descriptors)`                                      | 对给定关键点计算描述子，另有批量版本                                                                           |
| `detectAndCompute(image, mask, keypoints, descriptors, useProvidedKeypoints)` | 一次完成检测与描述，**多数算法最该重点实现的函数**                                                                  |
| `descriptorSize()`、`descriptorType()`、`defaultNorm()`                         | 描述子维数、数据类型、默认距离度量（`NORM_L2` 或 `NORM_HAMMING`），匹配器靠它们选距离                                      |
| `empty()`                                                                     | 对象是否为空                                                                                       |
| `write(FileStorage&)`、`read(const FileNode&)`、`getDefaultName()`              | 来自 `Algorithm`，用于持久化，见 [通用设施：Algorithm、FileStorage 与 TickMeter](1801_OpenCV_Core_Utility.md) |

实现步骤：

1.  **头文件**：在 `features2d.hpp` 里声明继承 `Feature2D` 的抽象类，写 `CV_WRAP` 的参数
    getter 与 setter，以及 `CV_WRAP static Ptr<MyFeat> create(...)`；用
    `CV_EXPORTS_W` 暴露，绑定自动生成，见 [hdr\_parser 解析头文件与 CV\_WRAP
    CV\_EXPORTS\_W 宏](1833_OpenCV_Binding_Python.md)；
2.  **实现类**：在 `src/` 里写 `MyFeat_Impl`，实现 `detectAndCompute`（让
    `detect`、`compute` 复用它，基类默认会转调）、`descriptorSize` 等；
3.  **约定**：
      - 关键点是 `KeyPoint`（位置 `pt`、尺度 `size`、方向 `angle`、响应 `response`、金字塔层
        `octave`、`class_id`）；方向用度，$\[0, 360)$，未知为 -1；
      - 描述子是 `Mat`，每行一个描述子，行数与关键点个数一致；检测后要按响应排序或截断时，同步重排描述子；
      - `mask` 为非零的位置才允许出关键点；
      - `useProvidedKeypoints == true`
        时，不再检测，直接对输入关键点计算描述子，并可能删除不能计算的点（如太靠近边界）；
4.  **性能路径**：热点函数走 `CV_CPU_DISPATCH` 与 `parallel_for_`，输入是 `UMat` 时可选
    OpenCL 路径，见 [OpenCL 加速架构](1772_OpenCV_OpenCL_Architecture.md)；
5.  **测试**：写精度测试（在标准图像上检测到的点数、重复率，`evaluation.cpp` 里有评估工具）与 perf 测试，见
    [精度测试写法](1782_OpenCV_Test_Accuracy.md)、[性能测试写法](1783_OpenCV_PerfTest_Writing.md)；
6.  **放哪个仓库**：专利有争议或依赖大模型的放 contrib，通用成熟的放主仓库，见
    [版本演进与仓库分工](1789_OpenCV_Overview_Versions.md)。

## Reference

  - OpenCV
    源码：`modules/features2d/include/opencv2/features2d.hpp`、`src/fast.cpp`、`fast.avx2.cpp`、`orb.cpp`、`sift.dispatch.cpp`、`sift.simd.hpp`、`feature2d.cpp`
  - Rosten & Drummond, *Machine learning for high-speed corner
    detection*, ECCV 2006；Rublee et al., *ORB: An efficient alternative
    to SIFT or SURF*, ICCV 2011；Lowe, *Distinctive Image Features from
    Scale-Invariant Keypoints*, IJCV 2004
