-----

| Title     | LM Deploy RateLimit                                    |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-02T11:36:04Z`                                 |
| Updated @ | `2026-12-02T11:36:04Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1053) |

-----

# 计费与限流

LLM 服务成本与请求的 **token 数**强相关，且单个请求可以非常重。因此限流与计费要**以 token
为单位**，而不是简单的请求数。属于 [LM
RoadMap](0858_LM_RoadMap.md)，过载保护见
[弹性伸缩与排队](1051_LM_Deploy_Autoscaling.md)。

## 为什么不能只按请求数

一个 100 token 的请求与一个 100K token 的请求占用的 GPU 资源相差千倍。因此需要多维配额：

| 维度                          | 含义                  | 常见单位      |
| --------------------------- | ------------------- | --------- |
| **RPM / RPS**               | 每分钟 / 秒请求数          | 防止连接洪水    |
| **TPM（输入 + 输出 token / 分钟）** | 吞吐配额                | 主要成本维度    |
| **并发数**                     | 同时在途请求              | 保护 GPU 容量 |
| **单请求上限**                   | 最大输入长度、`max_tokens` | 防止超长请求独占  |
| **日 / 月预算**                 | 金额或 token 总量        | 成本控制      |
| **模型级配额**                   | 贵模型更严               | 分层定价      |

表中三列：维度、含义、常见单位。

## 限流算法

| 算法                    | 原理                         | 特点           |
| --------------------- | -------------------------- | ------------ |
| **固定窗口**              | 每个时间窗计数                    | 简单，边界突发      |
| **滑动窗口**              | 精确统计最近 $W$ 秒               | 平滑，开销略大      |
| **令牌桶（Token Bucket）** | 以速率 $r$ 填充令牌，容量 $b$，请求消耗令牌 | **允许突发**，最常用 |
| **漏桶（Leaky Bucket）**  | 固定速率流出                     | 严格平滑         |
| **并发限制（信号量）**         | 控制在途请求数                    | 保护后端         |

表中三列：算法、原理、特点。令牌桶的容量与速率：

$$ \\text{允许的请求量}\\le b+r\\cdot t $$

其中：$b$ 是桶容量（允许的瞬时突发量）；$r$ 是令牌填充速率；$t$ 是时间窗口。以 **token 为令牌**，实现 TPM 限流。

**难点：输出长度事先未知**。常见做法：

1.  **预扣 + 结算**：请求进入时按 `输入 token + max_tokens` 预扣配额，生成结束后按实际用量退还差额；
2.  **估算**：按历史平均输出长度预估；
3.  **流式中途检查**：边生成边累计，超额则终止；
4.  对 `max_tokens` 设上限，防止滥用。

## 架构位置

``` mermaid
flowchart LR
    C["客户端"] --> G["API 网关：认证 → 限流 / 配额 → 计量 → 路由"] --> E["推理引擎"]
    G --> R[("Redis：计数 / 令牌桶")]
    E --> U["用量事件（实际 token）"] --> B["计费系统 / 账单"]
```

图中：网关统一做认证与限流（计数存 Redis 以支持多网关实例），推理完成后上报实际用量给计费。

  - **网关选型**：Envoy / Kong / APISIX / NGINX、**LiteLLM
    Proxy、Portkey、Higress AI Gateway、Cloudflare AI Gateway**（原生支持
    token 限流、预算、多供应商路由），见 [LM Deploy
    Gateway](0851_LM_Deploy_Gateway.md)；
  - **分布式计数**：Redis（Lua 脚本保证原子）、本地 + 全局两级；
  - **标识**：API Key / 租户 / 用户 / 项目分层配额。

## 计费模型

| 模型             | 说明                                  |
| -------------- | ----------------------------------- |
| **按 token 计费** | 输入、输出分别定价（输出通常 3–5×）；缓存命中的输入折扣；业界标配 |
| **按请求 / 按调用**  | 简单场景                                |
| **包月 / 预留吞吐**  | 保证 TPM / 并发（"预置吞吐 PTU"）             |
| **阶梯 / 用量折扣**  | 量大价低                                |
| **按 GPU 时间**   | 专用端点                                |
| **附加项**        | 工具调用、图像、长上下文、微调模型托管费                |

表中两列：模型、说明。

**计量要点**：

  - 以**推理引擎返回的
    `usage`**（`prompt_tokens`、`completion_tokens`、`cached_tokens`）为准，而非网关估算；
  - 失败 / 取消请求的计费规则（已生成部分是否计费）；
  - 推理模型的**思维 token**是否计入输出；
  - **幂等**与对账：用量事件带请求 ID，防重复计费；
  - 实时展示余额与用量，提前预警。

## 公平与防滥用

  - **多租户公平**：防止大户占满容量，可用 **VTC（虚拟 token 计数）** 等公平调度，见
    [长序列调度与抢占](1008_LM_Infer_Scheduling.md)；
  - **突发保护**：令牌桶容量限制突发；
  - **优先级层级**：付费等级决定队列优先级与配额；
  - **滥用检测**：异常高频、模式化提示、批量爬取、提示注入探测，见
    [提示注入与防护](1066_LM_Prompt_Injection.md)；
  - **成本上限**：单租户 / 单 Key 日预算硬上限，超限熔断；
  - **超限响应**：返回 `429 Too Many Requests` + `Retry-After` +
    响应头（`x-ratelimit-remaining-tokens`、`x-ratelimit-reset`），客户端指数退避，见
    [API 兼容 OpenAI 接口](1060_LM_Deploy_OpenAIAPI.md)。

## 配置示例（LiteLLM Proxy）

``` yaml
model_list:
  - model_name: qwen-72b
    litellm_params: { model: openai/qwen-72b, api_base: http://vllm:8000/v1 }
litellm_settings: { cache: true }
general_settings: { master_key: sk-admin, database_url: postgres://... }
# 创建带配额的 Key：
# POST /key/generate {"models":["qwen-72b"],"tpm_limit":100000,"rpm_limit":60,"max_parallel_requests":5,"max_budget":50,"budget_duration":"30d"}
```

## 常见陷阱

1.  只限 RPM，被长请求拖垮；
2.  预扣过高导致误拒，不结算差额；
3.  多网关实例各自计数造成超发（用集中存储）；
4.  流式请求被中途断开后计费不一致；
5.  缓存命中 / 思维 token 的计量规则不清；
6.  限流参数没有与**容量压测**结果挂钩，见 [SLA 与容量规划](1057_LM_Deploy_SLA.md)；
7.  内部服务不限流，被一个失控的 Agent 循环打爆，见 [Agent 安全](1095_LM_Agent_Security.md)。

## Reference

  - [OpenAI Rate
    limits](https://platform.openai.com/docs/guides/rate-limits)
  - [LiteLLM Proxy: Budgets & Rate
    Limits](https://docs.litellm.ai/docs/proxy/users)
  - [Fairness in Serving LLMs (VTC)](https://arxiv.org/abs/2401.00588)
  - [Envoy Rate
    Limiting](https://www.envoyproxy.io/docs/envoy/latest/intro/arch_overview/other_features/global_rate_limiting)
