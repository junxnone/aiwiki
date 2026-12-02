-----

| Title     | LM Intro APIPricing                                   |
| --------- | ----------------------------------------------------- |
| Created @ | `2026-12-02T10:06:17Z`                                |
| Updated @ | `2026-12-02T10:06:17Z`                                |
| Labels    | \`\`                                                  |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/870) |

-----

# 商业模式与 API 计费

使用大模型 API 的成本由**输入 token、输出 token、模型档位、缓存、批处理**共同决定。理解计费方式，才能估算预算并做优化。属于
[LM RoadMap](0858_LM_RoadMap.md)，选型见
[如何选择模型](0864_LM_Intro_ModelSelection.md)。

## 计费基本单位：token

API 按 **token** 计费（不是字数），通常**输入与输出分开计价，输出更贵**（约 3–5 倍），因为输出要逐 token
串行生成：

$$ C = \\frac{T\_{\\text{in}}}{10^6}, p\_{\\text{in}} +
\\frac{T\_{\\text{out}}}{10^6}, p\_{\\text{out}} $$

其中：$C$ 是单次请求成本；$T\_{\\text{in}}$、$T\_{\\text{out}}$ 是输入与输出 token
数；$p\_{\\text{in}}$、$p\_{\\text{out}}$ 是每百万 token 的输入、输出单价。一般 1 个汉字约
1–2 token，1 个英文单词约 1.3 token，见 [词表与 Token
化概览](0909_LM_Basics_Tokenization.md)。

## 常见定价方式

| 方式                          | 说明                                            |
| --------------------------- | --------------------------------------------- |
| 按量付费（Pay-as-you-go）         | 按实际 token 计费，最常见                              |
| **缓存折扣**                    | 提示前缀命中缓存的 token 价格大幅降低（约 1/10），适合长系统提示 / 固定文档 |
| **批量 API（Batch）**           | 非实时任务，24 小时内完成，约 5 折                          |
| **阶梯 / 分档模型**               | 旗舰 / 标准 / 轻量档位，价格相差数倍至数十倍                     |
| **包月 / 订阅**                 | 面向个人和团队的产品（ChatGPT Plus / Claude Pro 等），有用量限制 |
| **预留吞吐（PTU / Provisioned）** | 企业按预留容量付费，延迟稳定，适合高并发                          |
| **微调与托管**                   | 微调训练按 token 计，推理托管单独收费                        |
| **多模态**                     | 图像按分辨率折算 token，音频按时长，视频按帧                     |

表中两列：方式、说明。

## 估算示例

场景：客服问答，每次请求系统提示 + 检索内容约 3000 token 输入，回答约 400 token，每天 10 万次，输入
$p\_{\\text{in}}=2$ 元/百万，输出 $p\_{\\text{out}}=8$ 元/百万：

$$ C\_{\\text{day}} = 10^5 \\times \\left(\\frac{3000}{10^6}\\times 2 +
\\frac{400}{10^6}\\times 8\\right) = 10^5 \\times 0.0092 = 920\\
\\text{元} $$

其中：括号内是单次成本 0.0092 元。若 2000 token 的固定前缀命中缓存且折扣为 10%，输入成本约降低
60%，说明**降低成本的杠杆首先是输入长度与缓存**。

## 降本手段

  - **缩短提示**：精简系统提示、检索只取最相关片段，见
    [提示压缩与长文本](1060_LM_Prompt_Compression.md)；
  - **使用缓存**：固定前缀放在最前，利用提示缓存，见 [语义缓存](1041_LM_Deploy_SemanticCache.md)；
  - **分级路由**：简单请求走轻量模型，见 [多模型路由](1044_LM_Deploy_ModelRouting.md)；
  - **限制输出**：`max_tokens`、要求简洁、结构化输出；
  - **批处理**：离线任务用 Batch API；
  - **自部署**：高并发稳定负载时，自建单位成本更低，见 [GPU
    选型与成本](1031_LM_Deploy_GPUSelection.md)；
  - **监控**：按调用方、功能统计 token 与成本，见 [成本与延迟优化](1101_LM_App_CostLatency.md)。

## 商业模式层面

  - 模型厂商：API、订阅、企业定制、云托管分成；
  - 应用公司：SaaS 订阅 + 用量计费，毛利受推理成本影响；
  - 开源模型：厂商以云服务、工具链、企业支持变现；
  - 趋势：同等能力的价格每年显著下降，成本结构从"买模型"转向"买算力与数据"。

## 注意

  - 价格、折扣规则随时调整，以官方定价页为准；
  - 注意**限流**（RPM / TPM）与**上下文长度加价**；
  - 隐私条款：是否用于训练、数据保留期，见 [开源与闭源模型对比](0862_LM_Intro_OpenClosed.md)。

## Reference

  - [OpenAI Pricing](https://openai.com/api/pricing/)
  - [Anthropic Pricing](https://www.anthropic.com/pricing)
  - [Prompt caching - Anthropic
    Docs](https://docs.anthropic.com/en/docs/build-with-claude/prompt-caching)
