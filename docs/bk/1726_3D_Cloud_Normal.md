-----

| Title     | 3D Cloud Normal                                        |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-07T14:37:18Z`                                 |
| Updated @ | `2026-12-07T14:37:18Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1726) |

-----

# 点云法向量估计

法向量是点云最基础的局部几何属性，用于 ICP（点到面）、曲面重建、特征描述（如
[FPFH](0299_3D_Cloud_Features_FPFH.md)）、分割与光照渲染。点云总览见
[点云总览](0423_3D_Cloud.md)。

## PCA 估计

对点 $\\mathbf p$ 取其 $k$ 近邻（或半径内的邻域），拟合一个局部平面，平面法向即法向量。

1.  邻域质心：$\\bar{\\mathbf p}=\\frac1k\\sum\_{i=1}^{k}\\mathbf p\_i$。
2.  协方差矩阵：

$$ C=\\frac1k\\sum\_{i=1}^{k}(\\mathbf p\_i-\\bar{\\mathbf p})(\\mathbf
p\_i-\\bar{\\mathbf p})^{\\top} $$

其中：

  - $\\mathbf p\_i$：邻域内第 $i$ 个点；$\\bar{\\mathbf p}$：质心；$C$：$3\\times3$
    对称半正定矩阵

<!-- end list -->

3.  对 $C$ 做特征分解，特征值 $\\lambda\_0\\le\\lambda\_1\\le\\lambda\_2$。最小特征值
    $\\lambda\_0$ 对应的特征向量 $\\mathbf v\_0$ 就是法向量：点在该方向上的散布最小，即平面的法线方向。

直观：邻域点沿平面内两个方向散开（大特征值），沿法线方向几乎不散开（最小特征值）。

曲率估计：

$$ \\sigma=\\frac{\\lambda\_0}{\\lambda\_0+\\lambda\_1+\\lambda\_2} $$

其中 $\\sigma$ 越大，表示邻域越不平（在边缘、角点处较大）。同样，三个特征值之比还可以用来判断线性、平面性、散乱程度（用于分类）。

## 邻域选择

| 方式   | 说明            | 注意                                    |
| ---- | ------------- | ------------------------------------- |
| k 近邻 | 固定点数（如 20–50） | 点密度不均时尺度不一致                           |
| 半径邻域 | 固定半径          | 稀疏处点数不足；需据点云尺度设置                      |
| 混合   | 半径内最多取 k 个    | Open3D 的 `KDTreeSearchParamHybrid` 常用 |

表中三种选择方式。邻域过小对噪声敏感，过大在边缘、拐角处会抹平几何细节（法向被“平均”）；应与点云噪声、采样密度匹配，一般取半径约为点间距的
3–10 倍。降采样可使密度均匀，见 [降采样](0285_3D_Cloud_Sampling.md)；离群点会影响估计，先做
[离群点移除](0287_3D_Cloud_SOR.md)。

## 朝向歧义与一致性

PCA 只给出法线所在的直线，$\\mathbf n$ 与 $-\\mathbf n$
都是特征向量，方向有二义性。点云里相邻点的法向可能一正一反，影响点到面
ICP、泊松重建（要求法向一致指向外侧）、背面剔除等。

常用定向方法：

| 方法             | 做法                                                                | 适用                               |
| -------------- | ----------------------------------------------------------------- | -------------------------------- |
| 已知视点朝向         | 使法向与（点到传感器位置）向量夹角为锐角：$\\mathbf n\\cdot(\\mathbf v-\\mathbf p)\>0$ | 单视角扫描（深度相机、LiDAR）                |
| 已知全局方向         | 与给定方向（如 +Z）同侧                                                     | 地形、桌面场景                          |
| 最小生成树传播（Hoppe） | 以相邻点建图，边权 $1-                                                     | \\mathbf n\_i\\cdot\\mathbf n\_j |
| 基于符号距离 / 深度学习  | 如 PCPNet、神经定向                                                     | 噪声大、复杂几何                         |

表中从简单到复杂。多视角融合的点云已经丢失传感器位置，需要使用最小生成树等传播方法。

## 代码

``` python
import open3d as o3d
pcd = o3d.io.read_point_cloud("scan.ply")
pcd.estimate_normals(o3d.geometry.KDTreeSearchParamHybrid(radius=0.05, max_nn=30))
pcd.orient_normals_towards_camera_location(camera_location=np.array([0, 0, 0]))
# 或：pcd.orient_normals_consistent_tangent_plane(k=15)   # 传播式一致化
```

## 质量评估

  - 对已知形状（球、平面）计算估计法向与解析法向的夹角误差；
  - 可视化：把法向量画成箭头，检查方向是否翻转、边缘处是否过度平滑；
  - 对噪声的鲁棒方法：加权 PCA（距离加权）、鲁棒 PCA、基于学习（PCPNet、Nesti-Net）。

PCL 中对应类为 `NormalEstimation` / `NormalEstimationOMP`，见
[PCL](0077_3D_Tools_PCL.md)。

## Reference

  - [Hoppe et al., Surface Reconstruction from Unorganized
    Points](https://hhoppe.com/recon.pdf)
  - [Open3D - Vertex normal
    estimation](http://www.open3d.org/docs/release/tutorial/geometry/pointcloud.html#Vertex-normal-estimation)
  - [Guerrero et al., PCPNet](https://arxiv.org/abs/1710.04954)
