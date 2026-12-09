-----

| Title     | Tools OV ColorConvert                                  |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T10:46:38Z`                                 |
| Updated @ | `2026-12-09T10:46:38Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1887) |

-----

# 颜色空间转换

摄像头与视频输出的格式常常不是 RGB：OpenCV 默认 BGR，视频解码常给 NV12 或 I420。模型训练时多用 RGB。预处理 API
可以在设备上完成转换。

## 常见格式

| 格式          | 说明                  |
| ----------- | ------------------- |
| RGB / BGR   | 三通道交错，仅通道顺序不同       |
| RGBX / BGRX | 带一个填充通道             |
| NV12        | Y 平面加交错的 UV 平面，视频常见 |
| I420        | Y、U、V 三个独立平面        |

表中格式按用途挑选，`NV12`、`I420` 的细节见 [NV12 输入](1888_Tools_OV_NV12.md)。

## 用法

``` python
from openvino.preprocess import PrePostProcessor, ColorFormat

ppp = PrePostProcessor(model)
ppp.input().tensor().set_color_format(ColorFormat.BGR)
ppp.input().preprocess().convert_color(ColorFormat.RGB)
model = ppp.build()
```

其中：

  - `set_color_format`：声明用户数据的颜色格式。
  - `convert_color`：目标格式，需要和模型训练时一致。
  - 灰度与 RGB 的转换也受支持，但要注意通道数是否与模型输入一致。

## 注意

  - 通道顺序错误不会报错，但精度会下降，是常见隐性问题；对照
    [转换结果数值校验](1854_Tools_OV_ConvertValidate.md)
    用真实图片验证。
  - 完整预处理流程见 [预处理 API 详解](1886_Tools_OV_PrePostAPI.md)。

## Reference

  - [Color
    Conversion](https://docs.openvino.ai/2025/openvino-workflow/running-inference/optimize-inference/optimize-preprocessing/preprocessing-api-details.html)
