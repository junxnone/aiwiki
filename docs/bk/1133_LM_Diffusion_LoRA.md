-----

| Title     | LM Diffusion LoRA                                      |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-02T12:19:47Z`                                 |
| Updated @ | `2026-12-02T12:19:47Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1133) |

-----

# LoRA 在 SD 中的使用

在 Stable Diffusion / Flux 社区，**LoRA** 是定制**角色、风格、概念、产品**最主流的方式：体积小（几十
MB）、训练快（几十分钟）、可叠加。属于 [LM RoadMap](0858_LM_RoadMap.md)，原理见
[LoRA](0406_LM_FT_LoRA.md)，其他微调方法见
[DreamBooth](0405_LM_FT_DreamBooth.md)、[Textual
Inversion](0570_LM_FT_TextualInversion.md)。

## 原理与作用位置

LoRA 对权重加低秩增量 $W=W\_0+\\frac{\\alpha}{r}BA$（见 [LoRA
秩与目标层选择](0972_LM_FT_LoRARank.md)）。在扩散模型里主要作用于：

  - **UNet / DiT 的注意力层**（`to_q / to_k / to_v / to_out`）与可选的 **FFN /
    卷积层**（LyCORIS 扩展）；
  - **文本编码器**（CLIP / T5）的注意力层（可选，调整对词语的理解）。

使用时通过权重系数 $\\lambda$ 调节强度：

$$ W=W\_0+\\lambda\\cdot\\frac{\\alpha}{r}BA $$

其中：$\\lambda$ 是推理时的 LoRA 权重（常用 0.6–1.0，可为负值做"反向"效果）；多个 LoRA
可叠加：$W=W\_0+\\sum\_i\\lambda\_i\\Delta W\_i$。

## 对比其他个性化方法

| 方法                               | 训练什么                        | 体积            | 特点                                                              |
| -------------------------------- | --------------------------- | ------------- | --------------------------------------------------------------- |
| **Textual Inversion**            | 仅学习一个新词嵌入                   | KB 级          | 轻、表达力有限，见 [Textual Inversion](0570_LM_FT_TextualInversion.md)   |
| **DreamBooth**                   | 全量微调（可配 prior preservation） | 数 GB          | 效果强、重、易过拟合，见 [DreamBooth](0405_LM_FT_DreamBooth.md)             |
| **LoRA**                         | 低秩增量                        | **10–200 MB** | **性价比最高**、可叠加、社区生态大                                             |
| **LyCORIS（LoHa / LoKr / DoRA…）** | 其他低秩 / 分解变体                 | 数十 MB         | 更强表达或更小，见 [LoHa](0492_LM_FT_LoHa.md)、[LoKr](0493_LM_FT_LoKr.md) |
| **Hypernetwork**                 | 小网络调制                       | —             | 旧方案，已少用                                                         |
| **图像提示（IP-Adapter / InstantID）** | 无需训练，用参考图                   | —             | 见 [IP-Adapter](1134_LM_Diffusion_IPAdapter.md)                  |
| **Flux / SD3 的 LoRA**            | 同上，针对 DiT                   | 100 MB–1 GB   | 见 [DiT 与 Flux](1130_LM_Diffusion_DiTFlux.md)                    |

表中四列：方法、训练什么、体积、特点。

## 使用 LoRA 生成

``` python
import torch
from diffusers import StableDiffusionXLPipeline
pipe = StableDiffusionXLPipeline.from_pretrained("stabilityai/stable-diffusion-xl-base-1.0", torch_dtype=torch.float16).to("cuda")
pipe.load_lora_weights("./loras", weight_name="my_style.safetensors", adapter_name="style")
pipe.load_lora_weights("./loras", weight_name="my_character.safetensors", adapter_name="char")
pipe.set_adapters(["style", "char"], adapter_weights=[0.7, 0.9])            # 叠加并设置各自权重
img = pipe("mychar, standing in a neon city, in my_style", num_inference_steps=30).images[0]
pipe.fuse_lora()                                                            # 可选：融合到权重，加速推理
```

WebUI（A1111 / ComfyUI / Forge）：把 `.safetensors` 放入 `models/Lora/`，提示词中用
`<lora:name:0.8>`，并加上**触发词（trigger word）**。

使用要点：

1.  **基座模型要匹配**：SD1.5 的 LoRA 不能用于 SDXL / Flux；同一系列的不同微调版（如写实 /
    动漫底模）效果也会有差异；
2.  **触发词**：训练时使用的唯一标记词（如 `sks` / 自定义），需写入提示；
3.  **权重**：过高 → 画面崩坏 / 过拟合风格；过低 → 无效；叠加多个 LoRA 时总权重不宜过大（互相干扰）；
4.  **按层 / 按步数调度**：LoRA Block Weight（按 UNet 块分别设权重）、ComfyUI
    的调度，用于风格与内容分离；
5.  **与 ControlNet / IP-Adapter 组合**：见
    [ControlNet](1129_LM_Diffusion_ControlNet.md)；
6.  许可证：LoRA 的使用与分发需遵守基座与 LoRA 自身许可（Civitai 标注）。

## 训练自己的 LoRA

### 数据

| 目标          | 图片数量     | 要点                                             |
| ----------- | -------- | ---------------------------------------------- |
| **角色 / 人物** | 15–50 张  | 多角度、多表情、多服装、多背景；高质量、主体清晰；去除遮挡 / 水印；分辨率 ≥ 训练分辨率 |
| **画风**      | 50–200 张 | 同一画师 / 风格，主题多样（避免"风格 + 单一内容"耦合）                |
| **物体 / 产品** | 20–60 张  | 多视角，干净背景与多样背景混合                                |
| **概念**      | 30–100 张 | 多样性                                            |

表中三列：目标、图片数量、要点。

  - **打标（Captioning）**：每张图配文本。SD1.5 / SDXL 常用 **WD14 Tagger（标签式）** 或
    **BLIP / Florence-2 / JoyCaption / Qwen-VL（自然语言）**；Flux / SD3
    偏好**自然语言长描述**。原则：**描述"想让模型分离出去的东西"**（背景、服装、姿势），**不描述"想学进去的核心特征"**（角色的脸
    / 风格本身用触发词承载）；
  - **数据清洗与增强**：裁剪与分桶（bucket，支持多宽高比）、翻转；
  - **正则化图像（Regularization / Prior Preservation）**：同类别通用图，防止语言漂移（可选）。

### 关键超参（以 kohya\_ss / SimpleTuner / ai-toolkit 为例）

| 参数                         | 常用范围                                                                                                  | 说明                                                          |
| -------------------------- | ----------------------------------------------------------------------------------------------------- | ----------------------------------------------------------- |
| **Rank（dim）**              | 角色 / 概念 16–64；风格 32–128；Flux 常 16–64                                                                  | 越大表达力越强、越易过拟合、文件越大，见 [LoRA 秩与目标层选择](0972_LM_FT_LoRARank.md) |
| **Alpha**                  | \= rank 或 rank/2                                                                                      | 缩放系数                                                        |
| **学习率**                    | UNet $1\!\\times\!10^{-4}$（SD1.5/SDXL，Adam）；文本编码器 $\\le5\!\\times\!10^{-5}$ 或冻结；Prodigy 自适应优化器常用 LR=1 | 过高易崩，过低欠拟合                                                  |
| **Epoch / 步数**             | 总步数约 1000–3000（小数据集）；每图重复 5–20 次                                                                      | 看样图判断，保存多个检查点                                               |
| **Batch size**             | 1–4（显存限制），可梯度累积                                                                                       | —                                                           |
| **分辨率**                    | SD1.5: 512–768；SDXL: 1024；Flux: 1024                                                                  | 与基座匹配                                                       |
| **优化器**                    | AdamW8bit / Prodigy / Adafactor                                                                       | 显存与稳定性                                                      |
| **噪声偏移 / Min-SNR / 时间步采样** | 改善对比度与收敛                                                                                              | 进阶                                                          |
| **文本编码器训练**                | 可选                                                                                                    | 角色类常训练，风格类常冻结                                               |
| **混合精度**                   | BF16 / FP16；Flux 用 FP8 / NF4 + 梯度检查点降显存                                                               | 见 [微调显存估算](0987_LM_FT_MemoryEstimate.md)                    |

表中三列：参数、常用范围、说明。

### 训练流程与评估

1.  准备数据与标注 → 2. 配置训练（脚本 /
    GUI：**kohya\_ss、SimpleTuner、ai-toolkit、OneTrainer、diffusers
    `train_dtext_to_image_lora*.py`**、Civitai / 云在线训练）→ 3. **每若干 epoch
    保存检查点并生成样图** → 4. 对比选择最佳（可用 XY 图扫描权重 / 检查点）；

<!-- end list -->

  - 评估：**是否记住主体、能否被提示词控制（不"粘死"服装 / 姿势 / 背景）、与其他 LoRA / ControlNet
    的兼容、过拟合迹象（画面僵硬、重复构图、色彩异常）**；
  - 用**留出提示词**测试泛化（训练时没出现的场景 / 服装）。

## 常见问题

| 问题                      | 原因 / 对策                                                |
| ----------------------- | ------------------------------------------------------ |
| **过拟合**（总出现训练图的构图 / 背景） | 步数过多 / rank 过大 / 标注不足 / 数据多样性差 → 降步数、降 rank、改标注、增数据多样性 |
| **欠拟合**（不像）             | 步数 / 学习率过低、数据太少 → 提高训练量、检查触发词                          |
| **风格污染 / 难以控制**         | 标注把风格相关内容写进去了；多概念混训 → 改标注、分别训练                         |
| **与底模不匹配**              | 在写实底模训练却用于动漫底模 → 用目标底模训练或降权重                           |
| **脸崩 / 手崩**             | 数据质量；用 ADetailer 等后处理                                  |
| **显存不足**                | 梯度检查点、8-bit 优化器、降分辨率 / rank、FP8 / QLoRA（Flux）          |
| **合并 LoRA**（Merge）质量下降  | 使用 SVD 融合 / 逐层权重，或推理时叠加而非合并                            |

表中两列：问题、原因 / 对策。

## 管理与分发

  - 版本与元数据（`ss_*` 元信息含训练参数、底模哈希）；
  - 社区：Civitai、Hugging Face、LiblibAI（国内）、哩布哩布；
  - 安全：只加载 `.safetensors`（避免 pickle `.ckpt` 风险），见 [模型文件格式 safetensors
    GGUF](1047_LM_Deploy_FileFormats.md)；
  - **多 LoRA 服务**：在线服务动态加载适配器，见 [LoRA
    动态加载](1007_LM_Infer_DynamicLoRA.md)；
  - 肖像 / 版权：训练他人形象或受保护作品存在法律与伦理风险，见
    [版权与合规](1168_LM_Safety_Copyright.md)、[生成内容检测](1144_LM_AIGC_Detection.md)。

## Reference

  - [LoRA: Low-Rank Adaptation](https://arxiv.org/abs/2106.09685)
  - [Using LoRA for Efficient Stable Diffusion Fine-Tuning
    (HF)](https://huggingface.co/blog/lora)
  - [kohya-ss/sd-scripts](https://github.com/kohya-ss/sd-scripts) /
    [SimpleTuner](https://github.com/bghira/SimpleTuner) /
    [ai-toolkit](https://github.com/ostris/ai-toolkit)
  - [LyCORIS](https://arxiv.org/abs/2309.14859)
  - [Diffusers:
    LoRA](https://huggingface.co/docs/diffusers/training/lora)
