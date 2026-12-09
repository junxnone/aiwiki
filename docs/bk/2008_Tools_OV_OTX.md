-----

| Title     | Tools OV OTX                                           |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T11:04:30Z`                                 |
| Updated @ | `2026-12-09T11:04:30Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/2008) |

-----

# Training Extensions

OpenVINO Training Extensions（OTX）是基于 PyTorch
的计算机视觉训练框架：用配置选择任务和模型、训练、评估，并导出为
OpenVINO 格式。它是 Intel Geti 的训练后端。

## 流程

``` mermaid
flowchart LR
    A[数据集] --> B[otx train]
    B --> C[otx test]
    C --> D[otx export 导出 OpenVINO IR]
    D --> E[可选 PTQ 量化]
```

图说明：从训练到导出一条命令链完成，导出后可以直接用 OpenVINO 推理。

## 基本用法

``` bash
pip install otx
otx train --config src/otx/recipe/detection/atss_mobilenetv2.yaml --data_root ./dataset
otx export --work_dir ./otx-workspace --export_format OPENVINO
```

其中：配置文件（recipe）指定任务、模型与超参；命令参数与目录布局随 OTX 版本而变，以文档为准。

## 支持任务

分类、检测、实例与语义分割、异常检测、关键点等，见官方文档的模型清单。

## 要点

| 项    | 说明                                                          |
| ---- | ----------------------------------------------------------- |
| 迁移学习 | 使用预训练权重微调，数据量需求低                                            |
| 导出   | 直接得到 IR，也可导出带精度控制的量化模型，见 [训练后量化](0561_Tools_OV_NNCF_PTQ.md) |
| 数据格式 | 常配合 [Datumaro](2007_Tools_OV_Datumaro.md) 整理                |
| 平台化  | 想要图形界面，用 [Intel Geti](2005_Tools_OV_Geti.md)                |

表说明：OTX 面向写配置和命令行的开发者。

## Reference

  - [OpenVINO Training
    Extensions](https://github.com/open-edge-platform/training_extensions)
