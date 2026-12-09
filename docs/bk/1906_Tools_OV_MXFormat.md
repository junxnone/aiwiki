-----

| Title     | Tools OV MXFormat                                      |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T10:49:02Z`                                 |
| Updated @ | `2026-12-09T10:49:02Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1906) |

-----

# 微缩格式 MX 量化

MX（Microscaling）是一类块缩放的低精度数据格式：一个块（通常 32 个元素）共享一个指数型缩放因子，块内元素使用
FP4、FP6、FP8 或 INT8 等窄类型。

## 结构

块内第 $i$ 个元素的值为：

$$x\_i = 2^{E} \\cdot v\_i$$

其中 $E$ 是块共享的指数（通常存为 8 比特的 E8M0），$v\_i$ 是块内元素的低精度取值（如 FP4 的 E2M1 格式）。

## 与整数量化的区别

| 项    | 整数分组量化     | MX 格式            |
| ---- | ---------- | ---------------- |
| 缩放因子 | 任意浮点或 FP16 | 2 的幂（只存指数）       |
| 元素类型 | INT4/INT8  | FP4、FP6、FP8、INT8 |
| 块大小  | 常 64 或 128 | 通常固定 32          |
| 硬件   | 通用         | 新一代加速器直接支持       |

表说明：MX 用更小的块和 2 的幂缩放换取更好的动态范围，缩放可由移位实现。

## 在 OpenVINO / NNCF 中

较新的 NNCF 版本提供了 MX 相关的压缩模式（如 MXFP4）和 OpenVINO
对相应数据类型的支持，具体支持的版本、设备与模式请查阅对应版本的发布说明。使用方式与整数权重压缩类似，通过
`mode` 选择，见 [4 比特权重压缩](1905_Tools_OV_Int4.md)。

## 提示

  - 这类格式依赖硬件原生支持才能得到加速，在不支持的设备上可能只是节省存储。
  - 精度评估见 [量化精度评估](1901_Tools_OV_QuantEval.md)。

## Reference

  - [OCP Microscaling Formats (MX)
    Specification](https://www.opencompute.org/documents/ocp-microscaling-formats-mx-v1-0-spec-final-pdf)
