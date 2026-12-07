-----

| Title     | Tools timm                                             |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-07T14:22:03Z`                                 |
| Updated @ | `2026-12-07T14:56:50Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1680) |

-----

# timm 与 torchvision 模型库

做视觉任务很少从零写网络，通常直接调用成熟的模型库。最常用的是 PyTorch 官方的 torchvision 和社区的
timm（PyTorch Image Models）。

## 对比

| 项    | torchvision             | timm                        |
| ---- | ----------------------- | --------------------------- |
| 维护   | PyTorch 官方              | Hugging Face（Ross Wightman） |
| 模型数量 | 数十种，覆盖分类、检测、分割、视频       | 1000+ 预训练权重，几乎所有主流分类骨干      |
| 任务   | 分类、检测、分割、关键点、光流         | 以分类骨干为主，也含特征提取              |
| 权重   | 官方训练的权重，有版本（V1、V2）      | 多种训练配方（`a1_in1k` 等）         |
| 附带   | 数据集、变换、算子（NMS、RoIAlign） | 数据增强、优化器、调度器、训练脚本           |

表中说明两者定位：torchvision 偏全任务与基础算子，timm 偏骨干网络的丰富度与最新进展。

## timm 基本使用

``` python
import timm, torch
print(timm.list_models("convnext*", pretrained=True)[:5])
model = timm.create_model("convnext_tiny.fb_in22k_ft_in1k", pretrained=True, num_classes=10)
cfg = timm.data.resolve_data_config({}, model=model)   # 取均值、方差、输入尺寸
tf = timm.data.create_transform(**cfg)
```

常用功能：

  - `num_classes`：自动替换分类头，便于微调（见 [迁移学习](1676_ML_Transfer_Finetune.md)）。
  - `features_only=True, out_indices=(1,2,3,4)`：返回多尺度特征图，作为检测、分割的骨干。
  - `drop_path_rate`：随机深度；`global_pool`：池化方式。
  - `model.pretrained_cfg`：查看训练所用的预处理参数，保证推理一致。

<!-- end list -->

``` python
backbone = timm.create_model("resnet50", pretrained=True, features_only=True)
feats = backbone(torch.randn(1, 3, 224, 224))     # 返回 5 个尺度的特征
```

## torchvision 基本使用

``` python
from torchvision.models import resnet50, ResNet50_Weights
from torchvision.models.detection import fasterrcnn_resnet50_fpn_v2
w = ResNet50_Weights.IMAGENET1K_V2
model = resnet50(weights=w).eval()
preprocess = w.transforms()            # 与该权重配套的预处理
```

此外 `torchvision.ops` 提供 `nms`、`roi_align`、`box_iou`
等通用算子，`torchvision.transforms.v2` 支持对图像、框、掩码同步变换（见
[数据增强](1745_ML_PreP_DataAug_Geometric.md)）。

## 选型建议

| 需求      | 建议                                                                                               |
| ------- | ------------------------------------------------------------------------------------------------ |
| 快速基线    | `resnet50`、`convnext_tiny`、`efficientnet_b0`                                                     |
| 轻量部署    | `mobilenetv3`、`efficientnet_lite`，见 [MobileNet](0045_ML_Tasks_Image_Classification_MobileNet.md) |
| 高精度     | `convnext`、[Swin](1674_ML_Transformer_Swin.md)、`eva02`                                           |
| 自监督特征   | [DINOv2](1679_ML_SSL_DINOv2.md)                                                                  |
| 检测 / 分割 | torchvision 或 Ultralytics、MMDetection                                                            |

## 注意事项

  - 同名模型的不同权重标签（tag）精度与输入尺寸不同，要看清 `pretrained_cfg`。
  - 推理速度要在目标硬件实测，不能只看参数量/FLOPs。
  - 导出 ONNX / OpenVINO 时，部分动态操作需要改写，见 [OpenVINO 总览](0185_Tools_OV.md)。

## Reference

  - [timm](https://github.com/huggingface/pytorch-image-models)
  - [torchvision models](https://pytorch.org/vision/stable/models.html)
