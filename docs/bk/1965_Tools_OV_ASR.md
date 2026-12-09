-----

| Title     | Tools OV ASR                                           |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T10:57:57Z`                                 |
| Updated @ | `2026-12-09T10:57:57Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1965) |

-----

# 语音识别

语音识别（ASR）把音频转成文字。OpenVINO GenAI 提供 `WhisperPipeline`，支持 Whisper 系列模型。

## 流程

``` mermaid
flowchart LR
    A[16kHz 音频] --> B[log-Mel 特征]
    B --> C[编码器]
    C --> D[解码器 逐 token]
    D --> E[文本]
```

图说明：编码器处理音频特征，解码器像语言模型一样自回归地输出文本。

## 用法

``` python
import librosa
import openvino_genai as ov_genai

pipe = ov_genai.WhisperPipeline("whisper_ov", "CPU")
speech, _ = librosa.load("audio.wav", sr=16000)
result = pipe.generate(speech.tolist(), language="<|zh|>", task="transcribe")
print(result)
```

其中：

  - 导出：`optimum-cli export openvino --model openai/whisper-small
    whisper_ov`。
  - 输入是 16kHz 单声道浮点数组。
  - `language` 指定语言，`task` 为 `transcribe`（转写）或
    `translate`（翻译为英文）；也支持时间戳。

## 评估与优化

  - 词错误率 WER 见 [语音模型量化](1915_Tools_OV_QuantSpeech.md)。
  - 解码器可做权重压缩，编码器可做 INT8；也可用小模型加投机解码提升速度，见
    [投机解码](1955_Tools_OV_SpecDecoding.md)。
  - 长音频要分段处理，管线内部按 30 秒窗口切分。

## Reference

  - [Speech Recognition with
    GenAI](https://openvinotoolkit.github.io/openvino.genai/docs/use-cases/speech-recognition/)
