-----

| Title     | LM Agent ComputerUse                                   |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-02T11:56:44Z`                                 |
| Updated @ | `2026-12-02T11:56:44Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1093) |

-----

# 浏览器与电脑操控

**Computer Use / Browser Use** 让 Agent 像人一样通过**屏幕观察 +
鼠标键盘操作**使用网页与桌面软件——没有 API 的系统也能自动化。属于
[LM RoadMap](0858_LM_RoadMap.md)，前沿见 [Computer
Use](1185_LM_Frontier_ComputerUse.md)，屏幕理解见 [GUI
与屏幕理解](1124_LM_VLM_GUIUnderstanding.md)。

## 基本循环

``` mermaid
flowchart LR
    S["感知：截图 / DOM / 无障碍树"] --> M["模型：理解界面，决定下一步动作"] --> A["动作：点击(x,y) / 输入 / 滚动 / 快捷键 / 打开 URL"] --> E["环境：浏览器 / 桌面 / 手机"] --> S
```

图中：每一步观察当前界面状态，模型输出一个 UI 动作，环境更新后进入下一步，直到任务完成。

## 两类感知与动作方式

| 方式                  | 感知                                | 动作                                | 优缺点                                               |
| ------------------- | --------------------------------- | --------------------------------- | ------------------------------------------------- |
| **纯视觉（像素级）**        | 屏幕截图（VLM 看图）                      | 屏幕坐标点击 / 键盘                       | **通用**（任何应用，含桌面 / 游戏 / 远程桌面）；坐标定位难、截图 token 贵、速度慢 |
| **结构化（DOM / 无障碍树）** | 页面的 DOM、可访问性树（AXTree）转成文本         | 通过元素 ID / 选择器操作（Playwright / CDP） | **精确、省 token、快**；仅限 Web 或支持无障碍接口的应用；复杂页面 DOM 过大   |
| **混合**              | 截图 + 带编号标注的可交互元素（Set-of-Mark）+ 文本 | 元素编号点击                            | **主流做法**：视觉理解 + 精确定位                              |

表中四列：方式、感知、动作、优缺点。

**Set-of-Mark（SoM）**：在截图上给每个可交互元素叠加编号框，模型只需输出"点击 \#12"，避免预测像素坐标。

## 典型系统与产品

  - **Anthropic Computer Use**（Claude 的 computer
    工具：`screenshot`、`mouse_move`、`left_click`、`type`、`key`、`scroll`…）；
  - **OpenAI Operator / Computer-Using Agent（CUA）**；
  - **Google Project Mariner / Gemini 的 Computer Use**；
  - **开源**：**Browser
    Use**、**Stagehand**、**Skyvern**、**LaVague**、**OpenHands**、**UI-TARS（字节）**、**Agent-S**、**OS-Atlas
    / OmniParser（屏幕解析）**、**Playwright MCP**，见 [MCP
    与工具协议](1086_LM_Agent_MCP.md)；
  - **专用 GUI 模型**：UI-TARS、CogAgent、ShowUI、Qwen-VL 系列的 grounding 能力，见
    [Qwen-VL 与 InternVL](1119_LM_VLM_QwenVLInternVL.md)。

## 关键技术挑战

| 挑战                      | 说明 / 对策                                                                 |
| ----------------------- | ----------------------------------------------------------------------- |
| **GUI grounding（元素定位）** | 把"点击提交按钮"映射到准确坐标；用 SoM、专用 grounding 模型、DOM 辅助                           |
| **长时程规划**               | 任务几十步，一步错误可能全盘皆输；计划 + 反思 + 检查点，见 [计划与反思](1091_LM_Agent_PlanReflect.md)  |
| **动态页面**                | 弹窗、加载延迟、懒加载、验证码、登录；等待策略与重试                                              |
| **截图成本**                | 高分辨率图占大量 token；降采样、裁剪关注区域，见 [高分辨率与动态分辨率](1120_LM_VLM_HighResolution.md) |
| **延迟**                  | 每步一次 VLM 调用 + 截图；并行、缓存、批处理动作、更快的模型                                      |
| **状态与上下文管理**            | 历史截图占空间；只保留近 $N$ 步或文本摘要                                                 |
| **可靠性**                 | 当前最好系统在 OSWorld 上仍低于人类（人类约 72%）；复杂任务成功率有限                               |
| **泛化**                  | 不同网站 / 应用界面差异大                                                          |

表中两列：挑战、说明 / 对策。

## 评测基准

| 基准                                                                    | 内容                                            |
| --------------------------------------------------------------------- | --------------------------------------------- |
| **OSWorld**                                                           | 真实 Ubuntu / Windows / macOS 桌面任务（369 个），可执行评测 |
| **WebArena / VisualWebArena**                                         | 自托管真实网站（电商、论坛、GitLab、CMS）的任务                  |
| **Mind2Web / Online-Mind2Web**                                        | 真实网站的跨站点任务                                    |
| **WebVoyager、BrowseComp**（深度浏览）、**AndroidWorld / AndroidControl**（手机） | 各平台                                           |
| **ScreenSpot / ScreenSpot-Pro**                                       | GUI grounding（元素定位）准确率                        |

表中两列：基准、内容。参见 [Agent 评测](1094_LM_Agent_Evaluation.md)。

## 安全与风险（重点）

Computer Use 赋予模型**真实世界的行动能力**，风险显著高于纯文本：

| 风险            | 说明                                       | 对策                                                             |
| ------------- | ---------------------------------------- | -------------------------------------------------------------- |
| **间接提示注入**    | 网页 / 邮件 / 文档中的**可见或隐藏文字**诱导 Agent 执行恶意操作 | 视页面内容为不可信；隔离；高危动作人工确认，见 [提示注入与防护](1066_LM_Prompt_Injection.md) |
| **数据外泄**      | Agent 登录了用户账户，可被诱导把数据发送出去                | 最小权限账号、域名白名单、禁止跨站粘贴敏感数据                                        |
| **误操作**       | 删除数据、错误下单、发送邮件                           | 只读模式、**操作前确认**、可撤销、沙盒测试账号                                      |
| **凭据暴露**      | 截图含密码；Agent 看到登录信息                       | 不要让模型看到凭据；用凭据保险库注入；隔离浏览器配置                                     |
| **越权访问**      | 访问内网 / 管理后台                              | 网络隔离、专用 VM / 容器                                                |
| **恶意网站利用**    | 钓鱼页面诱导                                   | 域名白名单；独立一次性环境                                                  |
| **失控循环 / 成本** | 无限重试                                     | 步数 / 时间 / 预算上限                                                 |

表中三列：风险、说明、对策。**部署原则：专用虚拟机 / 容器 + 受限账号 + 域名白名单 + 高风险动作人工批准 + 完整日志录屏**，见
[Agent
安全](1095_LM_Agent_Security.md)、[代码解释器与沙箱](1092_LM_Agent_CodeSandbox.md)。

## 工程实践

1.  **优先使用 API / 结构化接口**；只有无 API 时才用 Computer Use（更脆弱、更慢、更贵）；
2.  能用 **DOM / 无障碍树**就别只靠截图；两者结合；
3.  动作后**验证结果**（页面是否变化、URL / 文本是否符合预期）再继续；
4.  设置**每步超时、总步数上限**与"卡住检测"（连续相同截图）；
5.  **录屏 + 步骤日志**便于调试与审计；
6.  对频繁任务**录制为确定性脚本**（把成功的 Agent 轨迹固化为 Playwright 脚本），日常运行用脚本，失败时回退
    Agent（自愈自动化）；
7.  把登录态、Cookie 放在受控的**浏览器配置文件**中；
8.  成本控制：低分辨率截图、小模型处理简单步骤，见
    [成本优化与削峰](1059_LM_Deploy_CostOptimization.md)。

<!-- end list -->

``` python
# Browser Use 风格示例（概念）
from browser_use import Agent
agent = Agent(task="在内部报销系统中查找上月未审批的单据并导出为 CSV", llm=llm,
              allowed_domains=["expense.example.com"], max_steps=30)
history = await agent.run()
```

## Reference

  - [Anthropic: Computer
    use](https://docs.anthropic.com/en/docs/agents-and-tools/tool-use/computer-use-tool)
  - [OSWorld](https://arxiv.org/abs/2404.07972)
  - [WebArena](https://arxiv.org/abs/2307.13854)
  - [UI-TARS](https://arxiv.org/abs/2501.12326)
  - [OmniParser](https://arxiv.org/abs/2408.00203)
  - [Browser Use](https://github.com/browser-use/browser-use)
