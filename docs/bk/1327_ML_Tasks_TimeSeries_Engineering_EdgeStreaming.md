-----

| Title     | ML Tasks TimeSeries Engineering EdgeStreaming          |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-03T04:26:03Z`                                 |
| Updated @ | `2026-12-03T04:26:03Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1327) |

-----

# 边缘端与流式推理

很多时序场景的数据**产生在设备端**：工业传感器、可穿戴设备、车载、基站、IoT
网关。把数据全部上传云端再预测，会遇到**延迟、带宽、隐私、断网**问题。**边缘推理**让模型直接跑在资源受限的设备上；**流式推理**则要求模型**逐个样本（或小批量）连续处理**，维持低延迟与常数内存。本文讨论边缘/流式部署的约束、模型选择与优化。服务器端见
[OpenVINO 部署时序模型](1325_ML_Tasks_TimeSeries_Engineering_OpenVINO.md)，批处理见
[批量预测与在线更新](1326_ML_Tasks_TimeSeries_Engineering_BatchOnline.md)。

## 约束与目标

| 约束        | 说明                             |
| --------- | ------------------------------ |
| **算力/内存** | MCU（KB\~MB 内存）、ARM CPU、低功耗 NPU |
| **延迟**    | 毫秒级响应（实时控制、报警）                 |
| **功耗**    | 电池供电，推理能耗是关键指标                 |
| **连续运行**  | 7×24，内存不增长、无泄漏                 |
| **离线**    | 断网仍能工作                         |
| **隐私**    | 数据不出设备                         |
| **模型更新**  | OTA 下发新模型，需要版本管理与回滚            |

## 流式推理的基本形态

``` mermaid
flowchart LR
    S["传感器 逐点到达"] --> B["环形缓冲 最近 L 个点"]
    B --> P["预处理 归一化 特征"]
    P --> M["模型 小窗口 或 递归状态"]
    M --> O["输出 预测 或 异常分数"]
    O --> A["本地动作 告警 控制 上传摘要"]
```

图中：数据逐点进入环形缓冲，预处理后喂模型，输出触发本地动作。结论：**窗口缓冲与状态**是流式推理的核心，应控制其大小与更新开销。

| 模型形态                       | 每步成本            | 状态         | 适合                                                                          |
| -------------------------- | --------------- | ---------- | --------------------------------------------------------------------------- |
| **滑窗 + 前馈模型**（线性/MLP/GBDT） | 每步重算窗口 $O(L)$   | 窗口缓冲       | 简单、可预测延迟                                                                    |
| **递归模型（RNN/GRU）**          | $O(d^2)$ **常数** | 隐状态 $O(d)$ | 长依赖、小状态                                                                     |
| **因果 CNN/TCN**             | 增量计算：缓存每层最近输出   | 每层缓冲       | 可并行，见 [因果卷积与膨胀卷积](1267_ML_Tasks_TimeSeries_Deep_CausalDilated.md)           |
| **状态空间 SSM**               | $O(dN)$ **常数**  | 状态 $O(dN)$ | 超长序列，见 [S5 与 LRU](1284_ML_Tasks_TimeSeries_Deep_S5LRU.md)                   |
| **指数平滑 / 卡尔曼 / 控制图**       | $O(1)$          | 几个标量       | 最轻量，见 [控制图 3σ CUSUM EWMA](1299_ML_Tasks_TimeSeries_Anomaly_ControlChart.md) |
| **Transformer**            | KV 缓存 $O(L)$    | 随长度增长      | 通常过重，需 patch 化与小模型                                                          |

## 模型压缩与优化

| 技术           | 说明                                     | 注意                                                          |
| ------------ | -------------------------------------- | ----------------------------------------------------------- |
| **选小模型**     | 线性、DLinear、TTM（百万参数级）、小 TCN            | 往往足够，见 [岭回归与 SVR](1259_ML_Tasks_TimeSeries_ML_RidgeSVR.md)  |
| **量化**       | INT8/INT4，减小体积 4\~8 倍并加速               | 校准数据要有代表性；验证业务指标，见 [PTQ 训练后量化](0702_MO_Quantization_PTQ.md) |
| **剪枝/稀疏**    | 去掉小权重                                  | 需硬件稀疏支持才加速                                                  |
| **知识蒸馏**     | 大模型教小模型                                | 见 [小数据与过拟合](1273_ML_Tasks_TimeSeries_Deep_SmallData.md)     |
| **算子融合/编译**  | ONNX Runtime、TFLite Micro、TVM、OpenVINO | 针对目标硬件                                                      |
| **定点运算**     | MCU 无浮点单元                              | 手工缩放，注意溢出                                                   |
| **特征简化**     | 用少量统计特征 + 轻量模型（GBDT 导出 C 代码）           | 比深度模型更省                                                     |
| **降采样/事件触发** | 仅在值显著变化时推理                             | 降低能耗                                                        |

量化的误差分析：对均匀量化，步长
$\\Delta=\\dfrac{x\_{\\max}-x\_{\\min}}{2^{b}-1}$，舍入噪声方差约为：

$$ \\sigma\_q^{2}\\approx\\frac{\\Delta^{2}}{12} $$

其中 $b$ 为位宽，$x\_{\\max},x\_{\\min}$ 为量化范围；位宽每减 1 位，$\\Delta$ 加倍，噪声方差增 4
倍。时序数据**动态范围大、含尖峰**时，量化范围若被尖峰撑大，会使正常区间分辨率变差——需做**异常值裁剪**或分通道量化。

## 流式的工程细节

| 事项          | 做法                                                                                     |
| ----------- | -------------------------------------------------------------------------------------- |
| **缓冲**      | 固定大小环形缓冲，避免内存增长；对多变量按通道                                                                |
| **采样不均/缺失** | 插补或标记掩码，见 [缺失值与不规则采样](1224_ML_Tasks_TimeSeries_Data_Missing.md)；SSM 的 $\\Delta$ 可随间隔变化 |
| **在线归一化**   | 用滑动均值方差（Welford 算法）或 RevIN；统计量冻结还是在线更新要明确                                              |
| **冷启动**     | 缓冲未满时用降级策略（统计基线）                                                                       |
| **时钟与对齐**   | 多传感器时间戳对齐                                                                              |
| **预测延迟预算**  | 采样周期内必须完成推理，留出余量                                                                       |
| **看门狗与回退**  | 推理失败回退到简单规则（阈值/控制图）                                                                    |
| **OTA 更新**  | 模型版本、签名、灰度、回滚                                                                          |
| **数据回传**    | 只上传摘要/异常片段，节省带宽，保护隐私                                                                   |
| **漂移监控**    | 设备端统计输入分布，必要时请求重训，见 [概念漂移与再训练策略](1329_ML_Tasks_TimeSeries_Engineering_Drift.md)        |

在线均值方差（Welford）：

$$ \\mu\_t=\\mu\_{t-1}+\\frac{x\_t-\\mu\_{t-1}}{t},\\qquad
M\_{2,t}=M\_{2,t-1}+(x\_t-\\mu\_{t-1})(x\_t-\\mu\_t),\\qquad
\\sigma\_t^2=\\frac{M\_{2,t}}{t-1} $$

其中 $\\mu\_t$ 为到 $t$ 的均值，$M\_2$ 为离差平方累计量，$\\sigma\_t^2$ 为样本方差；一次遍历、$O(1)$
内存，数值稳定，适合设备端。

## 代码

``` python
import numpy as np
from collections import deque

class StreamingForecaster:
    def __init__(self, session, L=96, n_vars=1):
        self.buf = deque(maxlen=L); self.L = L; self.s = session      # session: onnxruntime / openvino 推理会话
        self.n, self.mean, self.m2 = 0, 0.0, 0.0                       # Welford 状态
    def _update_stats(self, x):
        self.n += 1; d = x - self.mean; self.mean += d / self.n; self.m2 += d * (x - self.mean)
    def push(self, x):
        self._update_stats(x); self.buf.append(x)
        if len(self.buf) < self.L: return None                         # 冷启动：缓冲未满
        win = np.asarray(self.buf, np.float32)
        mu, sd = win.mean(), win.std() + 1e-6                          # 实例归一化
        y = self.s.run(None, {"x": ((win - mu) / sd)[None, :, None]})[0][0, :, 0]
        return y * sd + mu

# ONNX Runtime 在 ARM 上：ort.InferenceSession("m_int8.onnx", providers=["CPUExecutionProvider"])
# MCU：用 TFLite Micro / CMSIS-NN，模型转 C 数组
```

## 实务建议

1.  先问"**真的需要深度模型吗**"：边缘端常用**指数平滑、控制图、线性/GBDT**足矣；
2.  先量**延迟/内存/能耗**预算，再选模型，见 [复杂度对比 RNN CNN 注意力
    SSM](1272_ML_Tasks_TimeSeries_Deep_Complexity.md)；
3.  流式推理用**递归/因果结构**，避免每步重算整个窗口；
4.  部署前在**目标硬件**上实测并验证精度回归，见 [OpenVINO
    部署时序模型](1325_ML_Tasks_TimeSeries_Engineering_OpenVINO.md)；
5.  设备端只做**推理**，训练与重训在云端；
6.  做好**降级、回退与监控**，见
    [预测监控与回溯评估](1330_ML_Tasks_TimeSeries_Engineering_Monitoring.md)。

## Reference

  - [David et al., TensorFlow Lite Micro: Embedded Machine Learning on
    TinyML Systems (MLSys 2021,
    arXiv 2010.08678)](https://arxiv.org/abs/2010.08678)
  - [Ekambaram et al., Tiny Time Mixers (NeurIPS 2024,
    arXiv 2401.03955)](https://arxiv.org/abs/2401.03955)
  - [Welford, Note on a method for calculating corrected sums of squares
    and products
    (Technometrics, 1962)](https://doi.org/10.1080/00401706.1962.10490022)
  - [ONNX Runtime](https://onnxruntime.ai/)
