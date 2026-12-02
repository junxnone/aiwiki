-----

| Title     | MO Quantization LLM Benchmark                          |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-02T11:18:51Z`                                 |
| Updated @ | `2026-12-02T11:18:51Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1030) |

-----

# 量化与吞吐实测

量化的收益（速度、并发、成本）取决于**硬件、引擎、批大小、上下文长度**，纸面上的"4× 压缩"不等于 4×
加速。本文说明如何设计量化的**性能实测**并解读结果。属于 [LM
RoadMap](0858_LM_RoadMap.md)，精度评估见
[量化精度评估](1029_MO_Quantization_LLM_Evaluation.md)。

## 先验预期：看瓶颈

``` mermaid
flowchart TD
    A["场景"] --> B{"受什么限制？"}
    B -- "Decode，小批（带宽受限）" --> C["权重量化（W4A16）收益大：读取字节 ↓ 3–4×，TPOT ↓ 约 2–3×"]
    B -- "Prefill / 大批（算力受限）" --> D["需要激活也量化（W8A8 / FP8 / FP4）才能用上低精度算力；纯 W4A16 收益小甚至变慢（反量化开销）"]
    B -- "长上下文，KV 主导" --> E["KV 量化（FP8 / INT4）更关键：并发 ↑、带宽 ↓"]
```

图中：先判断主要瓶颈再选量化方案，见 [Roofline 与访存瓶颈](0996_LM_Infer_MemoryBound.md)。

| 方案                         | 主要受益       | 典型收益（H100 / A100，量级）        |
| -------------------------- | ---------- | --------------------------- |
| W4A16（AWQ / GPTQ + Marlin） | 低并发 Decode | TPOT 约 1.5–2.5× 更快；显存省约 70% |
| W8A8 INT8 / FP8            | Prefill、大批 | 吞吐约 1.3–2×                  |
| FP8 KV Cache               | 长上下文、高并发   | 并发约 2×                      |
| FP4（Blackwell）             | 大批吞吐       | 相对 FP8 再提升（视内核）             |

表中三列：方案、主要受益、典型收益。数值随模型与负载变化很大，**以实测为准**。

## 实测设计

**变量控制**：同硬件、同引擎版本、同模型、同输入输出长度分布、同采样参数；每次只改一个因素（精度）。

**测试矩阵**：

| 维度        | 取值                                                  |
| --------- | --------------------------------------------------- |
| 精度        | BF16（基线）、FP8、W8A8、W4A16（AWQ / GPTQ）、GGUF Q4\_K\_M 等 |
| 并发（或请求速率） | 1、4、16、64、256                                       |
| 输入 / 输出长度 | 短（128 / 128）、中（1K / 256）、长（8K / 256）、超长（32K+）       |
| 引擎        | vLLM / SGLang / TensorRT-LLM / llama.cpp            |

表中两列：维度、取值。

**指标**（见 [推理延迟与吞吐指标](0994_LM_Infer_LatencyThroughput.md)）：TTFT、TPOT /
ITL、E2E、请求吞吐、输出 token 吞吐、GPU 显存峰值、最大并发（不 OOM / 不频繁抢占）、功耗。

## 示例命令

``` bash
# 1 启动不同精度的服务（逐个测）
vllm serve Qwen/Qwen2.5-7B-Instruct --port 8000                                      # BF16
vllm serve Qwen/Qwen2.5-7B-Instruct --quantization fp8 --kv-cache-dtype fp8 --port 8000
vllm serve ./qwen7b-awq --quantization awq_marlin --port 8000

# 2 同一负载压测，扫并发
for c in 1 4 16 64; do
  vllm bench serve --model MODEL --dataset-name random --random-input-len 1024 --random-output-len 256 \
    --num-prompts $((c*20)) --max-concurrency $c --save-result --result-filename r_${c}.json
done

# 3 llama.cpp 基准
./llama-bench -m model-Q4_K_M.gguf -ngl 99 -p 512 -n 128
```

## 结果解读：画出这三张图

1.  **吞吐 vs 并发**：各精度曲线；量化把"饱和点"右移；
2.  **P99 TTFT / TPOT vs 并发**：在固定 SLO 下（如 P99 TPOT \< 50 ms）能撑的并发 →
    **goodput**；
3.  **单位成本**：$\\text{成本/百万 token}=\\dfrac{\\text{GPU
    价格/小时}}{3600\\cdot\\text{吞吐(tok/s)}}\\times10^6$，见
    [推理成本估算](1014_LM_Infer_CostEstimate.md)。

其中：吞吐取满足 SLO 的最大值（goodput），而非无限压测下的峰值。

## 常见发现与陷阱

1.  **W4A16 在大批下可能比 BF16 慢**：反量化开销使算力受限时无收益；Marlin 等 kernel
    对中等批友好，超大批仍不如 FP8；
2.  **未用优化 kernel**：朴素 AWQ / GPTQ 实现反而更慢，确认引擎使用 `awq_marlin` /
    `gptq_marlin`；
3.  **GPU 架构不匹配**：A100 无 FP8 Tensor Core，FP8 只能走反量化；Blackwell 才有 FP4；
4.  **显存省下来才是并发的真正来源**：权重 INT4 + KV FP8 → 更大 `max-num-seqs` →
    吞吐上升；要**重新调大并发上限**再测；
5.  **短 / 长上下文结论相反**：长上下文由 KV 主导，权重量化帮助有限；
6.  **冷启动与编译**：首轮包含 CUDA Graph 捕获 / torch.compile，需丢弃预热；
7.  **功耗与温度**：持续负载下降频影响稳定数据；
8.  **精度退化未同步评估**：速度好但质量掉了，需配合
    [量化精度评估](1029_MO_Quantization_LLM_Evaluation.md)；
9.  **端侧**：测首 token、TPS、**内存占用与发热 / 电量**，见
    [端侧与手机部署](1043_LM_Deploy_Mobile.md)。

## 报告模板

  - 硬件（GPU 型号 / 数量 / 互联）、驱动与 CUDA、引擎与版本、模型与 commit、精度 / 量化方法与参数；
  - 负载（长度分布、数据集、并发、请求速率）；
  - 指标表（含 P50 / P95 / P99）与曲线；
  - 精度对比（PPL / KL / 任务）；
  - 结论与建议：在何种场景使用哪种精度。

## 选择小结

| 场景                | 建议                                                                              |
| ----------------- | ------------------------------------------------------------------------------- |
| H100 在线服务，追求稳妥    | FP8 权重 + 激活 + FP8 KV                                                            |
| A100 / 低并发 / 交互   | AWQ W4A16 + Marlin                                                              |
| 消费级单卡 / 本地        | GGUF Q4\_K\_M / Q5\_K\_M，见 [GGUF 与 llama.cpp](1024_MO_Quantization_LLM_GGUF.md) |
| 极长上下文             | KV 量化 + GQA / MLA，见 [KV Cache 压缩](1028_MO_Quantization_LLM_KVCompression.md)    |
| 追求极限吞吐（Blackwell） | NVFP4，评估精度后启用                                                                   |

表中两列：场景、建议。

## Reference

  - [vLLM
    Benchmarks](https://docs.vllm.ai/en/latest/performance/benchmarks.html)
  - [llama-bench](https://github.com/ggerganov/llama.cpp/tree/master/tools/llama-bench)
  - ["Give Me BF16 or Give Me Death"?](https://arxiv.org/abs/2411.02355)
  - [Marlin: Mixed-precision Auto-Regressive Parallel
    Inference](https://arxiv.org/abs/2408.11743)
  - [LLM Inference Benchmarking
    (NVIDIA)](https://developer.nvidia.com/blog/llm-benchmarking-fundamental-concepts/)
