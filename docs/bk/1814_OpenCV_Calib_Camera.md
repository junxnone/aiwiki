-----

| Title     | OpenCV Calib Camera                                    |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-08T10:47:40Z`                                 |
| Updated @ | `2026-12-09T09:25:49Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1814) |

-----

# 相机标定内部：calibrateCamera、棋盘格检测与鱼眼模型

标定是 `calib3d`
最老也最复杂的一块：先从图像里找到标定板角点，再用多张图的对应关系求相机内参、畸变与每张图的外参，最后用大规模非线性优化精修。本文基于
4.15-dev
源码（`modules/calib3d/src/calibration.cpp`、`calibration_base.cpp`、`calibinit.cpp`、`chessboard.cpp`、`fisheye.cpp`），讲
`calibrateCamera` 的实现与初值估计、`findChessboardCorners` 的实现、鱼眼标定模块。原理与流程见
[Calibration
标定](0787_Media_Image_Camera_Calibration.md)、[镜头畸变与去畸变](1644_Media_Image_Camera_Distortion.md)，精度评估见
[标定精度评估](1646_Media_Image_Camera_Calibration_Accuracy.md)，路线见 [OpenCV
RoadMap](1758_OpenCV_RoadMap.md)。

## calibrateCamera 的实现与初值估计

**流程**（`calibrateCameraRO` → 内部 `calibrateCameraInternal` 一族）：

1.  输入：若干幅图的 3D 物点（板上点，$Z=0$）与对应的 2D 像点、图像尺寸；
2.  **初始化内参**：如果用户没给内参（没有 `CALIB_USE_INTRINSIC_GUESS`），用
    `initIntrinsicParams2D`（对外是 `initCameraMatrix2D`）：对每幅图用平面单应得到约束，再用
    **Zhang 方法**（张正友法）解线性方程求焦距与主点。主点默认设在图像中心，`CALIB_FIX_ASPECT_RATIO`
    时按给定宽高比锁定 `fx/fy`；源码对用户给的宽高比做范围检查（不合理会直接报错）。这一步只需要**平面标定板**；
3.  **初始化外参**：对每幅图在当前内参下用 `solvePnP`（`SOLVEPNP_ITERATIVE`，源码里
    `calibration.cpp` 对应处）得到旋转与平移的初值，见 [solvePnP 各算法 EPnP IPPE 与
    迭代](1815_OpenCV_Calib_PnP.md)；
4.  **非线性优化**：把所有参数（内参 4 个、畸变系数若干、每幅图 6
    个外参）放进一个参数向量，最小化所有点的**重投影误差平方和**，用
    Levenberg-Marquardt，迭代到收敛或达到 `criteria`（默认 30 次、`DBL_EPSILON`）；
5.  输出：重投影均方根误差
    RMS（返回值）、`cameraMatrix`、`distCoeffs`、`rvecs`、`tvecs`，以及可选的内参与外参标准差、每点误差。

**目标函数**：

$$ \\min\_{K, d, {R\_i, t\_i}} \\sum\_{i=1}^{n} \\sum\_{j} \\left\\lVert
m\_{ij} - \\pi\\left(K, d, R\_i M\_j + t\_i\\right) \\right\\rVert^2 $$

其中：$m\_{ij}$ 为第 $i$ 幅图第 $j$ 个角点的观测像素，$M\_j$ 为板上第 $j$ 点的 3D 坐标，$R\_i,
t\_i$ 为第 $i$ 幅图的外参，$K$ 为内参矩阵，$d$ 为畸变系数，$\\pi(\\cdot)$ 为含畸变的投影函数。

**畸变模型与标志位**：参数总数由 `flags` 决定。默认只估计 `k1, k2, p1, p2,
k3`；`CALIB_RATIONAL_MODEL` 增加 `k4`、`k5`、`k6`；`CALIB_THIN_PRISM_MODEL`
增加薄棱镜项；`CALIB_TILTED_MODEL` 增加倾斜传感器模型。没被选用的参数通过「固定位」（源码里 `mask_vec` 与
`CALIB_FIX_K4`
等）排除在优化之外。常用标志：`CALIB_FIX_PRINCIPAL_POINT`、`CALIB_FIX_FOCAL_LENGTH`、`CALIB_ZERO_TANGENT_DIST`、`CALIB_FIX_ASPECT_RATIO`、`CALIB_USE_INTRINSIC_GUESS`；`CALIB_USE_LU`
与 `CALIB_USE_QR` 选线性代数的求解方式，见 [数值算法：矩阵运算、DFT 与 kmeans PCA
RNG](1802_OpenCV_Core_Numeric.md)。

**实现要点**：

  - 优化器是
    `SchurLMSolver`（`calibration.cpp`），利用「**内参与畸变（全局）**加**每幅图外参（局部）**」的块结构，`J^T
    J` 是箭头形矩阵，用 Schur 补降低求解成本，见 [RANSAC 与 USAC
    框架实现](1813_OpenCV_Geometry_RANSAC.md)；
  - 雅可比与残差的累加由 `JAccumulator` 完成，它是
    `ParallelLoopBody`，按图像并行（`parallel_for_`），每幅图的雅可比块独立计算再规约，见
    [为串行算子加并行](1768_OpenCV_ParallelFor_Practice.md)；
  - 整个引擎注释里写明是「**Bouguet 的 Matlab 标定工具箱 v3
    的直接移植**」（`calibrateCameraInternalBouguet`），所以数值行为与那个工具箱接近；
  - 新旧两套代码并存：`calibration.cpp` 里还有旧的 C 风格实现，新的 `calibrateCameraRO`（RO 指
    releasing object：允许释放标定板上的一个点以修正板的制造误差）是现行入口。

**使用建议**：

1.  图像张数 10 到 20 张以上，覆盖不同位置、距离、倾角，角点覆盖整个视野（尤其边缘）；
2.  先看 RMS：一般 0.3 到 0.5 像素以内算好；并检查每幅图的误差，剔除异常图再标；
3.  不要同时放开太多畸变参数，过拟合时畸变在视野外发散；
4.  用 `CALIB_USE_INTRINSIC_GUESS` 提供合理初值（如已知焦距）能显著提升稳定性。

## findChessboardCorners 的实现

**传统检测器**（`calibinit.cpp` 的 `ChessBoardDetector`）基于**四边形（quad）**：

1.  **二值化**：`adaptiveThreshold`（均值、`THRESH_BINARY`，块大小随试探变化，`CALIB_CB_ADAPTIVE_THRESH`）；可选先
    `CALIB_CB_NORMALIZE_IMAGE`（直方图均衡）；`CALIB_CB_FAST_CHECK`
    先做快速检查，没有棋盘格特征就直接返回；
2.  **膨胀**：`dilate` 若干次，把棋盘格的黑方块之间的粘连断开（`dilations`
    迭代，函数在不同膨胀次数、不同阈值下反复重试，所以名字里有「k
    次尝试」）；
3.  **找四边形**：`generateQuads` 对二值图找轮廓、做多边形近似，保留四个角、面积与形状合格的候选；
4.  **连通分组**：`findConnectedQuads`
    根据四边形角点的接近程度，把相邻方块连成组；`cleanFoundConnectedQuads`
    去除多余与错误的方块；
5.  **排序与校验**：`orderFoundConnectedQuads` 按棋盘格的行列次序排好各角点，`checkQuadGroup`
    校验角点数量是否等于 `patternSize.area()`，`checkBoardMonotony`
    检查网格是否单调（不会扭曲交叉）；
6.  成功后做亚像素精修（`findChessboardCorners` 成功后内部会做一次亚像素精修；对精度要求高时调用者可以再用
    `cornerSubPix` 精修），见 [亚像素角点](1721_CV_Subpixel.md)。

**sector-based 检测器**（`chessboard.cpp`，对外 `findChessboardCornersSB`）：基于
**径向对称响应**与扇区（sector）特征，对模糊、低对比、大畸变更稳健，标志有
`CALIB_CB_EXHAUSTIVE`（穷举搜索提高检出率）、`CALIB_CB_ACCURACY`（图像上采样提高亚像素精度）、`CALIB_CB_LARGER`（允许返回比指定棋盘更大的棋盘）、`CALIB_CB_MARKER`（带标记点的棋盘，消除
180° 歧义）。适合广角、镜头畸变明显的场景，但比传统方法慢。

**选用建议**：

| 场景             | 选择                                       |
| -------------- | ---------------------------------------- |
| 正常光照、清晰图像、速度优先 | `findChessboardCorners` + `FAST_CHECK`   |
| 模糊、低对比、畸变大     | `findChessboardCornersSB`，加 `EXHAUSTIVE` |
| 需要方向无歧义        | 带 `CALIB_CB_MARKER` 的 SB 或使用 ChArUco     |
| 圆点板            | `findCirclesGrid`（`circlesgrid.cpp`）     |

## 鱼眼 fisheye 标定模块

广角与鱼眼镜头用针孔加径向畸变（多项式）无法描述，OpenCV 在 `cv::fisheye`
命名空间提供了专门的模型（`fisheye.cpp`）。投影关系：

$$ \\theta = \\arctan(r), \\qquad \\theta\_d = \\theta \\left(1 + k\_1
\\theta^2 + k\_2 \\theta^4 + k\_3 \\theta^6 + k\_4 \\theta^8\\right) $$

其中：$r = \\sqrt{a^2 + b^2}$，$(a, b)$ 为归一化平面上的点 $(X/Z, Y/Z)$，$\\theta$
为入射光与光轴的夹角，$\\theta\_d$ 为畸变后的夹角，$k\_1$ 到 $k\_4$ 为 4 个畸变系数。畸变点为
$x\_d = (\\theta\_d / r),a$、$y\_d = (\\theta\_d / r),b$，再乘内参：$u = f\_x
(x\_d + \\alpha y\_d) + c\_x$，$v = f\_y y\_d + c\_y$，$\\alpha$ 为
skew。该模型直接对**角度**建模，可描述视场角超过 180° 的镜头（针孔投影在 90° 时发散）。

`fisheye.cpp` 提供的函数：

| 函数                                                         | 作用                                                                                                    |
| ---------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- |
| `fisheye::projectPoints`、`distortPoints`、`undistortPoints` | 投影与畸变，源码里算 `theta_d`、`cdist = theta_d / r`（`r` 接近 0 时取 1 避免除零）                                        |
| `fisheye::calibrate`                                       | 标定：初始化内参，用 `InitExtrinsics`、`CalibrateExtrinsics` 求外参，再迭代精修，带 `alpha_smooth = 0.4` 的平滑与收敛判据（`change`） |
| `fisheye::stereoCalibrate`                                 | 鱼眼双目                                                                                                  |
| `fisheye::initUndistortRectifyMap`、`undistortImage`        | 去畸变映射与图像，见 [几何变换内部：resize、warpAffine、remap 与定点插值表](1807_OpenCV_ImgProc_Warp.md)                       |
| `fisheye::estimateNewCameraMatrixForUndistortRectify`      | 选新内参，平衡保留视野与黑边                                                                                        |
| `fisheye::solvePnP`、`solvePnPRansac`                       | 鱼眼下的位姿                                                                                                |

标志：`CALIB_RECOMPUTE_EXTRINSIC`（每次迭代重新算外参）、`CALIB_CHECK_COND`（检查条件数，病态时报错）、`CALIB_FIX_SKEW`、`CALIB_FIX_K1`
到 `K4`、`CALIB_FIX_INTRINSIC`。

与普通标定的差异：

  - 优化器是 `fisheye.cpp` 自己写的迭代（不是 `SchurLMSolver`），雅可比通过解析推导（源码中
    `dtheta_ddtheta`、`dcdistdom` 等一长串链式求导）；
  - 采集要求：板要出现在视野各处，尤其边缘区域，否则 $k\_3$、$k\_4$ 难以约束；
  - 去畸变后视野大幅度变形，注意选择合适的 `balance` 参数；
  - 4 个系数的模型对极大视场角够用，但极端镜头可能需要其他模型。

## Reference

  - OpenCV
    源码：`modules/calib3d/src/calibration.cpp`、`calibration_base.cpp`、`calibinit.cpp`、`chessboard.cpp`、`circlesgrid.cpp`、`fisheye.cpp`、`modules/calib3d/include/opencv2/calib3d.hpp`
  - Zhang, *A Flexible New Technique for Camera Calibration*, TPAMI
    2000；Bouguet, *Camera Calibration Toolbox for Matlab*；Kannala &
    Brandt, *A generic camera model and calibration method for
    conventional, wide-angle, and fish-eye lenses*, TPAMI 2006
