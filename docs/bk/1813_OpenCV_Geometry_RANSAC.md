-----

| Title     | OpenCV Geometry RANSAC                                 |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-08T10:47:32Z`                                 |
| Updated @ | `2026-12-09T09:25:43Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1813) |

-----

# 几何估计内部：RANSAC、USAC 与 Levenberg-Marquardt

`calib3d`
里的单应、基础矩阵、仿射、PnP、标定都有一个共同结构：**先用鲁棒的随机采样从含外点的数据里找到初始模型，再用非线性最小二乘（Levenberg-Marquardt）精修**。本文基于
4.15-dev
源码（`modules/calib3d/src/ptsetreg.cpp`、`levmarq.cpp`、`calibration.cpp`、`calibration_base.cpp`、`rho.cpp`、`usac/*.cpp`、`include/opencv2/calib3d.hpp`），讲
RANSAC 与 USAC 框架的实现、LM 在 calib3d 里的实现。原理见
[单应性估计与分解](1657_CV_Geometry_Homography.md)、[对极几何与三角化](1658_CV_Geometry_Epipolar.md)，路线见
[OpenCV RoadMap](1758_OpenCV_RoadMap.md)。5.x 里这部分被拆到 `calib`、`geometry`
等模块，见 [版本演进与仓库分工](1789_OpenCV_Overview_Versions.md)。

## RANSAC 与 USAC 框架实现

### 经典 RANSAC：PointSetRegistrator

`ptsetreg.cpp` 把鲁棒估计抽成一个与具体模型无关的框架：

``` cpp
class PointSetRegistrator::Callback {
    virtual int  runKernel(InputArray m1, InputArray m2, OutputArray model) const = 0;   // 用最小子集求模型
    virtual void computeError(InputArray m1, InputArray m2, InputArray model, OutputArray err) const = 0; // 每个点的误差
    virtual bool checkSubset(InputArray ms1, InputArray ms2, int count) const;           // 子集是否退化
};
```

具体模型实现这三个函数：`HomographyEstimatorCallback`（4
点）、`Affine2DEstimatorCallback`、`Affine3DEstimatorCallback`、`FMEstimatorCallback`（基础矩阵
7 点或 8 点）等，各自负责最小样本数 `modelPoints`、求解与误差度量（如单应的重投影误差、基础矩阵的 Sampson
距离）。`RANSACPointSetRegistrator`（框架）的流程：

1.  `getSubset`：随机抽取 `modelPoints` 个点（最多重试 1000
    次，避免抽到重复或退化的子集，`checkSubset` 判断，例如 4
    点中有 3 点共线则舍弃）；
2.  `runKernel`：用这个最小子集求出候选模型（可能有多个解，如 7 点基础矩阵最多 3 个解）；
3.  `computeError`：算所有点的误差，把误差小于阈值的点计为内点；
4.  更新最优模型（内点最多者）；
5.  **自适应迭代次数**（`RANSACUpdateNumIters`）：根据当前最好的内点比例动态缩小迭代上限。

迭代次数的推导：设置信度 $p$，当前外点比例估计 $\\varepsilon$，最小样本数 $s$，则要以概率 $p$
至少抽到一个全是内点的样本需要：

$$ N = \\frac{\\log(1 - p)}{\\log\\left(1 - (1 -
\\varepsilon)^{s}\\right)} $$

其中：$N$ 为需要的迭代次数，$p$ 为置信度（OpenCV 默认 0.995 左右，取决于函数），$\\varepsilon$
为外点比例，$s$ 为一个样本的点数。`RANSACUpdateNumIters` 对
$p$、$\\varepsilon$ 做 `[0, 1]` 钳位，处理分母为 0 的数值情形，最后与 `maxIters`
取较小值（`maxIters` 默认 2000）。

要点：

  - 样本数 $s$ 越大，所需迭代次数增长越快：$\\varepsilon = 0.5$ 时，$s=4$（单应）约 70
    次，$s=8$（八点法）约 1177 次（对应 $p=0.99$）；
  - 精修：RANSAC 选出最优内点集之后，对**所有内点**再用 `runKernel` 求一次（最小二乘意义），再对该模型调用 LM
    精修（单应的 `findHomography` 末尾有 `refine`）；
  - **LMeDS**（`LMeDSPointSetRegistrator`）：用误差的中位数代替内点计数，不需要设阈值，但要求外点比例低于
    50%；
  - **RHO**（`rho.cpp`）：PROSAC 变种，利用匹配质量排序的先验，更少迭代，由 `findHomography(...,
    RHO)` 调用。

对应的对外 API 与方法标志：

| 函数                                           | 鲁棒方法                                                                |
| -------------------------------------------- | ------------------------------------------------------------------- |
| `findHomography`                             | `RANSAC`、`LMEDS`、`RHO`、`USAC_*`                                     |
| `findFundamentalMat`                         | `FM_7POINT`、`FM_8POINT`、`FM_RANSAC`、`FM_LMEDS`、`USAC_*`             |
| `estimateAffine2D`、`estimateAffinePartial2D` | `RANSAC`、`LMEDS`                                                    |
| `solvePnPRansac`                             | 内部自带的采样循环，见 [solvePnP 各算法 EPnP IPPE 与 迭代](1815_OpenCV_Calib_PnP.md) |

### USAC：统一的现代框架

`usac/` 目录实现了 USAC（Universal RANSAC）的模块化设计，方法编号为
`USAC_DEFAULT`（32）、`USAC_PARALLEL`（33）、`USAC_FM_8PTS`（34）、`USAC_FAST`（35）、`USAC_ACCURATE`（36）、`USAC_PROSAC`（37）、`USAC_MAGSAC`（38）。它把
RANSAC 拆成可替换的组件，每个组件对应 `usac/` 下的一个文件：

| 组件    | 文件                                                                                                        | 选项（`calib3d.hpp` 中的枚举）                                                                                   |
| ----- | --------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| 采样    | `sampler.cpp`                                                                                             | `SAMPLING_UNIFORM`、`SAMPLING_PROGRESSIVE_NAPSAC`、`SAMPLING_NAPSAC`、`SAMPLING_PROSAC`                     |
| 打分    | `quality.cpp`                                                                                             | `SCORE_METHOD_RANSAC`（内点数）、`SCORE_METHOD_MSAC`（截断误差和）、`SCORE_METHOD_MAGSAC`（对阈值不敏感）、`SCORE_METHOD_LMEDS` |
| 局部优化  | `local_optimization.cpp`                                                                                  | `LOCAL_OPTIM_NULL`、`INNER_LO`、`INNER_AND_ITER_LO`、`GC`（图割）、`SIGMA`                                       |
| 退化检测  | `degeneracy.cpp`                                                                                          | 如基础矩阵的平面退化检测                                                                                             |
| 终止条件  | `termination.cpp`                                                                                         | 基于内点比例与置信度的提前终止判据                                                                                        |
| 最小解算器 | `homography_solver.cpp`、`fundamental_solver.cpp`、`essential_solver.cpp`、`pnp_solver.cpp`、`dls_solver.cpp` | 各模型的最小样本解                                                                                                |
| 近邻搜索  | `utils.cpp` 中的邻域图                                                                                         | `NEIGH_FLANN_KNN`、`NEIGH_GRID`、`NEIGH_FLANN_RADIUS`                                                      |
| 总调度   | `ransac_solvers.cpp`、`estimator.cpp`                                                                      | 把以上组件按 `UsacParams` 装配                                                                                   |

对外用法：

``` cpp
cv::UsacParams params;
params.sampler = cv::SAMPLING_PROSAC;
params.loMethod = cv::LOCAL_OPTIM_INNER_LO;
params.score = cv::SCORE_METHOD_MAGSAC;
cv::Mat H = cv::findHomography(src, dst, inliers, params);
// 或者直接 cv::findHomography(src, dst, cv::USAC_MAGSAC, 3.0, inliers);
```

经验：`USAC_MAGSAC` 对阈值不敏感、精度高；`USAC_FAST` 追求速度；`USAC_PROSAC`
需要输入点按匹配质量排序；`USAC_PARALLEL` 用多线程并行评估，见
[并行后端与线程数配置](1767_OpenCV_ParallelFor_Config.md)。想要新增一种模型，实现对应的
`Solver` 与 `Error`、`Estimator` 类，然后在 `ransac_solvers.cpp`
里装配；评估时对比内点数、重投影误差、运行时间三项，见
[标定精度评估](1646_Media_Image_Camera_Calibration_Accuracy.md)。

## 非线性优化：Levenberg-Marquardt 在 calib3d 中的实现

LM 解 $\\min\_x \\lVert r(x) \\rVert^2$，每步求解阻尼后的正规方程：

$$ (J^T J + \\lambda D), \\delta = J^T r, \\qquad x \\leftarrow x -
\\delta $$

其中：$r(x)$ 是残差向量，$J$ 是残差对参数的雅可比矩阵，$\\delta$ 是参数增量，$\\lambda$ 是阻尼系数，$D$ 为
$J^T J$ 的对角线（Marquardt 的尺度化）。$\\lambda$ 大时接近梯度下降（稳），$\\lambda$
小时接近高斯-牛顿（快）。

**`LMSolver`**（`levmarq.cpp`，对外接口 `cv::LMSolver::create(callback,
maxIters, eps)`）：

  - 用户实现 `LMSolver::Callback::compute(param, err,
    J)`，在给定参数下返回残差向量与雅可比（`J` 传
    `noArray()` 时只算残差）；
  - 每次迭代：构造 `A = J^T J`（`mulTransposed`）与 `v = J^T r`（`gemm`），在 `A`
    对角线上加 $\\lambda D$，用 `solve(...,
    DECOMP_EIG)`（特征分解，对病态矩阵稳健）求步长，再算新残差；
  - **阻尼更新**依据**增益比**：

$$ \\rho = \\frac{S - S\_d}{\\Delta S\_{pred}} $$

其中：$S$ 为当前残差平方和，$S\_d$ 为试探步后的残差平方和，$\\Delta S\_{pred}$ 为线性模型预测的下降量。源码里阈值
$\\rho \> 0.75$ 时 $\\lambda$ 减半（太小就置零，变成纯高斯-牛顿），$\\rho \< 0.25$ 时增大
$\\lambda$（按 $\\nu \\in \[2, 10\]$ 放大，$\\lambda = 0$ 时先用 $A$
的逆的对角元重新估计初值）；只有残差真的下降（$S\_d \< S$）才接受这一步并重算雅可比；

  - 终止：达到最大迭代次数，或步长与残差下降量小于 `eps`（默认 `FLT_EPSILON`）。

**在 calib3d 里的使用**：

| 位置                                          | 用途                                                                                                                                                                                                  |
| ------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `calibration_base.cpp` 的 `RefineLMCallback` | `solvePnPRefineLM`、`findHomography` 精修、标定中的单图位姿精修；源码注释写明「C++ 的 LMSolver 在测试里不如旧的 LevMarq 好，可能是因为旧版有 `_completeSymmFlag`」，所以并非所有路径都已切换                                                               |
| `calibration.cpp` 的 `SchurLMSolver`         | `calibrateCamera` 的全局优化：参数分为「相机内参与畸变」与「每张图的外参」两组，`J^T J` 有**块箭头结构**，用 **Schur 补**先消去外参块，只解很小的内参系统，把计算量从 $O((6n+k)^3)$ 降到近似线性随图像数 $n$ 增长，见 [标定精度评估](1646_Media_Image_Camera_Calibration_Accuracy.md) |
| `fisheye.cpp`                               | 鱼眼标定的 LM 迭代                                                                                                                                                                                         |
| `solvepnp.cpp`                              | `solvePnPRefineLM`、`solvePnPRefineVVS`（视觉伺服法）                                                                                                                                                       |

**写新的优化时的建议**：

1.  优先给出**解析雅可比**，数值差分既慢又不稳；
2.  参数做**归一化**（如把像素坐标平移缩放到零均值单位尺度，参考 Hartley 归一化），改善 `J^T J` 的条件数；
3.  选好初值：LM 是局部方法，初值靠线性解（DLT、`initCameraMatrix2D`）或鲁棒估计提供；
4.  结构性稀疏（相机与点、内参与外参）要利用 Schur 补，不要盲目稠密求解；
5.  每次迭代的主要开销是雅可比计算与稠密求解，先分析再优化，见
    [性能分析方法](1805_OpenCV_Profile_Method.md)。

## Reference

  - OpenCV
    源码：`modules/calib3d/src/ptsetreg.cpp`、`levmarq.cpp`、`calibration.cpp`、`calibration_base.cpp`、`rho.cpp`、`usac/`、`modules/calib3d/include/opencv2/calib3d.hpp`
  - Fischler & Bolles, *Random Sample Consensus*, 1981；Raguram et al.,
    *USAC: A Universal Framework for Random Sample Consensus*, TPAMI
    2013；Barath et al., *MAGSAC++*, CVPR 2020；Moré, *The
    Levenberg-Marquardt Algorithm: Implementation and Theory*
