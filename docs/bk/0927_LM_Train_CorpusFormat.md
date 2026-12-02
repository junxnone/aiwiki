-----

| Title     | LM Train CorpusFormat                                 |
| --------- | ----------------------------------------------------- |
| Created @ | `2026-12-02T10:32:00Z`                                |
| Updated @ | `2026-12-02T13:21:55Z`                                |
| Labels    | \`\`                                                  |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/927) |

-----

# 语料格式与存储

预训练语料动辄几十 TB、数万亿 token。选择合适的**文件格式、压缩、分片与存储布局**，直接决定数据加载吞吐、训练成本与可复现性。属于
[LM RoadMap](0858_LM_RoadMap.md)，相关见 [数据 Tokenize
与打包](0930_LM_Train_DataPacking.md)、[网页爬取与 Common
Crawl](0926_LM_Train_CommonCrawl.md)。

## 数据的三种形态

| 阶段            | 形态                                               | 特点                |
| ------------- | ------------------------------------------------ | ----------------- |
| **原始数据**      | WARC、HTML、PDF、各类文档                               | 体积最大，保留以便重新处理     |
| **清洗后文本**     | JSONL / Parquet（文本 + 元数据）                        | 可读、可过滤、可抽样        |
| **Token 化数据** | 二进制 token id 数组（`.bin` / mmap、MDS、WebDataset 分片） | 训练时直接读取，**最省 IO** |

## 常见文件格式

| 格式                                           | 结构                            | 优缺点                        | 用途                                |
| -------------------------------------------- | ----------------------------- | -------------------------- | --------------------------------- |
| **JSONL**（每行一个 JSON）                         | 行式文本                          | 简单、通用、可流式处理；体积大、解析慢、无列裁剪   | 清洗、SFT 数据、交换格式                    |
| **Parquet**                                  | 列式、压缩、带 schema                | 压缩率高、可按列读取、支持谓词下推；写入小文件需谨慎 | 大规模清洗与元数据管理（HF datasets、FineWeb）  |
| **Arrow / HF Datasets**                      | 内存映射列式                        | 零拷贝读取，适合本地训练               | HuggingFace 生态                    |
| **`.bin` / `.npy`（mmap）**                    | 连续的 token id（uint16 / uint32） | 随机访问快，几乎无解析开销；无元数据         | nanoGPT、Megatron `IndexedDataset` |
| **Megatron IndexedDataset（`.bin` + `.idx`）** | token 数据 + 文档边界索引             | 分布式训练友好，支持文档级采样            | Megatron-LM / GPT-NeoX            |
| **MosaicML Streaming（MDS）**                  | 分片、可恢复、弹性                     | 云存储流式、确定性恢复                | 大规模云训练                            |
| **WebDataset（tar 分片）**                       | tar 内按样本聚合                    | 顺序读取快，适合对象存储               | 图像文本、多模态                          |
| **TFRecord**                                 | 二进制记录                         | TF 生态                      | 老项目                               |
| **Zstandard / gzip 压缩**                      | 通用压缩                          | zstd 压缩比与速度更优              | 配合 JSONL / 分片                     |

表中四列：格式、结构、优缺点、用途。

## token id 的位宽

词表大小决定每个 token 需要的字节数：

$$ b=\\begin{cases}2\\ (\\text{uint16}) & V\\le 65536\\ 4\\
(\\text{uint32}) & V\>65536\\end{cases} $$

其中：$V$ 是词表大小；LLaMA-2（32K）可用 uint16，LLaMA-3（128K）、Qwen（152K）需要 uint32。1T
token 的存储：uint16 约 2 TB，uint32 约 4 TB。

## 存储与布局原则

1.  **分片（sharding）**：切成大小均匀（256 MB–1 GB）的分片，便于并行读取与重试；文件数不要过多（对象存储 /
    文件系统元数据压力）；
2.  **随机性**：训练需要全局打乱。做法：预处理时**全局 shuffle 并分片**，训练时只做分片内 /
    分片间随机；避免每步随机访问大量小文件；
3.  **确定性与可恢复**：记录"已消费 token 位置 / 采样种子"，断点续训时无缝恢复，见
    [断点续训与容错](0951_LM_Train_Checkpoint.md)；
4.  **与 Tokenizer 绑定**：Token 化数据必须记录 Tokenizer 版本；换词表需重做；
5.  **元数据旁路**：来源、语言、质量分、去重标记放在 Parquet 元数据中，token 数据放二进制，方便按配比采样，见
    [数据配比与课程学习](0922_LM_Train_DataMixing.md)；
6.  **压缩权衡**：Token 化后的数据压缩收益较小；原始文本用 zstd（level 3–10）；
7.  **校验与版本**：每个分片记录 checksum 与样本数；数据集版本号 / 清单（manifest）管理；
8.  **冷热分层**：训练前把需要的分片预取到本地 NVMe，避免训练期间被网络存储拖慢。

## 存储介质与带宽估算

训练所需的数据吞吐：

$$ R\_{\\text{data}} = \\frac{\\text{tokens/s（全集群）}\\times
b}{\\text{压缩比}} $$

其中：tokens/s 是全集群每秒处理的 token 数；$b$ 是每 token 字节数（2 或 4）。例：1024 张 GPU，每卡
4000 tokens/s，共 $4.1\\times10^6$ tokens/s，uint32 则只需约 16 MB/s——**纯文本训练对
IO 要求很低**；真正的瓶颈在**多模态（图像 / 视频）**与**随机小文件读取**。

存储方案：

| 方案                             | 适用                              |
| ------------------------------ | ------------------------------- |
| 本地 NVMe                        | 单机 / 小集群，最快                     |
| 并行文件系统（Lustre、GPFS、WekaFS）     | 大规模 HPC 集群                      |
| **对象存储（S3 / OSS / GCS）+ 流式加载** | 云上大规模，配合 MDS / WebDataset 与本地缓存 |
| NFS                            | 小规模，注意并发读性能                     |
| 数据湖（Iceberg / Delta）+ Parquet  | 数据治理与离线处理                       |

## 示例

``` python
import numpy as np
# 写：把 token id 序列存成 mmap 友好的二进制
ids = np.array(all_token_ids, dtype=np.uint32)
ids.tofile("train_000.bin")

# 读：mmap，几乎零开销随机访问
data = np.memmap("train_000.bin", dtype=np.uint32, mode="r")
def get_batch(batch_size, seq_len):
    ix = np.random.randint(0, len(data) - seq_len - 1, batch_size)
    x = np.stack([data[i:i+seq_len] for i in ix]); y = np.stack([data[i+1:i+1+seq_len] for i in ix])
    return x, y                                           # y 是 x 右移一位（见 [自回归语言建模]）
```

``` python
from datasets import load_dataset
ds = load_dataset("parquet", data_files="shards/*.parquet", split="train", streaming=True)       # 流式读取，不全部下载
for ex in ds.take(2): print(ex["text"][:80], ex.get("source"))
```

## 常见问题

1.  **数据加载成为瓶颈**：小文件太多、网络存储抖动 → 合并分片、预取、增加 DataLoader worker、本地缓存；
2.  **重复读取同一分片 / 漏读**：恢复训练时未记录位置；
3.  **打乱不充分**导致分布漂移（loss 周期性波动）；
4.  **磁盘 / inode 耗尽**；
5.  **格式升级后无法复现**：保留清单与代码版本。

## Reference

  - [Apache Parquet](https://parquet.apache.org/)
  - [MosaicML Streaming](https://github.com/mosaicml/streaming)
  - [Megatron-LM Data
    preprocessing](https://github.com/NVIDIA/Megatron-LM#data-preprocessing)
  - [WebDataset](https://github.com/webdataset/webdataset)
