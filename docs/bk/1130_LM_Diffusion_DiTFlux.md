-----

| Title     | LM Diffusion DiTFlux                                   |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-02T12:19:36Z`                                 |
| Updated @ | `2026-12-02T12:19:36Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1130) |

-----

# DiT 与 Flux

早期扩散模型用 **U-Net** 去噪。**DiT（Diffusion Transformer）**用 **Transformer** 取代
U-Net，获得与 LLM 类似的**良好扩展性**；**Flux**（Black Forest Labs）与 **SD3** 在此基础上结合
**Rectified Flow（流匹配）**，成为新一代文生图主力。属于 [LM
RoadMap](0858_LM_RoadMap.md)，U-Net 时代见 [SDXL 与
SD3](1135_LM_Diffusion_SDXLSD3.md)。

## 从 U-Net 到 DiT

**DiT（Peebles & Xie, 2022）**：在 VAE 潜空间上，把潜变量切成 patch 序列（与 ViT 相同），由
Transformer 块处理，用 **adaLN-Zero**（自适应层归一化，条件通过缩放 / 平移 / 门控注入）融入时间步与类别条件。

``` mermaid
flowchart LR
    X["含噪潜变量 z_t"] --> P["切 patch → token + 位置编码"] --> B["N 个 DiT 块：自注意力 + MLP，条件（时间步 / 文本）经 adaLN-Zero 调制"] --> U["线性头 + 还原 patch"] --> O["预测噪声 / 速度"]
```

图中：潜变量序列化后过 Transformer，条件通过归一化层的参数调制；输出与输入同形状。

优势：

  - **随参数量 / 计算量增长，生成质量（FID）稳定下降**（缩放律，类似 LLM），而 U-Net 的扩展性较差；
  - 架构统一，可复用 LLM 领域的训练 / 并行 / 推理基础设施（FlashAttention、序列并行、量化）；
  - 易于推广到**视频**（时空 token，Sora 即基于 DiT 思路），见 [视频生成
    Sora](1131_LM_Diffusion_VideoGeneration.md)。

## MM-DiT（SD3 / Flux 的多模态扩散 Transformer）

文生图需要**文本与图像双向交互**。MM-DiT 为文本 token 与图像 token
使用**各自独立的权重**（投影、MLP），但在**联合注意力**里拼接成同一序列相互注意：

$$
\\text{Attn}\\big(\[Q\_{\\text{txt}};Q\_{\\text{img}}\],\[K\_{\\text{txt}};K\_{\\text{img}}\],\[V\_{\\text{txt}};V\_{\\text{img}}\]\\big)
$$

其中：下标 txt / img 表示各自模态用各自的线性层得到 Q、K、V；拼接后做一次联合注意力，使文本与图像 token 双向影响；MLP
与归一化仍按模态分开。比"仅把文本作为交叉注意力的 K/V"（U-Net 方式）表达更强，文字渲染与提示遵循显著提升。

SD3 / Flux 的文本编码器：**CLIP-L + CLIP-G（池化向量作全局条件）+ T5-XXL（序列特征）**；Flux 用
CLIP-L + T5-XXL。T5 带来**长提示与排版文字**能力。

## Rectified Flow（流匹配）

扩散学习"逐步去噪"的弯曲轨迹；**Flow Matching / Rectified Flow**
学习从噪声到数据的**近似直线**路径上的速度场：

$$ x\_t=(1-t),x\_0+t,\\epsilon,\\qquad
\\mathcal{L}=\\mathbb{E}\\Big\[\\big\\lVert
v\_\\theta(x\_t,t)-(\\epsilon-x\_0)\\big\\rVert^2\\Big\] $$

其中：$x\_0$ 是数据（图像潜变量）；$\\epsilon\\sim\\mathcal{N}(0,I)$
是噪声；$t\\in\[0,1\]$；$v\_\\theta$ 是网络预测的速度，目标是
$\\epsilon-x\_0$（直线方向）。采样时沿 ODE $\\frac{dx}{dt}=v\_\\theta$ 从
$t=1$ 积分到 $0$。**直线轨迹意味着更少的步数即可得到高质量**（常 20–30 步），并简化训练目标。SD3
还使用**对数正态时间步采样**与**分辨率相关的时间偏移（timestep shift）**。

## Flux 家族

| 型号                     | 说明                                                                                                       | 许可         |
| ---------------------- | -------------------------------------------------------------------------------------------------------- | ---------- |
| **FLUX.1 \[pro\]**     | 顶配，仅 API                                                                                                 | 商用 API     |
| **FLUX.1 \[dev\]**     | 12B 参数，从 pro **引导蒸馏**，质量接近                                                                               | 非商用（需商业授权） |
| **FLUX.1 \[schnell\]** | 4 步极速蒸馏版                                                                                                 | Apache-2.0 |
| **FLUX.1 Tools**       | Fill（局部重绘 / 扩图）、Depth / Canny（结构控制）、Redux（图像变体）                                                          | 见各自        |
| **FLUX.1 Kontext**     | **上下文图像编辑 / 生成**：输入参考图 + 指令，保持角色 / 物体一致，迭代编辑，见 [图像编辑 InstructPix2Pix](1138_LM_Diffusion_ImageEditing.md) | dev 非商用    |
| **FLUX.2**             | 新一代（更强一致性与多参考）                                                                                           | 以官方发布为准    |

表中三列：型号、说明、许可。

架构要点：**12B** MM-DiT + 单流 DiT 块混合（前段双流、后段单流）、**RoPE 2D 位置编码**、**并行注意力 +
MLP**、QK-Norm、**引导蒸馏（guidance-distilled）**（把 CFG 蒸馏进模型，只需一次前向，dev 用
guidance 标量嵌入）。

## 与 SD 系列对比

| 维度                         | SD1.5 / SDXL（U-Net） | SD3 / Flux（MM-DiT + Rectified Flow）                                                              |
| -------------------------- | ------------------- | ------------------------------------------------------------------------------------------------ |
| 骨干                         | U-Net（卷积 + 交叉注意力）   | **Transformer（联合注意力）**                                                                           |
| 训练目标                       | 噪声预测（DDPM）          | **速度场 / 流匹配**                                                                                    |
| 文本编码                       | CLIP（SDXL：双 CLIP）   | CLIP + **T5-XXL**                                                                                |
| 提示遵循 / 文字渲染                | 一般 / 差              | **强 / 好**                                                                                        |
| 可扩展性                       | 受限                  | **好**                                                                                            |
| 显存与速度                      | SDXL \~3.5B，较轻      | Flux 12B：**显存高（BF16 约 24GB+）**，可量化                                                               |
| 采样步数                       | 25–50               | 20–30（schnell 1–4）                                                                               |
| 生态（LoRA / ControlNet / 工具） | **最丰富**             | 快速增长，见 [ControlNet](1129_LM_Diffusion_ControlNet.md)、[LoRA 在 SD 中的使用](1133_LM_Diffusion_LoRA.md) |

表中三列：维度、SD1.5 / SDXL、SD3 / Flux。

## 推理与优化

``` python
import torch
from diffusers import FluxPipeline
pipe = FluxPipeline.from_pretrained("black-forest-labs/FLUX.1-dev", torch_dtype=torch.bfloat16)
pipe.enable_model_cpu_offload()                         # 显存不足时按需把子模块放到 GPU
img = pipe("a poster with the text 'OPEN SOURCE', retro style", height=1024, width=1024,
           guidance_scale=3.5, num_inference_steps=28, max_sequence_length=512).images[0]
```

优化手段（与 LLM 推理共通，见 [LM Infer](0819_LM_Infer.md)）：

  - **量化**：FP8 / **NF4（bitsandbytes）/ GGUF / SVDQuant（W4A4，Nunchaku）**，把
    24GB+ 需求压到 8–12GB，见 [FP8 与 FP4
    推理](1025_MO_Quantization_LLM_FP8FP4.md)；
  - **CPU offload / 分块加载**，T5 文本编码器单独量化或卸载；
  - **`torch.compile` + FlashAttention**，见 [编译优化
    torch.compile](1039_MO_Compile_TorchCompile.md)；
  - **缓存加速**（TeaCache、FBCache：复用相邻步特征，免训练提速 1.5–2×）；
  - **蒸馏 / 少步**（schnell、Hyper-FLUX、LCM 思路），见 [扩散模型加速
    LCM](1140_LM_Diffusion_LCM.md)；
  - 多卡：序列并行（xDiT / Ulysses / Ring）用于高分辨率与视频。

## 微调与定制

  - **LoRA 微调**（角色 / 风格 /
    产品）：SimpleTuner、ai-toolkit、kohya、diffusers、OneTrainer；Flux
    因大小需 QLoRA / FP8 / 低秩与梯度检查点，见 [LoRA 在 SD
    中的使用](1133_LM_Diffusion_LoRA.md)、[训练自己的扩散模型](1143_LM_Diffusion_TrainOwn.md)；
  - 条件控制：ControlNet（Union）、IP-Adapter、Redux、Kontext；
  - **提示词**：自然语言长句 + T5，较少依赖"关键词堆叠"和负向提示（Flux dev 无 CFG，无负向提示），见
    [提示词与负向提示](1142_LM_Diffusion_Prompting.md)。

## 趋势

  - 统一**理解与生成**的自回归 / 扩散混合模型（GPT-4o 图像生成、Bagel、Janus、Qwen-Image）；
  - **更大文本编码器**（MLLM / Qwen 作为文本编码，如 HiDream、Qwen-Image、Lumina）；
  - 像素空间 / 更少压缩的 VAE，见 [VAE 与 Latent 压缩](1136_LM_Diffusion_VAE.md)；
  - 国产开源：**Qwen-Image、HunyuanDiT /
    HunyuanImage、Kolors、CogView4、Lumina、PixArt-α/Σ（DiT 轻量路线）**。

## Reference

  - [Scalable Diffusion Models with Transformers
    (DiT)](https://arxiv.org/abs/2212.09748)
  - [Scaling Rectified Flow Transformers for High-Resolution Image
    Synthesis (SD3)](https://arxiv.org/abs/2403.03206)
  - [Flow Matching](https://arxiv.org/abs/2210.02747) / [Rectified
    Flow](https://arxiv.org/abs/2209.03003)
  - [FLUX.1 Kontext](https://arxiv.org/abs/2506.15742)
  - [Black Forest Labs /
    FLUX](https://github.com/black-forest-labs/flux)
  - [SVDQuant](https://arxiv.org/abs/2411.05007)
  - [PixArt-α](https://arxiv.org/abs/2310.00426)
