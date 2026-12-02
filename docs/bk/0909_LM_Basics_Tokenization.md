-----

| Title     | LM Basics Tokenization                                |
| --------- | ----------------------------------------------------- |
| Created @ | `2026-12-02T10:26:37Z`                                |
| Updated @ | `2026-12-02T10:26:37Z`                                |
| Labels    | \`\`                                                  |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/909) |

-----

# 词表与 Token 化概览

模型处理的不是字符串，而是 **token 序列**。**Tokenizer（分词器）** 负责文本 ↔ token id
的双向转换。分词方式决定词表大小、序列长度、多语言效率，也影响成本与某些"奇怪"的失败。属于 [LM
RoadMap](0858_LM_RoadMap.md)，算法细节见 [BPE 与
SentencePiece](0910_LM_Basics_BPE.md)，训练侧见 [Train
Tokenizer](0822_LM_Train_Tokenizer.md)。

## 为什么不用字符或单词

| 粒度              | 词表          | 序列长度   | 问题                                 |
| --------------- | ----------- | ------ | ---------------------------------- |
| **字符 / 字节**     | 小（几十–256）   | **很长** | 注意力 $O(T^2)$ 代价高，难学到语义             |
| **单词**          | 巨大（几十万–百万）  | 短      | 未登录词（OOV）、形态变化爆炸、参数量大              |
| **子词（Subword）** | 中（3 万–25 万） | 适中     | 兼顾两者：常见词一个 token，生僻词拆成片段，**无 OOV** |

表中四列：粒度、词表、序列长度、问题。现代 LLM 几乎都用**子词**（BPE / Unigram / WordPiece）或**字节级
BPE**。

## 流程

``` mermaid
flowchart LR
    A["原始文本"] --> B["规范化<br/>Unicode NFKC、空白"] --> C["预分词<br/>按空格 / 正则切分"] --> D["子词切分<br/>BPE 合并规则"] --> E["映射为 ids"]
    E --> F["加特殊 token<br/>bos eos 角色标记"]
    F --> G["模型输入"]
    G --> H["输出 ids"] --> I["detokenize 还原文本"]
```

图中：文本经规范化、预分词、子词切分后映射成整数 id，加上特殊 token
送入模型；输出时反向还原。分词是**确定性的预处理步骤**，与模型权重独立，但必须与训练时一致。

## 常见 Tokenizer 实现

| 名称                           | 算法                                    | 使用者                                  |
| ---------------------------- | ------------------------------------- | ------------------------------------ |
| GPT-2/3/4（tiktoken）          | 字节级 BPE                               | OpenAI；`cl100k_base`、`o200k_base` 词表 |
| SentencePiece（BPE / Unigram） | 直接对原始文本（含空白）训练，语言无关                   | LLaMA-1/2、T5、Mistral、Gemma           |
| HF `tokenizers`              | 快速的 BPE / WordPiece / Unigram         | 多数 HF 模型                             |
| WordPiece                    | 最大化似然的合并                              | BERT                                 |
| LLaMA-3 / Qwen               | tiktoken 风格字节级 BPE，词表 12.8 万 / 15.2 万 | 大词表提升多语言与压缩率                         |

表中三列：名称、算法、使用者。

## 词表大小的权衡

词表更大：

  - 同一文本 **token 数更少** → 序列短，推理快、上下文"更长"、API 成本低；
  - 对多语言 / 中文 / 代码更友好；
  - 但 Embedding 与输出头参数增加（$V\\times d$），输出 softmax 更贵，罕见 token 训练不足。

趋势：从 3.2 万（LLaMA-2）→ 12.8 万（LLaMA-3）→ 15 万–25 万。**压缩率**（字符 / token）是衡量
Tokenizer 效率的核心指标：

$$ \\text{压缩率} = \\frac{\\text{字符数}}{\\text{token 数}} $$

其中：分子是原文字符数；分母是切分后的 token 数。英文约 4 字符/token；中文在 GPT-2 词表下约 0.5–1
字/token，在 Qwen 等中文友好词表下约 1.4–1.8 字/token。

## 特殊 token

  - `<bos>` / `<eos>`：序列开头 / 结束；
  - `<pad>`：对齐；`<unk>`：未知（字节级 BPE 不需要）；
  - **对话角色标记**：`<|im_start|>`、`<|start_header_id|>` 等，见 [Prompt
    与上下文](0906_LM_Basics_PromptContext.md)；
  - **FIM**、**工具调用**、**图像占位**、**思考**（`<think>`）等任务 token；
  - 在 Tokenizer 中**特殊 token 不会被拆分**，且要避免用户输入中包含特殊 token 字符串导致注入（安全问题）。

## Token 化带来的"怪现象"

1.  **数字**：不同长度的数字被切成不一致的块（`12345` → `123`+`45`），算术差；一些模型改为**逐位切分**；
2.  **字符级任务**：数字母、反转字符串、拼写，模型看不到字符，常出错，见
    [大模型的局限与幻觉](0874_LM_Intro_Limitations.md)；
3.  **空格与大小写**：`  hello ` 与 `hello` 是不同 token；
4.  **多语言不公平**：低资源语言 token 数多 → 更贵、更短的有效上下文；
5.  **Glitch token**：训练里极少出现的 token（如 `SolidGoldMagikarp`）嵌入未训练好，引发异常行为；
6.  **代码缩进**：连续空白是否合并为单 token 影响代码模型效率。

## 工具

``` python
import tiktoken
enc = tiktoken.get_encoding("cl100k_base")
ids = enc.encode("大模型 tokenizer 测试")
print(len(ids), ids, [enc.decode([i]) for i in ids])       # token 数与每个 token 对应的片段

from transformers import AutoTokenizer
tok = AutoTokenizer.from_pretrained("Qwen/Qwen2.5-7B-Instruct")
print(tok.tokenize("Hello, 世界！"), tok("Hello")["input_ids"], tok.vocab_size)
```

在线工具：OpenAI Tokenizer、`tiktokenizer`。**估算费用与上下文占用要用对应模型的 Tokenizer**，见
[商业模式与 API 计费](0870_LM_Intro_APIPricing.md)。

## 与其他环节的关系

  - **模型更换 Tokenizer** 需要重新训练 Embedding；**词表扩展**（加中文词）见
    [词表扩展与中文化](0957_LM_FT_VocabExtension.md)；
  - **蒸馏**：教师 / 学生词表不同要做对齐，见 [LLM 白盒蒸馏](0696_MO_KD_LLM_WhiteBox.md)；
  - **PPL 比较**必须同一 Tokenizer，见 [困惑度
    Perplexity](0903_LM_Basics_Perplexity.md)；
  - **多模态**：图像 / 音频被编码为离散或连续 token，见
    [视觉编码器与投影层](1105_LM_VLM_VisionEncoder.md)。

## Reference

  - [Neural Machine Translation of Rare Words with Subword Units
    (BPE)](https://arxiv.org/abs/1508.07909)
  - [SentencePiece](https://arxiv.org/abs/1808.06226)
  - [tiktoken](https://github.com/openai/tiktoken)
  - [Hugging Face Tokenizers](https://huggingface.co/docs/tokenizers)
