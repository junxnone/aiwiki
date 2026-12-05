-----

| Title     | ML Tasks TimeSeries Engineering CostEnergy             |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T05:32:41Z`                                 |
| Updated @ | `2026-12-05T05:32:41Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1615) |

-----

# 成本与能耗核算

选择预测方案不能只看精度，还要看**总拥有成本**：训练与推理的**算力成本、能耗、人力与运维**。基础模型与大型深度模型常常在精度上仅略胜简单方法，却在成本上相差**一到三个数量级**。把成本显式写出来，才能做**精度—成本的权衡**，也才能判断"值不值得"。基础模型选型见
[基础模型选型与部署成本](1298_ML_Tasks_TimeSeries_Foundation_SelectionCost.md)。

## 成本构成

| 成本     | 说明                            |
| ------ | ----------------------------- |
| 训练算力   | GPU/CPU 小时 × 单价；包含超参数搜索与重复实验  |
| 推理算力   | 每次预测的算力 × 调用次数；通常**长期累计远超训练** |
| 数据成本   | 存储、传输、标注、特征计算                 |
| 运维成本   | 监控、重训、故障处理、人员                 |
| 能耗与碳排放 | 电力 × 碳强度，见下                   |
| 机会成本   | 复杂模型的**迭代速度**更慢               |

## 核算公式

推理的**单次预测成本**与总成本：

$$ c\_{\\text{pred}}=\\frac{p\_{\\text{HW}}\\cdot
t\_{\\text{infer}}}{N\_{\\text{batch}}\\cdot u},\\qquad
C\_{\\text{total}}=C\_{\\text{train}}+N\_{\\text{pred}},c\_{\\text{pred}}+C\_{\\text{ops}}
$$

其中：

  - $p\_{\\text{HW}}$：硬件单价（元/小时）；$t\_{\\text{infer}}$：一次批推理耗时；$N\_{\\text{batch}}$：批内序列数；$u\\in(0,1\]$：硬件利用率
  - $N\_{\\text{pred}}$：生命周期内的预测次数；$C\_{\\text{train}}$：训练总成本；$C\_{\\text{ops}}$：运维成本
  - 当 $N\_{\\text{pred}}$ 很大时，**推理成本主导**，应优先优化推理效率，见 [ONNX Runtime 与
    TensorRT](1611_ML_Tasks_TimeSeries_Engineering_ONNXTensorRT.md)

**能耗与排放**：

$$ E=\\int P(t),dt\\ \\approx\\ \\bar P\\cdot t,\\qquad
\\text{CO}\_2\\text{e}=E\\times\\mathrm{PUE}\\times\\mathrm{CI} $$

其中：

  - $\\bar P$：平均功率（W，可用 `nvidia-smi` 或 RAPL 测量）；$t$：运行时间；$E$：能耗（Wh）
  - $\\mathrm{PUE}$：数据中心能效比（含冷却）；$\\mathrm{CI}$：电网碳强度（gCO₂e/kWh）；乘积得到排放

## 精度—成本权衡

比较候选方案时，用**精度提升的边际成本**：

$$
\\text{边际成本}=\\frac{C\_{\\text{B}}-C\_{\\text{A}}}{\\mathrm{Err}*{\\text{A}}-\\mathrm{Err}*{\\text{B}}}\\quad\\text{(每降低
1 单位误差的额外花费)} $$

其中：

  - A 为基线（如季节朴素/ETS），B 为更复杂方案；误差用统一指标（如 MASE），**须经显著性检验**确认差异真实，见
    [显著性检验](1315_ML_Tasks_TimeSeries_Eval_SignificanceTest.md)
  - 若误差降低很小而成本数倍上升，则不值；把误差降低折算为业务价值（库存成本、缺货损失），见 [预测价值
    FVA](1398_ML_Tasks_TimeSeries_Eval_ForecastValueAdded.md)

## 实践

1.  **测量而非估计**：报告**参数量、FLOPs、延迟（P50/P99）、吞吐、峰值显存、能耗**，并说明硬件与批大小。
2.  **对比简单基线的成本**：统计方法在 CPU 上常数毫秒，基础模型可能需要 GPU，见
    [基础模型选型与部署成本](1298_ML_Tasks_TimeSeries_Foundation_SelectionCost.md)。
3.  **降成本手段**：量化、蒸馏、缓存、批处理、降低预测频率、只对"变化大"的序列重新预测，见
    [蒸馏与小型化](1500_ML_Tasks_TimeSeries_Foundation_Distillation.md)、[TinyML
    与 MCU 部署](1612_ML_Tasks_TimeSeries_Engineering_TinyML.md)。
4.  分布式的开销要计入，见 [Spark 与 Ray
    分布式预测](1613_ML_Tasks_TimeSeries_Engineering_SparkRay.md)；云端成本优化的通用方法见
    [云 GPU 与成本优化](1059_LM_Deploy_CostOptimization.md)。

## Reference

  - Strubell, Ganesh & McCallum, *Energy and Policy Considerations for
    Deep Learning in NLP*, ACL 2019
  - Patterson et al., *Carbon Emissions and Large Neural Network
    Training*, 2021
  - Schwartz et al., *Green AI*, Communications of the ACM, 2020
