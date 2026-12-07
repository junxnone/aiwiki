-----

| Title     | x Pipeline LatencyBudget                               |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-07T14:49:32Z`                                 |
| Updated @ | `2026-12-07T15:02:37Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1756) |

-----

# 延迟预算分解、流水线并行与零拷贝

视觉系统的端到端延迟不只是模型推理时间，而是“采集 → 传输 → 解码 → 预处理 → 推理 → 后处理 →
输出”整条链路的总和。优化之前要先把延迟拆开、找到瓶颈。

## 延迟预算分解

``` mermaid
flowchart LR
    A["曝光+读出"] --> B["传输 (USB/GigE/网络)"] --> C["解码 (H.264 等)"] --> D["预处理: 缩放/色彩/归一化"] --> E["推理"] --> F["后处理: 解码/NMS/跟踪"] --> G["输出: 显示/控制/网络"]
```

图中：从相机曝光开始，每一环节都消耗时间，累计即端到端延迟（glass-to-glass）。

| 环节    | 典型耗时     | 决定因素                     | 优化方向                                                                                               |
| ----- | -------- | ------------------------ | -------------------------------------------------------------------------------------------------- |
| 曝光与读出 | 1–30 ms  | 曝光时间、传感器读出（滚动/全局快门）      | 缩短曝光、增强光源，见 [Exposure](0789_Media_Image_Camera_Exposure.md)                                        |
| 传输    | 1–50 ms  | 带宽、接口、网络抖动               | 降低分辨率/位深、用有线、GigE 巨型帧                                                                              |
| 解码    | 2–20 ms  | 编码格式、GOP、软/硬解            | 硬件解码，见 [硬件编解码](0772_Media_Video_HWCodec.md)；缩短 GOP（见 [低延迟](0037_Media_Image_Camera_LowLatency.md)） |
| 预处理   | 1–15 ms  | resize、颜色转换、归一化（CPU 常较慢） | GPU / VPP、融合进模型（见 [OpenVINO 优化](0509_Tools_OV_Optimizations.md)）                                   |
| 推理    | 2–100 ms | 模型、精度、硬件                 | 量化、剪枝、换更小模型，见 [量化总览](0312_MO_Quantization.md)                                                      |
| 后处理   | 1–20 ms  | 候选框数、NMS 实现、跟踪           | 融合/并行，见 [NMS 实现](1749_MO_Postprocess_NMS.md)                                                       |
| 输出    | 1–20 ms  | 显示刷新、控制总线、编码推流           | 异步输出、WebRTC，见 [WebRTC](1734_Media_Video_WebRTC.md)                                                 |

表中耗时仅为量级，务必在目标系统实测。

## 如何测量

1.  **逐段打时间戳**：在每个环节入口/出口用单调时钟（`time.perf_counter`）记录，输出每段的均值、P95、P99
    和最大值；
2.  **延迟看 P99 而非平均**：实时系统（控制、质检）必须满足最坏情况；
3.  **端到端校准**：用 LED 闪烁 + 高速相机，或在帧中嵌入时间戳，测实际 glass-to-glass
    延迟，核对内部时间戳的总和；
4.  **区分延迟与吞吐**：流水线能把吞吐提高，但不会降低单帧延迟（反而可能增加）。

## 流水线并行

串行执行时总耗时 $T\_{serial}=\\sum\_i t\_i$，帧率
$=1/T\_{serial}$。把各环节放到不同线程/设备上并行，形成流水线：

$$ \\mathrm{FPS}*{pipe}=\\frac{1}{\\max\_i t\_i},\\qquad
L*{pipe}\\approx\\sum\_i t\_i+\\text{排队时间} $$

其中：

  - $t\_i$：第 $i$ 个环节的单帧处理时间；吞吐由最慢的环节（瓶颈）决定
  - 单帧延迟 $L\_{pipe}$ 仍至少是各环节之和，并且级间队列会带来额外排队延迟

设计要点：

  - **瓶颈优先**：优化最慢的环节才有意义（Amdahl 定律）；
  - **队列深度要小**：深队列提高吞吐但增加延迟；实时场景用深度 1–2 的队列，满了就丢弃旧帧（`leaky`/“只处理最新帧”）；
  - **背压与丢帧**：下游处理不过来时丢帧，而不是无限堆积；
  - **线程模型**：采集线程、预处理线程、推理线程（异步，见
    [同步与异步推理](1750_Tools_OV_AsyncInfer.md)）、后处理线程；Python
    注意 GIL，重计算放在释放 GIL 的原生库中，或使用多进程；
  - **批处理的权衡**：多路视频合批提高吞吐，但需要等待凑批，增加延迟；
  - 框架：GStreamer / DeepStream / DL Streamer 天然是流水线，见
    [视频分析流水线](1735_Media_Tools_DeepStream.md)。

## 零拷贝

数据在 CPU 与 GPU / 加速器之间拷贝既耗时又占带宽，应尽可能避免：

| 手段            | 说明                                                                                |
| ------------- | --------------------------------------------------------------------------------- |
| 硬件解码输出显存帧     | 解码结果直接留在 GPU 显存（VA-API / NVDEC 的 DMABuf / CUDA 内存），不回读到系统内存                       |
| GPU 预处理       | 缩放、颜色转换在 GPU 上完成，直接作为推理输入（remote tensor / `cudaMemcpy` 之外的共享）                     |
| 共享内存 / DMABuf | 进程间、设备间共享同一块物理内存，不复制                                                              |
| 统一内存          | 嵌入式 SoC（Jetson、集成显卡）CPU/GPU 共享内存，映射而非拷贝，见 [Jetson](1751_Tools_Jetson_TensorRT.md) |
| 固定页锁定内存       | `pinned memory` 加速 CPU↔GPU 传输，可与计算重叠（异步拷贝流）                                       |
| 避免 NumPy 往返   | 不要在 Python 中把张量 `.cpu().numpy()` 再送回设备；全程在设备端                                     |
| 输出只传结果        | 后处理在设备端完成，只回传最终的几十个框而非整张特征图                                                       |

表中从高层到底层。OpenVINO 中使用 Remote Tensor / `GPU` 插件的 DMABuf / VA
共享，实现解码到推理零拷贝；GStreamer 则通过
`video/x-raw(memory:VAMemory)` 等 caps 保持显存。

内存拷贝开销估算：一帧 1080p RGB（约 6 MB）每秒 30 帧、每帧拷贝两次，仅 PCIe 带宽就需要 \~360
MB/s，且拷贝会占用 CPU 与同步等待，对多路视频影响很大。

## 排查流程

1.  逐段计时，找出占比最大的环节；
2.  看设备利用率：GPU 利用率低而延迟高，说明 CPU 侧串行或拷贝是瓶颈；
3.  逐项应用：硬件解码 → GPU 预处理 → 零拷贝 → 异步推理 → 流水线并行 → 模型压缩；
4.  每一步重新测量，确认收益；
5.  在最坏场景（目标数最多、负载最高、网络最差）下验证 P99 延迟是否满足预算。

## Reference

  - [GStreamer -
    Latency](https://gstreamer.freedesktop.org/documentation/additional/design/latency.html)
  - [Intel DL Streamer - Optimizations](https://dlstreamer.github.io/)
  - [NVIDIA DeepStream -
    Performance](https://docs.nvidia.com/metropolis/deepstream/dev-guide/text/DS_Performance.html)
