---
Title | Tools OV AccPerfTradeoff
-- | --
Created @ | `2026-12-09T10:49:25Z`
Updated @| `2026-12-09T10:49:25Z`
Labels | ``
Edit @| [here](https://github.com/junxnone/aiwiki/issues/1917)

---
# 精度与性能取舍

压缩与优化总是在精度、速度、内存、功耗之间交换。没有通用最优解，要有清晰的目标并用实测数据决策。

## 先定目标

| 场景 | 主要约束 | 倾向 |
|---|---|---|
| 实时交互 | 延迟 | 低延迟模式，较激进的量化 |
| 离线批处理 | 吞吐 | 吞吐模式，大批量，INT8 |
| 端侧设备 | 内存与功耗 | INT4 权重压缩，NPU |
| 质量敏感 | 精度 | FP16 或 INT8，少压缩 |

表说明：先确定约束，再选手段。

## 手段与代价

| 手段 | 收益 | 代价 |
|---|---|---|
| FP32 到 FP16 | 速度、内存 | 极少数模型精度问题，见 [精度提示](1883_Tools_OV_PrecisionHint.md) |
| INT8 量化 | 速度约 1.5 到 3 倍（视硬件） | 校准、可能掉点 |
| INT4 权重压缩 | 内存、带宽 | 精度掉点，需数据感知方法 |
| 剪枝 | 计算量 | 需要重新训练 |

表中收益为典型范围，实际取决于模型与硬件，务必实测。

## 方法

1. 建立基线：FP32 的精度与速度。
2. 逐级尝试：FP16、INT8、INT4，记录每一级的指标。
3. 画出精度与速度的折衷曲线，选择满足约束的最低成本点。
4. 对掉点点位用 [带精度控制的量化](1902_Tools_OV_AccuracyAware.md) 或混合精度修复。

## 工具

- 速度测量见 [基准与对比方法](0938_Tools_OV_Benchmark.md)。
- 精度评估见 [量化精度评估](1901_Tools_OV_QuantEval.md)。
- 其他优化概览见 [OpenVINO 优化](0509_Tools_OV_Optimizations.md)。

## Reference

- [Model Optimization Guide](https://docs.openvino.ai/2025/openvino-workflow/model-optimization.html)

