-----

| Title     | LM Deploy ModelRouting                                 |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-02T11:36:11Z`                                 |
| Updated @ | `2026-12-02T11:36:11Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1055) |

-----

# 多模型路由

不同请求的**难度、成本、延迟、领域**差异很大，把所有请求都发给最强模型既贵又慢。**多模型路由（Model Routing /
Cascade）**根据请求特征选择合适的模型，在**质量、成本、延迟**之间取得最优。属于 [LM
RoadMap](0858_LM_RoadMap.md)，网关见 [LM Deploy
Gateway](0851_LM_Deploy_Gateway.md)。

## 动机

现实流量中，相当比例的请求（分类、抽取、改写、简单问答）用小模型就能做好。路由可以在**质量几乎不变**时显著降低成本：

$$ C\_{\\text{avg}}=\\sum\_{m}p\_m,c\_m\\quad\\text{其中 }p\_m\\text{
是路由到模型 }m\\text{ 的比例} $$

其中：$c\_m$ 是模型 $m$ 的单次调用成本；若 70% 请求走成本为 1/20 的小模型，平均成本约降为
$0.7/20+0.3=0.335$，即节省约 66%。

## 路由方式

``` mermaid
flowchart TD
    A["请求"] --> B{"路由策略"}
    B --> C["规则：按任务类型 / 租户 / 语言 / 长度 / 是否需工具"]
    B --> D["分类器：小模型或 LLM 判断难度 / 领域"]
    B --> E["学习式路由器：基于偏好数据预测哪个模型更好（RouteLLM）"]
    B --> F["级联（Cascade）：先小模型，置信度低再升级"]
    B --> G["语义路由：嵌入相似度匹配预设意图"]
    B --> H["负载 / 成本 / 可用性：按配额、延迟、故障切换"]
```

图中：从静态规则到学习式路由，再到级联与运行时负载均衡，可组合使用。

### 1\. 规则路由

最简单可靠：

  - 按**任务类型**（分类 → 小模型；代码 → 代码模型；长文档 → 长上下文模型）；
  - 按**输入特征**（长度、语言、含图片 → 多模态模型）；
  - 按**租户 / 套餐**（免费用户用小模型）；
  - 按**功能**（需工具调用 → 支持 function calling 的模型）。

### 2\. 分类器路由 / 语义路由

  - 用嵌入 + 近邻（**Semantic Router**）把请求映射到预设"路由"（意图）；
  - 用轻量模型判断难度 / 是否需要推理（"是否需要深度思考"）；
  - 实现简单、延迟低（几十毫秒）。

### 3\. 学习式路由（RouteLLM 等）

用**人类偏好数据**（如 Chatbot Arena）训练路由器，预测"强模型比弱模型显著更好"的概率，设阈值 $\\theta$：

$$ \\text{route}(x)=\\begin{cases}\\text{强模型}\&P(\\text{强胜}\\mid
x)\\ge\\theta\\\\text{弱模型}&\\text{否则}\\end{cases} $$

其中：$P(\\text{强胜}\\mid x)$ 是路由器对该请求的预测；$\\theta$
越大越多请求走弱模型（更省钱、质量风险更高）。RouteLLM
报告在保持 GPT-4 约 95% 质量下，把大量请求路由到弱模型，**成本降低超过 2×**；还有 Martian、Not
Diamond、OpenRouter Auto、FrugalGPT 等。

### 4\. 级联（Cascade）与升级

先用小模型回答，再判断可信度，**不达标才升级**到大模型：

  - 置信度来源：自评、logprobs、一致性（多次采样一致）、验证器（代码测试 / 格式校验 / 规则）、奖励模型；
  - 优点：简单请求只花小模型成本；缺点：难请求要付"两次"成本与更高延迟；
  - 对**可验证**任务（JSON 合法、SQL 可执行、代码通过测试）特别有效，见 [Logprobs
    与采样实现](1011_LM_Infer_Logprobs.md)、[自我一致性与反思](1069_LM_Prompt_SelfConsistency.md)。

### 5\. 运行时路由

  - **负载均衡**：按各后端当前队列 / KV 使用率选择实例，**缓存感知**（同前缀路由到同一实例，见 [Prefix
    Cache](1002_LM_Infer_PrefixCache.md)）；
  - **故障转移（Fallback）**：主模型超时 / 报错 / 限流时切换到备用模型或供应商；
  - **成本 / 额度**：额度用尽降级；
  - **延迟优先**：延迟 SLO 严格的请求选择更快的模型 / 区域；
  - **LoRA 适配器路由**：按租户映射到适配器，见 [LoRA
    动态加载](1007_LM_Infer_DynamicLoRA.md)。

## 实现方式

| 组件   | 选项                                                                                                             |
| ---- | -------------------------------------------------------------------------------------------------------------- |
| 统一接口 | **OpenAI 兼容**，见 [API 兼容 OpenAI 接口](1060_LM_Deploy_OpenAIAPI.md)                                                |
| 网关   | LiteLLM、Portkey、OpenRouter、Higress、Kong AI Gateway、Cloudflare AI Gateway、vLLM Semantic Router、Envoy AI Gateway |
| 路由器  | RouteLLM、Semantic Router、自建分类器、规则引擎                                                                            |
| 编排   | LangChain `RouterChain`、LlamaIndex Router、LangGraph 条件边，见 [LangChain 与 LlamaIndex](1099_LM_App_LangChain.md)   |

表中两列：组件、选项。

``` python
# 规则 + 级联的极简示意
def route(req):
    if req.has_image: return "vlm-72b"
    if req.task in {"classify", "extract"} or len(req.prompt) < 300: m = "qwen-7b"
    elif req.needs_reasoning: m = "r1-70b"
    else: m = "qwen-72b"
    resp = call(m, req)
    if m == "qwen-7b" and not validate(resp):         # 小模型输出不合格 → 升级
        resp = call("qwen-72b", req)
    return resp
```

## 评估与运营

  - **目标**：在**质量下降 ≤ X%** 的约束下最小化成本，或在预算内最大化质量；
  - 画**成本—质量曲线**：扫路由阈值，得到 Pareto 前沿；
  - 在线监控各模型的流量占比、质量代理指标、升级率、成本、延迟；
  - 路由器本身需要**回归评测**（误路由的代价：难题被弱模型答错）；
  - 用 [A/B 测试](1056_LM_Deploy_ABTest.md) 验证；
  - 路由决策与模型版本都要**可追溯**（日志记录用了哪个模型、为何），见 [可观测
    日志指标追踪](1058_LM_Deploy_Observability.md)。

## 注意事项

1.  路由器的**延迟与成本**要远小于节省的部分；
2.  不同模型的**提示格式 / 工具调用格式**差异，需统一适配层；
3.  多轮会话中途切换模型导致风格 / 一致性问题 → 会话粘性；
4.  **数据合规**：不同供应商的数据政策，敏感请求只能走私有模型，见
    [私有化部署方案](1050_LM_Deploy_OnPremise.md)；
5.  级联的延迟：慢速失败 + 升级会让尾延迟变长；
6.  路由器会漂移：流量分布变化需重训 / 重校准阈值。

## Reference

  - [RouteLLM](https://arxiv.org/abs/2406.18665)
  - [FrugalGPT](https://arxiv.org/abs/2305.05176)
  - [Semantic Router](https://github.com/aurelio-labs/semantic-router)
  - [LiteLLM Routing](https://docs.litellm.ai/docs/routing)
  - [vLLM Semantic
    Router](https://github.com/vllm-project/semantic-router)
