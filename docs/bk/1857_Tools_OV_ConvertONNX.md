-----

| Title     | Tools OV ConvertONNX                                   |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T10:43:27Z`                                 |
| Updated @ | `2026-12-09T10:43:27Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1857) |

-----

# ONNX 转换

ONNX 是跨框架的中间格式，OpenVINO 有原生的 ONNX 前端，可以直接读取 `.onnx`，不必先转 IR。

## 两种用法

``` python
import openvino as ov
core = ov.Core()

# 1. 直接读取并编译
compiled = core.compile_model("model.onnx", "CPU")

# 2. 转换后保存成 IR
ov.save_model(ov.convert_model("model.onnx"), "model.xml")
```

其中：

  - 直接读取方便快速验证；转成 IR 后加载更快，且可独立压缩权重。
  - 命令行等价写法是 `ovc model.onnx`，见 [ovc 与
    convert\_model](0940_Tools_OV_OVC.md)。

## 导出 ONNX 的注意点

  - opset 版本过低或过高都可能导致算子缺失，一般选较新的稳定版本。
  - 动态轴要在导出时声明（`dynamic_axes`），否则形状被固化。
  - 导出后用 `onnx.checker` 检查，再用 [数值校验](1854_Tools_OV_ConvertValidate.md)
    对比输出。
  - 带外部数据（`.onnx_data`）的大模型要保证文件在同一目录。

## 不支持的算子

ONNX 里的自定义域算子需要前端扩展，参见 [自定义算子](0948_Tools_OV_CustomOp.md)。

## Reference

  - [Convert ONNX
    Model](https://docs.openvino.ai/2025/openvino-workflow/model-preparation/convert-model-onnx.html)
