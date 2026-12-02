-----

| Title     | LM Deploy CloudGPU                                     |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-02T11:30:22Z`                                 |
| Updated @ | `2026-12-02T11:30:22Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1044) |

-----

# GPU 云服务选择

自建机房前期投入大、交付慢，多数团队从**云 GPU** 开始。云厂商、GPU 专业云、Serverless、模型 API
的计费方式与适用场景差别很大。属于 [LM
RoadMap](0858_LM_RoadMap.md)，硬件选择见 [GPU
选型与成本](1042_LM_Deploy_GPUSelection.md)。

## 服务形态

| 形态                      | 说明                   | 计费             | 典型                                                                          |
| ----------------------- | -------------------- | -------------- | --------------------------------------------------------------------------- |
| **公有云 GPU 实例（IaaS）**    | 虚拟机 / 裸金属，自己装环境      | 按需 / 预留 / Spot | AWS（p5/p4d/g6）、Azure（ND）、GCP（A3/A2）、阿里云、腾讯云、华为云、火山引擎                        |
| **GPU 专业云 / 算力租赁**      | 面向 AI，价格更低、配置灵活      | 按小时 / 月        | CoreWeave、Lambda、RunPod、Vast.ai、Together、Crusoe；国内 AutoDL、恒源云、潞晨云           |
| **托管 Kubernetes + GPU** | 容器化，自动伸缩             | 同 IaaS         | EKS / GKE / AKS，见 [弹性伸缩与排队](1051_LM_Deploy_Autoscaling.md)                  |
| **Serverless GPU**      | 按请求 / 秒计费，冷启动，自动缩到 0 | 按用量            | Modal、RunPod Serverless、Replicate、Baseten、阿里函数计算 GPU                        |
| **托管推理平台（部署自己的模型）**     | 选模型与硬件，平台管运维         | 按实例 / 用量       | SageMaker、Vertex AI、Azure ML、Hugging Face Inference Endpoints、Together 专用端点 |
| **模型 API（MaaS）**        | 直接调用现成模型             | 按 token        | OpenAI、Anthropic、Google、DeepSeek、通义、火山方舟、Together / Fireworks / Groq 等      |

表中四列：形态、说明、计费、典型。

## 计费模式

| 模式                                    | 价格（相对按需）       | 适合                   | 风险                    |
| ------------------------------------- | -------------- | -------------------- | --------------------- |
| **按需（On-Demand）**                     | 100%           | 短期、不确定负载、试验          | 贵                     |
| **预留 / 承诺折扣（RI / Savings Plan / 包月）** | 约 40%–70%      | 稳定基线负载               | 需预测、锁定                |
| **Spot / 抢占实例**                       | 约 20%–40%，可被回收 | **离线批处理、可断点任务、容错训练** | 随时中断，需 checkpoint 与重试 |
| **Serverless（按秒 / 请求）**               | 按用量，低利用率时最划算   | 突发、低频、长尾模型           | 冷启动延迟（数秒到数十秒）、单价高     |
| **API（按 token）**                      | 固定单价           | 起步、流量低、需最强闭源模型       | 规模大时贵、数据外送            |

表中四列：模式、价格、适合、风险。

## 选择框架

``` mermaid
flowchart TD
    A["流量与形态"] --> B{"日均 token 量 / 稳定性？"}
    B -- "很低或高度波动" --> C["模型 API 或 Serverless"]
    B -- "中等且稳定" --> D["专用端点 / 预留实例 + 自建推理引擎"]
    B -- "很高且稳定" --> E["预留 / 自建集群，核算 TCO"]
    A --> F{"数据合规要求？"}
    F -- "高（不出域）" --> G["私有云 / 本地，见 私有化部署方案"]
```

图中：按流量规模与稳定性决定 API、Serverless、专用实例还是自建；合规要求高时优先私有化。

## 成本对比的方法

$$ \\text{月成本}\_{\\text{云}}=\\text{实例数}\\times\\text{小时价}\\times730\\
/\\ \\text{利用率调整}+\\text{存储}+\\text{出网流量}+\\text{运维人力} $$

其中：730 是每月小时数；**利用率**是关键——低利用率下"按需实例"的有效单价远高于 API；出网流量与存储常被忽略。与 API
比较时，按 [推理成本估算](1014_LM_Infer_CostEstimate.md) 算出自托管的每百万 token
成本，**盈亏平衡点**通常出现在持续较高的稳定负载。

## 需要核对的清单

1.  **GPU 型号与库存**：热门卡（H100 / H200 / B200）需预约，区域差异大；
2.  **互联**：多卡张量并行需 NVLink / SXM；多机需要 InfiniBand / EFA / RoCE；
3.  **网络与出口**：模型下载（HF 在国内需镜像）、出网计费、专线；
4.  **存储**：高速本地 NVMe（加载 100GB+ 权重）、共享文件系统 / 对象存储；
5.  **镜像与驱动**：CUDA 版本与驱动匹配，见 [容器镜像与依赖](1049_LM_Deploy_Container.md)；
6.  **冷启动**：Serverless 与自动伸缩需预置镜像与权重缓存（模型缓存 / 快照）；
7.  **SLA 与支持**：可用性承诺、故障换机；
8.  **合规**：数据驻留、等保 / SOC2 / GDPR；
9.  **多云与可迁移性**：使用 OpenAI 兼容接口 + 容器 + Kubernetes 减少锁定，见
    [多模型路由](1055_LM_Deploy_ModelRouting.md)；
10. **监控与成本管理**：标签、预算告警、自动关机，见
    [成本优化与削峰](1059_LM_Deploy_CostOptimization.md)。

## 常见策略

  - **起步**：先用模型 API 验证产品；稳定后把高频、可替代的请求迁到开源模型；
  - **混合**：基线负载用预留实例，峰值用按需 / Serverless，批处理用 Spot；
  - **按需微调训练**：训练用 Spot + 频繁检查点，推理用稳定实例，见
    [断点续训与容错](0951_LM_Train_Checkpoint.md)；
  - **就近部署**：用户地域近，降低 TTFT；
  - **多供应商**：避免单点缺货，保持镜像与部署脚本可迁移。

## 常见陷阱

1.  只比小时价，不比**每 token 成本**；
2.  Spot 被回收导致服务中断（在线服务不宜用）；
3.  忽略**模型加载时间**（70B 约数分钟）对扩缩容与冷启动的影响；
4.  忘记关机产生的闲置费用；
5.  共享 GPU（vGPU / MIG）性能与隔离问题；
6.  出网流量与跨区流量计费。

## Reference

  - [AWS EC2 P5 实例](https://aws.amazon.com/ec2/instance-types/p5/)
  - [CoreWeave](https://www.coreweave.com/) /
    [Lambda](https://lambda.ai/) / [RunPod](https://www.runpod.io/)
  - [Modal Serverless GPU](https://modal.com/)
  - [GPU Cloud Price
    Comparison](https://getdeploying.com/reference/cloud-gpu)
