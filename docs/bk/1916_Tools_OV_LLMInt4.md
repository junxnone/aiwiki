-----

| Title     | Tools OV LLMInt4                                       |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T10:49:23Z`                                 |
| Updated @ | `2026-12-09T10:49:23Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1916) |

-----

# LLM INT4 实战

把一个开源 LLM 压成 INT4，并用 GenAI 在 CPU 或 GPU 上运行，是最常见的大模型部署流程。

## 步骤

``` mermaid
flowchart LR
    A[HF 模型] -->|optimum-cli 导出并压缩| B[INT4 IR]
    B --> C[GenAI LLMPipeline]
    C --> D[生成文本]
```

图说明：导出与压缩一步完成，输出目录直接给 GenAI 使用。

## 导出

``` bash
optimum-cli export openvino --model Qwen/Qwen2.5-1.5B-Instruct \
  --weight-format int4 --group-size 128 --ratio 0.8 \
  --sym --trust-remote-code qwen_int4
```

其中：

  - `--weight-format int4`：4 比特权重压缩。
  - `--group-size 128`、`--ratio 0.8`：分组大小与 4 比特占比，见 [4
    比特权重压缩](1905_Tools_OV_Int4.md)。
  - `--sym`：对称量化。
  - 提高精度可用 `--awq`、`--scale-estimation`、`--dataset` 等选项，见 [缩放估计与
    AWQ](1908_Tools_OV_AWQ.md)。

## 运行

``` python
import openvino_genai as ov_genai
pipe = ov_genai.LLMPipeline("qwen_int4", "GPU")
print(pipe.generate("请介绍 OpenVINO。", max_new_tokens=200))
```

## 评估

  - 质量：在任务集或困惑度上与 FP16 对比。
  - 速度：记录首 token 时延与每秒生成 token 数。
  - 内存：INT4 模型体积约为 FP16 的四分之一；内存紧张时参考
    [大模型转换的内存问题](1855_Tools_OV_ConvertMemory.md)。
  - 导出工具说明见 [Optimum Intel 导出](1872_Tools_OV_OptimumExport.md)，运行说明见
    [GenAI](0946_Tools_OV_GenAI.md)。

## Reference

  - [Optimum Intel
    Export](https://huggingface.co/docs/optimum/intel/openvino/export)
