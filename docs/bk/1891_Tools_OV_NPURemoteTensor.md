-----

| Title     | Tools OV NPURemoteTensor                               |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T10:46:46Z`                                 |
| Updated @ | `2026-12-09T10:46:46Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1891) |

-----

# NPU Remote Tensor

NPU 的 Remote Tensor 允许应用直接使用 NPU 可访问的内存，减少输入输出的拷贝，思路与 [GPU Remote
Tensor](1890_Tools_OV_GPURemoteTensor.md) 相同。

## 两类使用

| 方式             | 说明                                                             |
| -------------- | -------------------------------------------------------------- |
| 在 NPU 上下文里分配张量 | 通过 `get_context().create_host_tensor(...)` 获得 NPU 可直接访问的主机内存张量 |
| 导入外部内存         | 把已有的 DMA 缓冲区、文件映射等导入为张量                                        |

表中是两类典型用法，接口名称随版本演进，请以官方 NPU 文档为准。

## 示例

``` python
ctx = compiled.get_context()
tensor = ctx.create_host_tensor(ov.Type.f32, ov.Shape([1, 3, 224, 224]))
req.set_input_tensor(tensor)
```

其中：`create_host_tensor` 分配的内存对 CPU 与 NPU 都可见，应用把数据写入后无需再拷贝。

## 适用场景

  - 摄像头或解码器输出的缓冲区可导入时，避免额外拷贝。
  - 小模型、高帧率场景，拷贝开销占比高，收益明显。
  - 大模型主要受带宽与计算限制，收益较小。

## 相关

  - 设备特点见 [NPU 设备详解](1881_Tools_OV_NPUDevice.md)。
  - 通用张量见 [Tensor 与零拷贝](1875_Tools_OV_TensorZeroCopy.md)。

## Reference

  - [NPU
    Device](https://docs.openvino.ai/2025/openvino-workflow/running-inference/inference-devices-and-modes/npu-device.html)
