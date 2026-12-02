-----

| Title     | LM VLM QwenVLInternVL                                  |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-02T12:13:00Z`                                 |
| Updated @ | `2026-12-02T12:13:00Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1119) |

-----

# Qwen-VL 与 InternVL

\*\*Qwen-VL（阿里）\*\*与 \*\*InternVL（上海 AI Lab）\*\*是目前最强的开源多模态模型系列之一，在
OCR、文档、图表、数学视觉推理、视频、GUI Agent 上与闭源模型竞争。二者代表了 VLM 的两种典型技术路线。属于 [LM
RoadMap](0858_LM_RoadMap.md)，基础见 [LLaVA 类架构](1117_LM_VLM_LLaVA.md)。

## Qwen-VL 系列

| 版本                   | 关键进展                                                                                                                  |
| -------------------- | --------------------------------------------------------------------------------------------------------------------- |
| **Qwen-VL（2023）**    | ViT + 位置感知的单层 cross-attention 适配器（256 token）；三阶段训练；支持 grounding（框坐标）与 OCR                                             |
| **Qwen2-VL（2024）**   | **Naive Dynamic Resolution**（任意分辨率，动态 token 数）；\*\*M-RoPE（多模态旋转位置编码）\*\*统一文本 / 图像 / 视频的位置；视频理解（20 分钟+）                |
| **Qwen2.5-VL（2025）** | **原生分辨率 ViT**（窗口注意力 + RMSNorm / SwiGLU）、**绝对时间编码**（视频定位到秒）、更强文档 / 图表 / 解析、**Agent 能力**（手机 / 电脑操控）、3B / 7B / 32B / 72B |
| **Qwen3-VL / Omni**  | 更强推理，**Qwen2.5-Omni**：同时处理文本 / 图像 / 音频 / 视频并生成文本与语音（Thinker-Talker），见 [全模态与实时语音](1128_LM_Speech_Omni.md)              |

表中两列：版本、关键进展。

### 关键技术

**动态分辨率**：不再把图像缩放到固定 $336^2$，而是按原始宽高（以 28 像素为单位）切 patch，`min_pixels /
max_pixels` 控制 token 范围；$H\\times W$ 的图产生约 $\\frac{HW}{28^2}$ 个 token（含
$2\\times2$ patch 合并），文字小图保持清晰，见
[高分辨率与动态分辨率](1120_LM_VLM_HighResolution.md)。

**M-RoPE**：把 RoPE 的旋转维度拆成**时间 / 高 / 宽**三组：

$$ \\text{pos}(t\_i)=(,p\_t,\\ p\_h,\\ p\_w,) $$

其中：文本 token 三个分量相同（退化为普通 1D RoPE）；图像 token 的 $p\_t$ 固定、$(p\_h,p\_w)$ 为
2D 网格位置；视频 token 的 $p\_t$ 随帧递增。这样模型能自然表达**空间结构与时间顺序**，见 [RoPE
位置编码](0896_LM_Basics_RoPE.md)。

**绝对时间编码（Qwen2.5-VL）**：视频的 $p\_t$ 与**真实时间戳**对应（而非帧序号），使不同 fps
下时间尺度一致，能精确定位"第几秒"。

**Grounding 与 Agent**：用 `<|box_start|>(x1,y1),(x2,y2)<|box_end|>`
输出绝对坐标框、点；支持 GUI 元素定位与动作，见
[浏览器与电脑操控](1093_LM_Agent_ComputerUse.md)、[GUI
与屏幕理解](1124_LM_VLM_GUIUnderstanding.md)。

## InternVL 系列

| 版本                   | 关键进展                                                                                                |
| -------------------- | --------------------------------------------------------------------------------------------------- |
| **InternVL 1.0**     | 把视觉编码器扩到 **6B（InternViT-6B）**，与 LLM 通过 QLLaMA 对齐                                                    |
| **InternVL 1.5**     | **动态高分辨率**：图像切成 $448^2$ 分块（最多 40 块）+ 缩略图；**Pixel Shuffle** 把每块 1024 → 256 token；中英双语 OCR 数据         |
| **InternVL 2 / 2.5** | 渐进式扩展（小 ViT 对齐大 LLM、渐进缩放训练）、数据质量过滤；覆盖 1B–78B；视频 / 多图                                                |
| **InternVL 3 / 3.5** | **原生多模态预训练**（文本与多模态一起预训练，而非先训语言再适配）、可变视觉位置编码 V2PE、\*\*混合偏好优化（MPO）\*\*与推理增强（Cascade RL），部分指标逼近顶尖闭源模型 |

表中两列：版本、关键进展。

### 关键技术

**动态高分辨率分块**：按宽高比选网格 $(m\\times n)$，切成若干 $448\\times448$ 块，各块独立过
InternViT，再加一张全局缩略图；每块 1024 patch 经 **Pixel Shuffle**（$2\\times2$
邻域合并到通道，再线性投影）压成 256 token，既保留细节又控制长度。

**渐进训练（InternVL 2.x）**：先用**小 LLM** 训练大视觉编码器与对齐，再换**大 LLM**——降低训练成本，并使
InternViT 可复用于不同 LLM。

**原生多模态预训练（InternVL 3）**：单阶段将纯文本与多模态数据混合预训练，避免"先文本后适配"带来的语言能力遗忘与对齐复杂，见
[多模态预训练数据](1121_LM_VLM_PretrainData.md)。

**偏好优化与测试时扩展**：MPO（偏好 + 质量 + 生成联合损失）降低幻觉；用 VisualPRM 做 Best-of-N，见 [DPO
与偏好优化](0976_LM_FT_DPO.md)、[过程奖励 PRM](0984_LM_FT_PRM.md)。

## 对比

| 维度          | Qwen-VL（2/2.5）                   | InternVL（2.5/3）                 |
| ----------- | -------------------------------- | ------------------------------- |
| 分辨率策略       | **原生动态分辨率**（任意宽高，ViT 直接处理变长序列）   | **分块（tiling）+ 缩略图**，每块固定 448    |
| 视觉 token 压缩 | $2\\times2$ patch 合并（MLP merger） | Pixel Shuffle（$2\\times2$ → 通道） |
| 位置编码        | **M-RoPE**（时间 / 高 / 宽）           | 视觉块位置 + V2PE（InternVL 3）        |
| 视频          | 原生、动态 fps、绝对时间                   | 帧采样 + 分块，支持多帧                   |
| LLM 基座      | Qwen2.5 / Qwen3                  | InternLM / Qwen / 多基座（可换）       |
| 规模          | 3B–72B（+ MoE、Omni）               | 1B–78B（+ 视觉编码器单独开放）             |
| 特色          | Agent / 文档解析 / Omni 语音           | 极强 OCR 与推理基准、模型谱系全              |
| 许可          | 多为 Apache-2.0（72B 用 Qwen 许可）     | MIT / 随基座 LLM 许可                |

表中三列：维度、Qwen-VL、InternVL。

## 使用与部署

``` python
# Qwen2.5-VL 推理（Transformers）
from transformers import Qwen2_5_VLForConditionalGeneration, AutoProcessor
from qwen_vl_utils import process_vision_info
model = Qwen2_5_VLForConditionalGeneration.from_pretrained("Qwen/Qwen2.5-VL-7B-Instruct", torch_dtype="auto", device_map="auto")
proc = AutoProcessor.from_pretrained("Qwen/Qwen2.5-VL-7B-Instruct", min_pixels=256*28*28, max_pixels=1280*28*28)   # 控制视觉 token 范围
messages = [{"role": "user", "content": [{"type": "image", "image": "invoice.png"}, {"type": "text", "text": "提取发票的抬头、日期、金额，输出 JSON。"}]}]
text = proc.apply_chat_template(messages, tokenize=False, add_generation_prompt=True)
images, videos = process_vision_info(messages)
inputs = proc(text=[text], images=images, videos=videos, padding=True, return_tensors="pt").to(model.device)
out = model.generate(**inputs, max_new_tokens=256)
```

  - 服务：**vLLM / SGLang / LMDeploy** 支持二者，OpenAI 兼容多模态接口，见
    [vLLM](1015_LM_Infer_vLLM.md)、[API 兼容 OpenAI
    接口](1060_LM_Deploy_OpenAIAPI.md)；
  - **控制 token**：`max_pixels` / 分块数直接决定显存与延迟，文字密集图加大，普通图缩小，见
    [推理成本估算](1014_LM_Infer_CostEstimate.md)；
  - 量化：AWQ / GPTQ / FP8 版本可用；视觉塔通常保留高精度，见
    [量化精度评估](1029_MO_Quantization_LLM_Evaluation.md)；
  - 微调：LLaMA-Factory / ms-swift / Unsloth 支持 LoRA 微调，见
    [微调框架对比](0986_LM_FT_Frameworks.md)。

## 选型建议

| 场景                            | 建议                                                                                        |
| ----------------------------- | ----------------------------------------------------------------------------------------- |
| **文档 / 发票 / 表格 / 截图**（OCR 密集） | Qwen2.5-VL / InternVL（提高 `max_pixels`），或专用文档模型，见 [文档与 OCR 理解](1123_LM_VLM_DocumentOCR.md) |
| **GUI / 手机 / 电脑 Agent**       | Qwen2.5-VL（原生 grounding 与 Agent）、UI-TARS                                                  |
| **视频理解**                      | Qwen2.5-VL、InternVL 2.5+                                                                  |
| **端侧 / 低显存**                  | Qwen2.5-VL-3B、InternVL 1B–2B、MiniCPM-V，见 [端侧与手机部署](1043_LM_Deploy_Mobile.md)              |
| **追求榜单上限**                    | InternVL3 78B、Qwen2.5-VL-72B                                                              |
| **需要语音输入输出**                  | Qwen2.5-Omni                                                                              |

表中两列：场景、建议。以**自有评测集**实测为准，见 [多模态评测](1125_LM_VLM_Benchmarks.md)。

## Reference

  - [Qwen2-VL](https://arxiv.org/abs/2409.12191) /
    [Qwen2.5-VL](https://arxiv.org/abs/2502.13923) /
    [Qwen-VL](https://arxiv.org/abs/2308.12966)
  - [InternVL](https://arxiv.org/abs/2312.14238) /
    [InternVL 1.5](https://arxiv.org/abs/2404.16821) /
    [InternVL3](https://arxiv.org/abs/2504.10479)
  - [Qwen2.5-Omni](https://arxiv.org/abs/2503.20215)
  - [QwenLM/Qwen3-VL GitHub](https://github.com/QwenLM/Qwen3-VL) /
    [OpenGVLab/InternVL](https://github.com/OpenGVLab/InternVL)
