-----

| Title     | LM Diffusion Video                                     |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-07T14:42:13Z`                                 |
| Updated @ | `2026-12-07T15:01:16Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1739) |

-----

# 视频扩散模型

视频扩散模型把图像扩散模型扩展到时间维度，生成时间连贯的视频，包括文生视频（T2V）、图生视频（I2V）、视频编辑。图像扩散基础见
[Diffusion Model](0512_x_DM.md)、[Stable
Diffusion](0402_LM_VLM_StableDiffusion.md)、[Latent
Space](0455_LM_VLM_LatentSpace.md)。

## 与图像扩散的区别

| 方面   | 图像                    | 视频                                     |
| ---- | --------------------- | -------------------------------------- |
| 数据维度 | $H\\times W\\times C$ | $T\\times H\\times W\\times C$，数据量成倍增长 |
| 一致性  | 单帧质量                  | 还需时间一致（物体身份、运动连续、无闪烁）                  |
| 计算   | 较小                    | 极大，训练与采样都昂贵                            |
| 数据   | 图文对丰富                 | 高质量视频文本对稀缺，需要字幕与过滤                     |

表中说明视频生成的额外挑战：时间一致性与计算量。

## 基本框架

``` mermaid
flowchart LR
    V[视频 T 帧] --> E["视频 VAE 编码: 时空压缩"]
    E --> Z["潜变量 z (t' x h' x w')"]
    Z --> D["加噪与去噪: DiT / 3D-UNet"]
    TXT[文本] --> TE[文本编码器] --> D
    D --> Z2[去噪后的潜变量]
    Z2 --> DEC[VAE 解码]
    DEC --> OUT[生成视频]
```

图中：视频先由 VAE 压缩到潜空间（时间和空间均下采样，如时间 4 倍、空间 8
倍），在潜空间中做扩散去噪，最后解码回像素。潜空间降低了计算量，见
[VAE](1136_LM_Diffusion_VAE.md)。

扩散训练目标与图像相同，对噪声预测：

$$ \\mathcal L=\\mathbb
E\_{z\_0,\\epsilon,t,c}\\big\\lVert\\epsilon-\\epsilon\_\\theta(z\_t,t,c)\\big\\rVert\_2^2,\\qquad
z\_t=\\sqrt{\\bar\\alpha\_t},z\_0+\\sqrt{1-\\bar\\alpha\_t},\\epsilon $$

其中：

  - $z\_0$：视频潜变量；$\\epsilon\\sim\\mathcal
    N(0,I)$：高斯噪声；$t$：扩散时间步；$c$：条件（文本、首帧等）
  - $\\bar\\alpha\_t$：噪声调度累积系数；$\\epsilon\_\\theta$：去噪网络的预测

近期许多模型采用 Flow Matching / Rectified Flow 的目标，网络预测速度场，采样步数更少。

## 如何建模时间

| 架构             | 做法                                         | 代表                                                |
| -------------- | ------------------------------------------ | ------------------------------------------------- |
| 在图像 UNet 上加时间层 | 在 2D 卷积、空间注意力之间插入时间卷积、时间注意力；可利用预训练的图像权重    | Video LDM、AnimateDiff、SVD（Stable Video Diffusion） |
| 3D UNet        | 全程时空 3D 卷积                                 | Imagen Video                                      |
| 时空 DiT         | 把视频潜变量切成时空 patch，用 Transformer 做全注意力或分解注意力 | Sora、CogVideoX、HunyuanVideo、Wan、Open-Sora         |

表中展示了从“图像模型 + 时间模块”到“原生时空 Transformer”的演进。DiT
的好处是可扩展、统一处理不同长度与分辨率；全时空注意力的复杂度是
$O((THW)^2)$，所以需要潜空间压缩与注意力分解（空间注意力 + 时间注意力）。

## 条件与可控性

  - 文本：T5 / CLIP / LLM 作为文本编码器；
  - 图像条件（I2V）：把首帧（或首尾帧）的潜变量与噪声通道拼接，或作为交叉注意力条件；
  - 运动控制：相机轨迹（CameraCtrl、MotionCtrl）、轨迹/光流、深度、姿态序列，类似
    [ControlNet](0407_paper_ControlNet.md) 的方式；
  - 风格 / 主体：[LoRA](0406_LM_FT_LoRA.md) 微调；
  - 视频到视频：用 DDIM 反演或 SDEdit 在已有视频上编辑。

## 长视频与加速

  - 自回归/滑窗：把前一段的末帧作为下一段的条件，或使用 diffusion forcing 逐帧不同噪声级；
  - 分层生成：先生成关键帧或低帧率、低分辨率，再做时间插帧和超分（见
    [图像超分](1707_ML_Tasks_Image_SuperResolution.md)）；
  - 采样加速：蒸馏（一致性模型、对抗蒸馏）、缓存注意力、减少步数、量化；
  - 训练效率：低分辨率与图像联合训练、渐进式分辨率与时长。

## 评价

  - 帧质量：FID；视频级：FVD（Fréchet Video Distance，使用 I3D 特征）；
  - 文本对齐：CLIPScore；
  - 综合基准：VBench（多维度：主体一致性、背景一致性、运动平滑度、动态程度、美学等）；
  - 人评仍是重要补充，因为自动指标对运动合理性不敏感。

## 局限

  - 物理一致性不足（穿模、物体凭空出现/消失、手部与文字错误）；
  - 长时一致性与身份保持困难；
  - 算力与显存需求大，开源模型的 14B 级也需要多卡或量化；
  - 内容安全与真实性：生成视频可能被滥用，需要水印与鉴别。

## 使用示例

``` python
from diffusers import CogVideoXPipeline
pipe = CogVideoXPipeline.from_pretrained("THUDM/CogVideoX-5b", torch_dtype=torch.bfloat16).to("cuda")
video = pipe(prompt="一只猫在草地上追蝴蝶", num_frames=49, num_inference_steps=50).frames[0]
```

## Reference

  - [Blattmann et al., Align your Latents: High-Resolution Video
    Synthesis with Latent Diffusion
    Models](https://arxiv.org/abs/2304.08818)
  - [Blattmann et al., Stable Video
    Diffusion](https://arxiv.org/abs/2311.15127)
  - [Yang et al., CogVideoX](https://arxiv.org/abs/2408.06072)
  - [Peebles & Xie, Scalable Diffusion Models with Transformers
    (DiT)](https://arxiv.org/abs/2212.09748)
  - [Huang et al., VBench](https://arxiv.org/abs/2311.17982)
