-----

| Title     | Tools OV MemoryOpt                                     |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T10:54:04Z`                                 |
| Updated @ | `2026-12-09T10:54:04Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1921) |

-----

# 内存占用优化

内存包括权重、激活（中间张量）、插件内部缓冲与 KV 缓存。优化前先区分哪一类占大头。

## 估算

权重内存：

$$M\_{w} = N\_{\\mathrm{params}} \\cdot b$$

其中 $N\_{\\mathrm{params}}$ 是参数个数，$b$ 是每个参数的字节数（FP32 为 4，FP16 为 2，INT8 为
1，INT4 约 0.5）。

## 手段

| 目标          | 做法                                                  |
| ----------- | --------------------------------------------------- |
| 减少权重        | FP16、INT8、INT4，见 [4 比特权重压缩](1905_Tools_OV_Int4.md)  |
| 避免重复加载      | 多个请求共享同一个 `CompiledModel`                           |
| 降低读取峰值      | 内存映射，见 [权重共享与序列化](1870_Tools_OV_Serialization.md)   |
| 减少激活        | 更小的批、更小的输入分辨率                                       |
| LLM 的 KV 缓存 | 低精度缓存，见 [KV 缓存压缩](1911_Tools_OV_KVCacheCompress.md) |
| 控制并发        | 每个流都有各自的内部缓冲，流数越多占用越多                               |

表说明：LLM 场景里权重与 KV 缓存是主体，视觉模型里常是激活。

## 测量

  - Linux：`/usr/bin/time -v` 或 `ps` 观察峰值常驻内存。
  - 区分加载阶段与稳态：编译时峰值通常高于推理时。
  - GPU 显存用厂商工具查看。

## 提示

流数、批大小直接影响内存与吞吐，需联合权衡，见 [吞吐量优化](1919_Tools_OV_ThroughputOpt.md)。GPU
侧的细节见 [GPU 内存管理](1937_Tools_OV_GPUMemory.md)。

## Reference

  - [Optimize
    Inference](https://docs.openvino.ai/2025/openvino-workflow/running-inference/optimize-inference.html)
