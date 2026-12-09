-----

| Title     | Tools OV WhisperDeploy                                 |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T11:06:35Z`                                 |
| Updated @ | `2026-12-09T11:06:35Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/2021) |

-----

# Whisper 语音识别

Whisper 是 OpenAI 的多语言语音识别模型。本文给出在 OpenVINO 上端到端部署的步骤，模型层面的介绍见
[语音识别](1965_Tools_OV_ASR.md)。

## 步骤

``` mermaid
flowchart LR
    A[导出模型] --> B[压缩权重]
    B --> C[WhisperPipeline 加载]
    C --> D[音频转文字]
```

图说明：导出和压缩一次完成，运行时只需 GenAI 的管线。

## 导出与压缩

``` bash
optimum-cli export openvino --model openai/whisper-small \
  --weight-format int8 whisper_small_ov
```

其中：模型规格（tiny、base、small、medium、large）决定精度与速度；`int8` 在精度几乎无损的情况下减小体积，见
[语音模型量化](1915_Tools_OV_QuantSpeech.md)。

## 转写

``` python
import librosa
import openvino_genai as ov_genai

pipe = ov_genai.WhisperPipeline("whisper_small_ov", "CPU")
audio, _ = librosa.load("meeting.wav", sr=16000)

config = pipe.get_generation_config()
config.language = "<|zh|>"
config.return_timestamps = True
result = pipe.generate(audio.tolist(), config)
print(result.texts[0])
for chunk in result.chunks:
    print(chunk.start_ts, chunk.end_ts, chunk.text)
```

其中：`return_timestamps=True` 返回分段与时间戳，用于字幕；不指定语言时模型自动检测，但会略慢。字段名随版本略有变化。

## 工程要点

| 问题   | 建议                                                              |
| ---- | --------------------------------------------------------------- |
| 长音频  | 管线内部按 30 秒窗口处理；超长录音先按静音切分                                       |
| 实时转写 | 采用滑动窗口，延迟与准确度折中                                                 |
| 噪声   | 前端降噪或使用更大模型                                                     |
| 速度   | GPU 或 NPU，或用小模型作草稿的投机解码，见 [投机解码](1968_Tools_OV_SpecDecoding.md) |

## Reference

  - [Whisper with
    GenAI](https://openvinotoolkit.github.io/openvino.genai/docs/use-cases/speech-recognition/)
