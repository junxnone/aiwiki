-----

| Title     | Tools OV LevelZero                                     |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T10:54:38Z`                                 |
| Updated @ | `2026-12-09T10:54:38Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1939) |

-----

# Level Zero 后端

Level Zero 是 Intel 的底层加速器编程接口，比 OpenCL 更接近硬件。OpenVINO 的 NPU 插件完全基于 Level
Zero，GPU 插件也在引入 Level Zero 后端（与 OpenCL 并存，视版本而定）。

## 位置

``` mermaid
flowchart TD
    A[OpenVINO 插件] --> B[Level Zero API]
    B --> C[用户态驱动]
    C --> D[内核驱动]
    D --> E[GPU 或 NPU]
```

图说明：Level Zero 位于插件与驱动之间，提供显式的内存、命令队列与同步控制。

## 特点

| 项    | 说明                                                                                                       |
| ---- | -------------------------------------------------------------------------------------------------------- |
| 显式控制 | 应用管理内存与命令提交，开销更低                                                                                         |
| 统一接口 | 同一套 API 面向 GPU、NPU 等 Intel 设备                                                                            |
| 驱动要求 | 需要安装 Level Zero 加载器与对应驱动，见 [GPU 驱动配置](1845_Tools_OV_GPUDriver.md)、[NPU 驱动配置](1846_Tools_OV_NPUDriver.md) |

表说明：NPU 必须用 Level Zero；GPU 的使用以版本说明为准。

## 对使用者

  - 多数用户不需要直接调用 Level Zero，只需保证驱动完整。
  - 需要共享设备内存时，Remote Tensor 底层可能使用 Level Zero 句柄，见 [NPU Remote
    Tensor](1891_Tools_OV_NPURemoteTensor.md)。
  - 验证：安装 `level-zero` 相关的工具（如 `zeinfo`）能列出设备。

## 排查

  - `NPU` 不出现：多半是 Level Zero 加载器或驱动缺失。
  - Windows 上随显卡或 NPU 驱动包安装。

## Reference

  - [oneAPI Level
    Zero](https://oneapi-src.github.io/level-zero-spec/level-zero/latest/index.html)
