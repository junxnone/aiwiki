-----

| Title     | Tools OV TTS                                           |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T10:57:59Z`                                 |
| Updated @ | `2026-12-09T10:57:59Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1966) |

-----

# 语音合成

语音合成（TTS）把文字转为语音。OpenVINO 通过 GenAI 的语音合成管线（如 SpeechT5 一类模型）或 Notebooks
里的示例支持。

## 结构

``` mermaid
flowchart LR
    A[文本] --> B[文本编码与声学模型]
    S[说话人嵌入] --> B
    B --> C[梅尔频谱]
    C --> D[声码器 Vocoder]
    D --> E[波形]
```

图说明：声学模型产生频谱，声码器再把频谱还原为可播放的波形；说话人嵌入决定音色。

## 用法（示意）

``` python
import openvino_genai as ov_genai
import soundfile as sf

pipe = ov_genai.Text2SpeechPipeline("tts_ov", "CPU")
result = pipe.generate("你好，欢迎使用 OpenVINO。", speaker_embedding)
sf.write("out.wav", result.speeches[0].data[0], samplerate=16000)
```

其中：`speaker_embedding` 是说话人向量；管线名称、参数与输出格式随版本变化，请以官方语音合成文档的示例为准。

## 注意

  - 是否支持某个模型，取决于所用 OpenVINO 与 GenAI 版本。
  - 实时场景关注首包延迟，可以按句分段合成并流式播放。
  - 语音识别的反向任务见 [语音识别](1965_Tools_OV_ASR.md)。

## Reference

  - [OpenVINO
    Notebooks](https://github.com/openvinotoolkit/openvino_notebooks)
