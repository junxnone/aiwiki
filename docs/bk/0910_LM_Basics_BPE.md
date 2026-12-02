-----

| Title     | LM Basics BPE                                         |
| --------- | ----------------------------------------------------- |
| Created @ | `2026-12-02T10:26:40Z`                                |
| Updated @ | `2026-12-02T10:26:40Z`                                |
| Labels    | \`\`                                                  |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/910) |

-----

# BPE 与 SentencePiece

**BPE**（Byte Pair Encoding）是大模型最主流的子词算法；**SentencePiece** 是 Google 的
Tokenizer 工具库，支持 BPE 与 Unigram，且**不依赖预先分词**。属于 [LM
RoadMap](0858_LM_RoadMap.md)，概览见 [词表与 Token
化概览](0909_LM_Basics_Tokenization.md)。

## BPE 算法

BPE 起源于数据压缩，被用于 NMT（Sennrich 2016）与
GPT：**从字符开始，反复把最高频的相邻符号对合并为新符号**，直到达到目标词表大小。

训练示例：语料词频 `low×5, lower×2, newest×6, widest×3`（词尾加 `</w>`）：

1.  初始词表：所有字符；
2.  统计相邻对频率，最高的是 `e s`（9 次），合并为 `es`；
3.  接着 `es t` → `est`；`est </w>` → `est</w>`；`l o` → `lo`；`lo w` →
    `low`……
4.  重复到词表达标；记录**合并规则的顺序**。

<!-- end list -->

``` mermaid
flowchart LR
    A["字符序列<br/>n e w e s t"] --> B["合并最高频对 e+s → es"] --> C["n e w es t"] --> D["合并 es+t → est"] --> E["n e w est"] --> F["合并 n+e → ne ..."]
```

图中：每一步把当前最常见的相邻对并成新 token，词表逐渐增大、序列逐渐变短。

**编码（推理）**：对新文本，先拆成字符（或字节），再**按合并规则的先后顺序**依次应用，直到无规则可用。**确定性且与训练一致。**

``` python
from collections import Counter
def train_bpe(words, n_merges):
    vocab = {tuple(w) + ("</w>",): c for w, c in words.items()}
    merges = []
    for _ in range(n_merges):
        pairs = Counter()
        for sym, c in vocab.items():
            for a, b in zip(sym, sym[1:]): pairs[(a, b)] += c
        if not pairs: break
        best = pairs.most_common(1)[0][0]; merges.append(best)
        new = {}
        for sym, c in vocab.items():
            out, i = [], 0
            while i < len(sym):
                if i < len(sym) - 1 and (sym[i], sym[i+1]) == best: out.append(sym[i] + sym[i+1]); i += 2
                else: out.append(sym[i]); i += 1
            new[tuple(out)] = c
        vocab = new
    return merges
print(train_bpe({"low": 5, "lower": 2, "newest": 6, "widest": 3}, 10))
```

## Byte-level BPE

GPT-2 起使用**字节级 BPE**：先把文本按 UTF-8 编码为字节（初始词表仅 256 个），再做 BPE。优点：

  - **没有 OOV**：任何文本（含 emoji、罕见字符、乱码）都能表示；
  - 不需要 `<unk>`；
  - 多语言通用。

缺点：中文每个字 3 字节，初始阶段被拆成字节，需要足够多的合并才能得到"一个字一个
token"，所以词表大小与训练语料中的中文比例决定中文压缩率。预分词使用**正则**（如
GPT-4 的 `cl100k` 正则）把文本先切成"单词 / 数字 / 标点 / 空白"块，防止跨类别合并。

## SentencePiece

特点：

  - 直接处理**原始文本**，把空格当作普通字符（用 `▁`
    表示），**可逆**（无信息丢失），不需要语言相关的预分词——对中日文等无空格语言友好；
  - 支持两种算法：**BPE** 与 **Unigram LM**；
  - 内置规范化（NFKC）、字符覆盖率（`character_coverage`，中文常
    0.9995）、字节回退（`byte_fallback`，把未知字符拆成字节，避免 `<unk>`）；
  - 输出 `.model` 与 `.vocab`；LLaMA-1/2、T5、Mistral、Gemma 使用。

<!-- end list -->

``` python
import sentencepiece as spm
spm.SentencePieceTrainer.train(
    input="corpus.txt", model_prefix="sp", vocab_size=32000,
    model_type="bpe",                       # 或 unigram
    character_coverage=0.9995, byte_fallback=True,
    split_digits=True,                      # 数字逐位切分，利于算术
    user_defined_symbols=["<|im_start|>", "<|im_end|>"],
)
sp = spm.SentencePieceProcessor(model_file="sp.model")
print(sp.encode("大模型 tokenizer", out_type=str))            # ['▁大', '模型', '▁token', 'izer']
print(sp.decode(sp.encode("你好")))
```

## Unigram 与 WordPiece

| 算法             | 思路                                                | 使用                             |
| -------------- | ------------------------------------------------- | ------------------------------ |
| **BPE**        | 自底向上：不断合并高频对                                      | GPT 系、LLaMA 系                  |
| **WordPiece**  | 类似 BPE，但选择使**语言模型似然提升最大**的合并                      | BERT                           |
| **Unigram LM** | 自顶向下：从大词表开始，按对似然的贡献**删除**低价值子词；可输出多种切分并带概率（子词正则化） | T5、ALBERT、XLNet（SentencePiece） |

表中三列：算法、思路、使用。Unigram 可在训练时随机采样不同切分作为数据增强（subword regularization）。

## 训练自己的 Tokenizer 的要点

1.  **语料代表性**：覆盖目标语言、代码、数学符号，比例反映最终数据配比，见
    [数据配比与课程学习](0922_LM_Train_DataMixing.md)；
2.  **词表大小**：中英双语常 10 万–15 万；代码占比高需包含缩进、常见关键字；
3.  **数字处理**：逐位切分更利于算术；
4.  **特殊 token** 预留（对话、工具、多模态、思考）；
5.  **评估**：压缩率、各语言 fertility（每词 token 数）、对关键领域词的切分；
6.  **与模型绑定**：一旦预训练就不能随意更换，见 [Train
    Tokenizer](0822_LM_Train_Tokenizer.md)；
7.  **安全**：处理特殊 token 的注入，用户文本不应被解析为控制 token。

## 对比 tiktoken 与 HF tokenizers

| 库                         | 特点                                                |
| ------------------------- | ------------------------------------------------- |
| `tiktoken`                | OpenAI，Rust 实现，速度极快，仅推理                           |
| `tokenizers`（HF）          | 可训练 BPE / WordPiece / Unigram，快，被 transformers 使用 |
| `sentencepiece`           | Google，可训练，无需预分词                                  |
| `tokenmonster`、`BlockBPE` | 新方案                                               |

## Reference

  - [Neural Machine Translation of Rare Words with Subword
    Units](https://arxiv.org/abs/1508.07909)
  - [SentencePiece: A simple and language independent subword
    tokenizer](https://arxiv.org/abs/1808.06226)
  - [Language Models are Unsupervised Multitask Learners（字节级
    BPE）](https://cdn.openai.com/better-language-models/language_models_are_unsupervised_multitask_learners.pdf)
  - [Let's build the GPT Tokenizer -
    Karpathy](https://www.youtube.com/watch?v=zduSFxRajkE)
