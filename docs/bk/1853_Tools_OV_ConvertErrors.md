-----

| Title     | Tools OV ConvertErrors                                 |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T10:43:19Z`                                 |
| Updated @ | `2026-12-09T10:43:19Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1853) |

-----

# 转换常见报错

模型转换（`ov.convert_model` /
`ovc`）失败，多数是算子不支持、输入形状缺失、框架版本不匹配三类。本文给出现象与处理办法，转换入口见
[ovc 与 convert\_model](0940_Tools_OV_OVC.md)。

## 速查表

| 报错关键词                                         | 原因                            | 处理                                                             |
| --------------------------------------------- | ----------------------------- | -------------------------------------------------------------- |
| `OpConversionFailure` / `No translator found` | 前端没有该算子的转换规则                  | 升级 OpenVINO；改写模型用等价算子；写[自定义算子](0948_Tools_OV_CustomOp.md)的前端扩展 |
| `Cannot infer shapes`                         | 输入形状未知或动态维度无法推断               | 用 `input=` 指定形状，或补 `example_input`                             |
| `Incorrect weights in bin file`               | `.xml` 与 `.bin` 不是同一次导出       | 重新导出并成对保存                                                      |
| PyTorch trace 失败                              | 动态控制流、不支持的 Python 语法          | 换 `torch.export`，或把控制流改成张量运算                                   |
| protobuf 版本冲突                                 | TF / ONNX 前端依赖的 protobuf 版本不同 | 在独立虚拟环境里固定版本                                                   |

表中前两项占多数，先确认模型与运行时版本，再检查输入形状。

## 排查步骤

1.  用最小输入复现，先排除数据问题。
2.  打开详细日志，看是哪个节点失败。
3.  用 ONNX 作为中转：`torch.onnx.export` 后再 `convert_model`，常能绕开 PyTorch
    前端限制。
4.  转换成功但结果不对，转到 [转换结果数值校验](1854_Tools_OV_ConvertValidate.md)。

## Reference

  - [OpenVINO
    模型转换文档](https://docs.openvino.ai/2025/openvino-workflow/model-preparation.html)
