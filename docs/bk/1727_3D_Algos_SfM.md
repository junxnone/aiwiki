-----

| Title     | 3D Algos SfM                                           |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-07T14:39:06Z`                                 |
| Updated @ | `2026-12-07T15:00:23Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1727) |

-----

# SfM 与 COLMAP

SfM（Structure from Motion，运动恢复结构）从一组无序的二维图像同时恢复相机位姿和稀疏三维点云。它是三维重建、NeRF /
3DGS 的前置步骤。两视图几何见 [对极几何](1658_CV_Geometry_Epipolar.md)。

## 增量式 SfM 流程

``` mermaid
flowchart TD
    A[图像集合] --> B["特征提取 (SIFT)"]
    B --> C["特征匹配: 穷举/顺序/词汇树"]
    C --> D["几何验证: RANSAC 估计 F/E/H"]
    D --> E["选择初始图像对, 两视图重建"]
    E --> F["注册新图像: PnP"]
    F --> G["三角化新点"]
    G --> H["光束法平差 BA"]
    H --> F
    H --> I[稀疏点云 + 相机位姿]
```

图中：先提取并匹配特征，几何验证后选取初始图像对重建；然后循环：用 PnP 注册新图像，三角化新点，用光束法平差整体优化，直到所有图像注册完毕。

### 关键步骤

1.  **特征与匹配**：提取 SIFT（见 [SIFT](0069_CV_Feature_SIFT.md)），用 ratio test
    与几何验证（见 [特征匹配](1656_CV_Matching.md)）。图像多时用词汇树/顺序匹配避免 $O(n^2)$
    全匹配。
2.  **初始化**：选择特征匹配多且基线适中的图像对，估计本质矩阵并恢复相对位姿，三角化初始点。基线过小则深度不稳，过大则匹配少。
3.  **增量注册**：对新图像，用已有三维点与它的 2D–3D 对应求解 PnP（`cv2.solvePnPRansac`）得到位姿。
4.  **三角化**：对被多视图观察到的新特征点三角化。
5.  **光束法平差（BA）**：联合优化所有相机位姿 ${R\_i,\\mathbf t\_i}$、内参和三维点 ${\\mathbf
    X\_j}$：

$$ \\min\_{{R\_i,\\mathbf t\_i},{\\mathbf X\_j}}\\
\\sum\_{i,j}\\rho\\Big(\\big\\lVert \\mathbf
x\_{ij}-\\pi\\big(K\_i,R\_i,\\mathbf t\_i,\\mathbf
X\_j\\big)\\big\\rVert^2\\Big) $$

其中：

  - $\\mathbf x\_{ij}$：点 $j$ 在图像 $i$
    中的观测像素坐标；$\\pi(\\cdot)$：把三维点投影到图像的函数
  - $\\rho$：鲁棒核函数（Huber / Cauchy），降低外点影响
  - 采用 Levenberg–Marquardt 与稀疏 Schur 补求解；每注册若干张图像后做局部 BA，最后做全局 BA

<!-- end list -->

6.  **尺度**：单目 SfM 的尺度未知（整体相似变换不确定），需要靠已知距离、GPS 或标定板确定。

## 全局式 vs 增量式

| 类型  | 做法                             | 优点             | 缺点                  |
| --- | ------------------------------ | -------------- | ------------------- |
| 增量式 | 逐张加入并反复 BA                     | 鲁棒、精度高（COLMAP） | 慢，累积漂移，$O(n^2)$ BA  |
| 全局式 | 先估计所有相对旋转/平移，一次性优化             | 快，无漂移累积        | 对外点敏感（GLOMAP、Theia） |
| 学习式 | 端到端预测位姿与点图（DUSt3R、VGGT、MASt3R） | 极快、无需匹配        | 精度与可扩展性在发展中         |

表中说明了三类路线。

## COLMAP 使用

COLMAP 是最常用的开源 SfM + MVS 工具（命令行与 GUI）。

``` bash
# 自动重建 (特征提取 -> 匹配 -> 稀疏重建 -> 稠密重建)
colmap automatic_reconstructor --workspace_path ws --image_path images --dense 1

# 分步骤
colmap feature_extractor --database_path ws/db.db --image_path images \
       --ImageReader.camera_model SIMPLE_RADIAL --ImageReader.single_camera 1
colmap exhaustive_matcher --database_path ws/db.db       # 小数据集；大数据用 sequential/vocab_tree
colmap mapper --database_path ws/db.db --image_path images --output_path ws/sparse
colmap image_undistorter --image_path images --input_path ws/sparse/0 --output_path ws/dense
colmap patch_match_stereo --workspace_path ws/dense     # 稠密 MVS（需 CUDA）
colmap stereo_fusion --workspace_path ws/dense --output_path ws/dense/fused.ply
```

输出：`cameras.bin / images.bin / points3D.bin`（稀疏模型）、稠密点云
`fused.ply`、网格（泊松/Delaunay）。

### 经验

  - 图像拍摄：80%+ 重叠、避免纯旋转（无基线）、避免纯平面或无纹理场景、固定对焦与曝光，运动模糊会显著降低匹配质量。
  - 相机模型：未知内参时用 `SIMPLE_RADIAL`（单个焦距 + 径向畸变）；同一相机拍摄使用
    `single_camera=1`；有标定参数则固定。
  - 数据量大：使用顺序匹配（视频）或词汇树匹配；限制图像最大边长（如 3200）以加速。
  - 失败排查：看注册图像数、重投影误差（\< 1 px 较好）、点数；模型分裂成多个子模型说明图像连通不足。
  - 导出：NeRF/3DGS 训练需要把 COLMAP 位姿转成对应格式（如 `nerfstudio` 的
    `ns-process-data`，3DGS 官方代码直接读取 COLMAP 目录），见
    [NeRF](1729_3D_Algos_NeRF.md)、[3DGS](1730_3D_Algos_3DGS.md)。

## 与 SLAM 的区别

SfM 离线处理无序图像、追求全局最优；SLAM 在线、按时序处理并实时输出位姿，见
[SLAM](1728_3D_Algos_SLAM.md)。

## Reference

  - [Schönberger & Frahm, Structure-from-Motion
    Revisited](https://openaccess.thecvf.com/content_cvpr_2016/papers/Schonberger_Structure-From-Motion_Revisited_CVPR_2016_paper.pdf)
  - [COLMAP Documentation](https://colmap.github.io/)
  - [Triggs et al., Bundle Adjustment — A Modern
    Synthesis](https://link.springer.com/chapter/10.1007/3-540-44480-7_21)
