-----

| Title     | Tools OV FirstInferLatency                             |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T10:54:01Z`                                 |
| Updated @ | `2026-12-09T10:54:01Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1920) |

-----

# 首次推理延迟

首次推理往往比稳态慢得多，因为要做模型读取、图优化、内核编译、内存分配等一次性工作。

## 时间构成

``` mermaid
flowchart LR
    A[read_model] --> B[compile_model]
    B --> C[首次 infer 内存初始化]
    C --> D[稳态推理]
```

图说明：`compile_model` 在 GPU、NPU 上最耗时，包括内核生成与编译；首次 `infer` 还有少量初始化。

## 降低办法

| 手段            | 说明                                                                                        |
| ------------- | ----------------------------------------------------------------------------------------- |
| 模型缓存          | 设置 `CACHE_DIR`，第二次起直接加载编译结果，见 [模型缓存](0943_Tools_OV_ModelCache.md)                         |
| 使用 IR 而非 ONNX | 减少前端解析时间                                                                                  |
| 内存映射权重        | 加快读取，见 [权重共享与序列化](1870_Tools_OV_Serialization.md)                                         |
| AUTO 设备       | 先用 CPU 快速响应，后台编译 GPU，再切换，见 [AUTO / HETERO / MULTI](0578_Tools_OV_OPs_PluginScheduling.md) |
| 预热            | 启动时先跑一次假输入                                                                                |

表说明：缓存的收益最大，AUTO 解决“启动即要用”的场景。

## 测量

``` python
import time
t0 = time.perf_counter(); compiled = core.compile_model("model.xml", "GPU"); t1 = time.perf_counter()
req = compiled.create_infer_request(); req.infer({0: x}); t2 = time.perf_counter()
print("compile", t1 - t0, "first infer", t2 - t1)
```

其中：分开测量编译与首次推理，才知道时间花在哪。

## 提示

  - 缓存与版本绑定，升级后第一次会重新生成。
  - 缓存目录要有写权限，多进程共享时避免并发冲突。

## Reference

  - [Optimize Latency: Model
    Caching](https://docs.openvino.ai/2025/openvino-workflow/running-inference/optimize-inference/optimizing-latency/model-caching-overview.html)
