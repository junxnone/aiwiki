-----

| Title     | ML Tasks Image ReID                                    |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-07T14:28:00Z`                                 |
| Updated @ | `2026-12-07T14:58:32Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1699) |

-----

# 行人重识别 ReID

ReID（Re-Identification）要在不同相机、不同时间拍摄的图像中找出同一个行人（或车辆）。它是检索问题：给定查询（query）图像，在图库（gallery）中按相似度排序。检索总览见
[图像检索](0278_ML_Tasks_Image_Retrieval.md)。

## 与人脸识别的区别

行人没有正脸，依赖衣着、体型、姿态等；而衣服颜色、遮挡、视角、光照、分辨率在不同相机间变化极大，类内差异大、类间差异小。

## 基线（BoT：Bag of Tricks）

一个强基线包括：

``` mermaid
flowchart LR
    I[256x128 图像] --> B["骨干 ResNet50 (步长 1 的最后一层)"]
    B --> G[全局平均池化]
    G --> F["特征 f"]
    F --> BN[BatchNorm 颈]
    F --> L1["Triplet Loss (用 f)"]
    BN --> L2["ID Loss: 全连接 + 交叉熵 (用 BN 后特征)"]
```

图中：训练时同时使用度量学习损失（作用于池化后特征 $f$）和分类损失（作用于 BN 后的特征）；推理时用 BN 后的特征做检索。

训练技巧：

  - 输入 256×128，随机翻转、随机裁剪、随机擦除（Random Erasing）。
  - Warmup 学习率、标签平滑、最后一层步长改 1 以保留空间分辨率。
  - 评价指标：Rank-1（第一个结果是否正确）、mAP（见 [检索指标](0138_ML_Metrics.md)）。

## 损失函数

1.  **ID 损失**：把每个行人 ID 当一类做分类，用交叉熵，学习判别特征。
2.  **Triplet 损失**：拉近同一人，推远不同人，见 [Triplet
    Network](0156_ML_Tasks_Image_Retrieval_CBIR_TripletNetwork.md)：

$$ \\mathcal{L}\_{tri}=\\max\!\\big(0,\\
d(f\_a,f\_p)-d(f\_a,f\_n)+m\\big) $$

其中：

  - $f\_a$：锚点样本特征；$f\_p$：同 ID 正样本；$f\_n$：不同 ID 负样本
  - $d$：特征距离；$m$：间隔（margin），常取 0.3
  - 常用批内难例挖掘（batch hard）：每个锚点选最难的正负样本；采样采用 P×K（P 个 ID、每个 K 张）

<!-- end list -->

3.  **中心损失、角度间隔损失（如
    [ArcFace](0807_ML_Tasks_Image_Retrieval_ArcFace.md)）**：约束类内紧凑、类间可分。

## 跨相机域差异

同一模型在新相机场景上精度大幅下降，原因：相机型号、光照、背景、视角、分辨率不同造成分布偏移。

| 手段              | 说明                                                         |
| --------------- | ---------------------------------------------------------- |
| 数据增强            | 颜色抖动、灰度化、风格迁移（CamStyle：把图像转成其他相机风格）、分辨率抖动                  |
| 域自适应（UDA）       | 用目标域无标签数据，通过伪标签聚类（SpCL、MMT）或对抗训练提升                         |
| 域泛化（DG）         | 训练时混合多个域，学习域不变特征，如 IBN-Net（Instance + Batch Norm）、MixStyle |
| 重排序（Re-ranking） | k-互近邻重排序，不改模型就能提升 mAP                                      |
| 相机感知            | 训练时显式区分相机（camera-aware 损失），或消除相机偏置                         |

表中是缓解域差异的常用方法。实际部署：在目标场景采集少量无标签数据，做 UDA 或伪标签自训练，通常比增大源域数据更有效。

## 相关数据集

Market-1501、DukeMTMC-reID（已撤回）、MSMT17；车辆：VeRi-776；换衣 ReID：LTCC、PRCC。

## 在系统中的位置

ReID 常与检测、[多目标跟踪](1703_ML_Tasks_Image_Tracking_SORT.md)
配合：跟踪内利用外观特征（DeepSORT）做关联，跨相机跟踪则依赖 ReID 做轨迹匹配。

## Reference

  - [Luo et al., Bag of Tricks and A Strong Baseline for Deep Person
    Re-identification](https://arxiv.org/abs/1903.07071)
  - [Hermans et al., In Defense of the Triplet Loss for Person
    Re-Identification](https://arxiv.org/abs/1703.07737)
  - [Ge et al., Self-paced Contrastive Learning with Hybrid Memory for
    Domain Adaptive Object Re-ID](https://arxiv.org/abs/2006.02713)
