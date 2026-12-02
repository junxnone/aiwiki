-----

| Title     | LM Diffusion IPAdapter                                 |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-02T12:19:50Z`                                 |
| Updated @ | `2026-12-02T12:19:50Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1134) |

-----

# IP-Adapter

**IP-Adapter（Image Prompt
Adapter）**让扩散模型把**参考图像**当作"图像提示"：无需微调主模型，就能把参考图的**风格、内容、人物特征**迁移到新图。是
LoRA / DreamBooth 的"免训练"替代方案。属于 [LM RoadMap](0858_LM_RoadMap.md)，结构控制见
[ControlNet](1129_LM_Diffusion_ControlNet.md)。

## 原理：解耦的交叉注意力

文生图的 UNet 通过**交叉注意力**读取文本特征。IP-Adapter 增加一条**并行的图像交叉注意力**，两路结果相加：

$$
\\mathbf{Z}\_{\\text{new}}=\\text{Attn}(\\mathbf{Q},\\mathbf{K}\_t,\\mathbf{V}\_t)+\\lambda\\cdot\\text{Attn}(\\mathbf{Q},\\mathbf{K}\_i,\\mathbf{V}\_i)
$$

其中：$\\mathbf{Q}$ 来自 UNet 隐状态；$\\mathbf{K}\_t,\\mathbf{V}\_t$
来自文本特征（原有，冻结）；$\\mathbf{K}\_i,\\mathbf{V}\_i$
来自**图像特征**经新增的 $W\_k^i,W\_v^i$ 投影（**仅这部分可训练**）；$\\lambda$ 是图像提示强度。

``` mermaid
flowchart LR
    R["参考图"] --> CE["CLIP 图像编码器（冻结）"] --> PJ["投影网络：线性 + LayerNorm → 4 个图像 token"] --> KV["新增 K_i、V_i（可训练）"]
    T["文本提示 → 文本特征"] --> TA["原文本交叉注意力（冻结）"]
    Q["UNet 查询 Q"] --> TA
    Q --> IA["图像交叉注意力（新增）"]
    KV --> IA
    TA --> S["相加"]
    IA --> S --> O["去噪输出"]
```

图中：参考图经 CLIP 图像编码器与小投影网络变成少量图像
token，由**独立的交叉注意力**注入；与文本路径解耦，因此可与文本、ControlNet
同时使用。参数量仅约 22M（IP-Adapter 基础版），文件约 100MB。

## 变体

| 模型                                                                           | 参考信息                                           | 用途                                           |
| ---------------------------------------------------------------------------- | ---------------------------------------------- | -------------------------------------------- |
| **IP-Adapter（基础）**                                                           | CLIP 全局图像嵌入（4 token）                           | 风格 + 内容整体相似                                  |
| **IP-Adapter Plus**                                                          | CLIP 图像编码器的 patch 特征（16 token，Perceiver 重采样）   | 更精细细节                                        |
| **IP-Adapter Light**                                                         | 更小权重                                           | 低强度引导                                        |
| **IP-Adapter FaceID / FaceID-Plus(v2)**                                      | **人脸识别网络（InsightFace）嵌入** + CLIP               | **保持人脸身份**（比 CLIP 更强的身份特征）                   |
| **IP-Adapter Style / Composition（InstantStyle、Style-only、composition-only）** | 只迁移风格或只迁移构图                                    | 风格迁移不带内容 / 反之                                |
| **InstantID**                                                                | InsightFace 身份嵌入 + 关键点 ControlNet（IdentityNet） | 零样本强身份保持 + 姿态控制                              |
| **PuLID / PhotoMaker / Arc2Face**                                            | 其他身份保持方案                                       | 身份一致、可编辑性                                    |
| **IP-Adapter for SDXL / SD3 / Flux（Flux IP-Adapter、Redux、Kontext）**          | DiT 版本                                         | 见 [DiT 与 Flux](1130_LM_Diffusion_DiTFlux.md) |
| **OmniGen / UNO / OneDiffusion / ACE++ / In-Context LoRA**                   | 多参考图的统一生成                                      | 新一代通用参考式生成                                   |

表中三列：模型、参考信息、用途。

## 使用

``` python
import torch
from diffusers import StableDiffusionXLPipeline
from diffusers.utils import load_image
pipe = StableDiffusionXLPipeline.from_pretrained("stabilityai/stable-diffusion-xl-base-1.0", torch_dtype=torch.float16).to("cuda")
pipe.load_ip_adapter("h94/IP-Adapter", subfolder="sdxl_models", weight_name="ip-adapter-plus_sdxl_vit-h.safetensors")
pipe.set_ip_adapter_scale(0.6)                                             # 图像提示强度：越大越像参考图
ref = load_image("style_ref.jpg")
img = pipe(prompt="a cat sitting on a sofa, best quality", ip_adapter_image=ref, num_inference_steps=30, guidance_scale=6).images[0]
```

调节：

  - `ip_adapter_scale`（0–1）：太高 → 过度复制参考（忽略文本）；太低 → 效果弱；风格迁移常 0.4–0.7，人脸
    0.7–1.0；
  - **分块缩放**（InstantStyle）：仅对特定 UNet 层施加（风格层 vs 布局层），实现"只要风格"或"只要构图"；
  - **多参考图**：多个 IP-Adapter 或多张图平均嵌入；可用**掩码**把不同参考绑定到不同区域；
  - 与 **ControlNet** 联用：ControlNet 管结构（姿态 / 深度），IP-Adapter 管外观 /
    风格，文本管内容。

## 与其他个性化方法对比

| 维度             | IP-Adapter / InstantID        | LoRA / DreamBooth   |
| -------------- | ----------------------------- | ------------------- |
| **是否需训练**      | **无需**（推理时给参考图）               | 需要数十分钟–数小时训练        |
| **所需数据**       | **1 张**（或几张）参考图               | 15–100 张            |
| **身份 / 风格保真度** | 中到高（FaceID / InstantID 对人脸较好） | **最高**，学习得更深        |
| **灵活性 / 编辑性**  | 高、可即时更换参考                     | 固定于训练概念             |
| **算力成本**       | 低（推理时轻微开销）                    | 训练 + 存储             |
| **多概念组合**      | 易（多参考）                        | 多 LoRA 叠加可能互相干扰     |
| **适用**         | 快速原型、按需个性化、在线服务               | 长期稳定使用的角色 / 风格 / 产品 |

表中三列：维度、IP-Adapter / InstantID、LoRA / DreamBooth。高保真长期角色用 LoRA，见 [LoRA 在
SD 中的使用](1133_LM_Diffusion_LoRA.md)；一次性或大量不同参考用 IP-Adapter。

## 典型应用

  - **风格迁移**：参考图的画风 / 色调应用到新内容；
  - **图像变体 / 重绘**：保持主体与氛围；
  - **人物写真 / 证件照 / 虚拟试穿 / 角色一致性**（FaceID、InstantID、PuLID），常配 ControlNet
    姿态；
  - **产品图**：参考产品外观放入新场景（需结合分割 / Inpaint）；
  - **电商 / 广告素材批量生成**；
  - **视频一致性**：AnimateDiff + IP-Adapter 保持角色与风格，见 [视频生成
    Sora](1131_LM_Diffusion_VideoGeneration.md)。

## 问题与注意

1.  **内容泄露（Content Leakage）**：想迁移风格却把参考图的物体也复制过来 → 使用 Style 版 /
    InstantStyle 分层、降低强度、在提示里明确内容；
2.  **人脸保真有限**：CLIP 嵌入不足以保持身份 → 使用 FaceID / InstantID / PuLID；
3.  **与文本冲突**：强度过高会无视提示；
4.  **分辨率与裁剪**：CLIP 编码默认中心裁剪 224/336，需注意构图（可分块编码）；
5.  **多人场景**：身份混淆 → 用掩码绑定；
6.  **基座与权重匹配**：SD1.5 / SDXL / Flux 各自独立的适配器，且需匹配 CLIP 图像编码器版本；
7.  **伦理与法律**：使用他人肖像需授权，防止深度伪造与冒充，见
    [生成内容检测](1144_LM_AIGC_Detection.md)、[水印与生成内容检测](1167_LM_Safety_Watermark.md)、[版权与合规](1168_LM_Safety_Copyright.md)；
8.  **成本**：额外图像编码与注意力的开销较小。

## Reference

  - [IP-Adapter: Text Compatible Image Prompt Adapter for Text-to-Image
    Diffusion Models](https://arxiv.org/abs/2308.06721)
  - [InstantID](https://arxiv.org/abs/2401.07519)
  - [InstantStyle](https://arxiv.org/abs/2404.02733)
  - [PuLID](https://arxiv.org/abs/2404.16022)
  - [PhotoMaker](https://arxiv.org/abs/2312.04461)
  - [Diffusers:
    IP-Adapter](https://huggingface.co/docs/diffusers/using-diffusers/ip_adapter)
