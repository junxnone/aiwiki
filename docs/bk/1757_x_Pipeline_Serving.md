-----

| Title     | x Pipeline Serving                                     |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-07T14:49:37Z`                                 |
| Updated @ | `2026-12-07T15:02:42Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1757) |

-----

# 服务化推理：框架、动态批处理与 GPU 利用率

把视觉模型部署为网络服务（HTTP /
gRPC），供多个客户端调用，需要处理并发请求、批处理、资源调度。核心目标：在满足延迟（SLO）的前提下尽量提高吞吐与
GPU 利用率。

## 服务化框架

| 框架                               | 特点                                                                                   |
| -------------------------------- | ------------------------------------------------------------------------------------ |
| NVIDIA Triton Inference Server   | 多框架后端（TensorRT / ONNX Runtime / PyTorch / OpenVINO），动态批处理、模型并发、模型编排（ensemble/BLS）、指标 |
| OpenVINO Model Server（OVMS）      | Intel 平台，gRPC/REST，支持 DAG 流水线、动态 shape，见 [OpenVINO 总览](0185_Tools_OV.md)             |
| TorchServe / BentoML / Ray Serve | Python 生态，易用，自定义逻辑灵活                                                                 |
| ONNX Runtime Server、KServe       | 通用，K8s 集成                                                                            |
| FastAPI + 自写推理                   | 最灵活，但并发、批处理需自己实现                                                                     |

表中框架按功能完整度粗略排列：生产环境一般优先用 Triton / OVMS 等成熟方案。

## 服务架构

``` mermaid
flowchart LR
    C1[客户端 1] --> LB[负载均衡]
    C2[客户端 2] --> LB
    C3[客户端 N] --> LB
    LB --> S["推理服务: 请求队列"]
    S --> DB["动态批处理器: 凑批"]
    DB --> M1["模型实例 1 (GPU 0)"]
    DB --> M2["模型实例 2 (GPU 0/1)"]
    M1 --> R[返回结果]
    M2 --> R
```

图中：多个客户端的请求进入队列，动态批处理器把短时间内到达的请求合并成一批送入模型实例，多个实例并行使用 GPU；结果按请求拆分返回。

## 动态批处理

GPU 对大 batch 效率高（并行度更高、固定开销摊薄），但客户端请求通常是单张图。动态批处理在服务端把到达的请求合并：

  - 触发条件：队列中请求数达到 `preferred_batch_size`，或等待超过
    `max_queue_delay`（微秒/毫秒级）；
  - 权衡：等待凑批增加延迟，但提高吞吐；延迟预算严格时设置较小的 `max_queue_delay`。

吞吐与延迟的关系（简化）：批大小 $B$ 下单批推理时间 $t(B)\\approx t\_0+\\beta B$（$t\_0$
固定开销，$\\beta$ 每样本边际时间）：

$$ \\mathrm{Throughput}(B)=\\frac{B}{t\_0+\\beta B},\\qquad
\\mathrm{Latency}(B)\\approx t\_{wait}+t\_0+\\beta B $$

其中：

  - $t\_0$：与批大小无关的启动/调度开销；$\\beta$：每个样本的边际计算时间；$t\_{wait}$：凑批等待时间
  - $B$ 增大，吞吐趋近上限 $1/\\beta$，而延迟线性增长，所以存在“拐点”，需要按 SLO 选择

Triton 配置示例（`config.pbtxt`）：

``` text
max_batch_size: 16
dynamic_batching { preferred_batch_size: [4, 8] max_queue_delay_microseconds: 2000 }
instance_group [{ count: 2, kind: KIND_GPU }]
```

注意：动态批处理要求模型支持可变 batch 维度，输入图像尺寸需一致（或在服务端预处理中统一尺寸）；变长输入需要填充或分桶。

## 并发与模型实例

  - **多实例**：同一 GPU 上放多个模型实例（`instance_group
    count`），让一个实例做拷贝/预处理时，另一个在计算，隐藏延迟；
  - **多 GPU**：每个 GPU 一个或多个实例，负载均衡；
  - **CUDA 流**：每个实例使用独立流，使拷贝与计算重叠；
  - **CPU 工作线程**：预处理（解码 JPEG、缩放）常是瓶颈，应放入独立线程池或使用 GPU 解码（nvJPEG / DALI）。

## GPU 利用率

| 现象        | 原因                   | 对策                         |
| --------- | -------------------- | -------------------------- |
| 利用率低、延迟高  | 批太小、CPU 预处理/IO 瓶颈、串行 | 动态批处理、多实例、预处理异步化 / GPU 化   |
| 利用率高但吞吐不增 | 算力已饱和                | 模型压缩（量化、剪枝）、换更高效的结构、增加 GPU |
| 利用率抖动大    | 请求不均匀、批凑不齐           | 调整 `max_queue_delay`、限流、缓冲 |
| 显存不足      | 多实例/大 batch 占用       | 减少实例、降低最大 batch、FP16/INT8  |

表中是常见现象与对策。注意：`nvidia-smi` 的 “GPU-Util” 只反映“有内核在运行的时间比例”，不等于算力利用率；更准确的是
SM 活跃度、Tensor Core 利用率（DCGM、Nsight）。

## 监控与排查

指标：请求 QPS、端到端延迟（P50/P95/P99）、队列等待时间、批大小分布、GPU 利用率与显存、错误率。Triton 提供
Prometheus 指标（`nv_inference_queue_duration_us` 等），配合 Grafana 看板。

调优循环：

1.  用 `perf_analyzer`（Triton）或 `benchmark_app`（OpenVINO，见
    [benchmark\_app](0937_Tools_OV_BenchmarkApp.md)）测不同并发、批大小下的吞吐与延迟曲线；
2.  找出满足 P99 延迟 SLO 的最大吞吐点；
3.  调整实例数、批参数、精度，重复；
4.  压测时模拟真实负载分布（突发、长尾）。

## 视觉服务的特殊点

  - 图像传输占带宽：在客户端缩放/压缩（JPEG），或使用共享内存、gRPC 二进制；避免 base64 的 JSON；
  - 预处理放服务端并融合进模型（见 [OpenVINO
    优化](0509_Tools_OV_Optimizations.md)），保证训练推理一致；
  - 后处理（NMS 等）可以做成 ensemble 的一个步骤，或融合进模型，见 [NMS
    实现](1749_MO_Postprocess_NMS.md)；
  - 视频流场景更适合流水线框架（见 [视频分析流水线](1735_Media_Tools_DeepStream.md)）而不是逐帧请求；
  - 模型版本管理、灰度发布、回滚；
  - 冷启动：模型加载与编译（TensorRT 引擎、OpenVINO 编译缓存）耗时，需要预热请求。

## Reference

  - [NVIDIA Triton Inference
    Server](https://github.com/triton-inference-server/server)
  - [Triton - Dynamic
    Batcher](https://docs.nvidia.com/deeplearning/triton-inference-server/user-guide/docs/user_guide/model_configuration.html#dynamic-batcher)
  - [OpenVINO Model
    Server](https://docs.openvino.ai/2024/openvino-workflow/model-server/ovms_what_is_openvino_model_server.html)
  - [Ray Serve](https://docs.ray.io/en/latest/serve/index.html)
