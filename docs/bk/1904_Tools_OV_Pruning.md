-----

| Title     | Tools OV Pruning                                       |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T10:48:58Z`                                 |
| Updated @ | `2026-12-09T10:48:58Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1904) |

-----

# 剪枝实战

剪枝移除对输出贡献小的参数。结构化剪枝（滤波器、通道）能真正减少计算，非结构化剪枝（单个权重置零）需要稀疏计算支持才能加速。

## 两类剪枝

| 类型   | 做法             | 加速条件            |
| ---- | -------------- | --------------- |
| 结构化  | 移除整个卷积滤波器或注意力头 | 直接缩小张量，通用硬件即可加速 |
| 非结构化 | 把权重置零          | 需要稀疏内核，收益依赖硬件   |

表说明：通用推理优先考虑结构化剪枝。

## 重要性度量

滤波器重要性可用范数：

$$I\_j = \\lVert W\_j \\rVert\_p$$

其中 $W\_j$ 是第 $j$ 个滤波器的权重，$p$ 常取 1 或 2；范数小的滤波器被优先剪掉。

## NNCF 用法

NNCF 为 PyTorch 提供训练时的滤波器剪枝：

``` python
config = nncf.NNCFConfig.from_dict({
    "input_info": {"sample_size": [1, 3, 224, 224]},
    "compression": {
        "algorithm": "filter_pruning",
        "pruning_init": 0.1,
        "params": {"schedule": "exponential", "pruning_target": 0.4},
    },
})
```

其中：`pruning_target` 是最终剪掉的比例，`schedule` 控制训练过程中逐步剪枝；具体参数名与可用算法以对应 NNCF
版本文档为准。

## 流程

先剪枝并微调恢复精度，再量化；两者可叠加。剪枝后导出模型并验证，见 [训练时优化](0562_Tools_OV_NNCF_TTOP.md) 与
[量化精度评估](1901_Tools_OV_QuantEval.md)。

## Reference

  - [NNCF Filter
    Pruning](https://github.com/openvinotoolkit/nncf/blob/develop/docs/usage/training_time_compression/other_algorithms/Pruning.md)
