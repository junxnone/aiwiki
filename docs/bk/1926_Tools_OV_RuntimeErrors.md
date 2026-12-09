-----

| Title     | Tools OV RuntimeErrors                                 |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T10:54:13Z`                                 |
| Updated @ | `2026-12-09T10:54:13Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1926) |

-----

# 常见运行错误

运行阶段的错误多数来自输入不匹配、设备不可用与资源不足。

## 速查表

| 报错                                       | 原因                        | 处理                                                                                 |
| ---------------------------------------- | ------------------------- | ---------------------------------------------------------------------------------- |
| `Exception from src/... Check ... shape` | 输入形状与模型不符                 | 检查形状；需要时 `model.reshape`                                                           |
| `Tensor element type mismatch`           | 数据类型不对（如给了 float64）       | 转成模型要求的类型，如 `float32`                                                              |
| `Cannot create ... device` / 设备不存在       | 驱动缺失或设备名错误                | 看 `available_devices` 与驱动                                                          |
| 编译到 GPU 或 NPU 失败                         | 算子不支持，或驱动不匹配              | 回退到 CPU，或用 HETERO，见 [AUTO / HETERO / MULTI](0578_Tools_OV_OPs_PluginScheduling.md) |
| 输出全 0 或 NaN                              | FP16 溢出、预处理错误             | 见 [精度问题排查](1925_Tools_OV_AccuracyDebug.md)                                         |
| 内存不足                                     | 模型太大、流太多                  | 见 [内存占用优化](1921_Tools_OV_MemoryOpt.md)                                             |
| 读取模型失败                                   | `.xml` 与 `.bin` 不匹配、版本不兼容 | 重新导出                                                                               |

表中错误文字随版本略有不同，关键词比完整消息更有用。

## 通用处理

1.  获取完整错误信息与 OpenVINO 版本。
2.  用最小输入复现。
3.  打开日志，见 [日志与错误处理](1878_Tools_OV_Logging.md)。
4.  对照转换阶段的问题，见 [转换常见报错](1853_Tools_OV_ConvertErrors.md)。

## 形状类问题示例

``` python
print(compiled.input(0).partial_shape)          # 模型接受的形状
x = np.ascontiguousarray(x.astype(np.float32))  # 保证类型与连续性
```

其中：先打印模型输入的形状与类型，再对齐数据；`ascontiguousarray` 避免非连续内存导致的拷贝或错误。

## Reference

  - [OpenVINO GitHub
    Issues](https://github.com/openvinotoolkit/openvino/issues)
