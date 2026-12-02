-----

| Title     | LM Speech TTS                                          |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-02T12:19:27Z`                                 |
| Updated @ | `2026-12-02T12:19:27Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1127) |

-----

# 语音合成 TTS

**TTS（Text-to-Speech）**把文字转成自然语音，用于语音助手、有声书、客服、数字人、视频配音。近年的神经 TTS
已接近真人，并能**零样本克隆音色**与控制情感。属于 [LM
RoadMap](0858_LM_RoadMap.md)，输入端见 [语音识别 ASR](1126_LM_Speech_ASR.md)。

## 经典流水线

``` mermaid
flowchart LR
    T["文本"] --> F["前端：文本规范化（数字 / 缩写）、分词、多音字 / 韵律预测、G2P（音素）"] --> A["声学模型：文本 / 音素 → 声学特征（梅尔谱）"] --> V["声码器：梅尔谱 → 波形"] --> W["语音"]
```

图中：传统两段式——声学模型生成梅尔谱，声码器还原波形；现代系统常把它们合并为端到端或"语言模型 + 编解码器"。

## 技术路线

| 路线                        | 做法                                                                                    | 特点                     | 代表                                                                                                                                  |
| ------------------------- | ------------------------------------------------------------------------------------- | ---------------------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| **自回归声学模型**               | Tacotron 2：注意力序列到序列                                                                   | 自然度好，易出现漏读 / 重复        | Tacotron 2                                                                                                                          |
| **非自回归（并行）**              | FastSpeech 2：时长预测 + 并行生成                                                              | 快、稳定                   | FastSpeech 2、VITS 的并行解码                                                                                                             |
| **端到端（VAE + GAN + Flow）** | **VITS**：文本直接到波形                                                                      | 高质量、单阶段                | VITS / VITS2、Bert-VITS2、GPT-SoVITS 的组件                                                                                              |
| **扩散 / 流匹配**              | 以扩散或 Flow Matching 生成梅尔谱 / 潜变量                                                        | 自然度高、零样本强              | NaturalSpeech 2/3、**F5-TTS**、E2 TTS、Matcha-TTS、CosyVoice 的 FM                                                                       |
| **神经编解码语言模型（Codec LM）**   | 把语音量化成**离散 token**（Neural Codec：EnCodec、DAC、SoundStream），用**LLM 自回归生成 token**，再由解码器还原 | **零样本克隆、可控性、与 LLM 统一** | **VALL-E**、**CosyVoice 1/2/3**、**Fish-Speech**、**Orpheus**、Llasa、**Kokoro（轻量）**、**Spark-TTS**、MiniMax Speech、OpenAI gpt-4o-mini-tts |
| **声码器**                   | HiFi-GAN、BigVGAN、Vocos、WaveNet / WaveRNN（旧）                                           | 梅尔谱 → 波形，GAN 为主，快且清晰   | HiFi-GAN、Vocos                                                                                                                      |

表中四列：路线、做法、特点、代表。

### Neural Codec + LLM（当前主流）

1.  **语音分词器 / 编解码器**把波形压缩成离散 token 序列（多层残差量化 RVQ，如 24 kHz 下 75 Hz × 8
    码本）；
2.  **文本 token + 参考音频 token（提示）** 作为上下文，**自回归 LLM 预测目标语音 token**；
3.  解码器（codec decoder / 声码器）还原波形。

好处：天然支持**零样本音色克隆**（参考音频 3–10 秒作为提示）、**情感 / 语速 / 风格控制**、与文本 LLM
共享架构与训练设施，是 [全模态与实时语音](1128_LM_Speech_Omni.md) 的基础。

## 关键能力

| 能力                | 说明                                                 |
| ----------------- | -------------------------------------------------- |
| **零样本 / 少样本音色克隆** | 几秒参考音频复现音色（需授权，见下方伦理）                              |
| **情感与风格控制**       | 标签 / 自然语言指令（"用温柔的语气"）、参考情感                         |
| **多语言 / 跨语言**     | 中英混说、跨语言音色保持                                       |
| **韵律与停顿控制**       | SSML、标点、`<laugh>` 等副语言标签                           |
| **流式合成**          | 边生成边播放，首包延迟 \< 300 ms（CosyVoice2、Orpheus、云 API 流式） |
| **长文本稳定性**        | 分句 / 滑窗；防漏读、重复、崩溃（自回归常见问题）                         |
| **文本前端**          | 数字 / 日期 / 单位 / 缩写读法，多音字，中英混合，专有名词词典（影响最大的"工程细节"）   |
| **对话 TTS / 多说话人** | 双人播客（NotebookLM 式）、Dia、MoonCast                    |

表中两列：能力、说明。

## 评估

  - **客观**：WER / CER（用 ASR 转写合成语音，衡量**可懂度与内容一致**）、说话人相似度（SIM，声纹嵌入余弦）、F0
    / 时长误差、UTMOS（自动 MOS 预测）；
  - **主观**：**MOS**（平均意见分，1–5）、CMOS（对比）、**TTS Arena**（众包盲测排行）；
  - 基准：LibriTTS、Seed-TTS-eval、LJSpeech / VCTK（经典）；
  - 业务指标：**首包延迟、RTF、并发成本**、用户满意度；
  - 注意：高 MOS ≠ 无稳定性问题，要测**长尾失败率**（漏字、重复、爆音）。

## 部署与工程

``` python
# 例：本地开源 TTS（CosyVoice2 风格的零样本克隆，示意）
from cosyvoice.cli.cosyvoice import CosyVoice2
tts = CosyVoice2("pretrained_models/CosyVoice2-0.5B")
for out in tts.inference_zero_shot("你好，欢迎使用语音合成。", "参考音频对应的文字", ref_wav_16k, stream=True):
    play(out["tts_speech"])                                       # 流式：边合成边播放
```

要点：

1.  **延迟优化**：流式生成 + 句级并行；Codec LM 用 vLLM / TensorRT-LLM 加速自回归，见
    [vLLM](1015_LM_Infer_vLLM.md)；小模型（Kokoro 82M、Piper）适合端侧 / CPU，见
    [端侧与手机部署](1043_LM_Deploy_Mobile.md)；
2.  **文本前端质量**决定"读错"概率：规范化规则 + 词典 + LLM 辅助（把数字 / 符号改写成口语）；
3.  **长文本分段**：按标点切句，句间保持韵律衔接，避免过长一次生成；
4.  **缓存**：高频固定话术预合成；
5.  **音频后处理**：响度归一化、降噪、格式（PCM / Opus / MP3）、采样率；
6.  **并发与成本**：按秒计费的 API vs 自托管 GPU；
7.  **与 LLM 对话系统集成**：流式文本 → 按句触发 TTS，实现"边想边说"，见
    [对话系统设计](1101_LM_App_Chatbot.md)、[聊天机器人与客服](1103_LM_App_CustomerService.md)。

## 风险与伦理

| 风险                       | 对策                                                                                                                            |
| ------------------------ | ----------------------------------------------------------------------------------------------------------------------------- |
| **声音克隆滥用**（电信诈骗、冒充、虚假信息） | **授权与验证**：仅克隆本人 / 授权声音；活体 / 同意录音校验；限制克隆功能与审计                                                                                  |
| **深度伪造语音**               | **水印**（AudioSeal、SynthID Audio）、可检测性、披露"AI 合成"，见 [水印与生成内容检测](1167_LM_Safety_Watermark.md)、[生成内容检测](1144_LM_AIGC_Detection.md) |
| **版权与声音权益**              | 演员 / 声优授权、数据来源合规，见 [版权与合规](1168_LM_Safety_Copyright.md)                                                                       |
| **隐私**                   | 参考音频与文本的保存策略，见 [隐私与数据泄露](1165_LM_Safety_Privacy.md)                                                                           |
| **法规**                   | 各国对合成语音标识的要求（如中国《深度合成管理规定》要求显著标识），见 [合规与监管概览](1160_LM_Safety_Regulation.md)                                                   |
| **无障碍与偏见**               | 口音、性别刻板，保证多样的声音与公平                                                                                                            |

表中两列：风险、对策。

## 选型建议

| 场景                | 建议                                                               |
| ----------------- | ---------------------------------------------------------------- |
| **快速上线、不想运维**     | 云 API（OpenAI TTS、ElevenLabs、Azure、Google、阿里 / 火山 / 讯飞 / MiniMax） |
| **自托管、中文强、可克隆**   | CosyVoice 2、Fish-Speech、GPT-SoVITS、F5-TTS                        |
| **端侧 / 低资源 / 离线** | Kokoro、Piper、Sherpa-ONNX、系统 TTS                                  |
| **实时语音对话**        | 流式 Codec LM / 端到端语音模型，见 [全模态与实时语音](1128_LM_Speech_Omni.md)       |
| **有声书 / 长文本**     | 稳定的非自回归或带分段的 Codec LM + 人工校对                                     |

表中两列：场景、建议。

## Reference

  - [VITS](https://arxiv.org/abs/2106.06103)
  - [VALL-E](https://arxiv.org/abs/2301.02111)
  - [F5-TTS](https://arxiv.org/abs/2410.06885)
  - [CosyVoice 2](https://arxiv.org/abs/2412.10117)
  - [HiFi-GAN](https://arxiv.org/abs/2010.05646)
  - [EnCodec](https://arxiv.org/abs/2210.13438)
  - [TTS Arena](https://huggingface.co/spaces/TTS-AGI/TTS-Arena)
