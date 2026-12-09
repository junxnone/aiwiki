-----

| Title     | Tools OV InstallErrors                                 |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T09:41:55Z`                                 |
| Updated @ | `2026-12-09T09:41:55Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1850) |

-----

# 常见安装报错

安装和首次运行时的问题多集中在环境冲突、动态库、设备驱动三类。本文按现象列出排查思路。装法见
[安装与环境配置](0933_Tools_OV_Install.md)。

## 速查表

| 现象                                                | 原因                               | 处理                                                   |
| ------------------------------------------------- | -------------------------------- | ---------------------------------------------------- |
| `ModuleNotFoundError: No module named 'openvino'` | 包没装进当前解释器                        | 用 `python -m pip install openvino`，确认 `which python` |
| `ImportError: DLL load failed`（Windows）           | 缺少 VC++ 运行库，或 PATH 中有旧版 OpenVINO | 安装 VC++ Redistributable，清理旧 PATH                     |
| `libopenvino.so: cannot open shared object file`  | 动态库路径没设置                         | `source setupvars.sh` 或设置 `LD_LIBRARY_PATH`          |
| `available_devices` 只有 `CPU`                      | GPU/NPU 驱动或权限缺失                  | 见 GPU 与 NPU 驱动配置两篇                                   |
| `Cannot load library ... plugin`                  | 版本混用，如 pip 与归档包同时存在              | 只保留一套安装                                              |
| numpy 版本冲突                                        | openvino 与 numpy 主版本不兼容          | 升级 openvino，或在 venv 里固定 numpy                        |
| 转换时 protobuf 报错                                   | protobuf 版本与框架不一致                | 固定到框架要求的版本                                           |

表中的前三行占大多数，先确认解释器和库路径再往下查。

## 排查流程

``` mermaid
flowchart TD
    A[报错] --> B{import 成功?}
    B -->|否| C[检查 pip 与解释器 动态库路径]
    B -->|是| D{看到期望的设备?}
    D -->|否| E[检查驱动 权限 容器透传]
    D -->|是| F{编译或推理失败?}
    F -->|是| G[看版本匹配 模型算子支持]
```

按图自上而下：先解决 import，再解决设备，最后才是模型与算子问题。

## 有用的诊断命令

``` bash
python -c "import openvino as ov; print(ov.__version__, ov.Core().available_devices)"
pip list | grep -i -E "openvino|numpy|protobuf"
python -m pip check
```

  - 第一条同时确认版本与设备。
  - 第二条看有没有多个 OpenVINO 相关包并存（`openvino`、`openvino-dev` 等）。
  - `pip check` 检出依赖冲突。

## 预防

  - 每个项目用独立虚拟环境。
  - 不混用 pip 与 conda 安装同一个包，见 conda 与 brew 安装。
  - 旧教程里的 `openvino-dev`、`mo` 已不再是推荐路径，用 [ovc 与
    convert\_model](0940_Tools_OV_OVC.md)。
  - 运行报错而不是安装报错，转到 [Debug](0527_Tools_OV_Debug.md)。

## Reference

  - [OpenVINO
    安装指南](https://docs.openvino.ai/2025/get-started/install-openvino.html)
  - [OpenVINO GitHub
    Issues](https://github.com/openvinotoolkit/openvino/issues)
