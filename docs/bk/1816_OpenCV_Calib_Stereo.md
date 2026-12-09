-----

| Title     | OpenCV Calib Stereo                                    |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-08T10:47:54Z`                                 |
| Updated @ | `2026-12-09T09:26:02Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1816) |

-----

# 立体视觉内部：StereoBM、StereoSGBM 与 stereoRectify

双目立体视觉的流水线是：标定得到两个相机的内外参 → **立体校正**（让两幅图的极线水平对齐）→ **视差计算**（在同一行上找匹配）→
重投影成深度。本文基于 4.15-dev
源码（`modules/calib3d/src/stereobm.cpp`、`stereosgbm.cpp`、`stereo_geom.cpp`、`calibration.cpp`），讲
`StereoBM` 与 `StereoSGBM` 的实现与优化、`stereoRectify` 的实现。原理见 [双目视差与
SGM](1725_3D_Camera_Stereo_Disparity.md)、[对极几何与三角化](1658_CV_Geometry_Epipolar.md)，路线见
[OpenCV RoadMap](1758_OpenCV_RoadMap.md)。5.x 里这部分被放进独立的 `stereo` 模块（快照里有
`stereobm.cpp`、`stereosgbm.cpp`、`stereo_geom.cpp`），见
[版本演进与仓库分工](1789_OpenCV_Overview_Versions.md)。

## StereoBM 与 StereoSGBM 的实现与优化

### 视差输出格式

两个类输出的视差图是 **定点数**：`CV_16S`，值为真实视差的 **16 倍**（`DISPARITY_SHIFT_16S = 4`，即
4 位小数）；`StereoBM` 内部还有 `DISPARITY_SHIFT_32S = 8`（32 位路径）。所以
`disp.convertTo(real, CV_32F, 1.0/16)` 才是以像素为单位的视差。无效视差用 `(minDisparity
- 1) * 16` 一类的特殊值表示。

### StereoBM：块匹配

`StereoBMImpl`（`stereobm.cpp`）的流程：

1.  **预滤波**：`PREFILTER_XSOBEL`（默认）用水平 Sobel 取梯度并截断到 `[-ftzero,
    ftzero]`（`prefilterXSobel`），消除光照差异；`PREFILTER_NORMALIZED_RESPONSE`
    用局部归一化（`prefilterNorm`）；用 `PrefilterInvoker` 与
    `parallel_for_(Range(0, 2), ...)` 对左右图并行预处理；
2.  **逐行匹配**：对左图每个像素，在右图同一行上搜索 `numDisparities` 个候选视差，代价为 $\\text{SAD} =
    \\sum \\lvert I\_L - I\_R \\rvert$（窗口 `blockSize ×
    blockSize`）；用**滑动窗口**更新：行内向右移动窗口时减去离开的列、加上进入的列（`hsad`
    缓冲，按行累加），所以代价与窗口大小无关，每像素每视差 $O(1)$；
3.  **取最小**：对每个像素取最小 SAD 的视差；
4.  **后处理**：
      - `textureThreshold`（默认 10）：窗口内纹理（SAD 的变化量）太低的像素标无效；
      - `uniquenessRatio`（默认 15）：最优与次优代价的比不够显著则无效；
      - 亚像素：对最优视差用相邻代价做抛物线插值，得到 1/16 像素精度；
      - `disp12MaxDiff`（默认 -1 即不检查）：左右一致性检查；
      - `speckleWindowSize`、`speckleRange`：用 `filterSpeckles` 去除小的孤立连通块。

**并行与向量化**：

  - 主循环 `FindStereoCorrespInvoker`
    按行划分成若干条带（`nstripes`），`parallel_for_(Range(0,
    nstripes), invoker)`，每个条带有自己的缓冲（`localBuf`、`cost`），见
    [为串行算子加并行](1768_OpenCV_ParallelFor_Practice.md)；
  - SIMD：`findStereoCorrespondenceBM_SIMD` 在 `CV_SIMD` 下用 16
    位整数向量并行处理多个视差候选（`sad_short`、`hsad_short`
    缓冲，`ndisp` 个候选一次向量化比较），否则走 `sad`、`hsad` 的 `int` 标量版本；
  - OpenCL：`ocl_stereobm` 提供 GPU 版本（输入是 `UMat` 时，且满足参数限制）；
  - 缓冲分配用 `BufferArea`（`buffer_area.private.hpp`）一次性分配所有缓冲，避免多次分配。

调参：`numDisparities`（必须是 16 的倍数，由最近距离与基线决定）、`blockSize`（奇数，3 到
21，越大越平滑越模糊）、`minDisparity`。StereoBM
速度快，适合纹理丰富、实时性要求高的场景，在弱纹理区域结果差。

### StereoSGBM：半全局匹配

`StereoSGBMImpl`（`stereosgbm.cpp`）实现 Hirschmüller 的
**SGM**（半全局匹配），把「逐像素独立匹配」改成「沿多个方向做代价聚合」：

$$ L\_r(p, d) = C(p, d) + \\min\\left( L\_r(p - r, d),; L\_r(p - r, d
\\pm 1) + P\_1,; \\min\_k L\_r(p - r, k) + P\_2 \\right) - \\min\_k
L\_r(p - r, k) $$

其中：$L\_r(p, d)$ 为沿方向 $r$ 到达像素 $p$ 视差为 $d$ 的聚合代价，$C(p, d)$ 为像素匹配代价，$P\_1$
惩罚相邻像素视差相差 1，$P\_2$ 惩罚视差跳变更大，最后减去最小项防止数值无限增长。最终代价 $S(p, d) = \\sum\_r
L\_r(p, d)$，取最小的 $d$。

OpenCV 的实现要点：

  - **像素代价**：`calcPixelCostBT` 用 **Birchfield-Tomasi**
    采样无关的代价（比较半像素插值后的灰度），对亚像素移动不敏感，8
    位图用 SIMD（`vx_load` 比较）加速；
  - **方向数**：`NR = 8`，`NR2 = NR/2`。模式 `MODE_SGBM`（默认）是单遍算法，只考虑 **5
    个方向**（官方文档的说法），速度与质量折中；`MODE_HH` 用完整 8
    个方向（`fullDP`，更精确，内存多）；`MODE_SGBM_3WAY` 用 3
    路快速近似（优化后的 `computeDisparity3WaySGBM`）；`MODE_HH4` 用 4 个方向；
  - **内存**：`fullDP` 时需要保存整幅图的 `Lr`（`costHeight =
    height`），否则只保存当前行与上一行；代价类型有
    `short` 与 `int` 两种（`CostType`）；
  - **并行**：垂直聚合与水平聚合各有
    `ParallelLoopBody`（`CalcVerticalSums`、`CalcHorizontalSums`），按列或行切分后
    `parallel_for_`；
  - **后处理**：`uniquenessRatio`、`speckleWindowSize`、`speckleRange`、`disp12MaxDiff`（左右一致性），以及亚像素插值，与
    BM 类似；
  - 参数 `P1`、`P2` 建议取 `8 * channels * blockSize^2` 与 `32 * channels *
    blockSize^2`，且 `P2 > P1`；
  - `preFilterCap` 截断预处理后的梯度，减少光照变化影响。

**StereoBM 与 StereoSGBM 的选择**：

| 对比项    | StereoBM    | StereoSGBM                   |
| ------ | ----------- | ---------------------------- |
| 速度     | 快           | 慢约一个数量级（`MODE_SGBM_3WAY` 更快） |
| 弱纹理与遮挡 | 差           | 好，聚合约束使视差平滑                  |
| 内存     | 小           | 较大，特别是 `MODE_HH`             |
| 适用     | 实时、嵌入式、纹理丰富 | 精度优先、室外、机器人                  |

对更高精度或实时的需求，业界常用 GPU 版（`cuda::StereoSGM` 在 contrib）或深度学习方法（如
RAFT-Stereo、IGEV），OpenCV 的 DNN 模块可以加载导出为 ONNX 的立体网络，见 [OpenCV DNN
模块](1755_OpenCV_DNN.md)。

## stereoRectify 立体校正的实现

立体校正的目标：用旋转 $R\_1$、$R\_2$
把两个相机的像平面旋转到**共面且行对齐**，使对应点只在水平方向有视差。`stereoRectify`（`stereo_geom.cpp`）实现的是**标定过的双目**的
Bouguet 算法（同系列 `stereoRectifyUncalibrated` 是 Hartley 的未标定方法，只用基础矩阵与匹配点，见
[对极几何与三角化](1658_CV_Geometry_Epipolar.md)）。

**输入**：两相机的内参与畸变、图像尺寸、两相机间的外参 $R$、$T$（`stereoCalibrate` 的输出），参数
`flags`（`CALIB_ZERO_DISPARITY`）、`alpha`、`newImageSize`。**输出**：校正旋转
`R1`、`R2`，新投影矩阵 `P1`、`P2`，重投影矩阵 `Q`，以及有效区域 `roi1`、`roi2`。

**步骤**（源码里 `Rodrigues`、`gemm`、叉积的使用对应下面各步）：

1.  **平分旋转**：把 $R$ 的旋转向量 $\\omega = \\operatorname{Rodrigues}(R)$
    平分，两个相机各转一半：$r\_r = \\operatorname{Rodrigues}(\\omega
    / 2)$（`r_r`），使两相机的相对旋转被对称地消除，减小重投影畸变；
2.  **让基线水平**：把平移 $t$ 变换到公共坐标系后，选 $x$ 或 $y$ 轴中与基线方向更接近的（`idx`）作为目标方向
    $u$（源码里 `_uu[idx] = c > 0 ? 1 : -1`），再求把基线转到该轴的旋转：旋转轴 $w = t
    \\times u$（叉积，`ww`）、旋转角取两向量夹角，得到旋转 `wR`；横向（水平）与纵向（竖直）基线都能处理；
3.  **组合**：$R\_1 = wR \\cdot r\_r^{T}$，$R\_2 = wR \\cdot r\_r$（源码里的
    `gemm` 带转置标志）；
4.  **新投影矩阵**：`P1`、`P2`
    的焦距取两相机的平均或较小者，保证两幅校正图的焦距一致；`CALIB_ZERO_DISPARITY`
    时把两幅图的主点对齐到同一位置（无穷远处视差为 0），否则允许主点在水平（或垂直）方向保持各自位置；
5.  **缩放与平移（alpha）**：`alpha` 控制校正后视野的取舍：0 表示只保留所有像素都有效的内部矩形（无黑边，视野小），1
    表示保留所有原始像素（有黑边），中间值线性插值（源码里 `s = s0 * (1 - alpha) + s1 *
    alpha`），`alpha < 0` 用默认行为；其中 `getUndistortRectangles`
    计算校正后内外有效矩形；
6.  **Q 矩阵**：4×4 的重投影矩阵，使 `reprojectImageTo3D` 能把 $(x, y, d)$ 变成三维点：

$$ \\begin{bmatrix} X \\ Y \\ Z \\ W \\end{bmatrix} = Q \\begin{bmatrix}
x \\ y \\ d \\ 1 \\end{bmatrix} $$

其中：$(x, y)$ 为校正图上的像素，$d$ 为视差，$(X/W, Y/W, Z/W)$ 为相机坐标系的三维点。

**之后**：用 `initUndistortRectifyMap(K, d, R1, P1, size, CV_16SC2, map1,
map2)` 生成映射，再 `remap` 得到校正图（见 [几何变换内部：resize、warpAffine、remap
与定点插值表](1807_OpenCV_ImgProc_Warp.md)），然后送进 `StereoBM` 或
`StereoSGBM`，输出视差再用 `reprojectImageTo3D(disp, xyz, Q)`。

**实践要点**：

1.  标定质量决定校正质量：先看 `stereoCalibrate` 的 RMS 与每对图像的极线误差，见
    [标定精度评估](1646_Media_Image_Camera_Calibration_Accuracy.md)；
2.  验证校正：在校正后的左右图拼接画水平线，同名点应在同一行；
3.  视差范围 `numDisparities` 由最近距离与基线决定：$d = f B / Z$，其中：$f$ 为焦距（像素），$B$
    为基线，$Z$ 为深度；
4.  三相机共线情形有 `rectify3Collinear`（`stereo_geom.cpp`）。

## Reference

  - OpenCV
    源码：`modules/calib3d/src/stereobm.cpp`、`stereosgbm.cpp`、`stereo_geom.cpp`、`modules/calib3d/include/opencv2/calib3d.hpp`
  - Hirschmüller, *Stereo Processing by Semiglobal Matching and Mutual
    Information*, TPAMI 2008；Birchfield & Tomasi, *A pixel dissimilarity
    measure that is insensitive to image sampling*, TPAMI 1998；Bouguet,
    *Camera Calibration Toolbox for Matlab*；Hartley & Zisserman,
    *Multiple View Geometry*
