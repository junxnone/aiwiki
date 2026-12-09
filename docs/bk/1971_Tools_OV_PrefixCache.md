-----

| Title     | Tools OV PrefixCache                                   |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T10:59:35Z`                                 |
| Updated @ | `2026-12-09T10:59:35Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1971) |

-----

# 前缀缓存

很多请求共享相同的开头：系统提示、少样本示例、多轮对话的历史。前缀缓存（Prefix Caching）把这些共同前缀对应的 KV
缓存保存下来，后续请求直接复用，省去重复的预填充计算。

## 原理

``` mermaid
flowchart LR
    A[请求 1 系统提示 + 问题 A] --> C[KV 块缓存]
    B[请求 2 系统提示 + 问题 B] -->|命中共享前缀| C
    C --> D[只计算新增部分]
```

图说明：两个请求前缀相同，第二个请求命中缓存，只计算不同的部分。

## 收益估计

预填充计算量与提示长度成正比。若共享前缀长度为 $L\_p$，总提示长度为 $L$，命中后预填充工作量约为原来的：

$$\\frac{L - L\_p}{L}$$

其中 $L\_p / L$ 越大，节省越多，首 token 延迟下降越明显。

## GenAI 用法

前缀缓存基于连续批处理的分页 KV 缓存，通过调度配置开启：

``` python
scheduler = ov_genai.SchedulerConfig()
scheduler.enable_prefix_caching = True
scheduler.cache_size = 4          # GB
pipe = ov_genai.LLMPipeline("model_dir", "CPU", scheduler_config=scheduler)
```

其中：`cache_size` 是 KV 缓存预算（GB），`enable_prefix_caching`
开启前缀复用。配置项以所用版本文档为准，调度机制见
[连续批处理](1972_Tools_OV_ContinuousBatching.md)。

## 注意

  - 只有前缀逐 token 完全相同才命中，系统提示中夹带时间戳会让缓存失效。
  - 缓存占用内存，容量满时按策略淘汰，见 [KV 缓存淘汰](1973_Tools_OV_KVEviction.md)。
  - 多轮对话见 [流式输出与对话历史](1958_Tools_OV_StreamChat.md)。

## Reference

  - [Prefix
    Caching](https://docs.vllm.ai/en/latest/features/automatic_prefix_caching.html)
