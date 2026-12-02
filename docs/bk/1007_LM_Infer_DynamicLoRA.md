-----

| Title     | LM Infer DynamicLoRA                                   |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-02T11:09:07Z`                                 |
| Updated @ | `2026-12-02T11:09:07Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1007) |

-----

# LoRA 动态加载

一个基座模型配多个 LoRA 适配器（每个租户 / 任务一个）时，为每个适配器单独部署一份模型太浪费。**LoRA 动态加载 / 多 LoRA
服务**让一个基座实例**同时服务成百上千个适配器**，按请求选择。属于 [LM
RoadMap](0858_LM_RoadMap.md)，微调侧见 [多 LoRA
服务](0572_LM_FT_MultiLoRAServing.md)。

## 动机

| 维度      | 每适配器一个实例         | 共享基座 + 多 LoRA                   |
| ------- | ---------------- | ------------------------------- |
| 显存      | $K\\times$ 基座    | $1\\times$ 基座 + $K\\times$ 小适配器 |
| 适配器大小   | —                | 每个几十 MB（$r=16$ 的 7B 约 40 MB）    |
| GPU 利用率 | 每个适配器流量稀疏 → 利用率低 | 汇聚流量，批更大                        |
| 上新 / 回滚 | 重启实例             | 热加载 / 卸载                        |
| 成本      | 高                | 低（数量级差距）                        |

表中三列：维度、每适配器一个实例、共享基座 + 多 LoRA。

## 原理

输出 = 基座输出 + 各自适配器的低秩增量。批内不同请求使用不同适配器时：

$$ y\_i=xW\_0+\\frac{\\alpha}{r},(x,A\_{a(i)}),B\_{a(i)} $$

其中：$a(i)$ 是请求 $i$ 选择的适配器编号；$W\_0$ 是共享基座权重；$A\_{a},B\_{a}$ 是适配器 $a$
的低秩矩阵。**基座的大矩阵乘对整个批共享**（一次 GEMM），只有小得多的 LoRA 部分按适配器分组计算——这就是
**批内异构适配器（multi-LoRA batching）**。

``` mermaid
flowchart LR
    X["批内请求 x₁..x_B"] --> W["共享基座 GEMM：x·W₀"]
    X --> L["分组 LoRA 计算：按适配器路由<br/>（SGMV / BGMV kernel）"]
    W --> S["相加"]
    L --> S --> Y["输出"]
```

图中：基座计算整批共享；LoRA 增量用专门的分段 kernel 对不同适配器分别计算后相加。

专用 kernel：**Punica（BGMV / SGMV）**、**S-LoRA（Unified Paging + 自定义
kernel）**、**dLoRA** 等，使多适配器批处理的开销接近于单适配器。

## 适配器的存储与调度

  - **多级存储**：磁盘 / 远程 → CPU 内存 → GPU；**按需加载**，GPU 里只放活跃的适配器（LRU 淘汰）；
  - **S-LoRA 统一分页**：适配器权重与 KV Cache 共用分页显存池，避免碎片；
  - **适配器预取与预热**：根据请求预测提前加载；
  - **并发上限**：同批可含的适配器数、最大秩受限（如 vLLM `--max-loras`、`--max-lora-rank`）。

## vLLM 示例

``` bash
vllm serve meta-llama/Llama-3.1-8B-Instruct --enable-lora \
     --lora-modules sql_lora=/adapters/sql legal_lora=/adapters/legal \
     --max-loras 4 --max-lora-rank 64 --max-cpu-loras 32
```

``` bash
# 请求中通过 model 字段选择适配器
curl http://localhost:8000/v1/chat/completions -H 'Content-Type: application/json' \
  -d '{"model":"sql_lora","messages":[{"role":"user","content":"写一个查询..."}]}'
# 运行时动态注册（需开启 VLLM_ALLOW_RUNTIME_LORA_UPDATING=True）
curl -X POST localhost:8000/v1/load_lora_adapter -d '{"lora_name":"new","lora_path":"/adapters/new"}'
```

其他引擎：**SGLang**（`--lora-paths`）、**TensorRT-LLM**（LoRA
插件）、**LoRAX（Predibase）**（专为多 LoRA 设计，按需从 HF / S3 加载）、**Hugging
Face TGI**（`LORA_ADAPTERS`）。

## 注意与限制

1.  **目标模块与秩**：同批适配器需相容（引擎对最大秩 / 目标模块有预设）；
2.  **Prefix Cache**：不同适配器的 KV 不同，缓存键必须带适配器标识，见 [Prefix
    Cache](1002_LM_Infer_PrefixCache.md)；
3.  **量化基座**：QLoRA 适配器配合 AWQ / GPTQ 基座需引擎支持，见 [GPTQ 与
    AWQ](1022_MO_Quantization_LLM_GPTQAWQ.md)；
4.  **性能**：适配器多时 LoRA 部分占比上升，TPOT 略增；秩越大越明显；
5.  **冷加载延迟**：首次请求新适配器有加载延迟，需预热或异步加载；
6.  **隔离与安全**：多租户适配器路径校验、权限控制；
7.  **与合并的取舍**：流量集中的单一适配器合并后更快，见 [微调后的合并与导出](0992_LM_FT_ExportMerge.md)。

## 路由与运营

  - 网关根据租户 / 任务把 `model` 映射到适配器，见
    [多模型路由](1055_LM_Deploy_ModelRouting.md)；
  - 适配器版本化与灰度，见 [灰度与回滚](1054_LM_Deploy_Canary.md)；
  - 监控每个适配器的请求量、延迟、加载次数，见 [可观测 日志指标追踪](1058_LM_Deploy_Observability.md)。

## Reference

  - [S-LoRA: Serving Thousands of Concurrent LoRA
    Adapters](https://arxiv.org/abs/2311.03285)
  - [Punica: Multi-Tenant LoRA
    Serving](https://arxiv.org/abs/2310.18547)
  - [vLLM LoRA](https://docs.vllm.ai/en/latest/features/lora.html)
  - [LoRAX](https://github.com/predibase/lorax)
