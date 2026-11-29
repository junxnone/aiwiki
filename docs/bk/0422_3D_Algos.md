-----

| Title     | 3D Algos                                              |
| --------- | ----------------------------------------------------- |
| Created @ | `2023-06-17T15:33:41Z`                                |
| Updated @ | `2026-11-29T12:25:40Z`                                |
| Labels    | \`\`                                                  |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/422) |

-----

# 3D 算法

  - 配准
  - 重建
  - ...

## 配准（Registration）

把不同视角或时刻得到的点云对齐到同一坐标系，求刚体变换 $T=(R,t)$：

$$ \\hat{T}=\\arg\\min\_{R,t}\\sum\_{i}\\big\\lVert
R,p\_i+t-q\_i\\big\\rVert^2 $$

其中：

  - $p\_i$：源点云中的点；$q\_i$：目标点云中与之对应的点
  - $R$：旋转矩阵；$t$：平移向量；$\\hat{T}$：使对应点之间的距离平方和最小的变换

| 类别  | 方法                                   | 文章                                                                                                                                                                                                                                       |
| --- | ------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 精配准 | ICP 及变体（GICP、PLICP、NICP、MBICP）       | [ICP](0086_3D_Algos_Registration_ICP.md)、[GICP](0296_3D_Algos_Registration_ICP_GICP.md)、[PLICP](0593_3D_Algos_Registration_ICP_PLICP.md)、[NICP](0594_3D_Algos_Registration_ICP_NICP.md)、[MBICP](0592_3D_Algos_Registration_ICP_MBICP.md) |
| 精配准 | NDT                                  | [NDT](0295_3D_Algos_Registration_NDT.md)                                                                                                                                                                                                 |
| 粗配准 | PPF、4PCS、Super4PCS、FGR、SAC-IA、RANSAC | [PPF](0085_3D_Algos_Registration_PPF.md)、[4PCS](0589_3D_Algos_Registration_4PCS.md)、[FGR](0591_3D_Algos_Registration_FGR.md)、[SACIA](0300_3D_Algos_Registration_SACIA.md)、[RANSAC](0595_3D_Algos_Registration_RANSAC.md)                 |
| 评价  | 配准指标                                 | [Registration Metrics](0236_3D_Algos_Registration_Metrics.md)                                                                                                                                                                            |

表中：

  - **粗配准**：无初值时给出大致对齐，对初始位置不敏感；**精配准**：在较好初值上迭代收敛到高精度
  - 对比结论：通常先粗配准、再精配准；总览见 [Registration](0235_3D_Algos_Registration.md)

## 重建（Reconstruction）

  - 总览：[3D 重建](0305_3D_Algos_Reconstruction.md)
  - 实时稠密重建：[KinectFusion](0306_3D_Algos_Reconstruction_KinectFusion.md)
  - 表面网格化：[GreedyProjectionTriangulation](0399_3D_Algos_triangulation.md)
