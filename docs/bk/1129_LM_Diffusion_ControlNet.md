-----

| Title     | LM Diffusion ControlNet                                |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-02T12:19:33Z`                                 |
| Updated @ | `2026-12-02T12:19:33Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1129) |

-----

# ControlNet

文生图模型靠文字描述难以精确控制**构图、姿态、边缘、深度**。**ControlNet**（Zhang et al.,
2023）给预训练扩散模型加一条**可训练的条件分支**，让生成严格遵循额外的**空间条件图**（边缘、姿态、深度、分割……），同时不破坏原模型能力。属于
[LM RoadMap](0858_LM_RoadMap.md)，基础见 [LM VLM
StableDiffusion](0402_LM_VLM_StableDiffusion.md)、[Stable Diffusion
算法](0445_LM_VLM_StableDiffusion_Algos.md)。

## 结构

``` mermaid
flowchart LR
    C["条件图（Canny / 姿态 / 深度）"] --> Z["零卷积 + 条件编码"] --> TC["可训练副本：SD 编码器的拷贝"]
    X["噪声潜变量 + 文本条件"] --> L["锁定的 SD UNet（原权重冻结）"]
    TC -- "零卷积后逐层相加" --> L
    L --> O["去噪输出"]
```

图中：把 SD UNet 的**编码器部分复制一份作为可训练副本**，用条件图驱动；其输出经**零卷积**逐层加到锁定的原 UNet
上。原权重冻结，保留预训练质量。

**零卷积（Zero Convolution）**：权重与偏置初始化为 0 的 $1\\times1$ 卷积。训练开始时 ControlNet
分支输出为 0，**不干扰原模型**；随训练逐渐学习到非零。形式：

$$
y\_c=\\mathcal{F}(x;\\Theta)+\\mathcal{Z}\\Big(\\mathcal{F}\\big(x+\\mathcal{Z}(c;\\Theta\_{z1});\\Theta\_c\\big);\\Theta\_{z2}\\Big)
$$

其中：$\\mathcal{F}(\\cdot;\\Theta)$ 是锁定的原网络块；$\\Theta\_c$ 是可训练副本参数；$c$
是条件图；$\\mathcal{Z}$ 是零卷积；$\\Theta\_{z1},\\Theta\_{z2}$ 是其参数。初始时
$\\mathcal{Z}$ 输出为 0，故 $y\_c=\\mathcal{F}(x;\\Theta)$，与原模型完全一致。

## 常见条件类型

| 条件                                       | 预处理器                          | 控制什么         | 典型用途                                                        |
| ---------------------------------------- | ----------------------------- | ------------ | ----------------------------------------------------------- |
| **Canny 边缘**                             | Canny                         | 轮廓线条         | 线稿上色、保持形状重绘                                                 |
| **HED / Softedge / Lineart / Scribble**  | HED、PidiNet、线稿提取              | 柔和边缘 / 草图    | 草图成图、手绘                                                     |
| **Depth（深度）**                            | MiDaS、Depth-Anything、ZoeDepth | 空间远近与布局      | 场景重构、换风格保形                                                  |
| **OpenPose（人体姿态）**                       | OpenPose / DWPose             | 人体骨架 / 手 / 脸 | 指定姿势的人物                                                     |
| **Normal Map**                           | BAE / 估计                      | 表面朝向         | 立体感 / 打光                                                    |
| **Segmentation（分割）**                     | UPerNet / OneFormer           | 区域语义布局       | 布局到图                                                        |
| **MLSD**                                 | 直线检测                          | 建筑 / 室内直线结构  | 建筑设计                                                        |
| **Tile**                                 | 低分辨率图                         | 细节增强         | 超分 / 放大细化，见 [图像超分与修复](1139_LM_Diffusion_SuperResolution.md) |
| **Inpaint**                              | 掩码 + 原图                       | 局部重绘         | 编辑                                                          |
| **Shuffle / Reference / IP-Adapter（相关）** | 参考图                           | 风格 / 内容参考    | 见 [IP-Adapter](1134_LM_Diffusion_IPAdapter.md)              |

表中四列：条件、预处理器、控制什么、典型用途。

## 使用

``` python
import torch
from diffusers import StableDiffusionControlNetPipeline, ControlNetModel, UniPCMultistepScheduler
from controlnet_aux import OpenposeDetector
pose = OpenposeDetector.from_pretrained("lllyasviel/Annotators")(ref_image)                # 提取姿态图
controlnet = ControlNetModel.from_pretrained("lllyasviel/control_v11p_sd15_openpose", torch_dtype=torch.float16)
pipe = StableDiffusionControlNetPipeline.from_pretrained("runwayml/stable-diffusion-v1-5", controlnet=controlnet, torch_dtype=torch.float16).to("cuda")
pipe.scheduler = UniPCMultistepScheduler.from_config(pipe.scheduler.config)
img = pipe("a girl in a red dress, studio lighting, best quality", image=pose, num_inference_steps=25,
           controlnet_conditioning_scale=0.9, control_guidance_start=0.0, control_guidance_end=0.8).images[0]
```

关键参数：

  - `controlnet_conditioning_scale`（条件强度，0.6–1.2）：过大导致僵硬 / 过拟合条件，过小控制失效；
  - `control_guidance_start / end`：只在去噪的某一段时间步施加控制（如前 80%），后段留给模型自由细化细节；
  - **Guess Mode**：不给文本提示也能依条件生成；
  - **多 ControlNet 组合**（Multi-ControlNet）：同时用姿态 + 深度 + 边缘，各自设权重。

## 变体与生态

| 方案                                                                    | 说明                                                                                                  |
| --------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- |
| **ControlNet 1.1**                                                    | 一批更稳定的 SD1.5 条件模型                                                                                   |
| **SDXL ControlNet / T2I-Adapter**                                     | **T2I-Adapter** 更轻量（\~77M），只在输入端注入特征，推理开销小                                                          |
| **ControlNeXt / ControlNet-XS / Control-LoRA**                        | 进一步压缩参数（Control-LoRA 以 LoRA 形式提供条件）                                                                 |
| **Uni-ControlNet、UniControl、ControlNet++**                            | 统一多条件、提升一致性（循环一致性奖励）                                                                                |
| **FLUX / SD3 ControlNet / Flux Tools（Canny、Depth、Fill、Redux）**        | DiT 模型的控制方案，见 [DiT 与 Flux](1130_LM_Diffusion_DiTFlux.md)、[SDXL 与 SD3](1135_LM_Diffusion_SDXLSD3.md) |
| **IP-Adapter / InstantID / PuLID**                                    | 图像提示 / 人脸身份保持（互补）                                                                                   |
| **AnimateDiff + ControlNet**                                          | 视频生成的结构控制，见 [视频生成 Sora](1131_LM_Diffusion_VideoGeneration.md)                                       |
| **OmniControl / UniCombine / In-Context LoRA（Ostris / Flux Kontext）** | 新一代更通用的条件控制与编辑                                                                                      |

表中两列：方案、说明。

## 训练自己的 ControlNet

1.  **数据**：成对数据（目标图 $x$、条件图 $c$、文本 $y$）——条件图常用**预处理器自动从目标图生成**（Canny /
    深度），所以只需大量高质量图片；
2.  **流程**：复制 SD UNet 编码器 → 加零卷积 → 冻结原 UNet，只训练副本与零卷积 → 标准扩散损失，见
    [训练自己的扩散模型](1143_LM_Diffusion_TrainOwn.md)；
3.  **算力**：50k 图、单卡 24GB 可训练（SD1.5），数小时到一天；
4.  **"突然收敛"现象**：训练中某一刻模型突然学会遵循条件（此前几乎无效），属正常；
5.  数据质量与**条件图一致性**是关键。

## 实践建议与问题

1.  条件图**分辨率要与生成分辨率匹配**，并保持宽高比；
2.  提示词描述**内容与风格**，条件图提供**结构**，避免提示与条件矛盾；
3.  人物手部 / 复杂姿态：OpenPose + Depth 组合，或 DWPose；
4.  结果"僵硬"：降低强度或缩短控制区间；
5.  与 LoRA / IP-Adapter 组合时注意权重相互影响，见 [LoRA 在 SD
    中的使用](1133_LM_Diffusion_LoRA.md)；
6.  显存：每个 ControlNet 约增加 1.4GB（SD1.5 fp16），多个叠加需注意；可用 T2I-Adapter 或
    Control-LoRA；
7.  商用：核对各 ControlNet / 预处理器的许可证。

## Reference

  - [Adding Conditional Control to Text-to-Image Diffusion Models
    (ControlNet)](https://arxiv.org/abs/2302.05543)
  - [T2I-Adapter](https://arxiv.org/abs/2302.08453)
  - [ControlNet++](https://arxiv.org/abs/2404.07987)
  - [lllyasviel/ControlNet](https://github.com/lllyasviel/ControlNet)
  - [Diffusers:
    ControlNet](https://huggingface.co/docs/diffusers/using-diffusers/controlnet)
