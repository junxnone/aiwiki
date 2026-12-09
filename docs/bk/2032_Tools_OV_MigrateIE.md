-----

| Title     | Tools OV MigrateIE                                     |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T11:08:16Z`                                 |
| Updated @ | `2026-12-09T11:08:16Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/2032) |

-----

# 从 IE 1.0 迁移

Inference Engine（IE）1.0
API（`IECore`、`IENetwork`、`ExecutableNetwork`）已弃用并移除，旧代码需要迁移到
API 2.0，背景见 [2022 API 2.0 变化](2028_Tools_OV_Ver2022.md)。

## 对照表

| IE 1.0                                  | API 2.0                                          |
| --------------------------------------- | ------------------------------------------------ |
| `IECore()`                              | `ov.Core()`                                      |
| `ie.read_network(xml, bin)`             | `core.read_model(xml)`                           |
| `ie.load_network(net, "CPU")`           | `core.compile_model(model, "CPU")`               |
| `exec_net.infer({name: data})`          | `compiled(data)` 或 `request.infer(...)`          |
| `net.input_info[name].precision = "U8"` | `PrePostProcessor` 的 `tensor().set_element_type` |
| `ie.set_config({...}, "CPU")`           | `core.set_property("CPU", {...})`                |
| `exec_net.requests[i]`                  | `compiled.create_infer_request()`                |

表说明：接口名称基本一一对应，难点在输入类型与布局的处理。

## 迁移示例

旧代码：

``` python
from openvino.inference_engine import IECore
ie = IECore()
net = ie.read_network("model.xml", "model.bin")
exec_net = ie.load_network(net, "CPU")
res = exec_net.infer({"input": data})
```

新代码：

``` python
import openvino as ov
core = ov.Core()
compiled = core.compile_model("model.xml", "CPU")
res = compiled({"input": data})
```

其中：新写法更短；`read_model` 不再需要单独的 `.bin` 参数。

## 输入类型与布局

API 1.0 默认把输入当作 FP32、NCHW；2.0 保持模型的真实类型。如果旧代码依赖隐式转换，要用预处理 API 补上，见 [预处理
API 详解](1886_Tools_OV_PrePostAPI.md) 与 [Layout
API](1866_Tools_OV_LayoutAPI.md)。

## 检查

  - 迁移后对同一输入比较新旧输出，见 [转换结果数值校验](1854_Tools_OV_ConvertValidate.md)。
  - 其他旧工具的迁移见 [从 mo 迁移到 ovc](2033_Tools_OV_MigrateMO.md)。

## Reference

  - [Transition
    Guide](https://docs.openvino.ai/archive/2023.3/openvino_2_0_transition_guide.html)
