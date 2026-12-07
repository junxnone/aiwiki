-----

| Title     | ML Tasks Image Detection YOLO V9V10                    |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-07T14:23:03Z`                                 |
| Updated @ | `2026-12-07T14:57:12Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1683) |

-----

# YOLOv9 与 YOLOv10

两者发表于 2024 年，都在 YOLO 系列框架上做创新，但解决的问题不同：YOLOv9 关注信息在深层网络中的损失，YOLOv10 关注去除
NMS 与整体效率。早期版本见 [YOLO V5](0379_ML_Tasks_Image_Detection_YOLO_V5.md)。

## YOLOv9：可编程梯度信息

问题：网络越深，输入信息在逐层传递中损失越多（信息瓶颈），导致后层得到不可靠的梯度。

  - **PGI（Programmable Gradient
    Information，可编程梯度信息）**：训练时引入一条辅助可逆分支，为主干提供可靠梯度；推理时去掉，不增加推理开销。
  - **GELAN（Generalized Efficient Layer Aggregation Network）**：结合 CSPNet
    与 ELAN 的思想，可以灵活使用任意计算块，在参数量、计算量与精度间取得更好平衡。

要点：PGI 只在训练期有效，因此是“白送”的精度；相关结构见 [CSPNet](0385_paper_CSPNet.md)。

## YOLOv10：NMS-free 与效率-精度驱动设计

### 一致双分配（Consistent Dual Assignments）

NMS 是后处理瓶颈，且依赖 IoU 阈值。YOLOv10 训练时同时使用两个头：

  - 一对多（one-to-many）头：与传统 YOLO 一样，多个正样本，提供丰富监督信号。
  - 一对一（one-to-one）头：每个真值只有一个正样本，推理使用，无需 NMS。

两头采用一致的匹配度量，使一对一头与一对多头的优化方向一致：

$$ m(\\alpha,\\beta)=s\\cdot p^{\\alpha}\\cdot\\mathrm{IoU}(\\hat
b,b)^{\\beta} $$

其中：

  - $s$：预测框中心是否位于目标内的空间先验；$p$：分类得分
  - $\\mathrm{IoU}(\\hat b,b)$：预测框与真值框的 IoU；$\\alpha,\\beta$：权重

### 效率驱动设计

  - 轻量分类头（Depthwise 卷积）、空间-通道解耦下采样、大核卷积、部分自注意力（PSA），在精度几乎不降的前提下减小计算量。

## 对比

| 维度   | YOLOv9                | YOLOv10                |
| ---- | --------------------- | ---------------------- |
| 核心创新 | PGI、GELAN             | 一致双分配（NMS-free）、效率驱动设计 |
| 针对问题 | 深层信息损失                | NMS 延迟与冗余计算            |
| 后处理  | 仍需 NMS                | 推理无需 NMS               |
| 推理开销 | PGI 推理时移除             | 去掉 NMS，端到端延迟更低         |
| 框架   | 原作者仓库，已集成 Ultralytics | 清华大学，已集成 Ultralytics   |

表中对比两者；两者思路互补，后续 [YOLO11](1684_ML_Tasks_Image_Detection_YOLO_V11.md) 在
Ultralytics 框架中整合改进。

## 选择建议

  - 要精度与成熟生态：YOLOv9 / YOLO11。
  - 追求端到端低延迟、简化部署：YOLOv10（导出时没有 NMS 算子，在 NPU 等对后处理支持不好的硬件上更方便，见
    [NMS](1692_ML_Tasks_Image_Detection_NMS.md)）。
  - 实测对比：同输入尺寸下在目标硬件上测延迟，不要只看论文中的 T4 数据。训练流程见
    [Ultralytics](1681_Tools_Ultralytics.md)。

## Reference

  - [Wang et al., YOLOv9: Learning What You Want to Learn Using
    Programmable Gradient Information](https://arxiv.org/abs/2402.13616)
  - [Wang et al., YOLOv10: Real-Time End-to-End Object
    Detection](https://arxiv.org/abs/2405.14458)
