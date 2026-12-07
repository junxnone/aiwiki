---
Title | Hardware Edge PowerBudget
-- | --
Created @ | `2026-12-07T14:48:30Z`
Updated @| `2026-12-07T15:02:08Z`
Labels | ``
Edit @| [here](https://github.com/junxnone/aiwiki/issues/1752)

---
# 边缘设备功耗约束

边缘 AI 设备（摄像头、网关、机器人、车载盒子）常受功耗、散热和供电限制。算力指标再高，超出功耗/散热预算就会降频甚至宕机。部署时必须把功耗当作一等约束来设计。硬件背景见 [硬件 RoadMap](https://junxnone.github.io/xwiki/#/0339_Hardware_RoadMap)。

## 为什么功耗是硬约束

| 约束 | 来源 |
|---|---|
| 供电 | PoE（802.3af 约 12.95 W、at 约 25.5 W、bt 最高约 71 W 受电端）、电池、车载 12/24 V、太阳能 |
| 散热 | 无风扇密闭外壳、IP 防护等级、环境温度（户外 -20～60 ℃）限制散热能力 |
| 成本与寿命 | 高功耗需要更大散热器、电源；高温缩短电子元件寿命 |
| 续航 | 电池设备的连续工作时间 $=$ 电池容量 / 平均功耗 |

表中几项共同决定可用的持续功耗上限，称为热设计功耗预算（TDP / sustained power）。

## 功耗模型

数字电路的动态功耗：

$$
P_{dyn}=\alpha\,C\,V^2 f,\qquad P_{total}=P_{dyn}+P_{static}
$$

其中：

- $\alpha$：开关活动因子；$C$：负载电容；$V$：供电电压；$f$：时钟频率
- $P_{static}$：漏电功耗，随温度升高而增加

由于频率提高通常需要同时提高电压，功耗近似随 $f^3$ 增长。因此降低频率与电压（DVFS）可以大幅降低功耗，而性能只线性下降，能效（性能/瓦）反而更高。

能效指标：TOPS/W（每瓦的算力）、FPS/W、每次推理的能量 $E=P\cdot t$（焦耳/帧）。比较设备时用“每帧能量”往往比“峰值 TOPS”更有意义。

## 热与降频

持续负载下芯片温度升高，达到阈值后硬件/驱动自动降频（thermal throttling），性能下降。表现：基准测试前几分钟很快，之后帧率下滑。

应对：

- 以“稳态”（跑 10–30 分钟后）的性能做评测，而不是冷启动的峰值；
- 设计散热：散热片、风扇、导热垫，外壳作为散热体；
- 在设备中监控温度并触发保护策略（降分辨率/降帧率/切换模型）。

## 降低功耗的手段

```mermaid
flowchart TD
    A[降低功耗] --> B[算法/模型层]
    A --> C[系统层]
    A --> D[硬件层]
    B --> B1["更小模型、量化、剪枝、降分辨率、降帧率、跳帧推理"]
    C --> C1["流水线空闲休眠、批处理间歇运行、事件触发"]
    D --> D1["DVFS 与功耗模式、选用更高能效芯片/NPU、关闭未使用外设"]
```

图中：功耗优化分三层——模型/算法、系统、硬件，越靠近算法层收益往往越大。

| 手段 | 说明 |
|---|---|
| 模型压缩 | INT8 量化比 FP32 能耗约降到 1/4 到 1/10（访存与计算都减少），见 [量化总览](0312_MO_Quantization.md)、[端侧量化](1754_MO_Quantization_Edge.md)、[剪枝](1748_MO_Pruning_CNN.md) |
| 降低输入 | 降低分辨率和帧率；感兴趣区域（ROI）裁剪；运动触发再检测（见 [运动侦测](0243_ML_Tasks_MD.md)） |
| 隔帧推理 | 每 N 帧检测一次，其余帧用跟踪器预测（见 [多目标跟踪](1703_ML_Tasks_Image_Tracking_SORT.md)） |
| 级联 | 先用极轻的模型/传感器触发，再唤醒大模型 |
| 专用加速器 | NPU / DLA 的能效通常比 GPU/CPU 高数倍，见 [手机 NPU](1753_Tools_Mobile_NPU.md) |
| 功耗模式 | 设备提供的功耗档位（如 Jetson `nvpmodel`，见 [Jetson](1751_Tools_Jetson_TensorRT.md)；Intel 的 TDP 设定 / 能效核）限制频率与核数 |
| 减少访存 | 内存访问能耗远高于计算（DRAM 访问约比一次 MAC 高两个数量级），算子融合、片上缓存复用、零拷贝可显著省电 |
| 休眠 | 无任务时进入低功耗态；批量突发处理再休眠（race-to-sleep） |

表中为常用手段，按收益大致从模型层到系统层排列。

## 测量与验证

1. **测什么**：整机功耗（用电源/功率计测输入端）、芯片功耗（板载传感器，如 Jetson `tegrastats`、Intel `powercap`/RAPL）。整机数据更接近真实预算；
2. **怎么测**：空载基线、稳态满载、典型场景三种；记录平均和峰值（电源要满足峰值）；
3. **每帧能量**：$E_{frame}=\dfrac{P_{avg}}{\mathrm{FPS}}$，比较不同模型/精度；
4. **温度**：在目标环境温度（高温箱）下测稳态性能；
5. **电源余量**：峰值功耗应留 20–30% 余量，避免电压跌落导致重启；
6. **精度回归**：每次降功耗手段（量化、降分辨率）后重新验证任务精度，见 [验收指标](1720_x_Industrial_Acceptance.md)。

## 设计示例

电池供电的巡检相机：电池 50 Wh，希望连续工作 24 h，则平均功耗预算 $50/24\approx2.1$ W。方案：待机低功耗 + 运动触发唤醒 + INT8 小模型在 NPU 上隔帧推理，平均功耗落在预算内。

## Reference

- [IEEE 802.3 PoE](https://standards.ieee.org/ieee/802.3bt/6749/)
- [Horowitz, Computing's Energy Problem](https://ieeexplore.ieee.org/document/6757323)
- [NVIDIA Jetson Power Management](https://docs.nvidia.com/jetson/archives/r36.3/DeveloperGuide/SD/PlatformPowerAndPerformance.html)


