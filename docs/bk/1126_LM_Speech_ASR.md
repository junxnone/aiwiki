-----

| Title     | LM Speech ASR                                          |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-02T12:19:23Z`                                 |
| Updated @ | `2026-12-02T12:19:23Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1126) |

-----

# 语音识别 ASR

\*\*ASR（Automatic Speech
Recognition）\*\*把语音转成文字，是语音助手、会议纪要、字幕、客服质检与全模态模型的入口。**Whisper**
之后，大规模弱监督训练成为主流。属于 [LM RoadMap](0858_LM_RoadMap.md)，相关见 [语音合成
TTS](1127_LM_Speech_TTS.md)、[全模态与实时语音](1128_LM_Speech_Omni.md)。

## 处理流程

``` mermaid
flowchart LR
    A["音频波形"] --> B["特征：重采样 16kHz → 对数梅尔谱（80 / 128 维）"] --> C["编码器（Transformer / Conformer）"] --> D["解码器 / CTC / Transducer"] --> E["文本 + 时间戳 + 标点"]
```

图中：音频先转为梅尔频谱，由编码器抽取声学表示，再经解码器输出文字；可附时间戳与标点。

## 主流架构

| 类型                                     | 做法                                               | 特点                          | 代表                                                                    |
| -------------------------------------- | ------------------------------------------------ | --------------------------- | --------------------------------------------------------------------- |
| **CTC**                                | 编码器逐帧输出，Connectionist Temporal Classification 对齐 | 非自回归、快；条件独立假设，需语言模型提升       | wav2vec 2.0、Conformer-CTC                                             |
| **RNN-T / Transducer**                 | 编码器 + 预测网络 + 联合网络                                | **流式**友好、低延迟                | 手机 / 在线识别、Parakeet-RNNT                                               |
| **Attention Encoder-Decoder（Seq2Seq）** | 编码器 + 自回归解码器（带交叉注意力）                             | 精度高、多任务；非天然流式               | **Whisper**、Canary                                                    |
| **LLM-based ASR**                      | 语音编码器 + 投影 + LLM，音频 token 当作输入                   | 语言理解强、可做指令式任务（识别 + 翻译 + 问答） | Qwen2-Audio、SALMONN、Qwen2.5-Omni，见 [全模态与实时语音](1128_LM_Speech_Omni.md) |
| **自监督预训练 + 微调**                        | HuBERT / wav2vec 2.0 / WavLM 用无标注音频预训练           | 低资源语言友好                     | MMS（1100+ 语种）                                                         |

表中四列：类型、做法、特点、代表。

## Whisper 要点

  - **68 万小时**多语言弱监督数据，编码器–解码器 Transformer（tiny 39M → large-v3
    1.55B；large-v3-turbo 精简解码器更快）；
  - 一个模型完成：**多语言识别、语言识别、翻译成英文、时间戳（词级需对齐）**；
  - 以特殊 token
    控制任务：`<|startoftranscript|><|zh|><|transcribe|><|notimestamps|>`；
  - **30 秒窗口**处理，长音频需分块 / 滑窗（faster-whisper、WhisperX 的 VAD 切分 + 词级对齐 +
    说话人分离）；
  - 局限：**幻觉**（静音 / 噪声段生成不存在的文字、重复循环）、专有名词与方言、不适合严格实时。

## 开源工具与模型

| 工具 / 模型                                  | 特点                                                                                  |
| ---------------------------------------- | ----------------------------------------------------------------------------------- |
| **faster-whisper（CTranslate2）**          | Whisper 的 4× 加速与更低显存（INT8），生产常用                                                     |
| **whisper.cpp**                          | C/C++、CPU / 端侧，见 [llama.cpp](1018_LM_Infer_LlamaCpp.md)                             |
| **WhisperX**                             | VAD + 批量 + 词级时间戳 + diarization（pyannote）                                            |
| **FunASR / Paraformer / SenseVoice（阿里）** | 中文强、非自回归快、含情感 / 事件检测、流式                                                             |
| **NVIDIA NeMo：Parakeet / Canary**        | 高精度、低延迟（RNNT / TDT），Open ASR Leaderboard 领先                                         |
| **Distil-Whisper**                       | 蒸馏小模型，6× 加速                                                                         |
| **Moonshine**                            | 端侧超低延迟小模型                                                                           |
| **云 API**                                | OpenAI gpt-4o-transcribe、Google Chirp、Azure Speech、AWS Transcribe、讯飞 / 阿里 / 腾讯 / 火山 |

表中两列：工具 / 模型、特点。

## 关键能力与处理

| 能力                         | 说明                                                           |
| -------------------------- | ------------------------------------------------------------ |
| **VAD（语音活动检测）**            | 切掉静音，减少幻觉与计算（Silero VAD、pyannote）                            |
| **说话人分离（Diarization）**     | 回答"谁在说话"（pyannote、NeMo MSDD、3D-Speaker）；会议必备                 |
| **流式 / 实时识别**              | 低延迟分块解码 + 端点检测；RNN-T、chunked attention、**Whisper-streaming** |
| **标点 / 大小写 / 逆文本规范化（ITN）** | "二零二四年" → "2024年"                                            |
| **时间戳 / 对齐**               | 词级对齐（wav2vec2 强制对齐、DTW）                                      |
| **热词 / 个性化 / 领域适配**        | 上下文偏置（context biasing）、热词表、LM 融合、领域微调                        |
| **降噪 / 远场 / 多麦克风**         | 前端增强、波束成形                                                    |
| **多语言 / 代码切换**             | 同一句中英混说（Whisper、SenseVoice 支持）                               |
| **情感 / 事件 / 语种检测**         | SenseVoice、Emotion2Vec                                       |

表中两列：能力、说明。

## 评估指标

**词错误率（WER）**，中文用**字错误率（CER）**：

$$ \\text{WER}=\\frac{S+D+I}{N} $$

其中：$S$ 是替换数；$D$ 是删除数；$I$ 是插入数；$N$
是参考文本的词数（按编辑距离对齐）。越低越好；注意**文本规范化**（大小写、标点、数字写法）会显著影响结果，需统一（Whisper
normalizer）。

  - 基准：LibriSpeech（test-clean / other）、**Common
    Voice**、**FLEURS**（多语言）、AISHELL-1/2、WenetSpeech（中文）、GigaSpeech、**Open
    ASR Leaderboard（HF）**；
  - 实时性：**RTF（Real-Time Factor）** = 处理时间 / 音频时长；流式看**首字延迟**与**稳定延迟**；
  - 业务指标：关键实体 / 数字识别准确率、说话人分离错误率（DER）。
  - 真实场景（噪声、口音、电话 8kHz、远场）与基准差距大，要用**自有数据评测**，见
    [提示词评测与回归](1072_LM_Prompt_Evaluation.md) 的方法。

## 部署与工程

``` python
# faster-whisper 示例
from faster_whisper import WhisperModel
model = WhisperModel("large-v3", device="cuda", compute_type="int8_float16")
segments, info = model.transcribe("meeting.wav", language="zh", vad_filter=True, beam_size=5,
                                  initial_prompt="本次会议涉及 vLLM、PagedAttention、TTFT 等术语。")   # 提示词偏置专有名词
for s in segments: print(f"[{s.start:.1f}-{s.end:.1f}] {s.text}")
```

要点：

1.  **VAD + 分块**避免长静音幻觉；`condition_on_previous_text=False` 可缓解重复循环；
2.  **GPU 批处理 + INT8** 提升吞吐，见 [批处理与吞吐](0997_LM_Infer_Batching.md)；
3.  在线服务：流式协议（WebSocket / gRPC）、端点检测、并发控制，见 [流式输出
    SSE](1061_LM_Deploy_Streaming.md)；
4.  **LLM 后处理**：纠错、同音字 / 术语修正、标点、摘要 / 纪要，见
    [文档处理与摘要](1105_LM_App_Summarization.md)；
5.  隐私：语音含个人信息，本地 / 私有部署与脱敏，见
    [隐私与数据泄露](1165_LM_Safety_Privacy.md)；会议录音需告知同意；
6.  领域适配：热词、少量标注数据微调（LoRA），见 [指令微调 SFT 实践](0962_LM_FT_SFT.md)。

## 常见问题

1.  **幻觉 / 无声段输出文字**：VAD、降低 `no_speech` 阈值、去重后处理；
2.  **专有名词错**：热词 / prompt、LM 融合、后处理纠错；
3.  **多说话人混杂**：diarization；
4.  **中英混合**：使用支持 code-switching 的模型；
5.  **实时延迟高**：改用流式 RNN-T / 小模型；
6.  **方言 / 口音 / 低资源**：MMS、领域微调、数据增强。

## Reference

  - [Robust Speech Recognition via Large-Scale Weak Supervision
    (Whisper)](https://arxiv.org/abs/2212.04356)
  - [wav2vec 2.0](https://arxiv.org/abs/2006.11477)
  - [FunASR / SenseVoice](https://github.com/modelscope/FunASR)
  - [faster-whisper](https://github.com/SYSTRAN/faster-whisper) /
    [WhisperX](https://github.com/m-bain/whisperX)
  - [Open ASR
    Leaderboard](https://huggingface.co/spaces/hf-audio/open_asr_leaderboard)
  - [Conformer](https://arxiv.org/abs/2005.08100)
