-----

| Title     | Tools OV OpSupport                                     |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T10:54:23Z`                                 |
| Updated @ | `2026-12-09T10:54:23Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1931) |

-----

# 算子支持查询

模型在某设备上编译失败，常常是因为某个算子在该设备不支持。有几种办法提前确认。

## 官方文档

官方“Supported Operations”文档以表格列出各设备支持的算子与精度，是权威来源，见页面末尾链接。

## 程序查询

``` python
core = ov.Core()
model = core.read_model("model.xml")
result = core.query_model(model, "GPU")        # 返回 {节点名: 设备名}
supported = set(result.keys())
unsupported = [op.get_friendly_name() for op in model.get_ops()
               if op.get_friendly_name() not in supported]
print(unsupported)
```

其中：`query_model` 返回设备能执行的节点；不在结果里的节点就是不支持的，需要改写、替换或回退。

## 处理不支持的算子

| 办法      | 说明                                                                                  |
| ------- | ----------------------------------------------------------------------------------- |
| 回退到 CPU | 用 `HETERO:GPU,CPU`，见 [AUTO / HETERO / MULTI](0578_Tools_OV_OPs_PluginScheduling.md) |
| 改写模型    | 用等价的基础算子替换                                                                          |
| 自定义算子   | 写扩展实现，见 [自定义算子](0948_Tools_OV_CustomOp.md)                                          |
| 升级版本    | 新版本可能已支持                                                                            |

表说明：优先尝试 HETERO 回退，因为无需修改模型。

## 注意

  - 同一算子在不同精度与形状下，支持情况可能不同。
  - 算子集见 [Opset 算子集](1869_Tools_OV_Opset.md) 与
    [Ops](0528_Tools_OV_OPs.md)。

## Reference

  - [Supported
    Operations](https://docs.openvino.ai/2025/documentation/compatibility-and-support/supported-operations.html)
