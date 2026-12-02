-----

| Title     | LM Diffusion TrainOwn                                  |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-02T12:26:37Z`                                 |
| Updated @ | `2026-12-02T12:26:37Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1143) |

-----

# 训练自己的扩散模型

从零训练或大规模微调一个扩散模型，是理解生成式 AI
最深入的方式。本文覆盖**从玩具实验到生产级训练**的完整路径：数据、模型、损失、训练技巧、评估。属于
[LM RoadMap](0858_LM_RoadMap.md)，轻量定制见 [LoRA 在 SD
中的使用](1133_LM_Diffusion_LoRA.md)、[ControlNet](1129_LM_Diffusion_ControlNet.md)。

## 选择训练规模

| 目标                     | 做法                                                   | 算力量级                                                            |
| ---------------------- | ---------------------------------------------------- | --------------------------------------------------------------- |
| **学习原理**               | 在 MNIST / CIFAR-10 / CelebA 上训练小 U-Net（DDPM）         | 单卡数十分钟 – 数小时                                                    |
| **特定领域生成**（如产品图、头像、纹理） | 在**预训练模型**上全量 / LoRA / DreamBooth 微调                 | 单卡 – 8 卡，数小时–数天                                                 |
| **新增控制 / 条件**          | 训练 ControlNet / Adapter                              | 单卡 24GB，数小时–1 天                                                 |
| **从零训练高质量文生图**         | 大规模数据 + DiT / U-Net + 多阶段                            | 数百到上万 GPU·天（SD 级 ≈ 15 万 A100·h；PixArt-α 约 700 A100·天；SANA 等更高效） |
| **小规模从零预训练的高效配方**      | MicroDiT、Stable Diffusion 复现（低成本）、PixArt、Lumina、SANA | 数十 – 数百 A100·天                                                  |

表中三列：目标、做法、算力量级。**绝大多数应用应基于预训练模型微调，而非从零训练。**

## 核心：DDPM 与训练损失

前向加噪（闭式）：

$$
x\_t=\\sqrt{\\bar\\alpha\_t},x\_0+\\sqrt{1-\\bar\\alpha\_t},\\epsilon,\\qquad
\\epsilon\\sim\\mathcal{N}(0,I),\\quad \\bar\\alpha\_t=\\prod\_{s\\le
t}(1-\\beta\_s) $$

训练目标（噪声预测，简化损失）：

$$
\\mathcal{L}=\\mathbb{E}*{x\_0,\\epsilon,t}\\Big\[\\big\\lVert\\epsilon-\\epsilon*\\theta(x\_t,t,c)\\big\\rVert\_2^2\\Big\]
$$

其中：$x\_0$ 是训练图像（或其 VAE 潜变量）；$t$ 随机采样的时间步；$\\epsilon$
是真实噪声；$\\epsilon\_\\theta$ 是网络预测；$c$ 是条件（文本等）。**每次迭代：随机选
$t$、加噪、让网络预测噪声、MSE 回传**。

主流替代参数化与目标：

| 目标                              | 说明                                                                                  | 使用                 |
| ------------------------------- | ----------------------------------------------------------------------------------- | ------------------ |
| **$\\epsilon$-预测**              | 预测噪声                                                                                | SD1.x 默认           |
| **$v$-预测**                      | $v=\\sqrt{\\bar\\alpha\_t}\\epsilon-\\sqrt{1-\\bar\\alpha\_t}x\_0$，高噪声端更稳；配合零终端 SNR | SD2.x、SDXL 部分、少步蒸馏 |
| **$x\_0$-预测**                   | 直接预测干净图                                                                             | 某些任务               |
| **Flow / 速度预测**                 | $v=\\epsilon-x\_0$，直线路径，见 [DiT 与 Flux](1130_LM_Diffusion_DiTFlux.md)                | SD3 / Flux         |
| **Min-SNR 加权**                  | 按信噪比加权损失，加速收敛、平衡各时间步                                                                | 常用训练技巧             |
| **噪声偏移（Offset Noise）/ 零终端 SNR** | 改善极暗 / 极亮图（对比度）                                                                     | 微调常用               |

表中三列：目标、说明、使用。

## 训练流程

``` mermaid
flowchart LR
    D["数据：图文对，清洗、过滤、重新标注"] --> E["预处理：缩放 / 裁剪 / 宽高比分桶，VAE 编码缓存潜变量，文本编码缓存"] --> T["训练循环：采样 t → 加噪 → 预测 → 损失"] --> M["监控：损失、样图、EMA 权重"] --> V["评估：FID / CLIP / 人评"] --> S["保存 / 发布"]
```

图中：数据和预处理（潜变量与文本嵌入缓存）占据大量工程量；训练中定期出图监控，使用 EMA 权重评估。

### 1\. 数据

  - **规模与质量**：微调数百到数万高质量图；从零训练需数亿图文对（LAION / COYO / DataComp + 自有数据）；
  - **清洗**：分辨率 / 美学 / NSFW / 水印 / 去重 / CLIP 相似度，见
    [多模态预训练数据](1121_LM_VLM_PretrainData.md)；
  - **重新标注（Recaption）**：用强 VLM 生成**详细准确的 caption**，**显著提升提示遵循**（DALL·E
    3、PixArt、SD3 路线），可混合原始文本与合成 caption；
  - **宽高比分桶（Aspect Ratio Bucketing）**：按比例分桶批处理，避免统一裁剪造成构图缺陷；
  - **条件丢弃（Caption Dropout）**：训练时以 10% 概率置空文本，使模型学会**无条件分布**以支持 CFG；
  - 版权与合规，见 [版权与合规](1168_LM_Safety_Copyright.md)。

### 2\. 模型与缓存

  - **架构**：U-Net（SD 系）或 **DiT / MM-DiT**（推荐，扩展性好），见 [DiT 与
    Flux](1130_LM_Diffusion_DiTFlux.md)；
  - **VAE**：复用预训练（SD VAE / 16 通道 VAE），**冻结**并**预先编码缓存潜变量**，大幅加速，见 [VAE 与
    Latent 压缩](1136_LM_Diffusion_VAE.md)；
  - **文本编码器**：CLIP / T5 / LLM，**冻结**并缓存文本嵌入；
  - **EMA**（指数滑动平均）权重：评估与发布用 EMA，衰减 0.9999 左右，显著提升样图质量。

### 3\. 训练技巧

| 技巧                           | 说明                                                                                                              |
| ---------------------------- | --------------------------------------------------------------------------------------------------------------- |
| **混合精度 BF16**                | 标配；FP16 需缩放；最新 FP8 训练                                                                                           |
| **梯度检查点 / FSDP / DeepSpeed** | 大模型显存，见 [数据并行与 ZeRO FSDP](0949_LM_Train_ZeROFSDP.md)、[DeepSpeed 与 Megatron](0956_LM_Train_DeepSpeedMegatron.md) |
| **FlashAttention**           | 长序列（高分辨率 token）注意力，见 [FlashAttention](0999_LM_Infer_FlashAttention.md)                                          |
| **学习率**                      | AdamW，$1\\times10^{-4}$ 左右（从零）/ $1\\times10^{-5}$（全量微调）；预热；常数或余弦，见 [学习率调度与预热](0942_LM_Train_LRSchedule.md)      |
| **批大小**                      | 越大越稳（从零训练常 1024–4096）；梯度累积                                                                                      |
| **时间步采样**                    | 均匀 / 对数正态（SD3）/ Min-SNR 加权                                                                                      |
| **渐进分辨率训练**                  | 256² → 512² → 1024²，低分辨率先学语义，成本低（SD3 / PixArt / SANA）                                                           |
| **μP / 超参迁移**                | 小模型调参迁移到大模型，见 [小模型消融实验](0939_LM_Train_Ablation.md)                                                              |
| **梯度裁剪与监控**                  | 稳定性，见 [梯度裁剪与数值稳定](0953_LM_Train_GradClip.md)、[训练监控与排错](0952_LM_Train_Monitoring.md)                             |
| **表示对齐（REPA）**               | 用预训练视觉特征（DINOv2）对齐 DiT 中间表示，**训练加速 17×+**                                                                       |
| **数据课程**                     | 先大规模低质、后小规模高质（美学）微调                                                                                             |

表中两列：技巧、说明。

### 最小训练代码（diffusers，概念）

``` python
import torch, torch.nn.functional as F
from diffusers import UNet2DConditionModel, DDPMScheduler, AutoencoderKL
noise_sched = DDPMScheduler.from_pretrained(base, subfolder="scheduler")
for batch in loader:                                                    # batch: 缓存的 latents 与 text embeds
    z0 = batch["latents"] * vae_scale
    noise = torch.randn_like(z0)
    t = torch.randint(0, noise_sched.config.num_train_timesteps, (z0.size(0),), device=z0.device)
    zt = noise_sched.add_noise(z0, noise, t)                            # 前向加噪
    cond = torch.where(torch.rand(z0.size(0), 1, 1, device=z0.device) < 0.1, null_embed, batch["text_embeds"])   # 条件丢弃
    pred = unet(zt, t, encoder_hidden_states=cond).sample
    snr = noise_sched.alphas_cumprod[t] / (1 - noise_sched.alphas_cumprod[t])
    w = torch.clamp(snr, max=5.0) / snr                                 # Min-SNR-γ 加权（ε 预测）
    loss = (w * F.mse_loss(pred, noise, reduction="none").mean(dim=(1, 2, 3))).mean()
    loss.backward(); torch.nn.utils.clip_grad_norm_(unet.parameters(), 1.0); opt.step(); opt.zero_grad(); ema.update(unet)
```

官方训练脚本：`diffusers/examples/text_to_image`（全量 /
LoRA）、`dreambooth`、`controlnet`；大规模：PixArt-α、SD3 训练代码（社区
SimpleTuner / OneTrainer / Flux 训练）。

## 评估

| 指标                                                | 说明                                 |
| ------------------------------------------------- | ---------------------------------- |
| **FID / KID**                                     | 分布距离（对 ImageNet / COCO）；对样本数敏感；仅粗略 |
| **CLIP Score / TIFA / VQAScore**                  | 文图一致性，VQAScore 与人类一致性更好            |
| **GenEval / T2I-CompBench / DPG-Bench**           | 组合能力（数量、颜色、位置、属性绑定）                |
| **人类偏好模型**（HPSv2 / ImageReward / PickScore / MPS） | 美学与偏好                              |
| **人评 / Arena**                                    | 金标准                                |
| **训练中监控**                                         | 固定提示 + 固定种子的样图网格，每若干千步保存对比         |

表中两列：指标、说明。**样图网格比 loss 更能反映训练进展**（扩散 loss 噪声大且下降平缓）。

## 后训练（Post-training）

提升质量与对齐人类偏好：

  - **SFT 在高质量小数据集**（美学微调、风格集）；
  - **偏好优化**：**Diffusion-DPO、SPO、DanceGRPO / Flow-GRPO（对流模型的
    GRPO）**、ReFL / DRaFT（可微奖励反传）、DDPO（RL）——用 ImageReward / HPS 作奖励，见
    [DPO 与偏好优化](0976_LM_FT_DPO.md)、[GRPO 与 RLVR](0977_LM_FT_GRPO.md)；
  - **蒸馏加速**：见 [扩散模型加速 LCM](1140_LM_Diffusion_LCM.md)；
  - 注意**奖励黑客**（过饱和、同质化），见 [奖励黑客与过优化](0983_LM_FT_RewardHacking.md)。

## 常见问题

| 问题              | 对策                                   |
| --------------- | ------------------------------------ |
| **生成模糊 / 缺细节**  | VAE 上限、数据质量低、训练不足、学习率；检查 EMA、用高分辨率微调 |
| **文字渲染差**       | 加入文字密集数据、更强文本编码器（T5 / LLM）、更高通道 VAE  |
| **颜色偏灰 / 对比度低** | 零终端 SNR / v-预测 / 噪声偏移                |
| **提示遵循差**       | 重新标注 caption、更强文本编码、CFG 训练（条件丢弃）     |
| **模式崩塌 / 多样性差** | 数据多样性、降低过拟合、偏好优化别过度                  |
| **训练不稳定 / NaN** | BF16、QK-Norm、梯度裁剪、降低学习率              |
| **过拟合（小数据集）**   | 减少步数、LoRA、正则化图像、数据增强                 |
| **显存不足**        | 缓存潜变量、梯度检查点、8-bit 优化器、LoRA / QLoRA   |

表中两列：问题、对策。

## 合规与成本

  - 数据授权、版权与隐私（人脸）合规；发布模型时附**模型卡与数据说明**，见
    [模型卡与许可证](0880_LM_Intro_ModelCardLicense.md)；
  - 安全：训练 / 发布时的 NSFW、儿童安全、版权风格过滤，见
    [内容安全与护栏](1164_LM_Safety_Guardrails.md)；
  - 成本估算：FLOPs ≈ $6\\times$参数×token 数（Transformer），见 [训练 FLOPs
    估算](0912_LM_Basics_TrainFLOPs.md)；DiT 训练可用 MFU 评估，见 [训练吞吐
    MFU](0955_LM_Train_MFU.md)。

## Reference

  - [Denoising Diffusion Probabilistic
    Models](https://arxiv.org/abs/2006.11239)
  - [Efficient Diffusion Training via Min-SNR Weighting
    Strategy](https://arxiv.org/abs/2303.09556)
  - [PixArt-α: Fast Training of Diffusion
    Transformer](https://arxiv.org/abs/2310.00426)
  - [Scaling Rectified Flow Transformers
    (SD3)](https://arxiv.org/abs/2403.03206)
  - [REPA: Representation Alignment for
    Generation](https://arxiv.org/abs/2410.06940)
  - [Diffusion Model Alignment Using Direct Preference
    Optimization](https://arxiv.org/abs/2311.12908)
  - [Hugging Face Diffusers
    Training](https://huggingface.co/docs/diffusers/training/overview)
