-----

| Title     | LM VLM PretrainData                                    |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-02T12:13:07Z`                                 |
| Updated @ | `2026-12-02T12:13:07Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1121) |

-----

# 多模态预训练数据

VLM 的能力上限由数据决定。多模态数据不仅要**规模大**，还要**质量高、类型丰富**：图文对、图文交错文档、OCR /
文档、图表、视频、grounding、合成指令……属于 [LM
RoadMap](0858_LM_RoadMap.md)，文本数据对照见
[数据清洗与去重](0921_LM_Train_DataCleaning.md)。

## 数据类型

| 类型                      | 说明                   | 代表数据集 / 来源                                                                                                    |
| ----------------------- | -------------------- | ------------------------------------------------------------------------------------------------------------- |
| **图文对（Caption）**        | 图像 + 一句 / 一段描述，用于对齐  | LAION-400M/5B、COYO-700M、CC3M/12M、DataComp、**MetaCLIP**、Wukong（中文）、**ShareGPT4V / ALLaVA / DenseFusion**（详细描述） |
| **图文交错文档（Interleaved）** | 网页 / 文档中图文混排，保留顺序    | **OBELICS**、MMC4、OmniCorpus、**MINT-1T**、网页 / PDF / 论文 / 书籍                                                    |
| **OCR / 文档 / 截图**       | 文字识别、文档理解、网页截图转 HTML | SynthDoG、WebSight、Docmatix、DocVQA、SlideVQA、arXiv / 教材 PDF 渲染                                                  |
| **图表 / 数学视觉 / 科学**      | 图表问答、几何、公式、科学图示      | ChartQA、PlotQA、MathVista 相关、Geometry3K、MathV360K、AI2D                                                         |
| **VQA / 指令数据**          | 问答、推理、多轮对话           | VQAv2、GQA、OK-VQA、LLaVA-Instruct、The Cauldron、**LLaVA-OneVision-Data**                                         |
| **Grounding / 定位**      | 图像区域—文本对应            | RefCOCO、Visual Genome、GRIT、Objects365、Open Images                                                             |
| **视频—文本**               | 视频描述、问答、时序标注         | WebVid、Panda-70M、InternVid、HowTo100M、ActivityNet、LLaVA-Video-178K                                             |
| **纯文本**                 | 保持语言能力               | 高质量文本语料 / 指令，见 [数据混合与领域适配](0965_LM_FT_DomainAdaptation.md)                                                    |
| **GUI / Agent**         | 屏幕截图 + 动作轨迹          | AITW、Mind2Web、OS-Atlas、UI-TARS 数据                                                                             |

表中三列：类型、说明、代表数据集 / 来源。

## 构建流程

``` mermaid
flowchart LR
    A["原始来源：Common Crawl 图文、PDF、书籍、视频、授权数据"] --> B["解析：图片提取、版面分析、OCR、视频抽帧"] --> C["过滤：分辨率、NSFW、水印、重复、语言、CLIP 相似度"] --> D["再标注：用强 VLM 重写 / 生成详细描述与指令"] --> E["去重与去污染"] --> F["配比与课程"] --> G["训练"]
```

图中：原始网络数据噪声大，必须经过解析、过滤、重新标注、去重与配比，才能成为高质量训练数据。

### 1\. 过滤

  - **基础过滤**：最小分辨率 / 宽高比、文件损坏、NSFW / 暴力、水印、广告、低信息图（纯色、图标）；
  - **图文相关性**：**CLIPScore / SigLIP 相似度**阈值（LAION 过滤到 5B）；MetaCLIP
    用元数据平衡；
  - **文本质量**：语言识别、长度、乱码 / 模板化文本（"Stock photo"）、重复；
  - **美学 / 质量打分**；
  - **有害与隐私**：人脸、车牌、PII、CSAM（LAION 曾因检出违规内容下架后重新清洗，见
    [隐私与数据泄露](1165_LM_Safety_Privacy.md)）；
  - DataComp 工作表明：**更严格的过滤 + 较小数据常优于更大但噪声多的数据**。

### 2\. 重新标注（Recaptioning）——最有效的杠杆

网络 alt-text 往往简短、不准、与图无关。**用强 VLM 生成详细、准确的描述**显著提升模型：

  - DALL·E 3 / ShareGPT4V / ALLaVA / PixelProse / DenseFusion /
    CapsFusion：详细 caption 提升文生图与 VLM；
  - 混合**原始文本 + 合成 caption**（保持多样性，防止过拟合到某个模型风格）；
  - 对 OCR / 文档：用渲染合成（给定文本 / HTML 渲染成图，**天然有精确标注**）；
  - **指令数据合成**：以 caption / 标注 / 框为输入，用 LLM 生成问答与推理（LLaVA 方法），见 [LLaVA
    类架构](1117_LM_VLM_LLaVA.md)；
  - 风险：合成数据继承生成模型的**幻觉与偏见**，需抽检、一致性过滤、多模型交叉。

### 3\. 去重与去污染

  - 图像近重复（感知哈希 pHash、CLIP 嵌入近邻 SemDeDup）、文本去重；
  - **与评测集去污染**：避免基准泄漏（MMMU、MathVista、DocVQA 等的图像 / 题目被收进训练集），见
    [评测集污染](1153_LM_Eval_Contamination.md)；
  - 去重可显著提升效率（同样训练预算下性能更好）。

### 4\. 配比与课程

| 阶段                   | 典型数据                                             | 目标                                                     |
| -------------------- | ------------------------------------------------ | ------------------------------------------------------ |
| **对齐（Stage 1）**      | 图文对（高质量 caption，数十万–数百万）                         | 训练连接器，见 [视觉编码器与投影层](1116_LM_VLM_VisionEncoder.md)      |
| **预训练（Stage 1.5/2）** | 大规模图文对 + **交错文档** + OCR + 知识 + 纯文本（数亿–数千亿 token） | 注入视觉知识与长上下文多模态能力                                       |
| **指令微调（SFT）**        | 高质量多任务指令（几十万–数百万）                                | 对话与任务能力，见 [多模态对齐与指令](1122_LM_VLM_InstructionTuning.md) |
| **偏好 / RL**          | 偏好对、可验证任务                                        | 降幻觉、提升推理                                               |

表中三列：阶段、典型数据、目标。

**MM1 的关键发现**：预训练中混合 **交错数据（≈45%）+ 图文对（≈45%）+ 纯文本（≈10%）**，能同时获得强少样本 /
上下文学习能力与不退化的语言能力；**图像分辨率与图像编码器预训练质量**对结果影响很大，连接器类型影响较小。

### 5\. 视频与多图

  - 抽帧策略与 fps，字幕（ASR）+ 视觉描述融合；
  - 视频 caption 重新标注（Panda-70M 用多模型 + 教师选优）；
  - 长视频、多图交错需要更长上下文训练，见 [视频理解](1118_LM_VLM_VideoUnderstanding.md)。

## 数据规模与质量的经验

  - **质量 \> 数量**：精选的数百万图文 + 详细重写 caption 能匹敌数十亿噪声数据；
  - **多样性**：覆盖自然图、文档、图表、截图、示意图、屏幕、艺术、医学 / 遥感（视需求）；
  - **语言覆盖**：多语言图文（中文数据如 Wukong、Zero、悟道），避免英语中心；
  - **文字密集数据**不足是 OCR 弱的主因，需要专门合成与采集；
  - **长尾**：稀有概念（物种、地标）可用知识库实体对齐。

## 合规与伦理

  - **版权与授权**：网页图片的版权争议，优先授权 / 合规数据集（Common Pool、Public Domain 12M、Getty
    授权）；遵守 robots / 退出机制，见 [版权与合规](1168_LM_Safety_Copyright.md)；
  - **隐私**：人脸 / 个人信息过滤与匿名化；
  - **偏见**：数据中的性别 / 种族 / 地域偏差会被放大，需审计，见
    [偏见与公平性](1166_LM_Safety_Bias.md)；
  - **有害内容**：严格过滤；
  - **数据文档**：Datasheet / 数据卡，记录来源与处理。

## Reference

  - [LAION-5B](https://arxiv.org/abs/2210.08402)
  - [DataComp](https://arxiv.org/abs/2304.14108)
  - [OBELICS](https://arxiv.org/abs/2306.16527)
  - [MM1](https://arxiv.org/abs/2403.09611)
  - [ShareGPT4V](https://arxiv.org/abs/2311.12793)
  - [Cauldron / Idefics2: What matters when building vision-language
    models?](https://arxiv.org/abs/2405.02246)
  - [Improving Image Generation with Better Captions
    (DALL·E 3)](https://cdn.openai.com/papers/dall-e-3.pdf)
