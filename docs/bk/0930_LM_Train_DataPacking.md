-----

| Title     | LM Train DataPacking                                  |
| --------- | ----------------------------------------------------- |
| Created @ | `2026-12-02T10:32:11Z`                                |
| Updated @ | `2026-12-02T13:22:01Z`                                |
| Labels    | \`\`                                                  |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/930) |

-----

# 数据 Tokenize 与打包

清洗后的文本要变成模型能直接读取的**定长 token 序列批次**。这一步包括：**Tokenize、拼接 /
打包（packing）、截断与填充、文档边界处理、分片写出**。做对了能显著提升训练吞吐，做错会引入跨文档污染或浪费算力。属于
[LM RoadMap](0858_LM_RoadMap.md)，格式见
[语料格式与存储](0927_LM_Train_CorpusFormat.md)。

## 流程

``` mermaid
flowchart LR
    A["清洗后文档"] --> B["Tokenize<br/>并行，加 bos / eos"] --> C["拼接成长 token 流<br/>文档之间用 eos 分隔"] --> D["切成定长序列<br/>长度 = 上下文窗口 T"] --> E["打乱并分片写出<br/>uint16/32 bin + 索引"]
    E --> F["训练 DataLoader<br/>按序列读取 batch"]
```

图中：文档被 Tokenize 后拼成一条长长的 token 流，按训练上下文长度 $T$ 切片，全局打乱后写成分片；训练时顺序 / 随机读取。

## 三种处理长度不齐的方式

| 方式                               | 做法                                | 优缺点                                        |
| -------------------------------- | --------------------------------- | ------------------------------------------ |
| **填充（Padding）**                  | 每个样本补 `<pad>` 到相同长度               | 简单；**浪费算力**（填充 token 参与计算），短样本多时利用率低       |
| **拼接 + 切分（Concatenate & chunk）** | 所有文档连成流，按 $T$ 切片                  | **预训练标准做法**，没有 pad 浪费；一个序列可能包含多个文档片段，文档被截断 |
| **打包（Packing）+ 掩码**              | 把多个短样本装进同一序列，并用**文档边界掩码**防止跨文档注意力 | 高利用率且无污染；实现复杂，SFT 中常用                      |

表中三列：方式、做法、优缺点。

### 拼接 + 切分

``` python
from itertools import chain
def tokenize(batch, tok):
    ids = tok(batch["text"], add_special_tokens=False)["input_ids"]
    return {"ids": [x + [tok.eos_token_id] for x in ids]}       # 每篇结尾加 eos，作为文档分隔

def group(batch, T=4096):
    flat = list(chain.from_iterable(batch["ids"]))               # 拼成长流
    n = (len(flat) // T) * T                                     # 丢弃不满一个窗口的尾巴
    return {"input_ids": [flat[i:i+T] for i in range(0, n, T)]}

# ds = ds.map(lambda b: tokenize(b, tok), batched=True, num_proc=32, remove_columns=["text"]).map(group, batched=True)
```

问题：同一序列里**后一篇文档的 token
会"看到"前一篇**（因果注意力不区分来源）。对预训练影响小（甚至被认为有一定好处），但严谨做法可加**文档掩码**。

### 文档内掩码（Intra-document masking）

在注意力里加块对角因果掩码，使每个文档只关注自身的前文；同时 **RoPE 位置从每篇文档起点重置**：

$$ M\_{ij}=\\begin{cases}0 & \\text{doc}(i)=\\text{doc}(j)\\ \\wedge\\
j\\le i\\ -\\infty & \\text{否则}\\end{cases} $$

其中：$\\text{doc}(i)$ 是位置 $i$ 所属文档编号；只有同文档且不晚于当前位置的 token 可见。LLaMA-3
技术报告使用了该掩码，在\*\*长序列（8K+）\*\*训练里收益更明显。FlashAttention 的
**varlen** 接口（`cu_seqlens`）原生支持，不必实体化大掩码。

``` python
# flash-attn varlen：把多个文档的 token 拼成一维，用累计长度标记边界
from flash_attn import flash_attn_varlen_func
out = flash_attn_varlen_func(q, k, v, cu_seqlens_q=cu, cu_seqlens_k=cu,
                             max_seqlen_q=max_len, max_seqlen_k=max_len, causal=True)
```

## 特殊 token

  - `<bos>`：文档开头（LLaMA 系需要；GPT-2 系常只用 eos 分隔）；
  - `<eos>`：文档结尾，教模型"何时停止"；
  - **SFT 数据**用对话模板，损失只计算**回答部分**（mask 提示），见 [指令微调 SFT
    实践](0962_LM_FT_SFT.md)；
  - **FIM 变换**在 Tokenize 前后完成，见 [语言模型的训练目标 CLM 与
    MLM](0907_LM_Basics_TrainingObjective.md)。

## 长度与课程

  - 预训练主阶段用较短 $T$（如 4K / 8K）提高吞吐，最后阶段扩展到长上下文，见 [Train
    LongContext](0829_LM_Train_LongContext.md)；
  - **长度分桶（bucketing）**：SFT 中把长度相近的样本放进同一批，降低 padding；
  - **按 token 数而非样本数组批**（token-based batching），保证每步 token 量稳定；
  - 超长文档：滑窗切分并保留重叠（微调），预训练通常直接切断。

## 并行 Tokenize 与工程

  - 使用快速 Tokenizer（HF `tokenizers` Rust、tiktoken），多进程 / 分布式（Spark / Ray
    / DataTrove）处理；
  - **确定性**：同一 Tokenizer 版本 + 固定种子 → 同样的输出；
  - 输出 dtype：词表 ≤ 65536 用 uint16，否则 uint32，见
    [语料格式与存储](0927_LM_Train_CorpusFormat.md)；
  - 统计每个分片 token 数、各来源 token 数，用于按配比采样，见
    [数据配比与课程学习](0922_LM_Train_DataMixing.md)；
  - 抽样**解码回文本**人工检查（防止错位、乱码、模板错）；
  - 检查序列里 `eos` 的比例、重复比例、非法 id。

<!-- end list -->

``` python
# 抽查：把一条打包序列解码回去看看
print(tok.decode(ds[0]["input_ids"][:200]))
assert max(max(x) for x in ds["input_ids"][:100]) < tok.vocab_size
```

## 常见问题

1.  **丢失尾部数据**：切分时丢弃不足 $T$ 的尾巴，可保留到下一个分片；
2.  **文档过短导致一个序列含几十篇**：跨文档污染（若不做掩码）；
3.  **训练 / 推理不一致**：推理时序列以单文档为主；
4.  **Tokenizer 版本不一致**导致 id 错位；
5.  **随机性**：分片内顺序固定，导致 batch 相关性强，需要全局打乱。

## Reference

  - [Efficient Sequence Packing without
    Cross-contamination](https://arxiv.org/abs/2107.02027)
  - [The Llama 3 Herd of Models（文档掩码）](https://arxiv.org/abs/2407.21783)
  - [FlashAttention
    varlen](https://github.com/Dao-AILab/flash-attention)
  - [HF - Group
    texts](https://huggingface.co/docs/transformers/tasks/language_modeling#preprocess)
