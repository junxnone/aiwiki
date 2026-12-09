-----

| Title     | Tools OV NPUCompiler                                   |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T10:54:42Z`                                 |
| Updated @ | `2026-12-09T10:54:42Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1941) |

-----

# NPU 编译器

NPU 不能直接解释 OpenVINO 的图，需要先由 NPU 编译器把模型编译成设备专用的可执行 blob。编译器包含在 NPU
用户态驱动中。

## 流程

``` mermaid
flowchart LR
    A[ov.Model] --> B[NPU 插件 图预处理]
    B --> C[NPU 编译器 MLIR 流水线]
    C --> D[blob]
    D --> E[加载到 NPU 执行]
```

图说明：编译器做图降级、算子映射、分块、内存规划与调度，输出设备可执行的 blob。

## 要点

  - 编译发生在 `compile_model("NPU")` 阶段，较耗时，应启用
    [模型缓存](0943_Tools_OV_ModelCache.md)。
  - 编译器版本随驱动更新；升级驱动可能带来新算子与性能优化，也可能使旧缓存失效。
  - 编译器的行为可通过属性调整，如编译模式参数（以官方文档为准）。

<!-- end list -->

``` python
compiled = core.compile_model("model.xml", "NPU", {"CACHE_DIR": "./npu_cache"})
```

## 失败处理

| 现象       | 处理                                                   |
| -------- | ---------------------------------------------------- |
| 不支持的算子   | 回退到 CPU，或改写模型，见 [算子支持查询](1931_Tools_OV_OpSupport.md) |
| 动态形状编译失败 | 改为静态形状，见 [NPU 动态形状](1943_Tools_OV_NPUDynamic.md)     |
| 编译时间很长   | 使用缓存或 [NPU 离线编译](1942_Tools_OV_NPUOffline.md)        |

表说明：多数失败与算子或形状有关。设备概述见 [NPU 设备详解](1881_Tools_OV_NPUDevice.md)。

## Reference

  - [intel/linux-npu-driver](https://github.com/intel/linux-npu-driver)
