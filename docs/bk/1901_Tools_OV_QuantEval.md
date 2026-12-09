-----

| Title     | Tools OV QuantEval                                     |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T10:48:52Z`                                 |
| Updated @ | `2026-12-09T10:48:52Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1901) |

-----

# 量化精度评估

量化是否可用，要用任务指标和数值误差共同判断，不能只看张量差异。

## 评估层次

1.  任务指标：分类的 Top-1、检测的 mAP、语言模型的困惑度或任务得分。
2.  输出相似度：和 FP32 输出的余弦相似度、最大绝对误差。
3.  逐层误差：定位掉点来自哪一层。

输出相似度常用信噪比衡量：

$$\\mathrm{SQNR} = 10 \\log\_{10}\\frac{\\sum\_i x\_i^2}{\\sum\_i (x\_i
- \\hat{x}\_i)^2}$$

其中 $x\_i$ 是 FP32 输出，$\\hat{x}\_i$ 是量化模型输出；SQNR 越大，量化噪声越小。

## 示例

``` python
import nncf
metric = nncf.quantize_with_accuracy_control  # 见带精度控制的量化
# 简单评估：分别跑 FP32 与 INT8 模型，比较指标
def evaluate(compiled, loader, metric_fn):
    scores = [metric_fn(compiled(batch)[0], label) for batch, label in loader]
    return sum(scores) / len(scores)
```

## 判定标准

  - 先定义可接受的掉点，例如相对 FP32 不低于 99%。
  - 评估集要独立于校准集。
  - 速度也要同时测，量化只有在目标硬件上加速才有意义，方法见 [基准与对比方法](0938_Tools_OV_Benchmark.md)。

## 掉点怎么办

先检查 [校准数据集](1900_Tools_OV_Calibration.md)，再用
[带精度控制的量化](1902_Tools_OV_AccuracyAware.md) 或量化感知训练，见
[训练时优化](0562_Tools_OV_NNCF_TTOP.md)。

## Reference

  - [NNCF Accuracy
    Control](https://docs.openvino.ai/2025/openvino-workflow/model-optimization-guide/quantizing-models-post-training/quantizing-with-accuracy-control.html)
