-----

| Title     | LM Basics KVMemory                                    |
| --------- | ----------------------------------------------------- |
| Created @ | `2026-12-02T10:18:29Z`                                |
| Updated @ | `2026-12-02T13:21:00Z`                                |
| Labels    | \`\`                                                  |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/901) |

-----

# KV 的内存占用计算

自回归推理为避免重复计算，会缓存每层每个 token 的 **K、V 向量（KV Cache）**。上下文越长、并发越高，KV Cache
越大，常常**超过权重本身**，成为部署的主要显存开销。属于 [LM
RoadMap](0858_LM_RoadMap.md)，机制见 [Infer
KVCache](0838_LM_Infer_KVCache.md)。

## 基本公式

$$ M\_{KV} = 2 \\times L \\times n\_{kv} \\times d\_{head} \\times T
\\times B \\times b $$

其中：

  - $2$：K 与 V 各一份；
  - $L$：Transformer 层数；
  - $n\_{kv}$：KV 头数（MHA 时 $=n\_h$，GQA / MQA 时更少，见 [MQA 与
    GQA](0897_LM_Basics_GQA.md)）；
  - $d\_{head}$：每个头的维度；
  - $T$：序列长度（提示 + 生成）；
  - $B$：同时服务的序列数（并发 / 批大小）；
  - $b$：每个元素的字节数（FP16/BF16 为 2，FP8 / INT8 为 1，INT4 为 0.5）。

**每个 token** 的 KV 大小（与 $T$、$B$ 无关）：

$$ m\_{\\text{token}} = 2,L,n\_{kv},d\_{head},b $$

其中：各符号同上。该值乘以总缓存 token 数（所有序列长度之和）即为总 KV Cache。

## 常见模型的每 token KV 大小（FP16）

| 模型                       | $L$ | $n\_{kv}$   | $d\_{head}$ | 每 token KV                                        |
| ------------------------ | --- | ----------- | ----------- | ------------------------------------------------- |
| LLaMA-2-7B（MHA）          | 32  | 32          | 128         | 0.5 MB                                            |
| LLaMA-2-13B（MHA）         | 40  | 40          | 128         | 0.78 MB                                           |
| LLaMA-2-70B（GQA, 8 KV 头） | 80  | 8           | 128         | 0.31 MB                                           |
| LLaMA-3-8B（GQA, 8）       | 32  | 8           | 128         | 0.125 MB                                          |
| LLaMA-3-70B（GQA, 8）      | 80  | 8           | 128         | 0.31 MB                                           |
| Qwen2.5-7B（GQA, 4）       | 28  | 4           | 128         | 约 0.055 MB                                        |
| DeepSeek-V3（MLA）         | 61  | 潜在向量 512+64 | —           | 约 0.07 MB（见 [MLA 多头潜在注意力](0898_LM_Basics_MLA.md)） |

表中五列：模型、层数、KV 头数、头维度、每 token KV（按公式 FP16 计算，约值）。

## 估算示例

LLaMA-3-8B，FP16，单请求上下文 8192，并发 32：

$$ M\_{KV} = 0.125\\ \\text{MB}\\times 8192 \\times 32 \\approx 32\\
\\text{GB} $$

其中：$0.125$ MB 是每 token KV；$8192$ 是序列长度；$32$ 是并发数。而模型权重（FP16）只有约 16 GB ——
**KV Cache 是权重的两倍**。所以高并发 / 长上下文服务的容量规划必须以 KV Cache 为主，见 [Deploy
Sizing](0844_LM_Deploy_Sizing.md)。

## 可服务的并发数

给定显存预算：

$$ B\_{\\max}\\approx \\frac{M\_{\\text{GPU}}\\cdot u -
M\_{\\text{weights}} - M\_{\\text{overhead}}}{m\_{\\text{token}}\\cdot
\\bar T} $$

其中：$M\_{\\text{GPU}}$ 是显存总量；$u$ 是利用率上限（如 0.9）；$M\_{\\text{overhead}}$
是激活和框架开销；$\\bar T$ 是平均序列长度（提示 + 输出）。vLLM 启动日志会直接打印 "GPU KV cache
size: N tokens"，对应的就是可缓存 token 总数。

## 减小 KV Cache 的方法

| 方法                                 | 效果                           | 相关                                                                      |
| ---------------------------------- | ---------------------------- | ----------------------------------------------------------------------- |
| GQA / MQA / MLA                    | 减少 KV 头或压缩                   | [MQA 与 GQA](0897_LM_Basics_GQA.md)、[MLA 多头潜在注意力](0898_LM_Basics_MLA.md) |
| **KV Cache 量化**（FP8 / INT8 / INT4） | 字节数 $b$ 减半或更多                | [KV Cache 量化](0708_MO_Quantization_KVCache.md)                          |
| **PagedAttention**                 | 分页管理，消除碎片，利用率从 \~40% 到近 100% | [PagedAttention 与 vLLM](1000_LM_Infer_PagedAttention.md)                |
| **Prefix Cache**                   | 共享相同前缀的 KV                   | [Prefix Cache](1002_LM_Infer_PrefixCache.md)                            |
| 滑动窗口 / 驱逐                          | 只保留部分 token                  | [滑动窗口注意力](0899_LM_Basics_SlidingWindow.md)                              |
| 卸载到 CPU / SSD                      | 用容量换带宽                       | [KV Cache 卸载与分层](1006_LM_Infer_KVOffload.md)                            |
| 缩短上下文                              | 摘要 / RAG                     | [上下文压缩](1013_LM_Infer_ContextCompression.md)                            |

表中三列：方法、效果、相关。

## 计算小工具

``` python
def kv_bytes_per_token(L, n_kv, d_head, bytes_per=2):
    return 2 * L * n_kv * d_head * bytes_per

def kv_total_gb(L, n_kv, d_head, tokens_total, bytes_per=2):
    return kv_bytes_per_token(L, n_kv, d_head, bytes_per) * tokens_total / 1e9

# LLaMA-3-8B：32 层，8 个 KV 头，128 维
print(kv_bytes_per_token(32, 8, 128) / 1e6, "MB/token")                  # 0.131 MB（按 10^6 字节计）
print(kv_total_gb(32, 8, 128, 8192 * 32), "GB for 32×8K")
```

也可以从 Hugging Face `config.json`
读取：`num_hidden_layers`、`num_key_value_heads`、`head_dim`（或
`hidden_size / num_attention_heads`）。

## 注意事项

  - 总长度包含**提示与已生成**的 token；
  - 推理框架还有**块碎片**与预留，实际占用略高于公式；
  - 张量并行下，KV 按头切分到各卡，每卡占用约为总量 / TP（KV 头数少于 TP 时会复制）；
  - 多模态模型的**图像 token** 同样占用 KV Cache，高分辨率图像可达数千 token，见
    [高分辨率与动态分辨率](1120_LM_VLM_HighResolution.md)。

## Reference

  - [Efficient Memory Management for LLM Serving with
    PagedAttention](https://arxiv.org/abs/2309.06180)
  - [Transformer Inference
    Arithmetic](https://kipp.ly/transformer-inference-arithmetic/)
  - [vLLM Documentation](https://docs.vllm.ai/)
