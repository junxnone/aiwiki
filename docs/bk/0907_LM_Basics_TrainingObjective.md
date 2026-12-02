-----

| Title     | LM Basics TrainingObjective                           |
| --------- | ----------------------------------------------------- |
| Created @ | `2026-12-02T10:26:30Z`                                |
| Updated @ | `2026-12-02T13:21:13Z`                                |
| Labels    | \`\`                                                  |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/907) |

-----

# 语言模型的训练目标 CLM 与 MLM

预训练的"目标函数"决定了模型学到什么、适合什么任务。两大经典目标：**CLM（因果语言建模，自回归）** 与
**MLM（掩码语言建模，去噪）**，还有它们的变体。属于 [LM
RoadMap](0858_LM_RoadMap.md)，详见
[自回归语言建模](0902_LM_Basics_Autoregressive.md)、[Encoder-only
BERT](0893_LM_Basics_BERT.md)。

## 对比

| 维度   | CLM（Causal LM）   | MLM（Masked LM）       |
| ---- | ---------------- | -------------------- |
| 任务   | 给定前缀预测下一个 token  | 预测被遮蔽的 token         |
| 上下文  | 仅左侧（单向）          | 左右两侧（双向）             |
| 结构   | Decoder-only     | Encoder-only         |
| 损失位置 | 序列所有位置           | 仅被遮蔽的约 15%           |
| 训练效率 | 高（每个 token 都有监督） | 较低                   |
| 适合   | 生成、对话、上下文学习      | 理解、分类、检索、Embedding   |
| 代表   | GPT、LLaMA、Qwen   | BERT、RoBERTa、DeBERTa |

表中三列：维度、CLM、MLM。

$$ \\mathcal{L}*{\\text{CLM}}=-\\sum*{t}\\log p\_\\theta(x\_t\\mid
x\_{\<t}),\\qquad \\mathcal{L}*{\\text{MLM}}=-\\sum*{i\\in\\mathcal
M}\\log p\_\\theta(x\_i\\mid \\mathbf x\_{\\setminus\\mathcal M}) $$

其中：$x\_{\<t}$ 是位置 $t$ 之前的 token；$\\mathcal M$ 是被遮蔽位置集合；$\\mathbf
x\_{\\setminus\\mathcal M}$ 是遮蔽后的整句。

## 为什么 CLM 成为大模型主流

1.  **生成能力天然**：训练目标 = 推理过程，没有训练 / 推理不一致（MLM 的 `[MASK]` 在推理时不存在）；
2.  **样本效率**：每个位置都产生梯度；
3.  **统一任务形式**：任意任务都可写成"续写"；
4.  **规模化稳定**，涌现 In-context learning；
5.  工程生态（KV Cache、投机解码）围绕它展开。

## 其他预训练目标

| 目标                          | 做法                                   | 用于                                                             |
| --------------------------- | ------------------------------------ | -------------------------------------------------------------- |
| **Span Corruption**         | 遮蔽连续片段，解码器重建                         | T5，见 [Encoder-Decoder T5](0895_LM_Basics_T5.md)                |
| **Prefix LM**               | 前缀双向，后缀自回归                           | GLM、UL2                                                        |
| **FIM（Fill-in-the-Middle）** | 把文本拆成前缀/后缀/中间，重排后用 CLM 训练，让模型学会"补中间" | 代码补全（StarCoder、CodeLlama）                                      |
| **去噪自编码（Denoising）**        | 打乱、删除、遮蔽后恢复                          | BART                                                           |
| **替换 token 检测（RTD）**        | 判别每个 token 是否被替换                     | ELECTRA，样本效率高                                                  |
| **对比学习**                    | 拉近正样本、推远负样本                          | Embedding 模型，见 [CLIP 对比学习](1115_LM_VLM_CLIP.md)                |
| **多 Token 预测**              | 一次预测未来多个 token                       | 加速与表征，见 [多 Token 预测](1175_LM_Frontier_MultiTokenPrediction.md) |
| **扩散式语言建模**                 | 迭代去噪生成整段文本                           | 前沿，见 [扩散语言模型](1172_LM_Frontier_DiffusionLM.md)                 |

表中三列：目标、做法、用于。

## 混合目标与 UL2

UL2 提出混合多种去噪目标（短 span、长 span、前缀 LM），并用模式标记切换，使一个模型兼具理解与生成。现代大模型很少混用，多数只做
CLM，再靠后训练扩展能力。

## 训练细节

  - **损失掩码**：SFT 中只对**回答部分**计算 CLM 损失，提示部分 mask 为 -100，见 [指令微调 SFT
    实践](0962_LM_FT_SFT.md)；
  - **序列打包**：把多个短文档拼成定长序列，用文档边界掩码防止跨文档注意力，见 [数据 Tokenize
    与打包](0930_LM_Train_DataPacking.md)；
  - **Loss 归一化**：按 token 数平均，注意不同批次长度不同；
  - **FIM 比例**：代码模型常用 50%–90% 的样本做 FIM。

## 选择建议

  - 做**生成 / 对话 / 通用助手**：CLM；
  - 做**句向量 / 分类 / 重排序**：MLM 类编码器或对比学习；
  - 做**代码补全**：CLM + FIM；
  - 做**翻译 / 语音**：编码器-解码器（去噪 / 序列到序列）。

## Reference

  - [BERT](https://arxiv.org/abs/1810.04805) /
    [GPT-2](https://cdn.openai.com/better-language-models/language_models_are_unsupervised_multitask_learners.pdf)
  - [UL2: Unifying Language Learning
    Paradigms](https://arxiv.org/abs/2205.05131)
  - [Efficient Training of Language Models to Fill in the
    Middle](https://arxiv.org/abs/2207.14255)
  - [ELECTRA](https://arxiv.org/abs/2003.10555)
