---
Title | LM Deploy SLA
-- | --
Created @ | `2026-12-02T11:36:19Z`
Updated @| `2026-12-02T11:36:19Z`
Labels | ``
Edit @| [here](https://github.com/junxnone/aiwiki/issues/1057)

---
# SLA 与容量规划

对外提供 LLM 服务需要明确承诺：**可用性、延迟、吞吐**（SLA / SLO），并据此估算需要多少 GPU（容量规划）。属于 [LM RoadMap](0858_LM_RoadMap.md)，指标定义见 [推理延迟与吞吐指标](0994_LM_Infer_LatencyThroughput.md)。

## SLI / SLO / SLA

概念 | 含义 | LLM 例子
-- | -- | --
**SLI**（指标） | 可测量的服务水平指标 | TTFT P95、TPOT P99、错误率、可用性
**SLO**（目标） | 内部要达到的目标 | "P95 TTFT < 1 s，P99 TPOT < 60 ms，月可用性 ≥ 99.9%"
**SLA**（协议） | 对客户的承诺 + 违约赔偿 | SLO 的子集，更宽松

表中三列：概念、含义、LLM 例子。**SLO 比 SLA 更严**，为违约留出缓冲（错误预算）。

### 典型 LLM SLO

维度 | 指标 | 示例
-- | -- | --
**可用性** | 成功请求占比 | 99.9%（月停机 ≤ 43 分钟）
**首 token 延迟** | TTFT P50 / P95 / P99 | 0.5 s / 1 s / 2 s（按输入长度分档）
**生成速度** | TPOT P95 | < 50 ms（≥ 20 tok/s）
**端到端延迟** | 非流式 E2E P95 | 按输出长度分档
**吞吐 / 配额** | 保证 TPM / 并发 | 企业专属吞吐
**质量** | 评测集得分 / 拒答 / 幻觉率下限 | 回归不低于基线
**错误率** | 5xx / 超时 | < 0.1%

表中三列：维度、指标、示例。LLM 的 SLO 要**按输入 / 输出长度分档**，否则长请求拖垮统计。

## 容量规划流程

```mermaid
flowchart LR
    A["1 流量画像：QPS、输入/输出长度分布、峰值系数"] --> B["2 单副本容量测试：SLO 内最大并发 / goodput"] --> C["3 计算副本数 + 冗余"] --> D["4 规划成本与扩缩策略"] --> E["5 持续监控与再校准"]
```

图中：流量画像 → 单副本压测 → 副本数计算 → 成本与扩缩 → 持续校准。

### 1. 流量画像

- 平均与**峰值** QPS（峰谷比常 3–10×）、日 / 周模式、活动尖峰；
- 输入、输出 token 分布（P50 / P90 / P99）；
- 上下文长度、并发会话数、前缀复用率；
- 请求类型占比（聊天、RAG、批量、推理模型）。

### 2. 单副本容量

在目标 GPU 与引擎上，用真实长度分布压测，**扫并发找拐点**：

$$
C_{\max}=\max\{C:\ P_{95}(\text{TTFT})\le S_{\text{TTFT}},\ P_{95}(\text{TPOT})\le S_{\text{TPOT}}\}
$$

其中：$C$ 是并发请求数；$S_{\text{TTFT}},S_{\text{TPOT}}$ 是 SLO 阈值。对应 **goodput** $\text{RPS}_{\max}=C_{\max}/\bar T_{\text{e2e}}$（由 Little 定律：$\text{并发}=\text{到达率}\times\text{平均时延}$）。

### 3. 副本数

$$
R=\Big\lceil\frac{\lambda_{\text{peak}}\cdot\bar T_{\text{e2e}}}{C_{\max}\cdot\rho}\Big\rceil+R_{\text{redundancy}}
$$

其中：$\lambda_{\text{peak}}$ 是峰值到达率（请求 / 秒）；$\bar T_{\text{e2e}}$ 是平均端到端时延；$C_{\max}$ 是单副本 SLO 内最大并发；$\rho$ 是目标利用率（0.6–0.8，留突发空间）；$R_{\text{redundancy}}$ 是冗余副本（N+1 / N+2，应对故障与滚动更新）。

**例**：峰值 20 请求/秒，平均时延 8 s → 需要并发 160；单副本 $C_{\max}=48$，$\rho=0.7$ → $\lceil160/(48\times0.7)\rceil=5$ 副本 + 1 冗余 = 6 副本。若每副本 8 张 H100 则需 48 张。成本估算见 [推理成本估算](1014_LM_Infer_CostEstimate.md)。

### 4. 容量冗余与可用性

- **N+1 / N+2**；跨可用区部署，防整区故障；
- **滚动更新预留**：更新时暂时少一个副本，见 [模型热更新](1048_LM_Deploy_HotReload.md)；
- **故障域**：机架、交换机、电源、GPU 故障率（大集群 GPU 故障不可忽略）；
- **降级方案**：容量不足时切换更小模型 / 限制长上下文 / 排队，见 [弹性伸缩与排队](1051_LM_Deploy_Autoscaling.md)；
- **多区域**：就近服务并互为备份。

可用性估算（并联冗余）：若单副本可用率为 $a$，$n$ 个独立副本至少一个可用：

$$
A=1-(1-a)^{n}
$$

其中：$a$ 是单副本可用率（如 0.99）；$n$ 是副本数。$n=3$ 时 $A=1-0.01^3=0.999999$（理想独立假设下）；实际受共同故障（网络、控制面、部署错误）限制，通常达不到。

## 错误预算与告警

- **错误预算** = $1-\text{SLO}$（如 99.9% → 每月 43 分钟）；
- **预算燃烧率告警**（burn rate）：短窗口快速消耗触发紧急告警，长窗口缓慢消耗触发工单；
- 预算耗尽 → 冻结变更，专注可靠性。

## 监控与再校准

- 持续比较**实际并发、队列、KV 使用率、P95 延迟**与容量模型；
- 季度复盘：流量增长、模型升级（更大 / 更慢）、引擎优化（吞吐提升）都会改变容量；
- 年度 / 季度做**压测与故障演练**（GPU 节点宕机、区域故障），见 [可观测 日志指标追踪](1058_LM_Deploy_Observability.md)；
- 容量预测：基于历史增长外推，提前采购 / 预留 GPU（GPU 交期长）。

## 常见陷阱

1. 用平均流量规划，被峰值击穿；
2. 只压测短请求，忽略长上下文请求占用；
3. 未按输入长度分档，SLO 无意义；
4. 目标利用率过高，无突发余量；
5. 忽略冷启动：扩容赶不上流量增长；
6. 忽略 GPU 故障与滚动更新占用的冗余；
7. 把"SLA 承诺"定得等于"系统能力极限"。

## Reference

- [Google SRE Book: Service Level Objectives](https://sre.google/sre-book/service-level-objectives/)
- [Little's Law](https://en.wikipedia.org/wiki/Little%27s_law)
- [DistServe（Goodput）](https://arxiv.org/abs/2401.09670)
- [SRE Workbook: Alerting on SLOs](https://sre.google/workbook/alerting-on-slos/)

