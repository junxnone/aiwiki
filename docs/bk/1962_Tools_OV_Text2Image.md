-----

| Title     | Tools OV Text2Image                                    |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T10:57:50Z`                                 |
| Updated @ | `2026-12-09T10:57:50Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1962) |

-----

# 文生图

文生图（如 Stable Diffusion）把文字描述变成图像。OpenVINO GenAI 提供 `Text2ImagePipeline`。

## 扩散流程

``` mermaid
flowchart LR
    A[文本] --> B[文本编码器]
    B --> C[UNet 或 DiT 去噪循环]
    N[随机噪声] --> C
    C --> D[VAE 解码]
    D --> E[图像]
```

图说明：从纯噪声出发，在文本条件下迭代去噪，最后由 VAE 解码成像素。

## 用法

``` python
import openvino_genai as ov_genai
from PIL import Image

pipe = ov_genai.Text2ImagePipeline("sd_ov", "GPU")
tensor = pipe.generate("a cat wearing a hat, watercolor",
                       width=512, height=512, num_inference_steps=20)
Image.fromarray(tensor.data[0]).save("out.png")
```

其中：

  - 导出：`optimum-cli export openvino --model
    stable-diffusion-v1-5/stable-diffusion-v1-5 sd_ov`。
  - `num_inference_steps`：去噪步数，越多越慢、质量通常越高。
  - 返回的张量形状为 `[批, H, W, 3]`，uint8。

## 加速与内存

| 手段   | 说明                                               |
| ---- | ------------------------------------------------ |
| 权重压缩 | 对 UNet 做 INT8，见 [权重压缩](0560_Tools_OV_NNCF_WC.md) |
| 减少步数 | 使用蒸馏或 LCM 类模型，步数更少                               |
| 设备选择 | GPU 通常最快；各子模型可放在不同设备                             |

表说明：UNet 是计算热点，优化它收益最大。

## 相关

图生图见 [图生图与重绘](1963_Tools_OV_Image2Image.md)。

## Reference

  - [Image Generation with
    GenAI](https://openvinotoolkit.github.io/openvino.genai/docs/use-cases/image-generation/)
