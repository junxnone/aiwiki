-----

| Title     | ML Tasks Image OCR Formula                             |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-07T14:33:50Z`                                 |
| Updated @ | `2026-12-07T14:59:43Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1715) |

-----

# 数学公式识别

公式识别（Math Formula Recognition / Image-to-LaTeX）把公式图像转换成 LaTeX
等标记语言。难点：二维空间结构（上下标、分式、根号、矩阵）、大量符号、手写变体、尺度变化。

## 任务形式

输入：公式裁剪图（印刷或手写）。输出：LaTeX 字符串，例如：

``` latex
\frac{\partial L}{\partial w}=\sum_{i}\left(\hat y_i-y_i\right)x_i
```

它是图像到序列的任务，本质上与文本行识别相同，但输出是带结构的语言。文本行识别方法见
[CRNN](0196_ML_Tasks_Image_OCR_CRNN.md)、[TrOCR](0780_ML_Tasks_Image_OCR_TrOCR.md)。

## 方法

``` mermaid
flowchart LR
    I[公式图像] --> E["编码器: CNN / ViT"]
    E --> F[特征序列]
    F --> D["解码器: 自回归 Transformer + 注意力"]
    D --> L["LaTeX token 序列"]
```

图中：编码器把图像变成特征，自回归解码器逐个生成 LaTeX token，注意力让每个 token 对应图像中的位置。

| 方法                           | 特点                                                                                                                             |
| ---------------------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| im2latex（Deng 等 2017）        | CNN 编码 + LSTM 解码 + 注意力，首个端到端工作                                                                                                 |
| WAP / DWAP                   | 覆盖注意力（coverage），缓解重复与遗漏，用于手写                                                                                                   |
| TAMER、CoMER                  | 引入树结构解码，或在注意力上加入覆盖与结构优化                                                                                                        |
| LaTeX-OCR（pix2tex）           | ResNet + ViT 编码 + Transformer 解码，开源易用                                                                                          |
| TexTeller / UniMERNet        | 用大规模数据训练，覆盖多样公式与真实场景                                                                                                           |
| Nougat / 大模型（GPT-4V、Qwen-VL） | 整页文档到 Markdown / LaTeX，包含公式；见 [Donut](0781_ML_Tasks_Image_OCR_Donut.md)、[DeepSeek-OCR](0790_ML_Tasks_Image_OCR_DeepSeekOCR.md) |

表中从早期 RNN 到现代 Transformer 与端到端文档模型。

## 训练数据与增强

  - 数据集：im2latex-100k、CROHME（手写）、HME100K、UniMER-1M。
  - 合成数据：从 arXiv 源码抽取 LaTeX，用 LaTeX 渲染出图像；渲染时随机字体、字号、颜色、背景。
  - 增强：模糊、噪声、压缩、轻微旋转与透视，模拟扫描与拍照（见 [OCR
    数据增强](0203_ML_Tasks_Image_OCR_Augmentation.md)）。
  - 规范化：同一个公式有多种等价 LaTeX 写法（`\frac{a}{b}` / `{a \over
    b}`），训练前需统一书写，否则指标偏低。

## 评价指标

| 指标                                | 说明                             |
| --------------------------------- | ------------------------------ |
| ExpRate（整体匹配率）                    | 预测与真值 LaTeX 完全一致的比例            |
| BLEU / Edit Distance              | 序列相似度，比较 LaTeX 字符串             |
| CDM（Character Detection Matching） | 把预测和真值渲染成图像后比较渲染结果，对不同但等价的写法公平 |

指标说明：编辑距离越小越好；BLEU 越大越好。纯字符串比较会惩罚等价写法，因此渲染后比较（CDM）更合理。

## 工程提示

1.  先版面检测定位公式（见
    [版面检测](1713_ML_Tasks_Image_OCR_Layout.md)），区分行内公式与行间公式；行内公式的裁剪位置难以精确。
2.  输入尺寸与长宽比：公式细长，应保持长宽比缩放并填充，避免拉伸。
3.  解码后用 LaTeX 编译器或解析器校验语法，对不合法输出可做束搜索重选。
4.  使用开源工具：

<!-- end list -->

``` python
from pix2tex.cli import LatexOCR
model = LatexOCR()
print(model(pil_img))        # 输出 LaTeX
```

## 应用

论文数字化、教材与题库录入、手写公式输入法、科技文档转 Markdown；与
[文档解析流水线](1716_ML_Tasks_Image_OCR_DocParsing.md)
联动，将公式嵌入完整的 Markdown 输出。

## Reference

  - [Deng et al., What You Get Is What You See: A Visual Markup
    Decompiler (im2latex)](https://arxiv.org/abs/1609.04938)
  - [Blecher et al., Nougat: Neural Optical Understanding for Academic
    Documents](https://arxiv.org/abs/2308.13418)
  - [Wang et al., UniMERNet](https://arxiv.org/abs/2404.15254)
  - [lukas-blecher/LaTeX-OCR](https://github.com/lukas-blecher/LaTeX-OCR)
