-----

| Title     | 3D Tools PCL                                         |
| --------- | ---------------------------------------------------- |
| Created @ | `2021-04-28T07:43:42Z`                               |
| Updated @ | `2026-11-29T12:03:29Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/77) |

-----

# Point Cloud Library

PCL 是开源的点云处理库（C++），包含滤波、特征、配准、分割、重建、可视化等模块，广泛用于机器人和三维视觉。

  - [PCL Code Analysis](https://github.com/junxnone/pcl/issues/1)
  - **Algos**
      - [PPF](0083_3D_Tools_PCL_PPF.md)
      - [ICP](0086_3D_Algos_Registration_ICP.md)
  - 依赖
      - Boost
      - Eigen
      - FLANN
      - VTK
      - CUDA
      - OpenNI
      - Qhull
      - 加速依赖: OpenMP/GPU/CUDA

![image](media/3c5eff138cff5694da88d3012439f39894673409.png)

图中：该图为原文档附带的 PCL 模块或结构示意图。

## 依赖的作用

| 依赖     | 作用                                          |
| ------ | ------------------------------------------- |
| Boost  | 基础工具库（智能指针、线程等）                             |
| Eigen  | 矩阵与线性代数，见 [Eigen](0303_Tools_Eigen.md)      |
| FLANN  | 近邻搜索，见 [FLANN](0122_ML_NNS_KDTree_FLANN.md) |
| VTK    | 可视化                                         |
| CUDA   | GPU 加速的部分模块                                 |
| OpenNI | 读取深度相机数据                                    |
| Qhull  | 凸包计算                                        |

表中：对比结论：核心功能必须有 Boost、Eigen、FLANN；可视化、深度相机和 GPU 加速是可选项。

## 主要模块与文章

| 模块                 | 说明              | 文章                                                                                                                                  |
| ------------------ | --------------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| IO                 | 点云文件读写          | [PCD](0400_3D_Tools_PCL_IO_PCD.md)、[PLY](0401_3D_Tools_PCL_IO_PLY.md)                                                               |
| Filters            | 滤波与下采样          | [Downsampling](0082_3D_Tools_PCL_Downsampling.md)                                                                                   |
| Segmentation       | 分割（如 RANSAC 拟合） | [SAC](0314_3D_Tools_PCL_SAC.md)                                                                                                     |
| Registration       | 配准              | [ICP](0086_3D_Algos_Registration_ICP.md)、[PPF](0083_3D_Tools_PCL_PPF.md)                                                            |
| Surface            | 表面重建            | [GreedyProjectionTriangulation](0399_3D_Algos_triangulation.md)                                                                     |
| Range Image / Bbox | 深度图与包围盒         | [RangeImage](0084_3D_Tools_PCL_RangeImage.md)、[AABB OBB](0315_3D_Tools_PCL_Bbox.md)                                                 |
| 安装                 | 编译与安装           | [Linux](0079_3D_Tools_PCL_Install_Linux.md)、[Windows](0078_3D_Tools_PCL_Install_Windows.md)、[Install](0337_3D_Tools_PCL_Install.md) |

表中：对比结论：按「读入 → 滤波 → 分割 / 配准 → 重建」的流程查阅对应文章。

## Reference

  - PCL Documents \[[Doxygen](https://pointclouds.org/)\]
    \[[readthedocs](https://pcl.readthedocs.io/projects/tutorials/en/latest/index.html)\]
  - [Github](https://github.com/PointCloudLibrary)
  - [\[机器视觉\]PCL学习笔记](https://xgyopen.github.io/2018/12/24/2018-12-24-imv-pcl-book/)
  - [PCL(Point Cloud
    Library)学习指南&资料推荐](https://www.yuque.com/huangzhongqing/pcl/rdk5k8)
    \[[Github](https://github.com/HuangCongQing/pcl-learning)\]
  - [pclpy](https://github.com/davidcaron/pclpy)
  - [黑马机器人 | PCL-3D点云](http://robot.czxy.com/docs/pcl/)
  - [PCL点云处理算法汇总（C++长期更新版）](https://www.whcsrl.com/blog/8616#_PCLVTK_357)
