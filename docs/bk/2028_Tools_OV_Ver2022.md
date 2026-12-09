-----

| Title     | Tools OV Ver2022                                       |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T11:08:08Z`                                 |
| Updated @ | `2026-12-09T11:08:08Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/2028) |

-----

# 2022 API 2.0 变化

2022 年发布的 OpenVINO 2022.1 是一次大版本更新，引入了 **API 2.0**：新的 Python 模块
`openvino.runtime`、新的 C++ 头文件 `openvino/openvino.hpp`，取代原来的 Inference
Engine（`IECore`）API。

## 主要变化

| 方面   | 旧（1.0）                          | 新（2.0）                                                         |
| ---- | ------------------------------- | -------------------------------------------------------------- |
| 入口类  | `IECore`                        | `ov::Core`                                                     |
| 读取模型 | `ie.read_network`               | `core.read_model`                                              |
| 编译   | `ie.load_network`               | `core.compile_model`                                           |
| 推理请求 | `exec_net.create_infer_request` | `compiled.create_infer_request`                                |
| 输入类型 | 默认 FP32、NCHW 约定                 | 保持模型原生类型与布局                                                    |
| 预处理  | 在 IE 内部有限支持                     | `PrePostProcessor`，见 [预处理 API 详解](1886_Tools_OV_PrePostAPI.md) |
| 设备属性 | `config` 字典                     | 统一的属性接口，见 [属性查询与设置](1877_Tools_OV_Properties.md)               |

表说明：新 API 的核心思想是“模型保持训练框架里的样子”，不再隐式改类型与布局。

## 影响

``` mermaid
flowchart LR
    A[框架模型] --> B[2.0 之前 转 FP32 NCHW 的 IR]
    A --> C[2.0 之后 保持原类型与布局 + 预处理 API 补齐差异]
```

图说明：2.0 让输入输出与原框架一致，需要转换时由预处理 API 显式声明。

## 迁移

旧代码迁移步骤见 [从 IE 1.0 迁移](2032_Tools_OV_MigrateIE.md)。2.0
的概念（Core、CompiledModel、InferRequest）至今沿用，见 [InferRequest
详解](1874_Tools_OV_InferRequest.md)。

## 说明

本文只列主线变化，具体发行时间与细节请以官方 Release Notes 为准，见
[版本与发布节奏](1841_Tools_OV_Releases.md)。

## Reference

  - [Transition Guide to
    API 2.0](https://docs.openvino.ai/archive/2023.3/openvino_2_0_transition_guide.html)
