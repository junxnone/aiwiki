-----

| Title     | LM Agent CodeSandbox                                   |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-02T11:56:40Z`                                 |
| Updated @ | `2026-12-02T11:56:40Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1092) |

-----

# 代码解释器与沙箱

让模型**写代码并执行**，能精确计算、处理数据、画图、转换文件、验证推理——把 LLM
不擅长的"确定性计算"外包给解释器。但**执行模型生成的代码**意味着执行不可信代码，必须有**沙箱**。属于
[LM RoadMap](0858_LM_RoadMap.md)，工具基础见 [Function
Calling](1085_LM_Agent_FunctionCalling.md)。

## 为什么需要代码解释器

| LLM 的弱点            | 用代码解决                                                           |
| ------------------ | --------------------------------------------------------------- |
| **算术 / 精确计算易错**    | 用 Python 计算（Program-of-Thought / PAL）                           |
| **大数据 / 表格分析**     | pandas / SQL 处理，只把摘要回传                                          |
| **绘图 / 可视化**       | matplotlib 生成图片                                                 |
| **文件处理**           | 读取 Excel / PDF / 压缩包，转换格式                                       |
| **需要验证**           | 运行测试、复现结果，提供**可靠的外部反馈**，见 [计划与反思](1091_LM_Agent_PlanReflect.md) |
| **随机 / 时间 / 环境信息** | 查询系统状态                                                          |

表中两列：LLM 的弱点、用代码解决。

``` mermaid
sequenceDiagram
    participant M as 模型
    participant S as 沙箱内的解释器
    M->>S: 代码（Python）
    S-->>M: stdout / stderr / 返回值 / 生成的文件 / 图片
    M->>S: 修正后的代码（若报错）
    S-->>M: 结果
    M-->>M: 基于结果撰写最终答复
```

图中：模型写代码 → 沙箱执行 → 结果（含报错）回传 → 模型据此修正或作答，形成"写—运行—看—改"的循环。

## 产品形态

  - **托管**：OpenAI Code Interpreter / Advanced Data Analysis、Anthropic 的
    Code Execution tool、Gemini Code Execution；
  - **自建**：Jupyter kernel + 沙箱、E2B、Daytona、Modal
    Sandboxes、Riza、Pyodide（浏览器内 WASM Python）、Open
    Interpreter、smolagents `CodeAgent`、LangChain
    `PythonREPLTool`（**默认不安全**）；
  - **Code-Act 范式**：Agent 用**代码**作为统一的行动空间（一段代码可组合多个工具调用、循环、条件），比逐个 JSON
    工具调用更灵活、步数更少（CodeAct、smolagents）。

## 为什么必须沙箱

模型生成的代码可能因**幻觉、被注入的指令或恶意用户**而包含危险行为：

| 风险              | 例子                                                     |
| --------------- | ------------------------------------------------------ |
| **读取 / 窃取敏感数据** | 读 `~/.ssh`、环境变量里的 API Key、其他用户的文件                      |
| **破坏性操作**       | `rm -rf /`、覆盖文件、`DROP TABLE`                           |
| **网络滥用 / 外泄**   | 把数据 POST 到攻击者服务器；SSRF 访问内网 / 云元数据服务（`169.254.169.254`） |
| **资源耗尽**        | 死循环、fork 炸弹、占满内存 / 磁盘 / CPU（DoS）                       |
| **逃逸与提权**       | 利用内核 / 容器漏洞突破到宿主机                                      |
| **持久化 / 横向移动**  | 写入定时任务、扫描内网                                            |
| **供应链**         | `pip install` 恶意包                                      |

表中两列：风险、例子。叠加
[提示注入](1066_LM_Prompt_Injection.md)：网页或文档里的恶意指令可诱导模型写出并执行上述代码，见
[Agent 安全](1095_LM_Agent_Security.md)。

## 隔离技术

| 隔离方式                                           | 强度      | 启动速度     | 特点                                             |
| ---------------------------------------------- | ------- | -------- | ---------------------------------------------- |
| **进程 + 受限用户 / rlimit / seccomp**               | 弱       | 快        | 简单，防护有限                                        |
| **容器（Docker / runc）+ 资源限制 + 只读文件系统 + 去能力**     | 中       | 快（秒级以内）  | 共享宿主内核，**内核漏洞可逃逸**；需加固                         |
| **gVisor（用户态内核）**                              | 中高      | 较快       | 拦截并重新实现系统调用，缩小内核攻击面                            |
| **microVM（Firecracker、Kata、Cloud Hypervisor）** | **高**   | 较快（百毫秒级） | 独立内核 + 硬件虚拟化隔离，**多租户的推荐方案**（E2B、AWS Lambda 底层） |
| **WebAssembly（Pyodide / WASI）**                | 高（能力模型） | 快        | 默认无系统访问；库生态受限；适合轻量计算                           |
| **完整虚拟机**                                      | 高       | 慢        | 隔离最强，成本高                                       |

表中四列：隔离方式、强度、启动速度、特点。**对来自不可信用户 / 提示的代码，应至少使用 gVisor 或 microVM 级隔离。**

## 沙箱加固清单

1.  **网络默认关闭**；确需联网时使用**出站白名单**（域名 / 端口），屏蔽内网段与云元数据地址，经代理审计；
2.  **文件系统**：只读基础镜像；仅挂载一个**临时、隔离的工作目录**；不挂载宿主敏感路径；
3.  **无凭据**：不在沙箱环境变量中放密钥；需要访问外部服务时由**沙箱外的受控代理**代为调用并限权；
4.  **资源限制**：CPU、内存、磁盘、进程数、**执行超时**（wall-clock）、输出大小上限；
5.  **最小权限**：非 root、去除 capabilities、`no-new-privileges`、seccomp /
    AppArmor；
6.  **每会话 / 每任务独立沙箱**，**用后销毁**（防跨用户泄漏与持久化）；
7.  **依赖管理**：预装白名单库；`pip install` 走受控镜像或禁用；
8.  **输出处理**：回传前截断、审核（可能含敏感信息或注入文本）；文件下载走扫描；
9.  **审计日志**：记录执行的每段代码、输入输出、网络访问；
10. **监控与告警**：异常 CPU / 网络、逃逸尝试；
11. **高危动作人工确认**：需要外部写操作（发邮件、付款）不要在沙箱里直接做，通过**受控工具**并走审批。

## 工程实践

  - **状态保持**：同一会话内复用 Jupyter kernel，变量跨轮保留（数据分析体验）；会话超时回收；
  - **错误回传**：把完整 traceback 返回，模型常能自行修复；限制重试次数；
  - **文件与图片**：把生成的文件存对象存储并返回链接 / 句柄；图片回传给多模态模型自检，见 [LM
    VLM](0506_LM_VLM.md)；
  - **超大输出**：只回传摘要（`df.head()`、统计信息）而非整表，节省上下文，见
    [上下文压缩](1013_LM_Infer_ContextCompression.md)；
  - **冷启动**：预热池化沙箱，降低首次延迟；
  - **成本**：沙箱 CPU 时长计费，设置并发与配额，见 [计费与限流](1053_LM_Deploy_RateLimit.md)；
  - **确定性**：固定库版本与随机种子，便于复现；
  - **语言**：Python 为主，也可 JavaScript / Bash / SQL（SQL 需只读账号与白名单，见 [数据分析与
    Text2SQL](1106_LM_App_Text2SQL.md)）。

<!-- end list -->

``` python
# 以 E2B 为例（microVM 沙箱）
from e2b_code_interpreter import Sandbox
with Sandbox() as sbx:                                              # 每次创建独立隔离环境
    exe = sbx.run_code("import pandas as pd; df = pd.read_csv('/home/user/data.csv'); print(df.describe())")
    print(exe.logs.stdout, exe.error)                               # 回传 stdout / 报错给模型
```

## 评估

  - **执行成功率**与**修复轮数**；
  - **答案正确率**（对比无解释器基线）；
  - **安全测试**：红队尝试逃逸、外泄、资源耗尽，见 [红队测试与越狱](1163_LM_Safety_RedTeam.md)；
  - 基准：**SWE-bench、DS-1000、DA-Code、InfiAgent-DABench**，见 [Agent
    评测](1094_LM_Agent_Evaluation.md)。

## 常见陷阱

1.  直接在应用服务器进程里 `exec()` 模型代码（极危险）；
2.  沙箱能访问内网 / 元数据服务；
3.  沙箱里留有 API Key；
4.  多用户共享同一个长期会话 / 容器；
5.  没有超时与资源上限，被死循环拖垮；
6.  工具返回的大输出占满上下文；
7.  相信"提示里写了不许做坏事"就足够。

## Reference

  - [Program of Thoughts](https://arxiv.org/abs/2211.12588) /
    [PAL](https://arxiv.org/abs/2211.10435)
  - [Executable Code Actions Elicit Better LLM Agents
    (CodeAct)](https://arxiv.org/abs/2402.01030)
  - [E2B](https://e2b.dev/) /
    [Firecracker](https://firecracker-microvm.github.io/) /
    [gVisor](https://gvisor.dev/)
  - [smolagents: secure code
    execution](https://huggingface.co/docs/smolagents/tutorials/secure_code_execution)
  - [OpenAI Code
    Interpreter](https://platform.openai.com/docs/guides/tools-code-interpreter)
