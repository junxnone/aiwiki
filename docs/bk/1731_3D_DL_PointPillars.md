-----

| Title     | 3D DL PointPillars                                     |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-07T14:39:23Z`                                 |
| Updated @ | `2026-12-07T15:00:41Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1731) |

-----

# 3D 目标检测：体素、PointPillars 与 BEV

自动驾驶和机器人需要在激光雷达点云（或多相机）中检测三维目标，输出 3D 框 $(x,y,z,l,w,h,\\theta)$
及类别。点云稀疏、无序、近密远疏，不能直接套用图像检测器。点云基础见
[点云总览](0423_3D_Cloud.md)，3D 深度学习总览见 [3D 深度学习综述](0233_3D_DL.md)。

## 路线概览

| 路线               | 表示                 | 代表                                                          |
| ---------------- | ------------------ | ----------------------------------------------------------- |
| 点基（Point-based）  | 直接处理原始点            | PointRCNN、3DSSD；用 [PointNet++](0541_paper_PointNet.md) 提取特征 |
| 体素基（Voxel-based） | 把空间划为体素，用稀疏 3D 卷积  | VoxelNet、SECOND、CenterPoint                                 |
| 柱体（Pillar）       | 只在 xy 平面划分，z 方向不分割 | PointPillars                                                |
| 点-体素结合           | 体素提速 + 点保持精度       | PV-RCNN                                                     |
| BEV 融合           | 多相机/多传感器特征统一到鸟瞰图   | BEVFormer、BEVFusion                                         |

表中展示了表示方法的演进：从点到体素、柱体，再到鸟瞰图统一表示。

## 体素化与稀疏卷积

把三维空间按固定大小（如 0.1×0.1×0.1 m）划分体素，每个非空体素用其中点的统计特征表示（VFE 层：点特征经 MLP
再最大池化）。大部分体素为空，使用稀疏卷积（spconv）只在非空位置计算，既快又省内存。SECOND 引入稀疏
3D 卷积，显著提速。

## PointPillars

PointPillars（Lang 等，CVPR 2019）：把点云组织成竖直的“柱子”，转成伪图像后用 2D 卷积，速度极快（约 62
Hz），适合车载实时。

``` mermaid
flowchart LR
    P["点云 (x,y,z,r)"] --> G["按 xy 栅格分成 pillars"]
    G --> F["每个 pillar: 点特征增强 -> PointNet -> 最大池化"]
    F --> S["散射回 xy 网格: 伪图像 C x H x W"]
    S --> B["2D CNN 骨干 (多尺度) + FPN 上采样"]
    B --> H["SSD 检测头: 类别 + 3D 框回归"]
```

图中：点云先按水平网格分到 pillar，用简化 PointNet 得到每个 pillar
的特征，再把特征放回对应网格位置形成伪图像，之后用常规
2D 骨干和检测头完成检测。

关键细节：

  - 每个点扩展为 9 维：$(x,y,z,r,x\_c,y\_c,z\_c,x\_p,y\_p)$，其中
    $(x\_c,y\_c,z\_c)$ 是到所在 pillar 内点均值的偏移，$(x\_p,y\_p)$ 是到 pillar
    中心的偏移，$r$ 为反射强度。
  - 每个 pillar 最多取固定数量的点（如 100 个）、每帧最多固定数量 pillar（如 12000），不足补零，使张量规整。
  - 检测头：使用 [Anchor](1691_ML_Tasks_Image_Detection_Anchor.md)（每类固定尺寸、两个朝向
    0° 和 90°）与 SSD 风格匹配；框回归为 $(\\Delta x,\\Delta y,\\Delta z,\\Delta
    l,\\Delta w,\\Delta h,\\Delta\\theta)$，朝向用 sin/cos 或方向分类辅助。
  - 损失：分类 Focal Loss（见 [Focal
    Loss](0284_ML_Arch_Func_LossFunction_FocalLoss.md)）、框回归 Smooth
    L1、方向分类的 Softmax。

后续 CenterPoint 采用
[CenterNet](1686_ML_Tasks_Image_Detection_CenterNet.md) 的思想：在 BEV
特征上预测物体中心热图，无 anchor、更适合任意朝向，并可做跟踪。

## BEV（鸟瞰图）检测

BEV 把多传感器信息统一到俯视平面：

  - 激光雷达：体素/柱体特征沿高度压平，天然得到 BEV。
  - 纯视觉：把多相机图像特征“抬升”到 BEV。
      - LSS（Lift-Splat-Shoot）：预测每个像素的离散深度分布，把图像特征“抬升”成视锥内的 3D
        点，再“泼溅”（splat）池化到 BEV 栅格。
      - BEVFormer：用可变形注意力让 BEV 查询主动去图像特征中采样，并加入时序自注意力。见 [Deformable
        DETR](0484_paper_DeformableDETR.md)。
  - 融合：BEVFusion 把相机与激光雷达的 BEV 特征拼接/融合，兼顾语义与几何。

BEV 的好处：尺度一致（无透视近大远小）、物体不会互相遮挡（在俯视平面上分离）、便于下游规划，所以成为自动驾驶感知的主流表示。

## 评估

  - 3D IoU（旋转框）、BEV IoU；AP 在不同 IoU 阈值（车 0.7、行人/骑行 0.5）下计算（KITTI）。
  - nuScenes：NDS（nuScenes Detection Score）综合 mAP 与位置、尺度、朝向、速度、属性误差。
  - 数据集：KITTI、nuScenes、Waymo Open Dataset。

## 工程要点

  - 点云范围与体素大小是关键超参：范围过大且体素过小，计算与内存暴涨。
  - 数据增强：GT-Paste（把标注物体粘贴到其他帧）、全局旋转/缩放/翻转、点云丢弃。
  - 部署：稀疏卷积需要专用算子（spconv、TensorRT 插件）；PointPillars 因全 2D
    卷积，易于部署到嵌入式（OpenVINO / TensorRT）。

## Reference

  - [Lang et al., PointPillars: Fast Encoders for Object Detection from
    Point Clouds](https://arxiv.org/abs/1812.05784)
  - [Yan et al., SECOND: Sparsely Embedded Convolutional
    Detection](https://www.mdpi.com/1424-8220/18/10/3337)
  - [Yin et al., Center-based 3D Object Detection and Tracking
    (CenterPoint)](https://arxiv.org/abs/2006.11275)
  - [Li et al., BEVFormer](https://arxiv.org/abs/2203.17270)
  - [Philion & Fidler, Lift, Splat,
    Shoot](https://arxiv.org/abs/2008.05711)
