-----

| Title     | Tools FAISS                                            |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-07T14:27:52Z`                                 |
| Updated @ | `2026-12-07T14:27:52Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1697) |

-----

# FAISS 使用

FAISS（Facebook AI Similarity Search）是 Meta 开源的向量检索库，支持 CPU 与
GPU，提供暴力检索、IVF、PQ、HNSW 等多种索引，用于图像检索、推荐、RAG 向量库等。算法原理见
[ANN](0103_ML_NNS_ANN.md)、[IVF 与
PQ](ML_NNS_ANN_IVFPQ)、[HNSW](0334_ML_NNS_ANN_HNSW.md)。

## 安装

``` bash
pip install faiss-cpu      # CPU 版
# GPU 版建议用 conda：conda install -c pytorch faiss-gpu
```

## 基本流程

``` python
import faiss, numpy as np
d = 512
xb = np.random.rand(100000, d).astype("float32")      # 库向量，必须 float32
xq = np.random.rand(5, d).astype("float32")

index = faiss.IndexFlatL2(d)       # 暴力检索
index.add(xb)                      # 添加
D, I = index.search(xq, k=5)       # 距离 D 与下标 I，形状 (nq, k)
```

要点：

  - 向量必须是 `float32`、C 连续的二维数组。
  - 返回的 `I` 是添加顺序的下标，需要自行维护下标到图片 id 的映射，或用 `IndexIDMap` 指定 id。
  - 找不够 k 个结果时，`I` 用 -1 填充。

## 度量：L2 与余弦

| 需求    | 做法                                                 |
| ----- | -------------------------------------------------- |
| 欧氏距离  | `IndexFlatL2`                                      |
| 内积    | `IndexFlatIP`                                      |
| 余弦相似度 | 先把向量 L2 归一化（`faiss.normalize_L2`），再用 `IndexFlatIP` |

表中最后一行是图像检索最常用的组合：归一化后的内积等于余弦相似度。

## 选择索引

``` python
index = faiss.index_factory(d, "IVF1024,Flat")        # 倒排 + 精确
index = faiss.index_factory(d, "IVF4096,PQ32")        # 倒排 + 乘积量化，省内存
index = faiss.index_factory(d, "HNSW32")              # 图索引，低延迟
index.train(xb_train)       # IVF/PQ 需要先训练（学聚类中心/码本）
index.add(xb)
index.nprobe = 16           # IVF 的搜索簇数
```

| 数据规模        | 推荐                        |
| ----------- | ------------------------- |
| \< 10 万     | `Flat`，足够快且精确             |
| 10 万–1000 万 | `HNSW` 或 `IVF-Flat`       |
| 亿级          | `IVF-PQ`（可结合 OPQ 预处理、GPU） |

表中是经验规则；调参指标是召回率@K 与延迟，以暴力检索结果为真值评估。

``` python
gt_D, gt_I = faiss.IndexFlatL2(d).add(xb) or None  # 示意：先用 Flat 得到真值，再计算 recall@K
```

## 持久化与 GPU

``` python
faiss.write_index(index, "my.index"); index = faiss.read_index("my.index")

res = faiss.StandardGpuResources()
gpu_index = faiss.index_cpu_to_gpu(res, 0, index)   # 移到 GPU 0
```

## 实际建议

  - 图像检索：用 [DINOv2](ML_SSL_DINOv2) 或 [CLIP](0448_paper_CLIP.md)
    提取特征，归一化后入库，见
    [CBIR](0155_ML_Tasks_Image_Retrieval_CBIR.md)。
  - 数据持续增加：IVF/PQ 需要定期重新训练；HNSW 支持增量添加，但不支持删除（可用标记软删除）。
  - 过滤检索（按元数据过滤）：FAISS 原生支持有限，规模大时考虑 Milvus、Qdrant 等向量数据库（底层也常用 FAISS 或
    HNSW）。
  - 多线程：CPU 上用 `faiss.omp_set_num_threads` 控制；批量查询比逐条查询吞吐高得多。

## Reference

  - [FAISS GitHub](https://github.com/facebookresearch/faiss)
  - [FAISS Wiki](https://github.com/facebookresearch/faiss/wiki)
  - [Johnson et al., Billion-scale similarity search with
    GPUs](https://arxiv.org/abs/1702.08734)
