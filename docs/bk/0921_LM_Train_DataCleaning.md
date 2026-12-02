-----

| Title     | LM Train DataCleaning                                 |
| --------- | ----------------------------------------------------- |
| Created @ | `2026-12-02T10:31:39Z`                                |
| Updated @ | `2026-12-02T10:31:39Z`                                |
| Labels    | \`\`                                                  |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/921) |

-----

# 数据清洗与去重

预训练数据的质量直接决定模型上限。原始网页数据噪声极大，需要一条**清洗流水线**：提取正文、语言识别、质量过滤、去重、去毒与隐私清理。属于
[LM RoadMap](0858_LM_RoadMap.md)，总览见 [Train
Data](0821_LM_Train_Data.md)，评估见
[数据质量评估](0924_LM_Train_DataQuality.md)。

## 典型流水线

``` mermaid
flowchart LR
    A["原始来源<br/>Common Crawl / 书籍 / 代码 / 论文"] --> B["正文提取<br/>去 HTML、模板、导航"] --> C["语言识别<br/>fastText lid"] --> D["启发式过滤<br/>长度、符号比、重复行"] --> E["质量分类 / PPL 过滤"] --> F["去重<br/>精确 + 模糊"] --> G["去毒 / PII / 版权过滤"] --> H["Tokenize 与打包"]
```

图中：数据逐级收缩，通常最终只保留原始网页的 **1%–10%**（FineWeb、RefinedWeb、Dolma 等公开管线均如此）。

## 常用过滤规则

| 规则                                                      | 目的                                                       |
| ------------------------------------------------------- | -------------------------------------------------------- |
| 文档长度（词数 50–100000）                                      | 去掉过短 / 过长的无意义页面                                          |
| 平均词长、符号 / 字母比、`#` 与 `...` 比例                            | 去除乱码、目录、广告                                               |
| 重复行 / 重复段落占比（Gopher 规则）                                 | 去除模板页、列表页                                                |
| 停用词出现比例                                                 | 判断是否为自然语言                                                |
| 是否以标点结尾的行比例                                             | 去除非完整句子的内容                                               |
| 语言识别置信度（fastText）                                       | 保留目标语言，如 \> 0.65                                         |
| 黑名单 URL / 成人 / 垃圾站点                                     | 来源过滤                                                     |
| **基于模型的质量分类**：用高质量语料（维基、书籍）训练二分类器（fastText / BERT）给网页打分 | FineWeb-Edu 的"教育价值"分类器                                   |
| **用小语言模型的 PPL 过滤**：KenLM 在高质量语料上训练，PPL 过高视为低质（CCNet）    | 去除不通顺文本，见 [困惑度 Perplexity](0903_LM_Basics_Perplexity.md) |

表中两列：规则、目的。

## 去重

重复数据会导致**记忆**（隐私与版权风险）、浪费算力、扭曲评测。去重分三级：

| 级别             | 方法                                                                                          | 说明                |
| -------------- | ------------------------------------------------------------------------------------------- | ----------------- |
| **URL / 精确去重** | 对文档（或行）做哈希（MD5 / SHA），相同则去重                                                                 | 最便宜               |
| **模糊去重（近重复）**  | **MinHash + LSH**：把文档拆成 $n$-gram 集合，用 MinHash 估计 Jaccard 相似度，LSH 分桶找候选，相似度 \> 阈值（如 0.8）视为重复 | 去掉仅略有改动的转载、模板页    |
| **子串 / 段落级去重** | 后缀数组找长公共子串（≥ 50 token），删除重复片段                                                               | Lee 等 2022，去掉大段重复 |

Jaccard 相似度与 MinHash 估计：

$$ J(A,B)=\\frac{|A\\cap B|}{|A\\cup B|},\\qquad
\\Pr\[\\text{minhash}(A)=\\text{minhash}(B)\]=J(A,B) $$

其中：$A,B$ 是两篇文档的 shingle（n-gram）集合；使用 $k$ 个哈希函数的签名，相等分量比例近似 $J$。LSH 将签名分成
$b$ 个 band、每个 $r$ 行，两文档被判为候选的概率为 $1-(1-J^r)^b$。

``` python
# 使用 datasketch 的 MinHash LSH 做近重复去重（示意）
from datasketch import MinHash, MinHashLSH
lsh = MinHashLSH(threshold=0.8, num_perm=128)
def sig(text, n=5):
    m = MinHash(num_perm=128)
    for i in range(len(text) - n + 1): m.update(text[i:i+n].encode())
    return m
kept = []
for i, doc in enumerate(docs):
    m = sig(doc)
    if not lsh.query(m):                 # 没有近似文档才保留
        lsh.insert(str(i), m); kept.append(doc)
```

工业级：**DataTrove**（HuggingFace）、**text-dedup**、**NeMo
Curator**、**Dolma**、**RedPajama** 工具集，支持分布式。

## 去重的取舍

  - **跨 dump 全局去重不一定更好**：FineWeb 发现过度全局去重可能反而降质，按**每个 snapshot
    内**去重效果更好；
  - 重复**多次**的高质量数据（书籍、维基）有时有益——多 epoch 训练高质量数据，见 [Epoch
    与过训练](0933_LM_Train_Overtraining.md)；
  - 要在**训练集与评测集之间**去重，防止污染，见 [评测集污染](1142_LM_Eval_Contamination.md)。

## 其他清洗

  - **去毒 / 成人内容**：关键词 + 分类器，见 [数据去毒与过滤](0928_LM_Train_DataFiltering.md)；
  - **PII 隐私信息**：邮箱、电话、身份证、密钥用正则 / NER 脱敏，见
    [版权与数据合规](0925_LM_Train_DataCompliance.md)；
  - **代码数据**：按许可证、星标、文件类型过滤，去除自动生成文件，见
    [多语言与代码数据](0929_LM_Train_MultilingualCode.md)；
  - **编码与规范化**：统一 UTF-8、NFKC、修复乱码（ftfy）、去不可见字符；
  - **基准去污染**：从训练集中删除与评测基准重合的 n-gram。

## 经验与度量

1.  **每一步都抽样人工检查**，写下被删 / 保留的样本；
2.  用**小模型消融**验证每个过滤器的价值：训 1B 模型 + 下游评测对比，见
    [小模型消融实验](0934_LM_Train_Ablation.md)；
3.  记录**各阶段的保留率**，便于复现与调参；
4.  过滤过严会损失**多样性**（长尾知识、方言、小众领域）；
5.  **质量与数量权衡**：同样算力下，高质量数据 + 少量 epoch 往往优于大量噪声数据（Phi 系列、FineWeb-Edu
    的结论）。

## Reference

  - [FineWeb: decanting the web for the finest text data at
    scale](https://huggingface.co/spaces/HuggingFaceFW/blogpost-fineweb-v1)
  - [Deduplicating Training Data Makes Language Models
    Better](https://arxiv.org/abs/2107.06499)
  - [The RefinedWeb Dataset for Falcon
    LLM](https://arxiv.org/abs/2306.01116)
  - [Dolma](https://arxiv.org/abs/2402.00159) /
    [DataTrove](https://github.com/huggingface/datatrove)
