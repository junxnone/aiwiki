-----

| Title     | OpenCV Video OpticalFlow                               |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-08T10:48:11Z`                                 |
| Updated @ | `2026-12-09T09:26:09Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1817) |

-----

# 光流内部：calcOpticalFlowPyrLK 与 Farneback

`video`
模块里的两个经典光流实现分别代表两条路线：**稀疏光流**（LK，只跟踪指定的点，快）与**稠密光流**（Farneback，给每个像素一个运动向量，慢但信息全）。本文基于
4.15-dev
源码（`modules/video/src/lkpyramid.cpp`、`lkpyramid.simd.hpp`、`optflowgf.cpp`），讲
`calcOpticalFlowPyrLK` 的实现与金字塔、Farneback 稠密光流的实现。原理见
[光流](0559_CV_OpticalFlow.md)，路线见 [OpenCV
RoadMap](1758_OpenCV_RoadMap.md)。

## calcOpticalFlowPyrLK 的实现与金字塔

### 算法

Lucas-Kanade 假设窗口内的所有像素有相同的运动 $(u, v)$，对窗口内每个像素有亮度恒定约束 $I\_x u + I\_y v
+ I\_t = 0$，联立后最小二乘求解：

$$ \\begin{bmatrix} \\sum I\_x^2 & \\sum I\_x I\_y \\ \\sum I\_x I\_y &
\\sum I\_y^2 \\end{bmatrix} \\begin{bmatrix} u \\ v \\end{bmatrix} = -
\\begin{bmatrix} \\sum I\_x I\_t \\ \\sum I\_y I\_t \\end{bmatrix} $$

其中：$I\_x$、$I\_y$ 为窗口内像素的空间梯度，$I\_t$ 为两帧的时间差，求和遍历窗口内所有像素，左侧 $2 \\times 2$
矩阵就是 Harris 角点检测里的结构张量（`goodFeaturesToTrack`
选角点的依据）。矩阵的**最小特征值**太小意味着窗口缺乏纹理（孔径问题），无法可靠求解。

### 金字塔与迭代

LK 只在**小位移**下成立。OpenCV 的做法是**金字塔 + 迭代**：

1.  对前后两帧各建图像金字塔（`buildOpticalFlowPyramid`，每层降采样为一半，也可用
    `withDerivatives=true` 同时预算每层的梯度图，用 Scharr 算子，`calcScharrDeriv`）；
2.  从**最粗层**开始：把初始位移设为零（或用 `OPTFLOW_USE_INITIAL_FLOW` 的用户猜测），在该层迭代求位移；
3.  把位移 **乘 2** 传给下一层作为初值，继续迭代；直到最细层；
4.  每层的迭代：用当前位移把第二帧的窗口用**双线性插值**取出（亚像素），求误差图
    $I\_t$，解上面的线性方程得增量，加到位移上，直到增量小于
    `criteria.epsilon` 或迭代次数达到 `criteria.maxCount`（默认 30 次、0.01）。

这样即使原图位移有几十个像素，在 $L$ 层金字塔上变成 $d/2^L$，满足小位移假设。主要参数：`winSize`（默认
21×21）、`maxLevel`（默认 3，即 4
层）、`criteria`、`flags`、`minEigThreshold`（默认 $10^{-4}$）。

### 实现与优化（`lkpyramid.cpp`）

  - **并行**：`LKTrackerInvoker` 是 `ParallelLoopBody`，**每个特征点一个任务**（`Range`
    的下标是点序号），点之间完全独立，近似线性加速，见
    [为串行算子加并行](1768_OpenCV_ParallelFor_Practice.md)。梯度图的计算（`ScharrDerivInvoker`）按行并行；
  - **每点的实现**：
    1.  取前一帧窗口的 `IWinBuf`（亚像素插值后的灰度）与梯度 `dIptr`，预先算好结构张量 $A\_{11},
        A\_{12}, A\_{22}$ 与它的行列式；
    2.  由最小特征值判断（`minEig < minEigThreshold || D <
        FLT_EPSILON`）窗口是否可跟踪，不可跟踪的点 `status = 0`；
    3.  迭代内只需要重新取第二帧窗口、算 $b$ 向量，用预算好的逆矩阵求位移，**雅可比不随迭代变化**，所以每次迭代很便宜；
  - **SIMD**：窗口内的乘加用 128 位向量（`v_float32x4`，源码里 `#if CV_SIMD128 &&
    !CV_NEON` 的分支）；`lkpyramid.simd.hpp` 里有多 ISA 分派的版本；
  - **定点梯度**：梯度是 `short`（`CV_16SC2`，每个像素存 $(I\_x, I\_y)$），窗口像素缓冲是
    `short` 定点，减少带宽；
  - **HAL**：每层调用前先 `CALL_HAL(LKOpticalFlowLevel,
    cv_hal_LKOpticalFlowLevel, ...)`，外部库可接管逐层实现，见 [HAL
    函数级替换接口](1770_OpenCV_HAL_Replacement.md)，`ScharrDeriv`
    也有 `cv_hal_ScharrDeriv`；
  - **OpenCL**：`ocl_calcOpticalFlowPyrLK` 提供 GPU 版本；
  - 面向对象接口：`SparsePyrLKOpticalFlow`（继承
    `SparseOpticalFlow`，`SparsePyrLKOpticalFlowImpl`）把参数封装成对象，供
    `DISOpticalFlow` 等同族接口统一使用。

**使用建议**：

1.  用 `goodFeaturesToTrack`（Shi-Tomasi）选可跟踪的点，不要在无纹理区域选点；
2.  检查 `status`（跟踪是否成功）与 `err`（窗口残差），并做**前后向一致性检验**：把跟到的点反向再跟回去，距离原位置大于
    1 像素的丢弃；
3.  定期重新检测补点，防止点越跟越少；
4.  大位移就加大 `maxLevel`；快速运动加大 `winSize` 但会变慢且对边界处理更敏感；
5.  预先用 `buildOpticalFlowPyramid`
    建好金字塔并复用（连续帧里上一帧的金字塔可直接用作下一对的「前一帧」），能省近一半的建塔时间。

## Farneback 稠密光流的实现

`calcOpticalFlowFarneback`（`optflowgf.cpp`，C++ 接口 `FarnebackOpticalFlow`
类）对每个像素估计位移，不依赖特征点。

### 算法思路

1.  **多项式展开**：把每个像素的邻域用二次多项式近似：$f(x) \\approx x^T A x + b^T x +
    c$，其中：$A$ 为对称矩阵（二阶系数），$b$ 为一阶系数向量，$c$
    为常数项。系数用**高斯加权最小二乘**求得，并且可以用**可分离滤波**（行与列各做一次一维卷积）高效实现。源码里
    `FarnebackPolyExp` 完成它，窗口大小 `polyN`（5 或 7，源码断言 `polyN_ == 5 ||
    polyN_ == 7`）与高斯标准差 `polySigma`（`polyN=5` 对应 1.1，`polyN=7` 对应 1.5）；
2.  **位移推导**：一幅图经平移 $d$ 后，二次多项式系数的关系是 $b\_2 = b\_1 - 2 A d$，所以 $A d =
    \\frac{1}{2}(b\_1 - b\_2)$。对每个像素算出 $A$ 与 $\\Delta b$；
3.  **邻域聚合**：位移在一个窗口内平滑变化，用窗口内加权最小二乘求解 $d$。`FarnebackUpdateMatrices`
    先为每个像素算出 $A^TA$ 与 $A^T \\Delta b$ 的分量（并用当前光流对第二帧做 warp），然后用
    `winSize`
    大小的窗口做**均值模糊**（`FarnebackUpdateFlow_Blur`）或**高斯模糊**（`OPTFLOW_FARNEBACK_GAUSSIAN`，`FarnebackUpdateFlow_GaussianBlur`）聚合，再解每个像素的
    $2 \\times 2$ 方程；
4.  **金字塔与迭代**：从粗到细（`pyrScale` 默认 0.5，`numLevels` 默认 5），每层迭代
    `numIters`（默认 10）次，上一层的光流上采样后作为本层初值，大位移也能被处理。源码里有一个最小层尺寸
    `min_size = 32`，层数会被裁剪到图像缩小后不小于 32 像素；`fastPyramids` 用更快的金字塔构造（要求
    `pyrScale = 0.5`）。

### 实现与优化

| 步骤    | 并行与优化                                                                                                     |
| ----- | --------------------------------------------------------------------------------------------------------- |
| 多项式展开 | `parallel_for_(Range(0, height), ...)`，按行并行；可分离高斯，预算 `g`、`xg`、`xxg` 三组一维核，用滑动缓冲                           |
| 更新矩阵  | `FarnebackUpdateMatrices` 按行并行，每行用当前光流在第二帧上做双线性采样                                                         |
| 窗口聚合  | `FarnebackUpdateFlow_Blur` 用 box 累加（滑动窗口，$O(1)$ 每像素）；高斯版 `FarnebackUpdateFlow_GaussianBlur` 更精确但更慢，同样按行并行 |
| 金字塔   | `FarnebackPolyExpPyr` 为每一层预先算多项式系数，两帧的各层各算一次                                                              |

参数影响：`winSize` 越大越平滑、越抗噪但边界模糊；`polyN` 越大对噪声越稳但丢细节；`numIters`
越多越精确；`pyrScale < 0.5` 的金字塔层间跨度大，层数少但粗层的位移误差更大。

### 与其他稠密光流的关系

`video` 模块里还有 `DISOpticalFlow`（`dis_flow.cpp`，Dense Inverse
Search，速度快，适合实时）、`VariationalRefinement`（`variational_refinement.cpp`，变分精修，可叠在其他方法之后）。从精度到速度的大致顺序：深度学习方法（RAFT
等，通过 DNN 模块部署）\> Farneback ≈ DIS（精度）；DIS \>
Farneback（速度）。选型时用同一组数据在目标硬件上实测，见
[性能分析方法](1805_OpenCV_Profile_Method.md)。

## Reference

  - OpenCV
    源码：`modules/video/src/lkpyramid.cpp`、`lkpyramid.simd.hpp`、`optflowgf.cpp`、`dis_flow.cpp`、`modules/video/include/opencv2/video/tracking.hpp`
  - Lucas & Kanade, *An Iterative Image Registration Technique with an
    Application to Stereo Vision*, 1981；Bouguet, *Pyramidal
    Implementation of the Lucas Kanade Feature Tracker*；Farnebäck,
    *Two-Frame Motion Estimation Based on Polynomial Expansion*, SCIA
    2003
