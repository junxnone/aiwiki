-----

| Title     | Tools OV TorchCompile                                  |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T11:04:17Z`                                 |
| Updated @ | `2026-12-09T11:04:17Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/2001) |

-----

# torch.compile 后端

OpenVINO 提供 `torch.compile` 的后端：不必导出模型，在 PyTorch 代码里加一行，就能让模型在 OpenVINO
上运行。适合快速试验和已有的 PyTorch 工程。

## 用法

``` python
import torch
import openvino.torch          # 注册 openvino 后端
import torchvision

model = torchvision.models.resnet50(weights="DEFAULT").eval()
compiled = torch.compile(model, backend="openvino",
                         options={"device": "GPU", "model_caching": True, "cache_dir": "./cache"})

with torch.no_grad():
    out = compiled(torch.randn(1, 3, 224, 224))
```

其中：

  - `import openvino.torch` 完成后端注册。
  - `options` 里 `device` 选择设备，`model_caching` 与 `cache_dir` 启用编译缓存，见
    [模型缓存](0943_Tools_OV_ModelCache.md)。
  - 选项名随版本而异，以官方 torch.compile 文档为准。

## 工作方式

``` mermaid
flowchart LR
    A[PyTorch 模型] --> B[TorchDynamo 捕获图]
    B --> C[OpenVINO 后端 转换为 ov.Model]
    C --> D[compile_model 在设备执行]
```

图说明：Dynamo 把可捕获的子图交给 OpenVINO，不能捕获的部分仍由 PyTorch 执行。

## 与导出方式对比

| 项    | torch.compile 后端 | 导出为 IR                                                        |
| ---- | ---------------- | ------------------------------------------------------------- |
| 接入成本 | 一行代码             | 需要导出与保存                                                       |
| 部署   | 仍依赖 PyTorch      | 可脱离 PyTorch，见 [PyTorch 转换详解](1856_Tools_OV_ConvertPyTorch.md) |
| 优化空间 | 受限               | 可做量化、压缩                                                       |

表说明：试验用后端，生产部署用 IR。

## 注意

  - 首次调用有编译开销，动态形状会触发重新编译。
  - PyTorch 一侧的编译概览见
    [torch.compile](0518_Tools_Pytorch_Speed_compile.md)。

## Reference

  - [PyTorch torch.compile
    Backend](https://docs.openvino.ai/2025/openvino-workflow/torch-compile.html)
