-----

| Title     | Tools OV PrePostAPI                                    |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T10:46:36Z`                                 |
| Updated @ | `2026-12-09T10:46:36Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1886) |

-----

# 预处理 API 详解

`PrePostProcessor` 把预处理和后处理步骤写进模型图，随模型一起编译，在设备上执行，省去 CPU 端的手写处理和拷贝。

## 完整例子

``` python
import openvino as ov
from openvino.preprocess import PrePostProcessor, ResizeAlgorithm

core = ov.Core()
model = core.read_model("model.xml")

ppp = PrePostProcessor(model)
inp = ppp.input()
inp.tensor().set_element_type(ov.Type.u8) \
            .set_layout(ov.Layout("NHWC")) \
            .set_spatial_dynamic_shape()
inp.preprocess().convert_element_type(ov.Type.f32) \
                .resize(ResizeAlgorithm.RESIZE_LINEAR) \
                .convert_color(ov.preprocess.ColorFormat.RGB) \
                .mean([123.7, 116.3, 103.5]).scale([58.4, 57.1, 57.4])
inp.model().set_layout(ov.Layout("NCHW"))
model = ppp.build()
```

其中：

  - `tensor()`：描述用户提供的数据（类型、布局、形状）。
  - `preprocess()`：声明步骤，顺序即执行顺序。
  - `model()`：描述模型期望的布局。
  - `build()`：把步骤合并进模型，之后与普通模型相同。

## 步骤一览

| 步骤                     | 作用                                               |
| ---------------------- | ------------------------------------------------ |
| `convert_element_type` | 类型转换（如 u8 到 f32）                                 |
| `resize`               | 缩放，需要知道 H、W 位置                                   |
| `convert_color`        | 颜色空间转换，见 [颜色空间转换](1887_Tools_OV_ColorConvert.md) |
| `mean` / `scale`       | 归一化                                              |
| `convert_layout`       | 布局转换，见 [Layout API](1866_Tools_OV_LayoutAPI.md)  |

## 后处理

输出端也可以添加步骤，如类型转换、布局转换。

## Reference

  - [Optimize
    Preprocessing](https://docs.openvino.ai/2025/openvino-workflow/running-inference/optimize-inference/optimize-preprocessing.html)
