-----

| Title     | Tools OV OpsetEvolution                                |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T10:54:19Z`                                 |
| Updated @ | `2026-12-09T10:54:19Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1929) |

-----

# Opset 版本演进

OpenVINO 的算子集（Opset）随版本递增。新 opset 引入新算子，也可能修订旧算子的参数或语义。理解演进规律，有助于读旧
IR、写自定义图与排查兼容问题。

## 规律

``` mermaid
flowchart LR
    A[opset1] --> B[opset2 ... opset8]
    B --> C[opset9 ... opsetN]
```

图说明：每个 opset 包含此前版本的所有算子；同名算子若被修订，会在新 opset 里以新版本出现，旧版本仍保留用于兼容。

## 典型变化

| 类型   | 例子（概念性）                                              |
| ---- | ---------------------------------------------------- |
| 新增算子 | 随模型结构演进加入，如注意力、GroupNorm、各种激活函数                      |
| 算子升级 | 同一算子增加参数或语义，如 `Interpolate`、`NonMaxSuppression` 多次升级 |
| 弃用   | 旧版本保留但不再推荐                                           |

表说明：具体算子清单以官方 Operation Sets 文档为准。

## 对使用者的影响

  - 读取旧 IR：运行时按 IR 里的 `version` 字段找到对应实现，旧模型仍可运行，见 [IR
    格式详解](1868_Tools_OV_IRFormat.md)。
  - 手工构图：选择较新的 `opsetN` 才能用到新算子，见 [Opset 算子集](1869_Tools_OV_Opset.md)。
  - 设备支持度：新算子不一定所有设备都有实现，见 [算子支持查询](1931_Tools_OV_OpSupport.md)。

## 查看当前最大 opset

``` python
import openvino as ov
print([n for n in dir(ov) if n.startswith("opset")][-3:])
```

其中：列出 Python 包中最新的几个 opset 模块名。

## Reference

  - [Operation
    Sets](https://docs.openvino.ai/2025/documentation/openvino-ir-format/operation-sets.html)
