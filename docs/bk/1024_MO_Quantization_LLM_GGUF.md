-----

| Title     | MO Quantization LLM GGUF                               |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-02T11:18:32Z`                                 |
| Updated @ | `2026-12-02T11:18:32Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1024) |

-----

# GGUF 与 llama.cpp

**GGUF**（GPT-Generated Unified Format）是 llama.cpp
使用的**单文件模型格式**，内含量化权重、tokenizer、超参与元数据。它的
**K-quants / I-quants** 系列量化是本地推理最常用的低比特方案。属于 [LM
RoadMap](0858_LM_RoadMap.md)，引擎见
[llama.cpp](1018_LM_Infer_LlamaCpp.md)，文件格式比较见 [模型文件格式 safetensors
GGUF](1047_LM_Deploy_FileFormats.md)。

## GGUF 文件结构

``` mermaid
flowchart LR
    H["头：魔数、版本、张量数、KV 数"] --> M["元数据 KV：架构、层数、头数、上下文、RoPE、tokenizer 词表与合并规则、chat template"] --> T["张量信息：名称、形状、量化类型、偏移"] --> D["张量数据（按对齐存放，可 mmap）"]
```

图中：单文件自描述——元数据里有运行所需的全部信息，张量数据按对齐排布以支持内存映射。

优势：

1.  **自包含**：不需要额外的 `config.json` / tokenizer 文件；
2.  **mmap 友好**：加载快，多进程共享页缓存；
3.  **可扩展**：以键值对形式扩展元数据，向后兼容；
4.  **量化类型多样**：同一文件中各张量可使用不同量化（混合精度）。

## 量化类型

### 基础类型

  - **F16 / BF16 / F32**：未量化；
  - **Q8\_0**：块大小 32，每块一个 FP16 scale，8 bit，近无损；
  - **Q4\_0 / Q4\_1 / Q5\_0 / Q5\_1**：旧式块量化。

### K-quants（`_K` 系列）

使用\*\*超级块（256 权重）+ 子块（16 或 32）\*\*两级缩放，更精细：

| 量化                      | 每权重 bit   | 说明        |
| ----------------------- | --------- | --------- |
| Q2\_K                   | \~2.6     | 极限压缩      |
| Q3\_K\_S / M / L        | \~3.4–4.0 |           |
| **Q4\_K\_S / Q4\_K\_M** | 4.4 / 4.8 | **最常用折中** |
| Q5\_K\_S / Q5\_K\_M     | 5.5 / 5.7 | 高质量       |
| Q6\_K                   | 6.6       | 接近无损      |

表中三列：量化、每权重 bit、说明。`_S / _M / _L` 表示 Small / Medium / Large：**M / L
对敏感张量（如 attention 的 `v`、FFN 的 `down`）用更高比特**，其余用较低比特，提升精度。

块内一般形式：$w\\approx d\\cdot q+m$，其中 $d$ 是块缩放，$m$ 是块最小值（偏移），$q$
是整数；K-quants 的子块缩放 / 最小值本身再用 6 bit 量化，由超级块的 FP16 参数缩放。

### I-quants（`IQ` 系列）与 imatrix

  - **IQ1\_S、IQ2\_XXS / XS / S / M、IQ3\_XXS / XS / S / M、IQ4\_XS /
    NL**：用\*\*码本（lattice / 向量量化）\*\*表示一组权重，在 1.5–4.5 bit 下精度优于同比特的
    K-quants，但解码稍慢；
  - **imatrix（重要性矩阵）**：在校准文本上统计各权重对输出的影响（激活平方的加权），量化时**误差加权最小化**，对低比特（≤
    3 bit）提升显著，建议低比特一律使用：

<!-- end list -->

``` bash
./llama-imatrix -m model-f16.gguf -f calib.txt -o imatrix.dat -ngl 99
./llama-quantize --imatrix imatrix.dat model-f16.gguf model-IQ3_M.gguf IQ3_M
```

## 转换与量化流程

``` bash
python convert_hf_to_gguf.py /models/Qwen2.5-7B-Instruct --outfile qwen7b-bf16.gguf --outtype bf16
./llama-quantize qwen7b-bf16.gguf qwen7b-Q4_K_M.gguf Q4_K_M          # 或 Q5_K_M / Q6_K / Q8_0 / IQ3_M
./llama-gguf-split --split --split-max-size 5G big.gguf big-split       # 大模型分片
python gguf-py/scripts/gguf_dump.py qwen7b-Q4_K_M.gguf                   # 查看元数据
```

流程中常见错误：

  - **转换架构不支持** → 升级 llama.cpp；
  - **chat template** 丢失 → 转换时已写入 tokenizer 配置；使用 `llama-server
    --jinja`；
  - 在**已量化**的 GGUF 上再量化会累积误差（用 `--allow-requantize` 才允许，不推荐）；总是**从
    BF16/F16 起量化**。

## 选择建议

| 场景           | 建议                                     |
| ------------ | -------------------------------------- |
| 追求质量，显存充足    | Q8\_0 / Q6\_K                          |
| **通用推荐**     | **Q5\_K\_M 或 Q4\_K\_M**                |
| 显存紧张         | Q4\_K\_S / IQ4\_XS / IQ3\_M（配 imatrix） |
| 极限（\< 3 bit） | IQ2\_M / IQ2\_S（质量下降明显，大模型更能承受）        |
| 小模型（≤ 3B）    | 不要过低量化（小模型对量化更敏感），建议 ≥ Q5              |

表中两列：场景、建议。**大模型比小模型更耐量化**；MoE 模型的专家权重可使用较低比特。

## 精度评估

  - 用 `llama-perplexity -m model.gguf -f wikitext-2-raw/wiki.test.raw`
    比较 PPL 与 KL 散度（`--kl-divergence` 对比 F16 的 logits 更敏感）；
  - 业务任务抽样评测；
  - 参考 [量化精度评估](1029_MO_Quantization_LLM_Evaluation.md)。

## 与其他量化格式比较

| 格式                     | 载体                    | 主要引擎              | 特点                                                                      |
| ---------------------- | --------------------- | ----------------- | ----------------------------------------------------------------------- |
| **GGUF（K / I-quants）** | 单文件                   | llama.cpp、Ollama  | CPU / 混合推理友好，灵活                                                         |
| GPTQ / AWQ             | safetensors 分片 + 量化参数 | vLLM、TGI、SGLang   | GPU 服务，见 [GPTQ 与 AWQ](1022_MO_Quantization_LLM_GPTQAWQ.md)              |
| FP8 / NVFP4            | safetensors           | vLLM、TensorRT-LLM | Hopper / Blackwell，见 [FP8 与 FP4 推理](1025_MO_Quantization_LLM_FP8FP4.md) |
| bitsandbytes NF4       | 运行时量化                 | Transformers      | 微调友好，见 [LLM.int8 与 NF4](1026_MO_Quantization_LLM_Int8NF4.md)            |
| OpenVINO IR INT4       | `.xml + .bin`         | OpenVINO          | Intel 平台，见 [OpenVINO GenAI](1019_LM_Infer_OpenVINOGenAI.md)             |

表中四列：格式、载体、主要引擎、特点。

## Reference

  - [GGUF
    规范](https://github.com/ggerganov/ggml/blob/master/docs/gguf.md)
  - [llama.cpp quantize
    README](https://github.com/ggerganov/llama.cpp/blob/master/tools/quantize/README.md)
  - [K-quants 讨论 PR
    \#1684](https://github.com/ggerganov/llama.cpp/pull/1684)
  - [imatrix 讨论 PR
    \#4861](https://github.com/ggerganov/llama.cpp/pull/4861)
