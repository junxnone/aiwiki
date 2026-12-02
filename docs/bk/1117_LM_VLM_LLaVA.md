-----

| Title     | LM VLM LLaVA                                           |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-02T12:12:53Z`                                 |
| Updated @ | `2026-12-02T12:12:53Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1117) |

-----

# LLaVA 类架构

**LLaVA**（Large Language and Vision Assistant，2023）用最朴素的方案——**CLIP 视觉编码器
+ 线性 / MLP 投影 + LLM（Vicuna / LLaMA）**，加上 GPT-4
生成的视觉指令数据，就得到了强大的开源多模态助手。LLaVA
架构成为开源 VLM 的事实模板。属于 [LM RoadMap](0858_LM_RoadMap.md)，组件细节见
[视觉编码器与投影层](1116_LM_VLM_VisionEncoder.md)。

## 架构

``` mermaid
flowchart LR
    I["图像"] --> CLIP["CLIP ViT-L/14（冻结）"] --> Z["Zv：576 个 patch 特征"] --> P["投影 W（线性 / 2 层 MLP）"] --> Hv["视觉 token Hv"]
    Q["指令文本 Xq"] --> Hq["文本 token Hq"]
    Hv --> LLM["LLM（Vicuna / LLaMA / Qwen / Mistral）"]
    Hq --> LLM --> A["回答 Xa"]
```

图中：视觉 token 与文本 token 拼接成统一序列，LLM 对回答部分自回归预测；训练目标与语言模型一致。

训练目标（只对回答 token 算损失）：

$$ \\mathcal{L}=-\\sum\_{t\\in\\text{answer}}\\log
p\_\\theta\\big(x\_t\\mid H\_v,,H\_q,,x\_{\<t}\\big) $$

其中：$H\_v$ 是投影后的视觉 token；$H\_q$ 是指令文本 token；$x\_t$ 是回答的第 $t$ 个
token；只在回答位置计算损失（与 [指令微调 SFT 实践](0962_LM_FT_SFT.md) 相同）。

## 版本演进

| 版本                                      | 主要改动                                                                                 | 效果                                          |
| --------------------------------------- | ------------------------------------------------------------------------------------ | ------------------------------------------- |
| **LLaVA（v1）**                           | CLIP-L/14 + 线性投影 + Vicuna；**158K GPT-4 生成的视觉指令**（对话 / 详细描述 / 复杂推理）                   | 证明"简单架构 + 好指令数据"可行                          |
| **LLaVA-1.5**                           | 线性层 → **2 层 MLP**；CLIP 336px；加入学术 VQA 数据与**响应格式提示**（"回答用单个单词"）；约 1.2M 数据，8×A100 一天训完 | 11 个基准 SOTA，成为强基线                           |
| **LLaVA-1.6 / NeXT**                    | **AnyRes**：高分辨率图切成网格分块 + 全局缩略图；更强 LLM（Mistral / Yi / Llama-3）                        | 分辨率最高 672×672 等效，OCR / 图表大幅提升               |
| **LLaVA-OneVision**                     | 统一图像 / 多图 / 视频，Qwen2 + SigLIP；任务迁移                                                   | 单模型多场景                                      |
| **LLaVA-Video / LLaVA-NeXT-Interleave** | 视频与图文交错                                                                              | 见 [视频理解](1118_LM_VLM_VideoUnderstanding.md) |

表中三列：版本、主要改动、效果。

### AnyRes（高分辨率）

把大图按预设宽高比选择最佳网格（如 $2\\times2$、$1\\times3$），切成若干 $336^2$ 子图分别过
ViT，加一张**降采样的全局图**，各块特征拼接（有时加换行 token 表示空间布局）。视觉 token 数从
576 增至 2000+，细节提升但成本变高，见 [高分辨率与动态分辨率](1120_LM_VLM_HighResolution.md)。

## 训练数据：GPT-4 合成视觉指令

LLaVA 的关键创新：用**纯文本 GPT-4** 基于 COCO 的**图像描述 + 目标框**文本，生成三类指令数据：

| 类型                             | 内容           |
| ------------------------------ | ------------ |
| **对话（Conversation）**           | 关于图像的多轮问答    |
| **详细描述（Detailed description）** | 长篇图像描述       |
| **复杂推理（Complex reasoning）**    | 需要推理的问题与分步回答 |

表中两列：类型、内容。这条路线被后续广泛采用（ShareGPT4V、ALLaVA、LLaVA-OneVision 数据），见
[多模态预训练数据](1121_LM_VLM_PretrainData.md)、[多模态对齐与指令](1122_LM_VLM_InstructionTuning.md)。

## 两阶段训练（LLaVA 配方）

1.  **特征对齐预训练**：冻结 ViT 与 LLM，只训练投影层，数据为 \~558K 图文描述对（LCS-558K），学习率约
    $1\\times10^{-3}$，1 个 epoch；
2.  **端到端微调**：冻结 ViT，**训练投影层 + 全部 LLM 参数**，数据为 \~665K
    混合指令（LLaVA-Instruct、VQAv2、GQA、OCR-VQA、TextCaps、RefCOCO、ShareGPT
    文本），学习率约 $2\\times10^{-5}$，1 epoch。

资源：LLaVA-1.5-13B 约 8×A100 一天；可用 LoRA / QLoRA 显著降低，见 [LoRA
秩与目标层选择](0972_LM_FT_LoRARank.md)。

## 同类开源架构

| 模型                                                                              | 特点                                                                             |
| ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------ |
| **MiniGPT-4 / BLIP-2 / InstructBLIP**                                           | Q-Former 连接器，早期代表                                                              |
| **Qwen-VL / Qwen2(.5)-VL**                                                      | 动态分辨率、M-RoPE、视频、Agent 能力，见 [Qwen-VL 与 InternVL](1119_LM_VLM_QwenVLInternVL.md) |
| **InternVL 1–3**                                                                | 大 InternViT + Pixel Shuffle，强 OCR / 推理                                         |
| **Idefics2 / 3、Cambrian、Molmo、Phi-3.5-Vision、MiniCPM-V、DeepSeek-VL(2)、Pixtral** | 各有侧重（数据、效率、端侧、MoE）                                                             |
| **Llama 3.2-Vision**                                                            | 交叉注意力注入，冻结 LLM 保持文本能力                                                          |
| **PaliGemma / Gemma 3**                                                         | SigLIP + Gemma，Prefix-LM 式全注意力                                                 |
| **CogVLM**                                                                      | 视觉专家（独立视觉 QKV / FFN）深度融合                                                       |

表中两列：模型、特点。

## 使用与部署

``` python
from transformers import LlavaNextProcessor, LlavaNextForConditionalGeneration
import torch
proc = LlavaNextProcessor.from_pretrained("llava-hf/llava-v1.6-mistral-7b-hf")
model = LlavaNextForConditionalGeneration.from_pretrained("llava-hf/llava-v1.6-mistral-7b-hf", torch_dtype=torch.float16, device_map="auto")
prompt = "[INST] <image>\n这张图里有什么？请详细描述。 [/INST]"
inputs = proc(images=img, text=prompt, return_tensors="pt").to(model.device)
print(proc.decode(model.generate(**inputs, max_new_tokens=200)[0], skip_special_tokens=True))
```

  - 服务化：vLLM / SGLang 支持多模态输入（OpenAI 兼容 `image_url`），见
    [vLLM](1015_LM_Infer_vLLM.md)、[API 兼容 OpenAI
    接口](1060_LM_Deploy_OpenAIAPI.md)；
  - 视觉 token 多 → Prefill 重，注意 TTFT 与显存；
  - llama.cpp 支持多模态（`llama-mtmd-cli`），见
    [llama.cpp](1018_LM_Infer_LlamaCpp.md)。

## 常见问题与改进方向

1.  **幻觉**（描述图中不存在的物体）：POPE 基准量化；缓解：高质量数据、偏好优化（RLHF-V、POVID）、对比解码（VCD），见
    [多模态评测](1125_LM_VLM_Benchmarks.md)；
2.  **OCR / 文字密集图弱**：提高分辨率、加入文档数据，见 [文档与 OCR
    理解](1123_LM_VLM_DocumentOCR.md)；
3.  **空间 / 计数 / 细粒度推理弱**：数据与更强编码器；
4.  **遗忘文本能力**：混入文本数据；
5.  **多图 / 视频**：位置与时序建模；
6.  **token 成本**：压缩与剪枝。

## Reference

  - [Visual Instruction Tuning
    (LLaVA)](https://arxiv.org/abs/2304.08485)
  - [Improved Baselines with Visual Instruction Tuning
    (LLaVA-1.5)](https://arxiv.org/abs/2310.03744)
  - [LLaVA-NeXT](https://llava-vl.github.io/blog/2024-01-30-llava-next/)
  - [LLaVA-OneVision](https://arxiv.org/abs/2408.03326)
  - [LLaVA GitHub](https://github.com/haotian-liu/LLaVA)
