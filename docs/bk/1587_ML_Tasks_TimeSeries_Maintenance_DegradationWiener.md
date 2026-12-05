-----

| Title     | ML Tasks TimeSeries Maintenance DegradationWiener      |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T05:23:43Z`                                 |
| Updated @ | `2026-12-05T05:23:43Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1587) |

-----

# 退化轨迹与 Wiener 过程

设备的**退化**（磨损、疲劳、腐蚀）是预测性维护的物理基础：某个**健康指标（HI）**随时间逐渐变化，**越过失效阈值**时即发生故障。**Wiener（带漂移的布朗运动）过程**是最常用的随机退化模型：**漂移**表示平均退化速率，**扩散**表示随机波动。基于它可以**解析地**得到**首达时间（即寿命）的分布**，进而给出\*\*剩余寿命（RUL）\*\*的概率预测，见
[RUL 经典模型](1591_ML_Tasks_TimeSeries_Maintenance_RULClassical.md)。

## 模型

$$ X(t)=x\_0+\\mu,t+\\sigma B(t),\\qquad T=\\inf{t:\\ X(t)\\ge\\omega}
$$

其中：

  - $X(t)$：退化量（单调增加为恶化）；$x\_0$：初值；$\\mu\>0$：漂移（平均退化速率）；$\\sigma$：扩散系数；$B(t)$：标准布朗运动
  - $\\omega$：失效阈值；$T$：**首达时间**，即设备寿命
  - 该首达时间服从**逆高斯（Inverse
    Gaussian）分布**：$T\\sim\\mathrm{IG}\\bigl(\\tfrac{\\omega-x\_0}{\\mu},\\
    \\tfrac{(\\omega-x\_0)^2}{\\sigma^2}\\bigr)$，其密度有闭式表达

## 剩余寿命分布

在时刻 $t$ 观测到 $X(t)=x\_t$ 后，由**马尔可夫性**，剩余寿命只取决于当前距阈值的距离 $\\omega-x\_t$：

$$ f\_{\\text{RUL}}(l\\mid
x\_t)=\\frac{\\omega-x\_t}{\\sqrt{2\\pi\\sigma^2l^3}}\\exp\\Bigl{-\\frac{\\bigl(\\omega-x\_t-\\mu
l\\bigr)^2}{2\\sigma^2l}\\Bigr},\\qquad
\\mathbb{E}\[\\mathrm{RUL}\]=\\frac{\\omega-x\_t}{\\mu} $$

其中：

  - $l\>0$：剩余寿命取值；$f\_{\\text{RUL}}$：其概率密度（逆高斯）
  - 期望 RUL 就是"剩余距离 ÷ 平均速率"，而方差随 $\\sigma^2$ 增大，不确定性随之变大
  - 参数 $\\mu,\\sigma^2$ 由**单个设备的历史退化增量**估计，也可用多台设备做**随机效应**（每台设备的 $\\mu$
    不同）

## 扩展

| 扩展          | 说明                                                                                            |
| ----------- | --------------------------------------------------------------------------------------------- |
| 随机效应 Wiener | $\\mu\\sim\\mathcal{N}(\\mu\_0,\\sigma\_\\mu^2)$，刻画设备异质性，随观测在线贝叶斯更新                           |
| 非线性漂移       | $\\mu(t)=\\mu,t^{b}$，对应加速退化                                                                   |
| Gamma 过程    | 退化**严格单调**（增量 ≥ 0），适合磨损、腐蚀                                                                    |
| 带测量噪声（状态空间） | 观测 = 真实退化 + 噪声，用卡尔曼滤波，见 [状态空间与 Kalman 滤波预测](1243_ML_Tasks_TimeSeries_Classical_StateSpace.md) |
| 多 HI / 多阶段  | 退化分为正常期与加速期，见 [健康指标构造](1588_ML_Tasks_TimeSeries_Maintenance_HealthIndicator.md)               |

## 实践

1.  **HI 要单调且相关**：先用
    [健康指标构造](1588_ML_Tasks_TimeSeries_Maintenance_HealthIndicator.md)
    得到好的退化量；原始传感器信号常不适合直接建模。
2.  **阈值 $\\omega$** 来自标准、经验或失效样本，不确定时要做敏感性分析。
3.  **失效样本稀少**：高可靠设备很少失效，需要用加速试验或迁移学习；见 [深度 RUL
    预测](1592_ML_Tasks_TimeSeries_Maintenance_RULDeep.md)。
4.  不确定性要完整保留：用于维护决策，见
    [维护策略与成本优化](1595_ML_Tasks_TimeSeries_Maintenance_MaintenancePolicy.md)、[RUL
    不确定性](1593_ML_Tasks_TimeSeries_Maintenance_RULUncertainty.md)。

## Reference

  - Whitmore, *Estimating degradation by a Wiener diffusion process
    subject to measurement error*, Lifetime Data Analysis, 1995
  - Si, Wang, Hu & Zhou, *Remaining useful life estimation – A review on
    the statistical data driven approaches*, European Journal of
    Operational Research, 2011
  - van Noortwijk, *A survey of the application of gamma processes in
    maintenance*, Reliability Engineering & System Safety, 2009
