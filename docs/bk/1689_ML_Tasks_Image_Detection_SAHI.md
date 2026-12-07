-----

| Title     | ML Tasks Image Detection SAHI                          |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-07T14:25:23Z`                                 |
| Updated @ | `2026-12-07T14:57:48Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1689) |

-----

# 小目标检测：SAHI、高分辨率与特征金字塔

COCO 定义面积小于 32×32
像素的为小目标。小目标信息少、经多次下采样后几乎消失，是检测精度的主要瓶颈（航拍、PCB、缺陷、远距离监控）。常用手段有三类：提高有效分辨率、切片推理、改进多尺度特征。

## 为什么难

  - 下采样 32 倍后，一个 16×16 的目标在特征图上不足一个格子。
  - 与背景对比弱，容易被噪声淹没。
  - 正样本少：IoU 对位置微小偏差极其敏感，anchor 匹配困难。
  - 常规输入尺寸（640）把大图缩小，小目标进一步缩小。

## 高分辨率输入与多尺度

| 手段         | 说明                        | 代价            |
| ---------- | ------------------------- | ------------- |
| 增大输入尺寸     | 如 640 → 1280，目标在特征图占的像素更多 | 计算量约随面积（平方）增加 |
| 多尺度训练      | 训练时随机缩放输入，提高尺度鲁棒性         | 训练略慢          |
| 多尺度测试（TTA） | 测试时在多个尺度推理再融合             | 推理成倍变慢        |
| 减少下采样      | 去掉最后一次下采样、使用空洞卷积，保持高分辨率特征 | 显存增加          |

表中每行是一种手段及其代价。选择输入尺寸时，使目标最小边至少达到 8–16 像素（相对输入）为宜。

## SAHI 切片辅助推理

SAHI（Slicing Aided Hyper Inference）不改模型，把大图切成有重叠的小块，每块单独推理，再合并结果：

``` mermaid
flowchart LR
    A[大图 4000x3000] --> B["切片 640x640, 重叠 20%"]
    B --> C[逐片推理]
    C --> D[坐标映射回原图]
    D --> E["合并 + NMS/GREEDYNMM"]
    A --> F[全图推理: 保留大目标]
    F --> E
```

图中：切片使小目标在每个切片中占据相对更大的比例；坐标映射回原图后与（可选的）全图推理结果一起去重合并，全图推理负责大目标。

``` python
from sahi import AutoDetectionModel
from sahi.predict import get_sliced_prediction
model = AutoDetectionModel.from_pretrained(model_type="ultralytics", model_path="best.pt", confidence_threshold=0.3)
res = get_sliced_prediction("big.jpg", model, slice_height=640, slice_width=640,
                            overlap_height_ratio=0.2, overlap_width_ratio=0.2)
```

要点：

  - 重叠比例：10–25%，保证被切片边界切断的目标至少在一个切片中完整出现。
  - 合并：用 NMS（IOS 或 IOU 度量）或 GREEDYNMM 合并重复框，见
    [NMS](1692_ML_Tasks_Image_Detection_NMS.md)。
  - 训练也应使用切片（在切片上训练，分布一致），而不仅推理切片。
  - 代价：推理时间与切片数成正比；大图的切片数量可达几十，需要权衡。

## 特征金字塔改进

  - 增加高分辨率检测层：在 [FPN](0803_ML_Tasks_Image_Detection_FPN.md) 加入 P2（步长
    4）层，甚至去掉最深的 P5/P6。YOLO 小目标版常增加 P2 头。
  - 更强的特征融合：PANet（自底向上补充）、BiFPN（加权双向融合）、AFPN；让浅层高分辨率特征获得深层语义。
  - 注意力与上下文：在浅层引入注意力，或扩大感受野（见
    [感受野](1666_ML_Op_Convolution_ReceptiveField.md)）。
  - 标签分配：对小目标放宽 IoU 阈值，或使用归一化高斯 Wasserstein 距离（NWD）代替 IoU，因为 IoU
    对小目标过于敏感。
  - 损失：使用 [IoU 变体](0383_ML_Metrics_Detection_IoU.md)（GIoU、CIoU、NWD）。
  - 数据增强：Copy-Paste 小目标、Mosaic、随机缩放。

## 方案选择

| 场景            | 推荐                 |
| ------------- | ------------------ |
| 大图、目标极小、不能改模型 | SAHI               |
| 可训练、延迟敏感      | 提高分辨率 + 加 P2 层     |
| 精度优先、算力充足     | 切片训练 + 切片推理 + 高分辨率 |

## Reference

  - [Akyon et al., Slicing Aided Hyper Inference and Fine-tuning for
    Small Object Detection](https://arxiv.org/abs/2202.06934)
  - [obss/sahi](https://github.com/obss/sahi)
  - [Wang et al., A Normalized Gaussian Wasserstein Distance for Tiny
    Object Detection](https://arxiv.org/abs/2110.13389)
