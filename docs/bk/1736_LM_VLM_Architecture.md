-----

| Title     | LM VLM Architecture                                    |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-07T14:41:06Z`                                 |
| Updated @ | `2026-12-07T15:01:03Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1736) |

-----

# VLM 架构：视觉编码器与投影层

视觉语言模型（VLM）让大语言模型“看见”图像。主流架构由三部分组成：视觉编码器、投影层（连接器）、语言模型。总览见 [VLM
总览](0506_LM_VLM.md)，具体实现见 [LLaVA](1117_LM_VLM_LLaVA.md)。

## 整体结构

``` mermaid
flowchart LR
    I[图像] --> VE["视觉编码器 (CLIP ViT 等, 通常冻结)"]
    VE --> F["patch 特征 N x D_v"]
    F --> P["投影层 / 连接器"]
    P --> V["视觉 token N' x D_llm"]
    T[文本] --> TK["分词 + 嵌入"]
    V --> C[拼接]
    TK --> C
    C --> L["LLM 解码器"]
    L --> O[文本输出]
```

图中：图像经视觉编码器得到 patch 特征，投影层把它映射到 LLM 的词嵌入空间成为“视觉 token”，与文本 token 拼接后由
LLM 自回归生成回答。

## 视觉编码器

| 编码器                                       | 特点                                                                    |
| ----------------------------------------- | --------------------------------------------------------------------- |
| CLIP ViT-L/14（[CLIP](0448_paper_CLIP.md)） | 与文本对齐，最常用（LLaVA）                                                      |
| SigLIP                                    | 用 sigmoid 损失的对比学习，效果更好，PaliGemma、较新 VLM 采用                            |
| EVA-CLIP / InternViT                      | 更大的编码器，InternVL 把编码器扩展到数十亿参数                                          |
| DINOv2                                    | 密集特征更好，见 [DINOv2](1679_ML_SSL_DINOv2.md)，常与 CLIP 混合使用（Cambrian、Eagle） |
| 从头训练的 / 原生分辨率                             | Qwen2-VL 的 ViT 支持任意分辨率                                                |

表中是常见视觉编码器。设计要点：

  - 取哪层的特征：多数取倒数第二层（最后一层偏向对比学习的全局语义，丢失细节）。
  - 分辨率：CLIP 常用 224/336，细节（文字、图表）不足，所以需要高分辨率方案（见下）。
  - 是否冻结：第一阶段通常冻结，第二阶段可解冻微调，视觉编码器的 [迁移](1676_ML_Transfer_Finetune.md)
    策略类似。

## 投影层（连接器）

作用：把视觉特征（维度 $D\_v$）映射到 LLM 嵌入空间（维度 $D\_{llm}$），并可压缩 token 数量。

| 类型                  | 做法                                 | 特点                                 |
| ------------------- | ---------------------------------- | ---------------------------------- |
| 线性层                 | 一个 $D\_v\\to D\_{llm}$ 线性层         | LLaVA-1.0，简单有效                     |
| MLP                 | 两层 MLP + GELU                      | LLaVA-1.5，效果更好，仍保持全部 token         |
| Q-Former            | 一组可学习查询通过交叉注意力提取固定数量（如 32）视觉 token | BLIP-2，压缩 token，信息可能损失             |
| Perceiver Resampler | 类似，用交叉注意力把可变长度特征压成固定长度             | Flamingo                           |
| 池化 / 像素重排           | 对 patch 做 2×2 合并，token 数减 4 倍      | InternVL、Qwen2-VL 的 patch merger   |
| 交叉注意力注入             | 在 LLM 层间插入图像交叉注意力层                 | Flamingo、Llama 3.2 Vision；不占用上下文长度 |

表中对比各连接方式。MLP 投影在“保留所有 token”方向上简单且强，Q-Former 在压缩与效率上有优势。

投影的形式（MLP）：

$$ H\_v=W\_2,\\sigma(W\_1 Z\_v+b\_1)+b\_2 $$

其中：

  - $Z\_v\\in\\mathbb R^{N\\times D\_v}$：视觉编码器输出的 patch
    特征；$W\_1,W\_2$：线性层权重，$b\_1,b\_2$ 为偏置
  - $\\sigma$：GELU 激活；$H\_v\\in\\mathbb R^{N\\times D\_{llm}}$：作为视觉
    token 输入 LLM 的嵌入

## 高分辨率与 token 数量

每张图 576 个 token（336 分辨率、14 的 patch）已占用大量上下文，高分辨率时更多。

  - AnyRes / 动态切片（LLaVA-NeXT、InternVL）：把高分辨率图切成若干个 336 的子图 +
    一张缩略图，各自编码后拼接；
  - 原生分辨率（Qwen2-VL）：ViT 直接处理任意分辨率，token 数随尺寸变化，配合 2D-RoPE 位置编码；
  - Token 压缩 / 剪枝：对冗余视觉 token 合并或丢弃（FastV、PruMerge），降低推理成本。

## 训练阶段

1.  **对齐预训练**：冻结视觉编码器和 LLM，只训练投影层，用图文对（如 LAION-CC-SBU 的 558K 子集）；
2.  **指令微调**：解冻 LLM（及可选编码器），用多轮视觉指令数据（对话、描述、推理、OCR/VQA 等）；
3.  可选：偏好优化（DPO）以减少幻觉。

损失：只在回答部分的文本 token 上计算自回归交叉熵。

## 选型与实践

  - 需要读文字、图表：选高分辨率（原生分辨率或 AnyRes）模型，如 Qwen2-VL、InternVL，对应 [文档
    VQA](1737_LM_VLM_DocVQA.md)。
  - 部署成本：视觉 token 数量决定首 token 延迟，考虑压缩连接器与量化。
  - 微调自有数据：先固定视觉编码器，仅用 LoRA 微调 LLM 与投影层，见 [LoRA](0406_LM_FT_LoRA.md)。

## Reference

  - [Liu et al., Visual Instruction Tuning
    (LLaVA)](https://arxiv.org/abs/2304.08485)
  - [Li et al., BLIP-2](https://arxiv.org/abs/2301.12597)
  - [Alayrac et al., Flamingo](https://arxiv.org/abs/2204.14198)
  - [Zhai et al., Sigmoid Loss for Language Image Pre-Training
    (SigLIP)](https://arxiv.org/abs/2303.15343)
  - [Wang et al., Qwen2-VL](https://arxiv.org/abs/2409.12191)
