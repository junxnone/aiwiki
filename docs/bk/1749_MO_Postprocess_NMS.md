-----

| Title     | MO Postprocess NMS                                     |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-07T14:46:54Z`                                 |
| Updated @ | `2026-12-07T15:01:53Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1749) |

-----

# NMS 的 CPU 与 GPU 实现，及后处理融合进模型

检测器的后处理（解码、置信度过滤、NMS）常是端到端延迟的瓶颈，尤其在目标多、模型本身很快的时候。理解 NMS
的实现差异，并把后处理融合进模型导出，可以显著简化部署。NMS 算法本身见
[NMS](1692_ML_Tasks_Image_Detection_NMS.md)。

## 为什么后处理会成为瓶颈

  - 输出的候选框数量巨大（YOLO 在 640 输入下约 8400 个），NMS 复杂度 $O(n^2)$；
  - NMS 有数据依赖的串行性（每次选出最高分后抑制，再选下一个）；
  - 后处理常在 Python / CPU 上执行，需要 GPU→CPU 数据拷贝；
  - NMS 耗时随目标数波动，造成延迟抖动。

## CPU 实现要点

1.  **先过滤再 NMS**：按置信度阈值（如 0.25）过滤后，通常只剩几十到几百个框，大幅减小 $n$；
2.  **按类别分批**：类内 NMS，每类独立；或用“坐标偏移技巧”（batched
    NMS）：给不同类别的框加上类别相关的大偏移，使不同类别互不重叠，一次
    NMS 即可：

<!-- end list -->

``` python
offset = cls_ids[:, None] * (max_coord + 1)        # 不同类别平移到不同区域
keep = nms(boxes + offset, scores, iou_thr)
```

3.  **限制数量**：每类或整体最多保留 top-K（预 NMS 取前 K，如 1000；后保留前 100–300）；
4.  **向量化与 SIMD**：用 NumPy / C++ 做 IoU 的批量计算，对一个框与所有剩余框同时计算 IoU；
5.  **排序**：使用 `argpartition` 取 top-K，避免完整排序；
6.  开源实现：OpenCV `cv2.dnn.NMSBoxes`（C++，高效）、`torchvision.ops.nms`（有 CPU 与
    CUDA 实现）。

## GPU 实现要点

GPU 上 NMS 无法逐个串行抑制，常用“位掩码”并行方案（torchvision 的 CUDA NMS 采用）：

``` mermaid
flowchart LR
    A["按得分降序排序框"] --> B["并行计算 N x N 的 IoU 矩阵, 压缩为位掩码: mask[i] 记录与 i 重叠超过阈值的框"]
    B --> C["CPU/GPU 串行扫描位掩码: 保留 i 的同时把 mask[i] 中的框标记为已抑制"]
    C --> D[保留下标]
```

图中：第一步在 GPU 上并行比较所有框对的重叠，把结果压成位；第二步用较轻量的串行扫描决定保留集合，把繁重的 IoU
计算并行化，只留下很小的串行部分。

注意：

  - 框很少时（几十个），GPU 的启动与同步开销反而大于 CPU，小批量推理有时 CPU 更快；
  - 批量（batch）推理时，需要按图像分别做 NMS，或用 batched NMS 一次处理；
  - 数据拷贝：把后处理放在 GPU 上，只把最终几十个框传回 CPU。

## 近似与简化

| 方法                 | 做法                                                             | 代价             |
| ------------------ | -------------------------------------------------------------- | -------------- |
| Fast NMS（YOLACT）   | 一次性计算 IoU 矩阵取上三角，每个框与所有更高分框比较，若与某个较高分框重叠大就被抑制（不考虑那个高分框本身是否被抑制） | 稍多抑制，精度略降，完全并行 |
| Matrix NMS（SOLOv2） | 把抑制写成矩阵运算，用得分衰减代替硬抑制                                           | 并行，适用于分割       |
| Cluster NMS        | 迭代并行，结果等同标准 NMS                                                | 迭代次数小          |
| 限制候选               | 预先剪 top-K，再 NMS                                                | 速度大增，K 过小会漏检   |

表中是常用的加速变体。

## 把后处理融合进模型

将解码 + 置信度过滤 + NMS 作为模型图中的算子一并导出，部署端只需“输入图像、输出最终框”。

| 方式                                             | 做法                                                                                                                             | 注意                                              |
| ---------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------ | ----------------------------------------------- |
| ONNX NonMaxSuppression 算子                      | 导出时把 NMS 写入 ONNX 图                                                                                                             | 输出为动态数量的框；部分运行时/NPU 支持不完整                       |
| 框架导出选项                                         | Ultralytics：`model.export(format="onnx", nms=True)`；OpenVINO 导出同理                                                              | 导出的模型体积略增，需要验证与 Python 后处理结果一致                  |
| TensorRT EfficientNMS 插件                       | 在 TensorRT 引擎中直接用插件执行                                                                                                          | 输出固定上限数量（padding）                               |
| OpenVINO `NonMaxSuppression` / `MulticlassNms` | 图中算子，GPU/CPU 都有实现，见 [OpenVINO 总览](0185_Tools_OV.md)                                                                            | 与 [PPP](0509_Tools_OV_Optimizations.md) 预处理一并融合 |
| 完全去掉 NMS                                       | 使用 NMS-free 模型（[YOLOv10](1683_ML_Tasks_Image_Detection_YOLO_V9V10.md)、[RT-DETR](1687_ML_Tasks_Image_Detection_RTDETR.md)、DETR） | 训练即端到端，部署最简                                     |

表中从“图内算子”到“根本不需要”。融合的好处：减少主机–设备往返、避免 Python
瓶颈、统一多语言/多平台行为；坏处：动态形状输出可能限制某些加速器，量化时需要保证后处理在高精度。

融合的预处理同理：`resize / 归一化 / 通道转置` 也可以并入模型图（OpenVINO
PrePostProcessor），使输入直接是原始 uint8 图像，见 [OpenVINO
优化](0509_Tools_OV_Optimizations.md)。

## 部署检查清单

  - [ ] 置信度阈值、IoU 阈值、最大框数在导出与推理时一致
  - [ ] 验证融合后与参考实现输出一致（框数量、顺序、得分误差）
  - [ ] 量化时后处理保持 FP32/FP16，不要量化 NMS 的 IoU 计算
  - [ ] 在目标设备测延迟，分别测模型本体与后处理，确认瓶颈
  - [ ] 目标多的极端场景测最坏延迟（NMS 耗时抖动）

## Reference

  - [torchvision.ops.nms](https://pytorch.org/vision/stable/generated/torchvision.ops.nms.html)
  - [Bolya et al., YOLACT (Fast NMS)](https://arxiv.org/abs/1904.02689)
  - [ONNX
    NonMaxSuppression](https://onnx.ai/onnx/operators/onnx__NonMaxSuppression.html)
  - [TensorRT EfficientNMS
    Plugin](https://github.com/NVIDIA/TensorRT/tree/main/plugin/efficientNMSPlugin)
