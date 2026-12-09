-----

| Title     | Tools OV Datumaro                                      |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T11:04:28Z`                                 |
| Updated @ | `2026-12-09T11:04:28Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/2007) |

-----

# Datumaro

Datumaro 是 Intel 开源的数据集管理框架，用于数据集的导入、格式转换、检查、过滤与合并，支持多种标注格式。

## 解决什么问题

视觉数据集有众多格式（COCO、VOC、YOLO、CVAT 等），训练框架各取所需。Datumaro 提供统一的数据集抽象：

``` mermaid
flowchart LR
    A[COCO] --> D[Datumaro 数据集]
    B[VOC] --> D
    C[YOLO] --> D
    D --> E[导出为目标格式]
```

图说明：任意格式读入内部表示，再导出成训练所需格式。

## 常用操作

``` bash
pip install datumaro
datum convert -if coco -i ./coco_data -f yolo -o ./yolo_data
datum stats -i ./coco_data
```

其中：

  - `convert` 把 COCO 格式转为 YOLO 格式。
  - `stats` 输出类别分布等统计，帮助发现数据问题。
  - 命令与选项以 Datumaro 文档为准。

## 能力

| 能力    | 说明                |
| ----- | ----------------- |
| 格式转换  | 多种标注格式互转          |
| 数据检查  | 重复、缺失、类别不平衡、标注异常  |
| 过滤与变换 | 按条件筛选、裁剪、增强       |
| 合并与划分 | 多数据集合并，训练、验证、测试划分 |

## 与 OpenVINO 工作流

数据准备好后训练模型，再导出为 OpenVINO 格式，见 [Training
Extensions](2008_Tools_OV_OTX.md) 与 [Intel
Geti](2005_Tools_OV_Geti.md)。量化时校准集的选择也可借助它整理，见
[校准数据集选择](1900_Tools_OV_Calibration.md)。

## Reference

  - [Datumaro](https://github.com/open-edge-platform/datumaro)
