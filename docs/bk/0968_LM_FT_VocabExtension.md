-----

| Title     | LM FT VocabExtension                                  |
| --------- | ----------------------------------------------------- |
| Created @ | `2026-12-02T10:52:35Z`                                |
| Updated @ | `2026-12-02T10:52:35Z`                                |
| Labels    | \`\`                                                  |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/968) |

-----

# 词表扩展与中文化

英文为主的基座（如早期 LLaMA）词表里中文字词很少，一个汉字常被拆成 2–3 个字节
token，导致**序列变长、推理变慢、有效上下文变短**。**词表扩展**通过加入新语言的
token 并继续训练，让模型更高效地处理该语言。属于 [LM RoadMap](0858_LM_RoadMap.md)，分词原理见 [BPE
与 SentencePiece](0910_LM_Basics_BPE.md)。

## 为什么要扩词表

| 指标                   | 含义                                              |
| -------------------- | ----------------------------------------------- |
| **压缩率（tokens / 字符）** | 越低越好；LLaMA-1 对中文约 1.5–3 token/字，中文友好词表约 0.6–0.8 |
| **推理成本**             | 与 token 数成正比；token 多 2 倍 → 成本与时延约 2 倍           |
| **有效上下文**            | 同样 4K token 能装下的汉字数更少                           |
| **训练效率**             | 同样语料 token 更多                                   |

表中两列：指标、含义。

## 流程

``` mermaid
flowchart LR
    A["目标语言语料"] --> B["训练新 SentencePiece / BPE"] --> C["与原词表合并去重"] --> D["resize embedding 与 lm_head"] --> E["新 token 嵌入初始化"] --> F["两阶段继续预训练"] --> G["SFT"]
```

图中：训练新词表并与原词表合并后，调整嵌入矩阵，再通过继续预训练让新 token 学到语义。

### 1\. 训练并合并词表

``` python
import sentencepiece as spm
spm.SentencePieceTrainer.train(input="zh_corpus.txt", model_prefix="zh", vocab_size=20000,
                               model_type="bpe", character_coverage=0.9995)
# 然后用 sentencepiece_model_pb2 把新片段追加到原模型的 pieces 中（去掉重复）
```

合并后词表大小建议**对齐到 64 或 128 的倍数**，利于 Tensor Core，见 [Tensor Core
与算力单位](0919_LM_Basics_TensorCore.md)。

### 2\. 调整嵌入

``` python
model.resize_token_embeddings(len(tokenizer))
```

新增 token 的嵌入初始化：**用其被原分词器拆成的子 token 嵌入的平均值**（比随机初始化收敛更快、更稳）。

### 3\. 两阶段训练

1.  **阶段一（预热嵌入）**：冻结 Transformer 主体，只训练 embedding 与 lm\_head（高学习率约
    $2\\times10^{-4}$），让新 token 对齐语义空间；
2.  **阶段二（全面适应）**：解冻（全参或 LoRA 并可训练嵌入层），用大规模中文 + 英文回放语料继续预训练，见
    [持续预训练](0963_LM_FT_ContinualPretrain.md)；
3.  之后做中文 SFT：指令数据 + 对齐。

## 参数量变化

新增词表带来的参数增量：

$$ \\Delta N=\\Delta V\\times d\\times(1+\\mathbb{1}\_{\\text{untied}})
$$

其中：$\\Delta V$ 是新增 token 数；$d$ 是隐藏维度；$\\mathbb{1}\_{\\text{untied}}$
在输入嵌入与输出头**不共享权重**时为 1。例如 $d=4096$、新增 20000：$\\Delta
N\\approx0.16$B（非共享时），见 [参数量计算公式](0911_LM_Basics_ParamCount.md)。

## 是否值得

  - **值得**：目标语言占比高、对推理成本敏感、基座分词器对该语言切分极碎；
  - **不一定**：基座已有良好多语言词表（Qwen、LLaMA-3 的 128K 词表对中文压缩已不错）——此时直接 CPT / SFT
    即可；
  - 风险：词表变动后原有能力会被扰动，需要**回放英文数据**，见
    [灾难性遗忘](0964_LM_FT_Forgetting.md)；与原模型的 Tokenizer
    不兼容，**无法直接复用基于原词表的投机解码草稿模型**，见
    [投机解码](0837_LM_Infer_Speculative.md)。

## 评测

  - 压缩率（tokens/字符）前后对比；
  - 中文基准：C-Eval、CMMLU、中文 MT-Bench；
  - 英文基准回归（MMLU）；
  - 生成中的乱码 / 重复率。

## Reference

  - [Efficient and Effective Text Encoding for Chinese LLaMA and
    Alpaca](https://arxiv.org/abs/2304.08177)
  - [Chinese-LLaMA-Alpaca](https://github.com/ymcui/Chinese-LLaMA-Alpaca)
  - [SentencePiece](https://github.com/google/sentencepiece)
