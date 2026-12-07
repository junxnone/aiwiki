-----

| Title     | ML NNS ANN IVFPQ                                       |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-07T14:27:47Z`                                 |
| Updated @ | `2026-12-07T14:58:19Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1696) |

-----

# IVF 与乘积量化 PQ

十亿级向量库无法暴力检索（既慢又放不进内存）。IVF 通过聚类减少搜索范围，PQ 通过压缩减少内存与距离计算量，二者组合（IVF-PQ）是
FAISS 中最常用的大规模索引。总览见 [ANN](0103_ML_NNS_ANN.md)，图索引见
[HNSW](0334_ML_NNS_ANN_HNSW.md)。

## IVF：倒排文件

思路：先把向量空间聚成 $n\_{list}$ 个簇（k-means），每个向量归入最近簇的倒排表；查询时只搜最近的 $n\_{probe}$
个簇。

``` mermaid
flowchart LR
    Q[查询 q] --> C["与 n_list 个聚类中心比较"]
    C --> P["选最近 n_probe 个簇"]
    P --> S["只在这些簇的倒排表内精确比较"]
    S --> R[Top-K]
```

图中：先与簇中心粗比较，再只在少数候选簇内细比较，搜索量从 $N$ 缩小到约 $N\\cdot n\_{probe}/n\_{list}$。

| 参数       | 影响                                                     |
| -------- | ------------------------------------------------------ |
| `nlist`  | 簇数，常取 $\\sqrt N$ 到 $4\\sqrt N$；越大每簇越小，更快但需要更多 `nprobe` |
| `nprobe` | 查询时搜索的簇数，越大越准越慢，是召回-速度的主要调节旋钮                          |

表中两个参数的取舍。边界问题：查询落在簇边缘时，真近邻可能在相邻簇，需要增大 `nprobe` 才能召回。

## 乘积量化 PQ

把 $D$ 维向量切成 $m$ 段，每段 $D/m$ 维，每段独立用 k-means 学一个有 $k=256$ 个中心的码本，则每段用 1
字节编码，一个向量只需要 $m$ 字节：

$$ x=\[x^{1},x^{2},\\ldots,x^{m}\]\\ \\to\\
\[q\_1(x^{1}),\\ldots,q\_m(x^{m})\] $$

其中：

  - $x^{j}$：第 $j$ 段子向量；$q\_j$：第 $j$ 段的量化器，返回最近码字的编号（0–255）
  - 总共可表达 $256^m$ 个不同的“重建点”，却只存储 $m\\cdot256$ 个码字，所以既省内存又表达能力丰富

压缩例：128 维 float32（512 字节）→ $m=16$，每向量 16 字节，压缩 32 倍。

### 非对称距离计算（ADC）

查询向量不量化，数据库向量用码字近似。预先计算查询每段到该段 256 个码字的距离表，之后每个库向量的距离只需查表后求和：

$$ d(q,x)^2\\approx\\sum\_{j=1}^{m}\\left\\lVert
q^{j}-c\_j\\big(i\_j(x)\\big)\\right\\rVert^2 $$

其中：

  - $q^{j}$：查询的第 $j$ 段；$i\_j(x)$：库向量第 $j$ 段的码字编号；$c\_j(\\cdot)$：对应码字
  - 每个距离只需 $m$ 次查表和加法，不再有 $D$ 次乘加

## IVF-PQ

两者组合：IVF 缩小搜索范围，PQ 压缩簇内向量。为了提高精度，PQ 通常编码的是残差
$x-c\_{cell}$（向量与所属簇中心的差），残差范围小，量化更准。

``` python
import faiss
index = faiss.index_factory(d, "IVF4096,PQ16")   # nlist=4096, m=16
index.train(xb_sample); index.add(xb)
index.nprobe = 16
D, I = index.search(xq, 10)
```

## 对比

| 索引       | 内存     | 速度 | 精度    | 适用         |
| -------- | ------ | -- | ----- | ---------- |
| Flat（暴力） | 最大     | 慢  | 精确    | \< 百万      |
| IVF-Flat | 大      | 快  | 高     | 百万到千万，内存充足 |
| IVF-PQ   | 小      | 快  | 有量化损失 | 亿级以上       |
| HNSW     | 大（图开销） | 最快 | 高     | 内存充足、追求低延迟 |

表中对比不同索引的权衡；PQ 有损，常在检索后用原始向量对候选重排序（re-ranking）补回精度。用法见
[FAISS](1697_Tools_FAISS.md)。

## Reference

  - [Jégou et al., Product Quantization for Nearest Neighbor
    Search](https://inria.hal.science/inria-00514462v2/document)
  - [FAISS Wiki -
    Indexes](https://github.com/facebookresearch/faiss/wiki/Faiss-indexes)
