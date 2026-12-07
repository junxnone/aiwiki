-----

| Title     | OpenCV DNN                                             |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-07T14:48:43Z`                                 |
| Updated @ | `2026-12-07T15:02:32Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1755) |

-----

# OpenCV DNN 模块

OpenCV 的 `cv2.dnn` 模块可以直接加载并运行 ONNX、Caffe、TensorFlow、Darknet 等模型，无需安装
PyTorch / TensorFlow，适合轻量部署、已有 OpenCV 工程集成。OpenCV 总览见
[OpenCV](0105_OpenCV.md)，图像与 Mat 见 [Mat](0473_OpenCV_IO_Mat.md)。

## 加载 ONNX 与推理

``` python
import cv2, numpy as np
net = cv2.dnn.readNetFromONNX("yolov8n.onnx")
img = cv2.imread("a.jpg")
blob = cv2.dnn.blobFromImage(img, scalefactor=1/255.0, size=(640, 640),
                             mean=(0, 0, 0), swapRB=True, crop=False)   # BGR -> RGB, NCHW float32
net.setInput(blob)
outs = net.forward()               # 或 net.forward(net.getUnconnectedOutLayersNames())
```

`blobFromImage` 的作用：缩放、减均值、乘缩放因子、通道交换、HWC → NCHW，需与训练预处理一致（`swapRB` 与
[BGR/RGB](1665_OpenCV_Python_NumPy.md) 的关系）。

C++
对应：`cv::dnn::readNetFromONNX`、`cv::dnn::blobFromImage`。后处理（解码、置信度过滤、`cv2.dnn.NMSBoxes`）需自行实现，见
[NMS](1692_ML_Tasks_Image_Detection_NMS.md)。

### 导出 ONNX 的注意事项

  - 使用较保守的 opset（11–17），固定输入形状（`dynamic_axes` 通常不需要）；
  - 先用 `onnx.checker` 与 `onnxsim`（简化）；
  - 不是所有算子都支持：加载报 “Unsupported layer / node” 时，需要改写模型结构或升级 OpenCV（4.8+
    新的 ONNX 解析器 “new engine” 支持更多算子）；
  - 动态 reshape、`Resize` 的某些模式、部分 Transformer 算子可能不支持。

## 后端与目标设备

`setPreferableBackend` 与 `setPreferableTarget` 决定计算在哪里执行：

| Backend                                | Target                              | 说明                                                                          |
| -------------------------------------- | ----------------------------------- | --------------------------------------------------------------------------- |
| `DNN_BACKEND_OPENCV`                   | `DNN_TARGET_CPU`                    | 默认，纯 OpenCV 实现，兼容最好，速度一般                                                    |
| `DNN_BACKEND_OPENCV`                   | `DNN_TARGET_OPENCL` / `OPENCL_FP16` | 通过 OpenCL 在 GPU（含 Intel 核显）运行，见 [OpenCV with OpenCL](0432_OpenCV_OpenCL.md) |
| `DNN_BACKEND_INFERENCE_ENGINE`         | `CPU` / `OPENCL`（GPU）/ `MYRIAD`     | 使用 OpenVINO，Intel 平台通常最快，需 OpenVINO 构建的 OpenCV                              |
| `DNN_BACKEND_CUDA`                     | `DNN_TARGET_CUDA` / `CUDA_FP16`     | NVIDIA GPU，需 CUDA + cuDNN 编译的 OpenCV                                        |
| `DNN_BACKEND_TIMVX` / `CANN` / `VKCOM` | NPU / 昇腾 / Vulkan                   | 特定硬件                                                                        |

表中前三类最常见。设置示例：

``` python
net.setPreferableBackend(cv2.dnn.DNN_BACKEND_CUDA)
net.setPreferableTarget(cv2.dnn.DNN_TARGET_CUDA_FP16)
```

注意：pip 安装的 `opencv-python` 通常不含 CUDA 和 OpenVINO
后端，需要自行编译或使用对应发行版；设置了不可用后端时
OpenCV 会静默回退到 CPU，请用 `cv2.getBuildInformation()` 检查，并通过耗时确认是否真的生效。

## 速度与精度对比方法

实验设计要点：

1.  同一份模型、同一输入尺寸、同一批测试图；
2.  预热若干次（首次推理含内核编译/内存分配），再取 100+ 次的平均与 P95；
3.  分别测量预处理、推理（`net.forward`）、后处理的耗时；
4.  指标上计算与参考（PyTorch FP32）输出的最大/平均绝对误差，以及任务指标（mAP）；

<!-- end list -->

``` python
import time
def bench(net, blob, n=100, warm=10):
    net.setInput(blob)
    for _ in range(warm): net.forward()
    t = time.perf_counter()
    for _ in range(n): net.setInput(blob); net.forward()
    return (time.perf_counter() - t) / n * 1000        # ms
```

典型结论（具体数值随硬件而异，需自测）：

| 后端                  | 相对速度             | 精度           | 备注                                 |
| ------------------- | ---------------- | ------------ | ---------------------------------- |
| OpenCV CPU          | 基线               | FP32，与参考一致   | 通用，兼容                              |
| OpenVINO（Intel CPU） | 通常数倍于 OpenCV CPU | 一致           | 使用 [OpenVINO](0185_Tools_OV.md) 优化 |
| OpenCL FP16（核显）     | 视硬件，可快于 CPU      | FP16 有微小误差   | 部分算子回退 CPU                         |
| CUDA / CUDA FP16    | 在 NVIDIA GPU 上最快 | FP16 误差通常可忽略 | 需要编译支持                             |

表中展示的是相对趋势；FP16 目标会带来轻微数值差异，应以任务指标而不是逐元素误差判断。

## 局限与替代

  - 算子覆盖不如 ONNX Runtime / OpenVINO 原生运行时；新结构（Transformer、动态形状）支持滞后；
  - 不支持训练，没有量化工具；INT8 推理支持有限；
  - 性能优化空间小于专用运行时：Intel 平台建议直接使用 OpenVINO Runtime（见 [Inference
    Engine](0180_Tools_OV_IE.md)、[OpenVINO
    优化](0509_Tools_OV_Optimizations.md)），NVIDIA 平台使用 TensorRT（见
    [Jetson 与 TensorRT](1751_Tools_Jetson_TensorRT.md)）。

适用场景：快速原型、C++ 工程已依赖 OpenCV 并希望少引入依赖、传统视觉 + 少量 DNN
混合流水线、教学。生产的高吞吐场景推荐专用运行时与异步推理（见
[同步与异步推理](1750_Tools_OV_AsyncInfer.md)）。

## Reference

  - [OpenCV DNN
    Module](https://docs.opencv.org/4.x/d2/d58/tutorial_table_of_content_dnn.html)
  - [OpenCV - Deep Neural Networks (dnn module)
    API](https://docs.opencv.org/4.x/d6/d0f/group__dnn.html)
  - [OpenCV Wiki - DNN
    Efficiency](https://github.com/opencv/opencv/wiki/DNN-Efficiency-on-Different-Backends)
