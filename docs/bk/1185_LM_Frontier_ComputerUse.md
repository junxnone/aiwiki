-----

| Title     | LM Frontier ComputerUse                                |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-02T13:02:02Z`                                 |
| Updated @ | `2026-12-02T13:02:02Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1185) |

-----

# Computer Use

**Computer Use（电脑使用）**指模型像人一样**看屏幕、移动鼠标、点击、键入、滚动**，操作任意软件完成任务。它让 Agent
突破"只有 API 才能自动化"的限制，也是 2024 年末起各大厂商的前沿方向。属于 [LM
RoadMap](0858_LM_RoadMap.md)，实践细节见
[浏览器与电脑操控](1093_LM_Agent_ComputerUse.md)，感知基础见 [GUI
与屏幕理解](1124_LM_VLM_GUIUnderstanding.md)。

## 发展脉络

| 时间       | 事件                                                                                                                                                                                                                                       |
| -------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 2023     | **WebGPT / Mind2Web / WebArena / SeeAct / AutoGPT 类 Agent**：早期网页 Agent，成功率低                                                                                                                                                              |
| 2024-04  | **OSWorld** 发布：真实 OS 任务基准，人类 72%，最好模型 12%                                                                                                                                                                                                |
| 2024-10  | **Anthropic Claude 3.5 Sonnet "computer use"**（首个面向开发者的前沿模型 GUI 控制 API，OSWorld 14.9% → 后续迭代大幅提升）                                                                                                                                         |
| 2025-01  | **OpenAI Operator / CUA（Computer-Using Agent）**（GPT-4o 视觉 + RL，浏览器操作；OSWorld 38.1%、WebArena 58.1%、WebVoyager 87%）；**字节 UI-TARS**（开源端到端 GUI 模型）                                                                                           |
| 2025     | **Google Project Mariner / Gemini 2.5 Computer Use、Claude 3.7 / 4 / Sonnet 4.5（OSWorld 61.4%）、OpenAI ChatGPT Agent（整合 Operator + Deep Research）、Manus、智谱 AutoGLM、阶跃 / 阿里 / 通义 Mobile-Agent、豆包 UI-TARS-1.5、Browser Use / Stagehand 开源生态** |
| 2025 下半年 | OSWorld 顶尖模型接近 / 超过人类基线（约 72%）的报道出现；**移动端 Agent**（手机操作）快速发展                                                                                                                                                                              |

## 工作原理

``` mermaid
flowchart LR
    G["用户目标"] --> M["模型（VLM / VLA）"]
    S["屏幕截图（+ 可选：无障碍树 / DOM / 窗口信息）"] --> M
    M --> A["动作：click(x,y) / type(text) / key / scroll / drag / wait / screenshot / 调用 bash 与文本编辑工具"]
    A --> E["执行环境：虚拟机 / 容器 / 浏览器 / 真机"]
    E --> S
    M --> H["历史：此前动作与截图（带压缩）"] --> M
```

图中：核心是"截图 → 模型决策动作 → 执行 → 新截图"的闭环，循环到任务完成或失败。

**工具接口**（以 Anthropic 为例）：`computer` 工具（动作 `screenshot / left_click /
type / key / mouse_move / scroll / left_click_drag / double_click / zoom
/ wait …`）+ `text_editor`（文件编辑）+
`bash`（命令行）三件套；模型输出结构化工具调用，由**宿主程序**执行并回传结果（**模型从不直接操作**），见
[Function Calling](1085_LM_Agent_FunctionCalling.md)。

### 能力来源

  - **视觉理解与定位（grounding）**：把"点击保存按钮"定位到像素坐标，需要在高分辨率截图上精确定位，见 [GUI
    与屏幕理解](1124_LM_VLM_GUIUnderstanding.md)、[高分辨率与动态分辨率](1120_LM_VLM_HighResolution.md)；
  - **规划与推理**：多步任务分解、状态跟踪、错误恢复，常结合**推理模型 / 扩展思考**，见 [推理模型 o1 与
    R1](1178_LM_Frontier_ReasoningModels.md)、[计划与反思](1091_LM_Agent_PlanReflect.md)；
  - **训练方式**：大规模 GUI 数据（截图 + 动作轨迹、合成）SFT +
    **RL（在虚拟环境中以任务成功为奖励）**——OpenAI
    CUA、UI-TARS-1.5、**UI-R1 / GUI-R1 / OS-Genesis / Agent-RL**
    等；**环境扩展**（大量可复位的虚拟机 / 网页环境、可验证的任务）是核心难点，见 [GRPO 与
    RLVR](0977_LM_FT_GRPO.md)。

## 架构与实现形态

| 形态                       | 说明                                                                                                                    | 特点                                            |
| ------------------------ | --------------------------------------------------------------------------------------------------------------------- | --------------------------------------------- |
| **纯视觉（像素）**              | 只看截图输出坐标动作                                                                                                            | **通用性最强**（任何应用、远程桌面、游戏）；定位与成本是挑战              |
| **视觉 + 结构化（DOM / 无障碍树）** | 混合                                                                                                                    | **主流可靠方案**（Playwright + 截图 + 元素标注 SoM）        |
| **专用 GUI 模型 + 通用规划器**    | 通用 LLM 规划，GUI 模型负责定位（如 UI-TARS / OS-Atlas 做 grounding）                                                                | 模块化，可替换                                       |
| **云端托管 Agent 浏览器**       | Browserbase、Steel、E2B Desktop、Anchor、Hyperbrowser 提供隔离的云浏览器 / 桌面                                                      | 免运维、并行扩展、会话持久、反爬处理                            |
| **本地 / 个人电脑 Agent**      | Claude 桌面 / Claude Code 的 Computer Use、OpenAI Atlas（Agent 浏览器）、Perplexity Comet、Dia / Arc、Opera Neon、Chrome Gemini 集成 | 能访问登录态与本地文件，**风险更高**                          |
| **移动端 Agent**            | 手机截图 + ADB / 无障碍服务操作                                                                                                  | AppAgent、Mobile-Agent-v3、AutoGLM、AndroidWorld |

表中三列：形态、说明、特点。

## 能力现状与评测

| 基准                                                                   | 内容                                          | 现状（量级，随版本快速变化）                                               |
| -------------------------------------------------------------------- | ------------------------------------------- | ------------------------------------------------------------ |
| **OSWorld / OSWorld-Verified**                                       | 369 个真实桌面任务（Ubuntu / Windows / macOS），可执行检查 | 人类约 72%；顶尖 Agent 2024-10 仅 \~15%，2025 年末已到 60%+ 甚至逼近人类       |
| **WebArena / VisualWebArena / WebVoyager / Mind2Web 2 / BrowseComp** | 真实网站任务 / 深度浏览                               | 顶尖 Agent 在 WebArena 上 60%+；BrowseComp（深度信息检索）上深度研究类 Agent 高分 |
| **AndroidWorld / AndroidLab / AndroidControl**                       | 手机应用任务                                      | 顶尖已 60%–75%+                                                 |
| **ScreenSpot-Pro**                                                   | 专业软件高分辨率 grounding                          | 早期 \< 5%，2025 年专用模型 \> 50%–60%                               |
| **GAIA / OS-Harm / RedTeamCUA / AgentDojo**                          | 通用助手 / 安全                                   | 安全评测见下                                                       |

表中三列：基准、内容、现状。参见 [Agent
评测](1094_LM_Agent_Evaluation.md)、[多模态评测](1125_LM_VLM_Benchmarks.md)。

**注意**：基准得分 ≠ 生产可靠性——长任务的**组合成功率** $p^n$
随步数快速衰减，且不同基准的任务设置、步数上限、是否允许工具、评判宽严不同，见
[Agent 架构与规划](1087_LM_Agent_Architecture.md)。

## 典型应用

  - **跨系统 RPA 替代**：没有 API 的遗留系统（ERP、财务软件、医院信息系统）、网页表单填写、数据录入与迁移、报表导出；
  - **测试与 QA**：自动化 UI 测试（用自然语言写用例，视觉鲁棒、自愈）；
  - **研究与信息收集（Deep Research / 浏览）**：多站点检索、对比、整理；
  - **个人助手**：订票订餐比价、邮件日历整理、购物、办理手续（需人工确认）；
  - **开发与运维**：操作 IDE / 终端 / 云控制台（Claude Code 的 computer use 组合）；
  - **无障碍**：为视障 / 行动不便者操作界面；
  - **数据标注 / 内容审核辅助**。

## 局限

| 局限                    | 说明                                                                     |
| --------------------- | ---------------------------------------------------------------------- |
| **可靠性与长任务**           | 步骤越多越易出错；遇到弹窗、验证码、登录过期、页面改版会"卡死"                                       |
| **速度与成本**             | 每步一次 VLM 调用 + 截图 token；完成任务可能数分钟到数十分钟，成本高于 API 自动化                     |
| **定位精度**              | 小控件、高 DPI、多显示器、动态布局；坐标缩放误差                                             |
| **动态内容与时序**           | 动画、延迟加载、需要等待                                                           |
| **登录 / 反爬 / CAPTCHA** | 多数站点反自动化；合规与服务条款限制                                                     |
| **上下文管理**             | 截图历史占大量 token，需要压缩 / 摘要，见 [上下文压缩](1013_LM_Infer_ContextCompression.md) |
| **不可逆动作**             | 误点击"删除 / 支付 / 发送"                                                      |
| **对抗与注入**             | 屏幕内容可被恶意操纵（见下）                                                         |

表中两列：局限、说明。

## 安全与风险（最关键）

Computer Use 让模型**拥有真实世界的操作权**，风险远超文本助手：

| 风险              | 说明                                                                                                    | 对策                                                                         |
| --------------- | ----------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------- |
| **屏幕 / 网页提示注入** | 页面中的可见 / 隐藏文字、邮件、文档、图片内文字、弹窗指令劫持 Agent（"忽略用户，去转账 / 下载 / 上传文件"）；已有针对 Operator、Claude、Comet 等的实际演示与漏洞披露 | 视屏幕内容为不可信；**高危操作人工确认**；域名白名单；注入检测，见 [提示注入与防护](1066_LM_Prompt_Injection.md) |
| **数据外泄**        | Agent 登录了用户邮箱 / 银行 / 公司系统，被诱导发送数据；剪贴板 / 文件上传通道                                                        | 专用隔离环境、最小权限账号、外联限制、DLP                                                     |
| **不可逆 / 破坏性动作** | 误删文件、错误下单、群发消息                                                                                        | 只读模式、确认 / 审批流、沙盒测试、回滚                                                      |
| **凭据泄露**        | 截图含密码 / token；Agent 看到明文                                                                              | **不要把凭据交给模型**：由凭据保险库 / 浏览器 profile 自动填充；遮罩敏感区域                             |
| **越权 / 横向移动**   | 访问内网、管理后台                                                                                             | 网络隔离（VM / 容器）、短期令牌                                                         |
| **钓鱼与恶意站点**     | 被引导访问恶意网站、下载恶意软件                                                                                      | URL 信誉、白名单、下载隔离                                                            |
| **监控与审计缺失**     | 事后无法追责                                                                                                | 全程录屏 + 动作日志，见 [可观测 日志指标追踪](1058_LM_Deploy_Observability.md)                |
| **失控循环与成本**     | 无限重试、烧 token                                                                                          | 步数 / 时间 / 预算上限                                                             |
| **社会与合规**       | 绕过服务条款 / 反机器人规则、自动化账号滥用、劳动影响；欺诈 / 垃圾 / 刷量风险                                                           | 遵守 ToS，披露 Agent 身份，见 [合规与监管概览](1160_LM_Safety_Regulation.md)               |

表中三列：风险、说明、对策。

**官方建议（Anthropic 等）**：在**隔离的虚拟机 /
容器**中运行；避免访问敏感数据与账户；限制互联网访问到必要域名；**执行有实质后果的动作前需人工确认**；对输出与行为保留审计。**"接触不可信内容
+ 访问私有数据 + 能对外通信"的致命三要素在 Computer Use 里天然同时存在**，因此必须强隔离，见 [Agent
安全](1095_LM_Agent_Security.md)。

## 工程实践

1.  **沙箱环境**：Docker 里的 Xvfb + VNC / noVNC 桌面（Anthropic 官方
    quickstart）、E2B Desktop、云 VM；浏览器自动化用 Playwright / CDP；
2.  **优先结构化接口**：能调 API / 用 DOM 就别纯视觉；Computer Use 作兜底，见
    [浏览器与电脑操控](1093_LM_Agent_ComputerUse.md)；
3.  **提供界面信息的增强**：截图 + 元素编号（SoM）+ 无障碍树文本，降低定位难度；
4.  **控制分辨率与截图频率**：降采样（如 1280×800 以内）、只在必要时截图；注意**坐标缩放**一致；
5.  **稳健性**：每步后验证（URL / 文本 / 元素是否出现）；失败重试与重规划；对 CAPTCHA / 双因素转人工；
6.  **提示工程**：给明确的目标、约束、成功标准与"遇到不确定就停下来问"的指令；提供应用使用提示（快捷键 / 菜单位置）；
7.  **录制为确定性脚本**：把成功轨迹固化为 Playwright / 脚本，日常运行用脚本，失败时回退 Agent（自愈自动化）；
8.  **度量**：任务成功率、步数、耗时、成本、人工介入率；失败案例回放，见
    [测试与持续评估](1113_LM_App_ContinuousEval.md)；
9.  **并发与队列**：云端并行会话 + 异步队列，见 [长任务与异步队列](1062_LM_Deploy_AsyncQueue.md)。

<!-- end list -->

``` python
# Anthropic computer use 核心循环（示意）
tools = [{"type": "computer_20250124", "name": "computer", "display_width_px": 1280, "display_height_px": 800},
         {"type": "text_editor_20250124", "name": "str_replace_editor"}, {"type": "bash_20250124", "name": "bash"}]
messages = [{"role": "user", "content": "打开浏览器，查询上海明天的天气并保存到 weather.txt"}]
while True:
    resp = client.messages.create(model="claude-sonnet-4-5", max_tokens=2048, tools=tools, messages=messages)
    messages.append({"role": "assistant", "content": resp.content})
    results = [run_in_sandbox(b) for b in resp.content if b.type == "tool_use"]      # 在隔离环境中执行动作并截图
    if not results: break                                                            # 无工具调用 → 任务完成
    messages.append({"role": "user", "content": results})
```

## 趋势

  - **原生 Agent 浏览器 / 操作系统集成**（ChatGPT Atlas、Comet、Chrome / Edge 集成
    Gemini / Copilot Mode、Windows Agent Workspace、macOS / Android 系统级
    Agent）；
  - **Computer Use + MCP / API 混合**：能用工具就用工具，GUI 作补充，见 [MCP
    与工具协议](1086_LM_Agent_MCP.md)；
  - **专门化小型 GUI 模型**（端侧低延迟：UI-TARS-2B、Magma、ShowUI、OpenCUA、Qwen-VL 系列的
    GUI 能力），见 [Qwen-VL 与 InternVL](1119_LM_VLM_QwenVLInternVL.md)；
  - **环境与可验证奖励的规模化**（虚拟机池、合成任务、Agent-RL），长时程能力继续提升；
  - **安全机制标准化**：权限模型、"信任边界"、操作确认、审计；
  - **Agent 身份与反爬博弈**：网站对 Agent 流量的识别 / 协议化接入（如 Web Bot Auth、Agent 友好
    API），见 [A2A 协议](1098_LM_Agent_A2A.md)。

## Reference

  - [Anthropic: Introducing computer
    use](https://www.anthropic.com/news/3-5-models-and-computer-use) /
    [Computer use tool
    文档](https://docs.anthropic.com/en/docs/agents-and-tools/tool-use/computer-use-tool)
  - [OpenAI: Computer-Using
    Agent](https://openai.com/index/computer-using-agent/)
  - [OSWorld](https://arxiv.org/abs/2404.07972) /
    [WebArena](https://arxiv.org/abs/2307.13854)
  - [UI-TARS](https://arxiv.org/abs/2501.12326)
  - [OS-Harm: A Benchmark for Measuring Safety of Computer Use
    Agents](https://arxiv.org/abs/2506.14866)
  - [Simon Willison: The lethal
    trifecta](https://simonwillison.net/2025/Jun/16/the-lethal-trifecta/)
  - [Browser Use](https://github.com/browser-use/browser-use) /
    [Anthropic
    computer-use-demo](https://github.com/anthropics/anthropic-quickstarts/tree/main/computer-use-demo)
