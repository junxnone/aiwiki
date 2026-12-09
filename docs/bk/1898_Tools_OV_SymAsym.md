-----

| Title     | Tools OV SymAsym                                       |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T10:48:46Z`                                 |
| Updated @ | `2026-12-09T10:48:46Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1898) |

-----

# 对称与非对称量化

量化把浮点数映射到低比特整数。映射方式分对称与非对称，二者的差别在于是否引入零点（zero point）。

## 公式

线性量化：

$$q = \\mathrm{clip}\\left(\\mathrm{round}\\left(\\frac{x}{s}\\right) +
z,\\ q\_{\\min},\\ q\_{\\max}\\right)$$

反量化：

$$\\hat{x} = s,(q - z)$$

其中：

  - $x$ 是浮点值，$q$ 是量化后的整数，$\\hat{x}$ 是反量化得到的近似值。
  - $s$ 是缩放因子（scale），$z$ 是零点（zero point）。
  - $q\_{\\min}, q\_{\\max}$ 是整数的取值范围，例如 INT8 为 $\[-128, 127\]$。

## 两种方式

| 方式  | 零点          | 范围                                                                                          | 特点                  |
| --- | ----------- | ------------------------------------------------------------------------------------------- | ------------------- |
| 对称  | $z = 0$     | 以 0 为中心，$s = \\max(                                                                         | x                   |
| 非对称 | $z \\neq 0$ | 覆盖 $\[x\_{\\min}, x\_{\\max}\]$，$s = (x\_{\\max} - x\_{\\min}) / (q\_{\\max} - q\_{\\min})$ | 适合分布偏斜，如 ReLU 之后的激活 |

表说明：对称量化省去零点相关计算；当数据分布明显不对称时，非对称量化能更充分利用整数范围，减小误差。

## 实践中的选择

  - 权重通常分布接近对称，常用对称量化。
  - 激活（尤其 ReLU 输出非负）常用非对称。
  - OpenVINO 的 CPU 与 GPU 对这些配置有各自偏好，NNCF 的默认预设已按设备选择，见 [NNCF
    训练后量化](0561_Tools_OV_NNCF_PTQ.md)。
  - 粒度的选择见 [量化粒度](1899_Tools_OV_Granularity.md)。

## Reference

  - [Jacob et al., Quantization and Training of Neural Networks for
    Efficient Integer-Arithmetic-Only
    Inference](https://arxiv.org/abs/1712.05877)
