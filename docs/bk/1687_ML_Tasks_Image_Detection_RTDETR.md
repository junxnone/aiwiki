-----

| Title     | ML Tasks Image Detection RTDETR                        |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-07T14:24:16Z`                                 |
| Updated @ | `2026-12-07T14:57:39Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1687) |

-----

# RT-DETR

RT-DETR（Real-Time DEtection TRansformer，百度，CVPR 2024）是第一个在速度和精度上都超过同规模
YOLO 的实时端到端检测器。它保留 [DETR](0165_paper_DETR.md) 去除 NMS 的优势，同时解决了 DETR
计算量大、收敛慢的问题。

## 动机

DETR 系列精度高且无需 NMS，但编码器对多尺度特征做全局注意力，计算量巨大，达不到实时。YOLO 系列虽快，却因 NMS
的存在使速度和精度受阈值影响（NMS 耗时与目标数相关）。RT-DETR 的目标：既去掉 NMS，又能实时。

## 结构

``` mermaid
flowchart LR
    I[图像] --> B["骨干 (ResNet/HGNetv2)"]
    B --> S3[S3]
    B --> S4[S4]
    B --> S5[S5]
    S5 --> AIFI["AIFI: 只在 S5 做注意力"]
    AIFI --> CCFM["CCFM: 跨尺度特征融合"]
    S3 --> CCFM
    S4 --> CCFM
    CCFM --> Q["IoU 感知查询选择"]
    Q --> D[Transformer 解码器]
    D --> O[类别 + 框]
```

图中：骨干输出三个尺度特征 S3、S4、S5，只对最高层 S5 做注意力（AIFI），再通过 CNN
型跨尺度融合（CCFM）与低层特征融合；从融合特征中选取 top-K
作为解码器的初始查询。

## 关键设计

### 高效混合编码器

观察：低层特征语义弱，对其做注意力收益小、代价大。因此：

  - AIFI（Attention-based Intra-scale Feature Interaction）：只对 S5 做自注意力，因
    S5 语义最丰富、token 最少。
  - CCFM（CNN-based Cross-scale Feature Fusion）：用卷积完成跨尺度融合，类似 PAN 结构。

这样把“尺度内交互”与“跨尺度融合”解耦，计算量大幅降低（比 Deformable DETR 的编码器快数倍）。

### IoU 感知的查询选择

DETR 的初始 query 通常是可学习向量；RT-DETR 从编码器输出的特征中选 top-K 作为初始 query，并在训练时用 IoU
约束分类得分，使得“分类得分高的特征同时定位也好”：

$$ \\mathcal{L}(\\hat y,y)=\\mathcal{L}*{box}(\\hat
b,b)+\\mathcal{L}*{cls}(\\hat c,\\hat b,y,b) $$

其中：

  - $\\hat c,\\hat b$：预测的类别得分与框；$y,b$：真值类别与框
  - 分类损失 $\\mathcal{L}\_{cls}$ 的目标由预测框与真值的 IoU 决定（类似 Varifocal
    Loss），让分类置信度反映定位质量

### 解码器层数可调

推理时可以直接减少解码器层数以换取速度，而无需重新训练，因为各层都有监督。

## 性能与对比

| 模型           | COCO AP | T4 TensorRT FPS（论文） |
| ------------ | ------- | ------------------- |
| YOLOv8-L     | 52.9    | 71                  |
| RT-DETR-R50  | 53.1    | 108                 |
| RT-DETR-R101 | 54.3    | 74                  |

表中数据来自论文：RT-DETR-R50 比同精度 YOLOv8-L 快约 50%。注意速度是否包含 NMS：YOLO 的端到端延迟需要计入
NMS，而 RT-DETR 没有。

后续 RT-DETRv2 加入训练技巧与更灵活的采样，RF-DETR、D-FINE 等继续推进。使用上，Ultralytics 已集成
`RTDETR`：

``` python
from ultralytics import RTDETR
model = RTDETR("rtdetr-l.pt"); model.predict("img.jpg")
```

对比同类设计：[Deformable
DETR](0484_paper_DeformableDETR.md)、[DINO](0483_paper_DINO.md)、[YOLO11](1684_ML_Tasks_Image_Detection_YOLO_V11.md)。

## Reference

  - [Zhao et al., DETRs Beat YOLOs on Real-time Object
    Detection](https://arxiv.org/abs/2304.08069)
  - [lyuwenyu/RT-DETR](https://github.com/lyuwenyu/RT-DETR)
