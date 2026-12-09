-----

| Title     | Tools OV RedundantElim                                 |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T10:43:41Z`                                 |
| Updated @ | `2026-12-09T10:43:41Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1864) |

-----

# 冗余结构消除

训练框架导出的图里常有对推理无用的节点，OpenVINO 在转换和编译阶段会把它们消除。

## 常见冗余

| 结构                        | 处理          |
| ------------------------- | ----------- |
| Dropout                   | 推理态是恒等，直接删除 |
| 连续的 Reshape / Transpose   | 合并或相互抵消     |
| 恒等的 Convert、Reshape       | 删除          |
| 无用的 Squeeze / Unsqueeze 对 | 抵消          |
| 未被使用的分支                   | 死代码消除       |

表中是典型模式，具体变换随版本增减。

## 为什么重要

每个多余节点都意味着一次内存读写或一次内核启动，冗余消除对访存受限的算子链影响尤其大。它和
[算子融合](0563_Tools_OV_MO_Fusion.md)、[BN
折叠](0564_Tools_OV_MO_BNFolding.md)、[常量折叠](1863_Tools_OV_ConstFolding.md)
一起构成图优化的基础。

## 观察效果

保存转换前后的 IR 对比节点数，或用 `ov_model.get_ops()` 统计：

``` python
print(len(ov_model.get_ops()))
```

编译后的图可通过 `compiled.get_runtime_model()` 查看，已含设备特定的融合结果。

## Reference

  - [OpenVINO
    Transformations](https://docs.openvino.ai/2025/documentation/openvino-extensibility/transformation-api.html)
