-----

| Title     | Tools OV Releases                                      |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T09:41:37Z`                                 |
| Updated @ | `2026-12-09T09:41:37Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1841) |

-----

# 版本与发布节奏

OpenVINO
采用以年份命名的版本号（`YYYY.N.x`），一年发布数个特性版本，外加按需的补丁版本。理解版本规则的意义在于：**弃用和移除是按版本节奏推进的**，旧教程里的
API（如 Inference Engine 1.0、`mo`、POT）在新版本里可能已不存在，见 版本与迁移 一章的相关条目。

## 版本号规则

  - `YYYY`：发布年份，例如 `2025`、`2026`。
  - `N`：当年的第几个特性版本，通常从 0 开始。
  - `x`：补丁号，只包含缺陷与安全修复。

以 `2025.1.0` 为例：2025 年的第二个特性版本的初始发布（计数从 0 起）。具体版本清单以官方 Release Notes 为准。

## 发布内容分类

| 类别             | 含义                         |
| -------------- | -------------------------- |
| 新特性            | 新的设备支持、模型支持、新 API          |
| 弃用（Deprecated） | 仍可用，但会在后续版本移除，发布说明里会列出替代方案 |
| 移除（Removed）    | 已删除，升级前必须迁移                |
| 长期支持（LTS）      | 部分版本被标为 LTS，维护期更长，适合产品化    |

表中是理解发布说明的分类方式，不同版本的具体政策以官方“版本策略”页面为准。

## 升级建议

``` mermaid
flowchart LR
    A[阅读 Release Notes] --> B[检查弃用与移除项]
    B --> C[在测试环境升级]
    C --> D[回归精度与性能]
    D --> E[上线]
```

图中的流程说明：先看说明再动手，是因为弃用项往往直接决定代码要不要改；回归时用同一份数据比较精度与延迟，对照
[基准与对比方法](0938_Tools_OV_Benchmark.md)。

  - 产品线锁定一个版本，升级时才批量验证；不要让开发机与部署机版本不一致。
  - IR 文件通常向后兼容，但不保证向前兼容，用新版本导出的 IR 放到旧运行时可能读不了。
  - 缓存文件（blob、[模型缓存](0943_Tools_OV_ModelCache.md)）与版本强绑定，升级后会重新生成。

## Reference

  - [OpenVINO Release
    Notes](https://docs.openvino.ai/2025/about-openvino/release-notes-openvino.html)
  - [GitHub
    Releases](https://github.com/openvinotoolkit/openvino/releases)
