-----

| Title     | Tools OV ThroughputOpt                                 |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T10:54:00Z`                                 |
| Updated @ | `2026-12-09T10:54:00Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1919) |

-----

# 吞吐量优化

吞吐量指单位时间处理的样本数。离线批处理、服务端多路并发关注吞吐，关键是让设备保持忙碌。

## 起点

``` python
compiled = core.compile_model("model.xml", "CPU", {"PERFORMANCE_HINT": "THROUGHPUT"})
n = compiled.get_property("OPTIMAL_NUMBER_OF_INFER_REQUESTS")
requests = [compiled.create_infer_request() for _ in range(n)]
```

其中：吞吐提示会开启多个并行流；建议的请求数由 `OPTIMAL_NUMBER_OF_INFER_REQUESTS`
给出，创建足够的请求才能把流用满。

## 常用手段

| 手段    | 说明                                                           |
| ----- | ------------------------------------------------------------ |
| 异步多请求 | 用 `AsyncInferQueue`，见 [异步推理与多流](0941_Tools_OV_AsyncInfer.md) |
| 增大批   | 批越大，设备利用率越高，见 [自动批处理](1882_Tools_OV_AutoBatch.md)            |
| 低精度   | INT8、FP16                                                    |
| 流水线   | 解码、预处理、推理、后处理分线程，各自不等待                                       |
| 多设备   | `AUTO` 或多 GPU，见 [多 GPU 使用](1884_Tools_OV_MultiGPU.md)        |

表中手段可叠加。

## 异步队列示例

``` python
queue = ov.AsyncInferQueue(compiled, n)
queue.set_callback(lambda req, userdata: results.append(req.get_output_tensor(0).data.copy()))
for item in data:
    queue.start_async({0: item})
queue.wait_all()
```

其中：队列自动选择空闲请求，回调里复制输出，避免被下一次推理覆盖。

## 注意

  - 若数据加载或预处理比推理慢，瓶颈不在设备，需要先优化这些环节，参见
    [延迟优化](1918_Tools_OV_LatencyOpt.md)。
  - 用 [benchmark\_app](0937_Tools_OV_BenchmarkApp.md) 的 `-hint
    throughput` 确认上限。

## Reference

  - [Optimize for
    Throughput](https://docs.openvino.ai/2025/openvino-workflow/running-inference/optimize-inference/optimizing-throughput.html)
