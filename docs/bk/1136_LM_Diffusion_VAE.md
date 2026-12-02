-----

| Title     | LM Diffusion VAE                                       |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-02T12:26:13Z`                                 |
| Updated @ | `2026-12-02T12:26:13Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1136) |

-----

# VAE 与 Latent 压缩

**潜扩散模型（Latent Diffusion）**不在像素空间去噪，而是先用 **VAE**
把图像压缩到低维**潜空间**，在潜空间做扩散，最后再解码回像素。这使
Stable Diffusion 在消费级 GPU 上可行。VAE 的质量决定了**细节上限**。属于 [LM
RoadMap](0858_LM_RoadMap.md)，使用见 [SDXL 与
SD3](1135_LM_Diffusion_SDXLSD3.md)。

## 为什么用潜空间

像素扩散对 $512\\times512\\times3=786{,}432$ 维做去噪，成本极高。VAE 把它压成
$64\\times64\\times4=16{,}384$ 维（压缩 48×），扩散与注意力的计算量大幅下降：

$$ x\\in\\mathbb{R}^{H\\times W\\times3}\\ \\xrightarrow{\\
\\mathcal{E}\\ }\\ z\\in\\mathbb{R}^{\\frac Hf\\times\\frac Wf\\times
c}\\ \\xrightarrow{\\ \\text{扩散}\\ }\\ \\hat z\\ \\xrightarrow{\\
\\mathcal{D}\\ }\\ \\hat x $$

其中：$\\mathcal{E}$ 是编码器；$\\mathcal{D}$ 是解码器；$f$ 是空间下采样倍数（SD 为 8）；$c$
是潜通道数（SD1.5 / SDXL 为 4，SD3 / Flux 为 16）。扩散模型只负责**语义与构图**，VAE
负责**高频细节重建**。

## VAE 的训练

由三部分损失组成：

$$ \\mathcal{L}=\\underbrace{\\lVert
x-\\mathcal{D}(\\mathcal{E}(x))\\rVert\_1}*{\\text{重建}}+\\lambda*{p}\\underbrace{\\text{LPIPS}(x,\\hat
x)}*{\\text{感知}}+\\lambda*{g}\\underbrace{\\mathcal{L}*{\\text{GAN}}}*{\\text{对抗}}+\\lambda\_{kl}\\underbrace{D\_{\\text{KL}}\\big(q(z|x)\\Vert\\mathcal{N}(0,I)\\big)}\_{\\text{正则（很小的权重）}}
$$

其中：重建项保证内容保真；LPIPS 保证感知相似；对抗（PatchGAN）让细节锐利；KL
项权重很小，只轻微约束潜空间接近高斯，避免方差失控。（也有用
VQ / FSQ 离散量化的版本，如 VQGAN。）

## 关键设计取舍

| 设计             | 说明                                                                          |
| -------------- | --------------------------------------------------------------------------- |
| **下采样倍数 $f$**  | $f=8$ 是 SD 标准；$f$ 大 → 潜变量更小、扩散更快，但重建更差（高压缩如 SANA 的 $f=32$ 需更强解码）            |
| **潜通道数 $c$**   | 通道多 → 重建更好、细节 / 文字 / 小脸更清晰，但扩散学习更难；**SD3 / Flux 用 16 通道**提升细节与文字            |
| **感知 vs 语义压缩** | VAE 做**感知压缩**（去掉像素冗余），扩散做**语义生成**                                           |
| **潜空间结构**      | 易建模的潜空间（REPA-E、VA-VAE、对齐预训练视觉模型）可加速扩散收敛                                     |
| **缩放因子**       | SD 潜变量要乘缩放系数（SD1.5 为 0.18215，SDXL 0.13025）使方差接近 1；换 VAE 要匹配                 |
| **精度**         | SDXL 原 VAE 在 FP16 下会产生 NaN / 黑图 → 使用 **sdxl-vae-fp16-fix** 或 BF16 / FP32 解码 |

表中两列：设计、说明。

## 常见 VAE 与差异

| VAE                                                | 特点                                                                                                   |
| -------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| **SD1.5 "ft-MSE / ft-EMA" VAE**                    | 社区替换原 VAE，改善人脸 / 细节                                                                                  |
| **SDXL VAE（含 fp16-fix）**                           | 更好训练配方；需注意 FP16 稳定性                                                                                  |
| **SD3 / Flux 16 通道 VAE**                           | 重建质量更高，文字与小细节更好；潜变量数据量变大                                                                             |
| **Taesd / TAESD（Tiny AutoEncoder）**                | 极小（\~2.4M）、快速近似解码，**实时预览**与低延迟                                                                       |
| **视频 VAE（3D / 因果 VAE）**                            | 同时压缩时间维（如 4×8×8），Sora、Wan、HunyuanVideo、CogVideoX，见 [视频生成 Sora](1131_LM_Diffusion_VideoGeneration.md) |
| **DC-AE（Deep Compression AE）**                     | $f=32$–64 高压缩，SANA 使用，显著降低 DiT token 数                                                               |
| **一致性 / 扩散解码器（Consistency Decoder，OpenAI）**        | 用扩散式解码替代 GAN 解码，细节更好、较慢                                                                              |
| **离散 tokenizer（VQGAN、MAGVIT-v2、Cosmos Tokenizer）** | 自回归图像 / 视频生成（LlamaGen、VAR、Janus）                                                                     |

表中两列：VAE、特点。

## 对质量与成本的影响

  - **上限由 VAE 决定**：即使扩散模型很强，VAE 重建不出的细节（小字、精细纹理、人脸）永远出不来——"VAE
    是图像质量的天花板"；
  - **文字与小脸**：8× 下采样 + 4 通道对小文字不友好，是 SD1.5 / SDXL 文字渲染弱的原因之一；16 通道显著改善；
  - **解码开销**：高分辨率下 VAE 解码占显存与时间显著（1024² 以上可能 OOM）→ **Tiled VAE / VAE
    slicing**（分块解码并融合）；
  - **潜变量大小决定 DiT token 数**：压缩越高序列越短，推理越快，见 [DiT 与
    Flux](1130_LM_Diffusion_DiTFlux.md)。

## 工程实践

``` python
from diffusers import AutoencoderKL
import torch
vae = AutoencoderKL.from_pretrained("madebyollin/sdxl-vae-fp16-fix", torch_dtype=torch.float16).to("cuda")
with torch.no_grad():
    z = vae.encode(img_tensor).latent_dist.sample() * vae.config.scaling_factor     # 编码并缩放
    rec = vae.decode(z / vae.config.scaling_factor).sample                          # 解码
vae.enable_tiling(); vae.enable_slicing()                                           # 大图 / 大批显存优化
```

使用提示：

1.  **替换 VAE 要与扩散模型匹配**（潜空间、通道数、缩放因子一致）；换不匹配的 VAE 会出现色偏 / 噪点；
2.  出现**黑图 / NaN**：改用 fp16-fix VAE 或 FP32 / BF16 解码；
3.  **颜色偏灰 / 过饱和**：检查 VAE 与缩放；
4.  大分辨率：Tiled 解码，注意接缝；
5.  训练 LoRA / 微调时通常**冻结 VAE**；预先编码并缓存潜变量（`cache_latents`）可加速训练，见 [LoRA 在
    SD 中的使用](1133_LM_Diffusion_LoRA.md)；
6.  **图像编辑 / Inpaint** 中，反复 VAE 编解码会累计损失（"代际损失"）→ 尽量只对修改区域编解码并融合回原图，见
    [图像编辑 InstructPix2Pix](1138_LM_Diffusion_ImageEditing.md)；
7.  实时预览用 TAESD 近似解码。

## 评估 VAE

  - **重建指标**：PSNR、SSIM、**rFID**（重建的 FID）、LPIPS；
  - 在**文字密集 / 人脸 / 小物体**子集上单独评测；
  - 下游：用相同扩散模型 / 训练预算对比 gFID（生成质量）；
  - 速度与显存：编码 / 解码吞吐。

## 前沿方向

  - **更高压缩 + 保真**（DC-AE、VA-VAE、REPA-E）；
  - **与扩散联合训练 / 对齐语义**（VA-VAE、E2E-VAE）；
  - **像素空间扩散回潮**（PixelFlow、JiT、DeCo：去掉 VAE 避免其瓶颈）；
  - **统一 tokenizer** 同时服务理解与生成（Janus、UniTok、TokenFlow、Show-o）；
  - **视频 / 3D / 音频 VAE**。

## Reference

  - [Auto-Encoding Variational Bayes](https://arxiv.org/abs/1312.6114)
  - [High-Resolution Image Synthesis with Latent Diffusion
    Models](https://arxiv.org/abs/2112.10752)
  - [Taming Transformers (VQGAN)](https://arxiv.org/abs/2012.09841)
  - [Deep Compression Autoencoder
    (DC-AE)](https://arxiv.org/abs/2410.10733)
  - [Reconstruction vs. Generation: Taming Optimization Dilemma in
    Latent Diffusion Models (VA-VAE)](https://arxiv.org/abs/2501.01423)
  - [Diffusers:
    AutoencoderKL](https://huggingface.co/docs/diffusers/api/models/autoencoderkl)
