-----

| Title     | Tools OV OVMSImageAudio                                |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T11:02:14Z`                                 |
| Updated @ | `2026-12-09T11:02:14Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1992) |

-----

# 图像与语音服务

OVMS 可以服务文生图与语音任务，接口形式向 OpenAI 的图像、音频 API 看齐。

## 任务类型

| 任务   | 说明        | 本地管线                               |
| ---- | --------- | ---------------------------------- |
| 文生图  | 提供生成图像的接口 | [文生图](1962_Tools_OV_Text2Image.md) |
| 语音识别 | 上传音频，返回文字 | [语音识别](1965_Tools_OV_ASR.md)       |
| 语音合成 | 提交文本，返回音频 | [语音合成](1966_Tools_OV_TTS.md)       |

表说明：服务化把前面的管线包装成 HTTP 端点。

## 示例

``` python
from openai import OpenAI
client = OpenAI(base_url="http://localhost:8000/v3", api_key="unused")

# 文生图
img = client.images.generate(model="sd_ov", prompt="a cat in a hat", size="512x512")

# 语音识别
with open("audio.wav", "rb") as f:
    text = client.audio.transcriptions.create(model="whisper_ov", file=f)
print(text.text)
```

其中：路径与模型名需与服务端配置一致；各任务是否可用与参数，取决于所用 OVMS 版本，见官方文档。

## 要点

  - 扩散模型单次请求耗时长，需设置较大的客户端超时，并限制并发。
  - 返回图像体积大，注意网络带宽。
  - 上传的音频长度有限制，长音频在客户端切分。

## Reference

  - [OVMS Image
    Generation](https://docs.openvino.ai/2025/model-server/ovms_docs_image_generation.html)
