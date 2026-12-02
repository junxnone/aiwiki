-----

| Title     | LM Deploy HotReload                                    |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-02T11:30:36Z`                                 |
| Updated @ | `2026-12-02T11:30:36Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1048) |

-----

# 模型热更新

线上模型要换版本（新微调、新量化、新基座），但不能中断服务。**模型热更新（Hot Reload / Rolling
Update）**让新模型**平滑上线、可回滚**。LLM 因权重巨大（几十 GB），热更新比普通服务更难。属于 [LM
RoadMap](0858_LM_RoadMap.md)，灰度策略见 [灰度与回滚](1054_LM_Deploy_Canary.md)。

## 难点

| 难点              | 说明                           |
| --------------- | ---------------------------- |
| **加载慢**         | 70B 约 140 GB，从对象存储到 GPU 需数分钟 |
| **显存无法双份**      | 新旧模型同时驻留常装不下                 |
| **在途请求**        | 已开始生成的长请求不能被粗暴打断             |
| **KV / 前缀缓存失效** | 新权重使旧 KV 不可复用                |
| **冷启动延迟**       | CUDA Graph 捕获、编译、预热          |
| **一致性**         | 多副本版本不一致造成用户体验跳变             |

表中两列：难点、说明。

## 常见策略

``` mermaid
flowchart TD
    A["新模型就绪"] --> B{"部署方式"}
    B --> C["滚动更新（Rolling）：逐副本替换"]
    B --> D["蓝绿（Blue/Green）：整套新环境，流量一次切换"]
    B --> E["金丝雀（Canary）：先导少量流量，观察后放量"]
    B --> F["原地换权重（In-place）：不重启进程，运行时换权重"]
    B --> G["适配器热加载（LoRA）：基座不变，换适配器"]
```

图中：五种策略在资源占用、风险与速度上各有取舍。

| 策略              | 做法                                                                             | 优点          | 缺点              |
| --------------- | ------------------------------------------------------------------------------ | ----------- | --------------- |
| **滚动更新**        | K8s `RollingUpdate`，`maxUnavailable=0`，新副本就绪（readiness 探针通过）后再终止旧副本            | 无需额外整套资源    | 更新期间新旧版本并存；需多副本 |
| **蓝绿**          | 新旧两套环境，切换网关路由                                                                  | 回滚秒级、零混版本   | 需双倍 GPU         |
| **金丝雀**         | 按比例 / 用户群引流到新版本，监控指标，见 [灰度与回滚](1054_LM_Deploy_Canary.md)                       | 风险低         | 流程复杂            |
| **原地换权重**       | 引擎支持 `update_weights`（RL 训练常用：vLLM / SGLang 的权重热更新接口）；停止接新请求 → 排空 → 加载新权重 → 恢复 | 无需重启进程、无冷启动 | 需引擎支持；瞬时容量下降    |
| **LoRA 适配器热加载** | `load_lora_adapter` / `unload`，见 [LoRA 动态加载](1007_LM_Infer_DynamicLoRA.md)     | **秒级**，不动基座 | 仅适配器级更新         |

表中四列：策略、做法、优点、缺点。

## 平滑上线的关键环节

1.  **就绪探针（Readiness）**：`/health` 返回成功 **且已完成预热**（一次真实推理）才接流量；
2.  **启动探针与超长初始化窗口**：模型加载需要几分钟，避免被误杀（`startupProbe`）；
3.  **优雅排空（Graceful
    Drain）**：旧副本收到终止信号后**停止接新请求**，等待在途请求完成（`terminationGracePeriodSeconds`
    足够长，推理引擎支持 drain），超时再强制；
4.  **预拉取权重**：把模型预先下载到节点本地 NVMe / 共享缓存（`initContainer`、DaemonSet
    预热、镜像内置），避免上线时现拉；
5.  **加快加载**：safetensors + mmap、并行读取、`hf_transfer`、GPUDirect
    Storage、模型快照 / 内存快照（Serverless 冷启动优化），见 [模型文件格式
    safetensors GGUF](1047_LM_Deploy_FileFormats.md)；
6.  **预热**：CUDA Graph 捕获、典型长度请求触发编译、预填系统提示的 Prefix Cache，见 [Prefix
    Cache](1002_LM_Infer_PrefixCache.md)；
7.  **版本标识**：响应里带 `model_version`，日志、指标、追踪按版本打标签，见 [可观测
    日志指标追踪](1058_LM_Deploy_Observability.md)；
8.  **会话粘性**：多轮对话尽量固定版本，避免中途换模型造成风格 / 能力跳变；
9.  **自动回滚**：关键指标（错误率、P99 延迟、质量评分、拒答率）越界自动切回。

## 在 Kubernetes 上的示意

``` yaml
apiVersion: apps/v1
kind: Deployment
spec:
  strategy: { type: RollingUpdate, rollingUpdate: { maxSurge: 1, maxUnavailable: 0 } }
  template:
    spec:
      terminationGracePeriodSeconds: 600                 # 给在途长请求足够排空时间
      containers:
      - name: vllm
        image: registry/vllm:v0.x
        args: ["--model", "/models/qwen-v2", "--enable-prefix-caching"]
        startupProbe:   { httpGet: { path: /health, port: 8000 }, failureThreshold: 60, periodSeconds: 10 }   # 容忍 10 分钟加载
        readinessProbe: { httpGet: { path: /health, port: 8000 }, periodSeconds: 5 }
        lifecycle: { preStop: { exec: { command: ["/bin/sh","-c","sleep 30"] } } }                         # 等待网关摘流
        volumeMounts: [{ name: models, mountPath: /models }]                                              # 预热的共享模型卷
```

更多 Kubernetes 实践见 [LM Deploy Kubernetes](0850_LM_Deploy_Kubernetes.md)。

## 模型版本管理

  - **模型注册表**（MLflow / Hugging Face Hub 私有仓库 / OCI
    Artifacts）：版本号、权重哈希、训练数据与配置、评测报告；
  - **不可变**：版本一经发布不覆盖；
  - **配置与权重一并版本化**（chat template、生成参数、量化配置）；
  - **上线前评测门槛**：回归集、安全集、延迟基准，见 [测试与持续评估](1113_LM_App_ContinuousEval.md)；
  - **兼容检查**：Tokenizer、上下文长度、API 契约（工具调用格式）变化需提前通知客户端。

## 常见陷阱

1.  新旧副本版本不一致导致同一会话前后回答不一致；
2.  上线瞬间缓存全冷，TTFT 飙升（需预热）；
3.  探针过短导致 Pod 反复重启；
4.  显存不足以并存新旧模型却用了 `maxSurge`（需要额外 GPU 节点）；
5.  LoRA 适配器与基座版本不匹配；
6.  忘记同步更新量化后的 tokenizer / config。

## Reference

  - [Kubernetes
    滚动更新](https://kubernetes.io/docs/tutorials/kubernetes-basics/update/update-intro/)
  - [vLLM: Sleep mode /
    权重更新](https://docs.vllm.ai/en/latest/features/sleep_mode.html)
  - [Fast loading of models (Run:ai Model
    Streamer)](https://github.com/run-ai/runai-model-streamer)
  - [KServe 模型版本与灰度](https://kserve.github.io/website/)
