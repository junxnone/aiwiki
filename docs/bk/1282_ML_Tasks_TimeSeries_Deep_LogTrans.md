-----

| Title     | ML Tasks TimeSeries Deep LogTrans                      |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-03T03:53:55Z`                                 |
| Updated @ | `2026-12-03T03:53:55Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1282) |

-----

# LogTrans

**LogTrans**（Li et al., NeurIPS 2019，"Enhancing the Locality and
Breaking the Memory Bottleneck of Transformer on Time Series
Forecasting"）是**最早把 Transformer 系统性引入时序预测**的工作之一，针对朴素 Transformer
在时间序列上的两个问题提出改进：**①局部性不足**（点积注意力对逐点值敏感，无法识别局部形状）；**②内存瓶颈**（注意力
$O(L^2)$）。它的两个想法——**卷积自注意力**与 **LogSparse 稀疏注意力**——影响了 Informer
等后续模型。Transformer 基础见 [Transformer](0229_ML_Transformer.md)。

## 问题

| 问题        | 原因                                | 影响                            |
| --------- | --------------------------------- | ----------------------------- |
| **局部不敏感** | 点积注意力只比较**单点**的 query 与 key，不看邻近点 | 无法区分"尖峰/拐点/平台"等局部形态；易把异常点误当相关 |
| **内存瓶颈**  | 注意力矩阵 $L\\times L$                | 长序列显存 $O(L^2)$，限制回看长度         |

## 卷积自注意力

用**因果卷积**代替线性层来生成 query 和 key，使每个位置的表示包含**邻近点**的局部上下文：

$$ Q=\\text{CausalConv}*{k}(X),\\quad K=\\text{CausalConv}*{k}(X),\\quad
V=XW\_V $$

其中：

  - $X\\in\\mathbb R^{L\\times d}$：输入；
  - $\\text{CausalConv}\_k$：核大小 $k$ 的因果卷积（只看当前及过去）；$k=1$ 时退化为普通
    Transformer；
  - 此时注意力得分是**局部形状**之间的相似度，而非单点值的相似度；
  - 因果性通过卷积左侧补零保证，见
    [因果卷积与膨胀卷积](1267_ML_Tasks_TimeSeries_Deep_CausalDilated.md)。

<!-- end list -->

``` mermaid
flowchart LR
    X["输入序列"] --> C1["因果卷积 k 生成 Q"]
    X --> C2["因果卷积 k 生成 K"]
    X --> L["线性 生成 V"]
    C1 --> A["稀疏注意力 LogSparse"]
    C2 --> A
    L --> A
    A --> O["输出"]
```

图中：Q、K 由因果卷积产生以感知局部形态，注意力使用 LogSparse 稀疏结构。结论：两个改进分别解决**局部性**与**复杂度**问题。

## LogSparse 注意力

标准注意力中位置 $t$ 可关注全部 $t$ 个过去位置。**LogSparse** 令位置 $t$
只关注**距离呈指数递增**的位置：$t-2^{0},t-2^{1},t-2^{2},\\dots$，加上近邻：

$$ \\mathcal S\_t=\\bigl{,t-2^{j}\\ :\\ 0\\le j\\le\\lfloor\\log\_2
t\\rfloor,\\bigr}\\cup{t} $$

其中：

  - $\\mathcal S\_t$：位置 $t$ 允许关注的集合；
  - 每个位置只关注 $O(\\log L)$ 个位置，单层复杂度 $O(L\\log L)$；
  - **堆叠 $O(\\log L)$ 层**后，任意两点之间都可通过多跳到达，**感受野覆盖全历史**；
  - 与膨胀卷积的指数膨胀异曲同工；
  - 另有 **局部 + LogSparse** 变体：近邻稠密、远处指数稀疏。

| 注意力                 | 单层复杂度         | 每位置可见数       | 全局感受野所需层数    |
| ------------------- | ------------- | ------------ | ------------ |
| 全注意力                | $O(L^2)$      | $L$          | 1            |
| **LogSparse**       | $O(L\\log L)$ | $O(\\log L)$ | $O(\\log L)$ |
| Informer ProbSparse | $O(L\\log L)$ | 选主要 query    | 1            |
| 线性注意力               | $O(L)$        | 全局（近似）       | 1            |

## 与同期方法的比较

| 方法               | 局部性        | 复杂度           | 其他                                                                                                    |
| ---------------- | ---------- | ------------- | ----------------------------------------------------------------------------------------------------- |
| 朴素 Transformer   | 否          | $O(L^2)$      |                                                                                                       |
| **LogTrans**     | **卷积 Q/K** | $O(L\\log L)$ | 概率输出（高斯似然）                                                                                            |
| Informer（2021）   | 否（蒸馏）      | $O(L\\log L)$ | 生成式解码，一次输出长序列                                                                                         |
| Autoformer（2021） | 序列分解       | $O(L\\log L)$ | 自相关替代注意力，见 [Autoformer](0636_ML_Tasks_TimeSeries_Deep_Autoformer.md)                                  |
| FEDformer        | 频域         | $O(L)$        | 见 [FEDformer](0637_ML_Tasks_TimeSeries_Deep_FEDformer.md)                                             |
| PatchTST         | patch      | $O((L/S)^2)$  | 局部性由 patch 提供，见 [Token 化 点 token patch token 变量 token](1269_ML_Tasks_TimeSeries_Deep_Tokenization.md) |

LogTrans 的后继们在不同角度回答同一个问题：如何让注意力更适合时间序列。patch
化最终以更简洁的方式同时解决了**局部语义**与**复杂度**两个问题。

## 实验与意义

  - 论文在合成数据（强周期 +
    噪声）、电力、交通、太阳能等数据集上显示：卷积注意力对**含有局部结构**的序列有明显提升，LogSparse
    在**相同内存**下可使用更长的历史；
  - 局限：基准和对比较早，后来被 Informer/Autoformer/PatchTST 超越；
  - 历史意义：明确提出"**时序 Transformer 要考虑局部上下文与稀疏化**"。

## 代码

``` python
import torch, torch.nn as nn, torch.nn.functional as F

class ConvSelfAttention(nn.Module):
    def __init__(self, d, heads=4, k=3):
        super().__init__()
        self.h, self.k, self.d = heads, k, d
        self.q = nn.Conv1d(d, d, k); self.kv = nn.Conv1d(d, d, k); self.v = nn.Linear(d, d)
        self.out = nn.Linear(d, d)
    def forward(self, x, mask):                                      # x: (B, L, d)
        xt = x.transpose(1, 2)
        pad = lambda z: F.pad(z, (self.k - 1, 0))                    # 因果补零
        q = self.q(pad(xt)).transpose(1, 2); k = self.kv(pad(xt)).transpose(1, 2); v = self.v(x)
        B, L, d = q.shape; dh = d // self.h
        q, k, v = [z.view(B, L, self.h, dh).transpose(1, 2) for z in (q, k, v)]
        att = (q @ k.transpose(-1, -2)) / dh ** 0.5
        att = att.masked_fill(~mask, float("-inf"))                  # LogSparse 掩码
        return self.out((att.softmax(-1) @ v).transpose(1, 2).reshape(B, L, d))

def logsparse_mask(L):
    m = torch.zeros(L, L, dtype=torch.bool)
    for t in range(L):
        m[t, t] = True
        j = 1
        while t - j >= 0:
            m[t, t - j] = True; j *= 2                                # 距离 1,2,4,8...
    return m
```

## 实务建议

1.  LogTrans 主要有**思想价值**，生产上更常用 patch 化模型或线性基线，见 [MLP 与 Transformer
    之争](1281_ML_Tasks_TimeSeries_Deep_MLPvsTransformer.md)；
2.  需要超长回看且显存受限时，稀疏/膨胀注意力是选项，见 [复杂度对比 RNN CNN 注意力
    SSM](1272_ML_Tasks_TimeSeries_Deep_Complexity.md)；
3.  若自行实现稀疏注意力，请用块稀疏 kernel，朴素掩码并不节省内存。

## Reference

  - [Li et al., Enhancing the Locality and Breaking the Memory
    Bottleneck of Transformer on Time Series Forecasting (NeurIPS 2019,
    arXiv 1907.00235)](https://arxiv.org/abs/1907.00235)
  - [Zhou et al., Informer (AAAI 2021,
    arXiv 2012.07436)](https://arxiv.org/abs/2012.07436)
  - [Child et al., Generating Long Sequences with Sparse Transformers
    (2019, arXiv 1904.10509)](https://arxiv.org/abs/1904.10509)
