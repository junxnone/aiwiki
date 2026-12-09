-----

| Title     | Tools OV VLM                                           |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T10:57:49Z`                                 |
| Updated @ | `2026-12-09T10:57:49Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1961) |

-----

# VLM 视觉语言

视觉语言模型（VLM）同时理解图像与文本，可以做看图问答、图像描述、文档理解。

## 结构

``` mermaid
flowchart LR
    A[图像] --> B[视觉编码器]
    B --> C[投影层]
    C --> D[语言模型]
    E[文本提示] --> D
    D --> F[文本回答]
```

图说明：图像被编码成一组视觉 token，经投影后与文本 token 一起送入语言模型。

## GenAI 用法

``` python
import numpy as np
import openvino as ov
import openvino_genai as ov_genai
from PIL import Image

pipe = ov_genai.VLMPipeline("minicpmv_ov", "GPU")
img = np.array(Image.open("cat.jpg").convert("RGB"))
image = ov.Tensor(img)
print(pipe.generate("图里是什么？", image=image, max_new_tokens=100))
```

其中：

  - `VLMPipeline` 与 `LLMPipeline` 接口类似，增加了 `image`（或多图 `images`）参数。
  - 图像以 `ov.Tensor`（HWC、RGB、uint8）传入。
  - 导出方法与 LLM 相同，见 [模型准备与导出](1955_Tools_OV_GenAIExport.md)；支持的模型清单以官方为准。

## 注意

  - 图像越大，视觉 token 越多，预填充越慢、占用越大。
  - 对话模式见 [流式输出与对话历史](1958_Tools_OV_StreamChat.md)。
  - 内存紧张时压缩语言模型部分，见 [LLM INT4 实战](1916_Tools_OV_LLMInt4.md)。

## Reference

  - [Visual Language Models with
    GenAI](https://openvinotoolkit.github.io/openvino.genai/docs/use-cases/image-processing/)
