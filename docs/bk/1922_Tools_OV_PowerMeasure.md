-----

| Title     | Tools OV PowerMeasure                                  |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T10:54:05Z`                                 |
| Updated @ | `2026-12-09T10:54:05Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1922) |

-----

# 功耗与能效测量

边缘与笔记本场景关心能效：每焦耳能完成多少推理。能效 = 吞吐 / 功耗。

## 定义

$$\\eta = \\frac{\\text{throughput (inferences/s)}}{P \\text{ (W)}}$$

其中 $\\eta$ 是能效（每瓦每秒的推理数，等价于每焦耳的推理数），$P$ 是推理期间的平均功耗。

## 测量方法

| 平台              | 工具                                                                            |
| --------------- | ----------------------------------------------------------------------------- |
| Linux Intel CPU | RAPL 接口：`/sys/class/powercap/intel-rapl*/energy_uj`，或 `turbostat`、`powerstat` |
| Intel GPU       | `intel_gpu_top`、`xpu-smi`（独立显卡）                                               |
| NPU             | 平台提供的功耗读数或外部功率计                                                               |
| 整机              | 外部功率计，最接近真实                                                                   |

表说明：软件读数多只覆盖封装功耗；整机能耗需要外部仪器。

## 步骤

1.  记录空闲功耗，作为基线。
2.  用 [benchmark\_app](0937_Tools_OV_BenchmarkApp.md) 固定时长跑稳态负载。
3.  同时采集功耗，计算平均值，扣除基线（视需要）。
4.  在不同设备（CPU、GPU、NPU）重复，比较 $\\eta$。

## 提示

  - NPU 的优势常体现在能效而不是峰值性能，见 [NPU 设备详解](1881_Tools_OV_NPUDevice.md)。
  - 控制散热与电源模式，笔记本在电池与接电状态下差异很大。
  - 对比必须在同一精度、同一模型下，方法见 [基准与对比方法](0938_Tools_OV_Benchmark.md)。

## Reference

  - [Linux powercap
    接口](https://www.kernel.org/doc/html/latest/power/powercap/powercap.html)
