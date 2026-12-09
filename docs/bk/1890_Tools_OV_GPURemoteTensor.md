-----

| Title     | Tools OV GPURemoteTensor                               |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T10:46:44Z`                                 |
| Updated @ | `2026-12-09T10:46:44Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1890) |

-----

# GPU Remote Tensor

Remote Tensor 让 OpenVINO 的张量直接指向 GPU 设备内存（OpenCL buffer、image、DirectX、VA
表面），应用与推理共享同一块显存，避免主机内存与显存之间的拷贝。

## 为什么用

视频流水线中，解码器输出在显存里。若把数据拷回主机再喂给模型，再拷回显存，会浪费带宽和延迟。使用远程张量直接复用显存。

``` mermaid
flowchart LR
    A[硬件解码 显存表面] -->|共享| B[Remote Tensor]
    B --> C[GPU 推理]
    C --> D[显存输出]
```

图说明：数据全程留在显存，没有主机往返。

## 使用方式

``` python
gpu_context = compiled.get_context()
tensor = gpu_context.create_tensor(ov.Type.f32, shape, {})   # 在 GPU 上分配
req.set_input_tensor(tensor)
```

其中：

  - `get_context()` 取得 GPU 上下文，通过它可创建设备内存张量。
  - 要共享外部资源（如 OpenCL 缓冲区、VA 表面），创建上下文时需传入对应的平台与资源句柄，写法随后端不同，详见官方 GPU 文档。

## 注意

  - 同步与生命周期由应用负责，推理前确保数据已写完。
  - 与 [NV12 输入](1888_Tools_OV_NV12.md) 配合可在 GPU 上完成色彩转换与推理。
  - 张量基础见 [Tensor 与零拷贝](1875_Tools_OV_TensorZeroCopy.md)。

## Reference

  - [GPU Remote Tensor
    API](https://docs.openvino.ai/2025/openvino-workflow/running-inference/inference-devices-and-modes/gpu-device/remote-tensor-api-gpu-plugin.html)
