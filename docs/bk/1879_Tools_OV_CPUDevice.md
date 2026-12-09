-----

| Title     | Tools OV CPUDevice                                     |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T10:46:22Z`                                 |
| Updated @ | `2026-12-09T10:46:22Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1879) |

-----

# CPU 设备详解

CPU 是 OpenVINO 最成熟的设备，几乎支持所有算子和精度。理解它的关键属性有助于调优。

## 基本特点

  - 使用 oneDNN 与自研的 JIT 内核，按指令集（AVX2、AVX-512、AMX）分发，见 [oneDNN
    Post-ops](0577_Tools_OV_OneDNN_PostOps.md) 与 [CPU
    Impl](0534_Tools_OV_OPs_CPUImpl.md)。
  - 支持 FP32、BF16（AVX-512 BF16 或 AMX）、FP16（新硬件）、INT8。
  - 混合架构 CPU（P 核与 E 核）有核类型感知的调度。

## 常用属性

| 属性                       | 含义                                  |
| ------------------------ | ----------------------------------- |
| `PERFORMANCE_HINT`       | LATENCY 偏向单请求低延迟，THROUGHPUT 偏向多请求吞吐 |
| `NUM_STREAMS`            | 并行流数，吞吐模式下默认较多                      |
| `INFERENCE_NUM_THREADS`  | 推理线程数                               |
| `ENABLE_HYPER_THREADING` | 是否使用超线程                             |
| `SCHEDULING_CORE_TYPE`   | 选择 P 核、E 核或任意                       |

表中属性名与取值以官方文档为准。

## 调优建议

  - 先用性能提示，再考虑手动设置线程与流。
  - 容器或多进程部署时限制每个进程的线程数，避免争抢。
  - 绑核策略与线程细节见 [CPU 线程调度](1912_Tools_OV_CPUThreading.md)。
  - 精度选择见 [精度提示](1883_Tools_OV_PrecisionHint.md)。

## Reference

  - [CPU
    Device](https://docs.openvino.ai/2025/openvino-workflow/running-inference/inference-devices-and-modes/cpu-device.html)
