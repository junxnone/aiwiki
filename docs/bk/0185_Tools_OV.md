-----

| Title     | Tools OV                                              |
| --------- | ----------------------------------------------------- |
| Created @ | `2018-08-26T08:02:48Z`                                |
| Updated @ | `2026-11-29T12:09:52Z`                                |
| Labels    | `index`                                               |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/185) |

-----

# OpenVINO

OpenVINO 是 Intel 的深度学习推理工具套件：把训练好的模型转换并优化后，部署到 Intel 的 CPU、集成显卡、NPU
等设备上高效运行。

  - [Model Optimizer](0181_Tools_OV_MO.md)
  - [Inference Engine](0180_Tools_OV_IE.md)
  - [DevCloud](0179_Tools_OV_DevCloud.md)
  - [Workbench](0178_Tools_OV_Workbench.md)
  - [Post-Training Optimization Toolkit](0177_Tools_OV_POT.md)
  - [Security](0176_Tools_OV_Security.md)
  - [OpenVINO INT8 Model](0182_Tools_OV_INT8Model.md)
  - [OpenVINO Compile Tool](0183_Tools_OV_CompileTool.md)
  - [OpenVINO Tips](0184_Tools_OV_Tips.md)
  - [OpenVINO Debug](0527_Tools_OV_Debug.md)

## 基本流程

``` mermaid
flowchart LR
    A[训练框架模型 TF PyTorch ONNX] --> B[Model Optimizer 转成 IR]
    B --> C[可选 量化 INT8]
    C --> D[Inference Engine 在设备上推理]
```

图中：

  - 先把不同框架的模型转成统一的中间表示（IR，由 .xml 与 .bin 组成），再可选做 INT8 量化，最后由推理引擎在目标设备上执行
  - 关键结论：「转换 → 优化 → 部署」，同一个 IR 可以在不同 Intel 设备间复用

## 文章说明

| 文章                   | 内容                                            |
| -------------------- | --------------------------------------------- |
| Model Optimizer      | 模型转换与图优化（融合、折叠等）                              |
| Inference Engine     | 推理 API，加载 IR 并在设备上执行                          |
| POT / NNCF           | 训练后量化；POT 已被 [NNCF](0451_Tools_OV_NNCF.md) 替代 |
| INT8 Model           | INT8 模型的使用                                    |
| Compile Tool         | 把模型离线编译成设备可直接加载的 blob                         |
| Workbench / DevCloud | 图形化工具与在线测试环境（均可能已弃用）                          |
| Tips / Debug         | 动态形状、日志与调试                                    |

表中：对比结论：入门按「Model Optimizer → Inference Engine」顺序阅读，部署优化再看量化与调试。

## Device Support

  - CPU
  - iGPU
  - VPU/NPU
  - ~~FPGA~~

| 设备        | 说明             |
| --------- | -------------- |
| CPU       | 通用，支持最广        |
| iGPU      | 集成显卡，适合并行度高的网络 |
| VPU / NPU | 专用的低功耗 AI 加速器  |
| ~~FPGA~~  | 已不再支持          |

表中：对比结论：同一模型在不同设备上性能不同，可用 `benchmark_app` 实测对比。

## Reference

  - [openvinotoolkit
    Docs](https://docs.openvinotoolkit.org/latest/index.html)
  - [Intel
    OpenVINO配置和使用](https://blog.csdn.net/smallhujiu/article/details/83650755)
  - [OpenVINO - opencv/dldt ](https://github.com/opencv/dldt)
  - [OpenVINO Downloads](https://download.01.org/openvinotoolkit/)
