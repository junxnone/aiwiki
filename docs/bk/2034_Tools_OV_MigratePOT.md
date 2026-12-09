-----

| Title     | Tools OV MigratePOT                                    |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T11:08:19Z`                                 |
| Updated @ | `2026-12-09T11:08:19Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/2034) |

-----

# 从 POT 迁移到 NNCF

POT（Post-training Optimization Tool）已停止维护并移除，训练后量化由 NNCF
提供。迁移的核心是把“配置文件驱动”换成“Python API 驱动”。

## 概念对照

| POT                                | NNCF                                                                               |
| ---------------------------------- | ---------------------------------------------------------------------------------- |
| JSON 配置 + 命令行 `pot -c config.json` | Python 调用 `nncf.quantize(...)`                                                     |
| `DefaultQuantization` 算法           | `nncf.quantize`（默认流程）                                                              |
| `AccuracyAwareQuantization`        | `nncf.quantize_with_accuracy_control`，见 [带精度控制的量化](1902_Tools_OV_AccuracyAware.md) |
| `DataLoader` 接口                    | `nncf.Dataset(iterable, transform_fn)`                                             |
| `Metric` 接口                        | 验证函数 `validation_fn`                                                               |

表说明：思想一致，NNCF 的接口更精简，使用普通的数据迭代器与函数。

## 迁移示例

旧（POT 的 DataLoader 与配置文件）：

``` json
{"algorithms": [{"name": "DefaultQuantization", "params": {"preset": "performance", "stat_subset_size": 300}}]}
```

新：

``` python
import nncf, openvino as ov

model = ov.Core().read_model("model.xml")
calib = nncf.Dataset(data_loader, lambda item: item[0].numpy())
q = nncf.quantize(model, calib,
                  preset=nncf.QuantizationPreset.PERFORMANCE,
                  subset_size=300)
ov.save_model(q, "model_int8.xml")
```

其中：`preset` 与 `subset_size` 分别对应旧配置里的 `preset` 与 `stat_subset_size`。

## 改进

  - 支持 PyTorch、ONNX、TensorFlow 等多种框架的模型，不局限于 IR。
  - 提供权重压缩，见 [权重压缩](0560_Tools_OV_NNCF_WC.md)。
  - 模型输入输出直接用 Python 对象，易于集成。

## 检查

迁移后在同一验证集上对比量化前后精度，见 [量化精度评估](1901_Tools_OV_QuantEval.md)；基础流程见
[训练后量化](0561_Tools_OV_NNCF_PTQ.md)；POT 历史见
[POT](0177_Tools_OV_POT.md)。

## Reference

  - [NNCF](https://github.com/openvinotoolkit/nncf)
