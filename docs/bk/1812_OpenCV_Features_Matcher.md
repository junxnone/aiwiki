-----

| Title     | OpenCV Features Matcher                                |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-08T10:47:25Z`                                 |
| Updated @ | `2026-12-09T09:25:37Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1812) |

-----

# 匹配内部：BFMatcher、FLANN 与 matchTemplate 的 FFT 实现

特征匹配要在两组描述子里找最近邻，模板匹配要在大图里滑动比较小图，它们的朴素实现都是「$O(NM)$ 级别的暴力比较」。OpenCV
的做法是：描述子匹配用**批量距离计算**加可选的近似最近邻索引；模板匹配用**频域相关**加分块。本文基于
4.15-dev
源码（`modules/features2d/src/matchers.cpp`、`modules/imgproc/src/templmatch.cpp`），讲
BFMatcher 与 FLANN 的实现、matchTemplate 的 FFT 实现。原理见
[特征匹配](1656_CV_Matching.md)、[模板匹配](0433_OpenCV_IP_MatchTemplate.md)，路线见
[OpenCV RoadMap](1758_OpenCV_RoadMap.md)。

## BFMatcher 与 FLANN 的实现

### DescriptorMatcher 接口

`DescriptorMatcher`（`matchers.cpp`）是统一接口：`add`
训练描述子、`train`、`match`（最近邻）、`knnMatch`（前 $k$
近邻）、`radiusMatch`（半径内全部），还可以带掩码。用户调用 `knnMatch` 时，基类先
`train()`，再转给子类的 `knnMatchImpl`（`radiusMatch` 同理）。返回值 `DMatch` 含
`queryIdx`、`trainIdx`、`imgIdx`、`distance`。

### BFMatcher：暴力匹配

`BFMatcher(normType, crossCheck)`：

  - `normType` 选距离：浮点描述子（SIFT）用 `NORM_L2`；二进制描述子（ORB、BRISK）用
    `NORM_HAMMING`（`NORM_HAMMING2` 用于 `WTA_K=3 或 4` 的 ORB）。必须与描述子的
    `defaultNorm()` 一致，见 [特征点内部：FAST、ORB、SIFT 与 Feature2D
    接口](1811_OpenCV_Features_Detector.md)；
  - `crossCheck=true`：只保留「互为最近邻」的匹配（A 的最近邻是 B，B 的最近邻也是
    A），以更高计算量换更少误匹配，此时 `knn` 只能为 1；
  - **实现**：`knnMatchImpl` 的核心是 `batchDistance(queryDescriptors,
    trainDescriptors, dist, dtype, nidx, normType, knn, mask, update,
    crossCheck)`（`core` 里的批量距离函数）：一次计算整批查询点到整批训练点的距离，并就地维护前 $k$
    小的候选（`nidx` 保存下标），避免先生成完整的 $N \\times M$ 距离矩阵再排序；
  - 距离内核：L2 平方距离、L1、Hamming 都有 SIMD 实现（Hamming 用按字节的 `popcount` 或查表，近几代
    CPU 的专用指令更快），见 [基础
    API：类型、加载存储、运算与规约](1760_OpenCV_SIMD_API_Basic.md)；
  - **OpenCL**：描述子是 `UMat` 时尝试 GPU 版本（`brute_force_match.cl` 的
    `BruteForceMatch_Match` 等 kernel），内核按块把描述子读进本地内存，并按设备类型（CPU 设备与 GPU
    设备）选择不同的块大小；
  - 复杂度 $O(N M D)$（$N$ 查询数，$M$ 训练数，$D$ 维数）。对几千个特征的图像对，BFMatcher
    一般够用；描述子数上万、实时场景才需要索引。

### FlannBasedMatcher：近似最近邻

`FlannBasedMatcher(indexParams, searchParams)` 基于 `flann` 模块的索引：

  - `train()` 时把所有 `add` 过的描述子合并成一个矩阵，建立
    `flann::Index`；描述子数量变化后需要重新建索引（代码里检查
    `addedDescCount`）；
  - **索引类型**由 `indexParams` 决定：

| 索引                                                          | 适用          | 说明                             |
| ----------------------------------------------------------- | ----------- | ------------------------------ |
| `KDTreeIndexParams(trees)`                                  | 浮点描述子（SIFT） | 多棵随机 k-d 树；`trees` 默认 4，越多越准越慢 |
| `LshIndexParams(table_number, key_size, multi_probe_level)` | 二进制描述子（ORB） | 局部敏感哈希，按位采样建哈希表                |
| `HierarchicalClusteringIndexParams`、`KMeansIndexParams` 等   | 通用          | 层次聚类等                          |

  - **搜索参数** `SearchParams(checks)`：`checks`
    是搜索时最多访问的叶节点数，**越大越准越慢**，是精度与速度的主要旋钮；
  - **默认构造**用 `KDTreeIndexParams`，所以对二进制描述子必须显式传
    `LshIndexParams`，否则会因类型不匹配出错；
  - `FlannBasedMatcher` 返回的是**近似**结果，可能漏掉真正的最近邻，需要精度校验时与 BFMatcher
    对比，召回率不足就增加 `checks` 或 `trees`；
  - 何时用：描述子库很大（几万到百万，如图像检索、SLAM 回环）。几千点的普通两图匹配，建索引的开销可能比暴力匹配还大。

### 匹配后处理

  - **Lowe 比率检验**：对 `knnMatch(k=2)` 的结果，若 `m.distance < ratio *
    n.distance`（常取 0.7 到 0.8）才保留，是最常用的筛选，OpenCV 不内置，由用户代码完成；
  - **几何验证**：用 RANSAC 估计单应或基础矩阵剔除外点，见 [RANSAC 与 USAC
    框架实现](1813_OpenCV_Geometry_RANSAC.md)；
  - 位置先验与掩码：`mask` 参数限制候选集合，能有效降低计算量。

## matchTemplate 的 FFT 实现

`matchTemplate(image, templ, result, method, mask)` 在 `image` 上滑动
`templ`，每个位置算一个相似度，输出大小为 $(W - w + 1) \\times (H - h + 1)$ 的 `CV_32F`
图。**所有方法都建立在互相关之上**：

$$ R\_{\\text{CCORR}}(x, y) = \\sum\_{x', y'} T(x', y') \\cdot I(x + x',
y + y') $$

其中：$T$ 为模板，$I$ 为图像，$(x', y')$ 遍历模板内的像素，$(x, y)$
为滑动位置。其余方法在它基础上用「窗口内图像的和与平方和」做修正：

| 方法                                   | 在互相关之外还需要                                                                                                                                           |
| ------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| `TM_SQDIFF`                          | $\\sum (T - I)^2 = \\sum T^2 - 2\\sum T I + \\sum I^2$，需要窗口内 $\\sum I^2$（用**积分图**，见 [形态学、直方图与积分图的优化](1809_OpenCV_ImgProc_Morph.md)）与固定的 $\\sum T^2$ |
| `TM_CCORR_NORMED`、`TM_SQDIFF_NORMED` | 除以 $\\sqrt{\\sum T^2 \\cdot \\sum I^2}$                                                                                                             |
| `TM_CCOEFF`、`TM_CCOEFF_NORMED`       | 先减去均值，需要窗口内 $\\sum I$ 与 $\\sum I^2$                                                                                                                 |

**互相关的计算**：`crossCorr`（`templmatch.cpp`）用**分块的 FFT**：

1.  选块大小：`blockScale = 4.5`，`minBlockSize = 256`，先取模板尺寸的 4.5 倍，不足 256
    就补到 256，再不超过结果尺寸；
2.  补到最优 DFT 尺寸：`dftsize = getOptimalDFTSize(block + templ - 1)`，宽度至少为
    2，见 [数值算法：矩阵运算、DFT 与 kmeans PCA
    RNG](1802_OpenCV_Core_Numeric.md)；然后**重新**计算每块能产出的结果大小（`dftsize
    - templ + 1`）；
3.  对模板做一次 `dft`，得到模板频谱；
4.  对图像逐块：取块 → `dft` → 与模板频谱做 `mulSpectrums`（**共轭乘**，相关而非卷积）→ 逆
    `dft`（`DFT_INVERSE | DFT_REAL_OUTPUT | DFT_SCALE`）→ 取有效区域写入结果；
5.  多通道图像对每个通道分别算再累加。

**为什么要分块**：一次对整幅大图做 FFT 的计算量是 $O(N \\log N)$，但需要整幅图大小的复数缓冲；而模板很小时（如
20×20）整图 FFT 浪费很大。\*\*重叠保留（overlap-save）\*\*风格的分块让每块大小与模板成比例（约 4.5
倍），缓冲小、缓存友好，总复杂度 $O(N \\log b)$（$b$ 为块大小）。

**与暴力相关的比较**：直接空间域计算量为 $O(N \\cdot w h)$。当模板很小时暴力更快，所以 OpenCL 路径里有
`useNaive`（模板高宽都小于 18 就用朴素 kernel `matchTemplate_Naive_CCORR`），CPU 路径统一用
DFT，因为 DFT 的块参数下限（256）已经保证了对小模板也不会太差。

**分派与优化**：

  - `CV_OCL_RUN`：结果是 `UMat` 时走 OpenCL（`ocl_matchTemplate`，大模板用
    `convolve_dft`，小模板用朴素 kernel；归一化方法用 `integral` 与 `sumTemplate`
    求和辅助量）；
  - HAL：`cv_hal_matchTemplate` 可整体接管，成功后仍由 `common_matchTemplate` 做
    `TM_SQDIFF_NORMED`、`TM_CCOEFF*` 的修正步骤，见 [HAL
    函数级替换接口](1770_OpenCV_HAL_Replacement.md)；
  - 8 位图的 `TM_SQDIFF` 系列用 `double` 缓冲（`use64f`）避免精度损失，算完转回 `float`；
  - 带 `mask` 的版本走 `matchTemplateMask`，是一系列额外的互相关组合；
  - 限制：`image` 与 `templ` 类型必须相同，且是 `CV_8U` 或
    `CV_32F`；模板大于图像时会交换角色（`needswap`）。

**实践建议**：

1.  模板匹配对旋转、缩放、光照变化敏感，需要时用多尺度、多角度或改用特征方法；
2.  搜索区域越小越快：先缩小图像（金字塔）粗匹配，再在原图的局部精修；
3.  结果取极值用 `minMaxLoc`，亚像素用抛物线插值，见 [亚像素角点](1721_CV_Subpixel.md)；
4.  要重复匹配同一模板，自己缓存模板频谱可以省掉每次的模板 `dft`（API 不提供，需要用 `dft` 与 `mulSpectrums`
    自己写）。

## Reference

  - OpenCV
    源码：`modules/features2d/src/matchers.cpp`、`modules/imgproc/src/templmatch.cpp`、`modules/flann`、`modules/core/src/batch_distance.cpp`（`batchDistance`）
  - Muja & Lowe, *Fast Approximate Nearest Neighbors with Automatic
    Algorithm Configuration*, VISAPP 2009
