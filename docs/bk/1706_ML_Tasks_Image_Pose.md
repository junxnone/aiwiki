-----

| Title     | ML Tasks Image Pose                                    |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-07T14:30:30Z`                                 |
| Updated @ | `2026-12-07T14:59:03Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1706) |

-----

# 人体姿态与关键点检测

姿态估计预测人体（或手、脸、动物）关键点的位置，如 COCO 的 17 个人体关键点（鼻、眼、肩、肘、腕、髋、膝、踝）。数据集见
[关键点数据集](0248_Datasets_Image2D_KeyPoint.md)，指标见
[关键点指标](0717_ML_Metrics_Keypoint.md)。

## 自顶向下 vs 自底向上

``` mermaid
flowchart LR
    subgraph 自顶向下
    A1[图像] --> B1[检测人体框] --> C1["对每个框裁剪, 单人姿态估计"]
    end
    subgraph 自底向上
    A2[图像] --> B2[检测所有关键点] --> C2["按人分组/关联"]
    end
```

图中：自顶向下先检测每个人再逐个估计关键点；自底向上先在整图上检测所有关键点，再把它们分组到每个人。

| 方式   | 优点               | 缺点                    | 代表                                        |
| ---- | ---------------- | --------------------- | ----------------------------------------- |
| 自顶向下 | 精度高（单人裁剪后分辨率足够）  | 耗时随人数线性增长；依赖检测器，漏检则丢人 | HRNet、SimpleBaseline、RTMPose              |
| 自底向上 | 速度与人数基本无关，适合拥挤场景 | 分组复杂，精度略低             | OpenPose、HigherHRNet、AssociativeEmbedding |
| 单阶段  | 端到端，直接回归每人关键点    | 训练较难                  | YOLO-Pose、PETR、DEKR                       |

表中对比三类。实际部署优先考虑自顶向下（精度）或单阶段 YOLO-Pose（速度）。

## 热图回归

直接回归坐标难以优化；主流做法是为每个关键点预测一张热图，真值是以关键点为中心的二维高斯：

$$
H\_k(x,y)=\\exp\!\\left(-\\frac{(x-x\_k)^2+(y-y\_k)^2}{2\\sigma^2}\\right)
$$

其中：

  - $(x\_k,y\_k)$：第 $k$ 个关键点的真实坐标；$\\sigma$：高斯核标准差，常取 2–3 像素
  - 网络输出 $K$ 张热图，损失为预测与真值热图的 MSE；推理时热图峰值位置即为关键点，加上亚像素偏移修正（向第二大值方向偏移 0.25
    像素）。

## HRNet

HRNet（High-Resolution Network）的关键：全程保持高分辨率特征，而不是 “下采样再上采样恢复”。

``` mermaid
flowchart LR
    S1["高分辨率 1x"] --> S2["1x"] --> S3["1x"] --> S4["1x"]
    S1 --> L1["1/2x"] --> L2["1/2x"] --> L3["1/2x"]
    L1 --> M1["1/4x"] --> M2["1/4x"]
    S2 <-.多尺度融合.-> L2
    L2 <-.多尺度融合.-> M2
```

图中：网络并行维护多个分辨率的分支，并在各阶段交叉融合，高分辨率分支始终存在，所以空间位置信息不丢失；输出端取高分辨率分支预测热图。

关键点对定位精度非常敏感，因此 HRNet 在姿态估计中长期是强基线，也被用作语义分割、检测的骨干。坐标回归（如
RLE、SimCC）近年重新受到关注：SimCC 把坐标分类到一维离散格子，RTMPose 采用
SimCC，在实时性上有优势。

## 手部关键点

  - 21 个关键点（腕 + 每指 4 个）；挑战：手指自遮挡严重、姿态自由度高、不同手势外观相似。
  - 做法：先检测手（手掌检测器）再裁剪回归关键点；MediaPipe Hands 先用手掌检测再用关键点回归模型，输出 21 个 3D
    关键点（含相对深度）。
  - 3D 手姿 / 网格：用 MANO 参数化模型回归姿态与形状参数。
  - 数据集：FreiHAND、InterHand2.6M、RHD。

## 使用示例

``` python
from ultralytics import YOLO
model = YOLO("yolo11n-pose.pt")
res = model("people.jpg")
kps = res[0].keypoints.xy        # (人数, 17, 2)
```

## 应用

动作识别（见 [视频理解](1705_ML_Tasks_Video_Action.md)
中基于骨架的方法）、健身与康复评估、跌倒检测、手势交互、动画驱动。

## Reference

  - [Sun et al., Deep High-Resolution Representation Learning for Human
    Pose Estimation](https://arxiv.org/abs/1902.09212)
  - [Cao et al., OpenPose](https://arxiv.org/abs/1812.08008)
  - [Jiang et al., RTMPose](https://arxiv.org/abs/2303.07399)
  - [Zhang et al., MediaPipe Hands](https://arxiv.org/abs/2006.10214)
