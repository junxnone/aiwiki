-----

| Title     | Media Tools DeepStream                                 |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-07T14:41:01Z`                                 |
| Updated @ | `2026-12-07T15:00:59Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1735) |

-----

# DeepStream 与 DL Streamer：视频分析流水线

多路摄像头的实时 AI 分析需要把解码、预处理、推理、跟踪、渲染串成高吞吐流水线，并尽量避免 CPU 与 GPU 之间的内存拷贝。NVIDIA
DeepStream 与 Intel DL Streamer 是两个基于
[GStreamer](0109_Media_Tools_GStreamer.md) 的实现。

## 为什么用流水线框架

Python 里“读帧 → 预处理 → 推理 → 画框”逐步串行，吞吐低、延迟高、CPU 占用重。框架提供：

  - 硬件解码（见 [硬件编解码](0772_Media_Video_HWCodec.md)）和零拷贝：解码结果留在 GPU 显存中直接推理。
  - 多路批处理：把多路视频的帧合并成 batch 做推理，提升 GPU 利用率。
  - 内置元件：推理、跟踪、分析、OSD 绘制、编码、推流。
  - 异步与并行：各元件在独立线程运行，通过队列衔接。

## DeepStream（NVIDIA）

基于 GStreamer + TensorRT，运行在 NVIDIA GPU / Jetson 上。

``` mermaid
flowchart LR
    S1[RTSP 源 1] --> M
    S2[RTSP 源 2] --> M
    S3[文件源 N] --> M
    M["nvstreammux: 多路合批"] --> I["nvinfer: TensorRT 推理 (主检测)"]
    I --> T["nvtracker: 跟踪"]
    T --> I2["nvinfer: 二级分类"]
    I2 --> OSD["nvdsosd: 叠加框/文字"]
    OSD --> K["输出: 显示 / 编码 / RTSP 推流"]
```

图中：多路输入先经 `nvstreammux` 合并为批，主检测器推理后做跟踪，再对裁剪出的目标做二级分类，最后叠加并输出。

关键元件：

| 元件                          | 功能                                                                        |
| --------------------------- | ------------------------------------------------------------------------- |
| `nvv4l2decoder`             | 硬件解码                                                                      |
| `nvstreammux`               | 多路合批，设置 batch-size、宽高                                                     |
| `nvinfer`                   | TensorRT 推理，配置文件指定模型、精度（FP16/INT8）、后处理                                    |
| `nvtracker`                 | 多目标跟踪（IOU、NvDCF、DeepSORT），见 [多目标跟踪](1703_ML_Tasks_Image_Tracking_SORT.md) |
| `nvdsanalytics`             | 区域入侵、越线、计数                                                                |
| `nvmsgconv` / `nvmsgbroker` | 输出元数据到 Kafka / MQTT                                                       |

示例管线：

``` bash
gst-launch-1.0 uridecodebin uri=rtsp://ip/s ! m.sink_0 nvstreammux name=m batch-size=1 width=1920 height=1080 \
  ! nvinfer config-file-path=pgie.txt ! nvtracker ll-lib-file=libnvds_nvmultiobjecttracker.so \
  ! nvdsosd ! nveglglessink
```

## DL Streamer（Intel）

基于 GStreamer + OpenVINO，运行在 Intel CPU / 集成显卡 / 独立显卡 / NPU 上。

| 元件                                  | 功能                                                            |
| ----------------------------------- | ------------------------------------------------------------- |
| `vaapidecodebin` / `vah264dec`      | VA-API 硬件解码，输出显存帧（零拷贝）                                        |
| `gvadetect`                         | 目标检测（OpenVINO 模型，支持 YOLO 等，见 [OpenVINO 总览](0185_Tools_OV.md)） |
| `gvaclassify`                       | 对检测目标做二级分类                                                    |
| `gvatrack`                          | 目标跟踪                                                          |
| `gvametaconvert` / `gvametapublish` | 元数据转 JSON，发布到文件/MQTT/Kafka                                    |
| `gvawatermark`                      | 叠加检测结果                                                        |

``` bash
gst-launch-1.0 urisourcebin uri=rtsp://ip/s ! decodebin3 \
  ! gvadetect model=yolov8n.xml device=GPU batch-size=4 ! queue \
  ! gvatrack ! gvaclassify model=cls.xml device=GPU ! gvawatermark ! videoconvert ! autovideosink
```

`device` 参数选择 CPU / GPU / NPU，与 [OpenVINO
优化](0509_Tools_OV_Optimizations.md) 配合。

## 对比与选择

| 项    | DeepStream            | DL Streamer                   |
| ---- | --------------------- | ----------------------------- |
| 硬件   | NVIDIA GPU / Jetson   | Intel CPU / iGPU / dGPU / NPU |
| 推理后端 | TensorRT              | OpenVINO                      |
| 生态   | 成熟，功能完整（跟踪、分析、消息、云对接） | 逐步完善，元件风格统一                   |
| 许可   | 免费使用，但依赖 NVIDIA 平台    | 开源                            |
| 选择依据 | 已有 NVIDIA 硬件、需要大规模多路  | Intel 平台、成本敏感、边缘一体机           |

表中从硬件、后端、生态、许可、适用场景比较两者；硬件选型参考
[硬件选型指南](https://junxnone.github.io/xwiki/#/0450_Hardware_Practice_Selection)。

## 多路视频吞吐优化

吞吐瓶颈常出现在解码、预处理、推理、后处理与网络，需要逐段剖析：

1.  **解码**：使用硬件解码；检查解码器并发路数上限，必要时跨多块卡/多个解码引擎；降低流的分辨率与帧率（子码流用于分析，主码流用于存储）。
2.  **零拷贝**：解码后帧保持在显存，避免 `videoconvert` 把帧拉回 CPU；缩放与色彩转换用 GPU/VPP 元件。
3.  **批处理**：合批提高推理利用率，但加大延迟；batch 取路数的整数倍；设置 `batched-push-timeout`
    避免等待。
4.  **降频分析**：不必每帧推理，隔 N 帧检测、其余帧用跟踪器预测（`interval` 参数），可以成倍提升路数。
5.  **模型优化**：INT8 / FP16 量化，见 [量化总览](0312_MO_Quantization.md)；选择更小的模型；把
    NMS 等后处理融合（见 [NMS 实现](1749_MO_Postprocess_NMS.md)）。
6.  **队列与背压**：在耗时元件前加 `queue`，设置 `leaky=downstream` 在过载时丢帧而不是堆积延迟。
7.  **监控**：看各路帧率、GPU 利用率、解码引擎利用率、CPU 占用；用 `GST_DEBUG` 与 tracer 定位热点（见
    [GPU 利用率](1757_x_Pipeline_Serving.md)）。

经验：在目标硬件上以“路数 × 帧率”为指标做基线，逐项开启上述优化并记录收益；一路 1080p@25fps 的 H.264
流解码开销远小于推理，通常瓶颈在推理与后处理。

## Reference

  - [NVIDIA DeepStream SDK](https://developer.nvidia.com/deepstream-sdk)
  - [Intel DL Streamer](https://dlstreamer.github.io/)
  - [GStreamer
    Documentation](https://gstreamer.freedesktop.org/documentation/)
