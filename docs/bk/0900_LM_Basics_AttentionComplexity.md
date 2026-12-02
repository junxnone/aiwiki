-----

| Title     | LM Basics AttentionComplexity                         |
| --------- | ----------------------------------------------------- |
| Created @ | `2026-12-02T10:18:26Z`                                |
| Updated @ | `2026-12-02T13:20:57Z`                                |
| Labels    | \`\`                                                  |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/900) |

-----

# 注意力复杂度分析

自注意力是 Transformer 的核心，也是长上下文的主要瓶颈。本文分析它的**计算量、显存与访存**，并给出常见优化的出发点。属于 [LM
RoadMap](0858_LM_RoadMap.md)，基础见 [SDPA](0499_ML_Attention_SDPA.md)、[MHA
多头注意力](0500_ML_Attention_MHA.md)。

## 注意力的计算步骤

给定序列长度 $T$、隐藏维度 $d$、头数 $h$、头维度 $d\_h=d/h$：

1.  线性投影：$Q=XW\_Q,\\ K=XW\_K,\\ V=XW\_V$；
2.  分数：$S = QK^\\top/\\sqrt{d\_h}$，形状 $T\\times T$（每头）；
3.  掩码 + softmax：$P=\\text{softmax}(S+M)$；
4.  加权求和：$O=PV$；
5.  输出投影：$O W\_O$。

## FLOPs

各步 FLOPs（一次乘加算 2 FLOPs，单序列单层）：

| 步骤         | FLOPs            | 与 $T$ 的关系               |
| ---------- | ---------------- | ----------------------- |
| QKV 投影     | $6,T,d^2$        | 线性                      |
| $QK^\\top$ | $2,T^2,d$        | **平方**                  |
| $PV$       | $2,T^2,d$        | **平方**                  |
| 输出投影       | $2,T,d^2$        | 线性                      |
| 合计         | $8Td^2 + 4T^2 d$ | 短序列由投影主导，长序列由 $T^2$ 项主导 |

表中三列：步骤、FLOPs、与 $T$ 的关系。

$$ \\text{FLOPs}\_{\\text{attn}} = 8,T,d^2 + 4,T^2,d $$

其中：$T$ 是序列长度；$d$ 是隐藏维度。两项相等的临界点为 $T = 2d$：例如 $d=4096$ 时，序列超过约 8K
后，平方项开始主导。作为对照，FFN（SwiGLU，$d\_{ff}\\approx\\frac83 d$）为
$\\approx 16,T,d^2$（线性于 $T$）。

## 显存与访存

  - **朴素实现**要把 $T\\times T$ 的分数矩阵写入显存：每头每序列 $T^2$ 个元素，$h$ 头共
    $h,T^2$；$T=32768$、$h=32$、FP16 时约 $2\\times 32\\times
    32768^2\\approx 64\\ \\text{GB}$（单序列单层！），不可行；
  - 这也是为什么需要 [FlashAttention](0999_LM_Infer_FlashAttention.md)：**分块计算 +
    在线 softmax**，不实体化 $T\\times T$ 矩阵，显存降到 $O(T)$，并减少 HBM 读写；
  - **推理 Decode**：每步只有 1 个新 query，对 $T$ 个缓存的 K、V 做注意力，计算量仅
    $O(Td)$，但要读取全部 KV Cache —— **访存受限**，见 [KV
    的内存占用计算](0901_LM_Basics_KVMemory.md)、[Roofline
    与访存瓶颈](0996_LM_Infer_MemoryBound.md)。

## 训练与推理两个阶段的差异

| 阶段           | 注意力计算                   | 瓶颈                                   |
| ------------ | ----------------------- | ------------------------------------ |
| 训练 / Prefill | 整个序列并行，$T\\times T$ 矩阵乘 | 计算受限（长序列时 $T^2$ 项），FlashAttention 优化 |
| Decode       | 1 个 query 对 $T$ 个缓存 KV  | **访存受限**，KV Cache 带宽决定速度             |

## 降低复杂度的路线

| 路线                   | 思路                                                             | 复杂度                      | 代价                                                              |
| -------------------- | -------------------------------------------------------------- | ------------------------ | --------------------------------------------------------------- |
| **精确但高效**            | FlashAttention（IO 感知）                                          | 仍 $O(T^2)$ 计算，显存 $O(T)$  | 无精度损失                                                           |
| **减少 KV**            | MQA / GQA / MLA，见 [MQA 与 GQA](0897_LM_Basics_GQA.md)           | 缓存变小                     | 轻微质量影响                                                          |
| **局部 / 稀疏**          | 滑动窗口、块稀疏、全局 token，见 [滑动窗口注意力](0899_LM_Basics_SlidingWindow.md) | $O(TW)$ 或 $O(T\\sqrt T)$ | 长距离依赖受限                                                         |
| **低秩 / 核方法 / 线性注意力** | Linformer、Performer、RWKV、Mamba                                 | $O(T)$                   | 表达能力与召回下降，见 [线性注意力](1171_LM_Frontier_LinearAttention.md)        |
| **KV 压缩 / 驱逐**       | 量化、H2O、SnapKV                                                  | 降低访存                     | 信息损失，见 [KV Cache 压缩](1028_MO_Quantization_LLM_KVCompression.md) |
| **检索 / 分块**          | 先检索相关块再注意力（Memory、RAG）                                         | 次线性                      | 依赖检索质量                                                          |

表中四列：路线、思路、复杂度、代价。

## 一个实用估算

长上下文推理的单请求耗时可粗略分解：

$$ T\_{\\text{prefill}}\\approx
\\frac{\\text{FLOPs}*{\\text{layers}}(T)}{\\text{GPU 算力}},\\qquad
T*{\\text{decode per token}}\\approx
\\frac{M\_{\\text{weights}}+M\_{\\text{KV}}(T)}{\\text{显存带宽}} $$

其中：$\\text{FLOPs}*{\\text{layers}}(T)$ 是所有层的总计算量（含 $T^2$
项）；$M*{\\text{weights}}$ 是权重字节数；$M\_{\\text{KV}}(T)$ 是当前 KV Cache
字节数；两个公式分别说明 Prefill 受算力限制、Decode 受带宽限制。长上下文下 $M\_{\\text{KV}}(T)$
可能超过权重，成为主导，见 [长上下文推理](1012_LM_Infer_LongContext.md)。

## 验证实验

``` python
import torch, time, torch.nn.functional as F
for T in [1024, 2048, 4096, 8192, 16384]:
    q = k = v = torch.randn(1, 16, T, 64, device="cuda", dtype=torch.float16)
    torch.cuda.synchronize(); t = time.time()
    for _ in range(5): F.scaled_dot_product_attention(q, k, v, is_causal=True)
    torch.cuda.synchronize(); print(T, (time.time() - t) / 5 * 1000, "ms")        # 观察时间随 T 近似二次增长
```

## Reference

  - [Attention Is All You Need](https://arxiv.org/abs/1706.03762)
  - [FlashAttention: Fast and Memory-Efficient Exact
    Attention](https://arxiv.org/abs/2205.14135)
  - [Efficient Transformers: A Survey](https://arxiv.org/abs/2009.06732)
