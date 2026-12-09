-----

| Title     | Tools OV ORTEP                                         |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T11:04:18Z`                                 |
| Updated @ | `2026-12-09T11:04:18Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/2002) |

-----

# ONNX Runtime 执行提供者

ONNX Runtime（ORT）通过执行提供者（Execution Provider，EP）接入不同硬件。OpenVINO EP 让 ORT
把可执行的子图交给 OpenVINO，在 Intel 设备上加速，其余仍在 ORT 的 CPU 实现里运行。

## 安装与使用

``` bash
pip install onnxruntime-openvino
```

``` python
import onnxruntime as ort

sess = ort.InferenceSession(
    "model.onnx",
    providers=[("OpenVINOExecutionProvider", {"device_type": "GPU"}), "CPUExecutionProvider"],
)
out = sess.run(None, {"input": x})
```

其中：

  - `providers` 列表按优先级排列，OpenVINO EP 未覆盖的节点回退到 `CPUExecutionProvider`。
  - `device_type` 取 `CPU`、`GPU`、`NPU` 等；选项名称以 ORT 的 OpenVINO EP 文档为准。
  - 需要使用与 `onnxruntime-openvino` 对应的包，不要与普通 `onnxruntime` 同时安装。

## 与原生 OpenVINO 的取舍

| 项  | OpenVINO EP      | 原生 OpenVINO    |
| -- | ---------------- | -------------- |
| 接口 | 保持 ORT API，改动小   | OpenVINO API   |
| 功能 | 受 EP 暴露的选项限制     | 完整，如压缩、预处理 API |
| 性能 | 子图切分带来边界开销       | 通常更直接          |
| 适合 | 已有 ORT 流水线、多后端统一 | Intel 平台追求极致   |

表说明：保持代码不变用 EP，追求控制与性能用原生，见 [与其他推理框架对比](1840_Tools_OV_Compare.md)。

## 提示

  - ONNX 模型本身可被原生 OpenVINO 直接读取，见 [ONNX
    转换](1857_Tools_OV_ConvertONNX.md)。
  - 对比两者性能要在同样的精度与批大小下进行，见 [基准与对比方法](0938_Tools_OV_Benchmark.md)。

## Reference

  - [ONNX Runtime OpenVINO
    EP](https://onnxruntime.ai/docs/execution-providers/OpenVINO-ExecutionProvider.html)
