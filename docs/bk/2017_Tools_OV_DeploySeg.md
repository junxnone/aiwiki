-----

| Title     | Tools OV DeploySeg                                     |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T11:06:28Z`                                 |
| Updated @ | `2026-12-09T11:06:28Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/2017) |

-----

# 分割部署

分割任务为每个像素或每个实例预测类别。部署流程与检测相似，差别在后处理：把输出的掩码还原到原图尺寸。

## 类型

| 类型   | 输出        | 例子                    |
| ---- | --------- | --------------------- |
| 语义分割 | 每个像素的类别图  | DeepLab、SegFormer     |
| 实例分割 | 每个目标的框与掩码 | Mask R-CNN、YOLOv8-seg |

表说明：语义分割只区分类别，实例分割还区分同类的不同个体。

## 语义分割示例

``` python
import cv2, numpy as np, openvino as ov

compiled = ov.Core().compile_model("segformer.xml", "AUTO")
img = cv2.imread("road.jpg")
x = cv2.resize(img, (512, 512))[:, :, ::-1].astype(np.float32) / 255.0
x = ((x - [0.485, 0.456, 0.406]) / [0.229, 0.224, 0.225]).transpose(2, 0, 1)[None].astype(np.float32)

logits = compiled(x)[0]                          # [1, 类别数, h, w]
logits = cv2.resize(logits[0].transpose(1, 2, 0), (img.shape[1], img.shape[0]))
mask = logits.argmax(-1).astype(np.uint8)        # 每像素类别
```

其中：输出分辨率往往低于输入，要先上采样到原图大小再取 `argmax`；先上采样 logits 比先 `argmax`
再缩放得到的边缘更平滑。

## 可视化

``` python
palette = np.random.randint(0, 255, (256, 3), np.uint8)
overlay = cv2.addWeighted(img, 0.5, palette[mask], 0.5, 0)
```

其中：给每个类别一种颜色，与原图按透明度叠加。

## 要点

  - 分割对输入分辨率敏感，分辨率越大越慢；固定形状通常更快，见 [静态 Shape vs 动态
    Shape](0581_Tools_OV_InputShape.md)。
  - 实例分割的后处理类似 [YOLO 检测部署](2016_Tools_OV_DeployYOLO.md)，再加掩码解码。
  - 评估见 [精度问题排查](1925_Tools_OV_AccuracyDebug.md)。

## Reference

  - [OpenVINO Notebooks:
    Segmentation](https://github.com/openvinotoolkit/openvino_notebooks)
