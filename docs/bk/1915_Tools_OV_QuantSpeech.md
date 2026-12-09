-----

| Title     | Tools OV QuantSpeech                                   |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T10:49:21Z`                                 |
| Updated @ | `2026-12-09T10:49:21Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1915) |

-----

# 语音模型量化

语音识别模型（如 Whisper、Wav2Vec2）由编码器与解码器组成，量化的收益与风险因部分而异。

## 结构与策略

| 部分     | 特点                  | 策略               |
| ------ | ------------------- | ---------------- |
| 音频编码器  | 计算密集、对量化较稳健         | INT8 训练后量化       |
| 解码器    | 自回归、逐 token 推理，带宽受限 | 权重压缩 INT8 或 INT4 |
| 前端特征提取 | 如 log-Mel，数值敏感      | 通常保持浮点           |

表说明：不同部分采用不同的压缩方式比统一处理更稳妥。

## 示例

``` python
import nncf
# 编码器：激活量化
q_enc = nncf.quantize(encoder, nncf.Dataset(audio_features, lambda x: x), subset_size=200)
# 解码器：权重压缩
q_dec = nncf.compress_weights(decoder, mode=nncf.CompressWeightsMode.INT8_ASYM)
```

其中：

  - 编码器用真实音频的特征做校准，覆盖不同说话人、噪声与长度。
  - 解码器用权重压缩即可显著降低内存，见 [权重压缩](0560_Tools_OV_NNCF_WC.md)。

## 评估

语音识别的指标是词错误率：

$$\\mathrm{WER} = \\frac{S + D + I}{N}$$

其中 $S$、$D$、$I$ 分别是替换、删除、插入的词数，$N$ 是参考文本的词数。量化后 WER 的上升应在可接受范围内，方法见
[量化精度评估](1901_Tools_OV_QuantEval.md)。

## Reference

  - [OpenVINO Notebooks:
    Whisper](https://github.com/openvinotoolkit/openvino_notebooks)
