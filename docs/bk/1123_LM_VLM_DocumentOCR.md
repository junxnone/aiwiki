-----

| Title     | LM VLM DocumentOCR                                     |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-02T12:13:14Z`                                 |
| Updated @ | `2026-12-02T12:13:14Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1123) |

-----

# 文档与 OCR 理解

文档（PDF、扫描件、发票、合同、论文、幻灯片、表格）是企业最重要的数据形态。让模型**读懂文档**——文字、版面、表格、公式、图表——是
RAG、信息抽取、自动化流程的前提。属于 [LM RoadMap](0858_LM_RoadMap.md)，应用见
[文档处理与摘要](1105_LM_App_Summarization.md)。

## 两条技术路线

``` mermaid
flowchart TD
    D["文档图像 / PDF"] --> A["路线 A：流水线（OCR + 版面 + 表格 + 阅读顺序 → 结构化文本 → LLM）"]
    D --> B["路线 B：端到端 VLM（直接看图输出 Markdown / JSON / 答案）"]
    A --> O["结构化输出"]
    B --> O
```

图中：传统流水线可控可解释；端到端 VLM 简洁灵活、近年进步迅速，二者常结合使用。

| 维度                  | 流水线（OCR + 版面）                          | 端到端 VLM              |
| ------------------- | -------------------------------------- | -------------------- |
| 组成                  | 版面检测 → OCR → 表格结构识别 → 公式识别 → 阅读顺序 → 拼装 | 单个多模态模型              |
| **可控性 / 可调试**       | 高，每步可替换、可评估                            | 低，黑盒                 |
| **精度（常规文档）**        | 高、稳定                                   | 新一代 VLM 已追平甚至超越      |
| **复杂版面 / 手写 / 艺术字** | 各模块易级联出错                               | 更鲁棒、理解上下文            |
| **速度 / 成本**         | 快、便宜（小模型 / CPU）                        | 慢、贵（GPU，视觉 token 多）  |
| **幻觉风险**            | 低（只识别不生成）                              | **有**（可能"脑补"文字 / 数字） |
| **坐标 / 溯源**         | 天然有框坐标                                 | 需要模型输出 grounding     |

表中三列：维度、流水线、端到端 VLM。

## 流水线路线

### 组件

| 组件                 | 做什么                              | 工具                                                                           |
| ------------------ | -------------------------------- | ---------------------------------------------------------------------------- |
| **预处理**            | 去噪、纠偏（deskew）、二值化、透视矫正、增强        | OpenCV                                                                       |
| **版面分析（Layout）**   | 检测标题 / 段落 / 表格 / 图 / 公式 / 页眉页脚区域 | **DocLayout-YOLO、PP-StructureV3 / PP-DocLayout、LayoutLMv3、Surya、Detectron2** |
| **OCR（文字检测 + 识别）** | 文本行检测 + 识别                       | **PaddleOCR（PP-OCRv5）**、EasyOCR、Tesseract、RapidOCR、TrOCR、Surya               |
| **表格结构识别（TSR）**    | 还原行列、合并单元格，输出 HTML / Markdown    | TableFormer、SLANet、Table Transformer、RapidTable                              |
| **公式识别**           | 图像 → LaTeX                       | **UniMERNet、Nougat、Pix2Text、MinerU 公式模块**                                    |
| **阅读顺序**           | 多栏 / 跨页文本的正确顺序                   | LayoutReader 等                                                               |
| **图表 / 图片理解**      | 生成描述 / 提取数据                      | VLM，见 [LM VLM](0506_LM_VLM.md)                                               |

表中三列：组件、做什么、工具。

### 开源文档解析套件

  - **MinerU**（OpenDataLab）：PDF → Markdown / JSON，含版面、公式、表格、阅读顺序；
  - **Docling**（IBM）：文档转换，统一表示，表格 / 版面强；
  - **PaddleOCR / PP-StructureV3**：OCR + 版面 + 表格 + 公式一体；
  - **Marker**、**Unstructured**、**LlamaParse（商业）**、**Mistral
    OCR（API）**、各云厂商（Azure Document Intelligence、AWS
    Textract、Google Document AI、阿里 / 腾讯 / 百度 OCR）。

## 端到端 / OCR 专用 VLM

| 模型                                                  | 特点                                                                     |
| --------------------------------------------------- | ---------------------------------------------------------------------- |
| **Nougat（Meta）**                                    | 学术 PDF → Markdown（含公式）                                                 |
| **Donut / Pix2Struct / Dessurt**                    | OCR-free 文档理解先驱                                                        |
| **GOT-OCR 2.0**                                     | 统一 OCR（文字 / 公式 / 表格 / 图表 / 乐谱）                                         |
| **olmOCR（AI2）、dots.ocr、MonkeyOCR、Mistral OCR**      | 针对 PDF 解析优化的 VLM                                                       |
| **DeepSeek-OCR**                                    | 用**光学压缩**（图像 token 少于文本 token）做上下文压缩 / OCR                             |
| **通用 VLM：Qwen2.5-VL、InternVL、GPT-4o、Gemini、Claude** | 强 OCR / 文档 QA 能力，见 [Qwen-VL 与 InternVL](1119_LM_VLM_QwenVLInternVL.md) |
| **ColPali / ColQwen（检索）**                           | **整页截图直接检索**，免 OCR，见 [多模态 RAG](1081_LM_RAG_Multimodal.md)              |

表中两列：模型、特点。

## 文档理解的任务与基准

| 任务          | 基准                                                   |
| ----------- | ---------------------------------------------------- |
| 文档 VQA      | **DocVQA、InfographicVQA、SlideVQA、MP-DocVQA**         |
| 文字识别        | **OCRBench / OCRBench v2、TextVQA、ST-VQA**            |
| 版面分析        | PubLayNet、DocLayNet                                  |
| 表格          | PubTabNet、FinTabNet、TabRecSet                        |
| 图表          | **ChartQA、ChartQAPro、CharXiv**、PlotQA                |
| 信息抽取        | FUNSD、CORD、SROIE、Kleister                            |
| **端到端文档解析** | **OmniDocBench**（版面 / 表格 / 公式 / 文字综合评测）、olmOCR-Bench |
| 长文档         | MMLongBench-Doc、LongDocURL                           |

表中两列：任务、基准。见 [多模态评测](1125_LM_VLM_Benchmarks.md)。

## 挑战

| 挑战                         | 对策                                                 |
| -------------------------- | -------------------------------------------------- |
| **复杂表格**（跨页、合并单元格、无边框）     | 专用 TSR + 表格转 HTML；整页 VLM 校正；人工抽检                   |
| **多栏 / 阅读顺序错乱**            | 版面模型 + 阅读顺序模型                                      |
| **公式 / 化学式 / 乐谱**          | 专用识别模型                                             |
| **手写体、低质量扫描、倾斜 / 阴影**      | 预处理增强、VLM 或手写专用模型                                  |
| **小字 / 高密度文字**             | 高分辨率，见 [高分辨率与动态分辨率](1120_LM_VLM_HighResolution.md) |
| **多语言 / 竖排 / 繁体 / 少数民族文字** | 选择多语种模型（PaddleOCR 支持 100+ 语种）                      |
| **图表数值提取**                 | 提取底层数据；VLM 输出结构化后用代码验证                             |
| **VLM 幻觉文字 / 数字**          | 与 OCR 结果交叉校验；对数字字段做规则校验；关键字段人工复核                   |
| **页眉页脚 / 水印干扰**            | 版面过滤                                               |
| **成本与吞吐（海量文档）**            | 小模型 OCR 做主力，VLM 仅处理疑难页（级联）                         |

表中两列：挑战、对策。

## 在 RAG 与抽取中的最佳实践

1.  **先解析、后切分**：把文档转成带层级的 **Markdown**（保留标题 / 表格 / 列表），再按结构切分，见 [文档切分与
    Embedding](1073_LM_RAG_Chunking.md)；
2.  表格以 **Markdown / HTML** 形式保留，并附**表格摘要**用于检索；
3.  图片 / 图表生成描述并与来源关联，见 [多模态 RAG](1081_LM_RAG_Multimodal.md)；
4.  保留**页码与坐标**，回答可溯源（高亮原文位置）；
5.  **混合级联**：常规页走 OCR 流水线，复杂页 / 低置信度页交给 VLM；
6.  关键字段（金额、日期、账号）做**格式与交叉校验**，见 [输出格式 JSON
    与结构化](1068_LM_Prompt_StructuredOutput.md)；
7.  建立**解析质量评测集**（抽样标注），持续监控，见 [测试与持续评估](1113_LM_App_ContinuousEval.md)；
8.  敏感文档（证件、病历、合同）用私有部署，见 [私有化部署方案](1050_LM_Deploy_OnPremise.md)。

## Reference

  - [LayoutLMv3](https://arxiv.org/abs/2204.08387)
  - [Donut: OCR-free Document Understanding
    Transformer](https://arxiv.org/abs/2111.15664)
  - [GOT-OCR 2.0](https://arxiv.org/abs/2409.01704)
  - [OmniDocBench](https://arxiv.org/abs/2412.07626)
  - [MinerU](https://github.com/opendatalab/MinerU) /
    [Docling](https://github.com/DS4SD/docling) /
    [PaddleOCR](https://github.com/PaddlePaddle/PaddleOCR)
  - [olmOCR](https://arxiv.org/abs/2502.18443)
  - [DeepSeek-OCR](https://arxiv.org/abs/2510.18234)
