-----

| Title     | Tools OV GPUMemory                                     |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T10:54:34Z`                                 |
| Updated @ | `2026-12-09T10:54:34Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1937) |

-----

# GPU 内存管理

GPU 内存分为权重、激活、内部缓冲与（LLM 的）KV 缓存。独立显卡有专用显存，集成显卡与 CPU 共享系统内存。

## 内存池与复用

GPU 插件以内存池方式分配，并在互不重叠生命周期的中间张量之间复用同一块内存，从而降低峰值占用：

``` mermaid
flowchart LR
    A[层 1 输出] --> B[层 2 输出]
    B --> C[层 3 输出]
    C --> D[复用层 1 的内存]
```

图说明：层 1 的输出在层 3 开始前已不再使用，其内存被后续张量复用。

## 影响占用的因素

| 因素     | 说明                        |
| ------ | ------------------------- |
| 精度     | FP16 比 FP32 少一半，INT4 权重更少 |
| 流数与批大小 | 每个流有独立的激活缓冲               |
| 动态形状   | 需要为可能的最大形状预留或按需分配         |
| 集成显卡   | 与系统共享，受系统内存限制             |

表说明：吞吐模式下流数多，占用也大。

## 查询

``` python
print(core.get_property("GPU", "GPU_DEVICE_TOTAL_MEM_SIZE"))
print(compiled.get_property("GPU_MEMORY_STATISTICS"))
```

其中：前者给出设备总内存，后者给出当前各类内存的使用统计；属性名与可用性以版本文档为准。

## 优化

  - 压缩权重，见 [4 比特权重压缩](1905_Tools_OV_Int4.md)。
  - 降低流数、批大小，见 [内存占用优化](1921_Tools_OV_MemoryOpt.md)。
  - 共享主机与设备内存的零拷贝路径见 [GPU Remote
    Tensor](1890_Tools_OV_GPURemoteTensor.md)。

## Reference

  - [GPU
    Device](https://docs.openvino.ai/2025/openvino-workflow/running-inference/inference-devices-and-modes/gpu-device.html)
