-----

| Title     | MO Quantization Edge                                   |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-07T14:48:39Z`                                 |
| Updated @ | `2026-12-07T15:02:28Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1754) |

-----

# 端侧量化与精度

端侧部署（手机 NPU、MCU、嵌入式 SoC）往往要求 INT8 甚至更低位宽：算力、带宽、功耗都受限，且不少 NPU
只支持整数。量化通用原理见
[量化总览](0312_MO_Quantization.md)、[Quantization
Basics](0699_MO_Quantization_Basics.md)；本文聚焦端侧场景下的实践与精度保持。

## 端侧为什么必须量化

| 收益   | 说明                                                              |
| ---- | --------------------------------------------------------------- |
| 模型体积 | INT8 约为 FP32 的 1/4，INT4 约 1/8，便于放入有限存储与内存                       |
| 速度   | 整数乘加比浮点更快；NPU 的峰值算力主要给 INT8                                     |
| 功耗   | 访存与计算能耗显著下降，见 [边缘功耗约束](1752_Hardware_Edge_PowerBudget.md)       |
| 兼容性  | 许多 NPU / DSP / MCU 只支持整数运算，见 [手机 NPU](1753_Tools_Mobile_NPU.md) |

表中四点即端侧量化的动机。

## 量化公式（仿射量化）

$$ q=\\mathrm{clip}\\Big(\\mathrm{round}\\big(\\tfrac{x}{s}\\big)+z,\\
q\_{min},\\ q\_{max}\\Big),\\qquad \\hat x=s,(q-z) $$

其中：

  - $x$：浮点值；$q$：整数值（INT8 范围 $\[-128,127\]$ 或 $\[0,255\]$）；$\\hat
    x$：反量化后的近似值
  - $s$：缩放因子（scale）；$z$：零点（zero point），对称量化时 $z=0$
  - $q\_{min},q\_{max}$：整数范围；$\\mathrm{round}$ 与 $\\mathrm{clip}$ 引入量化误差

量化误差来自取整（均匀误差 $\\le s/2$）与截断（离群值被裁剪）。动态范围越大、位宽越低，$s$ 越大，误差越大。

## 两条路线：PTQ 与 QAT

| 路线                                              | 做法                              | 精度                       | 成本      |
| ----------------------------------------------- | ------------------------------- | ------------------------ | ------- |
| PTQ（训练后量化）见 [PTQ](0702_MO_Quantization_PTQ.md)  | 用少量校准数据统计激活范围，确定 $s,z$          | INT8 通常损失 \< 1%，对敏感网络损失大 | 低，不需要训练 |
| QAT（量化感知训练）见 [QAT](0703_MO_Quantization_QAT.md) | 训练中插入伪量化节点，用直通估计器（STE）让网络适应量化误差 | 接近 FP32，INT8 以下尤其有益      | 需要训练与数据 |

表中的校准方法见 [Calibration](0701_MO_Quantization_Calibration.md)。

## 端侧常见的精度问题与对策

| 问题         | 原因                                                       | 对策                                                                                  |
| ---------- | -------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| 精度大幅下降     | 某些层激活范围大/有离群值（如 Transformer 的 LayerNorm 前后、SiLU 输出、深度卷积） | 逐层分析敏感度，敏感层保持 FP16（混合精度，见 [MixedPrecision](0705_MO_Quantization_MixedPrecision.md)） |
| 深度卷积掉点严重   | 各通道权重值域差异大，逐层（per-tensor）量化 scale 被少数通道主导                | 权重使用逐通道（per-channel）量化；跨层均衡（CLE）；对 MobileNet 类网络尤其重要                                |
| 校准数据不具代表性  | 校准集与线上分布不同                                               | 用 100–500 张真实场景图，覆盖光照与目标类型                                                          |
| 后处理不稳      | 输出头（框回归、置信度）对量化误差敏感                                      | 输出层保留高精度，或对输出单独校准；NMS 等后处理放在 CPU 的 FP32                                             |
| BN 融合后范围变化 | BN 折叠进卷积后权重范围放大                                          | 先折叠 BN 再量化；QAT 时模拟折叠                                                                |
| 激活函数       | 无界激活（SiLU、GELU）范围大                                       | 替换为 ReLU6 / Hardswish，限制范围，对量化友好                                                    |
| 比特宽度过低     | INT4/INT2 误差大                                            | 使用 QAT、分组量化（group-wise）、学习型 scale（LSQ）                                              |

表中是端侧量化最常见的精度问题及对策。

### 校准算法

  - MinMax：用最大最小值，易受离群值影响；
  - 百分位（如 99.99%）：裁剪离群点；
  - 熵 / KL 散度：选择使量化前后分布 KL 散度最小的阈值，TensorRT 默认；
  - MSE：最小化量化前后的均方误差；
  - AdaRound / BRECQ：优化取整方向，PTQ 精度接近 QAT。

## 工具链

| 工具                                 | 适用                                                       |
| ---------------------------------- | -------------------------------------------------------- |
| TFLite（Full Integer Quantization）  | Android / 微控制器，`representative_dataset` 校准               |
| PyTorch（FX / `torch.ao`）、`torchao` | 导出到 ExecuTorch / 部署                                      |
| ONNX Runtime 量化                    | 导出 QDQ / QOperator 格式，对接各 EP                             |
| OpenVINO NNCF                      | 见 [NNCF](0451_Tools_OV_NNCF.md)，面向 Intel CPU/GPU/NPU     |
| 厂商工具                               | Qualcomm AIMET/QNN、MediaTek NeuroPilot、Apple coremltools |

示例（TFLite 全整型量化）：

``` python
import tensorflow as tf
conv = tf.lite.TFLiteConverter.from_saved_model("saved_model")
conv.optimizations = [tf.lite.Optimize.DEFAULT]
conv.representative_dataset = lambda: ((np.expand_dims(x, 0).astype("float32"),) for x in calib_imgs)
conv.target_spec.supported_ops = [tf.lite.OpsSet.TFLITE_BUILTINS_INT8]
conv.inference_input_type = conv.inference_output_type = tf.int8
open("model_int8.tflite", "wb").write(conv.convert())
```

## 评估流程

1.  建立 FP32 基线（任务指标，如 mAP）；
2.  PTQ（MinMax / KL）→ 测指标；
3.  掉点超过容忍度（如 1%）：逐层敏感度分析，找到敏感层设为 FP16，或换校准方法；
4.  仍不行：QAT 微调若干 epoch（学习率取原来的 1/10–1/100）；
5.  在真机上测速度/功耗/精度；注意模拟量化（fake quant）精度与真机整数内核可能略有差异；
6.  最终以部署硬件上的下游指标为准，见 [验收指标](1720_x_Industrial_Acceptance.md)。

## Reference

  - [Jacob et al., Quantization and Training of Neural Networks for
    Efficient Integer-Arithmetic-Only
    Inference](https://arxiv.org/abs/1712.05877)
  - [Nagel et al., A White Paper on Neural Network
    Quantization](https://arxiv.org/abs/2106.08295)
  - [TensorFlow Lite - Post-training
    quantization](https://www.tensorflow.org/lite/performance/post_training_quantization)
  - [Nagel et al., Up or Down? Adaptive Rounding for Post-Training
    Quantization (AdaRound)](https://arxiv.org/abs/2004.10568)
