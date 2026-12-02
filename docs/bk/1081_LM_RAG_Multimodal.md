-----

| Title     | LM RAG Multimodal                                      |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-02T11:48:46Z`                                 |
| Updated @ | `2026-12-02T11:48:46Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1081) |

-----

# 多模态 RAG

很多知识藏在**图片、图表、截图、扫描件、幻灯片、视频、音频**里。纯文本 RAG 会丢失这些信息。**多模态 RAG**
让系统能检索并利用非文本内容回答问题。属于 [LM
RoadMap](0858_LM_RoadMap.md)，相关见 [文档与 OCR
理解](1123_LM_VLM_DocumentOCR.md)、[CLIP 对比学习](1115_LM_VLM_CLIP.md)。

## 三种主流架构

``` mermaid
flowchart TD
    A["多模态文档（图 / 表 / PDF / 视频）"] --> B{"方案"}
    B --> C["A 统一嵌入：图文同一向量空间（CLIP / SigLIP / ColPali）"]
    B --> D["B 转文本：先用 VLM / OCR / ASR 转成文字描述，再走文本 RAG"]
    B --> E["C 混合：文本向量检索 + 图像原件作为生成时的多模态上下文"]
    C --> R["检索 → 多模态 LLM 生成（图 + 文）"]
    D --> R
    E --> R
```

图中：三条路线在复杂度、效果与成本上各有取舍，实践中常混合使用。

### 方案 A：多模态嵌入（统一向量空间）

用 **CLIP / SigLIP / jina-clip / Cohere embed-v4 / Voyage-multimodal /
Nomic / ColPali** 把文本与图像映射到同一空间：

  - 查询（文本）可以直接检索图片；也可以图搜图、图搜文；
  - 检索后把**原始图片 + 文本**一起交给多模态 LLM（VLM）回答，见 [LM VLM](0506_LM_VLM.md)；
  - **ColPali / ColQwen**：把**整页文档截图**直接切成 patch，用 VLM 生成**多向量（late
    interaction）**，**免 OCR、免版面解析**，对含表格 / 图表 / 版式的 PDF 效果突出（ViDoRe
    基准），代价是存储与检索更重。

### 方案 B：转文本（Captioning / OCR / ASR）

| 模态       | 转换                           | 工具                                                                                 |
| -------- | ---------------------------- | ---------------------------------------------------------------------------------- |
| 图片 / 图表  | VLM 生成描述、提取数据、写出关键结论         | Qwen-VL、GPT-4o、Claude、Gemini，见 [Qwen-VL 与 InternVL](1119_LM_VLM_QwenVLInternVL.md) |
| 扫描件 / 截图 | OCR + 版面分析                   | PaddleOCR、Docling、MinerU、Tesseract，见 [文档与 OCR 理解](1123_LM_VLM_DocumentOCR.md)      |
| 表格       | 转 Markdown / HTML / CSV，附带摘要 | Unstructured、Docling                                                               |
| 公式       | 转 LaTeX                      | Nougat、Mathpix                                                                     |
| 视频       | 抽关键帧（描述）+ 语音转写 + 场景切分与时间戳    | Whisper + VLM，见 [视频理解](1118_LM_VLM_VideoUnderstanding.md)                          |
| 音频       | ASR 转写 + 说话人分离               | Whisper，见 [语音识别 ASR](1126_LM_Speech_ASR.md)                                        |

优点：**复用成熟文本 RAG
体系**（混合检索、重排、过滤），可解释、成本可控；缺点：转换**损失信息**（描述无法覆盖所有细节），描述质量依赖
VLM，索引成本高。

### 方案 C：混合（常见生产做法）

  - 文本块 + 图像描述（带 **图片 ID 链接**）一起索引；
  - 检索命中描述后，**取回原图**作为 VLM 的输入（既保真又可检索）；
  - 表格保留原始结构供数值推理。

## 索引流程示例

``` mermaid
flowchart LR
    D["PDF"] --> L["版面解析：文本块 / 图 / 表"] --> T["文本块：切分 + 嵌入"]
    L --> I["图 / 表：VLM 生成摘要，原件存对象存储"] --> E["摘要嵌入，元数据含原件 URL"]
    T --> V[("向量库")]
    E --> V
    V --> Q["查询：检索 Top-k（文本 + 摘要）"] --> G["VLM 生成：输入文本片段 + 原图 / 原表"]
```

图中：图表以摘要入索引，命中后回取原件给 VLM，兼顾检索效率与细节保真。

## 查询与生成

  - **文本查询**：最常见；检索文本片段与图像（摘要或多模态嵌入）；
  - **图片查询**（用户上传截图 / 照片）：用多模态嵌入图搜，或 VLM 先描述再检索；
  - **生成**：多模态 LLM 同时看文本与图像；注意**图像 token 消耗**（一张高分辨率图可能占数百到数千 token），见
    [高分辨率与动态分辨率](1120_LM_VLM_HighResolution.md)；
  - **引用**：返回图片 / 页码 / 时间戳供用户核验。

## 挑战与对策

| 挑战                               | 对策                                                                                 |
| -------------------------------- | ---------------------------------------------------------------------------------- |
| **图表数值读取不准**                     | 提取底层数据（表格 / CSV）；让 VLM 输出结构化数据；必要时用代码绘图反向验证                                        |
| **多页表格 / 跨页版面**                  | 版面解析合并；ColPali 整页检索                                                                |
| **检索评估困难**                       | 构建多模态评测集（问题 → 页 / 图），ViDoRe、MMDocIR、M3DocRAG，见 [RAG 评估](1076_LM_RAG_Evaluation.md) |
| **成本高（VLM 描述每张图）**               | 过滤装饰图 / logo，按需生成，缓存                                                               |
| **嵌入模型跨模态对齐弱**（细粒度 / 中文 / 文字密集图） | 文字密集图走 OCR 路线，纯视觉图走多模态嵌入                                                           |
| **延迟与存储**                        | 多向量索引大，用量化、池化（token pooling）                                                       |
| **安全**                           | 图像中的**隐藏注入文本**，见 [提示注入与防护](1066_LM_Prompt_Injection.md)；隐私（人脸、证件）                  |
| **视频长**                          | 分段 + 关键帧 + 转写，按时间戳检索                                                               |

表中两列：挑战、对策。

## 选型建议

| 场景                      | 建议                                |
| ----------------------- | --------------------------------- |
| **以文字为主的 PDF，少量图表**     | 版面解析 + 文本 RAG，图表转摘要 + 回取原图        |
| **版式复杂的报告 / 幻灯片 / 扫描件** | ColPali / ColQwen 或高质量 OCR + 版面解析 |
| **图片检索（产品图 / 素材）**      | SigLIP / CLIP 多模态嵌入               |
| **视频 / 会议录像**           | ASR + 关键帧描述，按时间戳索引                |
| **需要精确数值**              | 提取结构化数据，不要依赖视觉读数                  |

表中两列：场景、建议。

## Reference

  - [ColPali: Efficient Document Retrieval with Vision Language
    Models](https://arxiv.org/abs/2407.01449)
  - [CLIP](https://arxiv.org/abs/2103.00020) /
    [SigLIP](https://arxiv.org/abs/2303.15343)
  - [M3DocRAG](https://arxiv.org/abs/2411.04952)
  - [Docling](https://github.com/DS4SD/docling) /
    [MinerU](https://github.com/opendatalab/MinerU)
  - [Multimodal RAG Survey](https://arxiv.org/abs/2502.08826)
