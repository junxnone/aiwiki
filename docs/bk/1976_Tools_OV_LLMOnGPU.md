-----

| Title     | Tools OV LLMOnGPU                                      |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T10:59:45Z`                                 |
| Updated @ | `2026-12-09T10:59:45Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1976) |

-----

# GPU 上跑 LLM

GPU 通常能提供比 CPU 更高的 LLM 吞吐，集成显卡与独立显卡（Arc 等）均可使用。

## 快速开始

``` python
import openvino_genai as ov_genai
pipe = ov_genai.LLMPipeline("model_int4", "GPU", CACHE_DIR="gpu_cache")
print(pipe.generate("介绍一下 OpenVINO。", max_new_tokens=200))
```

其中：设备改为 `GPU`，缓存目录避免每次启动重新编译内核，见
[内核编译与缓存](1936_Tools_OV_GPUKernelCache.md)。

## 内存估算

显存需求大致为：

$$M \\approx M\_{\\mathrm{weights}} + M\_{\\mathrm{KV}} +
M\_{\\mathrm{act}}$$

其中 $M\_{\\mathrm{weights}}$ 是权重（INT4 约为参数量的一半字节数），$M\_{\\mathrm{KV}}$ 是
KV 缓存，见 [KV 缓存压缩](1911_Tools_OV_KVCacheCompress.md)，$M\_{\\mathrm{act}}$
是激活与内部缓冲。

## 选择压缩

| 显存   | 建议                                                  |
| ---- | --------------------------------------------------- |
| 充足   | INT8 或 FP16，精度更高                                    |
| 紧张   | INT4 权重压缩，见 [LLM INT4 实战](1916_Tools_OV_LLMInt4.md) |
| 集成显卡 | 与系统共享内存，选较小模型加 INT4                                 |

表说明：先保证装得下，再谈速度。

## 性能要点

  - 预填充是计算密集的，解码是带宽密集的：INT4 对解码加速明显。
  - 首 token 延迟与提示长度成正比，长提示可考虑 [稀疏注意力](1974_Tools_OV_SparseAttention.md)。
  - 驱动与设备准备见 [GPU 驱动配置](1845_Tools_OV_GPUDriver.md)。

## Reference

  - [GPU
    Device](https://docs.openvino.ai/2025/openvino-workflow/running-inference/inference-devices-and-modes/gpu-device.html)
