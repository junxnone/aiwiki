-----

| Title     | Tools Jetson TensorRT                                  |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-07T14:47:03Z`                                 |
| Updated @ | `2026-12-07T15:02:03Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1751) |

-----

# Jetson 平台与 TensorRT

NVIDIA Jetson 是面向边缘 AI 的嵌入式平台（SoC 集成 ARM CPU、GPU、深度学习加速器 DLA），TensorRT 是
NVIDIA 的高性能推理优化库。二者组合是机器人、无人机、智能相机的常见方案。通用硬件基础见 [GPU 与 CPU
的区别](https://junxnone.github.io/xwiki/#/0389_Hardware_GPU_VsCPU)。

## Jetson 产品线（概览）

| 系列                               | 定位   | 特点                                              |
| -------------------------------- | ---- | ----------------------------------------------- |
| Jetson Nano                      | 入门   | 小算力，低功耗，已较旧                                     |
| Jetson Xavier NX / AGX Xavier    | 中高端  | 有 DLA，适合多路视觉                                    |
| Jetson Orin Nano / NX / AGX Orin | 当前主力 | Ampere GPU，AGX Orin 算力高达数百 TOPS（INT8 稀疏），支持功耗模式 |
| Jetson Thor                      | 新一代  | 面向机器人与生成式 AI                                    |

表中仅给出定位；具体算力、内存、功耗以官方数据为准，选型参考
[硬件选型指南](https://junxnone.github.io/xwiki/#/0450_Hardware_Practice_Selection)。

软件栈：JetPack（含 L4T Linux、CUDA、cuDNN、TensorRT、VPI、DeepStream 等）。内存是 CPU 与
GPU 共享的统一内存，因此无需 PCIe 拷贝，但需要注意内存带宽和容量限制。

## TensorRT 做了什么

``` mermaid
flowchart LR
    M["模型: ONNX / PyTorch"] --> P[解析 / 构建网络]
    P --> O["图优化: 层融合、常量折叠、内核自动选择"]
    O --> Q["精度: FP16 / INT8 校准"]
    Q --> E["序列化引擎 .engine (硬件专用)"]
    E --> R["运行时: 反序列化并执行"]
```

图中：TensorRT 把网络解析后做图优化与精度转换，针对目标 GPU 自动选择最快的 CUDA
内核，输出针对该硬件的引擎文件，运行时加载并执行。

主要优化：

  - **层融合**：Conv + BN + ReLU 合成一个内核，减少显存读写；
  - **精度**：FP16 几乎无损且速度约 2×；INT8 需要校准（见
    [量化总览](0312_MO_Quantization.md)），另有 Q/DQ 节点（量化感知训练的模型）；
  - **内核自动调优**：针对 GPU 结构选择最优实现；
  - **动态形状与优化 profile**：支持动态 batch、分辨率；
  - **DLA 卸载**：Xavier/Orin 的 DLA 可运行卷积类层，节能，不支持的层回退 GPU。

## 常用流程

1.  导出 ONNX：`torch.onnx.export(model, x, "m.onnx", opset_version=17,
    dynamic_axes=...)`；
2.  构建引擎：

<!-- end list -->

``` bash
trtexec --onnx=model.onnx --saveEngine=model.engine --fp16 \
        --minShapes=images:1x3x640x640 --optShapes=images:4x3x640x640 --maxShapes=images:8x3x640x640
```

3.  评测：`trtexec --loadEngine=model.engine`，输出延迟与吞吐（与 OpenVINO 的
    [benchmark\_app](0937_Tools_OV_BenchmarkApp.md) 类似）；
4.  集成：Python（`tensorrt` + `pycuda`/`cuda-python`）、C++、或 DeepStream（见
    [DeepStream](1735_Media_Tools_DeepStream.md)）、Ultralytics 的
    `model.export(format="engine")`。

INT8 校准要点：用有代表性的数据集（几百张）；Entropy / MinMax 校准器；检查精度，对敏感层保持 FP16（混合精度）。

## Jetson 上的实用要点

| 方面     | 要点                                                                                               |
| ------ | ------------------------------------------------------------------------------------------------ |
| 功耗模式   | `nvpmodel` 切换功耗预设；`jetson_clocks` 锁定最高频率用于基准测试；功耗预算见 [边缘功耗约束](1752_Hardware_Edge_PowerBudget.md) |
| 监控     | `tegrastats`、`jtop` 查看 CPU/GPU/EMC 利用率、温度、功耗                                                     |
| 引擎不可移植 | 引擎绑定 GPU 架构与 TensorRT 版本，在目标设备上构建，换设备/版本需重建                                                      |
| 内存     | 统一内存，模型 + 激活 + 图像缓冲都占同一池，避免多个进程各自加载大模型                                                           |
| 视频     | 硬件编解码（NVDEC/NVENC，GStreamer `nvv4l2decoder`），零拷贝进入 GPU，见 [硬件编解码](0772_Media_Video_HWCodec.md)    |
| 预处理    | 用 VPI / CUDA 做缩放、色彩转换，避免 CPU 成为瓶颈                                                                |
| 散热     | 无风扇/小外壳下热降频，持续负载需要散热设计                                                                           |

表中为在 Jetson 上最常遇到的问题。

## 与 OpenVINO 对比

| 项      | TensorRT（Jetson / NVIDIA GPU） | OpenVINO（Intel）                                           |
| ------ | ----------------------------- | --------------------------------------------------------- |
| 目标硬件   | NVIDIA GPU、DLA                | Intel CPU、iGPU、dGPU、NPU，见 [OpenVINO 总览](0185_Tools_OV.md) |
| 优化产物   | 硬件专用引擎文件                      | IR / 可移植，运行时编译                                            |
| 量化     | INT8 校准、QAT，FP8（新架构）          | NNCF，见 [NNCF](0451_Tools_OV_NNCF.md)                      |
| 视频分析框架 | DeepStream                    | DL Streamer                                               |

## Reference

  - [NVIDIA Jetson](https://developer.nvidia.com/embedded-computing)
  - [TensorRT
    Documentation](https://docs.nvidia.com/deeplearning/tensorrt/)
  - [trtexec](https://github.com/NVIDIA/TensorRT/tree/main/samples/trtexec)
  - [jetson-inference](https://github.com/dusty-nv/jetson-inference)
