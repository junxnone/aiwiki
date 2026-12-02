-----

| Title     | LM Diffusion AudioGeneration                           |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-02T12:26:30Z`                                 |
| Updated @ | `2026-12-02T12:26:30Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1141) |

-----

# 音乐与音频生成

**音频生成**包括音乐、歌曲（带人声）、音效、环境声与语音（语音见 [语音合成
TTS](1127_LM_Speech_TTS.md)）。技术上沿用文本与图像生成的两大范式：**神经音频编解码器 +
自回归 LM**，以及**潜空间扩散 / 流匹配**。属于 [LM RoadMap](0858_LM_RoadMap.md)。

## 音频表示

| 表示                        | 说明                                                                                     | 用途                                                             |
| ------------------------- | -------------------------------------------------------------------------------------- | -------------------------------------------------------------- |
| **波形（Waveform）**          | 24–48 kHz 采样，1 秒 24k–48k 个点，序列极长                                                       | 直接建模成本高（WaveNet）                                               |
| **（梅尔）频谱图**               | 时频二维图，可当作"图像"                                                                          | 扩散 / 声码器（Riffusion、AudioLDM）                                   |
| **神经编解码 token（Codec）**    | **EnCodec / DAC / SoundStream / Mimi**：残差向量量化（RVQ）把音频压缩成多码本离散 token（如 50 Hz × 4–32 码本） | **自回归 LM** 建模（AudioLM、MusicGen、VALL-E）                         |
| **连续潜变量（VAE）**            | 音频 VAE 压缩到低帧率连续潜变量                                                                     | **潜扩散**（Stable Audio、AudioLDM、Make-An-Audio）                   |
| **符号音乐（MIDI / ABC / 乐谱）** | 音符序列                                                                                   | 可控作曲（MuseNet、Music Transformer、Anticipatory Music Transformer） |

表中三列：表示、说明、用途。

## 技术路线

``` mermaid
flowchart TD
    A["音频生成"] --> B["1 自回归 Codec LM：文本 / 旋律条件 → 逐帧预测离散音频 token → 解码"]
    A --> C["2 潜空间扩散 / 流匹配：文本条件 → 音频 VAE 潜变量去噪 → 解码"]
    A --> D["3 级联：语义 token → 声学 token → 波形（AudioLM / MusicLM / SoundStorm）"]
    A --> E["4 混合：LLM 规划歌词与结构 + 扩散渲染（Suno / Udio / DiffRhythm / YuE / ACE-Step）"]
```

图中：四种路线——自回归、扩散、级联、LLM + 扩散混合；全曲歌曲生成多采用混合方案。

### 1\. 自回归 Codec LM

  - **MusicGen（Meta）**：单阶段 Transformer，预测 EnCodec 的多码本
    token，用\*\*延迟模式（delay pattern）\*\*并行预测各码本，条件为文本 +
    可选旋律（色度图）；
  - **AudioGen**（音效）、**VALL-E**（语音）、**MusicLM**（语义 + 声学两阶段，基于 w2v-BERT /
    SoundStream）、**SoundStorm**（并行解码加速）、**YuE**（开源歌曲生成，LLM 式）；
  - 优点：与 LLM 统一、易做**续写 / 提示**；缺点：长序列（多码本 × 高帧率）、累积误差。

### 2\. 潜空间扩散 / 流匹配

  - **AudioLDM / AudioLDM 2**：CLAP 文本—音频嵌入条件 + 潜扩散；
  - **Stable Audio / Stable Audio Open（Stability）**：音频 VAE +
    DiT，**时长条件**（可生成指定秒数，最长约 47 s 开源版 / 3 分钟商业版）；
  - **Make-An-Audio、Tango / Tango 2、AudioBox（Meta，统一语音 / 音效 /
    音乐）**、**Stable Audio
    2.5**、**ACE-Step、DiffRhythm（流匹配，歌曲级，速度快）**；
  - 优点：质量与全局一致性好、可并行；缺点：条件控制需设计，长时长 + 人声歌词对齐较难。

### 3\. 歌曲生成（带人声）

**Suno（v3–v5）、Udio、天工 SkyMusic、海螺 Music、ElevenLabs
Music、Mureka、Riffusion/Producer**：输入**歌词 +
风格标签**，生成完整歌曲（人声、伴奏、结构）。常见推测架构：**LLM
生成语义 / 声学 token（含歌词对齐）+ 扩散 /
解码器渲染**；开源近似：**YuE、DiffRhythm、ACE-Step、SongGen、LeVo、Seed-Music
论文**。

难点：**歌词对齐与可懂度**、长程结构（主歌 / 副歌）、人声与伴奏混合质量、多语言发音、可控编辑。

## 主要任务与产品

| 任务                        | 说明                                  | 代表                                                                                                                    |
| ------------------------- | ----------------------------------- | --------------------------------------------------------------------------------------------------------------------- |
| **文本 → 音乐**               | 描述风格 / 情绪 / 乐器                      | MusicGen、Stable Audio、MusicLM、Suno / Udio（带人声）                                                                        |
| **歌词 → 歌曲**               | 歌词 + 风格                             | Suno、Udio、YuE、DiffRhythm                                                                                              |
| **文本 → 音效 / 环境声**         | "雨天雷声""脚步声"                         | AudioGen、AudioLDM、Stable Audio Open、**ElevenLabs Sound Effects**                                                      |
| **视频配乐 / 配音效（V2A）**       | 视频 → 同步音频                           | **MMAudio、Video-to-Audio（Movie Gen Audio）、ThinkSound、Veo 3 原生音频**，见 [视频生成 Sora](1131_LM_Diffusion_VideoGeneration.md) |
| **音乐续写 / 补全 / 编辑**        | 给片段续写、局部重绘、风格迁移、分轨（Stem）生成          | MusicGen-Continuation、Inpainting、**Demucs（分轨）**、AudioBox                                                              |
| **音频到音频（变声 / 风格迁移 / 超分）** | 音频条件生成                              | RVC / So-VITS-SVC（歌声转换）、AudioSR                                                                                       |
| **文本 → 语音 / 对话 / 播客**     | 见 [语音合成 TTS](1127_LM_Speech_TTS.md) | NotebookLM Audio Overview、Dia、MoonCast                                                                                |
| **可控作曲（符号 / MIDI）**       | 和弦、结构、乐器可编辑                         | Anticipatory Music Transformer、Text2MIDI、ChatMusician                                                                 |
| **音乐理解**                  | 转录（音频→MIDI）、标签、描述                   | MT3、Basic Pitch、Music Flamingo、CLAP                                                                                   |

表中三列：任务、说明、代表。

## 评估

  - **客观**：**FAD（Fréchet Audio Distance，用 VGGish / CLAP / PANN 嵌入）**、KL
    散度（对比标签分布）、**CLAP Score（文本—音频对齐）**、Inception Score；
  - **主观**：**MOS / MUSHRA**、偏好测试、专家评价（乐理、编曲、人声自然度）、Music Arena 类众包；
  - **基准**：MusicCaps、Song
    Describer、AudioCaps（音效）、MusicBench、**SongEval（歌曲）**、T2A-EpicBench；
  - 难点：音乐质量高度主观，FAD 与人评相关性有限，需人评把关；
  - 业务指标：可用率（无需重试）、风格遵循、版权风险。

## 工程要点

``` python
# MusicGen 示例（Transformers）
from transformers import pipeline
import scipy
pipe = pipeline("text-to-audio", model="facebook/musicgen-small", device=0)
out = pipe("lo-fi hip hop beat with soft piano and vinyl crackle, 80 bpm", forward_params={"do_sample": True, "max_new_tokens": 512})   # 约 10 秒
scipy.io.wavfile.write("beat.wav", rate=out["sampling_rate"], data=out["audio"].T)
```

  - **时长与成本**：自回归步数随时长线性增长（50 Hz × 4 码本：30 s ≈ 1500
    帧）；扩散一次生成整段；全曲生成成本高，常分段生成
    + 拼接 / 续写；
  - **提示词**：风格流派 + 乐器 + 情绪 + 速度 / 调性 + 结构（"intro, verse, chorus"）；歌词用
    `[Verse] [Chorus]` 标记；
  - **可控性**：旋律条件（哼唱 / MIDI 色度）、参考音频风格、BPM / 调式、分轨；
  - **后处理**：响度归一化、降噪、母带、淡入淡出、循环点处理（游戏配乐）、分轨（Demucs）混音；
  - **推理优化**：Codec LM 用 vLLM 式 KV 缓存、投机解码；扩散用少步蒸馏，见 [扩散模型加速
    LCM](1140_LM_Diffusion_LCM.md)、[vLLM](1015_LM_Infer_vLLM.md)。

## 版权、伦理与治理

| 风险                 | 说明 / 对策                                                                                                                                                           |
| ------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **训练数据版权**         | 音乐版权争议极大（RIAA / 唱片公司起诉 Suno、Udio，后部分达成授权和解）；使用**授权 / 免版税数据**训练的模型（Stable Audio、MusicGen 用授权数据、Mureka / ElevenLabs 声称合规）更安全，见 [版权与合规](1168_LM_Safety_Copyright.md) |
| **模仿特定艺术家 / 声音克隆** | 歌声转换（RVC）侵犯声音权与肖像权 → 授权与限制；禁止"某某风格 + 演唱者姓名"类提示                                                                                                                    |
| **记忆与抄袭**          | 模型可能复现训练片段                                                                                                                                                        |
| **署名与披露**          | 平台要求标注 AI 生成；流媒体平台对 AI 音乐的政策（Spotify / Deezer 标记与过滤）                                                                                                              |
| **水印与检测**          | **AudioSeal、SynthID Audio** 水印；AI 歌曲检测器，见 [水印与生成内容检测](1167_LM_Safety_Watermark.md)、[生成内容检测](1144_LM_AIGC_Detection.md)                                            |
| **滥用**             | 欺诈性语音 / 配音、虚假信息 → 内容审核，见 [内容安全与护栏](1164_LM_Safety_Guardrails.md)                                                                                                  |
| **商用许可**           | 注意各服务的生成内容所有权与商用条款；开源模型常为 CC-BY-NC（MusicGen 权重）                                                                                                                   |

表中两列：风险、说明 / 对策。

## 趋势

  - **音视频联合生成**（Veo 3、Sora 2、Ovi、MMAudio）；
  - **全曲高质量开源模型**（YuE、DiffRhythm、ACE-Step）追赶闭源；
  - **更强可控性**（分轨 / 编辑 / 局部重绘 / 实时交互如 Magenta RT、Lyria RealTime）；
  - **音乐理解与生成统一**（大型音频语言模型）；
  - 与**全模态实时模型**结合，见 [全模态与实时语音](1128_LM_Speech_Omni.md)。

## Reference

  - [MusicGen: Simple and Controllable Music
    Generation](https://arxiv.org/abs/2306.05284)
  - [MusicLM](https://arxiv.org/abs/2301.11325) /
    [AudioLM](https://arxiv.org/abs/2209.03143)
  - [Stable Audio Open](https://arxiv.org/abs/2407.14358)
  - [AudioLDM 2](https://arxiv.org/abs/2308.05734)
  - [YuE](https://arxiv.org/abs/2503.08638) /
    [DiffRhythm](https://arxiv.org/abs/2503.01183)
  - [MMAudio](https://arxiv.org/abs/2412.15322)
  - [High Fidelity Neural Audio Compression
    (EnCodec)](https://arxiv.org/abs/2210.13438)
