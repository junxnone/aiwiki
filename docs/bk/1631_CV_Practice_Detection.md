-----

| Title     | CV Practice Detection                                  |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-07T14:09:26Z`                                 |
| Updated @ | `2026-12-07T14:09:26Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1631) |

-----

# 进阶项目：目标检测落地

在自有场景上完成一个检测模型从数据到部署的全流程，重点是数据质量、指标选择与推理优化，而不是刷榜。

## 流程

``` mermaid
flowchart LR
    A[需求与指标] --> B[采集与标注]
    B --> C[划分训练/验证/测试]
    C --> D[训练 YOLO 等模型]
    D --> E[误差分析]
    E -->|补数据/改标注| B
    E --> F[导出 ONNX/OpenVINO]
    F --> G[端上推理与验收]
```

图中：从需求出发形成闭环，误差分析的结果反馈回数据环节；满足指标后才进入导出与部署。

## 步骤

1.  需求：明确目标类别、最小目标像素、可接受漏检/误检率、延迟预算。
2.  数据：每类至少数百个实例；标注规范先统一（框是否含遮挡部分等）；用 [CVAT](0073_Tools_Label_CVAT.md)
    等工具标注，格式见 [BBox
    Format](0488_Datasets_Image2D_Detection_BBox.md)。
3.  训练：选 [YOLO 系列](0053_ML_Tasks_Image_Detection_YOLO.md) 的预训练权重微调。
4.  评估：看 [mAP](0382_ML_Metrics_Detection_APmAPAR.md) 之外还要按类别、按目标尺寸分层看
    AP，并逐张查看漏检和误检。
5.  优化：小目标可改输入尺寸或切片推理；速度不够可量化，见 [量化总览](0312_MO_Quantization.md)。
6.  部署：导出到 OpenVINO，见 [OpenVINO 总览](0185_Tools_OV.md)。

## 常见坑

| 问题           | 原因         | 对策           |
| ------------ | ---------- | ------------ |
| 线下 mAP 高、线上差 | 训练集与现场分布不同 | 用现场数据做测试集    |
| 小目标漏检        | 下采样过多      | 提高输入分辨率 / 切片 |
| 重复框          | NMS 阈值不当   | 调 IoU 阈值     |
| 误检集中在背景      | 缺少负样本      | 补充难负样本       |

表中每行是一种现象及其常见原因和对策。

## 交付物

训练配置、数据说明、指标报告（含分层指标）、导出模型及推理延迟测试结果。

## Reference

  - [Ultralytics Docs](https://docs.ultralytics.com/)
  - [COCO Detection Evaluation](https://cocodataset.org/#detection-eval)
