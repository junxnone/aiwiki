-----

| Title     | LM Diffusion LCM                                       |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-02T12:26:27Z`                                 |
| Updated @ | `2026-12-02T12:26:27Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1140) |

-----

# 扩散模型加速 LCM

扩散模型需要 20–50 步迭代，且 CFG 使每步要两次前向，推理偏慢。**扩散加速**目标是用 **1–8
步**得到可用质量。主要路线：**蒸馏（LCM、Turbo、Lightning、Hyper-SD、DMD2）**、**更好的求解器**、**缓存与系统优化**。属于
[LM RoadMap](0858_LM_RoadMap.md)，采样器见
[采样器与步数](1137_LM_Diffusion_Samplers.md)。

## 加速路线总览

``` mermaid
flowchart TD
    A["加速扩散推理"] --> B["少步化：蒸馏成 1–8 步模型"]
    A --> C["高阶求解器：DPM++ / UniPC（免训练，10–20 步）"]
    A --> D["减少每步成本：量化、剪枝、Token 合并、缓存特征、小模型"]
    A --> E["系统优化：torch.compile、TensorRT、TeaCache、并行推理"]
    B --> B1["一致性模型 / LCM"]
    B --> B2["渐进蒸馏 / 对抗蒸馏（Turbo、Lightning）"]
    B --> B3["分布匹配蒸馏（DMD / DMD2）"]
    B --> B4["轨迹分段一致性（TCD、Hyper-SD）"]
```

图中：少步蒸馏收益最大（数量级），其余方法可叠加。

## 一致性模型与 LCM

**一致性模型（Consistency Models，Song et al. 2023）**：学习一个函数
$f\_\\theta(x\_t,t)$，使**同一条 ODE 轨迹上的任意点都映射到同一终点（干净图）**：

$$
f\_\\theta(x\_t,t)=f\_\\theta(x\_{t'},t')=x\_0\\quad\\forall,t,t'\\text{
在同一概率流 ODE 轨迹上} $$

其中：$f\_\\theta$ 满足边界条件
$f\_\\theta(x\_\\epsilon,\\epsilon)=x\_\\epsilon$；训练目标是让相邻时间步的输出一致（一致性蒸馏）。于是**一步即可从噪声映射到图像**，也可多步迭代精修。

**LCM（Latent Consistency Models，2023）**：把一致性蒸馏用于**潜扩散模型（SD）**，并把 **CFG
一并蒸馏进去**（引导尺度作为条件输入）：

  - 从预训练 SD / SDXL 蒸馏，仅需几百 A100 小时 / 数千步（SD1.5 约 32 A100·hour）；
  - **2–4 步**生成 512²–1024² 图像，质量相当可用；
  - **LCM-LoRA**：把蒸馏的"加速能力"做成 **LoRA**——**即插即用**于任意 SD1.5 / SDXL
    微调模型，并可与风格 LoRA 叠加（风格 LoRA + LCM-LoRA），无需为每个模型重新蒸馏。

<!-- end list -->

``` python
from diffusers import StableDiffusionXLPipeline, LCMScheduler
import torch
pipe = StableDiffusionXLPipeline.from_pretrained("stabilityai/stable-diffusion-xl-base-1.0", torch_dtype=torch.float16).to("cuda")
pipe.scheduler = LCMScheduler.from_config(pipe.scheduler.config)
pipe.load_lora_weights("latent-consistency/lcm-lora-sdxl")                 # LCM-LoRA：即插即用加速
img = pipe("a cozy cabin in snowy forest, cinematic", num_inference_steps=4, guidance_scale=1.0).images[0]   # 4 步，CFG≈1
```

注意：LCM 模型使用**低 CFG（1–2）**，更高会过饱和；负向提示作用减弱（因 CFG 已蒸馏）。

## 其他蒸馏方案

| 方案                                                                                                   | 思路                                 | 特点                                                             |
| ---------------------------------------------------------------------------------------------------- | ---------------------------------- | -------------------------------------------------------------- |
| **渐进蒸馏（Progressive Distillation）**                                                                   | 学生用 1 步模仿教师 2 步，迭代对半缩减步数（1000→…→4） | 经典，质量损失较累积                                                     |
| **SDXL-Turbo（ADD：对抗扩散蒸馏）**                                                                           | 蒸馏 + 判别器对抗损失，1–4 步                 | 实时（\< 1 s），1–4 步质量较好，分辨率 512²                                  |
| **SDXL-Lightning（渐进对抗蒸馏）**                                                                           | 逐步缩减步数 + 对抗                        | 1–8 步 1024²，有 LoRA 版本                                          |
| **Hyper-SD / TCD（Trajectory Consistency Distillation）**                                              | 分段一致性 + 人类反馈（ImageReward）+ 分数蒸馏    | 1–8 步，多步质量更高，有 LoRA                                            |
| **DMD / DMD2（分布匹配蒸馏）**                                                                               | 让学生输出分布匹配教师分布（梯度来自教师与"假"得分之差）+ GAN | **一步**高质量（SDXL 1 步），质量好、多样性略有牺牲                                |
| **SwiftBrush、UFOGen、InstaFlow（Rectified Flow 蒸馏）、SANA-Sprint、FLUX-schnell / Hyper-FLUX、SD3.5 Turbo** | 各类一步 / 少步                          | DiT / Flow 模型的加速版，见 [DiT 与 Flux](1130_LM_Diffusion_DiTFlux.md) |
| **引导蒸馏（Guidance Distillation）**                                                                      | 把 CFG 的两次前向蒸馏成一次                   | Flux dev 采用，推理成本减半                                             |
| **CausVid / Self-Forcing / AnimateDiff-Lightning**                                                   | 视频扩散的少步 / 自回归蒸馏                    | 见 [视频生成 Sora](1131_LM_Diffusion_VideoGeneration.md)            |

表中三列：方案、思路、特点。

### 对抗式与分布匹配的直觉

  - **一致性 / 渐进**：用教师轨迹监督——稳定但在极少步时倾向**模糊 / 平均化**；
  - **对抗（GAN 判别器）**：逼迫一步输出"看起来像真图"——锐利，但训练不稳、多样性下降；
  - **分布匹配（DMD）**：直接匹配输出分布，一步质量接近教师，是目前一步方案的强者。

## 免训练加速

| 方法                                             | 说明                                                                       |
| ---------------------------------------------- | ------------------------------------------------------------------------ |
| **高阶求解器**                                      | DPM-Solver++ / UniPC：10–20 步即可，见 [采样器与步数](1137_LM_Diffusion_Samplers.md) |
| **Align Your Steps / 时间步搜索**                   | 优化步长分布，少步更好                                                              |
| **CFG 优化**                                     | 只在部分步施加 CFG（Guidance Interval）、CFG 蒸馏、"无 CFG"模型，省 \~30–50% 计算            |
| **缓存特征（DeepCache、Δ-DiT、TeaCache、FBCache、PAB）** | **复用相邻时间步的中间特征**（相邻步变化小），跳过部分计算，1.5–3× 加速，几乎无损                           |
| **Token 合并 / 剪枝（ToMe-SD、AT-EDM）**              | 减少注意力 token 数                                                            |
| **注意力优化**                                      | FlashAttention / SDPA / SageAttention                                    |
| **并行推理（xDiT、DistriFusion、PipeFusion）**         | 多 GPU 并行同一张图（序列并行 / 位移 patch 并行），降低单图延迟                                  |

表中两列：方法、说明。

## 系统与模型压缩

  - **量化**：UNet / DiT 的 INT8 / FP8（Hopper）/ **W4A4（SVDQuant /
    Nunchaku）**；ViT 注意力量化需处理离群值，见 [FP8 与 FP4
    推理](1025_MO_Quantization_LLM_FP8FP4.md)、[SmoothQuant](1023_MO_Quantization_LLM_SmoothQuant.md)；
  - **剪枝 / 小模型**：SnapFusion、BK-SDM、SANA（线性注意力 + 高压缩 VAE）、Vega；
  - **编译**：`torch.compile`、TensorRT、ONNX Runtime、OpenVINO、CoreML，见 [编译优化
    torch.compile](1039_MO_Compile_TorchCompile.md)、[推理图优化](1041_MO_Compile_GraphOptimization.md)；
  - **VAE 优化**：Tiny VAE（TAESD）预览、Tiled 解码，见 [VAE 与 Latent
    压缩](1136_LM_Diffusion_VAE.md)；
  - **端侧**：手机上 SD（Qualcomm AI Stack、MediaPipe、Core ML Stable
    Diffusion），见 [端侧与手机部署](1043_LM_Deploy_Mobile.md)。

## 效果与权衡

| 方案                            | 步数    | 相对速度        | 质量    | 多样性 | 可用 LoRA / ControlNet |
| ----------------------------- | ----- | ----------- | ----- | --- | -------------------- |
| 原始 SDXL（DPM++）                | 25–30 | 1×          | 基线    | 高   | ✓                    |
| SDXL + 高阶求解器                  | 12–20 | \~1.5–2×    | 近基线   | 高   | ✓                    |
| **LCM-LoRA**                  | 4     | \~6–8×      | 略降    | 中   | ✓（LoRA 叠加）           |
| **SDXL-Lightning / Hyper-SD** | 2–8   | \~4–10×     | 接近基线  | 中   | ✓                    |
| **SDXL-Turbo**                | 1–4   | \~8–20×     | 中     | 中低  | 兼容性一般                |
| **DMD2（SDXL）**                | 1–4   | \~20×+      | 高（一步） | 中   | ✓（部分）                |
| **Flux schnell**              | 1–4   | \~7× 相对 dev | 高     | 中   | ✓                    |

表中六列：方案、步数、相对速度、质量、多样性、可用 LoRA / ControlNet。数值为量级参考。

**常见代价**：多样性下降、对**负向提示 / 高 CFG 控制**不敏感、复杂提示遵循与细节（文字、手）略降；与 ControlNet /
IP-Adapter 联用需要验证。

## 选择建议

| 场景                | 建议                                           |
| ----------------- | -------------------------------------------- |
| **实时交互 / 画板预览**   | SDXL-Turbo / Lightning 1–4 步 + TAESD 预览      |
| **生产服务追求吞吐与质量平衡** | Hyper-SD / Lightning 4–8 步；Flux schnell；DMD2 |
| **已有大量 LoRA 想加速** | **LCM-LoRA / Hyper-SD LoRA**（即插即用）           |
| **质量优先**          | 保留多步 + 高阶采样器 + 缓存 / 量化                       |
| **多 GPU 低延迟**     | xDiT 并行 + 量化                                 |
| **端侧**            | 小模型 + 少步 + 量化                                |

表中两列：场景、建议。

## 评估

  - 画质：FID、CLIP Score、**人类偏好模型（HPSv2、ImageReward）**、盲测；
  - **与教师一致性**；
  - 多样性（LPIPS 多样性、Recall）；
  - 控制能力保持（ControlNet 遵循度）；
  - 速度：延迟、吞吐、显存；见 [推理延迟与吞吐指标](0994_LM_Infer_LatencyThroughput.md)。

## Reference

  - [Consistency Models](https://arxiv.org/abs/2303.01469)
  - [Latent Consistency Models](https://arxiv.org/abs/2310.04378) /
    [LCM-LoRA](https://arxiv.org/abs/2311.05556)
  - [Adversarial Diffusion Distillation
    (SDXL-Turbo)](https://arxiv.org/abs/2311.17042)
  - [SDXL-Lightning](https://arxiv.org/abs/2402.13929) /
    [Hyper-SD](https://arxiv.org/abs/2404.13686)
  - [One-step Diffusion with Distribution Matching Distillation
    (DMD)](https://arxiv.org/abs/2311.18828) /
    [DMD2](https://arxiv.org/abs/2405.14867)
  - [DeepCache](https://arxiv.org/abs/2312.00858) /
    [TeaCache](https://arxiv.org/abs/2411.19108)
