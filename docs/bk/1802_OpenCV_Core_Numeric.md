-----

| Title     | OpenCV Core Numeric                                    |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-08T10:46:13Z`                                 |
| Updated @ | `2026-12-09T09:24:29Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1802) |

-----

# 数值算法：矩阵运算、DFT 与 kmeans PCA RNG

`core` 里除了数据结构，还有一批经典的数值算法：矩阵乘与线性方程求解、奇异值分解、傅里叶变换、聚类与降维、随机数。它们是
imgproc、calib3d、dnn 的底层，也展示了 OpenCV
如何在「自己写的参考实现」与「外部加速库」（HAL、IPP、OpenCL、LAPACK、Eigen）之间分派。本文基于
4.15-dev
源码（`matmul.dispatch.cpp`、`lapack.dispatch.cpp`、`dxt.cpp`、`kmeans.cpp`、`pca.cpp`、`rand.cpp`），路线见
[OpenCV RoadMap](1758_OpenCV_RoadMap.md)。

## 矩阵运算：gemm、solve 与 SVD

**gemm**：`cv::gemm(A, B, alpha, C, beta, D, flags)` 计算：

$$ D = \\alpha \\cdot \\operatorname{op}(A) \\cdot \\operatorname{op}(B)
+ \\beta \\cdot \\operatorname{op}(C) $$

其中：$\\operatorname{op}(\\cdot)$ 表示是否转置，由 `flags` 里的
`GEMM_1_T`、`GEMM_2_T`、`GEMM_3_T` 控制；$\\alpha$、$\\beta$
是标量系数。`matmul.dispatch.cpp` 里的分派顺序：

1.  **OpenCL**：当输出是 `UMat` 且维度不超过 2，先尝试 `CV_OCL_RUN`（有 AMD BLAS 时走 BLAS
    路径，否则用 OpenCL kernel），见 [算子如何走到
    OpenCL](1774_OpenCV_OpenCL_Dispatch.md)；
2.  **HAL**：`hal::gemm32f` / `gemm64f` / `gemm32fc` / `gemm64fc` 的入口先
    `CALL_HAL(gemm32f, cv_hal_gemm32f, ...)`，外部硬件库接管则直接返回，见 [HAL
    函数级替换接口](1770_OpenCV_HAL_Replacement.md)；
3.  **CPU 参考实现**：把矩阵分块，用 SIMD（`matmul.simd.hpp`，多 ISA 分派）的小块乘累加；编译时带
    `HAVE_LAPACK` 或使用 Eigen 时会走相应的库；
4.  表达式层：`A * B + C` 可被 `MatOp_GEMM` 融合成一次 `gemm`，见
    [接口抽象：InputArray、类型系统与
    MatExpr](1800_OpenCV_Core_InputArray.md)。

**solve 与 invert**：`cv::solve(A, b, x, method)` 的 `method`：

| 方法                | 适用        | 说明                           |
| ----------------- | --------- | ---------------------------- |
| `DECOMP_LU`       | 方阵、可逆     | LU 分解，默认；返回值指示是否可解           |
| `DECOMP_CHOLESKY` | 对称正定      | 速度快，不满足条件会失败                 |
| `DECOMP_QR`       | 一般矩阵、最小二乘 | 数值更稳                         |
| `DECOMP_SVD`      | 奇异或病态矩阵   | 最稳、最慢，给出最小范数最小二乘解            |
| `DECOMP_EIG`      | 对称矩阵      | 用特征分解                        |
| `DECOMP_NORMAL`   | 附加标志      | 先转成正规方程 $A^T A x = A^T b$ 再解 |

LU 与 Cholesky 在 `lapack.dispatch.cpp` 里是对 `hal::LU32f` / `LU64f` /
`Cholesky32f` 等的封装，同样可由 HAL 替换。`cv::invert(A, dst, method)`
也用同一批方法；`determinant` 针对小矩阵有展开公式。

**SVD**：`cv::SVD::compute` 调用 `_SVDcompute`，最终进到 `hal::SVD32f` /
`SVD64f`，内部是 **Jacobi
单边旋转法**（`JacobiSVD`）：反复对列做平面旋转直到列正交，精度高但复杂度较大，适合中小矩阵（标定、PnP、基础矩阵估计里的矩阵都很小）。`eigen()`
对称矩阵特征分解在没有 Eigen 库时也用 Jacobi 方法；定义了 `HAVE_EIGEN` 时用 Eigen 的
`SelfAdjointEigenSolver`。

阅读建议：先读 `gemm` 的 flags 处理与分块，再读 `LU` 的选主元与回代；任何新的矩阵函数都要考虑 `float` 与
`double`、转置标志、连续性与原地操作。

## DFT 与 DCT 的实现

`dxt.cpp` 同时包含
`cv::dft`、`cv::idft`、`cv::dct`、`cv::idct`、`cv::mulSpectrums` 与
`getOptimalDFTSize`。

**混合基算法**：

  - `DFTFactorize(n, factors)` 把长度 `n` 分解成因子序列：先提取 2
    的幂（`((n-1)^n)+1)>>1` 技巧取最低位的 2 的幂），再依次试除奇数因子
    3、5、7……，剩下的大素数单独作为一个因子；`n <= 5`
    直接一个因子；
  - `DFTInit` 根据因子序列计算位反转（digit-reversal）置换表 `itab` 和旋转因子表 `wave`；
  - `DFT` 模板函数（`DFT_32f`、`DFT_64f`）按因子逐级做蝶形：对 2、3、4、5 等小基有展开的专用代码，其余用通用
    DFT，复杂度是 $O(N \\sum p\_i)$，$p\_i$ 为各因子。大素数因子会让它退化，所以**长度应当是 2、3、5
    的乘积**；
  - 实数输入有专门的「打包（pack）」格式（`RToPack`、`PackToR`），输出只存一半频谱，用
    `DFT_COMPLEX_OUTPUT` 才展开成复数。

**最优尺寸 `getOptimalDFTSize`**：源码里有一张按升序排列的预算表
`optimalDFTSizeTab`（元素是只含小素因子、DFT 高效的长度，如
1、2、3、4、5、6、8、9、10、12、15、16、18……），函数在表上二分，返回不小于输入的最小项；输入超过表上限时返回
-1。用法：滤波或相关用 DFT 加速时，先把图像补零到 `getOptimalDFTSize(rows)` ×
`getOptimalDFTSize(cols)`，再变换：

``` cpp
int m = cv::getOptimalDFTSize(img.rows), n = cv::getOptimalDFTSize(img.cols);
cv::Mat padded;
cv::copyMakeBorder(img, padded, 0, m - img.rows, 0, n - img.cols, cv::BORDER_CONSTANT);
```

补零带来的额外计算远小于不规则尺寸的低效。表中的最优性来自「分解因子只有 2、3、5 的数最快」的经验，见
[频域滤波器](1651_CV_FrequencyFilter.md) 与 [matchTemplate 的 FFT
实现](1812_OpenCV_Features_Matcher.md)。

**加速分派**（`dxt.cpp` 里可见）：

  - `CALL_HAL(dft, cv_hal_dft, ...)`：HAL 可整体接管一维 DFT；
  - IPP：在 `HAVE_IPP` 下直接调
    `ippsDFTFwd_CToC`、`ippsDFTFwd_RToPack`、`ippsDFTInv_PackToR` 等；
  - OpenCL：`ocl_dft_rows`、`ocl_dft_cols`、`ocl_mulSpectrums`，在输出为 `UMat`
    时使用，可选依赖 AMD 的 FFT 库（`WITH_OPENCLAMDFFT`），见 [后端编译：CUDA、IPP MKL
    OpenVINO、OpenCL Vulkan](1795_OpenCV_Build_Backend.md)；
  - 2D 变换是「先对行做一维变换，再对列做」，列方向通过转置式的缓冲区块来避免跨行访问的 cache 问题。

DCT 基于 DFT 实现（先重排成对称序列再用 DFT，源码里是 `DCT` 函数及对应的初始化表）。`mulSpectrums`
做频域逐点复数乘（可选共轭），是卷积与相关的核心。

## kmeans、PCA 与随机数

**kmeans**（`kmeans.cpp`）：

  - 初始化：`KMEANS_RANDOM_CENTERS`（随机选点）、`KMEANS_PP_CENTERS`（k-means++，按距离概率选下一个中心，`generateCentersPP`，选点时也用了
    `parallel_for_` 加速）、`KMEANS_USE_INITIAL_LABELS`（用给定标签）；
  - 多次尝试：参数 `attempts`，每次从新的初始化开始，取紧凑度（总距离平方和）最小者，所以耗时近似线性随 `attempts`
    增长；
  - 迭代：每轮「分配（每个样本找最近中心）→ 更新（重算均值）」，距离计算部分用 `parallel_for_` 并行，粒度按 `dims
    * N * K` 计算，见 [为串行算子加并行](1768_OpenCV_ParallelFor_Practice.md)；距离函数是
    `hal::normL2Sqr_`；
  - 终止条件由 `TermCriteria` 的最大迭代次数与中心移动量（`epsilon`）决定。

**PCA**（`pca.cpp`）：先算均值，再算协方差矩阵，用 `eigen()` 求特征值与特征向量，保留前
`maxComponents` 个或使累计方差达到 `retainedVariance` 的分量；协方差矩阵可以用 `gemm` 计算，投影也是
`gemm`。数据按行或按列放（`DATA_AS_ROW`、`DATA_AS_COL`），样本数小于维度时有一个转置技巧（对 $A A^T$
而不是 $A^T A$ 做特征分解以降低规模，源码注释里有推导）。`PCA` 也继承了持久化的 `write`、`read`，见
[通用设施：Algorithm、FileStorage 与
TickMeter](1801_OpenCV_Core_Utility.md)。

**RNG**：`cv::RNG` 是\*\*乘加进位（multiply-with-carry）\*\*随机数发生器：

$$ s\_{n+1} = (s\_n \\bmod 2^{32}) \\cdot 4164903690 + \\lfloor s\_n /
2^{32} \\rfloor $$

其中：$s\_n$ 是 64 位状态，`next()` 取 $s\_{n+1}$ 的低 32 位作为输出（`operations.hpp` 里
`state = (uint64)(unsigned)state * 4164903690U + (unsigned)(state
>> 32)`）。优点是极快、状态小；缺点是周期有限、不适合密码学。另有 `RNG_MT19937`（梅森旋转）。`theRNG()`
是**线程局部**的全局生成器（每线程一份，见 [Mat 内存模型：头与数据分离、step、分配器与
TLS](1799_OpenCV_Core_Mat.md)），所以多线程里随机序列互不干扰；`parallel_for_` 的实现还会为
body 重置或保存 RNG 状态以保证可复现，见 [parallel\_for\_
的实现](1766_OpenCV_ParallelFor_Framework.md)。`rand.cpp` 里还有
`randu`（均匀）、`randn`（高斯）、`randShuffle`，它们按类型分派到 SIMD 友好的实现。

## Reference

  - OpenCV
    源码：`modules/core/src/matmul.dispatch.cpp`、`matmul.simd.hpp`、`lapack.dispatch.cpp`、`lapack.simd.hpp`、`dxt.cpp`、`kmeans.cpp`、`pca.cpp`、`rand.cpp`
  - Golub & Van Loan, *Matrix Computations*；Cooley–Tukey FFT；Arthur &
    Vassilvitskii, *k-means++*
