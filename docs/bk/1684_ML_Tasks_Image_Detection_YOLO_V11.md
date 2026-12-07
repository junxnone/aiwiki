-----

| Title     | ML Tasks Image Detection YOLO V11                      |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-07T14:23:07Z`                                 |
| Updated @ | `2026-12-07T14:57:17Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1684) |

-----

# YOLO11

YOLO11（Ultralytics，2024 年 9 月发布）是 YOLOv8 的升级版，在更少参数下取得更高
mAP，并统一支持检测、分割、姿态、旋转框与分类任务。它与 YOLOv10 都涉及“去除
NMS”的话题，下文区分两者的关系。

## 结构改进

| 模块    | 说明                                                                                                  |
| ----- | --------------------------------------------------------------------------------------------------- |
| C3k2  | 取代 YOLOv8 的 C2f，可选使用更小/更大的卷积核，更高效的 CSP 瓶颈                                                           |
| C2PSA | 在骨干末端加入部分自注意力（Partial Self-Attention），增强全局上下文，对小目标和遮挡有帮助                                            |
| SPPF  | 保留快速空间金字塔池化                                                                                         |
| 解耦头   | 与 YOLOv8 相同，分类头加入 Depthwise 卷积降低计算，见 [解耦头与 Anchor-Free](1682_ML_Tasks_Image_Detection_Decoupled.md) |

表中是 YOLO11 的主要结构变化。官方报告：YOLO11m 在 COCO 上以比 YOLOv8m 少约 22% 的参数取得更高 mAP。

## 模型规模

提供 n / s / m / l / x
五种尺寸，对应任务后缀：`yolo11n.pt`（检测）、`-seg`（实例分割）、`-pose`（姿态）、`-obb`（旋转框）、`-cls`（分类）。使用方式见
[Ultralytics](1681_Tools_Ultralytics.md)。

``` python
from ultralytics import YOLO
model = YOLO("yolo11s.pt")
results = model("bus.jpg")
```

## 关于 NMS-free

传统检测器依赖 NMS 去除重复框。NMS-free 指网络在推理时直接输出去重后的结果：

  - 做法：训练时使用一对一标签分配（每个目标只有一个正样本），让网络学会自己抑制重复预测。参见 [YOLOv10
    的一致双分配](1683_ML_Tasks_Image_Detection_YOLO_V9V10.md)、[DETR](0165_paper_DETR.md)
    的集合预测。
  - 优点：延迟更低且稳定（NMS 耗时与目标数相关）、导出模型简单、对阈值不敏感。
  - 缺点：一对一分配的监督信号稀疏，训练更难，通常需要与一对多头联合训练。

关于 YOLO11 本身：官方默认版本仍需 NMS；在 Ultralytics 导出时可选择 `nms=True` 把 NMS
融入导出的模型，使部署端无需单独实现；YOLOv10 风格的一对一头可以在 Ultralytics 的
end-to-end 配置中使用。

## 与前代对比

| 版本                                                          | 特点                        |
| ----------------------------------------------------------- | ------------------------- |
| YOLOv8                                                      | 解耦头、Anchor-Free、C2f       |
| [YOLOv9 / v10](1683_ML_Tasks_Image_Detection_YOLO_V9V10.md) | PGI、GELAN；NMS-free 的一致双分配 |
| YOLO11                                                      | C3k2、C2PSA、更高参数效率，多任务统一   |

表中概括三代的关键词。

## 选型提示

  - 工程上直接用 Ultralytics 的 YOLO11，上手最快，导出到 ONNX / OpenVINO / TensorRT
    都有现成流程，见 [OpenVINO 总览](0185_Tools_OV.md)。
  - 许可证：Ultralytics 使用 AGPL-3.0，商业闭源产品需要考虑授权。

## Reference

  - [Ultralytics YOLO11
    Docs](https://docs.ultralytics.com/models/yolo11/)
  - [Wang et al., YOLOv10](https://arxiv.org/abs/2405.14458)
