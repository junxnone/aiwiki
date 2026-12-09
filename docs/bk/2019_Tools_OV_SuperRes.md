-----

| Title     | Tools OV SuperRes                                      |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T11:06:32Z`                                 |
| Updated @ | `2026-12-09T11:06:32Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/2019) |

-----

# 超分辨率

超分辨率（Super Resolution）把低分辨率图像还原成高分辨率。常见模型有 ESRGAN、Real-ESRGAN、SwinIR 等。

## 基本流程

``` mermaid
flowchart LR
    A[低分辨率图像] --> B[归一化 NCHW]
    B --> C[超分模型]
    C --> D[反归一化 裁剪到 0 到 255]
    D --> E[高分辨率图像]
```

图说明：输入输出都是图像，差别在于输出的宽高是输入的整数倍。

## 示例

``` python
import cv2, numpy as np, openvino as ov

compiled = ov.Core().compile_model("realesrgan_x4.xml", "GPU")
img = cv2.imread("low.png")
x = img[:, :, ::-1].astype(np.float32).transpose(2, 0, 1)[None] / 255.0
y = compiled(x)[0][0]                                    # [3, 4H, 4W]
out = (y.clip(0, 1).transpose(1, 2, 0) * 255).round().astype(np.uint8)[:, :, ::-1]
cv2.imwrite("high.png", out)
```

其中：输出为输入的 4 倍尺寸；`clip(0, 1)` 防止数值越界；通道顺序在进出时转换。

## 大图处理：分块

图越大，显存越大。可把图切成带重叠的小块，逐块超分，再拼接并混合重叠边缘：

$$H\_{out} = s \\cdot H\_{in}$$

其中 $s$ 是放大倍数，$H\_{in}$ 与 $H\_{out}$ 是输入输出的高度；块大小与重叠需要权衡显存与接缝可见度。

## 要点

| 问题   | 建议                                                          |
| ---- | ----------------------------------------------------------- |
| 显存不足 | 分块处理                                                        |
| 接缝明显 | 增加重叠并加权融合                                                   |
| 速度慢  | FP16、GPU，或轻量模型                                              |
| 动态尺寸 | 固定块尺寸，利于编译缓存，见 [首次推理延迟](1920_Tools_OV_FirstInferLatency.md) |

表说明：固定块大小既节省内存又避免重复编译。

## Reference

  - [OpenVINO Notebooks: Super
    Resolution](https://github.com/openvinotoolkit/openvino_notebooks)
