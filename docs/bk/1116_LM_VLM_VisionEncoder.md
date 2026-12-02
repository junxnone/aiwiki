-----

| Title     | LM VLM VisionEncoder                                   |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-02T12:12:50Z`                                 |
| Updated @ | `2026-12-02T12:12:50Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1116) |

-----

# 视觉编码器与投影层

多模态大模型（VLM / LMM）的通用结构是 **视觉编码器 + 连接器（投影层）+
语言模型**：视觉编码器把图像变成特征，连接器把特征对齐到
LLM 的词嵌入空间，LLM 统一处理"视觉 token + 文本 token"。属于 [LM
RoadMap](0858_LM_RoadMap.md)，总览见 [LM LMMs](0505_LM_LMMs.md)。

## 整体结构

``` mermaid
flowchart LR
    I["图像"] --> VE["视觉编码器（ViT：CLIP / SigLIP / InternViT）"] --> F["视觉特征：N 个 patch token"] --> C["连接器 / 投影层（MLP / Q-Former / Resampler / Pooling）"] --> V["视觉 token（对齐到 LLM 嵌入维度）"]
    T["文本提示"] --> TE["文本嵌入"] --> L["LLM（Decoder-only）"]
    V --> L --> O["文本输出"]
```

图中：图像被编码成一组视觉 token，与文本 token 拼接后送入 LLM，由 LLM 自回归生成回答。

## 视觉编码器

### ViT 切 patch

图像 $H\\times W$ 按 $P\\times P$ 切块，得到 $N=\\frac{HW}{P^2}$ 个
patch，线性投影成向量，加位置编码，经 Transformer
编码。例：$336\\times336$、$P=14$ → $N=576$ 个 token。

| 编码器                               | 特点                                                                            |
| --------------------------------- | ----------------------------------------------------------------------------- |
| **CLIP ViT-L/14（336）**            | LLaVA 经典选择，图文对齐，见 [CLIP 对比学习](1115_LM_VLM_CLIP.md)                            |
| **SigLIP / SigLIP 2**             | 更强对齐与细粒度，**当前主流**                                                             |
| **InternViT（6B）**                 | 更大的专用视觉基座（InternVL）                                                           |
| **EVA-CLIP、DINOv2**               | DINOv2 自监督，**局部 / 空间细节强**（与 CLIP 互补，常 **双编码器融合**，如 Cambrian、DeepSeek-VL 混合编码） |
| **原生分辨率 ViT（Qwen2-VL 的 NaViT 式）** | 任意分辨率，动态 token 数，见 [高分辨率与动态分辨率](1120_LM_VLM_HighResolution.md)                |
| **SAM 编码器**                       | 高分辨率分割特征（DeepSeek-VL 混合）                                                      |

表中两列：编码器、特点。

选择要点：\*\*图文对齐好（CLIP / SigLIP）\*\*利于语义理解；**自监督（DINOv2）**利于空间与细节；文档 / OCR
需要**高分辨率与文字敏感**。

## 连接器 / 投影层

作用：把视觉特征维度映射到 LLM 的隐藏维度，并控制**视觉 token 数量**。

| 方案                                       | 做法                                  | token 数       | 特点                                 |
| ---------------------------------------- | ----------------------------------- | ------------- | ---------------------------------- |
| **线性 / MLP 投影（LLaVA）**                   | 1–2 层 MLP 逐 patch 映射                | 保持 $N$（如 576） | **简单有效**；token 多，计算贵               |
| **Q-Former（BLIP-2）**                     | 一组可学习查询（如 32 个）通过交叉注意力从视觉特征中"提取"    | 固定小数量（32）     | 压缩强、对齐能力强；可能丢细节，训练复杂               |
| **Perceiver Resampler（Flamingo）**        | 可学习潜在向量交叉注意力重采样                     | 固定（如 64）      | 适合多图 / 视频                          |
| **池化 / 像素重排（Pixel Shuffle）**             | 把相邻 $2\\times2$ patch 合并到通道         | $N/4$         | **InternVL、Qwen2-VL** 使用，简单降 token |
| **C-Abstractor / Honeybee 局部保持压缩**       | 保留空间局部性的卷积式压缩                       | 可控            | 兼顾效率与细节                            |
| **交叉注意力注入（Flamingo / Llama 3.2-Vision）** | 视觉特征经交叉注意力层注入 LLM 中间层，**不占用文本序列长度** | 不占序列          | 保持 LLM 文本能力，需新增层                   |

表中四列：方案、做法、token 数、特点。

MLP 投影的数学形式：

$$ H\_v=W\_2,\\sigma\\big(W\_1 Z\_v\\big),\\quad
Z\_v\\in\\mathbb{R}^{N\\times d\_v},\\ H\_v\\in\\mathbb{R}^{N\\times
d\_{\\text{LLM}}} $$

其中：$Z\_v$ 是视觉编码器输出的 $N$ 个 patch 特征（维度 $d\_v$）；$W\_1,W\_2$
是可训练权重；$\\sigma$ 是 GELU；$H\_v$
与文本嵌入同维度（$d\_{\\text{LLM}}$），可直接拼接进 LLM 输入序列。

## 视觉 token 的代价

视觉 token 与文本一同占用上下文，并进入 Prefill：

  - 一张 $336^2$ 图 → 576 token（LLaVA-1.5）；高分辨率分块（AnyRes）后可达 2000+；
  - 视频按帧展开，token 数随帧数线性增长，见 [视频理解](1118_LM_VLM_VideoUnderstanding.md)；
  - Prefill 计算与 KV Cache 成本上升，TTFT 变长，见 [Prefill 与
    Decode](0993_LM_Infer_PrefillDecode.md)、[KV Cache
    压缩](1028_MO_Quantization_LLM_KVCompression.md)；
  - 压缩策略：像素重排、Q-Former、基于重要性的 token 剪枝 / 合并（FastV、VisionZip、ToMe）、动态分辨率。

## 训练阶段（典型 LLaVA 流程）

| 阶段                  | 训练什么                        | 数据                                                                |
| ------------------- | --------------------------- | ----------------------------------------------------------------- |
| **1 对齐预训练**         | **只训练投影层**（冻结 ViT 与 LLM）    | 图文描述对（几十万–数百万）                                                    |
| **2 视觉指令微调**        | 训练投影层 + LLM（ViT 通常冻结，或后期解冻） | 多模态指令数据（对话、VQA、推理），见 [多模态对齐与指令](1122_LM_VLM_InstructionTuning.md) |
| **3（可选）** 偏好优化 / RL | 减少幻觉、提升推理                   | 见 [DPO 与偏好优化](0976_LM_FT_DPO.md)                                  |

表中三列：阶段、训练什么、数据。分阶段的原因：先让连接器学会"翻译"，再让 LLM 学会"用"；同时避免破坏 LLM
的语言能力。现代模型（Qwen-VL、InternVL）会在中间加入大规模图文交错预训练，见
[多模态预训练数据](1121_LM_VLM_PretrainData.md)。

## 关键设计取舍

1.  **编码器是否解冻**：冻结稳定但上限受限；解冻（尤其高分辨率与文字任务）提升显著，需更多数据；
2.  **分辨率与 token 数**：文字 / 图表需要高分辨率；用动态分辨率 + 压缩平衡；
3.  **投影器复杂度**：研究发现**简单 MLP 常不逊于复杂连接器**（LLaVA-1.5），关键在**数据质量与分辨率**；
4.  **单编码器 vs 多编码器**：CLIP + DINOv2 混合可补足细节；
5.  **LLM 规模**：语言能力与推理强烈依赖 LLM 大小；
6.  **图像位置信息**：2D 位置编码 / M-RoPE（Qwen2-VL）保留空间关系；
7.  **是否保持文本能力**：训练时混入纯文本数据，防止遗忘，见 [灾难性遗忘](0964_LM_FT_Forgetting.md)。

## 评估关注

  - VQA、OCR、图表、数学视觉推理、幻觉（POPE）、综合（MMBench、MMMU、MME），见
    [多模态评测](1125_LM_VLM_Benchmarks.md)；
  - 消融：更换编码器 / 连接器 / 分辨率 / 数据，对比各基准的变化。

## Reference

  - [Visual Instruction Tuning
    (LLaVA)](https://arxiv.org/abs/2304.08485) /
    [LLaVA-1.5](https://arxiv.org/abs/2310.03744)
  - [BLIP-2 (Q-Former)](https://arxiv.org/abs/2301.12597)
  - [Flamingo](https://arxiv.org/abs/2204.14198)
  - [Cambrian-1: A Fully Open, Vision-Centric Exploration of Multimodal
    LLMs](https://arxiv.org/abs/2406.16860)
  - [Prismatic VLMs: Investigating the Design Space of
    Visually-Conditioned LMs](https://arxiv.org/abs/2402.07865)
  - [MM1: Methods, Analysis & Insights from Multimodal LLM
    Pre-training](https://arxiv.org/abs/2403.09611)
