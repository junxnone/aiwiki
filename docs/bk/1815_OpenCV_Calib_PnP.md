-----

| Title     | OpenCV Calib PnP                                       |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-08T10:47:47Z`                                 |
| Updated @ | `2026-12-09T09:25:56Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1815) |

-----

# 位姿估计内部：solvePnP 各算法与 RANSAC 重投影

PnP（Perspective-n-Point）问题：已知若干 3D 点与它们在图像里的 2D 投影，以及相机内参，求相机相对物体的位姿（旋转
$R$ 与平移 $t$）。OpenCV 的 `solvePnP` 在一个入口后面集成了多种算法，`solvePnPRansac`
再叠加鲁棒估计。本文基于 4.15-dev
源码（`modules/calib3d/src/solvepnp.cpp`、`p3p.cpp`、`ap3p.cpp`、`epnp.cpp`、`ippe.cpp`、`sqpnp.cpp`、`usac/`、`include/opencv2/calib3d.hpp`），讲各算法的特点与选择、RANSAC
与重投影误差。相关背景见 [手眼标定](1645_Media_Image_Camera_HandEye.md)、[视觉测量
像素当量与不确定度](1722_CV_Measurement.md)，路线见 [OpenCV
RoadMap](1758_OpenCV_RoadMap.md)。

## solvePnP 各算法 EPnP IPPE 与 迭代

**统一目标**：最小化重投影误差

$$ \\min\_{R, t} \\sum\_{i} \\left\\lVert m\_i - \\pi\\left(K, d, R M\_i
+ t\\right) \\right\\rVert^2 $$

其中：$M\_i$ 为 3D 物点，$m\_i$ 为其观测像点，$K$ 为内参，$d$ 为畸变系数，$\\pi$
为投影函数。算法差别在于**怎么求初值或全局解**。`flags`
取值（`calib3d.hpp` 的 `SolvePnPMethod`）：

| 标志                                   | 算法                                                                      | 点数与适用                    | 要点                                                                         |
| ------------------------------------ | ----------------------------------------------------------------------- | ------------------------ | -------------------------------------------------------------------------- |
| `SOLVEPNP_ITERATIVE`（0）              | 先用 DLT（一般点）或单应分解（共面点）求初值，再用 **LM** 最小化重投影误差                             | 至少 6 点（非共面）或 4 点（共面）     | 默认；精度高，对初值与外点敏感；`useExtrinsicGuess` 可传入初值                                  |
| `SOLVEPNP_EPNP`（1）                   | **EPnP**：把 $n$ 个 3D 点表示成 4 个控制点的加权和，转为求控制点在相机系下的坐标，线性方程加少量 Gauss-Newton | $n \\ge 4$               | $O(n)$，快，对点数多的情况好用                                                         |
| `SOLVEPNP_P3P`（2）                    | **P3P**（4.15-dev 文档注明基于 *Revisiting the P3P Problem*，Ding 等 2023）       | 恰好 3 点加 1 个用于消歧的点（共 4 点） | 最小解，用在 RANSAC 的采样里；最多 4 个解                                                 |
| `SOLVEPNP_AP3P`（5）                   | **AP3P**：Ke 与 Roumeliotis 的代数解                                          | 同 P3P                    | 数值上较稳定，`ap3p.cpp`                                                          |
| `SOLVEPNP_IPPE`（6）                   | **IPPE**：基于平面的位姿估计，由单应分解得到两个解                                           | 4 点以上、**共面**             | 对平面标记（二维码、ArUco）最佳；会返回两个候选解，用 `solvePnPGeneric` 取全部                        |
| `SOLVEPNP_IPPE_SQUARE`（7）            | IPPE 的正方形特化                                                             | 4 个角点，已知正方形边长            | 要求物点顺序：$(-s/2, s/2, 0)$、$(s/2, s/2, 0)$、$(s/2, -s/2, 0)$、$(-s/2, -s/2, 0)$ |
| `SOLVEPNP_SQPNP`（8）                  | **SQPnP**：序列二次规划，全局最优                                                   | $n \\ge 3$               | 一致快速，对噪声稳健，适合没有初值的一般情形                                                     |
| `SOLVEPNP_DLS`（3）、`SOLVEPNP_UPNP`（4） | 本快照的头文件注明「**实现已损坏，使用该标志会回退为 EPnP**」                                     | —                        | 不要依赖                                                                       |

**选择建议**：

1.  共面且点少（标记、棋盘）：`IPPE` 或 `IPPE_SQUARE`，再用 `SOLVEPNP_ITERATIVE` 精修；
2.  一般点集、点数中等以上、没有初值：`SQPNP` 或 `EPNP`，再 LM 精修；
3.  已有较好的初值（视频连续帧）：`ITERATIVE` 并设 `useExtrinsicGuess=true`，速度最快；
4.  RANSAC 内核：P3P 或 AP3P（最小样本）；
5.  需要不确定性或多解：用 `solvePnPGeneric`（返回所有解及每个解的重投影误差）。

**精修函数**：`solvePnPRefineLM`（LM，`SOLVEPNP_REFINE_LM`）与
`solvePnPRefineVVS`（虚拟视觉伺服，`SOLVEPNP_REFINE_VVS`）在一个已有位姿上继续最小化重投影误差，LM
的实现见 [RANSAC 与 USAC 框架实现](1813_OpenCV_Geometry_RANSAC.md)
的「Levenberg-Marquardt 在 calib3d 中的实现」一节。

**精度要点**：

  - 点的空间分布越分散，位姿越稳；点集集中在小区域时平移与旋转耦合，误差大；
  - 内参与畸变系数的误差会直接传到位姿，见
    [标定精度评估](1646_Media_Image_Camera_Calibration_Accuracy.md)；
  - 共面点的位姿存在**两解歧义**，`IPPE` 会把两个解都返回，用重投影误差或额外约束选择；
  - 数值稳定：把物点坐标平移到质心附近并缩放，会改善条件数（多数实现内部会做）。

## PnP 的 RANSAC 与 重投影误差

`solvePnPRansac`（`solvepnp.cpp`）在含外点的 2D-3D
对应里估计位姿。参数：`iterationsCount`（默认
100）、`reprojectionError`（内点阈值，像素，默认 8.0）、`confidence`（默认
0.99）、`flags`、`inliers` 输出。

**流程**（经典路径，基于 `PnPRansacCallback`，继承自 `PointSetRegistrator::Callback`，见
[RANSAC 与 USAC 框架实现](1813_OpenCV_Geometry_RANSAC.md)）：

1.  **选内核算法**：源码里默认内核是 `SOLVEPNP_EPNP`（`ransac_kernel_method`）；若 `flags`
    是 `P3P` 或 `AP3P`，最小样本数为 4，内核用对应算法；否则最小样本数为 5（`SOLVEPNP_EPNP`
    的样本）；点数刚好等于最小样本数时直接 `solvePnP`，不做 RANSAC；
2.  **采样与求解**：每次随机取一个最小子集，用内核算法算出候选位姿；
3.  **计算误差**：`computeError` 把全部 3D 点用候选位姿投影，与观测点的距离平方作为误差；误差小于
    `reprojectionError` 的计为内点；
4.  **自适应迭代次数**：与经典 RANSAC 相同，按当前最好的内点比例更新；
5.  **最终精修**：取内点集，用 `flags` 指定的算法再解一次（`SOLVEPNP_ITERATIVE` 时把
    `ITERATIVE` 与基于单应的初始化各算一遍，保留重投影误差更低的，避免陷入局部极小）；若精修失败会记录日志并返回
    `false`；
6.  **USAC 路径**：传入 `UsacParams` 的重载（`usac::solvePnPRansac`）使用 `usac/`
    里的采样、打分、局部优化框架，对阈值与外点比例更稳健。

**重投影误差**的实际计算（`PnPRansacCallback::computeError`）：先
`projectPoints(objectPoints, rvec, tvec, K, d)`，再对每点算：

$$ e\_i = \\left\\lVert m\_i - \\hat{m}\_i \\right\\rVert\_2^2 $$

其中：$m\_i$ 为观测像点，$\\hat{m}\_i$ 为用候选位姿投影得到的像点；阈值比较时用平方后的阈值。

**调参与实践**：

| 参数                  | 影响                | 建议                                                                               |
| ------------------- | ----------------- | -------------------------------------------------------------------------------- |
| `reprojectionError` | 阈值太小，内点太少；太大，外点混入 | 取检测噪声的 2 到 3 倍，常用 2 到 8 像素；高精度场景用 1 到 3                                          |
| `iterationsCount`   | 外点多时需要更多迭代        | 外点比例 50% 时，4 点最小样本约需 70 次，见 [RANSAC 与 USAC 框架实现](1813_OpenCV_Geometry_RANSAC.md) |
| `confidence`        | 越高越稳也越慢           | 0.99 到 0.999                                                                     |
| `flags`             | 内核与最终精修算法         | 内核用 `P3P`/`AP3P`，最终用 `ITERATIVE` 或 `SQPNP`                                       |

**常见问题**：

  - 返回 `false` 或内点太少：检查内参与畸变系数是否对应当前图像；匹配是否大量错误；点数是否不足；
  - 位姿抖动：对视频使用上一帧位姿作初值并用 `ITERATIVE`，或对多帧平滑；
  - 共面标记位姿翻转：用 `IPPE` 的两个解，选与前一帧一致的；
  - 计算量：重投影误差计算是内循环，点数很大时可先对 3D 点做空间或可见性剔除。

## Reference

  - OpenCV
    源码：`modules/calib3d/src/solvepnp.cpp`、`p3p.cpp`、`ap3p.cpp`、`epnp.cpp`、`ippe.cpp`、`sqpnp.cpp`、`modules/calib3d/include/opencv2/calib3d.hpp`
  - Lepetit et al., *EPnP: An Accurate O(n) Solution to the PnP
    Problem*, IJCV 2009；Collins & Bartoli, *Infinitesimal Plane-based
    Pose Estimation*, IJCV 2014；Terzakis & Lourakis, *A Consistently
    Fast and Globally Optimal Solution to the Perspective-n-Point
    Problem*, ECCV 2020；Ke & Roumeliotis, *An Efficient Algebraic
    Solution to the Perspective-Three-Point Problem*, CVPR 2017
