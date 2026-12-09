-----

| Title     | Tools OV NPUOffline                                    |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T10:54:52Z`                                 |
| Updated @ | `2026-12-09T10:54:52Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1942) |

-----

# NPU 离线编译

NPU 的编译耗时长，在部署前预先编译并导出 blob，可以让现场设备直接加载，省去首次编译。

## 流程

``` mermaid
flowchart LR
    A[开发机 编译模型] --> B[导出 blob]
    B --> C[分发到目标机]
    C --> D[直接 import 执行]
```

图说明：编译在开发阶段完成，目标机只加载，启动快、不依赖编译环境。

## 用法

``` python
compiled = core.compile_model("model.xml", "NPU")
with open("model.blob", "wb") as f:
    f.write(compiled.export_model())             # 导出

with open("model.blob", "rb") as f:
    compiled2 = core.import_model(f.read(), "NPU")  # 导入
```

其中：`export_model` 把编译结果序列化，`import_model` 在设备上直接加载。具体 API 形式随版本略有差异，见
[OpenVINO Blob](0183_Tools_OV_CompileTool.md)。

## 限制

| 项    | 说明                         |
| ---- | -------------------------- |
| 驱动版本 | blob 与 NPU 驱动版本相关，目标机驱动需兼容 |
| 设备型号 | 编译目标需与运行设备一致               |
| 形状   | 通常是编译时固定的静态形状              |

表说明：分发 blob 要同时分发对应的驱动要求。

## 与缓存的关系

[模型缓存](0943_Tools_OV_ModelCache.md)
是自动的“首次编译，之后复用”；离线编译是把这一步前移，由开发者控制。安全相关（blob
篡改、加密）见 [Security](0176_Tools_OV_Security.md)。

## Reference

  - [Export and Import Compiled
    Models](https://docs.openvino.ai/2025/openvino-workflow/running-inference/integrate-openvino-with-your-application/model-representation.html)
