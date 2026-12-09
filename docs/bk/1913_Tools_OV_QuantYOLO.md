-----

| Title     | Tools OV QuantYOLO                                     |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T10:49:17Z`                                 |
| Updated @ | `2026-12-09T10:49:17Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1913) |

-----

# YOLO 检测量化

检测模型对量化比分类模型更敏感，主要原因是输出头的回归分支数值范围大，以及后处理（NMS）依赖精确的分数。

## 流程

1.  导出：用 Ultralytics 导出 OpenVINO 模型，`yolo export model=yolov8n.pt
    format=openvino`。
2.  准备校准集：几百张覆盖目标场景的图片，使用与推理相同的缩放与填充（letterbox）。
3.  量化：

<!-- end list -->

``` python
import nncf, openvino as ov

def transform(item):
    return preprocess(item)      # letterbox + 归一化 + CHW

q = nncf.quantize(
    ov.Core().read_model("yolov8n.xml"),
    nncf.Dataset(image_paths, transform),
    subset_size=300,
    preset=nncf.QuantizationPreset.MIXED,
    ignored_scope=nncf.IgnoredScope(types=["Softmax"]),
)
```

其中：

  - `preset=MIXED`：权重对称、激活非对称，对分布偏斜的激活更友好。
  - `ignored_scope`：排除对量化敏感的算子或节点，保持浮点；具体名称以模型图为准。

## 评估

| 指标  | 做法                                                |
| --- | ------------------------------------------------- |
| mAP | 用验证集和原始评估脚本比较 FP32 与 INT8                         |
| 速度  | 用 [benchmark\_app](0937_Tools_OV_BenchmarkApp.md) |

表说明：必须在任务指标 mAP 上验证；掉点大时用 [带精度控制的量化](1902_Tools_OV_AccuracyAware.md)。

## 提示

  - 把后处理放在模型外，模型只做到原始张量，量化范围更稳定。
  - 评估方法见 [量化精度评估](1901_Tools_OV_QuantEval.md)。

## Reference

  - [Ultralytics OpenVINO
    Export](https://docs.ultralytics.com/integrations/openvino/)
