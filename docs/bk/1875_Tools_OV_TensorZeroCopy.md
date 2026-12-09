-----

| Title     | Tools OV TensorZeroCopy                                |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T10:46:14Z`                                 |
| Updated @ | `2026-12-09T10:46:14Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1875) |

-----

# Tensor 与零拷贝

`ov::Tensor` 是 OpenVINO 的数据容器，既可以自己分配内存，也可以包装用户已有的缓冲区。包装用户内存可以避免一次拷贝。

## 创建方式

``` python
import numpy as np, openvino as ov

arr = np.zeros((1, 3, 224, 224), dtype=np.float32)

t1 = ov.Tensor(arr, shared_memory=True)    # 共享，不拷贝
t2 = ov.Tensor(arr, shared_memory=False)   # 拷贝
req.set_input_tensor(t1)
```

其中：

  - `shared_memory=True`：张量直接使用 NumPy 数组的内存，数组必须保持存活且内存连续。
  - 在推理期间修改共享的数组会影响结果，也有数据竞争风险。

## 零拷贝条件

  - 数据类型、形状与模型输入一致，且内存连续、对齐。
  - 设备为 CPU 时共享最直接；GPU、NPU 需要把数据搬到设备内存，除非使用设备内存的张量，见 [GPU Remote
    Tensor](1890_Tools_OV_GPURemoteTensor.md)。
  - 已经是 `uint8` 的图像不要先转 `float32` 再传入，可让预处理 API 在设备上转换，见 [预处理 API
    详解](1886_Tools_OV_PrePostAPI.md)。

## 输出张量

`get_output_tensor` 返回的是请求内部的缓冲区，下次推理会被覆盖；要保留结果就复制，或为每个请求设置各自的输出张量。

## Reference

  - [Tensor](https://docs.openvino.ai/2025/openvino-workflow/running-inference/integrate-openvino-with-your-application/inference-request.html)
