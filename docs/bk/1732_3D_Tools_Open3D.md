-----

| Title     | 3D Tools Open3D                                        |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-07T14:39:27Z`                                 |
| Updated @ | `2026-12-07T14:39:27Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1732) |

-----

# Open3D：基础操作、配准与重建

Open3D 是开源的三维数据处理库（C++ / Python），提供点云、网格、RGB-D 图像的读写、处理、可视化、配准与重建。与 PCL
相比，Python 接口更简洁、安装更简单。PCL 见 [PCL](0077_3D_Tools_PCL.md)。

## 安装与基本操作

``` bash
pip install open3d
```

``` python
import open3d as o3d, numpy as np
pcd = o3d.io.read_point_cloud("scan.ply")             # 支持 ply/pcd/xyz/pts
print(pcd, np.asarray(pcd.points).shape)
o3d.visualization.draw_geometries([pcd])               # 交互可视化
o3d.io.write_point_cloud("out.pcd", pcd)
```

与 NumPy 互转：

``` python
pts = np.asarray(pcd.points)                           # (N,3) 视图
pcd2 = o3d.geometry.PointCloud(o3d.utility.Vector3dVector(pts))
```

## 常用预处理

| 操作    | API                                                           | 说明                                 |
| ----- | ------------------------------------------------------------- | ---------------------------------- |
| 体素降采样 | `pcd.voxel_down_sample(voxel_size)`                           | 见 [降采样](0285_3D_Cloud_Sampling.md) |
| 离群点移除 | `remove_statistical_outlier(nb_neighbors, std_ratio)`         | 见 [离群点移除](0287_3D_Cloud_SOR.md)    |
| 半径离群点 | `remove_radius_outlier(nb_points, radius)`                    | 邻居数少于阈值则移除                         |
| 法向量估计 | `estimate_normals(KDTreeSearchParamHybrid(...))`              | 见 [法向量](3D_Cloud_Normal)           |
| 裁剪    | `pcd.crop(bounding_box)`                                      | 轴对齐/定向包围盒                          |
| 平面分割  | `segment_plane(distance_threshold, ransac_n, num_iterations)` | RANSAC 拟合最大平面，如桌面/地面               |
| 聚类    | `cluster_dbscan(eps, min_points)`                             | DBSCAN，分割物体                        |
| 变换    | `pcd.transform(T)`                                            | $4\\times4$ 齐次矩阵                   |

表中列出常用预处理，顺序一般是：降采样 → 去离群 → 估计法向量。

``` python
plane, inliers = pcd.segment_plane(0.01, 3, 1000)       # plane = [a,b,c,d]
objects = pcd.select_by_index(inliers, invert=True)     # 去掉平面，剩下物体
labels = np.array(objects.cluster_dbscan(eps=0.02, min_points=20))
```

## 配准

两种配准流程（见 [配准总览](0235_3D_Algos_Registration.md)）：

1.  **全局配准**（粗配准）：提取 [FPFH](0299_3D_Cloud_Features_FPFH.md) 特征，用
    [RANSAC](0595_3D_Algos_Registration_RANSAC.md) 或快速全局配准（FGR）得到初始变换；
2.  **局部精配准**：以初始变换为起点，用
    [ICP](0086_3D_Algos_Registration_ICP.md)（点到点或点到面）细化。

<!-- end list -->

``` python
def preprocess(pcd, voxel):
    d = pcd.voxel_down_sample(voxel)
    d.estimate_normals(o3d.geometry.KDTreeSearchParamHybrid(radius=voxel*2, max_nn=30))
    f = o3d.pipelines.registration.compute_fpfh_feature(
        d, o3d.geometry.KDTreeSearchParamHybrid(radius=voxel*5, max_nn=100))
    return d, f

src_d, src_f = preprocess(src, 0.05); tgt_d, tgt_f = preprocess(tgt, 0.05)
ransac = o3d.pipelines.registration.registration_ransac_based_on_feature_matching(
    src_d, tgt_d, src_f, tgt_f, True, 0.075,
    o3d.pipelines.registration.TransformationEstimationPointToPoint(False), 3,
    [o3d.pipelines.registration.CorrespondenceCheckerBasedOnEdgeLength(0.9),
     o3d.pipelines.registration.CorrespondenceCheckerBasedOnDistance(0.075)],
    o3d.pipelines.registration.RANSACConvergenceCriteria(100000, 0.999))
icp = o3d.pipelines.registration.registration_icp(
    src, tgt, 0.02, ransac.transformation,
    o3d.pipelines.registration.TransformationEstimationPointToPlane())
print(icp.transformation, icp.fitness, icp.inlier_rmse)
```

评估指标：`fitness`（重叠内点比例）、`inlier_rmse`（内点均方根误差）。点到面 ICP
要求目标点云有法向量，收敛通常比点到点更快更好。

## RGB-D 重建

Open3D 提供完整的室内重建流水线：

``` mermaid
flowchart LR
    A[RGB-D 序列] --> B["相邻帧里程计 (RGB-D odometry)"]
    B --> C["位姿图: 帧间 + 回环边"]
    C --> D["位姿图优化"]
    D --> E["TSDF 体积融合"]
    E --> F["提取网格 (Marching Cubes)"]
```

图中：先估计相邻帧的相对位姿，建立位姿图并优化消除累积误差，然后把深度融合到 TSDF 体积，最后提取三角网格。

``` python
volume = o3d.pipelines.integration.ScalableTSDFVolume(
    voxel_length=4.0/512, sdf_trunc=0.04,
    color_type=o3d.pipelines.integration.TSDFVolumeColorType.RGB8)
for i, (color, depth, pose) in enumerate(frames):
    rgbd = o3d.geometry.RGBDImage.create_from_color_and_depth(color, depth, convert_rgb_to_intensity=False)
    volume.integrate(rgbd, intrinsic, np.linalg.inv(pose))
mesh = volume.extract_triangle_mesh(); mesh.compute_vertex_normals()
```

其他：Poisson 表面重建 `create_from_point_cloud_poisson`（需要一致朝向的法向量）、Ball
Pivoting，更多见 [3D 重建](0305_3D_Algos_Reconstruction.md)。

## 使用建议

  - 配准前保证尺度一致（单位米/毫米）与大致的初始重叠；voxel 大小与点间距匹配。
  - 可视化调试：把两个点云涂上不同颜色（`paint_uniform_color`）叠加显示。
  - Open3D-ML 扩展支持 3D 语义分割与检测，见 [3D 深度学习](0233_3D_DL.md)。

## Reference

  - [Open3D Documentation](http://www.open3d.org/docs/release/)
  - [Zhou et al., Open3D: A Modern Library for 3D Data
    Processing](https://arxiv.org/abs/1801.09847)
  - [Zhou et al., Fast Global
    Registration](https://vladlen.info/papers/fast-global-registration.pdf)
