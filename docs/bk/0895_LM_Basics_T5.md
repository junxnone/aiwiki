-----

| Title     | LM Basics T5                                          |
| --------- | ----------------------------------------------------- |
| Created @ | `2026-12-02T10:18:09Z`                                |
| Updated @ | `2026-12-02T13:20:45Z`                                |
| Labels    | \`\`                                                  |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/895) |

-----

# Encoder-Decoder T5

**T5**（Text-to-Text Transfer Transformer，Google 2019）延续原始 Transformer 的
**Encoder-Decoder** 结构，并提出把**所有 NLP 任务统一为"文本到文本"**：输入文本带任务前缀，输出文本即答案。属于
[LM RoadMap](0858_LM_RoadMap.md)，结构对比见 [Encoder 与 Decoder
架构](0887_LM_Basics_EncoderDecoder.md)。

## 统一的文本到文本框架

``` text
翻译：    translate English to German: That is good.          → Das ist gut.
摘要：    summarize: 文章内容……                                → 摘要文本
分类：    cola sentence: The course is jumping well.          → not acceptable
回归：    stsb sentence1: ... sentence2: ...                  → 3.8
```

好处：同一模型、同一损失（交叉熵）、同一解码流程，用**任务前缀**区分任务；后来的指令微调（FLAN）、GPT 类提示正是这个思想的延伸。

## 结构

  - **Encoder**：双向自注意力，处理输入全文；
  - **Decoder**：因果自注意力 + **交叉注意力**（Query 来自解码器，Key / Value 来自编码器输出）；
  - 相对位置偏置（Relative Position Bias）代替绝对位置编码；
  - 去掉 LayerNorm 偏置，使用简化的 LayerNorm（RMS 型），Pre-Norm；
  - 词表：SentencePiece，32K；
  - 规格：Small（6000 万）、Base（2.2 亿）、Large（7.7 亿）、3B、11B。

## 预训练目标：Span Corruption

随机遮蔽若干**连续片段（span）**，每个片段在输入中替换为一个**哨兵
token**（`<extra_id_0>`…），目标输出为被遮蔽的片段序列：

``` text
原文：    Thank you for inviting me to your party last week.
输入：    Thank you <X> me to your party <Y> week.
目标：    <X> for inviting <Y> last <Z>
```

相比 BERT 的逐 token 遮蔽，span corruption 让**目标序列更短**，训练更高效，并自然适配
Encoder-Decoder。

## T5 系列

| 模型                  | 特点                                                                      |
| ------------------- | ----------------------------------------------------------------------- |
| **T5 / T5 v1.1**    | 基础版；v1.1 用 GeGLU、去掉 dropout、不混合下游任务                                     |
| **mT5**             | 多语言（101 种）                                                              |
| **ByT5**            | 字节级，无需 Tokenizer                                                        |
| **Flan-T5**         | 指令微调版本（上千个任务），零样本能力大增，**小而好用**                                          |
| **UL2**             | 混合去噪目标（R/S/X-denoiser）统一多种预训练范式                                         |
| **BART**            | 类似结构，去噪自编码，适合摘要 / 生成                                                    |
| **Whisper**         | 音频编码器 + 文本解码器的 Encoder-Decoder 语音识别，见 [语音识别 ASR](1126_LM_Speech_ASR.md) |
| **MarianMT / NLLB** | 机器翻译专用                                                                  |

表中两列：模型、特点。

## 使用

``` python
from transformers import AutoTokenizer, AutoModelForSeq2SeqLM
tok = AutoTokenizer.from_pretrained("google/flan-t5-base")
m = AutoModelForSeq2SeqLM.from_pretrained("google/flan-t5-base")
x = tok("Translate to German: How are you?", return_tensors="pt")
print(tok.decode(m.generate(**x, max_new_tokens=32)[0], skip_special_tokens=True))
```

## 为什么今天不如 Decoder-only 流行

  - 大规模下 Decoder-only 的**上下文学习、对话、推理**表现更好，工程优化（KV Cache、连续批处理）更成熟，见
    [Decoder-only GPT](0894_LM_Basics_GPT.md)；
  - Encoder-Decoder 需要区分输入与输出，**长上下文生成**与多轮对话不如自回归统一；
  - 但在**输入输出清晰分离**的任务（翻译、摘要、语音识别、结构化抽取、改写）上仍有竞争力，且**小模型 + 微调**性价比高、延迟低；
  - 另有"在预训练模型里适配"：把 Decoder-only 训练成 Prefix-LM 达到近似效果。

## 实践提示

1.  微调：Flan-T5 + LoRA 做特定任务，参数少、效果好，见 [LoRA](0406_LM_FT_LoRA.md)；
2.  BF16 训练 T5 时注意 FP16 溢出问题（T5 对 FP16 敏感，用 BF16 / FP32）；
3.  输入前缀要与预训练格式一致；
4.  推理：Encoder 只算一次，Decoder 逐步生成并缓存自注意力 KV，交叉注意力的 K/V 来自编码器输出可预先计算。

## Reference

  - [Exploring the Limits of Transfer Learning with a Unified
    Text-to-Text Transformer](https://arxiv.org/abs/1910.10683)
  - [Scaling Instruction-Finetuned Language Models
    (Flan)](https://arxiv.org/abs/2210.11416)
  - [UL2](https://arxiv.org/abs/2205.05131)
