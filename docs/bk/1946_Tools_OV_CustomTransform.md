-----

| Title     | Tools OV CustomTransform                               |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T10:55:00Z`                                 |
| Updated @ | `2026-12-09T10:55:00Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1946) |

-----

# 自定义图变换

当模型有固定的结构模式，而 OpenVINO 没有现成的优化时，可以自己写一个图变换来改写它，比如把一组算子替换为更高效的等价写法。

## 步骤

1.  确定要匹配的子图模式。
2.  写 `MatcherPass`，在回调里构造替代子图。
3.  在加载模型后、编译前运行。

## 思路示意（Python）

``` python
from openvino import opset13 as ops
from openvino.passes import Manager, MatcherPass, WrapType, Matcher

class ReplaceRelu6(MatcherPass):
    def __init__(self):
        MatcherPass.__init__(self)
        relu = WrapType("opset13.Relu")
        def callback(m: Matcher) -> bool:
            node = m.get_match_root()
            new_node = ops.clamp(node.input_value(0), 0.0, 6.0)
            # 把 node 的所有消费者改接到 new_node 的输出，再返回 True
            return True
        self.register_matcher(Matcher(relu, "ReplaceRelu6"), callback)

manager = Manager()
manager.register_pass(ReplaceRelu6())
manager.run_passes(model)
```

其中：

  - 这个例子仅示意流程：匹配 `Relu`、创建新节点、改接输出。改接输出的具体 API 随版本而异，请以官方文档的示例为准。
  - 实际需要保证替换前后等价，输出形状与类型不变。

## 验证

  - 变换前后用同一输入对比输出，见 [转换结果数值校验](1854_Tools_OV_ConvertValidate.md)。
  - 保存前后的 IR 比较，见 [保存中间 IR](1927_Tools_OV_SaveIntermediateIR.md)。

## 注意

  - 复杂变换用 C++ 实现更完整，见 [Transformation
    API](1945_Tools_OV_TransformationAPI.md)。
  - 要让变换对所有用户生效，需要在设备插件内注册，见 [插件开发指南](1944_Tools_OV_PluginDev.md)。

## Reference

  - [Transformation
    API](https://docs.openvino.ai/2025/documentation/openvino-extensibility/transformation-api.html)
