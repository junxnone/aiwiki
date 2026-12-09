-----

| Title     | Tools OV LongContext                                   |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T10:59:49Z`                                 |
| Updated @ | `2026-12-09T10:59:49Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1978) |

-----

# 长上下文与内存

长上下文（数万到数十万 token）会同时带来两个压力：预填充计算量随长度平方增长，KV 缓存内存随长度线性增长。

## 压力来源

KV 缓存大小：

$$M\_{\\mathrm{KV}} = 2 \\cdot L\_{\\mathrm{layers}} \\cdot
n\_{\\mathrm{kv}} \\cdot d\_h \\cdot T \\cdot b$$

其中 $L\_{\\mathrm{layers}}$ 是层数，$n\_{\\mathrm{kv}}$ 是 KV 头数，$d\_h$
是头维度，$T$ 是上下文长度，$b$ 是每元素字节数。$T$ 翻倍，缓存翻倍。

## 手段汇总

| 压力    | 手段          | 文章                                          |
| ----- | ----------- | ------------------------------------------- |
| KV 内存 | 低精度缓存       | [KV 缓存压缩](1911_Tools_OV_KVCacheCompress.md) |
| KV 内存 | 淘汰不重要 token | [KV 缓存淘汰](1973_Tools_OV_KVEviction.md)      |
| 预填充时间 | 稀疏注意力       | [稀疏注意力](1974_Tools_OV_SparseAttention.md)   |
| 重复计算  | 复用共享前缀      | [前缀缓存](1971_Tools_OV_PrefixCache.md)        |
| 权重    | INT4 压缩     | [4 比特权重压缩](1905_Tools_OV_Int4.md)           |

表说明：长上下文要几种手段组合使用。

## 实践建议

  - 先算账：根据模型的层数、KV 头数（GQA 模型较少）估算 KV 大小，确认设备装得下。
  - 控制 `max_new_tokens` 与提示长度上限。
  - 检索增强场景只送入相关片段，而不是整个文档，见 [RAG 应用](1971_Tools_OV_RAG.md)。
  - 评估长上下文质量时用针对性任务（如大海捞针式检索），而不只看困惑度。

## Reference

  - [Long-context
    Inference](https://docs.openvino.ai/2025/openvino-workflow-generative.html)
