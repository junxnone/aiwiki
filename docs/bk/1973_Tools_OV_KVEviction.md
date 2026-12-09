-----

| Title     | Tools OV KVEviction                                    |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T10:59:39Z`                                 |
| Updated @ | `2026-12-09T10:59:39Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1973) |

-----

# KV 缓存淘汰

序列越长，KV 缓存越大。当缓存预算有限时，可以丢弃对后续生成不重要的 token，使缓存体积保持在固定上限，这就是 KV 缓存淘汰（Cache
Eviction）。

## 思路

注意力分数高的 token 对输出贡献大。常见保留策略：

  - 起始 token（“注意力汇聚点”）始终保留；
  - 最近的若干 token 始终保留；
  - 中间部分按累计注意力分数保留得分高的，其余丢弃。

<!-- end list -->

``` mermaid
flowchart LR
    A[起始区 保留] --- B[中间区 按分数淘汰] --- C[最近区 保留]
```

图说明：缓存分为三个区域，只有中间区域参与淘汰。

## 缓存上限

淘汰后每层缓存长度被限制为：

$$L\_{\\mathrm{cache}} = L\_{\\mathrm{start}} + L\_{\\mathrm{evictable}}
+ L\_{\\mathrm{recent}}$$

其中 $L\_{\\mathrm{start}}$ 是起始区长度，$L\_{\\mathrm{evictable}}$
是中间保留的最大长度，$L\_{\\mathrm{recent}}$
是最近区长度。无论生成多长，缓存不超过这个值。

## GenAI 配置

``` python
eviction = ov_genai.CacheEvictionConfig(
    start_size=32, recent_size=128, max_cache_size=672,
    aggregation_mode=ov_genai.AggregationMode.NORM_SUM)
scheduler = ov_genai.SchedulerConfig()
scheduler.use_cache_eviction = True
scheduler.cache_eviction_config = eviction
```

其中各字段含义见上；`aggregation_mode` 决定如何汇总各层各头的注意力分数。配置名称随版本可能调整，以官方文档为准，后端见
[连续批处理](1972_Tools_OV_ContinuousBatching.md)。

## 取舍

长文本质量会有损失，需要在任务上评估，方法见 [量化精度评估](1901_Tools_OV_QuantEval.md)。与低精度存储互补，见
[KV 缓存压缩](1911_Tools_OV_KVCacheCompress.md)。

## Reference

  - [Xiao et al., Efficient Streaming Language Models with Attention
    Sinks](https://arxiv.org/abs/2309.17453)
