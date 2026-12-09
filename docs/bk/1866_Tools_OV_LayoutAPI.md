-----

| Title     | Tools OV LayoutAPI                                     |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T10:43:44Z`                                 |
| Updated @ | `2026-12-09T10:43:44Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1866) |

-----

# Layout API

Layout 告诉 OpenVINO 张量每一维的含义（`N` 批、`C` 通道、`H` 高、`W` 宽），预处理、批处理与形状修改都依赖它。

## 表示方式

``` python
import openvino as ov
layout = ov.Layout("NCHW")
layout = ov.Layout("[N,H,W,C]")
layout = ov.Layout("N...C")        # 省略号表示中间任意维
```

其中：

  - 字母含义：`N` 批，`C` 通道，`H`、`W` 空间，`D` 深度，`T` 时间。
  - `...` 允许不关心的维度。

## 声明与转换

``` python
from openvino.preprocess import PrePostProcessor
ppp = PrePostProcessor(model)
ppp.input().tensor().set_layout(ov.Layout("NHWC"))   # 用户数据布局
ppp.input().model().set_layout(ov.Layout("NCHW"))    # 模型期望布局
model = ppp.build()                                   # 自动插入 Transpose
```

图中说明：用户给 NHWC，模型要 NCHW，运行时自动补转置，不需要手写。

## 用途

  - 自动批处理与 `set_batch` 需要知道哪一维是 `N`。
  - 预处理里的 `resize`、颜色转换依赖 `H`、`W`、`C` 位置。
  - 内部布局重排与这里的声明不同，见 [布局重排](0565_Tools_OV_MO_Layout.md)。

## Reference

  - [Layout API
    Overview](https://docs.openvino.ai/2025/openvino-workflow/running-inference/optimize-inference/optimize-preprocessing/layout-api-overview.html)
