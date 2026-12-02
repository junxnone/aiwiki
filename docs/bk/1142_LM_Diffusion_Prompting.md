-----

| Title     | LM Diffusion Prompting                                 |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-02T12:26:34Z`                                 |
| Updated @ | `2026-12-02T12:26:34Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1142) |

-----

# 提示词与负向提示

文生图的提示词（Prompt）不是"写作文"，而是向模型描述**主体、风格、构图、光线、质量**的结构化表达。不同模型（SD1.5 / SDXL
/ SD3 / Flux / Midjourney）对提示的敏感度与写法差异很大。属于 [LM
RoadMap](0858_LM_RoadMap.md)，文本提示通用技巧见 [Prompt
工程基础](1063_LM_Prompt_Basics.md)。

## 提示词的结构

``` mermaid
flowchart LR
    A["主体（谁 / 什么）"] --> B["细节与属性（外观、服饰、表情、材质）"] --> C["场景与环境（地点、时间、天气）"] --> D["构图与镜头（视角、景别、焦段）"] --> E["光线与色彩（光源、氛围、色调）"] --> F["风格与媒介（摄影 / 油画 / 动漫 / 3D 渲染 / 艺术家风格）"] --> G["质量词与技术参数"]
```

图中：按"主体 → 细节 → 场景 → 构图 → 光线 → 风格 → 质量"的顺序组织，重要内容靠前。

| 要素          | 示例                                                                                            |
| ----------- | --------------------------------------------------------------------------------------------- |
| **主体**      | "an elderly fisherman"、"一只柴犬"                                                                 |
| **细节**      | "weathered face, wearing a yellow raincoat, holding a lantern"                                |
| **场景**      | "on a wooden pier at dawn, misty harbor"                                                      |
| **构图 / 镜头** | "close-up portrait"、"wide-angle shot"、"bird's-eye view"、"85mm lens, shallow depth of field"   |
| **光线**      | "golden hour"、"rim light"、"soft studio lighting"、"cinematic lighting"                         |
| **风格 / 媒介** | "film photography, Kodak Portra 400"、"watercolor"、"Studio Ghibli style"、"isometric 3D render" |
| **质量词**     | SD1.5 常用 "masterpiece, best quality, highly detailed"；新模型（Flux / SD3）基本不需要                    |

表中两列：要素、示例。

## 不同模型的写法差异

| 模型                                                        | 偏好                                                                             | 建议                                       |
| --------------------------------------------------------- | ------------------------------------------------------------------------------ | ---------------------------------------- |
| **SD1.5 / SD1.x 社区模型**                                    | **标签式（逗号分隔关键词）**，权重语法 `(word:1.3)`，需要质量词与负向提示                                  | 短、精炼；利用 LoRA 触发词；token 上限 77（超出会截断 / 分段） |
| **SDXL**                                                  | 标签 + 短句皆可，对自然语言理解更好；双编码器                                                       | 中等长度；负向提示仍有用                             |
| **SD3 / SD3.5**                                           | **自然语言完整句子**（T5）；对文字渲染、空间关系理解更强                                                | 描述性长句；负向提示作用较弱                           |
| **Flux**                                                  | **长自然语言描述**（T5-XXL），**无负向提示**（dev 无 CFG）                                       | 正向描述想要的，避免写"不要…"；可用 prompt 扩写            |
| **Midjourney / DALL·E 3 / GPT-Image / Imagen / Ideogram** | 自然语言，**内部会改写提示**；Midjourney 有参数（`--ar --stylize --chaos`）                      | 写清意图；利用官方风格参数                            |
| **动漫类（Pony / Illustrious / NoobAI）**                      | **Danbooru 标签**体系（如 `1girl, solo, long hair`），Pony 需要 `score_9, score_8_up` 前缀 | 严格按底模的标签规范                               |

表中三列：模型、偏好、建议。

## 权重与语法（SD 系 WebUI / ComfyUI）

| 语法                      | 含义                                                    |
| ----------------------- | ----------------------------------------------------- |
| `(word)`                | 权重 ×1.1；`((word))` ×1.21                              |
| `(word:1.4)`            | 指定权重 1.4（0.5–1.5 常用，过高易崩坏）                            |
| `[word]` / `(word:0.8)` | 降低权重                                                  |
| `[A:B:0.5]`             | **提示词调度**：前 50% 步用 A，后 50% 用 B                        |
| \`\[A                   | B\]\`                                                 |
| `BREAK`                 | 强制分块（避开 77 token 限制，A1111）                            |
| `<lora:name:0.8>`       | 加载 LoRA，见 [LoRA 在 SD 中的使用](1133_LM_Diffusion_LoRA.md) |
| `embedding:name`        | 调用 Textual Inversion 嵌入                               |
| `AND`                   | 组合式提示（Composable Diffusion）                           |

表中两列：语法、含义。这些语法由前端（A1111 / ComfyUI / Forge）解析，`diffusers` 需要借助 `compel`
/ `sd_embed` 库。

## 负向提示（Negative Prompt）

**作用**：告诉模型"不要什么"。机制上，它替换了 CFG 中的**无条件分支**：

$$
\\hat\\epsilon=\\epsilon\_\\theta(z\_t,c\_{\\text{neg}})+s,\\big(\\epsilon\_\\theta(z\_t,c\_{\\text{pos}})-\\epsilon\_\\theta(z\_t,c\_{\\text{neg}})\\big)
$$

其中：$c\_{\\text{pos}}$ 是正向提示条件；$c\_{\\text{neg}}$ 是负向提示条件（为空则退化为标准
CFG）；$s$ 是 CFG 尺度。生成方向 = **远离负向、靠近正向**。因此：

  - 负向提示依赖 **CFG**：蒸馏模型（LCM / Turbo / Lightning / Flux dev）CFG≈1
    或已蒸馏，**负向提示基本无效**；
  - 与 SD1.5 / SDXL 的"质量负向词"（`lowres, bad anatomy, bad hands, extra
    fingers, blurry, watermark, text`）配合使用；
  - SD3 / Flux 等新模型质量先验更强，**负向提示重要性下降**，过长负向词反而可能引入副作用。

### 写法建议

  - **针对性**：只写你真正遇到的问题（多余手指、水印、模糊、过饱和），不要堆砌几百个词的"万能负向"；
  - **与风格一致**：写实 / 动漫的负向词不同（动漫常加 `realistic, 3d`；写实加 `cartoon,
    illustration`）；
  - **使用负向嵌入**（EasyNegative、bad-hands）——体积小，社区常用；
  - **避免矛盾**：正负向出现相同词会互相抵消；
  - **不要在正向提示里写"no/not/without"**：扩散 / CLIP 编码对否定词不敏感，"no hat"
    可能反而生成帽子——把"帽子"放进负向，或用肯定描述替代（"bare head"）。

## 提示词技巧

1.  **具体胜于抽象**："a rusty red 1967 Ford Mustang on a desert road at
    sunset"优于"a nice car"；
2.  **重点靠前**：前面的 token 影响更大（SD 系尤甚）；
3.  **控制长度**：SD1.5 77 token 限制；多余内容被截断或稀释；
4.  **一个提示一个主题**，复杂场景多主体易**概念混淆（attribute binding）**（"红帽子蓝衬衫"被互换）→
    简化、使用区域提示 / Regional Prompter /
    布局控制（GLIGEN、ControlNet）、或用对属性绑定更强的 DiT 模型；
5.  **文字渲染**：SD3 / Flux / Ideogram / GPT-Image 较好；提示里用引号写出确切文字（`a sign
    that says "OPEN"`），文字要短；
6.  **宽高比与分辨率**：匹配模型训练尺寸（SDXL 1024² 附近；SD1.5 512²），否则构图重复 / 多头；
7.  **种子（Seed）**：固定种子便于对比提示改动的影响；一次只改一处；
8.  **风格参考**：优先用摄影 / 美术术语（"Rembrandt
    lighting"、"low-key"、"tilt-shift"）与媒介，慎用具体在世艺术家姓名（版权与伦理，见
    [版权与合规](1168_LM_Safety_Copyright.md)）；
9.  **LLM 辅助扩写**：用 LLM 把简短想法扩成详细提示（对 Flux / SD3 / Midjourney /
    视频模型尤其有效），见 [视频生成
    Sora](1131_LM_Diffusion_VideoGeneration.md)；
10. **迭代**：以小步调整 + 保存"提示—参数—种子—结果"记录，类似提示词工程的评测迭代，见
    [提示词评测与回归](1072_LM_Prompt_Evaluation.md)。

## 常用参数与提示的协同

  - **CFG 尺度**：提示越长 / 越具体可适当降低 CFG；过高导致过饱和，见 [SDXL 与
    SD3](1135_LM_Diffusion_SDXLSD3.md)；
  - **采样器 / 步数**影响细节与风格，见 [采样器与步数](1137_LM_Diffusion_Samplers.md)；
  - **Clip Skip**（SD1.5 动漫模型常设 2）：使用 CLIP 倒数第二层特征，影响风格化程度；
  - **高分辨率修复（Hires.fix）**：先低分辨率生成构图，再放大重绘，提示可略作调整，见
    [图像超分与修复](1139_LM_Diffusion_SuperResolution.md)。

## 安全与合规

  - 平台通常有**提示词过滤与输出审核**（NSFW、暴力、名人 / 受版权角色、真人肖像）；
  - **越狱 / 绕过过滤**（拼写变体、描述替代）是红队关注点，见
    [红队测试与越狱](1163_LM_Safety_RedTeam.md)、[内容安全与护栏](1164_LM_Safety_Guardrails.md)；
  - 商业使用需考虑生成内容的版权归属与标识要求，见 [合规与监管概览](1160_LM_Safety_Regulation.md)；
  - 不要生成真人未经同意的肖像 / 深度伪造，见 [生成内容检测](1144_LM_AIGC_Detection.md)。

## 示例

``` text
# SD1.5 / SDXL 标签式
正向：portrait of a young woman, freckles, natural makeup, short wavy hair, linen shirt, soft window light,
      35mm film photography, shallow depth of field, muted colors, highly detailed skin texture
负向：lowres, blurry, bad anatomy, extra fingers, deformed hands, watermark, text, oversaturated, cartoon

# Flux / SD3 自然语言式（无需负向）
A candid 35mm film photograph of a young woman with freckles and short wavy hair, wearing a linen shirt, lit by
soft window light from the left. Shallow depth of field, muted warm colors, subtle film grain. On the wall behind
her hangs a small sign that reads "STUDIO 7".
```

## Reference

  - [Prompt Engineering for Text-to-Image (Oppenlaender: A taxonomy of
    prompt modifiers)](https://arxiv.org/abs/2204.13988)
  - [Classifier-Free Diffusion
    Guidance](https://arxiv.org/abs/2207.12598)
  - [Optimizing Prompts for Text-to-Image Generation
    (Promptist)](https://arxiv.org/abs/2212.09611)
  - [Stable Diffusion Prompt Guide
    (stable-diffusion-art)](https://stable-diffusion-art.com/prompt-guide/)
  - [Prompting Flux (Black Forest Labs
    docs)](https://docs.bfl.ai/guides/prompting_guide_t2i_text)
  - [Compel (diffusers 提示权重库)](https://github.com/damian0815/compel)
