-----

| Title     | Tools OV GPUKernelCache                                |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T10:54:32Z`                                 |
| Updated @ | `2026-12-09T10:54:32Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1936) |

-----

# 内核编译与缓存

GPU 插件在编译模型时，针对每个算子和形状生成并编译 OpenCL 内核。这是 GPU 首次编译慢的主要原因，缓存可以避免重复编译。

## 流程

``` mermaid
flowchart LR
    A[算子与形状] --> B[选择内核模板]
    B --> C[JIT 生成源码]
    C --> D[OpenCL 编译为二进制]
    D --> E[缓存]
```

图说明：从内核模板生成源码后交给驱动编译成设备二进制，缓存存的是编译结果。

## 缓存的两层

| 层    | 内容           | 位置                                                |
| ---- | ------------ | ------------------------------------------------- |
| 模型缓存 | 整个编译后的模型     | `CACHE_DIR`，见 [模型缓存](0943_Tools_OV_ModelCache.md) |
| 驱动缓存 | 驱动对单个内核的编译缓存 | 驱动管理（Linux 常在用户目录下）                               |

表说明：设置 `CACHE_DIR` 最直接；驱动缓存是额外的加速层。

## 使用

``` python
core.set_property({"CACHE_DIR": "./gpu_cache"})
compiled = core.compile_model("model.xml", "GPU")   # 第二次运行从缓存加载
```

其中：同一目录被多个设备共用时，运行时会按设备与版本区分文件。

## 注意

  - 缓存与 OpenVINO 版本、驱动版本、设备相关，升级后失效重建。
  - 动态形状会在运行时遇到新形状时才编译对应内核，造成偶发的卡顿，见 [GPU
    动态形状](1938_Tools_OV_GPUDynamic.md)。
  - 内核实现见 [GPU Impl](0531_Tools_OV_OPs_GPUImpl.md)。

## Reference

  - [GPU Device: Model
    Caching](https://docs.openvino.ai/2025/openvino-workflow/running-inference/inference-devices-and-modes/gpu-device.html)
