-----

| Title     | LM Diffusion SDXLSD3                                   |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-02T12:19:53Z`                                 |
| Updated @ | `2026-12-02T12:19:53Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1135) |

-----

# SDXL 与 SD3

**Stable Diffusion** 系列从 SD1.x 发展到 **SDXL**（更大 U-Net + 双文本编码器）再到 **SD3 /
SD3.5**（MM-DiT + 流匹配）。本文梳理各代改进与选型。属于 [LM
RoadMap](0858_LM_RoadMap.md)，基础见 [LM VLM
StableDiffusion](0402_LM_VLM_StableDiffusion.md)、[Stable Diffusion
算法](0445_LM_VLM_StableDiffusion_Algos.md)，后继架构见 [DiT 与
Flux](1130_LM_Diffusion_DiTFlux.md)。

## 版本一览

| 版本                                     | 架构                          | 参数                        | 分辨率      | 文本编码器                            | 备注                                             |
| -------------------------------------- | --------------------------- | ------------------------- | -------- | -------------------------------- | ---------------------------------------------- |
| **SD 1.4 / 1.5**                       | U-Net（交叉注意力）                | UNet 860M                 | 512²     | CLIP ViT-L/14                    | **生态最庞大**（LoRA / ControlNet / 模型）              |
| **SD 2.0 / 2.1**                       | U-Net                       | 865M                      | 768²     | OpenCLIP ViT-H                   | 提示遵循变化大，社区采用度低                                 |
| **SDXL 1.0**                           | 更大 U-Net + **Refiner**      | UNet 2.6B（base 3.5B 含编码器） | 1024²    | **CLIP-L + OpenCLIP bigG**（双编码器） | 质量跃升，主流商用                                      |
| **SDXL Turbo / Lightning / Hyper-SD**  | 蒸馏                          | 同 SDXL                    | 512–1024 | 同 SDXL                           | 1–4 步，见 [扩散模型加速 LCM](1140_LM_Diffusion_LCM.md) |
| **SD3 Medium**                         | **MM-DiT + Rectified Flow** | 2B                        | 1024²    | CLIP-L + CLIP-G + **T5-XXL**     | 文字渲染 / 提示遵循更强                                  |
| **SD3.5 Large / Large Turbo / Medium** | MM-DiT 改进（QK Norm、MMDiT-X）  | 8B / 2.5B                 | 1024² 起  | 同上                               | 更好稳定性与多样性，可商用（社区许可）                            |

表中六列：版本、架构、参数、分辨率、文本编码器、备注。

## SDXL 的主要改进

1.  **更大的 U-Net**：Transformer 块在低分辨率层更多（重新分配到 2 级而非 3 级下采样）；
2.  **双文本编码器**：CLIP ViT-L + OpenCLIP ViT-bigG，特征拼接，并使用**池化文本嵌入**作为额外条件；
3.  **尺寸 / 裁剪条件（Micro-conditioning）**：把原始图像尺寸与裁剪坐标作为条件，**避免训练时因缩放 /
    裁剪产生的构图缺陷**（如脑袋被截断）；
4.  **多宽高比训练（Aspect-ratio bucketing）**；
5.  **改进的 VAE**（更好重建）；
6.  **Refiner（可选）**：对 base 输出做高分辨率细化（去噪后期阶段）——实践中常被省略 / 被后续模型取代；
7.  训练数据与噪声调度改进（偏移噪声）。

采样流程（Latent Diffusion）：

$$ z\_T\\sim\\mathcal{N}(0,I)\\ \\xrightarrow{\\
\\epsilon\_\\theta(z\_t,t,c)\\ \\text{逐步去噪}\\ }\\ z\_0\\
\\xrightarrow{\\ \\text{VAE 解码}\\ }\\ x $$

其中：$z\_t$ 是潜空间含噪张量；$c$ 是文本条件；$\\epsilon\_\\theta$ 是 U-Net（SDXL）或
MM-DiT（SD3）；VAE 把潜变量解码为图像，见 [VAE 与 Latent
压缩](1136_LM_Diffusion_VAE.md)。

## Classifier-Free Guidance（CFG）

文本引导强度：

$$
\\hat\\epsilon=\\epsilon\_\\theta(z\_t,\\varnothing)+s,\\big(\\epsilon\_\\theta(z\_t,c)-\\epsilon\_\\theta(z\_t,\\varnothing)\\big)
$$

其中：$\\varnothing$ 是空提示（无条件）；$s$ 是引导尺度（SD1.5 常用 7–8；SDXL 5–7；SD3
3.5–5；Flux dev 用蒸馏的引导标量）。$s$ 越大越贴文本、越饱和 / 失真；**每步需两次前向**（有 /
无条件），这也是蒸馏模型（Turbo / Lightning）要同时蒸馏 CFG
的原因。负向提示正是用"负面描述的条件输出"替代 $\\varnothing$，见
[提示词与负向提示](1142_LM_Diffusion_Prompting.md)。

## SD3 的主要改进

  - **MM-DiT**：文本与图像各自权重 + 联合注意力，显著改善**提示遵循与文字渲染**，见 [DiT 与
    Flux](1130_LM_Diffusion_DiTFlux.md)；
  - **Rectified Flow** 训练目标（直线轨迹）+ 对数正态时间步采样；
  - **三个文本编码器**（CLIP-L、CLIP-G、T5-XXL）；T5 可在推理时关闭以省显存（质量略降）；
  - **16 通道 VAE**（SDXL / SD1.5 为 4 通道），重建细节更好；
  - **SD3.5**：QK-Norm 提升训练稳定性、MMDiT-X（自注意力）、更好的多样性与可定制性；Large Turbo 4 步。

## 采样器与步数

  - **采样器**（Sampler / Scheduler）：Euler、Euler a（祖先）、**DPM++ 2M Karras /
    SDE**、DDIM、UniPC、LCM；SD3 / Flux 常用 **Euler（flow）+ shift**；
  - 步数：SD1.5 / SDXL 20–30 步；SD3 / Flux 20–30；Turbo / Lightning 1–8 步；
  - 采样器差异详见 [采样器与步数](1137_LM_Diffusion_Samplers.md)。

## 资源与速度（大致，FP16，1024²，单卡）

| 模型                     | 显存（推理）                           | 速度（A100，30 步）     | 备注                                         |
| ---------------------- | -------------------------------- | ----------------- | ------------------------------------------ |
| SD1.5（512²）            | \~4GB                            | \~1 s             | 低配可用                                       |
| SDXL                   | \~8–10GB                         | \~4–6 s           | 常见 12GB 卡可跑；`enable_model_cpu_offload` 可更低 |
| SD3 Medium             | \~10–16GB（含 T5-XXL）              | \~3–5 s           | 关闭 T5 或量化可降到 \~8GB                         |
| SD3.5 Large（8B）        | \~24GB（FP16）；FP8 / NF4 约 12–16GB | \~10 s            | 量化可部署                                      |
| SDXL Turbo / Lightning | 同 SDXL                           | **\< 1 s**（1–4 步） | 质量略降                                       |

表中四列：模型、显存（推理）、速度（A100，30 步）、备注。优化：FP8 / NF4 量化、`torch.compile`、xFormers
/ SDPA、CPU offload、Tiled VAE，见 [编译优化
torch.compile](1039_MO_Compile_TorchCompile.md)。

## 选型建议

| 场景                                        | 建议                                                                                                  |
| ----------------------------------------- | --------------------------------------------------------------------------------------------------- |
| **需要最大生态（LoRA / ControlNet / 插件 / 风格模型）** | **SDXL**（及社区微调，如 Pony / Illustrious 动漫、Juggernaut 写实）；SD1.5 仍用于低配与老生态                               |
| **需要好的提示遵循 / 文字渲染 / 多主体**                 | **SD3.5 / Flux / Qwen-Image / HiDream** 等 DiT 模型                                                    |
| **低显存 / 实时**                              | SDXL Turbo / Lightning / Hyper-SD、SD1.5 + LCM                                                       |
| **商用**                                    | 注意许可：SDXL（CreativeML OpenRAIL++-M）、SD3.x（Stability AI 社区许可：年收入 \< $1M 免费商用）、Flux dev（非商用）；使用前核对最新条款 |
| **定制角色 / 风格**                             | LoRA，见 [LoRA 在 SD 中的使用](1133_LM_Diffusion_LoRA.md)                                                  |
| **结构控制**                                  | ControlNet，见 [ControlNet](1129_LM_Diffusion_ControlNet.md)                                          |
| **图像编辑**                                  | InstructPix2Pix / Inpaint / Kontext，见 [图像编辑 InstructPix2Pix](1138_LM_Diffusion_ImageEditing.md)     |

表中两列：场景、建议。

## 部署示例

``` python
import torch
from diffusers import StableDiffusion3Pipeline
pipe = StableDiffusion3Pipeline.from_pretrained("stabilityai/stable-diffusion-3.5-large", torch_dtype=torch.bfloat16)
pipe.enable_model_cpu_offload()
img = pipe("A cozy cafe sign that reads 'Open Source Coffee', warm lighting, photo", num_inference_steps=28,
           guidance_scale=4.5, height=1024, width=1024).images[0]
```

服务化：ComfyUI（节点式工作流，社区最活跃）、**Automatic1111 / Forge /
SD.Next**（WebUI）、Diffusers + FastAPI、InvokeAI、云 API；高并发用**批处理 +
模型常驻 + 队列**，见
[长任务与异步队列](1062_LM_Deploy_AsyncQueue.md)、[弹性伸缩与排队](1051_LM_Deploy_Autoscaling.md)。

## 评估

  - 自动：FID、CLIP Score、**HPSv2 / ImageReward /
    PickScore（人类偏好模型）**、**GenEval / T2I-CompBench /
    DPG-Bench（组合与提示遵循）**；
  - 人评：**Artificial Analysis Image Arena、LMArena T2I**（众包盲测）；
  - 与安全：NSFW / 版权 / 偏见检测，见 [内容安全与护栏](1164_LM_Safety_Guardrails.md)。

## Reference

  - [SDXL: Improving Latent Diffusion Models for High-Resolution Image
    Synthesis](https://arxiv.org/abs/2307.01952)
  - [Scaling Rectified Flow Transformers
    (SD3)](https://arxiv.org/abs/2403.03206)
  - [High-Resolution Image Synthesis with Latent Diffusion
    Models](https://arxiv.org/abs/2112.10752)
  - [Classifier-Free Diffusion
    Guidance](https://arxiv.org/abs/2207.12598)
  - [Stable
    Diffusion 3.5](https://stability.ai/news/introducing-stable-diffusion-3-5)
  - [GenEval](https://arxiv.org/abs/2310.11513)
