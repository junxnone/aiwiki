-----

| Title     | Tools OV DeployClassify                                |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T11:06:24Z`                                 |
| Updated @ | `2026-12-09T11:06:24Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/2015) |

-----

# 图像分类部署

以 ResNet 或 MobileNet 为例，把一个图像分类模型从训练框架部署到 OpenVINO，覆盖转换、预处理、推理与后处理。

## 流程

``` mermaid
flowchart LR
    A[PyTorch 模型] --> B[convert_model]
    B --> C[加入预处理]
    C --> D[compile_model]
    D --> E[推理 softmax top-k]
```

图说明：预处理放进模型，推理端只需传入原始图像。

## 代码

``` python
import numpy as np, torch, torchvision, cv2
import openvino as ov
from openvino.preprocess import PrePostProcessor, ResizeAlgorithm

# 1. 转换
m = torchvision.models.resnet50(weights="DEFAULT").eval()
ov_model = ov.convert_model(m, example_input=torch.zeros(1, 3, 224, 224))

# 2. 预处理写进模型：u8 NHWC BGR -> f32 NCHW RGB，归一化
ppp = PrePostProcessor(ov_model)
ppp.input().tensor().set_element_type(ov.Type.u8).set_layout(ov.Layout("NHWC")) \
    .set_color_format(ov.preprocess.ColorFormat.BGR).set_spatial_static_shape(224, 224)
ppp.input().preprocess().convert_element_type(ov.Type.f32) \
    .convert_color(ov.preprocess.ColorFormat.RGB) \
    .mean([123.675, 116.28, 103.53]).scale([58.395, 57.12, 57.375])
ppp.input().model().set_layout(ov.Layout("NCHW"))
ov_model = ppp.build()

# 3. 编译推理
compiled = ov.Core().compile_model(ov_model, "AUTO")
img = cv2.resize(cv2.imread("cat.jpg"), (224, 224))[None]      # BGR u8 NHWC
logits = compiled(img)[0][0]
probs = np.exp(logits - logits.max()); probs /= probs.sum()
print(probs.argsort()[-5:][::-1], np.sort(probs)[-5:][::-1])
```

其中：均值与缩放是 ImageNet 的标准值（乘 255 之后的形式）；`cv2.imread` 默认 BGR，所以声明 BGR 并转换到
RGB；`softmax` 在外部做，数值稳定写法减去最大值。预处理细节见 [预处理 API
详解](1886_Tools_OV_PrePostAPI.md)。

## 验证与优化

  - 与原 PyTorch 输出对比，见 [转换结果数值校验](1854_Tools_OV_ConvertValidate.md)。
  - 量化加速见 [图像分类量化](1912_Tools_OV_QuantClassify.md)。
  - 速度评估见 [benchmark\_app](0937_Tools_OV_BenchmarkApp.md)。

## Reference

  - [OpenVINO Notebooks: Image
    Classification](https://github.com/openvinotoolkit/openvino_notebooks)
