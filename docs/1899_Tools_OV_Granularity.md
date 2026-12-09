---
Title | Tools OV Granularity
-- | --
Created @ | `2026-12-09T10:48:48Z`
Updated @| `2026-12-09T10:48:48Z`
Labels | ``
Edit @| [here](https://github.com/junxnone/aiwiki/issues/1899)

---
# 量化粒度

粒度指一组数共用一个缩放因子（以及零点）的范围。粒度越细，精度越好，但需要存储的参数更多。

## 常见粒度

| 粒度 | 共用范围 | 特点 |
|---|---|---|
| 逐张量（per-tensor） | 整个张量一个 $s$ | 参数最少，精度最低 |
| 逐通道（per-channel） | 每个输出通道一个 $s$ | 权重量化的常用选择 |
| 分组（group-wise） | 每 $g$ 个连续权重一个 $s$ | 4 比特权重压缩常用，如 $g = 128$ |

表说明：粒度从粗到细，精度提升而额外开销增大。

## 为什么细粒度更好

同一张量里，不同通道的数值范围可能差很多。若共用一个缩放因子，范围大的通道决定 $s$，范围小的通道被量化成几个离散值，信息损失大：

$$s = \frac{\max_i |x_i|}{q_{\max}}$$

其中 $x_i$ 是共用同一个 $s$ 的所有元素，最大值由异常值主导。分组后异常值只影响所在组。

## 开销

分组大小为 $g$，每个权重附带约 $\frac{16}{g}$ 比特的缩放因子（FP16 缩放），$g=128$ 时约增加 0.125 比特/权重，所以 INT4 实际约 4.1 比特。

## 在 OpenVINO 中

- 激活通常逐张量，权重逐通道，由 NNCF 默认设置。
- 权重压缩里的 `group_size` 控制分组，见 [4 比特权重压缩](1905_Tools_OV_Int4.md)。
- 对称与否见 [对称与非对称量化](1898_Tools_OV_SymAsym.md)。

## Reference

- [NNCF Weight Compression](https://docs.openvino.ai/2025/openvino-workflow/model-optimization-guide/weight-compression.html)

