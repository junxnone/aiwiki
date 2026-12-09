-----

| Title     | Tools OV ExecuTorchBackend                             |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T11:04:22Z`                                 |
| Updated @ | `2026-12-09T11:04:22Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/2004) |

-----

# ExecuTorch 后端

ExecuTorch 是 PyTorch 面向端侧的推理运行时。它支持多种后端，OpenVINO 后端让 ExecuTorch 模型在
Intel CPU、GPU 与 NPU 上执行。

## 流程

``` mermaid
flowchart LR
    A[PyTorch 模型] -->|torch.export| B[ExportedProgram]
    B -->|OpenVINO 分区与降级| C[.pte 文件]
    C --> D[ExecuTorch 运行时 + OpenVINO 后端]
```

图说明：模型先用 `torch.export` 导出，再由后端把可支持的子图降级到 OpenVINO，生成 `.pte`，在运行时加载。

## 要点

| 项  | 说明                                                               |
| -- | ---------------------------------------------------------------- |
| 导出 | 基于 `torch.export`，见 [torch.export](0600_Tools_Pytorch_Export.md) |
| 降级 | OpenVINO 后端接管支持的算子子图，其余走 ExecuTorch 的参考实现                        |
| 产物 | `.pte` 文件，见 [ExecuTorch](0601_Tools_Pytorch_ExecuTorch.md)       |
| 设备 | CPU、GPU、NPU，由配置选择                                                |

表说明：后端只负责加速子图，整体流程仍是 ExecuTorch 的。

## 适用

  - 已经使用 ExecuTorch 做端侧部署，希望在 Intel 设备上获得加速。
  - 想保持 PyTorch 原生工作流，不引入单独的 IR 转换步骤。

## 对比

直接用 OpenVINO（`ov.convert_model`）更完整，可使用 NNCF 压缩和预处理 API，见 [PyTorch
转换详解](1856_Tools_OV_ConvertPyTorch.md)。ExecuTorch 路径更偏向在 PyTorch
生态内统一端侧部署。

## 注意

后端处于持续演进中，示例脚本与参数请以 ExecuTorch 仓库的 OpenVINO 后端文档为准。

## Reference

  - [ExecuTorch OpenVINO
    Backend](https://github.com/pytorch/executorch/tree/main/backends/openvino)
