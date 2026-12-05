---
Title | ML Tasks TimeSeries Deep xLSTM
-- | --
Created @ | `2026-12-05T04:45:18Z`
Updated @| `2026-12-05T04:45:18Z`
Labels | ``
Edit @| [here](https://github.com/junxnone/aiwiki/issues/1455)

---
# xLSTM 与时序

**xLSTM**（Extended LSTM）是 LSTM 原作者团队在 2024 年提出的改进：用**指数门控**与**归一化稳定化**解决 LSTM 无法修正存储决策的问题，并给出两种单元：**sLSTM**（标量记忆、记忆混合）与 **mLSTM**（矩阵记忆、可并行）。它作为"线性复杂度的循环架构"与 Mamba、RWKV 一同回归时序领域，见 [LM 前沿 Mamba](1169_LM_Frontier_Mamba.md)、[RWKV 与线性 RNN 预测](1476_ML_Tasks_TimeSeries_Deep_RWKVLinearRNN.md)。

## 两种单元

| 单元 | 记忆 | 特点 |
| -- | -- | -- |
| sLSTM | 标量，多头，有记忆混合 | 指数输入门，保留循环依赖，难并行 |
| mLSTM | 矩阵 $C_t\in\mathbb{R}^{d\times d}$，无记忆混合 | 键值存储式更新，可并行训练 |

mLSTM 的核心更新：

$$
C_t=f_t\,C_{t-1}+i_t\,v_t k_t^{\top},\qquad
n_t=f_t\,n_{t-1}+i_t\,k_t,\qquad
h_t=o_t\odot\frac{C_t\,q_t}{\max\{|n_t^{\top}q_t|,1\}}
$$

其中：

- $C_t$：矩阵记忆；$k_t,v_t,q_t$：键、值、查询（类似注意力）
- $i_t,f_t$：**指数**输入门与遗忘门，使网络能"覆盖"旧存储；$n_t$：归一化状态，保证数值稳定
- $o_t$：输出门；分母是归一化项，避免输出爆炸

## 在时序上的尝试

| 工作 | 思路 |
| -- | -- |
| xLSTMTime | 把 xLSTM 用于长期预测，配合分解与归一化 |
| P-sLSTM | patch 化 + sLSTM，通道独立 |
| xLSTM-Mixer | xLSTM 与 mixing 结构结合 |
| 基础模型 | TiRex 使用 xLSTM 做上下文内学习，见 [TiRex](0681_ML_Tasks_TimeSeries_Foundation_TiRex.md) |

经验是：**经过 patch 化与归一化，现代循环网络可以与 Transformer 竞争**，但提升需要在相同协议下验证，见 [LSTM 与 GRU 基线](1277_ML_Tasks_TimeSeries_Deep_LSTMGRU.md)。

## Reference

- Beck et al., *xLSTM: Extended Long Short-Term Memory*, NeurIPS 2024
- Alharthi & Mahmood, *xLSTMTime: Long-term Time Series Forecasting With xLSTM*, 2024
- Kong et al., *Unlocking the Power of LSTM for Long Term Time Series Forecasting (P-sLSTM)*, AAAI 2025

