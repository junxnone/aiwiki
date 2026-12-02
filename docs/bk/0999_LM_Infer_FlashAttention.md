-----

| Title     | LM Infer FlashAttention                               |
| --------- | ----------------------------------------------------- |
| Created @ | `2026-12-02T11:08:38Z`                                |
| Updated @ | `2026-12-02T11:08:38Z`                                |
| Labels    | \`\`                                                  |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/999) |

-----

# FlashAttention

标准注意力要把 $n\\times n$ 的得分矩阵写进显存（HBM）再读回，既占内存又慢。**FlashAttention**（Dao
等）通过**分块（tiling）+ 在线 softmax +
重计算**，在**不改变数学结果**的前提下把注意力的显存访问降到最小，成为现代
LLM 训练与推理的标配。属于 [LM RoadMap](0858_LM_RoadMap.md)，注意力基础见 [LM Infer
Attention](0839_LM_Infer_Attention.md)。

## 标准注意力的瓶颈

$$ S=\\frac{QK^\\top}{\\sqrt{d}},\\qquad P=\\text{softmax}(S),\\qquad
O=PV $$

其中：$Q,K,V\\in\\mathbb{R}^{n\\times d}$；$S,P\\in\\mathbb{R}^{n\\times n}$
是得分与概率矩阵。朴素实现把 $S$、$P$ 写到 HBM：显存 $O(n^2)$；HBM 读写
$O(n^2)$。注意力算术强度低（softmax 逐元素），**受带宽限制**，见 [Roofline
与访存瓶颈](0996_LM_Infer_MemoryBound.md)。

## FlashAttention 的核心思想

1.  **分块**：把 $Q,K,V$ 切成能放进片上 \*\*SRAM（共享内存）\*\*的小块，在 SRAM 内完成"$QK^\\top$
    → softmax → $\\times V$"，**不把 $n\\times n$ 矩阵写回 HBM**；
2.  **在线 softmax**：softmax 需要整行的最大值与和，分块时用递推更新：

$$ m^{\\text{new}}=\\max(m,\\tilde m),\\quad
\\ell^{\\text{new}}=e^{m-m^{\\text{new}}}\\ell+e^{\\tilde
m-m^{\\text{new}}}\\tilde\\ell,\\quad
O^{\\text{new}}=\\frac{e^{m-m^{\\text{new}}}\\ell,O+e^{\\tilde
m-m^{\\text{new}}}\\tilde P,V\_j}{\\ell^{\\text{new}}} $$

其中：$m$ 是目前为止的行最大值，$\\ell$ 是指数和；$\\tilde m,\\tilde\\ell,\\tilde P$
是当前新块的局部量；每处理一个新的 $K,V$ 块就按此规则修正累计输出 $O$，最终得到与完整 softmax
**完全相同**的结果； 3. **反向重计算**：训练时不存 $S,P$，反向时在 SRAM 里重算，用少量额外 FLOPs 换大量访存。

``` mermaid
flowchart LR
    Q["Q 块（常驻 SRAM）"] --> L["循环 K、V 块：<br/>S = QKᵀ → 在线 softmax → 累加 P·V"] --> O["写出 O 与每行统计量 logsumexp"]
    KV["K、V 分块从 HBM 流入 SRAM"] --> L
```

图中：对每个 Q 块遍历所有 K/V 块，在片上完成计算并在线归并，只写出最终的 $O$。

结果：**显存 $O(n)$**（不存 $n\\times n$）；HBM 访问从 $O(n^2)$ 降到 $O(n^2d^2/M)$（$M$
为 SRAM 大小）；实测速度提升 2–4 倍、长序列显存大幅下降。

## 版本演进

| 版本                                 | 改进                                                        | 适用             |
| ---------------------------------- | --------------------------------------------------------- | -------------- |
| FlashAttention-1                   | 分块 + 在线 softmax                                           | A100 等         |
| **FlashAttention-2**               | 更好的并行（序列维度）与工作划分，减少非 matmul FLOPs，约 2× 提升                 | A100 / H100，主流 |
| **FlashAttention-3**               | 利用 Hopper 的 TMA、异步 WGMMA、**FP8**，计算与访存重叠，H100 达 \~75% 利用率 | H100           |
| **FlashDecoding / Flash-Decoding** | Decode 时对 KV 序列维度并行切分再归并，解决 batch=1 时 SM 占不满              | 长上下文 Decode    |
| **FlexAttention（PyTorch）**         | 用 Python 描述注意力变体（mask / bias）自动生成融合 kernel                | 自定义注意力         |

表中三列：版本、改进、适用。

## 在推理中的作用

  - **Prefill**：长提示的注意力不再产生 $n^2$ 显存，支持 32K–1M 上下文；
  - **Decode**：注意力读 KV Cache，Flash-Decoding 提升小批长上下文并行度；
  - **与 PagedAttention 结合**：分页 KV 的 FlashAttention kernel（vLLM 的
    `flash-attn` 后端、FlashInfer），见 [PagedAttention 与
    vLLM](1000_LM_Infer_PagedAttention.md)；
  - 变长批（varlen）接口避免 padding，见 [批处理与吞吐](0997_LM_Infer_Batching.md)；
  - 支持 **GQA / MQA、因果掩码、滑动窗口、ALiBi、软上限**等变体。

## 使用

``` python
# PyTorch 2.x：scaled_dot_product_attention 自动选择 FlashAttention kernel
import torch.nn.functional as F
out = F.scaled_dot_product_attention(q, k, v, is_causal=True)              # q,k,v: [B, H, S, D]，需 BF16/FP16

# Hugging Face：加载时指定
# model = AutoModelForCausalLM.from_pretrained(name, attn_implementation="flash_attention_2", torch_dtype=torch.bfloat16)

# 独立库：pip install flash-attn；from flash_attn import flash_attn_func
```

## 限制与注意

1.  只支持 **FP16 / BF16**（FA3 另支持 FP8），头维度有限制（常见 ≤256）；
2.  对**非常短**的序列优势不明显；
3.  数值上与标准实现仅有浮点累积顺序造成的微小差异；
4.  任意稠密 mask 或特殊 bias 需用 FlexAttention 或定制 kernel；
5.  编译 `flash-attn` 耗时且依赖 CUDA 版本，可用预编译 wheel；
6.  对 AMD / Intel GPU 有对应实现（CK、oneDNN / SYCL）。

## Reference

  - [FlashAttention](https://arxiv.org/abs/2205.14135)
  - [FlashAttention-2](https://arxiv.org/abs/2307.08691)
  - [FlashAttention-3](https://arxiv.org/abs/2407.08608)
  - [Flash-Decoding](https://crfm.stanford.edu/2023/10/12/flashdecoding.html)
  - [Online normalizer calculation for
    softmax](https://arxiv.org/abs/1805.02867)
