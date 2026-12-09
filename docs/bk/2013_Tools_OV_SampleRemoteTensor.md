-----

| Title     | Tools OV SampleRemoteTensor                            |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T11:04:39Z`                                 |
| Updated @ | `2026-12-09T11:04:39Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/2013) |

-----

# 远程张量示例

远程张量示例演示如何让设备内存与应用共享，避免主机与设备间的拷贝。OpenVINO 的示例与文档里提供 GPU Remote Tensor
的使用代码，概念见 [GPU Remote Tensor](1890_Tools_OV_GPURemoteTensor.md)。

## 要演示的内容

``` mermaid
flowchart LR
    A[创建 GPU 上下文] --> B[在设备上分配张量]
    B --> C[把数据写入设备内存]
    C --> D[set_input_tensor 并推理]
    D --> E[读取设备输出]
```

图说明：整个过程数据留在设备内存，只有最后需要时才读回主机。

## 关键点

``` python
compiled = core.compile_model("model.xml", "GPU")
ctx = compiled.get_context()
tensor = ctx.create_tensor(ov.Type.f32, ov.Shape([1, 3, 224, 224]), {})
req = compiled.create_infer_request()
req.set_input_tensor(tensor)
```

其中：

  - `get_context()` 取设备上下文，`create_tensor` 在设备上分配。
  - 与外部库（OpenCL、DirectX、VA-API 等）共享内存时，需要把对方的句柄包装成远程张量，参数形式依后端而不同。
  - 同步由应用负责：写入完成后才能推理。

## 适用

| 场景    | 说明                                                 |
| ----- | -------------------------------------------------- |
| 视频流水线 | 解码输出已在显存，直接送入模型，见 [NV12 输入](1888_Tools_OV_NV12.md) |
| 多模型串联 | 前一个模型的输出直接作后一个的输入                                  |
| 图形应用  | 与渲染共享纹理                                            |

表说明：只有当拷贝成为瓶颈时才有必要使用。

## 注意

NPU 也有类似机制，见 [NPU Remote
Tensor](1891_Tools_OV_NPURemoteTensor.md)。示例的具体文件名与接口以所用版本的官方文档为准。

## Reference

  - [Remote Tensor API of GPU
    Plugin](https://docs.openvino.ai/2025/openvino-workflow/running-inference/inference-devices-and-modes/gpu-device/remote-tensor-api-gpu-plugin.html)
