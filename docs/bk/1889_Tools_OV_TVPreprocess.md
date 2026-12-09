-----

| Title     | Tools OV TVPreprocess                                  |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T10:46:42Z`                                 |
| Updated @ | `2026-12-09T10:46:42Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1889) |

-----

# torchvision 预处理转换

训练时用 torchvision 的 `transforms` 做预处理，部署时要保证 OpenVINO 端完全等价。OpenVINO
提供转换工具，把一部分 torchvision 预处理自动转成 `PrePostProcessor` 步骤。

## 使用

``` python
import torchvision.transforms as T
from openvino.preprocess.torchvision import PreprocessConverter

preprocess = T.Compose([
    T.Resize(256),
    T.CenterCrop(224),
    T.ConvertImageDtype(torch.float32),
    T.Normalize(mean=[0.485, 0.456, 0.406], std=[0.229, 0.224, 0.225]),
])

ov_model = PreprocessConverter.from_torchvision(
    model=ov_model, transform=preprocess, input_example=example_image)
```

其中：

  - `transform` 必须是受支持的变换组合；不支持的变换会报错。
  - `input_example` 用来确定用户输入的类型和形状。

## 受支持的变换

常见的有：缩放、中心裁剪、类型转换、归一化、`PILToTensor`。随机增强（RandomCrop 等）是训练专用，推理不需要。

## 等价性检查

缩放算法（双线性、插值方式、抗锯齿）在不同库之间有细节差异，转换后要用同一图片对比，见
[转换结果数值校验](1854_Tools_OV_ConvertValidate.md)。差别较大时手写
[预处理 API](1886_Tools_OV_PrePostAPI.md) 并选择匹配的缩放算法。

## Reference

  - [Torchvision Preprocessing
    Converter](https://docs.openvino.ai/2025/openvino-workflow/running-inference/optimize-inference/optimize-preprocessing/torchvision-preprocessing-converter.html)
