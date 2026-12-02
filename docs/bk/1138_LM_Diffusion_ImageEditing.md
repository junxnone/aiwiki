-----

| Title     | LM Diffusion ImageEditing                              |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-02T12:26:20Z`                                 |
| Updated @ | `2026-12-02T12:26:20Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1138) |

-----

# 图像编辑 InstructPix2Pix

**图像编辑**让模型按指令修改已有图片：换背景、改风格、增删物体、改表情、调整属性——同时**保持其余内容不变**。属于 [LM
RoadMap](0858_LM_RoadMap.md)，基础见 [SDXL 与
SD3](1135_LM_Diffusion_SDXLSD3.md)，条件控制见
[ControlNet](1129_LM_Diffusion_ControlNet.md)。

## 编辑的难点

**一致性与可编辑性的矛盾**：改得太少没效果，改得太多破坏未编辑区域（身份、构图、背景）。需要**精确定位要改的区域与属性**。

## 技术路线

``` mermaid
flowchart TD
    A["编辑方法"] --> B["1 基于反演 + 提示控制（零训练）：DDIM Inversion + Prompt-to-Prompt / Null-text / MasaCtrl"]
    A --> C["2 局部重绘 Inpaint：掩码 + 提示词，只重画掩码区域"]
    A --> D["3 指令式编辑模型（训练）：InstructPix2Pix / MagicBrush / UltraEdit / Step1X-Edit / OmniGen"]
    A --> E["4 上下文 / 多模态大模型编辑：Flux Kontext / GPT-Image / Gemini 2.5 Flash Image / Qwen-Image-Edit"]
    A --> F["5 条件控制 + 重生成：ControlNet / IP-Adapter 保留结构或身份再生成"]
```

图中：从"零训练的技巧"到"专门训练的指令编辑模型"，再到新一代多模态模型的上下文编辑。

### 1\. 反演 + 注意力控制（零训练）

先把真实图 **反演（DDIM Inversion）**回噪声，再用新提示去噪；通过**操控交叉注意力图**保持结构：

  - **Prompt-to-Prompt**：替换 / 增删 / 重加权词语，把原提示的注意力图注入新提示的生成；
  - **Null-text Inversion**：优化无条件嵌入以提高反演保真；
  - **MasaCtrl / PnP（Plug-and-Play）/ Edit Friendly DDPM Inversion**；
  - 对一步 / 少步模型：**ReNoise、TurboEdit、InfEdit、FlowEdit**（流模型免反演编辑）；
  - 优点：免训练、灵活；缺点：对真实图反演易失真、需要调参、编辑能力有限。

### 2\. 局部重绘（Inpainting / Outpainting）

给定 **掩码**标出要改的区域，仅在该区域生成新内容并与周围融合：

$$ z\_{t-1}=m\\odot z^{\\text{gen}}*{t-1}+(1-m)\\odot
z^{\\text{orig}}*{t-1} $$

其中：$m$ 是掩码（1 为编辑区）；$z^{\\text{gen}}*{t-1}$
是模型去噪结果；$z^{\\text{orig}}*{t-1}$
是原图加噪到同一时间步的潜变量；每步用原图潜变量替换掩码外区域，保证背景不变（RePaint
思路）。专用 **Inpaint 模型**（SD Inpaint / SDXL Inpaint / Flux
Fill）额外输入掩码与被遮图作为条件通道，边缘融合更自然。

  - 掩码来源：手绘、**SAM / SAM2 分割**（点击选物体）、文本定位（Grounded-SAM、GroundingDINO +
    SAM）；
  - **扩图（Outpainting）**：把画布外扩，用 Inpaint 生成新区域；
  - 技巧：掩码适当膨胀 + 羽化、`inpaint only masked` 高分辨率细化、控制强度（denoising
    strength）。

### 3\. 指令式编辑：InstructPix2Pix

**InstructPix2Pix（Brooks et al.,
2023）**：用自然语言**指令**（"把他变成宇航员""让天空变成日落"）直接编辑图片，**无需掩码、无需描述目标图**。

训练数据**自动合成**：

1.  用 GPT-3 微调模型：给定图像描述，生成**编辑指令 + 编辑后描述**（如 "photograph of a girl
    riding a horse" → 指令 "have her ride a dragon" → "photograph of a
    girl riding a dragon"）；
2.  用 **Prompt-to-Prompt** 让 Stable Diffusion 根据"原描述 /
    编辑后描述"生成**结构一致的图像对**；
3.  过滤（CLIP 方向一致性等）；
4.  在 SD 上微调：UNet 输入**拼接原图潜变量**作为额外条件通道，条件为指令文本。

**双重 CFG**（文本指令引导 $s\_T$、图像一致性引导 $s\_I$）：

$$
\\hat\\epsilon=\\epsilon\_\\theta(z\_t,\\varnothing,\\varnothing)+s\_I\\big(\\epsilon\_\\theta(z\_t,c\_I,\\varnothing)-\\epsilon\_\\theta(z\_t,\\varnothing,\\varnothing)\\big)+s\_T\\big(\\epsilon\_\\theta(z\_t,c\_I,c\_T)-\\epsilon\_\\theta(z\_t,c\_I,\\varnothing)\\big)
$$

其中：$c\_I$ 是原图条件；$c\_T$ 是文本指令；$\\varnothing$ 是空条件；$s\_I$
越大越贴近原图（保持不变）；$s\_T$
越大越强执行指令。**两个旋钮分别控制"保留多少"与"改多少"**，典型
$s\_T\\approx7.5$、$s\_I\\approx1.5$。

局限：合成数据噪声大、复杂 / 局部精确编辑弱、手部 / 文字易崩；后续
**MagicBrush（人工标注）、HQ-Edit、UltraEdit、AnyEdit、SEED-Data-Edit、OmniEdit、GPT-Image-Edit-1.5M**
提升数据质量。

### 4\. 新一代：上下文编辑 / 多模态编辑模型

  - **FLUX.1 Kontext**：参考图 + 指令，保持角色 / 物体一致、支持多轮迭代编辑与文字修改，见 [DiT 与
    Flux](1130_LM_Diffusion_DiTFlux.md)；
  - **GPT-Image / ChatGPT 图像生成、Gemini 2.5 Flash Image（Nano
    Banana）、Seedream
    4、Qwen-Image-Edit、Step1X-Edit、HiDream-E1、BAGEL、OmniGen2**：多模态
    LLM + 扩散解码，**指令遵循强、可多图融合、能渲染文字**；
  - 特点：编辑成功率与一致性显著高于早期方案，成为主流选择。

### 5\. 条件控制 + 重生成

  - \*\*ControlNet（Canny / Depth / Pose）\*\*保留结构 + 新提示换风格 / 内容，见
    [ControlNet](1129_LM_Diffusion_ControlNet.md)；
  - **IP-Adapter / InstantID / PuLID** 保留身份 / 风格，见
    [IP-Adapter](1134_LM_Diffusion_IPAdapter.md)；
  - **图生图（img2img）**：加噪到某强度再去噪，强度控制改动幅度；
  - **LoRA** 注入特定编辑能力（如特定风格转换）。

## 方法对比

| 方法                    | 是否训练          | 精确度      | 一致性     | 易用性         | 适用              |
| --------------------- | ------------- | -------- | ------- | ----------- | --------------- |
| **img2img**           | 否             | 低        | 中       | 高           | 整体风格化           |
| **Inpaint**           | 否（用专用模型）      | **局部精确** | 区域外完全保留 | 高（需掩码）      | 增删替换、局部修改       |
| **P2P / 反演**          | 否             | 中        | 中       | 低           | 研究 / 精细属性替换     |
| **InstructPix2Pix 类** | 是             | 中        | 中       | **高（只需指令）** | 一般指令编辑          |
| **Kontext / 多模态编辑模型** | 是             | **高**    | **高**   | 高           | 当前首选，复杂指令、文字、多轮 |
| **ControlNet 重生成**    | 是（ControlNet） | 结构精确     | 外观可变    | 中           | 结构保持式再创作        |

表中六列：方法、是否训练、精确度、一致性、易用性、适用。

## 实践

``` python
import torch
from diffusers import StableDiffusionInstructPix2PixPipeline, FluxKontextPipeline
# 1) InstructPix2Pix
pipe = StableDiffusionInstructPix2PixPipeline.from_pretrained("timbrooks/instruct-pix2pix", torch_dtype=torch.float16).to("cuda")
out = pipe("make it a snowy winter scene", image=img, num_inference_steps=20, guidance_scale=7.5, image_guidance_scale=1.5).images[0]
# 2) Flux Kontext（指令式上下文编辑）
kontext = FluxKontextPipeline.from_pretrained("black-forest-labs/FLUX.1-Kontext-dev", torch_dtype=torch.bfloat16).to("cuda")
out = kontext(image=img, prompt="Change the car color to red, keep everything else unchanged", guidance_scale=2.5).images[0]
```

建议：

1.  **指令要具体、单一**："把外套换成红色皮夹克，保持人物面部与背景不变"优于"改一下衣服"；
2.  复杂修改**分步进行**（多轮），每步检查；
3.  **掩码 + 局部重绘**对"只改这里"最可靠，掩码适当扩大并羽化；
4.  需要**严格保持**的区域：用掩码合成回原图（编辑后与原图按掩码融合），避免 VAE 代际损失，见 [VAE 与 Latent
    压缩](1136_LM_Diffusion_VAE.md)；
5.  人脸编辑注意身份保持（IP-Adapter / InstantID / Kontext）；
6.  评测前准备**编辑前后对比**与一致性检查。

## 评估

  - **指令遵循**：CLIP 方向相似度（CLIP-dir）、**VLM 评审（GPT-4V / Gemini）**、人评；
  - **一致性**：与原图的 LPIPS / DINO / CLIP-I 相似度（未编辑区域）；
  - **综合基准**：**EditBench、MagicBrush 测试集、Emu
    Edit、PIE-Bench、ImgEdit-Bench、GEdit-Bench、KRIS-Bench（知识推理编辑）**；
  - 权衡：**遵循指令 ↔ 保持原图**，常画 Pareto 曲线。

## 风险与伦理

  - **虚假信息 / 深度伪造 / 非自愿内容**：编辑真人照片（换脸、去衣）极易滥用 →
    平台审核、拒绝敏感编辑、**水印与来源标识（C2PA）**，见
    [水印与生成内容检测](1167_LM_Safety_Watermark.md)、[生成内容检测](1144_LM_AIGC_Detection.md)；
  - **版权**：编辑受版权保护的图像，见 [版权与合规](1168_LM_Safety_Copyright.md)；
  - **隐私**：上传的私人照片处理与保留；
  - **无障碍与创意工作流**：与人工后期协作，保留可追溯编辑历史。

## Reference

  - [InstructPix2Pix](https://arxiv.org/abs/2211.09800)
  - [Prompt-to-Prompt](https://arxiv.org/abs/2208.01626)
  - [MagicBrush](https://arxiv.org/abs/2306.10012)
  - [FLUX.1 Kontext](https://arxiv.org/abs/2506.15742)
  - [RePaint](https://arxiv.org/abs/2201.09865)
  - [Diffusion Model-Based Image Editing: A
    Survey](https://arxiv.org/abs/2402.17525)
  - [Grounded-SAM](https://github.com/IDEA-Research/Grounded-Segment-Anything)
