-----

| Title     | 3D Algos SLAM                                          |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-07T14:39:10Z`                                 |
| Updated @ | `2026-12-07T15:00:28Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1728) |

-----

# 视觉 SLAM：视觉里程计、回环检测与 ORB-SLAM

SLAM（Simultaneous Localization and
Mapping）让相机在未知环境中一边运动，一边估计自身位姿并构建地图。视觉
SLAM 的典型框架包含前端（视觉里程计）、后端优化、回环检测与建图。

## 整体框架

``` mermaid
flowchart LR
    S[图像序列] --> F["前端: 视觉里程计 VO"]
    F --> B["后端: 局部/全局优化 (BA/位姿图)"]
    F --> L[回环检测]
    L --> B
    B --> M[地图: 稀疏/稠密/语义]
    B --> P[轨迹]
```

图中：前端逐帧估计相对运动；后端优化整体轨迹与地图；回环检测识别回到曾去过的地方，提供全局约束消除累积漂移。

## 视觉里程计（VO）

按使用信息分为：

| 类别   | 做法                    | 代表              |
| ---- | --------------------- | --------------- |
| 特征点法 | 提取并匹配特征，估计位姿，最小化重投影误差 | ORB-SLAM、PTAM   |
| 直接法  | 不提取特征，直接最小化像素光度误差     | LSD-SLAM、DSO    |
| 半直接法 | 用直接法跟踪、特征做优化          | SVO             |
| 学习式  | 网络预测位姿/深度，或可微优化       | DROID-SLAM、DPVO |

表中四类路线。特征点法的位姿估计：

  - 2D–2D：用 [对极几何](1658_CV_Geometry_Epipolar.md) 估计本质矩阵并分解得 $R,\\mathbf
    t$（初始化阶段，单目需要平移带来的视差）。
  - 3D–2D：已有地图点，用 PnP 求当前位姿。
  - 3D–3D：RGB-D / 双目，用 [ICP](0086_3D_Algos_Registration_ICP.md) 对齐。

直接法的光度误差：

$$ E=\\sum\_{\\mathbf p}\\Big\\lVert I\_2\\big(\\pi(T,\\pi^{-1}(\\mathbf
p,d\_{\\mathbf p}))\\big)-I\_1(\\mathbf p)\\Big\\rVert^2 $$

其中：

  - $\\mathbf p$：参考帧 $I\_1$ 中的像素；$d\_{\\mathbf
    p}$：其深度；$\\pi^{-1}$：反投影为三维点，$\\pi$：投影到图像
  - $T$：待估的位姿变换；$I\_2$：当前帧；假设光度不变，通过最小化像素强度差求解 $T$

直接法在弱纹理区域鲁棒，但对光照变化敏感。

## 后端优化

前端估计的位姿有噪声与漂移，后端用非线性优化整体精化：

  - **BA（光束法平差）**：联合优化位姿与地图点的重投影误差，见
    [SfM](1727_3D_Algos_SfM.md)。实时系统只对关键帧窗口做局部 BA。
  - **位姿图优化**：把关键帧位姿作为节点、相对运动作为边约束，只优化位姿，计算量小，用于回环后快速修正全局。
  - **滤波 vs 优化**：EKF-SLAM（滤波）已较少使用；基于关键帧的 BA 精度更高，是主流。

## 回环检测

  - 目的：识别“回到曾去过的位置”，加入长程约束，消除累积漂移。
  - 方法：词袋模型（DBoW2/DBoW3），为每帧计算视觉词汇直方图，检索相似历史帧（见 [视觉词袋
    BoW](1664_CV_BoW.md)）；再用几何验证（RANSAC 估计相对位姿，要求足够内点）确认回环。
  - 回环后：计算相对 Sim(3)（单目含尺度漂移）并在位姿图中加入回环约束，做全局优化。
  - 误回环会毁掉地图，因此需要严格的时序一致性与几何校验。
  - 学习式：NetVLAD、AnyLoc 等全局描述子，对光照与季节变化更鲁棒。

## ORB-SLAM

ORB-SLAM（Mur-Artal 等，2015；ORB-SLAM2/3 扩展）是特征点法的经典代表：

| 模块               | 说明                                                    |
| ---------------- | ----------------------------------------------------- |
| 特征               | 统一使用 ORB（见 [ORB](1654_CV_Feature_ORB.md)），旋转不变，速度快    |
| Tracking 线程      | 逐帧提特征、跟踪局部地图、位姿优化，判断是否插入关键帧                           |
| Local Mapping 线程 | 关键帧插入、三角化新地图点、局部 BA、剔除冗余                              |
| Loop Closing 线程  | DBoW2 检测回环，Sim(3) 计算，位姿图优化 + 全局 BA                    |
| 重定位              | 跟踪丢失时，用词袋检索关键帧并 PnP 恢复位姿                              |
| 地图               | 稀疏地图点 + 共视图（covisibility graph）+ 本质图（essential graph） |

表中概括三线程架构。版本：ORB-SLAM2 支持单目/双目/RGB-D；ORB-SLAM3 增加了 IMU
紧耦合与多地图（Atlas）、鱼眼相机。

``` bash
./Examples/Monocular/mono_tum Vocabulary/ORBvoc.txt Examples/Monocular/TUM1.yaml path/to/sequence
```

## 评估

  - ATE（绝对轨迹误差）：对齐后估计轨迹与真值的 RMSE；RPE（相对位姿误差）。工具 `evo`。
  - 数据集：TUM RGB-D、KITTI、EuRoC MAV。

## 局限与进展

特征点法在弱纹理、快速运动、动态物体、光照剧变下容易丢失；解决方案包括融合
IMU（VINS-Mono、ORB-SLAM3）、动态物体剔除（语义）、学习式特征（SuperPoint+LightGlue）、DROID-SLAM
等端到端方法，以及用 [NeRF](1729_3D_Algos_NeRF.md) / [3DGS](1730_3D_Algos_3DGS.md)
作为稠密地图表示（SplaTAM、GS-SLAM）。

## Reference

  - [Mur-Artal et al., ORB-SLAM](https://arxiv.org/abs/1502.00956)
  - [Campos et al., ORB-SLAM3](https://arxiv.org/abs/2007.11898)
  - [Engel et al., Direct Sparse
    Odometry](https://arxiv.org/abs/1607.02565)
  - [Teed & Deng, DROID-SLAM](https://arxiv.org/abs/2108.10869)
  - [高翔，视觉 SLAM 十四讲](https://github.com/gaoxiang12/slambook2)
