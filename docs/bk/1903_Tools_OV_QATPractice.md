-----

| Title     | Tools OV QATPractice                                   |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T10:48:56Z`                                 |
| Updated @ | `2026-12-09T10:48:56Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1903) |

-----

# 量化感知训练实战

量化感知训练（QAT）在训练或微调过程中模拟量化，让权重适应量化噪声，通常比训练后量化精度更高，代价是需要训练资源和数据。

## 原理

前向传播里插入伪量化（fake quantize）：

$$\\hat{x} =
s\\left(\\mathrm{clip}\\left(\\mathrm{round}\\left(\\frac{x}{s}\\right),\\
q\_{\\min},\\ q\_{\\max}\\right)\\right)$$

其中 $s$ 是缩放因子，$\\hat{x}$ 是伪量化后的浮点值。`round` 不可导，反向传播使用直通估计器（STE）：把 `round`
的梯度当作 1。

## PyTorch + NNCF

``` python
import nncf
from nncf.torch import create_compressed_model, register_default_init_args

config = nncf.NNCFConfig.from_dict({
    "input_info": {"sample_size": [1, 3, 224, 224]},
    "compression": {"algorithm": "quantization"},
})
config = register_default_init_args(config, init_loader)
ctrl, model = create_compressed_model(model, config)

# 正常的训练循环：微调若干个 epoch
for epoch in range(3):
    train_one_epoch(model)

ctrl.export_model("model_int8.onnx")
```

其中：

  - `create_compressed_model` 在模型中插入伪量化节点并做范围初始化。
  - NNCF 的接口随版本有调整，新版本也提供 `nncf.quantize` 直接作用于 PyTorch 模型，使用时参考对应版本文档。
  - 导出后转换为 IR 部署，见 [ovc 与 convert\_model](0940_Tools_OV_OVC.md)。

## 经验

  - 从已训练好的 FP32 模型出发，用较低的学习率微调少数 epoch。
  - 先试 [训练后量化](0561_Tools_OV_NNCF_PTQ.md)，掉点不可接受再用 QAT。
  - 概览见 [训练时优化](0562_Tools_OV_NNCF_TTOP.md)。

## Reference

  - [NNCF Training-time
    Compression](https://docs.openvino.ai/2025/openvino-workflow/model-optimization-guide/compressing-models-during-training.html)
