-----

| Title     | LM VLM GUIUnderstanding                                |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-02T12:13:17Z`                                 |
| Updated @ | `2026-12-02T12:13:17Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1124) |

-----

# GUI 与屏幕理解

**GUI 理解**让模型读懂界面截图：识别按钮 / 输入框 /
菜单，理解布局与状态，并把"点击登录按钮"这样的指令**定位到屏幕坐标**。它是
[浏览器与电脑操控](1093_LM_Agent_ComputerUse.md) 的感知基础。属于 [LM
RoadMap](0858_LM_RoadMap.md)。

## 核心任务

| 任务                      | 说明                        | 例子                               |
| ----------------------- | ------------------------- | -------------------------------- |
| **GUI Grounding（元素定位）** | 给指令 / 描述，输出元素坐标或框         | "点击'提交订单'"→ (x, y)               |
| **Referring（元素描述）**     | 给坐标 / 框，输出描述 / 功能         | 这个图标是做什么的                        |
| **屏幕问答 / 摘要**           | 回答关于界面内容的问题，总结页面          | "这个页面有哪些设置项？"                    |
| **元素检测与结构解析**           | 把屏幕解析为元素列表（类型、文字、可交互性、边框） | OmniParser 输出 JSON               |
| **导航 / 动作预测**           | 给目标与当前界面，输出下一步动作          | 点击 / 输入 / 滚动                     |
| **截图转代码（UI2Code）**      | 从设计图 / 网页截图生成 HTML / CSS  | Design2Code、Sketch2Code、WebSight |
| **可访问性理解**              | 为图标生成替代文本、读屏              | Screen Reader 辅助                 |

表中三列：任务、说明、例子。

## 技术路线

``` mermaid
flowchart TD
    S["屏幕截图（可附 DOM / 无障碍树）"] --> A["路线 1：通用 VLM + 提示（输出坐标 / 动作）"]
    S --> B["路线 2：专用 GUI VLM（大量 GUI 数据训练：UI-TARS、CogAgent、ShowUI、OS-Atlas）"]
    S --> C["路线 3：屏幕解析器 + LLM（OmniParser：检测 + 描述元素 → 文本化 → LLM 决策）"]
    S --> D["路线 4：结构化界面（DOM / AXTree / Android View 层级）转文本"]
```

图中：从"直接看图"到"先解析后决策"再到"读取结构化界面"，各有精度、通用性与成本权衡。

### 1\. 通用 VLM

直接让 Claude / GPT-4o / Gemini / Qwen2.5-VL
对截图输出点击坐标。优点：零训练、通用；缺点：**坐标精度**不稳（尤其高分辨率与小控件）。Qwen2.5-VL、Claude
Computer Use 等已针对**绝对坐标 grounding**训练，精度显著提升，见 [Qwen-VL 与
InternVL](1119_LM_VLM_QwenVLInternVL.md)。

### 2\. 专用 GUI 模型

| 模型                                   | 特点                                          |
| ------------------------------------ | ------------------------------------------- |
| **CogAgent（18B）**                    | 高分辨率 1120²，低 / 高分辨率双分支，面向 GUI Agent         |
| **SeeClick**                         | 提出 GUI Grounding 预训练与 ScreenSpot 基准         |
| **ShowUI**                           | 轻量（2B）+ UI 引导的视觉 token 选择，降低冗余 token        |
| **OS-Atlas**                         | 跨平台（Web / 桌面 / 移动）GUI 基础动作模型与大规模数据合成        |
| **UI-TARS（字节）**                      | 端到端 GUI Agent 模型（含系统 2 推理、反思、轨迹学习），强于许多闭源方案 |
| **Aguvis、UGround、Jedi、GUI-R1、UI-R1** | 纯视觉 grounding / RL 提升                       |
| **Ferret-UI、Screen2Words、ScreenAI**  | 移动 / UI 理解与摘要                               |

表中两列：模型、特点。常用 **GUI 数据合成**：从网页 DOM / 无障碍树自动生成"元素—截图—指令"标注，规模可达数百万。

### 3\. 屏幕解析 + LLM（OmniParser）

用检测模型找出所有可交互元素（框）、OCR 读文字、小模型给图标生成功能描述，输出**带编号的元素清单 +
标注截图**（Set-of-Mark）；LLM 只需选择元素编号，**避免预测像素坐标**。通用、可与任意 LLM
搭配，但链路较长、依赖解析质量。

### 4\. 结构化界面

  - **Web**：DOM / 无障碍树（AXTree）+ Playwright / CDP 直接操作，精确且省 token，但无法处理画布
    / 自绘控件 / 远程桌面；
  - **Android**：UI Automator / Accessibility Service 的 View 层级；
  - **桌面**：Windows UI Automation、macOS Accessibility、AT-SPI；
  - 实践中**截图 + 结构化信息混合**最稳，见 [浏览器与电脑操控](1093_LM_Agent_ComputerUse.md)。

## Grounding 的坐标表示

| 形式            | 说明                                                      |
| ------------- | ------------------------------------------------------- |
| **绝对像素坐标**    | `(x, y)` 或框 `(x1,y1,x2,y2)`，与图像实际分辨率绑定（Qwen2.5-VL 原生支持） |
| **归一化坐标**     | 相对宽高 $\[0,1\]$ 或 $\[0,1000)$，与分辨率解耦                     |
| **元素编号（SoM）** | 在图上叠加编号，模型输出编号                                          |
| **点 vs 框**    | 点击只需中心点；框用于范围（拖拽、选择）                                    |

表中两列：形式、说明。点击准确率评估常用：**预测点落在目标元素框内**即正确。

## 基准

| 基准                                              | 内容                                                        |
| ----------------------------------------------- | --------------------------------------------------------- |
| **ScreenSpot / ScreenSpot-v2 / ScreenSpot-Pro** | 跨平台 GUI grounding；**Pro** 为高分辨率专业软件（小目标，难度极高，早期模型仅个位数准确率） |
| **OSWorld-G / UI-Vision / MMBench-GUI**         | 更细的 grounding 与理解                                         |
| **Mind2Web、AITW、AndroidControl、GUI-Odyssey**    | 动作预测（离线轨迹）                                                |
| **OSWorld / WebArena / AndroidWorld**           | 在线可执行 Agent 任务，见 [Agent 评测](1094_LM_Agent_Evaluation.md)  |
| **Design2Code / WebSight / Sketch2Code**        | 截图转代码                                                     |

表中两列：基准、内容。

## 挑战

| 挑战                          | 对策                                                                                  |
| --------------------------- | ----------------------------------------------------------------------------------- |
| **小控件 + 高分辨率**              | 动态分辨率 / 分块 / 先全局后放大裁剪，见 [高分辨率与动态分辨率](1120_LM_VLM_HighResolution.md)                 |
| **视觉 token 多（截图 1080p+）**   | UI 引导的 token 选择（ShowUI）、压缩、只送变化区域                                                   |
| **界面多样性**（平台、主题、语言、DPI）     | 大规模多平台数据 + 数据增强                                                                     |
| **状态理解**（禁用 / 选中 / 加载中）     | 带状态标注的数据                                                                            |
| **动态内容 / 动画 / 弹窗**          | 等待与重试策略、多帧观察                                                                        |
| **长时程任务一致性**                | 规划 + 反思，见 [计划与反思](1091_LM_Agent_PlanReflect.md)                                     |
| **安全**：屏幕上的**注入文本**、误点击危险按钮 | 高危确认，见 [提示注入与防护](1066_LM_Prompt_Injection.md)、[Agent 安全](1095_LM_Agent_Security.md) |
| **隐私**：截图含敏感信息              | 本地处理 / 脱敏 / 屏蔽                                                                      |

表中两列：挑战、对策。

## 实践建议

1.  **有结构化接口就用结构化**，视觉作补充；
2.  对点击动作：\*\*元素编号（SoM）\*\*或带 grounding 能力的模型，比让通用模型猜像素更稳；
3.  分辨率：保持原始截图或接近，必要时裁剪相关区域放大；
4.  每步**验证结果**（界面是否变化）；
5.  建立自己的评测集（目标应用的截图 + 目标元素标注），衡量点击准确率与任务成功率，见
    [多模态评测](1125_LM_VLM_Benchmarks.md)；
6.  微调：用自有应用的截图 + 标注（可由 DOM 自动生成）对 VLM 做 LoRA 微调，见
    [多模态对齐与指令](1122_LM_VLM_InstructionTuning.md)。

## Reference

  - [SeeClick](https://arxiv.org/abs/2401.10935) /
    [ScreenSpot-Pro](https://arxiv.org/abs/2504.07981)
  - [OmniParser](https://arxiv.org/abs/2408.00203)
  - [UI-TARS](https://arxiv.org/abs/2501.12326)
  - [OS-Atlas](https://arxiv.org/abs/2410.23218)
  - [ShowUI](https://arxiv.org/abs/2411.17465)
  - [CogAgent](https://arxiv.org/abs/2312.08914)
  - [Design2Code](https://arxiv.org/abs/2403.03163)
