-----

| Title     | Tools Ultralytics                                      |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-07T14:22:55Z`                                 |
| Updated @ | `2026-12-07T14:56:54Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1681) |

-----

# Ultralytics 训练流程

Ultralytics 提供了 YOLOv5 / YOLOv8 / YOLO11 的统一实现，一套 API
覆盖检测、分割、分类、姿态、旋转框（OBB），是工业界最常用的检测训练框架。算法本身见
[YOLO 系列](0053_ML_Tasks_Image_Detection_YOLO.md)。

## 安装与最小例子

``` bash
pip install ultralytics
yolo detect train data=coco8.yaml model=yolo11n.pt epochs=100 imgsz=640
```

``` python
from ultralytics import YOLO
model = YOLO("yolo11n.pt")                       # 加载预训练权重
model.train(data="data.yaml", epochs=100, imgsz=640, batch=16)
metrics = model.val()                            # 验证
model.predict("img.jpg", conf=0.25)              # 预测
model.export(format="onnx")                      # 导出
```

## 数据格式

目录结构：

``` text
dataset/
  images/train/*.jpg   images/val/*.jpg
  labels/train/*.txt   labels/val/*.txt
```

每张图对应一个同名 `.txt`，每行一个目标，坐标归一化到 0–1：

``` text
class_id x_center y_center width height
```

`data.yaml`：

``` yaml
path: ./dataset
train: images/train
val: images/val
names: {0: person, 1: car}
```

要点：

  - 没有目标的图可以没有 txt 或为空文件，它们作为负样本（背景）有助于降低误检。
  - 分割任务每行为 `class_id x1 y1 x2 y2 ...` 多边形顶点。
  - 其他格式（COCO、VOC）的转换见 [BBox
    Format](0488_Datasets_Image2D_Detection_BBox.md) 与
    [格式转换](1742_Datasets_Image2D_Format.md)。

## 关键训练参数

| 参数                        | 作用与建议                           |
| ------------------------- | ------------------------------- |
| `model`                   | 选尺寸 n/s/m/l/x，小数据用 n/s，从预训练权重开始 |
| `imgsz`                   | 输入边长，小目标需要更大（如 960、1280）        |
| `epochs` / `patience`     | 轮数与早停；小数据集 100–300              |
| `batch`                   | 批大小，`-1` 自动估计显存下的最大值            |
| `lr0` / `lrf`             | 初始学习率与最终比例                      |
| `freeze`                  | 冻结前 N 层，小数据微调时使用                |
| `mosaic` / `close_mosaic` | Mosaic 增强，最后几个 epoch 关闭可提升精度    |
| `cache`                   | `ram` / `disk` 缓存图像，加速读取        |
| `rect`                    | 矩形训练，减少填充                       |

表中列出最常调整的参数。

## 训练技巧

  - 从预训练权重微调，几乎总比从头训练好。
  - 先用小模型快速跑通流程，确认数据与指标合理，再换大模型。
  - 看训练产出的 `results.png`、混淆矩阵、PR 曲线：找哪个类别 AP 低、误检集中在哪里。
  - 检查标注质量：用 `labels.jpg` 查看框的尺寸分布和位置分布，剔除错标。
  - 类别不均衡：增加少数类数据，或调整 `cls` 损失权重。
  - 过拟合（训练集 mAP 远高于验证集）：更强增强、减小模型、增加数据。
  - 数据划分：同一场景、同一序列的帧不能同时出现在训练与验证集，否则指标虚高。
  - 评估指标说明见 [检测指标 mAP](0382_ML_Metrics_Detection_APmAPAR.md)。

## 导出与部署

``` python
model.export(format="openvino", half=True)       # OpenVINO，见 OpenVINO 总览
model.export(format="engine")                    # TensorRT
```

导出时注意是否把 NMS 一并导出（`nms=True`），见
[NMS](1692_ML_Tasks_Image_Detection_NMS.md) 与 [OpenVINO
总览](0185_Tools_OV.md)。

## Reference

  - [Ultralytics Docs](https://docs.ultralytics.com/)
  - [Ultralytics GitHub](https://github.com/ultralytics/ultralytics)
