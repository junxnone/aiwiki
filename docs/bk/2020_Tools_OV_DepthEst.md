-----

| Title     | Tools OV DepthEst                                      |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T11:06:34Z`                                 |
| Updated @ | `2026-12-09T11:06:34Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/2020) |

-----

# 深度估计

单目深度估计从一张图预测每个像素到相机的相对距离，常用模型有 MiDaS、Depth Anything 等。

## 流程

``` mermaid
flowchart LR
    A[RGB 图像] --> B[缩放 归一化]
    B --> C[深度模型]
    C --> D[深度图]
    D --> E[归一化到 0 到 255 并着色]
```

图说明：输出是单通道的相对深度，数值的尺度并不是真实米数。

## 示例

``` python
import cv2, numpy as np, openvino as ov

compiled = ov.Core().compile_model("depth_anything_small.xml", "AUTO")
img = cv2.imread("room.jpg")
h, w = img.shape[:2]

x = cv2.resize(img[:, :, ::-1], (518, 518)).astype(np.float32) / 255.0
x = ((x - [0.485, 0.456, 0.406]) / [0.229, 0.224, 0.225]).transpose(2, 0, 1)[None].astype(np.float32)

depth = compiled(x)[0][0]
depth = cv2.resize(depth, (w, h))
depth = (depth - depth.min()) / (depth.max() - depth.min() + 1e-8)
vis = cv2.applyColorMap((depth * 255).astype(np.uint8), cv2.COLORMAP_MAGMA)
```

其中：输入尺寸通常是 14 的倍数（取决于模型的 patch 大小）；输出缩放回原图尺寸并做 min-max
归一化；`applyColorMap` 着色便于观察。

## 注意

| 项     | 说明                      |
| ----- | ----------------------- |
| 相对与绝对 | 多数模型输出相对深度（或视差），转为米需要标定 |
| 取值方向  | 有些输出越大越近（视差），有些越大越远     |
| 输入尺寸  | 越大越慢，可降低以换速度            |

表说明：使用结果前先确认取值方向与尺度含义。

## 优化

  - Transformer 类模型可用 FP16 或权重压缩，见 [权重压缩](0560_Tools_OV_NNCF_WC.md)。
  - 视频应用中相邻帧深度应保持时序一致，可用平滑处理。

## Reference

  - [Depth Anything](https://github.com/LiheYoung/Depth-Anything)
