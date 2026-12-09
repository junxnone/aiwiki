-----

| Title     | Tools OV ContinuousBatching                            |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T10:59:37Z`                                 |
| Updated @ | `2026-12-09T11:09:42Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1972) |

-----

# 连续批处理

传统静态批处理要等一批请求全部结束才处理下一批，短请求被长请求拖住。连续批处理（Continuous
Batching）在每个解码步动态加入新请求、移除已完成的请求，保持设备满载。

## 对比

``` mermaid
flowchart TD
    subgraph 静态批处理
    A1[请求 1 长] --> A3[等待最长的结束]
    A2[请求 2 短] --> A3
    end
    subgraph 连续批处理
    B1[每步重新组批] --> B2[完成的立即退出 新的立即加入]
    end
```

图说明：连续批处理按“步”调度，吞吐更高，尾延迟更低。

## 关键机制

  - 分页 KV 缓存：把 KV 缓存切成固定大小的块，按需分配，避免为每个请求预留最大长度。
  - 调度器：在每步选择哪些请求参与，并处理内存不足时的抢占。
  - 混合预填充与解码：新请求的预填充可以与其他请求的解码合并执行。

## GenAI 用法

``` python
scheduler = ov_genai.SchedulerConfig()
scheduler.max_num_batched_tokens = 256
scheduler.cache_size = 4
pipe = ov_genai.LLMPipeline("model_dir", "GPU", scheduler_config=scheduler)

prompts = ["问题一", "问题二", "问题三"]
results = pipe.generate(prompts, max_new_tokens=100)
```

其中：

  - 提供 `scheduler_config` 后，管线使用连续批处理后端。
  - `max_num_batched_tokens` 限制每步处理的 token 数，`cache_size` 是 KV 缓存预算。
  - 一次性传入多个提示，或在服务里并发调用。

## 适用

服务端多用户并发场景收益明显；单用户单请求没有区别。服务化部署见 [LLM
服务部署](1989_Tools_OV_LLMServing.md)，前缀复用见
[前缀缓存](1971_Tools_OV_PrefixCache.md)。

## Reference

  - [Kwon et al., Efficient Memory Management for LLM Serving with
    PagedAttention](https://arxiv.org/abs/2309.06180)
