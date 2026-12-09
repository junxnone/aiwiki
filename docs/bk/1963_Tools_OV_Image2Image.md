-----

| Title     | Tools OV Image2Image                                   |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T10:57:52Z`                                 |
| Updated @ | `2026-12-09T10:57:52Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1963) |

-----

# 图生图与重绘

图生图（Image-to-Image）以一张图为起点，按文字描述修改；重绘（Inpainting）只改动遮罩覆盖的区域。

## 原理

两者都从“带噪声的输入图”开始去噪，而不是纯噪声。强度 `strength` 决定加多少噪声：

$$x\_t = \\sqrt{\\bar{\\alpha}\_t},x\_0 + \\sqrt{1 -
\\bar{\\alpha}\_t},\\epsilon$$

其中 $x\_0$ 是原图的隐空间表示，$\\epsilon$ 是高斯噪声，$\\bar{\\alpha}\_t$
决定噪声比例。`strength` 越大，起点 $t$ 越靠后，加噪越多，生成结果离原图越远。

## 用法

``` python
import openvino as ov
import openvino_genai as ov_genai
import numpy as np
from PIL import Image

pipe = ov_genai.Image2ImagePipeline("sd_ov", "GPU")
src = ov.Tensor(np.array(Image.open("in.png").convert("RGB"))[None])
out = pipe.generate("same scene at night", src, strength=0.6)
```

其中：输入图像张量带批维 `[1, H, W, 3]`；`strength` 取 0 到 1，常用 0.5 到 0.8。

## 重绘

``` python
pipe = ov_genai.InpaintingPipeline("sd_inpaint_ov", "GPU")
out = pipe.generate("a red sofa", image_tensor, mask_tensor)
```

其中：`mask_tensor` 标出要重绘的区域，需使用专门的重绘模型导出目录。

## 相关

基础流程见 [文生图](1962_Tools_OV_Text2Image.md)。

## Reference

  - [Image Generation with
    GenAI](https://openvinotoolkit.github.io/openvino.genai/docs/use-cases/image-generation/)
