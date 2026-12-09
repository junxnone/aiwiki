-----

| Title     | Tools OV DeployYOLO                                    |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T11:06:26Z`                                 |
| Updated @ | `2026-12-09T11:06:26Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/2016) |

-----

# YOLO 检测部署

使用 Ultralytics 的 YOLO 模型做目标检测，导出到 OpenVINO
后，要在推理端自己实现预处理（letterbox）与后处理（解码、NMS）。

## 导出

``` bash
pip install ultralytics
yolo export model=yolov8n.pt format=openvino half=True
```

其中：`half=True` 导出 FP16 权重；输出目录里有 `yolov8n.xml` 与 `.bin`。

## 流程

``` mermaid
flowchart LR
    A[图像] --> B[letterbox 缩放填充]
    B --> C[OpenVINO 推理]
    C --> D[解码 置信度过滤]
    D --> E[NMS]
    E --> F[映射回原图坐标]
```

图说明：模型输出是原始预测张量，后处理在代码里完成，最后还要把坐标映射回原图。

## 推理与后处理

``` python
import cv2, numpy as np, openvino as ov

compiled = ov.Core().compile_model("yolov8n_openvino_model/yolov8n.xml", "AUTO")

img = cv2.imread("street.jpg")
h0, w0 = img.shape[:2]
r = 640 / max(h0, w0)
resized = cv2.resize(img, (int(w0 * r), int(h0 * r)))
canvas = np.full((640, 640, 3), 114, np.uint8)
canvas[:resized.shape[0], :resized.shape[1]] = resized
x = canvas[:, :, ::-1].transpose(2, 0, 1)[None].astype(np.float32) / 255.0

out = compiled(x)[0][0].T                       # [8400, 4 + 类别数]
boxes, scores = out[:, :4], out[:, 4:].max(1)
cls = out[:, 4:].argmax(1)
keep = scores > 0.25
b = boxes[keep]
xyxy = np.stack([b[:, 0] - b[:, 2] / 2, b[:, 1] - b[:, 3] / 2,
                 b[:, 0] + b[:, 2] / 2, b[:, 1] + b[:, 3] / 2], 1) / r
idx = cv2.dnn.NMSBoxes(xyxy.tolist(), scores[keep].tolist(), 0.25, 0.45)
```

其中：输出形状 `[1, 4+C, 8400]`（以 YOLOv8 为例），转置后每行是中心点、宽高与各类别得分；先阈值过滤，再
NMS；除以缩放比 `r` 回到原图坐标。不同版本输出格式不同，以实际输出为准。

## 优化

  - 量化见 [YOLO 检测量化](1913_Tools_OV_QuantYOLO.md)。
  - 视频流场景见 [多路视频流](2024_Tools_OV_MultiStream.md)。

## Reference

  - [Ultralytics OpenVINO
    Export](https://docs.ultralytics.com/integrations/openvino/)
