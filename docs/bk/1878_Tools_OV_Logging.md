-----

| Title     | Tools OV Logging                                       |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T10:46:20Z`                                 |
| Updated @ | `2026-12-09T10:46:20Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1878) |

-----

# 日志与错误处理

排查运行问题要先看日志。OpenVINO 的日志级别由属性或环境变量控制，异常则以语言原生的异常类型抛出。

## 日志

``` python
import openvino as ov
import openvino.properties as props
core = ov.Core()
core.set_property({props.log.level: props.log.Level.DEBUG})
```

  - 环境变量方式：`OPENVINO_LOG_LEVEL`（取值随版本而异，参见官方文档）。
  - 级别越高输出越多，调试完要关闭，否则影响性能。
  - GPU 与 CPU 插件另有各自的调试变量，见 [Debug](0527_Tools_OV_Debug.md)。

## 异常

| 语言     | 异常类型                               |
| ------ | ---------------------------------- |
| Python | `RuntimeError`，消息里带 OpenVINO 的错误信息 |
| C++    | `ov::Exception` 及子类                |
| C      | 函数返回 `ov_status_e` 错误码             |

``` python
try:
    compiled = core.compile_model("model.xml", "GPU")
except RuntimeError as e:
    print("GPU 编译失败，回退到 CPU:", e)
    compiled = core.compile_model("model.xml", "CPU")
```

其中：说明编译到设备失败时的回退写法；设备驱动缺失、算子不支持都会在这一步抛异常。

## 实用建议

  - 捕获异常时记录完整信息，包括 OpenVINO 版本与设备。
  - 区分编译期错误（设备、模型）与运行期错误（输入形状不匹配）。
  - 常见环境类问题见 [常见安装报错](1850_Tools_OV_InstallErrors.md)。

## Reference

  - [Troubleshooting](https://docs.openvino.ai/2025/openvino-workflow/running-inference.html)
