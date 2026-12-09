-----

| Title     | Tools OV AccuracyAware                                 |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T10:48:54Z`                                 |
| Updated @ | `2026-12-09T10:48:54Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1902) |

-----

# 带精度控制的量化

基础训练后量化可能让精度掉出可接受范围。带精度控制的量化（Accuracy-aware
Quantization）会自动把对精度影响最大的层回退到高精度，直到掉点在阈值内。

## 流程

``` mermaid
flowchart TD
    A[基础量化] --> B[在验证集评估]
    B -->|掉点超阈值| C[找出对精度影响最大的层]
    C --> D[该层回退为浮点]
    D --> B
    B -->|满足阈值| E[输出模型]
```

图说明：循环评估并回退敏感层，每次回退都会牺牲一点速度换取精度。

## 示例

``` python
import nncf

def validate(compiled_model, validation_loader):
    # 返回一个标量指标，越大越好
    ...

quantized = nncf.quantize_with_accuracy_control(
    ov_model,
    calibration_dataset=calib,
    validation_dataset=val,
    validation_fn=validate,
    max_drop=0.01,
)
```

其中：

  - `calibration_dataset`：校准集，`validation_dataset`：验证集，两者应不同。
  - `validation_fn`：用户提供的评估函数，输入编译后的模型与数据，返回指标。
  - `max_drop`：允许的绝对掉点。

## 注意

  - 评估次数多，耗时比基础量化长得多。
  - 回退的层越多，加速越少，需要在 [精度与性能取舍](1917_Tools_OV_AccPerfTradeoff.md) 中权衡。
  - 基础流程见 [训练后量化](0561_Tools_OV_NNCF_PTQ.md)。

## Reference

  - [Quantizing with Accuracy
    Control](https://docs.openvino.ai/2025/openvino-workflow/model-optimization-guide/quantizing-models-post-training/quantizing-with-accuracy-control.html)
