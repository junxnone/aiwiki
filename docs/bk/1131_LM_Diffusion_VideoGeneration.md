-----

| Title     | LM Diffusion VideoGeneration                           |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-02T12:19:40Z`                                 |
| Updated @ | `2026-12-02T12:19:40Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1131) |

-----

# 视频生成 Sora

**视频生成**要在图像生成基础上再建模**时间一致性**：物体运动、镜头、物理合理性。Sora（OpenAI，2024）展示了**扩散
Transformer + 时空 patch**可生成分钟级、高分辨率、复杂镜头的视频。此后
Veo、Kling、Runway、Wan、HunyuanVideo 等快速跟进。属于 [LM
RoadMap](0858_LM_RoadMap.md)，骨干见 [DiT 与
Flux](1130_LM_Diffusion_DiTFlux.md)。

## 核心架构

``` mermaid
flowchart LR
    V["视频"] --> E["视频 VAE / 压缩网络：时空压缩到潜空间（如 4×8×8）"] --> P["切成时空 patch（spacetime patches）"] --> T["扩散 Transformer：在含噪 patch 序列上去噪，条件：文本 / 图像 / 视频"] --> D["VAE 解码器 → 视频"]
    TXT["文本提示（常由 LLM 改写成详细描述）"] --> T
```

图中：视频先被压缩成低维时空潜变量并切成 patch 序列；DiT 在序列上做去噪；条件（文本、首帧、参考视频）通过交叉 / 联合注意力注入。

要点：

1.  **视频 VAE（3D VAE / 因果 VAE）**：对时间维也做压缩（如 4×），潜变量规模大幅减小，见 [VAE 与 Latent
    压缩](1136_LM_Diffusion_VAE.md)；
2.  **时空 patch（Spacetime Patches）**：把潜变量切成 $(t\\times h\\times w)$ 的块，像
    token 一样处理——**统一图像（1 帧）与视频**，支持**任意时长、分辨率、宽高比**训练与采样（NaViT 思想）；
3.  **全注意力 vs 分解注意力**：全 3D 注意力质量最好但成本 $O((THW)^2)$；常用**空间 /
    时间分解注意力**或窗口注意力降低；
4.  **条件**：文本（T5 / LLM 编码）、**图像到视频（I2V）**、视频延展、首尾帧、运动控制、相机轨迹；
5.  **长视频**：分段生成 + 自回归延续、滑窗、关键帧 + 插帧；
6.  **训练**：大规模图文 / 视频文数据，\*\*高质量重新标注（长 caption）\*\*是关键（DALL·E 3 / Sora
    路线），见 [多模态预训练数据](1121_LM_VLM_PretrainData.md)。

## 技术路线演进

| 阶段                 | 方法                                                                                | 特点              |
| ------------------ | --------------------------------------------------------------------------------- | --------------- |
| **图像模型扩展**         | 在 SD 的 U-Net 中插入**时间层**（Video LDM、**AnimateDiff**：运动模块插件，可配合个性化 LoRA）             | 复用生态，短片段（2–4 s） |
| **级联 / 像素扩散**      | Imagen Video、Make-A-Video：基础视频模型 + 时间 / 空间超分                                      | 早期方案            |
| **潜空间 U-Net 视频模型** | SVD（Stable Video Diffusion）、ModelScope、VideoCrafter                               | 开源基线，I2V        |
| **DiT 视频模型**       | **Sora、CogVideoX、HunyuanVideo、Wan 2.x、Mochi-1、LTX-Video、Open-Sora**               | 扩展性好，质量与时长大幅提升  |
| **自回归 / 混合**       | VideoPoet（LLM + 视频 token）、MAGI-1（分块自回归扩散）、Self-Forcing、**世界模型**路线（Genie 3、Cosmos） | 长时序、交互式         |
| **原生音视频联合生成**      | Veo 3、Sora 2、Kling 2.x：同时生成**同步音频 / 对白**                                          | 新趋势             |

表中三列：阶段、方法、特点。

## 代表模型（2025）

  - **闭源 / 产品**：OpenAI **Sora 2**、Google **Veo 3**、快手 **可灵
    Kling**、Runway **Gen-3/4**、Luma **Dream Machine /
    Ray**、Pika、MiniMax **海螺 Hailuo**、字节 **Seedance / 即梦**、Adobe
    Firefly Video、Midjourney Video；
  - **开源**：**Wan 2.1/2.2（阿里，14B / 5B / 1.3B，MoE
    版）**、**HunyuanVideo（腾讯，13B）**、**CogVideoX（智谱）**、**Mochi-1（Genmo）**、**LTX-Video（Lightricks，实时级）**、Open-Sora、SkyReels、Step-Video；
  - 能力：T2V（文生视频）、**I2V（图生视频）**、V2V（风格化 / 编辑）、首尾帧、参考主体（角色 /
    物体一致）、相机控制、口型同步 / 数字人，见
    [数字人与虚拟角色](1186_LM_Frontier_DigitalHuman.md)。

## 关键难点

| 难点        | 说明 / 对策                                                                                            |
| --------- | -------------------------------------------------------------------------------------------------- |
| **时间一致性** | 物体闪烁、形变、身份漂移 → 时间注意力、更长上下文、参考图条件                                                                   |
| **物理合理性** | 碰撞、流体、重力、遮挡常出错（"Sora 不是真正的物理引擎"） → 更多数据 / 世界模型 / 物理反馈（后训练）                                         |
| **计算与显存** | 14B 视频模型生成 5 秒 720p 需数分钟到数十分钟（单 GPU） → 量化、步数蒸馏、并行推理（xDiT）、蒸馏（CausVid）                              |
| **长度**    | 分钟级难 → 自回归延展、关键帧规划                                                                                 |
| **可控性**   | 精确动作 / 镜头 / 多主体 → 相机参数、骨架 / 光流 / 轨迹条件、ControlNet 类，见 [ControlNet](1129_LM_Diffusion_ControlNet.md) |
| **文字与细节** | 小字、手部 → 更好 VAE / 高分辨率                                                                              |
| **音频同步**  | 联合生成音画一致（Veo 3）                                                                                    |
| **数据**    | 高质量视频—文本数据稀缺，版权争议                                                                                  |

表中两列：难点、说明 / 对策。

## 评测

  - **自动指标**：FVD（Fréchet Video Distance）、CLIPSIM、**VBench /
    VBench-2.0**（16+ 维度：主体一致、背景一致、运动平滑、动态程度、美学、物体 / 动作 /
    场景匹配等）、EvalCrafter、T2V-CompBench、**PhyGenBench /
    Physics-IQ（物理）**；
  - **人评**：Artificial Analysis Video Arena、众包盲测排名；
  - 指标与人类偏好相关性有限，**人评仍是金标**；
  - 业务看：成功率（可用片段比例）、重试次数、单位成本。

## 实践与成本

``` python
# 例：Wan2.1 / CogVideoX 通过 diffusers（示意）
import torch
from diffusers import CogVideoXPipeline
from diffusers.utils import export_to_video
pipe = CogVideoXPipeline.from_pretrained("THUDM/CogVideoX-5b", torch_dtype=torch.bfloat16)
pipe.enable_model_cpu_offload(); pipe.vae.enable_tiling()                  # 显存优化：CPU 卸载 + VAE 分块
frames = pipe(prompt="一只橘猫在雨中的窗台上看着街景，电影感镜头缓慢推近", num_frames=49, num_inference_steps=50, guidance_scale=6).frames[0]
export_to_video(frames, "cat.mp4", fps=8)
```

  - **提示词**：写"主体 + 动作 + 场景 + 镜头语言（推 / 拉 / 摇 / 跟）+ 光线 + 风格"；用 LLM
    把简短想法扩写为长描述（模型多以详细 caption 训练），见
    [提示词与负向提示](1142_LM_Diffusion_Prompting.md)；
  - **工作流**：先用图像模型生成关键帧（锁定角色与风格）→ **I2V** 生成动态 → 后期剪辑 / 插帧 / 超分（见
    [图像超分与修复](1139_LM_Diffusion_SuperResolution.md)）→ 配音配乐；
  - 成本：闭源按秒计费（高质量约 $0.1–0.5/秒量级）；自托管 GPU 时间长，须批量异步，见
    [长任务与异步队列](1062_LM_Deploy_AsyncQueue.md)；
  - 量化 / 蒸馏 / 缓存：**FP8、SVDQuant、TeaCache、CausVid / 少步蒸馏**可显著提速，见 [扩散模型加速
    LCM](1140_LM_Diffusion_LCM.md)。

## 风险与治理

| 风险                      | 对策                                                                                                             |
| ----------------------- | -------------------------------------------------------------------------------------------------------------- |
| **深度伪造 / 虚假信息 / 非自愿内容** | 内容审核、拒绝真人肖像滥用、**水印与来源标识（C2PA）**，见 [水印与生成内容检测](1167_LM_Safety_Watermark.md)、[生成内容检测](1144_LM_AIGC_Detection.md) |
| **版权与训练数据争议**           | 数据授权、艺人 / 肖像保护，见 [版权与合规](1168_LM_Safety_Copyright.md)                                                          |
| **有害内容**                | 安全分类器 + 红队，见 [内容安全与护栏](1164_LM_Safety_Guardrails.md)                                                           |
| **监管**                  | 各地合成内容标识要求，见 [合规与监管概览](1160_LM_Safety_Regulation.md)                                                           |
| **能源与成本**               | 推理耗能高，需效率优化                                                                                                    |

表中两列：风险、对策。

## Reference

  - [Video generation models as world simulators (Sora technical
    report)](https://openai.com/index/video-generation-models-as-world-simulators/)
  - [Wan: Open and Advanced Large-Scale Video Generative
    Models](https://arxiv.org/abs/2503.20314)
  - [HunyuanVideo](https://arxiv.org/abs/2412.03603) /
    [CogVideoX](https://arxiv.org/abs/2408.06072)
  - [AnimateDiff](https://arxiv.org/abs/2307.04725) / [Stable Video
    Diffusion](https://arxiv.org/abs/2311.15127)
  - [VBench](https://arxiv.org/abs/2311.17982)
  - [Video Diffusion Models: A Survey](https://arxiv.org/abs/2405.03150)
