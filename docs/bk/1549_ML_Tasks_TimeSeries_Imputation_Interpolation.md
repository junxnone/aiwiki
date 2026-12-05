-----

| Title     | ML Tasks TimeSeries Imputation Interpolation           |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-05T05:10:37Z`                                 |
| Updated @ | `2026-12-05T05:10:37Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1549) |

-----

# 线性与样条插值

最基础的缺失处理是**插值**：用已观测点构造一条曲线，在缺失处取值。它**不需要训练、速度极快、可解释**，在**短缺口、平滑信号**上往往已经足够好，是任何插补研究必须比较的基线。常见方法有**前向填充、线性插值、样条插值、Akima/PCHIP
单调插值**。

## 常用方法

| 方法                 | 做法                      | 优点                                                    | 缺点             |
| ------------------ | ----------------------- | ----------------------------------------------------- | -------------- |
| 前向/后向填充（LOCF/NOCB） | 沿用最近的观测值                | 不引入新信息，适合阶跃型信号                                        | 低估变化，缺口长时失真    |
| 线性插值               | 相邻观测点连线                 | 简单稳健                                                  | 在曲率大处产生折线误差    |
| 三次样条               | 分段三次多项式，一阶二阶导连续         | 平滑                                                    | 长缺口可能**振荡/过冲** |
| PCHIP / Akima      | 保形（单调）插值                | 避免过冲                                                  | 平滑性稍弱          |
| 季节性插值              | 用前后周期同相位值（或 STL 分解后分别插） | 适合强周期序列，见 [STL](1230_ML_Tasks_TimeSeries_Data_STL.md) | 依赖周期稳定         |

## 公式

线性插值与三次样条（缺口位置 $t\\in\[t\_i,t\_{i+1}\]$）：

$$ \\hat x(t)=x\_i+\\frac{t-t\_i}{t\_{i+1}-t\_i},(x\_{i+1}-x\_i),\\qquad
S\_i(t)=a\_i+b\_i(t-t\_i)+c\_i(t-t\_i)^2+d\_i(t-t\_i)^3 $$

其中：

  - $t\_i,t\_{i+1}$：缺口两端最近的观测时刻；$x\_i,x\_{i+1}$：对应观测值
  - $S\_i(t)$：第 $i$ 段三次多项式，系数 $a\_i,b\_i,c\_i,d\_i$
    由"过所有观测点且一阶二阶导连续"的条件求得（常用自然边界条件）
  - 线性插值是线性段的特例；样条的平滑性来自导数连续

## 适用范围与风险

1.  **缺口长度**：缺口只有 1
    到几个点时插值很好；缺口很长时它只会画一条平滑曲线，**抹掉真实的波动与周期**——应改用基于模型的插补，见
    [卡尔曼平滑插补](1550_ML_Tasks_TimeSeries_Imputation_KalmanSmoothing.md)、[SAITS](1554_ML_Tasks_TimeSeries_Imputation_SAITS.md)。
2.  **方向性**：前向填充**只用过去信息**，可用于在线场景；其余方法使用**未来观测**，用于预测的训练/回测会造成**前视泄漏**，见
    [数据泄漏](1227_ML_Tasks_TimeSeries_Data_Leakage.md)。
3.  **不规则采样**：先用线性插值重采样到规则网格，是常见但有信息损失的做法，见
    [重采样与对齐](1223_ML_Tasks_TimeSeries_Data_Resampling.md)。
4.  **方差低估**：任何确定性插值都会降低序列的方差与自相关结构；对需要统计性质的任务，用
    [多重插补](1552_ML_Tasks_TimeSeries_Imputation_EMMultipleImputation.md)。

## 工具

Pandas：`Series.interpolate(method="linear" | "cubic" | "pchip" | "akima"
| "time")`；其中 `method="time"` 按真实时间间隔做线性插值，适合不规则采样。见 [Pandas
Series](https://junxnone.github.io/xwiki/#/0184_Pandas_Series)。

## Reference

  - de Boor, *A Practical Guide to Splines*, Springer, 1978
  - Fritsch & Carlson, *Monotone Piecewise Cubic Interpolation*, SIAM
    Journal on Numerical Analysis, 1980
  - Akima, *A new method of interpolation and smooth curve fitting based
    on local procedures*, JACM, 1970
