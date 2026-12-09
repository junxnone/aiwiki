-----

| Title     | Tools OV RoadMap                                      |
| --------- | ----------------------------------------------------- |
| Created @ | `2026-12-02T09:59:07Z`                                |
| Updated @ | `2026-12-09T09:42:40Z`                                |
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
      - [ ] 转换常见报错
      - [ ] 转换结果数值校验
      - [ ] 大模型转换的内存问题
  - 各框架转换
      - [x] [torch.export](/0600_Tools_Pytorch_Export)
      - [x] [TorchScript](/0490_Tools_Pytorch_TorchScript)
      - [x] [ExecuTorch](/0601_Tools_Pytorch_ExecuTorch)
      - [ ] PyTorch 转换详解
      - [ ] ONNX 转换
      - [ ] TensorFlow 转换
      - [ ] TFLite 转换
      - [ ] PaddlePaddle 转换
      - [ ] JAX 与 Flax 转换
      - [ ] Keras 转换
  - 图变换
      - [x] [算子融合](/0563_Tools_OV_MO_Fusion)
      - [x] [BN 折叠](/0564_Tools_OV_MO_BNFolding)
      - [x] [布局重排](/0565_Tools_OV_MO_Layout)
      - [ ] 常量折叠
      - [ ] 冗余结构消除
      - [ ] 转换时裁剪输出
  - 输入与格式
      - [x] [静态与动态 Shape](/0581_Tools_OV_InputShape)
      - [x] [Blob](/0183_Tools_OV_CompileTool)
      - [ ] Layout API
      - [ ] 字符串张量
      - [ ] IR 格式详解
      - [ ] Opset 算子集
      - [ ] 权重共享与序列化
  - 模型来源
      - [ ] HuggingFace 模型获取
      - [ ] Optimum Intel 导出
      - [ ] Open Model Zoo 迁移

## 3 推理运行时

  - Runtime
      - [x] [Inference Engine](/0180_Tools_OV_IE)
      - [x] [异步推理与多流](/0941_Tools_OV_AsyncInfer)
      - [x] [模型缓存](/0943_Tools_OV_ModelCache)
      - [ ] InferRequest 详解
      - [ ] Tensor 与零拷贝
      - [ ] 有状态模型
      - [ ] 属性查询与设置
      - [ ] 日志与错误处理
  - 设备与调度
      - [x] [AUTO HETERO MULTI](/0578_Tools_OV_OPs_PluginScheduling)
      - [ ] CPU 设备详解
      - [ ] GPU 设备详解
      - [ ] NPU 设备详解
      - [ ] 自动批处理
      - [ ] 精度提示
      - [ ] 多 GPU 使用
      - [ ] ARM 与 Apple 芯片
  - 预处理
      - [ ] 预处理 API 详解
      - [ ] 颜色空间转换
      - [ ] NV12 输入
      - [ ] torchvision 预处理转换
  - 零拷贝与设备内存
      - [ ] GPU Remote Tensor
      - [ ] NPU Remote Tensor
      - [ ] NPU 批处理
  - 应用集成
      - [ ] C++ 应用集成
      - [ ] Node.js 绑定
      - [ ] 本地分发与最小体积
      - [ ] 条件编译裁剪
      - [ ] Ubuntu Snap 集成

## 4 模型压缩与量化

  - 量化基础
      - [x] [量化](/0312_MO_Quantization)
      - [x] [INT8 Model](/0182_Tools_OV_INT8Model)
      - [x] [LPT](/0579_Tools_OV_LPT)
      - [ ] 对称与非对称量化
      - [ ] 量化粒度
      - [ ] 校准数据集选择
      - [ ] 量化精度评估
  - NNCF
      - [x] [NNCF](/0451_Tools_OV_NNCF)
      - [x] [权重压缩](/0560_Tools_OV_NNCF_WC)
      - [x] [训练后量化](/0561_Tools_OV_NNCF_PTQ)
      - [x] [训练时优化](/0562_Tools_OV_NNCF_TTOP)
      - [x] [POT 已停止](/0177_Tools_OV_POT)
      - [ ] 带精度控制的量化
      - [ ] 量化感知训练实战
      - [ ] 剪枝实战
  - 权重压缩进阶
      - [ ] 4 比特权重压缩
      - [ ] 微缩格式 MX 量化
      - [ ] 数据感知压缩
      - [ ] 缩放估计与 AWQ
      - [ ] LoRA 修正
      - [ ] FP8 与查找表量化
      - [ ] KV 缓存压缩
  - 量化案例
      - [ ] 图像分类量化
      - [ ] YOLO 检测量化
      - [ ] BERT 量化
      - [ ] 语音模型量化
      - [ ] LLM INT4 实战
  - 综合优化
      - [x] [OpenVINO 优化](/0509_Tools_OV_Optimizations)
      - [ ] 精度与性能取舍

## 5 性能分析与调试

  - 性能分析
      - [x] [性能分析工具](/0580_Tools_OV_Profiling)
      - [x] [基准与对比方法](/0938_Tools_OV_Benchmark)
      - [ ] 延迟优化
      - [ ] 吞吐量优化
      - [ ] 首次推理延迟
      - [ ] 内存占用优化
      - [ ] 功耗与能效测量
      - [ ] VTune 与 ITT
      - [ ] 性能回归检查
  - 调试
      - [x] [Debug](/0527_Tools_OV_Debug)
      - [ ] 精度问题排查
      - [ ] 常见运行错误
      - [ ] 保存中间 IR
      - [ ] 内核选择问题

## 6 算子与插件实现

  - 算子
      - [x] [Ops](/0528_Tools_OV_OPs)
      - [x] [Ops Impl](/0533_Tools_OV_OPs_Impl)
      - [ ] Opset 版本演进
      - [ ] 形状推理
      - [ ] 算子支持查询
  - CPU 插件
      - [x] [CPU Impl](/0534_Tools_OV_OPs_CPUImpl)
      - [x] [Snippets](/0576_Tools_OV_OPs_CPUImpl_Snippets)
      - [x] [oneDNN Post-ops](/0577_Tools_OV_OneDNN_PostOps)
      - [ ] CPU 线程调度
      - [ ] 指令集分发
      - [ ] AMX 与 BF16
      - [ ] ARM CPU 插件
  - GPU 插件
      - [x] [GPU Impl](/0531_Tools_OV_OPs_GPUImpl)
      - [x] [Reorder](/0529_Tools_OV_OPs_GPUImpl_Reorder)
      - [x] [Crop](/0530_Tools_OV_OPs_GPUImpl_Crop)
      - [x] [Permute](/0532_Tools_OV_OPs_GPUImpl_Permute)
      - [ ] 内核编译与缓存
      - [ ] GPU 内存管理
      - [ ] GPU 动态形状
      - [ ] Level Zero 后端
      - [ ] 多 tile 与多卡
  - NPU 插件
      - [x] [NPU Impl](/0575_Tools_OV_OPs_NPUImpl)
      - [ ] NPU 编译器
      - [ ] NPU 离线编译
      - [ ] NPU 动态形状
  - 插件开发
      - [ ] 插件开发指南
      - [ ] Transformation API
      - [ ] 自定义图变换

## 7 安全与扩展

  - 安全
      - [x] [Security](/0176_Tools_OV_Security)
      - [ ] 模型加密实战
      - [ ] 缓存加密
      - [ ] SGX 与可信执行
      - [ ] blob 校验与供应链
  - 扩展
      - [x] [自定义算子](/0948_Tools_OV_CustomOp)
      - [ ] 前端扩展映射
      - [ ] Python 自定义算子
      - [ ] GPU 自定义内核
      - [ ] 扩展库打包

## 8 生成式 AI

  - GenAI 基础
      - [x] [GenAI](/0946_Tools_OV_GenAI)
      - [ ] 模型准备与导出
      - [ ] LLMPipeline 详解
      - [ ] 生成配置与采样
      - [ ] 流式输出与对话历史
      - [ ] 分词器 tokenizers
      - [ ] Optimum Intel 推理
  - 多模态
      - [ ] VLM 视觉语言
      - [ ] 文生图
      - [ ] 图生图与重绘
      - [ ] 文生视频
      - [ ] 语音识别
      - [ ] 语音合成
      - [ ] 嵌入与重排
  - 加速技术
      - [ ] 投机解码
      - [ ] 提示词查找解码
      - [ ] EAGLE 与 MTP
      - [ ] 前缀缓存
      - [ ] 连续批处理
      - [ ] KV 缓存淘汰
      - [ ] 稀疏注意力
      - [ ] 动态 LoRA
  - 设备与部署
      - [ ] GPU 上跑 LLM
      - [ ] NPU 上跑 LLM
      - [ ] 长上下文与内存
      - [ ] GGUF 模型支持
      - [ ] 加密模型部署
      - [ ] genai-cli 导出
  - 应用
      - [ ] RAG 应用
      - [ ] Agent 与工具调用
      - [ ] MCP 集成
      - [ ] 聊天机器人
      - [ ] LangChain 集成
      - [ ] LlamaIndex 集成

## 9 服务化部署

  - Model Server
      - [x] [Model Server](/0945_Tools_OV_OVMS)
      - [ ] 视觉模型部署
      - [ ] LLM 服务部署
      - [ ] 多模型与版本管理
      - [ ] 嵌入与重排服务
      - [ ] 图像与语音服务
      - [ ] MediaPipe 图
      - [ ] 监控指标
      - [ ] 访问控制
  - 平台
      - [ ] Docker 部署
      - [ ] Kubernetes 部署
      - [ ] KServe 集成
      - [ ] Windows 服务
      - [ ] 云存储模型仓库

## 10 生态与集成

  - 框架集成
      - [ ] torch.compile 后端
      - [ ] ONNX Runtime 执行提供者
      - [ ] Windows ML 后端
      - [ ] ExecuTorch 后端
  - 工具
      - [ ] Intel Geti
      - [ ] AI Playground
      - [ ] Datumaro
      - [ ] Training Extensions
      - [ ] Test Drive
  - 官方示例
      - [ ] 查询设备示例
      - [ ] SSD 改形状示例
      - [ ] 异步分类示例
      - [ ] 远程张量示例
      - [ ] 吞吐量基准示例

## 11 实战案例

  - 视觉
      - [x] [anomalib](/0321_Tools_anomalib)
      - [ ] 图像分类部署
      - [ ] YOLO 检测部署
      - [ ] 分割部署
      - [ ] OCR 部署
      - [ ] 超分辨率
      - [ ] 深度估计
  - 语音与文本
      - [ ] Whisper 语音识别
      - [ ] BERT 文本分类
      - [ ] 嵌入检索
  - 边缘部署
      - [ ] 多路视频流
      - [ ] Windows 应用部署
      - [ ] Ubuntu 服务部署
      - [ ] ARM 设备部署

## 12 版本与迁移

  - 版本演进
      - [ ] 2022 API 2.0 变化
      - [ ] 2023 到 2024 变化
      - [ ] 2025 变化
      - [ ] 2026 变化
  - 迁移指南
      - [ ] 从 IE 1.0 迁移
      - [ ] 从 mo 迁移到 ovc
      - [ ] 从 POT 迁移到 NNCF
      - [ ] 从 MULTI 迁移到 AUTO
      - [ ] 从 Open Model Zoo 迁移
  - 弃用与移除
      - [ ] 已移除功能速查

## 13 相关路线

  - 相关路线
      - [x] [AI RoadMap](/0855_RoadMap)
      - [x] [CV RoadMap](/0857_CV_RoadMap)
      - [x] [LM RoadMap](/0858_LM_RoadMap)
      - [x] [性能优化
        RoadMap](https://junxnone.github.io/opt/#/0077_RoadMap)
