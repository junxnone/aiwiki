---
Title | LM RoadMap
-- | --
Created @ | `2026-12-02T09:52:45Z`
Updated @| `2026-12-02T15:06:53Z`
Labels | ``
Edit @| [here](https://github.com/junxnone/aiwiki/issues/858)

---
# [LM RoadMap](https://junxnone.github.io/jstools/mdfishbone/?md=https://junxnone.github.io/aiwiki/0858_LM_RoadMap.md&base=https://junxnone.github.io/aiwiki/%23)
# [LM RoadMap](https://junxnone.github.io/jstools/mdfishbone/?md=https://junxnone.github.io/aiwiki/0858_LM_RoadMap.md&base=https://junxnone.github.io/aiwiki/%23)


> 大模型（LLM / LMM / 生成模型）学习路线：从**基础与全局**，到**训练、微调与对齐、推理、压缩优化、部署服务**，再到**应用开发（RAG / Agent）、多模态与生成、评估与安全**。已有文章直接链接，`[ ]` 是规划中尚未成文的内容。
> 大模型（LLM / LMM / 生成模型）学习路线：从**基础与全局**，到**训练、微调与对齐、推理、压缩优化、部署服务**，再到**应用开发（RAG / Agent）、多模态与生成、评估与安全**。已有文章直接链接，`[ ]` 是规划中尚未成文的内容。


## 1 入门与全局
## 1 入门与全局


- 总览
- 总览
  - [x] [大模型](/0408_LM)
  - [x] [大模型](/0408_LM)
  - [x] [LM Lifecycle](/0817_LM_Lifecycle)
  - [x] [LM Lifecycle](/0817_LM_Lifecycle)
  - [x] [大模型分布图](/0498_LM_map)
  - [x] [大模型分布图](/0498_LM_map)
  - [x] [Large Language Models](/0446_LM_LLMs)
  - [x] [Large Language Models](/0446_LM_LLMs)
  - [x] [大模型相关工具](/0497_LM_Tools)
  - [x] [大模型相关工具](/0497_LM_Tools)
  - [x] [大模型发展简史](/0860_LM_Intro_History)
  - [x] [大模型发展简史](/0860_LM_Intro_History)
  - [x] [GPT 系列演进](/0861_LM_Intro_GPTEvolution)
  - [x] [GPT 系列演进](/0861_LM_Intro_GPTEvolution)
  - [x] [开源与闭源模型对比](/0862_LM_Intro_OpenClosed)
  - [x] [开源与闭源模型对比](/0862_LM_Intro_OpenClosed)
  - [x] [大模型术语速查](/0863_LM_Intro_Glossary)
  - [x] [大模型术语速查](/0863_LM_Intro_Glossary)
  - [x] [如何选择模型](/0864_LM_Intro_ModelSelection)
  - [x] [如何选择模型](/0864_LM_Intro_ModelSelection)
  - [x] [模型选型决策树](/0865_LM_Intro_SelectionTree)
  - [x] [模型选型决策树](/0865_LM_Intro_SelectionTree)
  - [x] [模型与硬件匹配](/0866_LM_Intro_HardwareMatch)
  - [x] [模型与硬件匹配](/0866_LM_Intro_HardwareMatch)
  - [x] [大模型学习路径](/0867_LM_Intro_LearningPath)
  - [x] [大模型学习路径](/0867_LM_Intro_LearningPath)
  - [x] [主流厂商与模型生态](/0868_LM_Intro_Vendors)
  - [x] [主流厂商与模型生态](/0868_LM_Intro_Vendors)
  - [x] [国产大模型概览](/0869_LM_Intro_ChineseLLMs)
  - [x] [国产大模型概览](/0869_LM_Intro_ChineseLLMs)
  - [x] [商业模式与 API 计费](/0870_LM_Intro_APIPricing)
  - [x] [商业模式与 API 计费](/0870_LM_Intro_APIPricing)
  - [x] [大模型行业应用概览](/0871_LM_Intro_Industries)
  - [x] [大模型行业应用概览](/0871_LM_Intro_Industries)
- 能力与边界
- 能力与边界
  - [x] [涌现能力与 Scaling Law](/0872_LM_Intro_Emergence)
  - [x] [涌现能力与 Scaling Law](/0872_LM_Intro_Emergence)
  - [x] [大模型能做什么](/0873_LM_Intro_Capabilities)
  - [x] [大模型能做什么](/0873_LM_Intro_Capabilities)
  - [x] [大模型的局限与幻觉](/0874_LM_Intro_Limitations)
  - [x] [大模型的局限与幻觉](/0874_LM_Intro_Limitations)
  - [x] [上下文窗口与记忆](/0875_LM_Intro_ContextWindow)
  - [x] [上下文窗口与记忆](/0875_LM_Intro_ContextWindow)
  - [x] [语言模型 vs 基础模型](/0876_LM_Intro_FoundationModel)
  - [x] [语言模型 vs 基础模型](/0876_LM_Intro_FoundationModel)
  - [x] [预训练 微调 对齐三阶段](/0877_LM_Intro_ThreeStages)
  - [x] [预训练 微调 对齐三阶段](/0877_LM_Intro_ThreeStages)
  - [x] [大模型与传统 NLP 的区别](/0878_LM_Intro_VsNLP)
  - [x] [大模型与传统 NLP 的区别](/0878_LM_Intro_VsNLP)
- 模型规模
- 模型规模
  - [x] [LLM Parameters](/0502_LM_LLMs_Parameters)
  - [x] [LLM Parameters](/0502_LM_LLMs_Parameters)
  - [x] [LLaMA](/0504_LM_LLMs_LLaMA)
  - [x] [LLaMA](/0504_LM_LLMs_LLaMA)
  - [x] [主流开源模型家族](/0879_LM_Intro_OpenModels)
  - [x] [主流开源模型家族](/0879_LM_Intro_OpenModels)
  - [x] [模型卡与许可证](/0880_LM_Intro_ModelCardLicense)
  - [x] [模型卡与许可证](/0880_LM_Intro_ModelCardLicense)
  - [x] [Hugging Face 生态入门](/0881_LM_Intro_HuggingFace)
  - [x] [Hugging Face 生态入门](/0881_LM_Intro_HuggingFace)
  - [x] [模型下载与缓存管理](/0882_LM_Intro_ModelDownload)
  - [x] [模型下载与缓存管理](/0882_LM_Intro_ModelDownload)
- 第一个大模型实践
- 第一个大模型实践
  - [x] [本地运行大模型 Ollama](/0883_LM_Intro_Ollama)
  - [x] [本地运行大模型 Ollama](/0883_LM_Intro_Ollama)
  - [x] [Transformers 推理入门](/0884_LM_Intro_TransformersInfer)
  - [x] [Transformers 推理入门](/0884_LM_Intro_TransformersInfer)
  - [x] [调用在线 API 入门](/0885_LM_Intro_OnlineAPI)
  - [x] [调用在线 API 入门](/0885_LM_Intro_OnlineAPI)
  - [x] [入门项目 本地问答机器人](/0886_LM_Intro_QAProject)
  - [x] [入门项目 本地问答机器人](/0886_LM_Intro_QAProject)


## 2 基础知识
## 2 基础知识


- Transformer
- Transformer
  - [x] [Transformer](/0229_ML_Transformer)
  - [x] [Transformer](/0229_ML_Transformer)
  - [x] [Transformer Timeline](/0664_ML_Transformer_Timeline)
  - [x] [Transformer Timeline](/0664_ML_Transformer_Timeline)
  - [x] [Attention](/0210_ML_Attention)
  - [x] [Attention](/0210_ML_Attention)
  - [x] [MHA 多头注意力](/0500_ML_Attention_MHA)
  - [x] [MHA 多头注意力](/0500_ML_Attention_MHA)
  - [x] [SDPA](/0499_ML_Attention_SDPA)
  - [x] [SDPA](/0499_ML_Attention_SDPA)
  - [x] [位置编码](/0213_ML_Attention_PE)
  - [x] [位置编码](/0213_ML_Attention_PE)
  - [x] [Embedding](/0617_ML_Op_Embedding)
  - [x] [Embedding](/0617_ML_Op_Embedding)
  - [x] [Encoder 与 Decoder 架构](/0887_LM_Basics_EncoderDecoder)
  - [x] [Encoder 与 Decoder 架构](/0887_LM_Basics_EncoderDecoder)
  - [x] [残差连接与归一化](/0888_LM_Basics_ResidualNorm)
  - [x] [残差连接与归一化](/0888_LM_Basics_ResidualNorm)
  - [x] [FFN 与 SwiGLU](/0889_LM_Basics_FFNSwiGLU)
  - [x] [FFN 与 SwiGLU](/0889_LM_Basics_FFNSwiGLU)
  - [x] [Pre-LN 与 Post-LN](/0890_LM_Basics_PreLN)
  - [x] [Pre-LN 与 Post-LN](/0890_LM_Basics_PreLN)
  - [x] [RMSNorm](/0891_LM_Basics_RMSNorm)
  - [x] [RMSNorm](/0891_LM_Basics_RMSNorm)
  - [x] [GELU Swish 激活函数](/0892_LM_Basics_Activation)
  - [x] [GELU Swish 激活函数](/0892_LM_Basics_Activation)
  - [x] [Encoder-only BERT](/0893_LM_Basics_BERT)
  - [x] [Encoder-only BERT](/0893_LM_Basics_BERT)
  - [x] [Decoder-only GPT](/0894_LM_Basics_GPT)
  - [x] [Decoder-only GPT](/0894_LM_Basics_GPT)
  - [x] [Encoder-Decoder T5](/0895_LM_Basics_T5)
  - [x] [Encoder-Decoder T5](/0895_LM_Basics_T5)
  - [x] [RoPE 与 ALiBi](/0896_LM_Basics_RoPE)
  - [x] [RoPE 与 ALiBi](/0896_LM_Basics_RoPE)
  - [x] [MQA 与 GQA](/0897_LM_Basics_GQA)
  - [x] [MQA 与 GQA](/0897_LM_Basics_GQA)
  - [x] [MLA 多头潜在注意力](/0898_LM_Basics_MLA)
  - [x] [MLA 多头潜在注意力](/0898_LM_Basics_MLA)
  - [x] [滑动窗口注意力](/0899_LM_Basics_SlidingWindow)
  - [x] [滑动窗口注意力](/0899_LM_Basics_SlidingWindow)
  - [x] [注意力复杂度分析](/0900_LM_Basics_AttentionComplexity)
  - [x] [注意力复杂度分析](/0900_LM_Basics_AttentionComplexity)
  - [x] [KV 的内存占用计算](/0901_LM_Basics_KVMemory)
  - [x] [KV 的内存占用计算](/0901_LM_Basics_KVMemory)
- 语言建模
- 语言建模
  - [x] [自回归语言建模](/0902_LM_Basics_Autoregressive)
  - [x] [自回归语言建模](/0902_LM_Basics_Autoregressive)
  - [x] [困惑度 Perplexity](/0903_LM_Basics_Perplexity)
  - [x] [困惑度 Perplexity](/0903_LM_Basics_Perplexity)
  - [x] [Softmax 与温度](/0904_LM_Basics_SoftmaxTemperature)
  - [x] [Softmax 与温度](/0904_LM_Basics_SoftmaxTemperature)
  - [x] [采样策略 Top-k Top-p](/0905_LM_Basics_Sampling)
  - [x] [采样策略 Top-k Top-p](/0905_LM_Basics_Sampling)
  - [x] [Prompt 与上下文](/0906_LM_Basics_PromptContext)
  - [x] [Prompt 与上下文](/0906_LM_Basics_PromptContext)
  - [x] [语言模型的训练目标 CLM 与 MLM](/0907_LM_Basics_TrainingObjective)
  - [x] [语言模型的训练目标 CLM 与 MLM](/0907_LM_Basics_TrainingObjective)
  - [x] [交叉熵损失](/0908_LM_Basics_CrossEntropy)
  - [x] [交叉熵损失](/0908_LM_Basics_CrossEntropy)
  - [x] [词表与 Token 化概览](/0909_LM_Basics_Tokenization)
  - [x] [词表与 Token 化概览](/0909_LM_Basics_Tokenization)
  - [x] [BPE 与 SentencePiece](/0910_LM_Basics_BPE)
  - [x] [BPE 与 SentencePiece](/0910_LM_Basics_BPE)
- 模型规模估算
- 模型规模估算
  - [x] [参数量计算公式](/0911_LM_Basics_ParamCount)
  - [x] [参数量计算公式](/0911_LM_Basics_ParamCount)
  - [x] [训练 FLOPs 估算](/0912_LM_Basics_TrainFLOPs)
  - [x] [训练 FLOPs 估算](/0912_LM_Basics_TrainFLOPs)
  - [x] [显存占用估算](/0913_LM_Basics_MemoryEstimate)
  - [x] [显存占用估算](/0913_LM_Basics_MemoryEstimate)
- 深度学习前置
- 深度学习前置
  - [x] [反向传播与梯度](/0914_LM_Basics_Backprop)
  - [x] [反向传播与梯度](/0914_LM_Basics_Backprop)
  - [x] [优化器 SGD 与 Adam](/0915_LM_Basics_Optimizers)
  - [x] [优化器 SGD 与 Adam](/0915_LM_Basics_Optimizers)
  - [x] [混合精度 FP16 BF16](/0916_LM_Basics_MixedPrecision)
  - [x] [混合精度 FP16 BF16](/0916_LM_Basics_MixedPrecision)
  - [x] [GPU 显存与算力基础](/0917_LM_Basics_GPUBasics)
  - [x] [GPU 显存与算力基础](/0917_LM_Basics_GPUBasics)
  - [x] [CUDA 与 GPU 架构入门](/0918_LM_Basics_CUDA)
  - [x] [CUDA 与 GPU 架构入门](/0918_LM_Basics_CUDA)
  - [x] [Tensor Core 与算力单位](/0919_LM_Basics_TensorCore)
  - [x] [Tensor Core 与算力单位](/0919_LM_Basics_TensorCore)
  - [x] [HBM 带宽与 Roofline](/0920_LM_Basics_Roofline)
  - [x] [HBM 带宽与 Roofline](/0920_LM_Basics_Roofline)


## 3 预训练
## 3 预训练


- 总览
- 总览
  - [x] [LM Train](/0818_LM_Train)
  - [x] [LM Train](/0818_LM_Train)
  - [x] [Train Data](/0821_LM_Train_Data)
  - [x] [Train Data](/0821_LM_Train_Data)
  - [x] [Train Tokenizer](/0822_LM_Train_Tokenizer)
  - [x] [Train Tokenizer](/0822_LM_Train_Tokenizer)
  - [x] [Train Architecture](/0823_LM_Train_Architecture)
  - [x] [Train Architecture](/0823_LM_Train_Architecture)
  - [x] [Train MoE](/0828_LM_Train_MoE)
  - [x] [Train MoE](/0828_LM_Train_MoE)
  - [x] [Train Pretrain](/0824_LM_Train_Pretrain)
  - [x] [Train Pretrain](/0824_LM_Train_Pretrain)
- 数据
- 数据
  - [x] [数据清洗与去重](/0921_LM_Train_DataCleaning)
  - [x] [数据清洗与去重](/0921_LM_Train_DataCleaning)
  - [x] [数据配比与课程学习](/0922_LM_Train_DataMixing)
  - [x] [数据配比与课程学习](/0922_LM_Train_DataMixing)
  - [x] [合成数据](/0923_LM_Train_SyntheticData)
  - [x] [合成数据](/0923_LM_Train_SyntheticData)
  - [x] [数据质量评估](/0924_LM_Train_DataQuality)
  - [x] [数据质量评估](/0924_LM_Train_DataQuality)
  - [x] [版权与数据合规](/0925_LM_Train_DataCompliance)
  - [x] [版权与数据合规](/0925_LM_Train_DataCompliance)
  - [x] [网页爬取与 Common Crawl](/0926_LM_Train_CommonCrawl)
  - [x] [网页爬取与 Common Crawl](/0926_LM_Train_CommonCrawl)
  - [x] [语料格式与存储](/0927_LM_Train_CorpusFormat)
  - [x] [语料格式与存储](/0927_LM_Train_CorpusFormat)
  - [x] [数据去毒与过滤](/0928_LM_Train_DataFiltering)
  - [x] [数据去毒与过滤](/0928_LM_Train_DataFiltering)
  - [x] [多语言与代码数据](/0929_LM_Train_MultilingualCode)
  - [x] [多语言与代码数据](/0929_LM_Train_MultilingualCode)
  - [x] [数据 Tokenize 与打包](/0930_LM_Train_DataPacking)
  - [x] [数据 Tokenize 与打包](/0930_LM_Train_DataPacking)
- 规模与效率
- 规模与效率
  - [x] [Scaling Law 与算力预算](/0931_LM_Train_ScalingLaw)
  - [x] [Scaling Law 与算力预算](/0931_LM_Train_ScalingLaw)
  - [x] [Chinchilla 最优配比](/0932_LM_Train_Chinchilla)
  - [x] [Chinchilla 最优配比](/0932_LM_Train_Chinchilla)
  - [x] [Epoch 与过训练](/0934_LM_Train_Overtraining)
  - [x] [Epoch 与过训练](/0934_LM_Train_Overtraining)
  - [x] [小模型消融实验](/0939_LM_Train_Ablation)
  - [x] [小模型消融实验](/0939_LM_Train_Ablation)
  - [x] [学习率调度与预热](/0942_LM_Train_LRSchedule)
  - [x] [学习率调度与预热](/0942_LM_Train_LRSchedule)
  - [x] [批大小与梯度累积](/0944_LM_Train_BatchSize)
  - [x] [批大小与梯度累积](/0944_LM_Train_BatchSize)
  - [x] [损失曲线解读](/0947_LM_Train_LossCurve)
  - [x] [损失曲线解读](/0947_LM_Train_LossCurve)
  - [x] [Train Optimizer](/0830_LM_Train_Optimizer)
  - [x] [Train Optimizer](/0830_LM_Train_Optimizer)
  - [x] [Train Efficiency](/0826_LM_Train_Efficiency)
  - [x] [Train Efficiency](/0826_LM_Train_Efficiency)
  - [x] [Train Stability](/0831_LM_Train_Stability)
  - [x] [Train Stability](/0831_LM_Train_Stability)
  - [x] [Train LongContext](/0829_LM_Train_LongContext)
  - [x] [Train LongContext](/0829_LM_Train_LongContext)
- 分布式训练
- 分布式训练
  - [x] [Train Distributed](/0825_LM_Train_Distributed)
  - [x] [Train Distributed](/0825_LM_Train_Distributed)
  - [x] [Train Cluster](/0832_LM_Train_Cluster)
  - [x] [Train Cluster](/0832_LM_Train_Cluster)
  - [x] [数据并行与 ZeRO FSDP](/0949_LM_Train_ZeROFSDP)
  - [x] [数据并行与 ZeRO FSDP](/0949_LM_Train_ZeROFSDP)
  - [x] [张量并行与流水线并行](/0950_LM_Train_TPPP)
  - [x] [张量并行与流水线并行](/0950_LM_Train_TPPP)
  - [x] [断点续训与容错](/0951_LM_Train_Checkpoint)
  - [x] [断点续训与容错](/0951_LM_Train_Checkpoint)
  - [x] [训练监控与排错](/0952_LM_Train_Monitoring)
  - [x] [训练监控与排错](/0952_LM_Train_Monitoring)
  - [x] [梯度裁剪与溢出](/0953_LM_Train_GradClip)
  - [x] [梯度裁剪与溢出](/0953_LM_Train_GradClip)
  - [x] [Loss Spike 排查](/0954_LM_Train_LossSpike)
  - [x] [Loss Spike 排查](/0954_LM_Train_LossSpike)
  - [x] [训练吞吐 MFU](/0955_LM_Train_MFU)
  - [x] [训练吞吐 MFU](/0955_LM_Train_MFU)
  - [x] [DeepSpeed 与 Megatron](/0956_LM_Train_DeepSpeedMegatron)
  - [x] [DeepSpeed 与 Megatron](/0956_LM_Train_DeepSpeedMegatron)
  - [x] [通信 NCCL 与拓扑](/0957_LM_Train_NCCL)
  - [x] [通信 NCCL 与拓扑](/0957_LM_Train_NCCL)
  - [x] [检查点格式转换](/0958_LM_Train_CheckpointConvert)
  - [x] [检查点格式转换](/0958_LM_Train_CheckpointConvert)
- 评估
- 评估
  - [x] [Train Eval](/0827_LM_Train_Eval)
  - [x] [Train Eval](/0827_LM_Train_Eval)
  - [x] [LLMs Metrics](/0503_LM_LLMs_Metrics)
  - [x] [LLMs Metrics](/0503_LM_LLMs_Metrics)
  - [x] [预训练复现与小模型实验](/0959_LM_Train_SmallPretrain)
  - [x] [预训练复现与小模型实验](/0959_LM_Train_SmallPretrain)


## 4 微调与对齐
## 4 微调与对齐


- 总览
- 总览
  - [x] [大模型微调](/0410_LM_FT)
  - [x] [大模型微调](/0410_LM_FT)
  - [x] [全参数微调与参数高效微调](/0960_LM_FT_FullVsPEFT)
  - [x] [全参数微调与参数高效微调](/0960_LM_FT_FullVsPEFT)
  - [x] [微调数据构造](/0961_LM_FT_DataConstruction)
  - [x] [微调数据构造](/0961_LM_FT_DataConstruction)
  - [x] [指令微调 SFT 实践](/0962_LM_FT_SFT)
  - [x] [指令微调 SFT 实践](/0962_LM_FT_SFT)
  - [x] [持续预训练](/0963_LM_FT_ContinualPretrain)
  - [x] [持续预训练](/0963_LM_FT_ContinualPretrain)
  - [x] [灾难性遗忘](/0964_LM_FT_Forgetting)
  - [x] [灾难性遗忘](/0964_LM_FT_Forgetting)
  - [x] [数据混合与领域适配](/0965_LM_FT_DomainAdaptation)
  - [x] [数据混合与领域适配](/0965_LM_FT_DomainAdaptation)
  - [x] [多任务微调](/0966_LM_FT_MultiTask)
  - [x] [多任务微调](/0966_LM_FT_MultiTask)
  - [x] [长上下文微调](/0967_LM_FT_LongContext)
  - [x] [长上下文微调](/0967_LM_FT_LongContext)
  - [x] [词表扩展与中文化](/0968_LM_FT_VocabExtension)
  - [x] [词表扩展与中文化](/0968_LM_FT_VocabExtension)
  - [x] [领域模型构建流程](/0969_LM_FT_DomainModel)
  - [x] [领域模型构建流程](/0969_LM_FT_DomainModel)
- 参数高效微调
- 参数高效微调
  - [x] [Adapter](/0412_LM_FT_Adapter)
  - [x] [Adapter](/0412_LM_FT_Adapter)
  - [x] [AdapterFusion](/0571_LM_FT_AdapterFusion)
  - [x] [AdapterFusion](/0571_LM_FT_AdapterFusion)
  - [x] [Prefix Tuning](/0411_LM_FT_PrefixTuning)
  - [x] [Prefix Tuning](/0411_LM_FT_PrefixTuning)
  - [x] [LoRA](/0406_LM_FT_LoRA)
  - [x] [LoRA](/0406_LM_FT_LoRA)
  - [x] [AdaLoRA](/0491_LM_FT_AdaLoRA)
  - [x] [AdaLoRA](/0491_LM_FT_AdaLoRA)
  - [x] [QLoRA](/0567_LM_FT_QLoRA)
  - [x] [QLoRA](/0567_LM_FT_QLoRA)
  - [x] [IA3](/0494_LM_FT_IA3)
  - [x] [IA3](/0494_LM_FT_IA3)
  - [x] [LoHa](/0492_LM_FT_LoHa)
  - [x] [LoHa](/0492_LM_FT_LoHa)
  - [x] [LoKr](/0493_LM_FT_LoKr)
  - [x] [LoKr](/0493_LM_FT_LoKr)
  - [x] [OFT](/0495_LM_FT_OFT)
  - [x] [OFT](/0495_LM_FT_OFT)
  - [x] [GaLore ReLoRA](/0569_LM_FT_GaLoreReLoRA)
  - [x] [GaLore ReLoRA](/0569_LM_FT_GaLoreReLoRA)
  - [x] [Prompt Tuning](/0970_LM_FT_PromptTuning)
  - [x] [Prompt Tuning](/0970_LM_FT_PromptTuning)
  - [x] [P-Tuning](/0971_LM_FT_PTuning)
  - [x] [P-Tuning](/0971_LM_FT_PTuning)
  - [x] [LoRA 秩与目标层选择](/0972_LM_FT_LoRARank)
  - [x] [LoRA 秩与目标层选择](/0972_LM_FT_LoRARank)
  - [x] [DoRA 与 LoRA+](/0973_LM_FT_DoRA)
  - [x] [DoRA 与 LoRA+](/0973_LM_FT_DoRA)
  - [x] [量化感知微调](/0974_LM_FT_QAT)
  - [x] [量化感知微调](/0974_LM_FT_QAT)
- 对齐与推理
- 对齐与推理
  - [x] [大模型对齐](/0568_LM_FT_Alignment)
  - [x] [大模型对齐](/0568_LM_FT_Alignment)
  - [x] [Reasoning](/0833_LM_FT_Reasoning)
  - [x] [Reasoning](/0833_LM_FT_Reasoning)
  - [x] [RLHF 与 PPO](/0975_LM_FT_RLHF)
  - [x] [RLHF 与 PPO](/0975_LM_FT_RLHF)
  - [x] [DPO 与偏好优化](/0976_LM_FT_DPO)
  - [x] [DPO 与偏好优化](/0976_LM_FT_DPO)
  - [x] [GRPO 与 RLVR](/0977_LM_FT_GRPO)
  - [x] [GRPO 与 RLVR](/0977_LM_FT_GRPO)
  - [x] [奖励模型](/0978_LM_FT_RewardModel)
  - [x] [奖励模型](/0978_LM_FT_RewardModel)
  - [x] [偏好数据采集与标注](/0979_LM_FT_PreferenceData)
  - [x] [偏好数据采集与标注](/0979_LM_FT_PreferenceData)
  - [x] [RLAIF 与 Constitutional AI](/0980_LM_FT_RLAIF)
  - [x] [RLAIF 与 Constitutional AI](/0980_LM_FT_RLAIF)
  - [x] [KTO ORPO SimPO](/0981_LM_FT_KTOORPO)
  - [x] [KTO ORPO SimPO](/0981_LM_FT_KTOORPO)
  - [x] [PPO 实现细节](/0982_LM_FT_PPODetails)
  - [x] [PPO 实现细节](/0982_LM_FT_PPODetails)
  - [x] [奖励黑客与过优化](/0983_LM_FT_RewardHacking)
  - [x] [奖励黑客与过优化](/0983_LM_FT_RewardHacking)
  - [x] [过程奖励 PRM](/0984_LM_FT_PRM)
  - [x] [过程奖励 PRM](/0984_LM_FT_PRM)
  - [x] [蒸馏式对齐](/0985_LM_FT_DistillAlignment)
  - [x] [蒸馏式对齐](/0985_LM_FT_DistillAlignment)
- 工程
- 工程
  - [x] [模型合并](/0573_LM_FT_ModelMerging)
  - [x] [模型合并](/0573_LM_FT_ModelMerging)
  - [x] [多 LoRA 部署](/0572_LM_FT_MultiLoRAServing)
  - [x] [多 LoRA 部署](/0572_LM_FT_MultiLoRAServing)
  - [x] [微调评估](/0574_LM_FT_Evaluation)
  - [x] [微调评估](/0574_LM_FT_Evaluation)
  - [x] [微调框架对比](/0986_LM_FT_Frameworks)
  - [x] [微调框架对比](/0986_LM_FT_Frameworks)
  - [x] [微调显存估算](/0987_LM_FT_MemoryEstimate)
  - [x] [微调显存估算](/0987_LM_FT_MemoryEstimate)
  - [x] [LLaMA-Factory 与 Unsloth](/0988_LM_FT_LLaMAFactory)
  - [x] [LLaMA-Factory 与 Unsloth](/0988_LM_FT_LLaMAFactory)
  - [x] [TRL 与 Axolotl](/0989_LM_FT_TRL)
  - [x] [TRL 与 Axolotl](/0989_LM_FT_TRL)
  - [x] [多卡微调 DeepSpeed](/0990_LM_FT_MultiGPU)
  - [x] [多卡微调 DeepSpeed](/0990_LM_FT_MultiGPU)
  - [x] [微调失败排查](/0991_LM_FT_Troubleshooting)
  - [x] [微调失败排查](/0991_LM_FT_Troubleshooting)
  - [x] [微调后的合并与导出](/0992_LM_FT_ExportMerge)
  - [x] [微调后的合并与导出](/0992_LM_FT_ExportMerge)


## 5 推理
## 5 推理


- 基础
- 基础
  - [x] [LM Infer](/0819_LM_Infer)
  - [x] [LM Infer](/0819_LM_Infer)
  - [x] [Infer Basics](/0834_LM_Infer_Basics)
  - [x] [Infer Basics](/0834_LM_Infer_Basics)
  - [x] [Infer Optimization](/0835_LM_Infer_Optimization)
  - [x] [Infer Optimization](/0835_LM_Infer_Optimization)
  - [x] [Prefill 与 Decode](/0993_LM_Infer_PrefillDecode)
  - [x] [Prefill 与 Decode](/0993_LM_Infer_PrefillDecode)
  - [x] [推理延迟与吞吐指标](/0994_LM_Infer_LatencyThroughput)
  - [x] [推理延迟与吞吐指标](/0994_LM_Infer_LatencyThroughput)
  - [x] [TTFT 与 TPOT](/0995_LM_Infer_TTFTTPOT)
  - [x] [TTFT 与 TPOT](/0995_LM_Infer_TTFTTPOT)
  - [x] [Roofline 与访存瓶颈](/0996_LM_Infer_MemoryBound)
  - [x] [Roofline 与访存瓶颈](/0996_LM_Infer_MemoryBound)
  - [x] [批处理与吞吐](/0997_LM_Infer_Batching)
  - [x] [批处理与吞吐](/0997_LM_Infer_Batching)
  - [x] [GPU 利用率分析](/0998_LM_Infer_GPUUtilization)
  - [x] [GPU 利用率分析](/0998_LM_Infer_GPUUtilization)
- 关键技术
- 关键技术
  - [x] [Infer KVCache](/0838_LM_Infer_KVCache)
  - [x] [Infer KVCache](/0838_LM_Infer_KVCache)
  - [x] [Infer Attention](/0839_LM_Infer_Attention)
  - [x] [Infer Attention](/0839_LM_Infer_Attention)
  - [x] [Infer Parallel](/0836_LM_Infer_Parallel)
  - [x] [Infer Parallel](/0836_LM_Infer_Parallel)
  - [x] [Infer Speculative](/0837_LM_Infer_Speculative)
  - [x] [Infer Speculative](/0837_LM_Infer_Speculative)
  - [x] [Infer StructuredOutput](/0840_LM_Infer_StructuredOutput)
  - [x] [Infer StructuredOutput](/0840_LM_Infer_StructuredOutput)
  - [x] [Infer CPU](/0841_LM_Infer_CPU)
  - [x] [Infer CPU](/0841_LM_Infer_CPU)
  - [x] [FlashAttention](/0999_LM_Infer_FlashAttention)
  - [x] [FlashAttention](/0999_LM_Infer_FlashAttention)
  - [x] [PagedAttention 与 vLLM](/1000_LM_Infer_PagedAttention)
  - [x] [PagedAttention 与 vLLM](/1000_LM_Infer_PagedAttention)
  - [x] [Continuous Batching](/1001_LM_Infer_ContinuousBatching)
  - [x] [Continuous Batching](/1001_LM_Infer_ContinuousBatching)
  - [x] [Prefix Cache](/1002_LM_Infer_PrefixCache)
  - [x] [Prefix Cache](/1002_LM_Infer_PrefixCache)
  - [x] [Prefill Decode 分离](/1003_LM_Infer_Disaggregation)
  - [x] [Prefill Decode 分离](/1003_LM_Infer_Disaggregation)
  - [x] [Chunked Prefill](/1004_LM_Infer_ChunkedPrefill)
  - [x] [Chunked Prefill](/1004_LM_Infer_ChunkedPrefill)
  - [x] [RadixAttention](/1005_LM_Infer_RadixAttention)
  - [x] [RadixAttention](/1005_LM_Infer_RadixAttention)
  - [x] [KV Cache 卸载与分层](/1006_LM_Infer_KVOffload)
  - [x] [KV Cache 卸载与分层](/1006_LM_Infer_KVOffload)
  - [x] [LoRA 动态加载](/1007_LM_Infer_DynamicLoRA)
  - [x] [LoRA 动态加载](/1007_LM_Infer_DynamicLoRA)
  - [x] [长序列调度与抢占](/1008_LM_Infer_Scheduling)
  - [x] [长序列调度与抢占](/1008_LM_Infer_Scheduling)
  - [x] [投机解码 Medusa EAGLE](/1009_LM_Infer_MedusaEAGLE)
  - [x] [投机解码 Medusa EAGLE](/1009_LM_Infer_MedusaEAGLE)
  - [x] [约束解码 Grammar](/1010_LM_Infer_GrammarDecoding)
  - [x] [约束解码 Grammar](/1010_LM_Infer_GrammarDecoding)
  - [x] [Logprobs 与采样实现](/1011_LM_Infer_Logprobs)
  - [x] [Logprobs 与采样实现](/1011_LM_Infer_Logprobs)
- 长上下文
- 长上下文
  - [x] [长上下文推理](/1012_LM_Infer_LongContext)
  - [x] [长上下文推理](/1012_LM_Infer_LongContext)
  - [x] [上下文压缩](/1013_LM_Infer_ContextCompression)
  - [x] [上下文压缩](/1013_LM_Infer_ContextCompression)
  - [x] [推理成本估算](/1014_LM_Infer_CostEstimate)
  - [x] [推理成本估算](/1014_LM_Infer_CostEstimate)
- 推理引擎
- 推理引擎
  - [x] [vLLM](/1015_LM_Infer_vLLM)
  - [x] [vLLM](/1015_LM_Infer_vLLM)
  - [x] [SGLang](/1016_LM_Infer_SGLang)
  - [x] [SGLang](/1016_LM_Infer_SGLang)
  - [x] [TensorRT-LLM](/1017_LM_Infer_TensorRTLLM)
  - [x] [TensorRT-LLM](/1017_LM_Infer_TensorRTLLM)
  - [x] [llama.cpp](/1018_LM_Infer_LlamaCpp)
  - [x] [llama.cpp](/1018_LM_Infer_LlamaCpp)
  - [x] [OpenVINO GenAI](/1019_LM_Infer_OpenVINOGenAI)
  - [x] [OpenVINO GenAI](/1019_LM_Infer_OpenVINOGenAI)
  - [x] [MLC LLM 与 ONNX Runtime](/1020_LM_Infer_MLCONNX)
  - [x] [MLC LLM 与 ONNX Runtime](/1020_LM_Infer_MLCONNX)
  - [x] [推理引擎选型](/1021_LM_Infer_EngineSelection)
  - [x] [推理引擎选型](/1021_LM_Infer_EngineSelection)


## 6 压缩与优化
## 6 压缩与优化


- 总览
- 总览
  - [x] [模型性能优化技术](/0471_MO)
  - [x] [模型性能优化技术](/0471_MO)
  - [x] [Model Precision](/0450_x_Model_Precision)
  - [x] [Model Precision](/0450_x_Model_Precision)
  - [x] [FLOPs Parameters 计算](/0026_Tools_FPCalculate)
  - [x] [FLOPs Parameters 计算](/0026_Tools_FPCalculate)
- 量化
- 量化
  - [x] [量化](/0312_MO_Quantization)
  - [x] [量化](/0312_MO_Quantization)
  - [x] [LLM 权重量化](/0706_MO_Quantization_LLM_Weight)
  - [x] [LLM 权重量化](/0706_MO_Quantization_LLM_Weight)
  - [x] [LLM 权重激活量化](/0707_MO_Quantization_LLM_WA)
  - [x] [LLM 权重激活量化](/0707_MO_Quantization_LLM_WA)
  - [x] [KV Cache 量化](/0708_MO_Quantization_KVCache)
  - [x] [KV Cache 量化](/0708_MO_Quantization_KVCache)
  - [x] [GPTQ 与 AWQ](/1022_MO_Quantization_LLM_GPTQAWQ)
  - [x] [GPTQ 与 AWQ](/1022_MO_Quantization_LLM_GPTQAWQ)
  - [x] [SmoothQuant](/1023_MO_Quantization_LLM_SmoothQuant)
  - [x] [SmoothQuant](/1023_MO_Quantization_LLM_SmoothQuant)
  - [x] [GGUF 与 llama.cpp](/1024_MO_Quantization_LLM_GGUF)
  - [x] [GGUF 与 llama.cpp](/1024_MO_Quantization_LLM_GGUF)
  - [x] [FP8 与 FP4 推理](/1025_MO_Quantization_LLM_FP8FP4)
  - [x] [FP8 与 FP4 推理](/1025_MO_Quantization_LLM_FP8FP4)
  - [x] [LLM.int8 与 NF4](/1026_MO_Quantization_LLM_Int8NF4)
  - [x] [LLM.int8 与 NF4](/1026_MO_Quantization_LLM_Int8NF4)
  - [x] [AQLM 与 QuIP 低比特](/1027_MO_Quantization_LLM_AQLMQuIP)
  - [x] [AQLM 与 QuIP 低比特](/1027_MO_Quantization_LLM_AQLMQuIP)
  - [x] [KV Cache 压缩](/1028_MO_Quantization_LLM_KVCompression)
  - [x] [KV Cache 压缩](/1028_MO_Quantization_LLM_KVCompression)
  - [x] [量化精度评估](/1029_MO_Quantization_LLM_Evaluation)
  - [x] [量化精度评估](/1029_MO_Quantization_LLM_Evaluation)
  - [x] [量化与吞吐实测](/1030_MO_Quantization_LLM_Benchmark)
  - [x] [量化与吞吐实测](/1030_MO_Quantization_LLM_Benchmark)
- 剪枝与蒸馏
- 剪枝与蒸馏
  - [x] [LLM 剪枝](/0814_MO_Pruning_LLM)
  - [x] [LLM 剪枝](/0814_MO_Pruning_LLM)
  - [x] [LLM 白盒蒸馏](/0696_MO_KD_LLM_WhiteBox)
  - [x] [LLM 白盒蒸馏](/0696_MO_KD_LLM_WhiteBox)
  - [x] [LLM 黑盒蒸馏](/0697_MO_KD_LLM_BlackBox)
  - [x] [LLM 黑盒蒸馏](/0697_MO_KD_LLM_BlackBox)
  - [x] [小模型 SLM](/1031_LM_Compress_SLM)
  - [x] [小模型 SLM](/1031_LM_Compress_SLM)
  - [x] [稀疏注意力](/1032_LM_Compress_SparseAttention)
  - [x] [稀疏注意力](/1032_LM_Compress_SparseAttention)
  - [x] [2:4 稀疏推理](/1033_MO_Pruning_LLM_Sparse24)
  - [x] [2:4 稀疏推理](/1033_MO_Pruning_LLM_Sparse24)
  - [x] [SparseGPT 与 Wanda](/1034_MO_Pruning_LLM_SparseGPTWanda)
  - [x] [SparseGPT 与 Wanda](/1034_MO_Pruning_LLM_SparseGPTWanda)
  - [x] [层剪枝与深度压缩](/1035_MO_Pruning_LLM_LayerPruning)
  - [x] [层剪枝与深度压缩](/1035_MO_Pruning_LLM_LayerPruning)
  - [x] [蒸馏小模型实战](/1036_MO_KD_LLM_Practice)
  - [x] [对抗蒸馏](/1193_MO_KD_LLM_Adversarial)
  - [x] [蒸馏小模型实战](/1036_MO_KD_LLM_Practice)
  - [x] [早退出与动态计算](/1037_LM_Compress_EarlyExit)
  - [x] [早退出与动态计算](/1037_LM_Compress_EarlyExit)
  - [x] [MoE 压缩](/1038_LM_Compress_MoE)
  - [x] [MoE 压缩](/1038_LM_Compress_MoE)
  - [x] [编译优化 torch.compile](/1039_MO_Compile_TorchCompile)
  - [x] [编译优化 torch.compile](/1039_MO_Compile_TorchCompile)
  - [x] [算子融合与 Triton](/1040_MO_Compile_Triton)
  - [x] [算子融合与 Triton](/1040_MO_Compile_Triton)
  - [x] [推理图优化](/1041_MO_Compile_GraphOptimization)
  - [x] [推理图优化](/1041_MO_Compile_GraphOptimization)


## 7 部署与服务
## 7 部署与服务


- 部署
- 部署
  - [x] [LM Deploy](/0820_LM_Deploy)
  - [x] [LM Deploy](/0820_LM_Deploy)
  - [x] [Deploy Sizing](/0844_LM_Deploy_Sizing)
  - [x] [Deploy Sizing](/0844_LM_Deploy_Sizing)
  - [x] [Deploy Format](/0843_LM_Deploy_Format)
  - [x] [Deploy Format](/0843_LM_Deploy_Format)
  - [x] [Deploy Frameworks](/0842_LM_Deploy_Frameworks)
  - [x] [Deploy Frameworks](/0842_LM_Deploy_Frameworks)
  - [x] [Deploy Service](/0845_LM_Deploy_Service)
  - [x] [Deploy Service](/0845_LM_Deploy_Service)
  - [x] [Deploy Gateway](/0851_LM_Deploy_Gateway)
  - [x] [Deploy Gateway](/0851_LM_Deploy_Gateway)
  - [x] [Deploy Kubernetes](/0850_LM_Deploy_Kubernetes)
  - [x] [Deploy Kubernetes](/0850_LM_Deploy_Kubernetes)
- 平台与场景
- 平台与场景
  - [x] [Deploy OpenVINO](/0848_LM_Deploy_OpenVINO)
  - [x] [Deploy OpenVINO](/0848_LM_Deploy_OpenVINO)
  - [x] [Deploy Edge](/0854_LM_Deploy_Edge)
  - [x] [Deploy Edge](/0854_LM_Deploy_Edge)
  - [x] [Deploy MultiModal](/0853_LM_Deploy_MultiModal)
  - [x] [Deploy MultiModal](/0853_LM_Deploy_MultiModal)
  - [x] [Deploy ToolCalling](/0852_LM_Deploy_ToolCalling)
  - [x] [Deploy ToolCalling](/0852_LM_Deploy_ToolCalling)
  - [x] [GPU 选型与成本](/1042_LM_Deploy_GPUSelection)
  - [x] [GPU 选型与成本](/1042_LM_Deploy_GPUSelection)
  - [x] [端侧与手机部署](/1043_LM_Deploy_Mobile)
  - [x] [端侧与手机部署](/1043_LM_Deploy_Mobile)
  - [x] [GPU 云服务选择](/1044_LM_Deploy_CloudGPU)
  - [x] [GPU 云服务选择](/1044_LM_Deploy_CloudGPU)
  - [x] [CPU 与 NPU 推理](/1045_LM_Deploy_CPUNPU)
  - [x] [CPU 与 NPU 推理](/1045_LM_Deploy_CPUNPU)
  - [x] [WebGPU 浏览器推理](/1046_LM_Deploy_WebGPU)
  - [x] [WebGPU 浏览器推理](/1046_LM_Deploy_WebGPU)
  - [x] [模型文件格式 safetensors GGUF](/1047_LM_Deploy_FileFormats)
  - [x] [模型文件格式 safetensors GGUF](/1047_LM_Deploy_FileFormats)
  - [x] [模型热更新](/1048_LM_Deploy_HotReload)
  - [x] [模型热更新](/1048_LM_Deploy_HotReload)
  - [x] [容器镜像与依赖](/1049_LM_Deploy_Container)
  - [x] [容器镜像与依赖](/1049_LM_Deploy_Container)
  - [x] [私有化部署方案](/1050_LM_Deploy_OnPremise)
  - [x] [私有化部署方案](/1050_LM_Deploy_OnPremise)
- 运维
- 运维
  - [x] [Deploy Ops](/0846_LM_Deploy_Ops)
  - [x] [Deploy Ops](/0846_LM_Deploy_Ops)
  - [x] [Deploy Safety](/0847_LM_Deploy_Safety)
  - [x] [Deploy Safety](/0847_LM_Deploy_Safety)
  - [x] [Deploy Benchmark](/0849_LM_Deploy_Benchmark)
  - [x] [Deploy Benchmark](/0849_LM_Deploy_Benchmark)
  - [x] [弹性伸缩与排队](/1051_LM_Deploy_Autoscaling)
  - [x] [弹性伸缩与排队](/1051_LM_Deploy_Autoscaling)
  - [x] [语义缓存](/1052_LM_Deploy_SemanticCache)
  - [x] [语义缓存](/1052_LM_Deploy_SemanticCache)
  - [x] [计费与限流](/1053_LM_Deploy_RateLimit)
  - [x] [计费与限流](/1053_LM_Deploy_RateLimit)
  - [x] [灰度与回滚](/1054_LM_Deploy_Canary)
  - [x] [灰度与回滚](/1054_LM_Deploy_Canary)
  - [x] [多模型路由](/1055_LM_Deploy_ModelRouting)
  - [x] [多模型路由](/1055_LM_Deploy_ModelRouting)
  - [x] [A/B 测试](/1056_LM_Deploy_ABTest)
  - [x] [A/B 测试](/1056_LM_Deploy_ABTest)
  - [x] [SLA 与容量规划](/1057_LM_Deploy_SLA)
  - [x] [SLA 与容量规划](/1057_LM_Deploy_SLA)
  - [x] [可观测 日志指标追踪](/1058_LM_Deploy_Observability)
  - [x] [可观测 日志指标追踪](/1058_LM_Deploy_Observability)
  - [x] [成本优化与削峰](/1059_LM_Deploy_CostOptimization)
  - [x] [成本优化与削峰](/1059_LM_Deploy_CostOptimization)
  - [x] [API 兼容 OpenAI 接口](/1060_LM_Deploy_OpenAIAPI)
  - [x] [API 兼容 OpenAI 接口](/1060_LM_Deploy_OpenAIAPI)
  - [x] [流式输出 SSE](/1061_LM_Deploy_Streaming)
  - [x] [流式输出 SSE](/1061_LM_Deploy_Streaming)
  - [x] [长任务与异步队列](/1062_LM_Deploy_AsyncQueue)
  - [x] [长任务与异步队列](/1062_LM_Deploy_AsyncQueue)


## 8 应用开发
## 8 应用开发


- Prompt
- Prompt
  - [x] [Prompt 工程基础](/1063_LM_Prompt_Basics)
  - [x] [Prompt 工程基础](/1063_LM_Prompt_Basics)
  - [x] [Few-shot 与 CoT](/1064_LM_Prompt_FewShotCoT)
  - [x] [Few-shot 与 CoT](/1064_LM_Prompt_FewShotCoT)
  - [x] [提示词模板与版本管理](/1065_LM_Prompt_Templates)
  - [x] [提示词模板与版本管理](/1065_LM_Prompt_Templates)
  - [x] [提示注入与防护](/1066_LM_Prompt_Injection)
  - [x] [提示注入与防护](/1066_LM_Prompt_Injection)
  - [x] [系统提示与角色设定](/1067_LM_Prompt_SystemPrompt)
  - [x] [系统提示与角色设定](/1067_LM_Prompt_SystemPrompt)
  - [x] [输出格式 JSON 与结构化](/1068_LM_Prompt_StructuredOutput)
  - [x] [输出格式 JSON 与结构化](/1068_LM_Prompt_StructuredOutput)
  - [x] [自我一致性与反思](/1069_LM_Prompt_SelfConsistency)
  - [x] [自我一致性与反思](/1069_LM_Prompt_SelfConsistency)
  - [x] [ReAct 与思维树](/1070_LM_Prompt_ReActToT)
  - [x] [ReAct 与思维树](/1070_LM_Prompt_ReActToT)
  - [x] [提示压缩与长文本](/1071_LM_Prompt_Compression)
  - [x] [提示压缩与长文本](/1071_LM_Prompt_Compression)
  - [x] [提示词评测与回归](/1072_LM_Prompt_Evaluation)
  - [x] [提示词评测与回归](/1072_LM_Prompt_Evaluation)
- RAG
- RAG
  - [x] [RAG](/0461_LM_RAG)
  - [x] [RAG](/0461_LM_RAG)
  - [x] [文档切分与 Embedding](/1073_LM_RAG_Chunking)
  - [x] [文档切分与 Embedding](/1073_LM_RAG_Chunking)
  - [x] [向量数据库](/1074_LM_RAG_VectorDB)
  - [x] [向量数据库](/1074_LM_RAG_VectorDB)
  - [x] [检索与重排序](/1075_LM_RAG_Rerank)
  - [x] [检索与重排序](/1075_LM_RAG_Rerank)
  - [x] [RAG 评估](/1076_LM_RAG_Evaluation)
  - [x] [RAG 评估](/1076_LM_RAG_Evaluation)
  - [x] [GraphRAG](/1077_LM_RAG_GraphRAG)
  - [x] [GraphRAG](/1077_LM_RAG_GraphRAG)
  - [x] [Embedding 模型选型](/1078_LM_RAG_EmbeddingModels)
  - [x] [Embedding 模型选型](/1078_LM_RAG_EmbeddingModels)
  - [x] [混合检索 BM25 加向量](/1079_LM_RAG_HybridSearch)
  - [x] [混合检索 BM25 加向量](/1079_LM_RAG_HybridSearch)
  - [x] [查询改写与扩展](/1080_LM_RAG_QueryRewrite)
  - [x] [查询改写与扩展](/1080_LM_RAG_QueryRewrite)
  - [x] [多模态 RAG](/1081_LM_RAG_Multimodal)
  - [x] [多模态 RAG](/1081_LM_RAG_Multimodal)
  - [x] [知识库构建流程](/1082_LM_RAG_KnowledgeBase)
  - [x] [知识库构建流程](/1082_LM_RAG_KnowledgeBase)
  - [x] [RAG 常见问题排查](/1083_LM_RAG_Troubleshooting)
  - [x] [RAG 常见问题排查](/1083_LM_RAG_Troubleshooting)
  - [x] [RAG 与微调的取舍](/1084_LM_RAG_VsFineTuning)
  - [x] [RAG 与微调的取舍](/1084_LM_RAG_VsFineTuning)
- Agent
- Agent
  - [x] [Function Calling](/1085_LM_Agent_FunctionCalling)
  - [x] [Function Calling](/1085_LM_Agent_FunctionCalling)
  - [x] [MCP 与工具协议](/1086_LM_Agent_MCP)
  - [x] [MCP 与工具协议](/1086_LM_Agent_MCP)
  - [x] [Agent 架构与规划](/1087_LM_Agent_Architecture)
  - [x] [Agent 架构与规划](/1087_LM_Agent_Architecture)
  - [x] [Agent 记忆](/1088_LM_Agent_Memory)
  - [x] [Agent 记忆](/1088_LM_Agent_Memory)
  - [x] [多 Agent 协作](/1089_LM_Agent_MultiAgent)
  - [x] [多 Agent 协作](/1089_LM_Agent_MultiAgent)
  - [x] [工作流编排](/1090_LM_Agent_Workflow)
  - [x] [工作流编排](/1090_LM_Agent_Workflow)
  - [x] [计划与反思](/1091_LM_Agent_PlanReflect)
  - [x] [计划与反思](/1091_LM_Agent_PlanReflect)
  - [x] [代码解释器与沙箱](/1092_LM_Agent_CodeSandbox)
  - [x] [代码解释器与沙箱](/1092_LM_Agent_CodeSandbox)
  - [x] [浏览器与电脑操控](/1093_LM_Agent_ComputerUse)
  - [x] [浏览器与电脑操控](/1093_LM_Agent_ComputerUse)
  - [x] [Agent 评测](/1094_LM_Agent_Evaluation)
  - [x] [Agent 评测](/1094_LM_Agent_Evaluation)
  - [x] [Agent 安全](/1095_LM_Agent_Security)
  - [x] [Agent 安全](/1095_LM_Agent_Security)
  - [x] [长期记忆与个性化](/1096_LM_Agent_LongTermMemory)
  - [x] [长期记忆与个性化](/1096_LM_Agent_LongTermMemory)
  - [x] [Multi-Agent 框架 AutoGen CrewAI](/1097_LM_Agent_Frameworks)
  - [x] [Multi-Agent 框架 AutoGen CrewAI](/1097_LM_Agent_Frameworks)
  - [x] [A2A 协议](/1098_LM_Agent_A2A)
  - [x] [A2A 协议](/1098_LM_Agent_A2A)
- 工程框架
- 工程框架
  - [x] [LangChain 与 LlamaIndex](/1099_LM_App_LangChain)
  - [x] [LangChain 与 LlamaIndex](/1099_LM_App_LangChain)
  - [x] [代码助手](/1100_LM_App_CodeAssistant)
  - [x] [代码助手](/1100_LM_App_CodeAssistant)
  - [x] [对话系统设计](/1101_LM_App_Chatbot)
  - [x] [对话系统设计](/1101_LM_App_Chatbot)
  - [x] [应用评测与观测](/1102_LM_App_Observability)
  - [x] [应用评测与观测](/1102_LM_App_Observability)
- 应用形态
- 应用形态
  - [x] [聊天机器人与客服](/1103_LM_App_CustomerService)
  - [x] [聊天机器人与客服](/1103_LM_App_CustomerService)
  - [x] [智能搜索与问答](/1104_LM_App_SmartSearch)
  - [x] [智能搜索与问答](/1104_LM_App_SmartSearch)
  - [x] [文档处理与摘要](/1105_LM_App_Summarization)
  - [x] [文档处理与摘要](/1105_LM_App_Summarization)
  - [x] [数据分析与 Text2SQL](/1106_LM_App_Text2SQL)
  - [x] [数据分析与 Text2SQL](/1106_LM_App_Text2SQL)
  - [x] [写作与翻译](/1107_LM_App_WritingTranslation)
  - [x] [写作与翻译](/1107_LM_App_WritingTranslation)
  - [x] [办公助手](/1108_LM_App_Copilot)
  - [x] [办公助手](/1108_LM_App_Copilot)
  - [x] [教育与医疗等行业应用](/1109_LM_App_VerticalDomains)
  - [x] [教育与医疗等行业应用](/1109_LM_App_VerticalDomains)
- 工程化
- 工程化
  - [x] [LLMOps 概览](/1110_LM_App_LLMOps)
  - [x] [LLMOps 概览](/1110_LM_App_LLMOps)
  - [x] [提示词与模型管理](/1111_LM_App_PromptModelManagement)
  - [x] [提示词与模型管理](/1111_LM_App_PromptModelManagement)
  - [x] [成本与延迟优化](/1112_LM_App_CostLatency)
  - [x] [成本与延迟优化](/1112_LM_App_CostLatency)
  - [x] [测试与持续评估](/1113_LM_App_ContinuousEval)
  - [x] [测试与持续评估](/1113_LM_App_ContinuousEval)
  - [x] [日志与用户反馈闭环](/1114_LM_App_FeedbackLoop)
  - [x] [日志与用户反馈闭环](/1114_LM_App_FeedbackLoop)


## 9 多模态与生成
## 9 多模态与生成


- 多模态
- 多模态
  - [x] [多模态大模型](/0505_LM_LMMs)
  - [x] [多模态大模型](/0505_LM_LMMs)
  - [x] [VLM](/0506_LM_VLM)
  - [x] [VLM](/0506_LM_VLM)
  - [x] [GLIP](/0463_LM_VLM_GLIP)
  - [x] [GLIP](/0463_LM_VLM_GLIP)
  - [x] [SAM](/0414_LM_VLM_SAM)
  - [x] [SAM](/0414_LM_VLM_SAM)
  - [x] [CLIP 对比学习](/1115_LM_VLM_CLIP)
  - [x] [CLIP 对比学习](/1115_LM_VLM_CLIP)
  - [x] [视觉编码器与投影层](/1116_LM_VLM_VisionEncoder)
  - [x] [视觉编码器与投影层](/1116_LM_VLM_VisionEncoder)
  - [x] [LLaVA 类架构](/1117_LM_VLM_LLaVA)
  - [x] [LLaVA 类架构](/1117_LM_VLM_LLaVA)
  - [x] [视频理解](/1118_LM_VLM_VideoUnderstanding)
  - [x] [视频理解](/1118_LM_VLM_VideoUnderstanding)
  - [x] [Qwen-VL 与 InternVL](/1119_LM_VLM_QwenVLInternVL)
  - [x] [Qwen-VL 与 InternVL](/1119_LM_VLM_QwenVLInternVL)
  - [x] [高分辨率与动态分辨率](/1120_LM_VLM_HighResolution)
  - [x] [高分辨率与动态分辨率](/1120_LM_VLM_HighResolution)
  - [x] [多模态预训练数据](/1121_LM_VLM_PretrainData)
  - [x] [多模态预训练数据](/1121_LM_VLM_PretrainData)
  - [x] [多模态对齐与指令](/1122_LM_VLM_InstructionTuning)
  - [x] [多模态对齐与指令](/1122_LM_VLM_InstructionTuning)
  - [x] [文档与 OCR 理解](/1123_LM_VLM_DocumentOCR)
  - [x] [文档与 OCR 理解](/1123_LM_VLM_DocumentOCR)
  - [x] [GUI 与屏幕理解](/1124_LM_VLM_GUIUnderstanding)
  - [x] [GUI 与屏幕理解](/1124_LM_VLM_GUIUnderstanding)
  - [x] [多模态评测](/1125_LM_VLM_Benchmarks)
  - [x] [多模态评测](/1125_LM_VLM_Benchmarks)
  - [x] [语音识别 ASR](/1126_LM_Speech_ASR)
  - [x] [语音识别 ASR](/1126_LM_Speech_ASR)
  - [x] [语音合成 TTS](/1127_LM_Speech_TTS)
  - [x] [语音合成 TTS](/1127_LM_Speech_TTS)
  - [x] [全模态与实时语音](/1128_LM_Speech_Omni)
  - [x] [全模态与实时语音](/1128_LM_Speech_Omni)
- 图像生成
- 图像生成
  - [x] [Diffusion Model](/0512_x_DM)
  - [x] [Diffusion Model](/0512_x_DM)
  - [x] [BLDM](/0514_x_DM_BLDM)
  - [x] [BLDM](/0514_x_DM_BLDM)
  - [x] [Stable Diffusion](/0402_LM_VLM_StableDiffusion)
  - [x] [Stable Diffusion](/0402_LM_VLM_StableDiffusion)
  - [x] [Stable Diffusion 原理](/0445_LM_VLM_StableDiffusion_Algos)
  - [x] [Stable Diffusion 原理](/0445_LM_VLM_StableDiffusion_Algos)
  - [x] [SD 应用 webui](/0440_LM_VLM_StableDiffusion_WebUI)
  - [x] [SD 应用 webui](/0440_LM_VLM_StableDiffusion_WebUI)
  - [x] [Latent Space](/0455_LM_VLM_LatentSpace)
  - [x] [Latent Space](/0455_LM_VLM_LatentSpace)
  - [x] [Imagen](/0413_LM_VLM_Imagen)
  - [x] [Imagen](/0413_LM_VLM_Imagen)
  - [x] [LaMa](/0404_LM_VLM_LaMa)
  - [x] [LaMa](/0404_LM_VLM_LaMa)
  - [x] [DragGAN](/0429_LM_VLM_DragGAN)
  - [x] [DragGAN](/0429_LM_VLM_DragGAN)
  - [x] [DreamBooth](/0405_LM_FT_DreamBooth)
  - [x] [DreamBooth](/0405_LM_FT_DreamBooth)
  - [x] [Textual Inversion](/0570_LM_FT_TextualInversion)
  - [x] [Textual Inversion](/0570_LM_FT_TextualInversion)
  - [x] [ControlNet](/1129_LM_Diffusion_ControlNet)
  - [x] [ControlNet](/1129_LM_Diffusion_ControlNet)
  - [x] [DiT 与 Flux](/1130_LM_Diffusion_DiTFlux)
  - [x] [DiT 与 Flux](/1130_LM_Diffusion_DiTFlux)
  - [x] [视频生成 Sora](/1131_LM_Diffusion_VideoGeneration)
  - [x] [视频生成 Sora](/1131_LM_Diffusion_VideoGeneration)
  - [x] [3D 生成](/1132_LM_Diffusion_3DGeneration)
  - [x] [3D 生成](/1132_LM_Diffusion_3DGeneration)
  - [x] [LoRA 在 SD 中的使用](/1133_LM_Diffusion_LoRA)
  - [x] [LoRA 在 SD 中的使用](/1133_LM_Diffusion_LoRA)
  - [x] [IP-Adapter](/1134_LM_Diffusion_IPAdapter)
  - [x] [IP-Adapter](/1134_LM_Diffusion_IPAdapter)
  - [x] [SDXL 与 SD3](/1135_LM_Diffusion_SDXLSD3)
  - [x] [SDXL 与 SD3](/1135_LM_Diffusion_SDXLSD3)
  - [x] [VAE 与 Latent 压缩](/1136_LM_Diffusion_VAE)
  - [x] [VAE 与 Latent 压缩](/1136_LM_Diffusion_VAE)
  - [x] [采样器与步数](/1137_LM_Diffusion_Samplers)
  - [x] [采样器与步数](/1137_LM_Diffusion_Samplers)
  - [x] [图像编辑 InstructPix2Pix](/1138_LM_Diffusion_ImageEditing)
  - [x] [图像编辑 InstructPix2Pix](/1138_LM_Diffusion_ImageEditing)
  - [x] [图像超分与修复](/1139_LM_Diffusion_SuperResolution)
  - [x] [图像超分与修复](/1139_LM_Diffusion_SuperResolution)
  - [x] [扩散模型加速 LCM](/1140_LM_Diffusion_LCM)
  - [x] [扩散模型加速 LCM](/1140_LM_Diffusion_LCM)
  - [x] [音乐与音频生成](/1141_LM_Diffusion_AudioGeneration)
  - [x] [音乐与音频生成](/1141_LM_Diffusion_AudioGeneration)
  - [x] [提示词与负向提示](/1142_LM_Diffusion_Prompting)
  - [x] [提示词与负向提示](/1142_LM_Diffusion_Prompting)
  - [x] [训练自己的扩散模型](/1143_LM_Diffusion_TrainOwn)
  - [x] [训练自己的扩散模型](/1143_LM_Diffusion_TrainOwn)
- AIGC
- AIGC
  - [x] [AIGC](/0374_Hot_AIGC)
  - [x] [AIGC](/0374_Hot_AIGC)
  - [x] [ChatGPT](/0373_Hot_AIGC_ChatGPT)
  - [x] [ChatGPT](/0373_Hot_AIGC_ChatGPT)
  - [x] [AIGC Tools](/0456_Hot_AIGC_Tools)
  - [x] [AIGC Tools](/0456_Hot_AIGC_Tools)
  - [x] [世界模型](/0566_Hot_WorldModel)
  - [x] [世界模型](/0566_Hot_WorldModel)
  - [x] [生成内容检测](/1144_LM_AIGC_Detection)
  - [x] [生成内容检测](/1144_LM_AIGC_Detection)


## 10 评估与安全
## 10 评估与安全


- 评估
- 评估
  - [x] [大模型评估总览](/1192_LM_Eval_Overview)
  - [x] [大模型评估总览](/1192_LM_Eval_Overview)
  - [x] [基准测试 MMLU 与 C-Eval](/1145_LM_Eval_MMLU)
  - [x] [基准测试 MMLU 与 C-Eval](/1145_LM_Eval_MMLU)
  - [x] [代码与数学评测](/1146_LM_Eval_CodeMath)
  - [x] [代码与数学评测](/1146_LM_Eval_CodeMath)
  - [x] [HELM 与 OpenCompass](/1147_LM_Eval_HELMOpenCompass)
  - [x] [HELM 与 OpenCompass](/1147_LM_Eval_HELMOpenCompass)
  - [x] [长上下文评测](/1148_LM_Eval_LongContext)
  - [x] [长上下文评测](/1148_LM_Eval_LongContext)
  - [x] [评测集构建](/1149_LM_Eval_DatasetConstruction)
  - [x] [评测集构建](/1149_LM_Eval_DatasetConstruction)
  - [x] [评测指标选取](/1150_LM_Eval_MetricSelection)
  - [x] [评测指标选取](/1150_LM_Eval_MetricSelection)
  - [x] [LLM-as-Judge](/1151_LM_Eval_LLMJudge)
  - [x] [LLM-as-Judge](/1151_LM_Eval_LLMJudge)
  - [x] [人工评测与 Arena](/1152_LM_Eval_Arena)
  - [x] [人工评测与 Arena](/1152_LM_Eval_Arena)
  - [x] [评测集污染](/1153_LM_Eval_Contamination)
  - [x] [评测集污染](/1153_LM_Eval_Contamination)
  - [x] [成员推理与数据抽取](/1154_LM_Safety_MembershipInference)
  - [x] [成员推理与数据抽取](/1154_LM_Safety_MembershipInference)
  - [x] [后门与投毒攻击](/1155_LM_Safety_Poisoning)
  - [x] [后门与投毒攻击](/1155_LM_Safety_Poisoning)
  - [x] [模型窃取](/1156_LM_Safety_ModelStealing)
  - [x] [模型窃取](/1156_LM_Safety_ModelStealing)
  - [x] [输出过滤与审核](/1157_LM_Safety_OutputModeration)
  - [x] [输出过滤与审核](/1157_LM_Safety_OutputModeration)
  - [x] [对抗攻击与鲁棒性](/1158_LM_Safety_Adversarial)
  - [x] [对抗攻击与鲁棒性](/1158_LM_Safety_Adversarial)
  - [x] [安全评测基准](/1159_LM_Safety_Benchmarks)
  - [x] [安全评测基准](/1159_LM_Safety_Benchmarks)
  - [x] [合规与监管概览](/1160_LM_Safety_Regulation)
  - [x] [合规与监管概览](/1160_LM_Safety_Regulation)
  - [x] [可解释性与可追溯](/1161_LM_Safety_Interpretability)
  - [x] [可解释性与可追溯](/1161_LM_Safety_Interpretability)
- 安全与合规
- 安全与合规
  - [x] [幻觉检测与缓解](/1162_LM_Safety_Hallucination)
  - [x] [幻觉检测与缓解](/1162_LM_Safety_Hallucination)
  - [x] [红队测试与越狱](/1163_LM_Safety_RedTeam)
  - [x] [红队测试与越狱](/1163_LM_Safety_RedTeam)
  - [x] [内容安全与护栏](/1164_LM_Safety_Guardrails)
  - [x] [内容安全与护栏](/1164_LM_Safety_Guardrails)
  - [x] [隐私与数据泄露](/1165_LM_Safety_Privacy)
  - [x] [隐私与数据泄露](/1165_LM_Safety_Privacy)
  - [x] [偏见与公平性](/1166_LM_Safety_Bias)
  - [x] [偏见与公平性](/1166_LM_Safety_Bias)
  - [x] [水印与生成内容检测](/1167_LM_Safety_Watermark)
  - [x] [水印与生成内容检测](/1167_LM_Safety_Watermark)
  - [x] [版权与合规](/1168_LM_Safety_Copyright)
  - [x] [版权与合规](/1168_LM_Safety_Copyright)


## 11 前沿
## 11 前沿


- 架构
- 架构
  - [x] [Mamba 与状态空间模型](/1169_LM_Frontier_Mamba)
  - [x] [Mamba 与状态空间模型](/1169_LM_Frontier_Mamba)
  - [x] [MoE 新进展](/1170_LM_Frontier_MoE)
  - [x] [MoE 新进展](/1170_LM_Frontier_MoE)
  - [x] [线性注意力](/1171_LM_Frontier_LinearAttention)
  - [x] [线性注意力](/1171_LM_Frontier_LinearAttention)
  - [x] [扩散语言模型](/1172_LM_Frontier_DiffusionLM)
  - [x] [扩散语言模型](/1172_LM_Frontier_DiffusionLM)
  - [x] [RWKV 与 RetNet](/1173_LM_Frontier_RWKV)
  - [x] [RWKV 与 RetNet](/1173_LM_Frontier_RWKV)
  - [x] [长上下文新方法](/1174_LM_Frontier_LongContext)
  - [x] [长上下文新方法](/1174_LM_Frontier_LongContext)
  - [x] [多 Token 预测](/1175_LM_Frontier_MultiTokenPrediction)
  - [x] [多 Token 预测](/1175_LM_Frontier_MultiTokenPrediction)
  - [x] [小模型新进展](/1176_LM_Frontier_SmallModels)
  - [x] [小模型新进展](/1176_LM_Frontier_SmallModels)
  - [x] [混合架构 Jamba](/1177_LM_Frontier_HybridArchitecture)
  - [x] [混合架构 Jamba](/1177_LM_Frontier_HybridArchitecture)
- 能力
- 能力
  - [x] [推理模型 o1 与 R1](/1178_LM_Frontier_ReasoningModels)
  - [x] [推理模型 o1 与 R1](/1178_LM_Frontier_ReasoningModels)
  - [x] [长思维链与测试时计算](/1179_LM_Frontier_TestTimeCompute)
  - [x] [长思维链与测试时计算](/1179_LM_Frontier_TestTimeCompute)
  - [x] [具身智能与机器人](/1180_LM_Frontier_Embodied)
  - [x] [具身智能与机器人](/1180_LM_Frontier_Embodied)
  - [x] [AI for Science](/1181_LM_Frontier_AIForScience)
  - [x] [AI for Science](/1181_LM_Frontier_AIForScience)
  - [x] [数学证明与形式化](/1182_LM_Frontier_FormalMath)
  - [x] [数学证明与形式化](/1182_LM_Frontier_FormalMath)
  - [x] [科学发现与实验](/1183_LM_Frontier_ScientificDiscovery)
  - [x] [科学发现与实验](/1183_LM_Frontier_ScientificDiscovery)
  - [x] [自动驾驶大模型](/1184_LM_Frontier_AutonomousDriving)
  - [x] [自动驾驶大模型](/1184_LM_Frontier_AutonomousDriving)
  - [x] [Computer Use](/1185_LM_Frontier_ComputerUse)
  - [x] [Computer Use](/1185_LM_Frontier_ComputerUse)
  - [x] [数字人与虚拟角色](/1186_LM_Frontier_DigitalHuman)
  - [x] [数字人与虚拟角色](/1186_LM_Frontier_DigitalHuman)
- 时序与专用
- 时序与专用
  - [x] [GPT4TS](/0650_ML_Tasks_TimeSeries_Foundation_GPT4TS)
  - [x] [GPT4TS](/0650_ML_Tasks_TimeSeries_Foundation_GPT4TS)
  - [x] [TimeLLM](/0651_ML_Tasks_TimeSeries_Foundation_TimeLLM)
  - [x] [TimeLLM](/0651_ML_Tasks_TimeSeries_Foundation_TimeLLM)
  - [x] [TimeGPT-1](/0652_ML_Tasks_TimeSeries_Foundation_TimeGPT1)
  - [x] [TimeGPT-1](/0652_ML_Tasks_TimeSeries_Foundation_TimeGPT1)
  - [x] [代码模型与领域模型](/1187_LM_Frontier_CodeModels)
  - [x] [代码模型与领域模型](/1187_LM_Frontier_CodeModels)
  - [x] [时序基础模型](/1188_LM_Frontier_TimeSeries)
  - [x] [时序基础模型](/1188_LM_Frontier_TimeSeries)
  - [x] [生物医药大模型](/1189_LM_Frontier_Biomedical)
  - [x] [生物医药大模型](/1189_LM_Frontier_Biomedical)
  - [x] [金融与法律大模型](/1190_LM_Frontier_FinanceLegal)
  - [x] [金融与法律大模型](/1190_LM_Frontier_FinanceLegal)
  - [x] [大模型与知识图谱](/1191_LM_Frontier_KnowledgeGraph)
  - [x] [大模型与知识图谱](/1191_LM_Frontier_KnowledgeGraph)


## 12 相关 RoadMap
## 12 相关 RoadMap


- 相关路线
- 相关路线
  - [x] [AI RoadMap](/0855_RoadMap)
  - [x] [AI RoadMap](/0855_RoadMap)
  - [x] [CV RoadMap](/0857_CV_RoadMap)
  - [x] [CV RoadMap](/0857_CV_RoadMap)
  - [x] [OpenVINO RoadMap](/0859_Tools_OV_RoadMap)
  - [x] [OpenVINO RoadMap](/0859_Tools_OV_RoadMap)
  - [x] [性能优化 RoadMap](https://junxnone.github.io/opt/#/0077_RoadMap)
  - [x] [性能优化 RoadMap](https://junxnone.github.io/opt/#/0077_RoadMap)
  - [x] [Math RoadMap](https://junxnone.github.io/math/#/0161_RoadMap)
  - [x] [Math RoadMap](https://junxnone.github.io/math/#/0161_RoadMap)
  - [x] [硬件 RoadMap](https://junxnone.github.io/xwiki/#/0339_Hardware_RoadMap)
  - [x] [硬件 RoadMap](https://junxnone.github.io/xwiki/#/0339_Hardware_RoadMap)
  - [x] [网络 RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap)
  - [x] [网络 RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap)































































