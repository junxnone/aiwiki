-----

| Title     | Tools OV MinFootprint                                  |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T10:46:54Z`                                 |
| Updated @ | `2026-12-09T10:46:54Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1895) |

-----

# 本地分发与最小体积

把 OpenVINO 随应用一起分发时，要控制安装包体积，并确保目标机器能找到运行时库。

## 需要带哪些文件

| 组件                 | 是否必须         |
| ------------------ | ------------ |
| `openvino` 核心库     | 必须           |
| 设备插件（CPU、GPU、NPU）  | 按需，只带目标设备的   |
| 模型前端（IR、ONNX、TF……） | 按需，只带用到的格式   |
| `plugins.xml`      | 描述插件列表，与插件配套 |
| tbb 等依赖库           | 必须，按平台而定     |

表中列出的是分发时需决定取舍的部分，具体文件名随平台与版本变化。

## 缩小体积

1.  只读取 IR：不带 ONNX、TF 前端；先用 `ovc` 转成 IR，见 [ovc 与
    convert\_model](0940_Tools_OV_OVC.md)。
2.  只带需要的设备插件。
3.  自行编译并裁剪，见 [条件编译裁剪](1896_Tools_OV_SelectiveBuild.md)。
4.  用 Python 时，比较 pip 安装与 PyInstaller 打包的体积。

## 运行时定位

  - Windows：把 DLL 放在可执行文件旁或加入 `PATH`。
  - Linux：设置 `RPATH` 或 `LD_LIBRARY_PATH`，或把库放在可执行文件旁并用 `$ORIGIN`。
  - 打包后用空白环境测试，避免被开发机上的安装掩盖缺失文件。

## 版本一致

IR 与缓存文件和运行时版本绑定，见 [版本与发布节奏](1841_Tools_OV_Releases.md)。

## Reference

  - [Deployment](https://docs.openvino.ai/2025/openvino-workflow/deployment-locally.html)
