-----

| Title     | Tools OV RoadMap                                      |
| --------- | ----------------------------------------------------- |
| Created @ | `2026-12-02T09:59:07Z`                                |
| Updated @ | `2026-12-09T11:10:23Z`                                |
| Labels    | \`\`                                                  |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/859) |

-----

# [OpenVINO RoadMap](https://junxnone.github.io/jstools/mdfishbone/?md=https://junxnone.github.io/aiwiki/0859_Tools_OV_RoadMap.md&base=https://junxnone.github.io/aiwiki/%23)

## 1 入门与总览

  - 总览
      - [x] [OpenVINO](/0185_Tools_OV)
      - [x] [Tips](/0184_Tools_OV_Tips)
      - [x] [DevCloud 已退役](/0179_Tools_OV_DevCloud)
      - [x] [Workbench 已停止](/0178_Tools_OV_Workbench)
      - [x] [与其他推理框架对比](/1840_Tools_OV_Compare)
      - [x] [版本与发布节奏](/1841_Tools_OV_Releases)
      - [x] [术语表](/1842_Tools_OV_Glossary)
  - 安装与环境
      - [x] [安装与环境配置](/0933_Tools_OV_Install)
      - [x] [Docker 镜像](/1843_Tools_OV_Docker)
      - [x] [conda 与 brew 安装](/1844_Tools_OV_CondaBrew)
      - [x] [GPU 驱动配置](/1845_Tools_OV_GPUDriver)
      - [x] [NPU 驱动配置](/1846_Tools_OV_NPUDriver)
      - [x] [WSL2 使用](/1847_Tools_OV_WSL2)
      - [x] [从源码编译](/1848_Tools_OV_Build)
  - 第一步
      - [x] [第一个推理程序](/0935_Tools_OV_Quickstart)
      - [x] [C 与 C++ 工程搭建](/1849_Tools_OV_CppProject)
      - [x] [常见安装报错](/1850_Tools_OV_InstallErrors)
  - 生态与工具
      - [x] [Notebooks](/0936_Tools_OV_Notebooks)
      - [x] [benchmark\_app](/0937_Tools_OV_BenchmarkApp)
      - [x] [官方示例总览](/1851_Tools_OV_Samples)
      - [x] [HuggingFace 上的 OpenVINO 模型库](/1852_Tools_OV_HFModels)

## 2 模型转换

  - 转换器
      - [x] [Model Optimizer](/0181_Tools_OV_MO)
      - [x] [ovc 与 convert\_model](/0940_Tools_OV_OVC)
      - [x] [转换常见报错](/1853_Tools_OV_ConvertErrors)
      - [x] [转换结果数值校验](/1854_Tools_OV_ConvertValidate)
      - [x] [大模型转换的内存问题](/1855_Tools_OV_ConvertMemory)
  - 各框架转换
      - [x] [torch.export](/0600_Tools_Pytorch_Export)
      - [x] [TorchScript](/0490_Tools_Pytorch_TorchScript)
      - [x] [ExecuTorch](/0601_Tools_Pytorch_ExecuTorch)
      - [x] [PyTorch 转换详解](/1856_Tools_OV_ConvertPyTorch)
      - [x] [ONNX 转换](/1857_Tools_OV_ConvertONNX)
      - [x] [TensorFlow 转换](/1858_Tools_OV_ConvertTF)
      - [x] [TFLite 转换](/1859_Tools_OV_ConvertTFLite)
      - [x] [PaddlePaddle 转换](/1860_Tools_OV_ConvertPaddle)
      - [x] [JAX 与 Flax 转换](/1861_Tools_OV_ConvertJAX)
      - [x] [Keras 转换](/1862_Tools_OV_ConvertKeras)
  - 图变换
      - [x] [算子融合](/0563_Tools_OV_MO_Fusion)
      - [x] [BN 折叠](/0564_Tools_OV_MO_BNFolding)
      - [x] [布局重排](/0565_Tools_OV_MO_Layout)
      - [x] [常量折叠](/1863_Tools_OV_ConstFolding)
      - [x] [冗余结构消除](/1864_Tools_OV_RedundantElim)
      - [x] [转换时裁剪输出](/1865_Tools_OV_PruneOutputs)
  - 输入与格式
      - [x] [静态与动态 Shape](/0581_Tools_OV_InputShape)
      - [x] [Blob](/0183_Tools_OV_CompileTool)
      - [x] [Layout API](/1866_Tools_OV_LayoutAPI)
      - [x] [字符串张量](/1867_Tools_OV_StringTensor)
      - [x] [IR 格式详解](/1868_Tools_OV_IRFormat)
      - [x] [Opset 算子集](/1869_Tools_OV_Opset)
      - [x] [权重共享与序列化](/1870_Tools_OV_Serialization)
  - 模型来源
      - [x] [HuggingFace 模型获取](/1871_Tools_OV_HFDownload)
      - [x] [Optimum Intel 导出](/1872_Tools_OV_OptimumExport)
      - [x] [Open Model Zoo 迁移](/1873_Tools_OV_OMZ)

## 3 推理运行时

  - Runtime
      - [x] [Inference Engine](/0180_Tools_OV_IE)
      - [x] [异步推理与多流](/0941_Tools_OV_AsyncInfer)
      - [x] [模型缓存](/0943_Tools_OV_ModelCache)
      - [x] [InferRequest 详解](/1874_Tools_OV_InferRequest)
      - [x] [Tensor 与零拷贝](/1875_Tools_OV_TensorZeroCopy)
      - [x] [有状态模型](/1876_Tools_OV_Stateful)
      - [x] [属性查询与设置](/1877_Tools_OV_Properties)
      - [x] [日志与错误处理](/1878_Tools_OV_Logging)
  - 设备与调度
      - [x] [AUTO HETERO MULTI](/0578_Tools_OV_OPs_PluginScheduling)
      - [x] [CPU 设备详解](/1879_Tools_OV_CPUDevice)
      - [x] [GPU 设备详解](/1880_Tools_OV_GPUDevice)
      - [x] [NPU 设备详解](/1881_Tools_OV_NPUDevice)
      - [x] [自动批处理](/1882_Tools_OV_AutoBatch)
      - [x] [精度提示](/1883_Tools_OV_PrecisionHint)
      - [x] [多 GPU 使用](/1884_Tools_OV_MultiGPU)
      - [x] [ARM 与 Apple 芯片](/1885_Tools_OV_ARMApple)
  - 预处理
      - [x] [预处理 API 详解](/1886_Tools_OV_PrePostAPI)
      - [x] [颜色空间转换](/1887_Tools_OV_ColorConvert)
      - [x] [NV12 输入](/1888_Tools_OV_NV12)
      - [x] [torchvision 预处理转换](/1889_Tools_OV_TVPreprocess)
  - 零拷贝与设备内存
      - [x] [GPU Remote Tensor](/1890_Tools_OV_GPURemoteTensor)
      - [x] [NPU Remote Tensor](/1891_Tools_OV_NPURemoteTensor)
      - [x] [NPU 批处理](/1892_Tools_OV_NPUBatch)
  - 应用集成
      - [x] [C++ 应用集成](/1893_Tools_OV_CppIntegration)
      - [x] [Node.js 绑定](/1894_Tools_OV_NodeJS)
      - [x] [本地分发与最小体积](/1895_Tools_OV_MinFootprint)
      - [x] [条件编译裁剪](/1896_Tools_OV_SelectiveBuild)
      - [x] [Ubuntu Snap 集成](/1897_Tools_OV_Snap)

## 4 模型压缩与量化

  - 量化基础
      - [x] [量化](/0312_MO_Quantization)
      - [x] [INT8 Model](/0182_Tools_OV_INT8Model)
      - [x] [LPT](/0579_Tools_OV_LPT)
      - [x] [对称与非对称量化](/1898_Tools_OV_SymAsym)
      - [x] [量化粒度](/1899_Tools_OV_Granularity)
      - [x] [校准数据集选择](/1900_Tools_OV_Calibration)
      - [x] [量化精度评估](/1901_Tools_OV_QuantEval)
  - NNCF
      - [x] [NNCF](/0451_Tools_OV_NNCF)
      - [x] [权重压缩](/0560_Tools_OV_NNCF_WC)
      - [x] [训练后量化](/0561_Tools_OV_NNCF_PTQ)
      - [x] [训练时优化](/0562_Tools_OV_NNCF_TTOP)
      - [x] [POT 已停止](/0177_Tools_OV_POT)
      - [x] [带精度控制的量化](/1902_Tools_OV_AccuracyAware)
      - [x] [量化感知训练实战](/1903_Tools_OV_QATPractice)
      - [x] [剪枝实战](/1904_Tools_OV_Pruning)
  - 权重压缩进阶
      - [x] [4 比特权重压缩](/1905_Tools_OV_Int4)
      - [x] [微缩格式 MX 量化](/1906_Tools_OV_MXFormat)
      - [x] [数据感知压缩](/1907_Tools_OV_DataAwareWC)
      - [x] [缩放估计与 AWQ](/1908_Tools_OV_AWQ)
      - [x] [LoRA 修正](/1909_Tools_OV_LoraCorrection)
      - [x] [FP8 与查找表量化](/1910_Tools_OV_FP8LUT)
      - [x] [KV 缓存压缩](/1911_Tools_OV_KVCacheCompress)
  - 量化案例
      - [x] [图像分类量化](/1912_Tools_OV_QuantClassify)
      - [x] [YOLO 检测量化](/1913_Tools_OV_QuantYOLO)
      - [x] [BERT 量化](/1914_Tools_OV_QuantBERT)
      - [x] [语音模型量化](/1915_Tools_OV_QuantSpeech)
      - [x] [LLM INT4 实战](/1916_Tools_OV_LLMInt4)
  - 综合优化
      - [x] [OpenVINO 优化](/0509_Tools_OV_Optimizations)
      - [x] [精度与性能取舍](/1917_Tools_OV_AccPerfTradeoff)

## 5 性能分析与调试

  - 性能分析
      - [x] [性能分析工具](/0580_Tools_OV_Profiling)
      - [x] [基准与对比方法](/0938_Tools_OV_Benchmark)
      - [x] [延迟优化](/1918_Tools_OV_LatencyOpt)
      - [x] [吞吐量优化](/1919_Tools_OV_ThroughputOpt)
      - [x] [首次推理延迟](/1920_Tools_OV_FirstInferLatency)
      - [x] [内存占用优化](/1921_Tools_OV_MemoryOpt)
      - [x] [功耗与能效测量](/1922_Tools_OV_PowerMeasure)
      - [x] [VTune 与 ITT](/1923_Tools_OV_VTune)
      - [x] [性能回归检查](/1924_Tools_OV_PerfRegression)
  - 调试
      - [x] [Debug](/0527_Tools_OV_Debug)
      - [x] [精度问题排查](/1925_Tools_OV_AccuracyDebug)
      - [x] [常见运行错误](/1926_Tools_OV_RuntimeErrors)
      - [x] [保存中间 IR](/1927_Tools_OV_SaveIntermediateIR)
      - [x] [内核选择问题](/1928_Tools_OV_KernelSelection)

## 6 算子与插件实现

  - 算子
      - [x] [Ops](/0528_Tools_OV_OPs)
      - [x] [Ops Impl](/0533_Tools_OV_OPs_Impl)
      - [x] [Opset 版本演进](/1929_Tools_OV_OpsetEvolution)
      - [x] [形状推理](/1930_Tools_OV_ShapeInference)
      - [x] [算子支持查询](/1931_Tools_OV_OpSupport)
  - CPU 插件
      - [x] [CPU Impl](/0534_Tools_OV_OPs_CPUImpl)
      - [x] [Snippets](/0576_Tools_OV_OPs_CPUImpl_Snippets)
      - [x] [oneDNN Post-ops](/0577_Tools_OV_OneDNN_PostOps)
      - [x] [CPU 线程调度](/1932_Tools_OV_CPUThreading)
      - [x] [指令集分发](/1933_Tools_OV_ISADispatch)
      - [x] [AMX 与 BF16](/1934_Tools_OV_AMXBF16)
      - [x] [ARM CPU 插件](/1935_Tools_OV_ARMPlugin)
  - GPU 插件
      - [x] [GPU Impl](/0531_Tools_OV_OPs_GPUImpl)
      - [x] [Reorder](/0529_Tools_OV_OPs_GPUImpl_Reorder)
      - [x] [Crop](/0530_Tools_OV_OPs_GPUImpl_Crop)
      - [x] [Permute](/0532_Tools_OV_OPs_GPUImpl_Permute)
      - [x] [内核编译与缓存](/1936_Tools_OV_GPUKernelCache)
      - [x] [GPU 内存管理](/1937_Tools_OV_GPUMemory)
      - [x] [GPU 动态形状](/1938_Tools_OV_GPUDynamic)
      - [x] [Level Zero 后端](/1939_Tools_OV_LevelZero)
      - [x] [多 tile 与多卡](/1940_Tools_OV_MultiTile)
  - NPU 插件
      - [x] [NPU Impl](/0575_Tools_OV_OPs_NPUImpl)
      - [x] [NPU 编译器](/1941_Tools_OV_NPUCompiler)
      - [x] [NPU 离线编译](/1942_Tools_OV_NPUOffline)
      - [x] [NPU 动态形状](/1943_Tools_OV_NPUDynamic)
  - 插件开发
      - [x] [插件开发指南](/1944_Tools_OV_PluginDev)
      - [x] [Transformation API](/1945_Tools_OV_TransformationAPI)
      - [x] [自定义图变换](/1946_Tools_OV_CustomTransform)

## 7 安全与扩展

  - 安全
      - [x] [Security](/0176_Tools_OV_Security)
      - [x] [模型加密实战](/1947_Tools_OV_ModelEncrypt)
      - [x] [缓存加密](/1948_Tools_OV_CacheEncrypt)
      - [x] [SGX 与可信执行](/1949_Tools_OV_SGXTEE)
      - [x] [blob 校验与供应链](/1950_Tools_OV_SupplyChain)
  - 扩展
      - [x] [自定义算子](/0948_Tools_OV_CustomOp)
      - [x] [前端扩展映射](/1951_Tools_OV_FrontendExt)
      - [x] [Python 自定义算子](/1952_Tools_OV_PyCustomOp)
      - [x] [GPU 自定义内核](/1953_Tools_OV_GPUCustomKernel)
      - [x] [扩展库打包](/1954_Tools_OV_ExtLibPack)

## 8 生成式 AI

  - GenAI 基础
      - [x] [GenAI](/0946_Tools_OV_GenAI)
      - [x] [模型准备与导出](/1955_Tools_OV_GenAIExport)
      - [x] [LLMPipeline 详解](/1956_Tools_OV_LLMPipeline)
      - [x] [生成配置与采样](/1957_Tools_OV_GenConfig)
      - [x] [流式输出与对话历史](/1958_Tools_OV_StreamChat)
      - [x] [分词器 tokenizers](/1959_Tools_OV_Tokenizers)
      - [x] [Optimum Intel 推理](/1960_Tools_OV_OptimumInfer)
  - 多模态
      - [x] [VLM 视觉语言](/1961_Tools_OV_VLM)
      - [x] [文生图](/1962_Tools_OV_Text2Image)
      - [x] [图生图与重绘](/1963_Tools_OV_Image2Image)
      - [x] [文生视频](/1964_Tools_OV_Text2Video)
      - [x] [语音识别](/1965_Tools_OV_ASR)
      - [x] [语音合成](/1966_Tools_OV_TTS)
      - [x] [嵌入与重排](/1967_Tools_OV_EmbedRerank)
  - 加速技术
      - [x] [投机解码](/1968_Tools_OV_SpecDecoding)
      - [x] [提示词查找解码](/1969_Tools_OV_PromptLookup)
      - [x] [EAGLE 与 MTP](/1970_Tools_OV_EagleMTP)
      - [x] [前缀缓存](/1971_Tools_OV_PrefixCache)
      - [x] [连续批处理](/1972_Tools_OV_ContinuousBatching)
      - [x] [KV 缓存淘汰](/1973_Tools_OV_KVEviction)
      - [x] [稀疏注意力](/1974_Tools_OV_SparseAttention)
      - [x] [动态 LoRA](/1975_Tools_OV_DynamicLoRA)
  - 设备与部署
      - [x] [GPU 上跑 LLM](/1976_Tools_OV_LLMOnGPU)
      - [x] [NPU 上跑 LLM](/1977_Tools_OV_LLMOnNPU)
      - [x] [长上下文与内存](/1978_Tools_OV_LongContext)
      - [x] [GGUF 模型支持](/1979_Tools_OV_GGUF)
      - [x] [加密模型部署](/1980_Tools_OV_EncryptedDeploy)
      - [x] [genai-cli 导出](/1981_Tools_OV_GenAICLI)
  - 应用
      - [x] [RAG 应用](/1982_Tools_OV_RAG)
      - [x] [Agent 与工具调用](/1983_Tools_OV_AgentTools)
      - [x] [MCP 集成](/1984_Tools_OV_MCP)
      - [x] [聊天机器人](/1985_Tools_OV_Chatbot)
      - [x] [LangChain 集成](/1986_Tools_OV_LangChain)
      - [x] [LlamaIndex 集成](/1987_Tools_OV_LlamaIndex)

## 9 服务化部署

  - Model Server
      - [x] [Model Server](/0945_Tools_OV_OVMS)
      - [x] [视觉模型部署](/1988_Tools_OV_OVMSVision)
      - [x] [LLM 服务部署](/1989_Tools_OV_LLMServing)
      - [x] [多模型与版本管理](/1990_Tools_OV_OVMSVersions)
      - [x] [嵌入与重排服务](/1991_Tools_OV_OVMSEmbed)
      - [x] [图像与语音服务](/1992_Tools_OV_OVMSImageAudio)
      - [x] [MediaPipe 图](/1993_Tools_OV_OVMSMediaPipe)
      - [x] [监控指标](/1994_Tools_OV_OVMSMetrics)
      - [x] [访问控制](/1995_Tools_OV_OVMSAuth)
  - 平台
      - [x] [Docker 部署](/1996_Tools_OV_OVMSDocker)
      - [x] [Kubernetes 部署](/1997_Tools_OV_OVMSK8s)
      - [x] [KServe 集成](/1998_Tools_OV_KServe)
      - [x] [Windows 服务](/1999_Tools_OV_OVMSWindows)
      - [x] [云存储模型仓库](/2000_Tools_OV_OVMSCloudStorage)

## 10 生态与集成

  - 框架集成
      - [x] [torch.compile 后端](/2001_Tools_OV_TorchCompile)
      - [x] [ONNX Runtime 执行提供者](/2002_Tools_OV_ORTEP)
      - [x] [Windows ML 后端](/2003_Tools_OV_WindowsML)
      - [x] [ExecuTorch 后端](/2004_Tools_OV_ExecuTorchBackend)
  - 工具
      - [x] [Intel Geti](/2005_Tools_OV_Geti)
      - [x] [AI Playground](/2006_Tools_OV_AIPlayground)
      - [x] [Datumaro](/2007_Tools_OV_Datumaro)
      - [x] [Training Extensions](/2008_Tools_OV_OTX)
      - [x] [Test Drive](/2009_Tools_OV_TestDrive)
  - 官方示例
      - [x] [查询设备示例](/2010_Tools_OV_SampleQueryDevice)
      - [x] [SSD 改形状示例](/2011_Tools_OV_SampleReshapeSSD)
      - [x] [异步分类示例](/2012_Tools_OV_SampleAsyncClassify)
      - [x] [远程张量示例](/2013_Tools_OV_SampleRemoteTensor)
      - [x] [吞吐量基准示例](/2014_Tools_OV_SampleThroughput)

## 11 实战案例

  - 视觉
      - [x] [anomalib](/0321_Tools_anomalib)
      - [x] [图像分类部署](/2015_Tools_OV_DeployClassify)
      - [x] [YOLO 检测部署](/2016_Tools_OV_DeployYOLO)
      - [x] [分割部署](/2017_Tools_OV_DeploySeg)
      - [x] [OCR 部署](/2018_Tools_OV_DeployOCR)
      - [x] [超分辨率](/2019_Tools_OV_SuperRes)
      - [x] [深度估计](/2020_Tools_OV_DepthEst)
  - 语音与文本
      - [x] [Whisper 语音识别](/2021_Tools_OV_WhisperDeploy)
      - [x] [BERT 文本分类](/2022_Tools_OV_BERTClassify)
      - [x] [嵌入检索](/2023_Tools_OV_EmbedSearch)
  - 边缘部署
      - [x] [多路视频流](/2024_Tools_OV_MultiStream)
      - [x] [Windows 应用部署](/2025_Tools_OV_WinAppDeploy)
      - [x] [Ubuntu 服务部署](/2026_Tools_OV_UbuntuService)
      - [x] [ARM 设备部署](/2027_Tools_OV_ARMDeploy)

## 12 版本与迁移

  - 版本演进
      - [x] [2022 API 2.0 变化](/2028_Tools_OV_Ver2022)
      - [x] [2023 到 2024 变化](/2029_Tools_OV_Ver2023to24)
      - [x] [2025 变化](/2030_Tools_OV_Ver2025)
      - [x] [2026 变化](/2031_Tools_OV_Ver2026)
  - 迁移指南
      - [x] [从 IE 1.0 迁移](/2032_Tools_OV_MigrateIE)
      - [x] [从 mo 迁移到 ovc](/2033_Tools_OV_MigrateMO)
      - [x] [从 POT 迁移到 NNCF](/2034_Tools_OV_MigratePOT)
      - [x] [从 MULTI 迁移到 AUTO](/2035_Tools_OV_MigrateMulti)
      - [x] [从 Open Model Zoo 迁移](/2036_Tools_OV_MigrateOMZ)
  - 弃用与移除
      - [x] [已移除功能速查](/2037_Tools_OV_RemovedFeatures)

## 13 相关路线

  - 相关路线
      - [x] [AI RoadMap](/0855_RoadMap)
      - [x] [CV RoadMap](/0857_CV_RoadMap)
      - [x] [LM RoadMap](/0858_LM_RoadMap)
      - [x] [性能优化
        RoadMap](https://junxnone.github.io/opt/#/0077_RoadMap)
