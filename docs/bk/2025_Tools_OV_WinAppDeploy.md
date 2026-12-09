-----

| Title     | Tools OV WinAppDeploy                                  |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T11:06:43Z`                                 |
| Updated @ | `2026-12-09T11:06:43Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/2025) |

-----

# Windows 应用部署

在 Windows 上把基于 OpenVINO 的应用交付给最终用户，要解决运行库、驱动、安装包三件事。

## 依赖清单

| 项            | 说明                                                    |
| ------------ | ----------------------------------------------------- |
| OpenVINO 运行时 | 随应用放在同一目录，或作为独立依赖安装                                   |
| VC++ 运行库     | 随应用打包 Redistributable，或使用静态运行时构建                      |
| GPU、NPU 驱动   | 由用户或安装程序保证，至少检测并提示                                    |
| 模型文件         | 与应用一起分发，可加密，见 [模型加密实战](1947_Tools_OV_ModelEncrypt.md) |

表说明：驱动是用户机器上最不可控的部分，要做检测与降级。

## 设备降级

``` python
core = ov.Core()
for dev in ("NPU", "GPU", "CPU"):
    if dev in core.available_devices:
        compiled = core.compile_model(model, dev)
        break
```

其中：按优先级选择设备，缺失驱动时自动落到 CPU；也可直接用 `AUTO`，见 [AUTO / HETERO /
MULTI](0578_Tools_OV_OPs_PluginScheduling.md)。

## 打包

``` mermaid
flowchart LR
    A[应用代码] --> B[PyInstaller 或 CMake install]
    B --> C[目录包含 exe dll 模型]
    C --> D[安装程序 MSI 或 Inno Setup]
```

图说明：先生成自包含目录，再由安装程序封装。

  - Python 应用用 PyInstaller 打包时，要确保 OpenVINO 的 DLL 与插件文件被收集进去（可能需要自定义
    spec 的 hook）。
  - C++ 应用见 [本地分发与最小体积](1895_Tools_OV_MinFootprint.md) 与 [C 与 C++
    工程搭建](1849_Tools_OV_CppProject.md)。

## 测试

在干净的 Windows 虚拟机或没有安装开发环境的机器上验证：依赖是否齐全、首次启动编译耗时、缓存目录是否可写，见
[首次推理延迟](1920_Tools_OV_FirstInferLatency.md)。

## 路径选择

只要在 Windows 上统一调用 ONNX，也可选 Windows ML，见 [Windows ML
后端](2003_Tools_OV_WindowsML.md)。

## Reference

  - [OpenVINO Deployment on
    Windows](https://docs.openvino.ai/2025/openvino-workflow/deployment-locally.html)
