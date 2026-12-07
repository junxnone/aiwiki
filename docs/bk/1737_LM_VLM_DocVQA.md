-----

| Title     | LM VLM DocVQA                                          |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-07T14:42:04Z`                                 |
| Updated @ | `2026-12-07T15:01:07Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1737) |

-----

# 文档 VQA 与图表理解

文档 VQA（DocVQA）：给定文档图像（扫描件、网页截图、表单、幻灯片）与自然语言问题，回答问题。图表理解（Chart
Understanding）：对图表（折线、柱状、饼图）回答数值、趋势问题，或转成数据表。二者都要求模型同时具备
OCR、版面理解与推理能力。结构基础见 [VLM
架构](1736_LM_VLM_Architecture.md)，OCR 总览见 [OCR
总览](0200_ML_Tasks_Image_OCR.md)。

## 两类做法

| 路线            | 流程                                    | 特点                            |
| ------------- | ------------------------------------- | ----------------------------- |
| OCR + 语言模型    | 先 OCR 得到文本及坐标，再把文本（含位置信息）送入语言/多模态模型回答 | 文字准确；版面、颜色、图形信息容易丢失；依赖 OCR 质量 |
| OCR-free（端到端） | 图像直接输入视觉语言模型，输出答案                     | 无需 OCR，保留视觉信息；需高分辨率与大量训练数据    |

表中对比两条路线。现在的主流是后者，如 Donut、Pix2Struct、Qwen2-VL、InternVL；前者以 LayoutLM
系列为代表，见 [Donut](0781_ML_Tasks_Image_OCR_Donut.md)。

## 代表模型

| 模型                              | 特点                                                   |
| ------------------------------- | ---------------------------------------------------- |
| LayoutLM / LayoutLMv3           | 文本 + 坐标 + 图像联合预训练，适合表单理解、抽取                          |
| Donut                           | 无 OCR，Swin 编码 + BART 解码，直接输出结构化 JSON                 |
| Pix2Struct                      | 以屏幕截图解析为预训练目标（把网页截图转成 HTML 结构），支持可变分辨率，在文档、图表、UI 上通用 |
| DePlot / MatCha                 | 图表 → 数据表（再用 LLM 回答），MatCha 增加图表推理预训练                 |
| UReader、mPLUG-DocOwl、TextMonkey | 高分辨率切片 + 文档指令微调的多模态大模型                               |
| Qwen2-VL / InternVL / GPT-4o    | 通用大模型，原生分辨率/动态切片，文档与图表任务表现强                          |

表中展示由专用到通用的演进。

## 关键难点与对策

  - **高分辨率与小字**：文档文字小，需要高分辨率输入。对策：动态切片（AnyRes）、原生分辨率编码；
  - **版面与阅读顺序**：多栏、表格、跨页，需要版面感知。可以先做
    [版面检测](1713_ML_Tasks_Image_OCR_Layout.md) 再分区域问答，或用 Markdown
    / HTML 作为中间表示（见 [文档解析流水线](1716_ML_Tasks_Image_OCR_DocParsing.md)）；
  - **长文档**：多页文档的上下文很长，需要检索（先用视觉检索 ColPali 找到相关页面，再回答）；
  - **数值推理**：图表中读数、比较、计算。对策：先抽取数据表，再用代码/计算器计算（工具调用），减少算术错误；
  - **幻觉**：回答中编造不存在的内容。对策：让模型引用页面位置、用提取式问答约束输出，必要时与 OCR 文本交叉验证。

## 图表理解的流程

``` mermaid
flowchart LR
    C[图表图像] --> D[图表 -> 数据表: DePlot / VLM]
    D --> T["表: 序列 x 数值"]
    Q[问题] --> R["LLM / 代码推理"]
    T --> R
    R --> A[答案]
```

图中：先把图表转换成结构化数据表，再交给语言模型或代码执行回答问题，把“看”与“算”分开。

## 评测基准

| 数据集               | 内容           | 指标                           |
| ----------------- | ------------ | ---------------------------- |
| DocVQA            | 工业文档图像问答     | ANLS（平均归一化 Levenshtein 相似度）  |
| InfographicVQA    | 信息图          | ANLS                         |
| ChartQA           | 图表问答（人工+合成）  | Relaxed Accuracy（数值允许 5% 误差） |
| TextVQA / OCR-VQA | 自然场景文字问答     | Accuracy                     |
| OCRBench          | 综合 OCR 能力    | 得分                           |
| MMMU / MathVista  | 多学科 / 数学视觉推理 | Accuracy                     |

表中是主要基准。ANLS：

$$ \\mathrm{ANLS}=\\frac1N\\sum\_{i=1}^{N}\\max\_j
s(a\_{ij},o\_i),\\quad
s=\\begin{cases}1-\\mathrm{NL}(a\_{ij},o\_i)&\\mathrm{NL}\<\\tau\\0&\\text{otherwise}\\end{cases}
$$

其中 $a\_{ij}$ 为第 $i$ 个问题的第 $j$ 个标准答案，$o\_i$ 为模型输出，$\\mathrm{NL}$
为归一化编辑距离，阈值 $\\tau=0.5$ 以下才给分，对字符识别小错有容忍。

## 使用示例

``` python
from transformers import AutoProcessor, Qwen2VLForConditionalGeneration
model = Qwen2VLForConditionalGeneration.from_pretrained("Qwen/Qwen2-VL-2B-Instruct", device_map="auto")
proc = AutoProcessor.from_pretrained("Qwen/Qwen2-VL-2B-Instruct")
msgs = [{"role": "user", "content": [{"type": "image", "image": "invoice.png"},
                                      {"type": "text", "text": "发票总金额是多少？"}]}]
```

## 落地建议

1.  先明确是“抽取字段”还是“开放问答”：字段抽取用结构化输出（JSON schema 约束），更可控。
2.  对关键数值，用 OCR 原文做二次校验。
3.  在自有文档上构建小规模评测集，比较通用大模型与专用模型的成本与精度。

## Reference

  - [Mathew et al., DocVQA](https://arxiv.org/abs/2007.00398)
  - [Masry et al., ChartQA](https://arxiv.org/abs/2203.10244)
  - [Lee et al., Pix2Struct](https://arxiv.org/abs/2210.03347)
  - [Liu et al., DePlot](https://arxiv.org/abs/2212.10505)
  - [Faysse et al., ColPali](https://arxiv.org/abs/2407.01449)
