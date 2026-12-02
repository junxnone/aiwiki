-----

| Title     | LM VLM VideoUnderstanding                              |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-02T12:12:57Z`                                 |
| Updated @ | `2026-12-02T12:12:57Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1118) |

-----

# 视频理解

视频 = **图像序列 + 时间 + 音频**。让 VLM 理解视频（描述、问答、定位事件、总结），难点是**数据量巨大**：一分钟 30
fps 视频有 1800 帧，直接展开会让上下文爆炸。属于 [LM RoadMap](0858_LM_RoadMap.md)，基础见
[LLaVA 类架构](1117_LM_VLM_LLaVA.md)。

## 核心挑战：token 爆炸

每帧产生 $N$ 个视觉 token（如 576），$T$ 帧共 $T\\cdot N$：

$$ n\_{\\text{video}}=T\\times N\_{\\text{frame}} $$

其中：$T$ 是采样帧数；$N\_{\\text{frame}}$ 是每帧视觉 token 数。32 帧 × 576 = 18K token；1
小时视频即使 1 fps 也有 3600 帧。需要**采样、压缩、检索**才能处理，见
[长上下文推理](1012_LM_Infer_LongContext.md)。

## 技术路线

``` mermaid
flowchart TD
    V["视频（含音频）"] --> S["帧采样：均匀 / 关键帧 / 自适应"]
    S --> E["逐帧视觉编码（ViT）"]
    E --> C["时空压缩：池化 / 合并 / 重采样 / 3D 卷积"]
    C --> L["LLM：视觉 token + 时间信息 + 文本（+ ASR 转写）"]
    V --> A["音频：ASR 转写 / 音频编码"] --> L
```

图中：先抽帧编码，再做时空压缩以控制 token 数，最后与文本、语音转写一起送入 LLM。

### 1\. 帧采样

| 策略                      | 说明                               |
| ----------------------- | -------------------------------- |
| **均匀采样**                | 固定帧数（8 / 16 / 32 / 64），最简单       |
| **固定 fps**              | 如 1–2 fps；长视频帧数多                 |
| **关键帧 / 镜头检测**          | 场景切换处取帧，减少冗余                     |
| **问题感知选帧**              | 用 CLIP 相似度挑与问题最相关的帧（Q-Frame、AKS） |
| **自适应 fps（Qwen2.5-VL）** | 动态帧率 + 绝对时间编码                    |

### 2\. 时空压缩

| 方法                       | 说明                                                     |
| ------------------------ | ------------------------------------------------------ |
| **空间池化 / Pixel Shuffle** | 每帧降到 64–196 token（LLaVA-Video、InternVL）                |
| **时间合并**                 | 相邻相似帧 / token 合并，去冗余（Chat-UniVi、FastVID）               |
| **3D patch / 时空 ViT**    | 把相邻 2 帧 × 空间 patch 合成一个 token（Qwen2-VL 的 3D 卷积式 patch） |
| **Q-Former / Resampler** | 固定数量的 query 汇总视频（Video-LLaMA、Video-ChatGPT）            |
| **SlowFast**             | 少量帧高分辨率（Slow）+ 多帧低分辨率（Fast）（LLaVA-Video SlowFast）      |
| **Token 剪枝（按重要性）**       | 注意力 / 运动显著性                                            |

### 3\. 时间建模

  - **位置 / 时间编码**：帧索引、**绝对时间戳**（Qwen2.5-VL 把时间对齐到真实秒数，使"第 3 分 20
    秒发生了什么"可定位）、**M-RoPE** 的时间维；
  - 文本中插入时间标记（`<t=12.5s>`）；
  - **时序定位（Temporal Grounding）**：输出事件的起止时间（TimeChat、VTimeLLM）。

### 4\. 音频与多模态融合

  - **ASR 转写**（Whisper）+ 时间戳拼入提示——最实用，见 [语音识别
    ASR](1126_LM_Speech_ASR.md)；
  - **音频编码器**直连 LLM（Qwen2-Audio / Qwen2.5-Omni、Video-LLaMA 的 Audio
    Branch、Gemini 原生音频）；
  - **全模态模型**统一处理视频 + 音频 + 文本，见 [全模态与实时语音](1128_LM_Speech_Omni.md)。

### 5\. 长视频（分钟 – 小时）

| 方案                    | 说明                                                                          |
| --------------------- | --------------------------------------------------------------------------- |
| **长上下文模型直读**          | Gemini 1.5 / 2.x 支持百万 token（约 1 小时视频）；开源 LongVA、LongVILA、Video-XL           |
| **检索增强（Video RAG）**   | 切段 → 每段生成字幕 / 摘要 + 嵌入 → 按问题检索相关片段再回答，见 [多模态 RAG](1081_LM_RAG_Multimodal.md) |
| **分层摘要 / Map-Reduce** | 分段描述 → 汇总，见 [文档处理与摘要](1105_LM_App_Summarization.md)                         |
| **Agent 式探索**         | LLM 迭代决定看哪些片段（VideoAgent、Video-RAG 代理）                                      |

## 代表模型

  - **Video-LLaVA / LLaVA-Video / LLaVA-OneVision**：LLaVA 系的视频扩展；
  - **Qwen2-VL / Qwen2.5-VL**：原生视频输入、动态帧率、绝对时间编码，见 [Qwen-VL 与
    InternVL](1119_LM_VLM_QwenVLInternVL.md)；
  - **InternVideo2 / InternVL**；**VideoLLaMA
    2/3**、**MiniCPM-V**、**VideoChat**；
  - **Gemini 1.5/2.x、GPT-4o、Claude**（闭源，视频 / 帧输入）；
  - 视频理解基础模型：InternVideo、VideoMAE、V-JEPA（自监督视频表征）。

## 评测

| 基准                                   | 内容                                 |
| ------------------------------------ | ---------------------------------- |
| **Video-MME**                        | 综合视频理解，短 / 中 / 长（至 1 小时），含字幕 / 无字幕 |
| **MVBench**                          | 20 个时序理解任务                         |
| **EgoSchema**                        | 3 分钟第一视角长视频推理                      |
| **LongVideoBench / MLVU / LVBench**  | 长视频                                |
| **ActivityNet-QA、MSRVTT-QA、NExT-QA** | 视频问答                               |
| **Charades-STA / QVHighlights**      | 时序定位 / 高光检测                        |
| **TempCompass / Vinoground**         | 时序（动作顺序、速度）的细粒度理解                  |

表中两列：基准、内容。见 [多模态评测](1125_LM_VLM_Benchmarks.md)。

常见发现：许多"视频"任务**靠几帧静态画面 + 常识就能答对**，真正需要**时序推理**的题目表现仍弱（顺序、因果、计数、速度）。

## 工程要点

1.  **帧数与分辨率的权衡**：优先保证**关键帧质量**而非堆帧数；问题相关选帧通常优于均匀；
2.  **成本**：视觉 token 多，Prefill 重；缓存已编码的帧特征，多次提问复用，见 [Prefix
    Cache](1002_LM_Infer_PrefixCache.md)；
3.  **预处理**：`ffmpeg` / `decord` 抽帧，统一分辨率与 fps；
4.  **音视频同步**：时间戳对齐；
5.  **隐私与合规**：视频含人脸 / 车牌 / 场所信息，见 [隐私与数据泄露](1165_LM_Safety_Privacy.md)；
6.  **延迟**：实时场景（监控、直播）需流式处理与滑动窗口记忆（VideoLLM-online、StreamingVLM）；
7.  **幻觉**：对未出现事件的描述，需约束与评测。

<!-- end list -->

``` python
# 以 Qwen2.5-VL 为例：视频输入（概念代码）
messages = [{"role": "user", "content": [
    {"type": "video", "video": "file:///data/clip.mp4", "max_pixels": 360*420, "fps": 1.0},
    {"type": "text", "text": "按时间顺序列出视频中发生的事件，并给出每个事件的起止秒数。"}]}]
```

## Reference

  - [Video-LLaVA](https://arxiv.org/abs/2311.10122) /
    [LLaVA-Video](https://arxiv.org/abs/2410.02713)
  - [Qwen2.5-VL](https://arxiv.org/abs/2502.13923)
  - [Video-MME](https://arxiv.org/abs/2405.21075) /
    [MVBench](https://arxiv.org/abs/2311.17005)
  - [A Survey on Video-LLMs](https://arxiv.org/abs/2312.17432)
  - [LongVA: Long Context Transfer from Language to
    Vision](https://arxiv.org/abs/2406.16852)
