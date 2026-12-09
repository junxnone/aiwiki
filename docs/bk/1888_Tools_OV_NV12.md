-----

| Title     | Tools OV NV12                                          |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T10:46:40Z`                                 |
| Updated @ | `2026-12-09T10:46:40Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1888) |

-----

# NV12 输入

NV12 是视频解码常用的 YUV 格式：一个全分辨率的 Y 平面，加一个交错存放 U、V 的半分辨率平面。直接把 NV12 喂给模型，可以省去
CPU 上转 RGB 的开销。

## 声明

``` python
from openvino.preprocess import PrePostProcessor, ColorFormat
ppp = PrePostProcessor(model)
ppp.input().tensor().set_color_format(ColorFormat.NV12_SINGLE_PLANE)
ppp.input().preprocess().convert_color(ColorFormat.RGB)
model = ppp.build()
```

其中：

  - `NV12_SINGLE_PLANE`：Y 与 UV 放在一块连续内存里。
  - `NV12_TWO_PLANES`：Y、UV 分开两个张量，模型会有两个输入。
  - 单平面张量的高度是 `H * 3 / 2`，不是 `H`。

## 数据布局

``` mermaid
flowchart TD
    A[NV12 缓冲区] --> B[Y 平面 H x W]
    A --> C[UV 平面 H/2 x W 交错 U V]
```

图说明：Y 占 `H x W` 字节，UV 平面共 `H/2 x W` 字节，总大小为 `H*W*3/2`。

## 配合设备内存

在 GPU 上，可以让视频解码器输出的显存表面直接作为输入，避免回传 CPU，见 [GPU Remote
Tensor](1890_Tools_OV_GPURemoteTensor.md)。

## 注意

  - 宽高通常要求偶数。
  - 官方有 `hello_nv12_input_classification` 示例，见
    [官方示例总览](1851_Tools_OV_Samples.md)。

## Reference

  - [Preprocessing API
    details](https://docs.openvino.ai/2025/openvino-workflow/running-inference/optimize-inference/optimize-preprocessing/preprocessing-api-details.html)
