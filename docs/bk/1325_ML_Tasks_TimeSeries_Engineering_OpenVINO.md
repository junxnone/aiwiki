-----

| Title     | ML Tasks TimeSeries Engineering OpenVINO               |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-03T04:25:52Z`                                 |
| Updated @ | `2026-12-03T04:25:52Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1325) |

-----

# OpenVINO 部署时序模型

训练好的时序模型（PatchTST、N-HiTS、LSTM、TCN、基础模型 Chronos/TimesFM
等）要上线，需要在**目标硬件**（Intel
CPU、集成显卡、NPU，或边缘设备）上**低延迟、高吞吐**地推理。**OpenVINO**
是 Intel 的推理优化工具链：把 PyTorch/ONNX 模型转换为 **IR 中间表示**，在 CPU/GPU/NPU
上做图优化、量化与异步批量推理。相比直接用 PyTorch eager，时序模型在 CPU
上常有**数倍加速**，且部署体积小、无需训练框架。导出基础见 [PyTorch
模型导出](0600_Tools_Pytorch_Export.md)，量化见 [PTQ
训练后量化](0702_MO_Quantization_PTQ.md)、[量化概述](0312_MO_Quantization.md)。

## 部署流程

``` mermaid
flowchart LR
    A["PyTorch 时序模型"] --> B["导出 ONNX 或 ov.convert_model"]
    B --> C["OpenVINO IR xml 与 bin"]
    C --> D["优化 精度 FP16 INT8 NNCF 量化"]
    D --> E["compile_model 设备 CPU GPU NPU"]
    E --> F["推理 同步 异步 批量"]
    F --> G["精度回归 与 延迟 吞吐验证"]
```

图中：从 PyTorch 到
IR，经可选量化后编译到目标设备推理，并做精度与性能验证。结论：**部署前后必须做数值一致性与回测指标验证**，而不仅是看延迟。

## 导出与转换

时序模型适合导出的特点：**输入形状固定**（回看长度 × 变量数）、算子以线性层/卷积/注意力为主。

``` python
import torch, openvino as ov

model.eval()
example = torch.randn(1, 96, 7)                              # (batch, seq_len, n_vars)

# 方式 1：直接转换 PyTorch 模型
ov_model = ov.convert_model(model, example_input=example)
ov.save_model(ov_model, "forecaster.xml", compress_to_fp16=True)

# 方式 2：先导出 ONNX（便于跨框架），再转换
torch.onnx.export(model, example, "forecaster.onnx", opset_version=17,
                  input_names=["x"], output_names=["y"], dynamic_axes={"x": {0: "batch"}, "y": {0: "batch"}})
ov_model = ov.convert_model("forecaster.onnx")
```

| 注意事项         | 说明                                                                                              |
| ------------ | ----------------------------------------------------------------------------------------------- |
| **动态形状**     | 批量大小可设为动态；序列长度尽量固定，动态长度会影响优化                                                                    |
| **数据依赖的控制流** | 自回归解码中的 `for/while` 与采样，导出为静态图较难：把"单步预测"导出，循环放在应用层，或展开固定步数                                      |
| **归一化**      | RevIN 等实例归一化在模型内，一并导出；外部归一化需在预处理中**保持一致**，见 [归一化 RevIN](1229_ML_Tasks_TimeSeries_Data_RevIN.md) |
| **不支持算子**    | 少数自定义算子（FFT、自定义注意力）需替换或用自定义扩展；先查转换日志                                                            |
| **随机采样**     | 概率预测的采样放在应用层（或用固定分位数头），见 [分位数损失与概率输出头](1268_ML_Tasks_TimeSeries_Deep_ProbabilisticHead.md)      |
| **精度**       | 默认可压缩为 FP16；检查数值差异                                                                              |

## 推理

``` python
import numpy as np, openvino as ov

core = ov.Core()
compiled = core.compile_model("forecaster.xml", device_name="CPU",
                              config={"PERFORMANCE_HINT": "LATENCY"})     # 低延迟；批量吞吐用 THROUGHPUT
req = compiled.create_infer_request()
x = np.random.randn(1, 96, 7).astype(np.float32)
y = req.infer({0: x})[compiled.output(0)]

# 吞吐优先：异步队列
queue = ov.AsyncInferQueue(compiled, jobs=4)
results = {}
def cb(request, idx): results[idx] = request.get_output_tensor().data.copy()
queue.set_callback(cb)
for i, batch in enumerate(batches):
    queue.start_async({0: batch}, userdata=i)
queue.wait_all()
```

| 性能提示                  | 说明                                                                                    |
| --------------------- | ------------------------------------------------------------------------------------- |
| **PERFORMANCE\_HINT** | `LATENCY` 单请求最低延迟；`THROUGHPUT` 多流并行，批量预测                                              |
| **批处理**               | 多序列拼成一个 batch，摊薄开销，见 [批量预测与在线更新](1326_ML_Tasks_TimeSeries_Engineering_BatchOnline.md) |
| **线程/流**              | `INFERENCE_NUM_THREADS`、`NUM_STREAMS`                                                 |
| **自动设备**              | `AUTO`/`HETERO` 选择 CPU/GPU/NPU                                                        |
| **模型缓存**              | `CACHE_DIR` 缓存编译结果，加速冷启动                                                              |

## 量化（NNCF）

对 CPU 部署，**INT8 训练后量化**可进一步加速并减小体积：

$$ q=\\text{clip}\\Bigl(\\text{round}\\Bigl(\\frac{x}{s}\\Bigr)+z,\\
q\_{\\min},\\ q\_{\\max}\\Bigr),\\qquad \\hat x=s,(q-z) $$

其中 $x$ 为浮点值，$s$ 为缩放因子（scale），$z$ 为零点（zero point），$q$
为整数；$q\_{\\min},q\_{\\max}$ 为 INT8 范围。**校准数据**用来估计各层激活的范围以确定
$s,z$。

``` python
import nncf

calib = nncf.Dataset(calib_loader, transform_fn=lambda b: b[0].numpy())     # 用若干代表性窗口
q_model = nncf.quantize(ov_model, calib, preset=nncf.QuantizationPreset.MIXED)
ov.save_model(q_model, "forecaster_int8.xml")
# 精度回归：对比量化前后在回测集上的 MASE/WQL；若下降过大，用 nncf.quantize_with_accuracy_control
```

量化风险：时序模型输出对**数值精度较敏感**（尤其是预测水平大、归一化后微小差异被还原放大时）；线性层与注意力的量化对**尖峰/异常值**敏感。务必在**业务指标**上验证，而不仅是逐点误差。参见
[PTQ 训练后量化](0702_MO_Quantization_PTQ.md)。

## 验证清单

| 项         | 做法                                                                                              |
| --------- | ----------------------------------------------------------------------------------------------- |
| **数值一致性** | 同一批输入，比较 PyTorch 与 OpenVINO 输出，最大/平均绝对差（FP32 应 $\<10^{-4}$，FP16/INT8 看业务阈值）                     |
| **回测指标**  | 在滚动起点回测集上比较 MASE/WQL，见 [滚动起点回测 expanding rolling](1314_ML_Tasks_TimeSeries_Eval_Backtesting.md) |
| **延迟与吞吐** | 在目标硬件上实测 p50/p95/p99，见下                                                                         |
| **内存**    | 峰值内存、模型体积                                                                                       |
| **边界输入**  | 缺失、极端值、全零序列                                                                                     |
| **回退**    | 保留 PyTorch/统计基线路径                                                                               |

基准测试可用官方工具：

``` bash
benchmark_app -m forecaster.xml -d CPU -hint latency -shape "x[1,96,7]" -t 20
benchmark_app -m forecaster_int8.xml -d CPU -hint throughput -shape "x[64,96,7]" -t 20
```

## 基础模型的部署

Chronos、TimesFM 等 Transformer 类基础模型的特点：**体积较大、自回归采样**。OpenVINO 的做法：

| 项  | 说明                                                                                     |
| -- | -------------------------------------------------------------------------------------- |
| 导出 | 编码器/解码器分别导出，或用 `optimum-intel`（`OVModelForSeq2SeqLM` 一类封装）处理 T5 类                      |
| 量化 | 权重压缩（INT8/INT4）降低体积与带宽                                                                 |
| 采样 | 解码循环在应用层，使用 KV 缓存                                                                      |
| 成本 | 对比小模型/统计基线的精度-成本，见 [基础模型选型与部署成本](1298_ML_Tasks_TimeSeries_Foundation_SelectionCost.md) |

## 实务建议

1.  小模型（线性、MLP、小型 patch Transformer）在 CPU 上用 OpenVINO FP16/INT8
    往往足够快，**不需要 GPU**；
2.  保持\*\*前后处理（归一化、窗口构造、反归一化）\*\*在服务中与训练一致；
3.  批量预测用吞吐模式，在线预测用延迟模式，见
    [批量预测与在线更新](1326_ML_Tasks_TimeSeries_Engineering_BatchOnline.md)；
4.  边缘端场景见
    [边缘端与流式推理](1327_ML_Tasks_TimeSeries_Engineering_EdgeStreaming.md)；
5.  版本化模型与特征管道，见
    [特征管道与特征存储](1328_ML_Tasks_TimeSeries_Engineering_FeatureStore.md)；
6.  上线后监控漂移与精度，见
    [预测监控与回溯评估](1330_ML_Tasks_TimeSeries_Engineering_Monitoring.md)。

## Reference

  - [OpenVINO 文档](https://docs.openvino.ai/)
  - [NNCF - Neural Network Compression
    Framework](https://github.com/openvinotoolkit/nncf)
  - [Optimum Intel](https://huggingface.co/docs/optimum/intel/index)
  - [Jacob et al., Quantization and Training of Neural Networks for
    Efficient Integer-Arithmetic-Only Inference (CVPR 2018,
    arXiv 1712.05877)](https://arxiv.org/abs/1712.05877)
