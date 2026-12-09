---
Title | Tools OV FP8LUT
-- | --
Created @ | `2026-12-09T10:49:11Z`
Updated @| `2026-12-09T10:49:11Z`
Labels | ``
Edit @| [here](https://github.com/junxnone/aiwiki/issues/1910)

---
# FP8 与查找表量化

除了整数量化，还可以用 8 位浮点（FP8）或查找表（LUT）表示权重。

## FP8

FP8 常见两种格式：

| 格式 | 指数位 | 尾数位 | 特点 |
|---|---|---|---|
| E4M3 | 4 | 3 | 精度较高，范围较小，常用于权重与激活 |
| E5M2 | 5 | 2 | 范围大，精度低，常用于梯度 |

表说明：位数分配决定了范围与精度的取舍。

浮点量化与整数量化的区别在于数值非均匀分布：靠近 0 的区域更密。缩放后量化：

$$\hat{x} = s \cdot \mathrm{cast}_{\mathrm{FP8}}\left(\frac{x}{s}\right)$$

其中 $s$ 是缩放因子，$\mathrm{cast}_{\mathrm{FP8}}$ 是舍入到最接近 FP8 值的操作。

## 查找表量化

权重被聚成 $2^b$ 个中心值（码本），每个权重只存索引：

$$\hat{w}_i = C[\,k_i\,],\quad k_i \in \{0, \dots, 2^b - 1\}$$

其中 $C$ 是码本（长度 $2^b$），$k_i$ 是第 $i$ 个权重的索引。4 比特 LUT 的码本值可以非均匀，常见如 NF4，更贴近正态分布。

## 在 OpenVINO 中

NNCF 与 OpenVINO 对 FP8、NF4 等数据类型的支持随版本演进，部分仅作为权重压缩格式，在特定设备上有原生加速。以对应版本的文档为准，通用流程见 [4 比特权重压缩](1905_Tools_OV_Int4.md)。

## Reference

- [FP8 Formats for Deep Learning](https://arxiv.org/abs/2209.05433)

