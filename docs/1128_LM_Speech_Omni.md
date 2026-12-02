---
Title | LM Speech Omni
-- | --
Created @ | `2026-12-02T12:19:30Z`
Updated @| `2026-12-02T12:19:30Z`
Labels | ``
Edit @| [here](https://github.com/junxnone/aiwiki/issues/1128)

---
# 全模态与实时语音

传统语音助手是**级联**：ASR → LLM → TTS，延迟高、丢失语气与情感。**全模态（Omni）模型**把**文本、图像、音频、视频**统一进一个模型，能直接**听**与**说**，实现**低延迟、可打断、带情感的实时对话**（GPT-4o、Gemini Live、Qwen2.5-Omni）。属于 [LM RoadMap](0858_LM_RoadMap.md)，组件见 [语音识别 ASR](1126_LM_Speech_ASR.md)、[语音合成 TTS](1127_LM_Speech_TTS.md)。

## 级联 vs 端到端

```mermaid
flowchart LR
    subgraph 级联
      A1["语音"] --> A2["ASR（文字）"] --> A3["LLM（文字）"] --> A4["TTS"] --> A5["语音"]
    end
    subgraph 端到端语音模型
      B1["语音"] --> B2["语音编码器"] --> B3["多模态 LLM"] --> B4["语音 token → 解码器"] --> B5["语音"]
    end
```

图中：级联经过文本"瓶颈"，会丢失语气 / 情感 / 说话人 / 环境声，且延迟累积；端到端模型直接在音频表示上处理与生成。

维度 | 级联（ASR + LLM + TTS） | 端到端 / 全模态
-- | -- | --
**延迟** | 三段累加（常 1–3 s） | **约 300–500 ms**（GPT-4o 平均 ~320 ms）
**信息保留** | 丢失语气、情绪、笑声、说话人、背景音 | 保留副语言信息，可情感化回应
**打断（Barge-in）** | 需额外逻辑 | 原生支持全双工 / 可打断
**可控与调试** | **强**：每段可替换、可审计文本 | 弱：黑盒
**LLM 智力** | 可用任意最强文本 LLM | 语音能力常拖累文本推理 / 工具能力（"语音 IQ 差距"）
**成本** | 可优化（小模型分段） | 通常更贵
**工具调用 / 精确文本** | 简单可靠 | 需专门支持
**成熟度** | 非常成熟、稳 | 快速进步

表中三列：维度、级联、端到端 / 全模态。**实践中大量生产系统仍用级联（优化后可达 < 1 s），关键对话用端到端。**

## 端到端语音模型的架构

### 输入：音频理解

- **连续特征路线**：Whisper 式编码器输出连续向量，经投影接入 LLM（Qwen2-Audio、SALMONN、Qwen2.5-Omni 的 AuT 编码器）；
- **离散 token 路线**：用语音分词器（HuBERT 语义 token / Codec 声学 token）把音频离散化，与文本词表合并，LLM 统一建模（SpeechGPT、AudioPaLM、Moshi、GLM-4-Voice）。

### 输出：语音生成

方案 | 说明 | 代表
-- | -- | --
**文本 + 外挂 TTS** | LLM 生成文本再合成 | 级联
**Thinker–Talker** | **Thinker（LLM）**生成文本与高层表示，**Talker（自回归 / 流式解码器）**据此生成语音 token，二者端到端训练 | **Qwen2.5-Omni / Qwen3-Omni**
**文本与语音 token 并行（交错 / 延迟模式）** | 同一 Transformer 同时预测文本 token 与多层语音 codec token（"内心独白"：先文本后语音） | **Moshi（Kyutai）**、GLM-4-Voice、Mini-Omni、LLaMA-Omni
**原生多模态 Transformer** | 单一模型直接输入输出文本 / 音频 / 图像 | GPT-4o、Gemini 2.x Live

表中三列：方案、说明、代表。

### 全双工（Full-Duplex）

Moshi 等把"听"与"说"建模为**两条并行流**，模型每一帧（80 ms）同时接收用户音频并输出自己的音频，可自然**插话、停顿、backchannel（"嗯""对"）**，理论延迟约 160–200 ms。

## 实时系统工程

```mermaid
flowchart LR
    M["麦克风"] --> V["VAD / 端点检测 / 回声消除 / 降噪"] --> S["流式传输（WebRTC / WebSocket）"] --> O["实时语音模型 / 级联流水线"] --> P["流式播放"]
    P --> U["用户听到"]
    U -. "打断检测（Barge-in）：停止播放 + 取消生成" .-> O
```

图中：前端音频处理 → 低延迟传输 → 模型流式推理 → 流式播放；检测到用户打断时要**立即停播并取消生成**。

关键点：

1. **传输**：**WebRTC**（低延迟、抗抖动、回声消除，OpenAI Realtime API、LiveKit、Daily、Agora 采用）或 WebSocket；
2. **VAD 与轮次检测（Turn Detection）**：判断用户说完（语义端点检测比纯静音阈值更自然，避免抢话 / 迟钝）；
3. **打断处理**：播放中检测用户插话 → 截断音频、取消生成、把已播放内容同步到对话历史（模型要知道"说到哪了"）；
4. **回声消除（AEC）**：防止模型听到自己的声音；
5. **延迟预算**（级联）：VAD 端点 ~200 ms + ASR 流式 ~100–300 ms + LLM 首 token ~200–400 ms + TTS 首包 ~150–300 ms；每段流式化并**重叠执行**，见 [TTFT 与 TPOT](0995_LM_Infer_TTFTTPOT.md)、[流式输出 SSE](1061_LM_Deploy_Streaming.md)；
6. **情感与韵律一致**；
7. **工具调用 / RAG**：语音对话中也需要，注意在工具执行期间的"填充话术"（"我查一下…"）与延迟掩盖，见 [Function Calling](1085_LM_Agent_FunctionCalling.md)；
8. **并发与成本**：实时音频流占用连接 + 推理资源，按分钟计费较高；
9. **背景噪声 / 多说话人**：远场、说话人区分；
10. **可靠性**：断线重连、降级为文字。

## 代表系统

系统 | 特点
-- | --
**GPT-4o（Realtime API）/ gpt-realtime** | 原生音频入出、WebRTC / WebSocket、函数调用、可打断
**Gemini Live / 2.x Native Audio** | 原生音频 + 视频流输入，多语言
**Qwen2.5-Omni / Qwen3-Omni（开源）** | 文本 / 图像 / 音频 / 视频输入，文本 + 流式语音输出（Thinker–Talker）
**Moshi（Kyutai，开源）** | 全双工，7B，约 200 ms
**GLM-4-Voice、Step-Audio、Kimi-Audio、MiniCPM-o、Mini-Omni、LLaMA-Omni、Freeze-Omni、VITA、Baichuan-Omni** | 开源端到端语音 / 全模态
**级联开源方案** | Pipecat、LiveKit Agents、Vocode + Whisper / FunASR + LLM + CosyVoice / Kokoro
**豆包 / 通义 / 讯飞 / 小爱等** | 产品化实时语音

表中两列：系统、特点。

## 评估

维度 | 指标 / 基准
-- | --
**语音理解** | VoiceBench、**AIR-Bench**、MMAU、Big Bench Audio、SD-QA（口语问答）
**语音交互质量** | URO-Bench、VoxEval、**Full-Duplex-Bench**（打断 / 回应时机）
**延迟** | 端到端延迟（用户停说 → 模型首个音频）、打断响应时间
**语音质量** | MOS / UTMOS、WER（对合成语音转写），见 [语音合成 TTS](1127_LM_Speech_TTS.md)
**文本能力保持** | 语音模式下的 MMLU / 推理 / 工具调用分数（与文本模式对比的"语音差距"）
**情感 / 副语言** | EmoBench、VoxSentiment
**用户体验** | 自然度、打断体验、任务完成率

表中两列：维度、指标 / 基准。

## 挑战与风险

挑战 | 说明
-- | --
**"语音智商差距"** | 语音模式下推理 / 知识 / 指令遵循低于文本模式 → 数据与训练配方（交错文本—语音数据、Thinker 保持文本能力）
**数据稀缺** | 高质量语音对话数据远少于文本；合成语音数据（TTS）+ 真实录音混合
**幻觉与不一致** | 语音输出与文本思考不一致
**安全** | **语音克隆 / 冒充**、声纹滥用、语音越狱（用音频 / 超声指令注入），见 [红队测试与越狱](1163_LM_Safety_RedTeam.md)；需限制声音、水印，见 [水印与生成内容检测](1167_LM_Safety_Watermark.md)
**隐私** | 持续监听、语音数据保留，见 [隐私与数据泄露](1165_LM_Safety_Privacy.md)
**多语言 / 口音公平** | 不同口音识别率差异
**成本** | 实时流式推理资源占用高，见 [推理成本估算](1014_LM_Infer_CostEstimate.md)

表中两列：挑战、说明。

## 构建建议

1. **先用级联方案**把产品做出来（可控、可评估、成本低），把各段流式化与并行化压到 < 1 s；
2. 需要极致自然度与低延迟、情感交互时，再评估 **实时语音 API / 开源全模态模型**；
3. 关键业务逻辑（鉴权、支付、风控）放在**可审计的文本 / 工具层**，不要只靠语音模型；
4. **混合模式**：语音模型负责对话体验，复杂推理 / 工具交给文本 LLM（Agent）后台完成；
5. 评测要包含**打断、噪声、口音、长对话**场景；
6. 完整合规：录音告知、AI 身份披露、数据留存，见 [合规与监管概览](1160_LM_Safety_Regulation.md)。

## Reference

- [GPT-4o System Card](https://arxiv.org/abs/2410.21276)
- [Moshi: a speech-text foundation model for real-time dialogue](https://arxiv.org/abs/2410.00037)
- [Qwen2.5-Omni Technical Report](https://arxiv.org/abs/2503.20215)
- [GLM-4-Voice](https://arxiv.org/abs/2412.02612)
- [VoiceBench](https://arxiv.org/abs/2410.17196) / [Full-Duplex-Bench](https://arxiv.org/abs/2503.04721)
- [Pipecat](https://github.com/pipecat-ai/pipecat) / [LiveKit Agents](https://github.com/livekit/agents)

