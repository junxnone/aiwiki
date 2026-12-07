-----

| Title     | ML Tasks Image Detection NMS                           |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-07T14:25:36Z`                                 |
| Updated @ | `2026-12-07T14:58:02Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1692) |

-----

# NMS、Soft-NMS 与 WBF

检测器会对同一个目标输出多个相互重叠的框。后处理需要合并重复框，保留最好的一个，这就是非极大值抑制（NMS）及其改进。

## NMS

算法：

1.  按置信度对所有框降序排序。
2.  取得分最高的框 $M$ 加入结果，并删除与其 IoU 大于阈值 $N\_t$ 的其他框。
3.  对剩余框重复，直到为空。

<!-- end list -->

``` python
def nms(boxes, scores, thr=0.5):
    order = scores.argsort()[::-1]; keep = []
    while order.size:
        i = order[0]; keep.append(i)
        ious = iou(boxes[i], boxes[order[1:]])
        order = order[1:][ious <= thr]
    return keep
```

IoU 的定义见 [IoU](0383_ML_Metrics_Detection_IoU.md)。实践要点：

  - 按类别分别做 NMS（类内 NMS），不同类别的框不互相抑制；也可以用类无关 NMS 压制同一目标的多个类别预测。
  - 阈值：0.45–0.6 常见；太小会误删紧挨着的真实目标，太大会保留重复框。
  - 复杂度 $O(n^2)$，先用置信度阈值（如 0.25）过滤，再 NMS，通常只保留前 1000 个框。
  - 变体：DIoU-NMS 用中心距离修正，对遮挡目标更友好；旋转框用旋转 NMS，见
    [旋转框检测](1690_ML_Tasks_Image_Detection_OBB.md)。

## Soft-NMS

NMS 是硬抑制，拥挤场景中两个相邻目标的框重叠大时，得分较低的真实框会被误删。Soft-NMS 不删除，而是按重叠程度降低其得分：

$$ s\_i=\\begin{cases}s\_i&\\mathrm{IoU}(M,b\_i)\<N\_t\\
s\_i,(1-\\mathrm{IoU}(M,b\_i))&\\text{线性}\\end{cases}\\qquad\\text{或}\\qquad
s\_i=s\_i,e^{-\\frac{\\mathrm{IoU}(M,b\_i)^2}{\\sigma}} $$

其中：

  - $s\_i$：框 $b\_i$ 的得分；$M$：当前最高分框；$N\_t$：线性版本的阈值
  - $\\sigma$：高斯版本的衰减尺度；重叠越大，得分衰减越多，但仍可能保留

最后用得分阈值过滤。适合行人、人群等密集场景，AP 通常有 1–2 点提升。

## WBF 加权框融合

NMS 只“选”框，丢弃其余的信息；WBF（Weighted Boxes
Fusion）把同一目标的多个框按置信度加权平均，得到更准确的融合框，尤其适合融合多个模型/多种增强的输出（集成）。

步骤：

1.  所有预测按置信度降序。
2.  逐个与已有融合框匹配：IoU 大于阈值则归入该簇，否则新建簇。
3.  每次加入后，簇的融合框坐标为簇内各框的置信度加权平均：

$$ X=\\frac{\\sum\_i c\_i X\_i}{\\sum\_i c\_i},\\qquad C=\\frac{\\sum\_i
c\_i}{T}\\cdot\\frac{\\min(T,N)}{T} $$

其中：

  - $X\_i,c\_i$：簇内第 $i$ 个框的坐标与置信度；$X$：融合后坐标
  - $T$：参与融合的模型个数；$N$：簇内框的个数
  - 融合置信度 $C$ 对只被少数模型预测到的框降权，被所有模型预测的框得分更高

## 对比

| 方法                       | 对重复框          | 优点         | 缺点           |
| ------------------------ | ------------- | ---------- | ------------ |
| NMS                      | 保留最高分，其余丢弃    | 简单快速       | 拥挤场景误删       |
| Soft-NMS                 | 衰减得分          | 保留遮挡目标     | 需要调衰减参数，较慢   |
| WBF                      | 加权平均融合        | 融合集成结果、框更准 | 速度慢，不适合单模型实时 |
| NMS-free（DETR / YOLOv10） | 训练时一对一匹配，无后处理 | 端到端、延迟稳定   | 训练更难         |

表中列出四种处理方式。部署时 NMS 在 CPU/GPU 的实现差异见 [NMS
实现](1749_MO_Postprocess_NMS.md)，NMS-free 的思路见
[YOLO11](1684_ML_Tasks_Image_Detection_YOLO_V11.md)、[DETR](0165_paper_DETR.md)。

## Reference

  - [Bodla et al., Soft-NMS](https://arxiv.org/abs/1704.04503)
  - [Solovyev et al., Weighted Boxes
    Fusion](https://arxiv.org/abs/1910.13302)
  - [ZFTurbo/Weighted-Boxes-Fusion](https://github.com/ZFTurbo/Weighted-Boxes-Fusion)
