-----

| Title     | ML Tasks Image OCR DocParsing                          |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-07T14:33:54Z`                                 |
| Updated @ | `2026-12-07T14:33:54Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1716) |

-----

# 文档解析流水线

文档解析（Document Parsing）把 PDF、扫描件、手机照片转换成结构化的 Markdown /
JSON，保留标题层级、段落、表格、公式、图片及阅读顺序。它是
RAG、知识库、财务与合同处理的基础。

## 两种路线

| 路线            | 做法                                                                                                                                            | 优点                    | 缺点                |
| ------------- | --------------------------------------------------------------------------------------------------------------------------------------------- | --------------------- | ----------------- |
| 流水线（Pipeline） | 版面检测 → 各区域用专用模型识别 → 按阅读顺序拼接                                                                                                                   | 各模块可单独优化，可解释，速度快，资源可控 | 误差逐级累积，模块多维护成本高   |
| 端到端（VLM）      | 整页图像直接输出 Markdown（Nougat、[Donut](0781_ML_Tasks_Image_OCR_Donut.md)、[DeepSeek-OCR](0790_ML_Tasks_Image_OCR_DeepSeekOCR.md)、GOT、olmOCR、Qwen-VL） | 结构简单，能理解上下文           | 算力需求大，可能“幻觉”、长文档慢 |

表中对比两种路线；实际项目常混合：流水线处理主体，疑难区域交给大模型。

## 流水线

``` mermaid
flowchart TD
    A[PDF / 图像] --> B["预处理: 渲染、方向矫正、去畸变"]
    B --> C["版面检测: 区域与类别"]
    C --> D1["文本区域: 文本检测 + 识别 OCR"]
    C --> D2["表格区域: 结构识别 + OCR"]
    C --> D3["公式区域: 公式识别"]
    C --> D4["图片区域: 保存/图注/描述"]
    D1 --> E["阅读顺序排序"]
    D2 --> E
    D3 --> E
    D4 --> E
    E --> F["后处理: 跨页合并、去页眉页脚"]
    F --> G["Markdown / JSON"]
```

图中：预处理之后先做版面检测，不同类型的区域分流到各自专用的识别模型，再统一按阅读顺序合并、清理后输出。

各步骤的对应文章：

| 步骤    | 文章                                                                                                  |
| ----- | --------------------------------------------------------------------------------------------------- |
| 版面检测  | [版面检测](ML_Tasks_Image_OCR_Layout)                                                                   |
| 文本检测  | [DBNet](0778_ML_Tasks_Image_OCR_DBNet.md)、[EAST](0193_ML_Tasks_Image_OCR_EAST.md)                   |
| 文本识别  | [CRNN](0196_ML_Tasks_Image_OCR_CRNN.md)、[SVTR](0779_ML_Tasks_Image_OCR_SVTR.md)                     |
| 表格    | [表格结构识别](ML_Tasks_Image_OCR_Table)                                                                  |
| 公式    | [公式识别](ML_Tasks_Image_OCR_Formula)                                                                  |
| 引擎与工具 | [PaddleOCR](0791_ML_Tasks_Image_OCR_PaddleOCR.md)、[Tesseract](0792_ML_Tasks_Image_OCR_Tesseract.md) |

## PDF 的特殊处理

  - 原生 PDF（含文字层）：直接抽取文字与坐标比 OCR 更准更快（PyMuPDF、pdfplumber）；仅对图片、扫描页、乱码页用
    OCR。
  - 判断方法：检查是否有可提取文字、字体是否嵌入、是否出现“(cid:123)”乱码。
  - 渲染 DPI：扫描页转图像通常用 200–300 DPI；过低识别率下降，过高耗时。

## 常见开源工具

| 工具                         | 特点                                  |
| -------------------------- | ----------------------------------- |
| MinerU                     | 流水线：版面 + 公式 + 表格，输出 Markdown，适合学术论文 |
| PP-StructureV3 / PaddleOCR | 百度出品，版面、表格、公式一整套，中文效果好              |
| Docling（IBM）               | 版面模型 + 表格结构，输出统一文档对象                |
| Marker                     | PDF 转 Markdown，速度快                  |
| Nougat                     | 学术论文端到端                             |
| Unstructured               | 多格式文档抽取框架，适合 RAG 管线                 |

表中为常用开源方案；评估时在自有文档上抽样对比。

## 质量评估

  - 文本：编辑距离 / 字符错误率（CER，见 [OCR
    Metrics](0190_ML_Tasks_Image_OCR_Metrics.md)）。
  - 表格：TEDS；公式：CDM；版面：mAP；阅读顺序：Kendall tau 或块级编辑距离。
  - 综合：OmniDocBench 等基准对整页解析质量评分。

## 工程建议

1.  分类处理文档类型：发票、合同、论文差异大，分别配置模型与后处理。
2.  缓存与并行：按页并行；版面与识别模型批量推理，模型部署可用 [OpenVINO](0185_Tools_OV.md) 加速。
3.  保留溯源：每个输出块附带页码与坐标，方便人工核对和引用。
4.  人工复核环节：对低置信度区域标记，进入校对。
5.  切分策略（用于 RAG）：按标题层级与段落切块，不要简单地按字数硬切，表格保留为整体。

## Reference

  - [MinerU](https://github.com/opendatalab/MinerU)
  - [Docling](https://github.com/docling-project/docling)
  - [PaddleOCR PP-Structure](https://github.com/PaddlePaddle/PaddleOCR)
  - [Blecher et al., Nougat](https://arxiv.org/abs/2308.13418)
