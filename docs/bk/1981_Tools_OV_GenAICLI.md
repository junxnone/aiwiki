-----

| Title     | Tools OV GenAICLI                                      |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T11:00:04Z`                                 |
| Updated @ | `2026-12-09T11:00:04Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1981) |

-----

# genai-cli 导出

除 `optimum-cli` 外，OpenVINO 生态里还有面向 GenAI
的命令行工具，用于导出、压缩与快速试跑。本文说明典型工作流与选择。

## 工具对比

| 工具                            | 主要用途                                                                           |
| ----------------------------- | ------------------------------------------------------------------------------ |
| `optimum-cli export openvino` | 导出 Hugging Face 模型并压缩，最通用，见 [Optimum Intel 导出](1872_Tools_OV_OptimumExport.md) |
| `convert_tokenizer`           | 只转换分词器，见 [分词器 tokenizers](1959_Tools_OV_Tokenizers.md)                         |
| GenAI 的示例与基准脚本                | 试跑生成、测速度                                                                       |
| `benchmark_app`               | 通用模型基准，见 [benchmark\_app](0937_Tools_OV_BenchmarkApp.md)                       |

表说明：导出用 `optimum-cli`；不同命令行工具的名称与选项随版本更新，以 `--help` 输出为准。

## 典型流程

``` bash
# 1. 导出并压缩
optimum-cli export openvino --model Qwen/Qwen2.5-1.5B-Instruct \
  --weight-format int4 --group-size 128 qwen_int4

# 2. 快速试跑
python -c "import openvino_genai as g; print(g.LLMPipeline('qwen_int4','CPU').generate('hi', max_new_tokens=30))"

# 3. 打包分发整个目录
tar czf qwen_int4.tgz qwen_int4
```

其中：第一步导出压缩；第二步用一行 Python 验证；第三步把整个目录打包，因为分词器与配置也需要。

## 常用选项

| 选项                                       | 作用                                       |
| ---------------------------------------- | ---------------------------------------- |
| `--weight-format`                        | `fp16`、`int8`、`int4`                     |
| `--group-size`、`--ratio`、`--sym`         | 压缩参数，见 [4 比特权重压缩](1905_Tools_OV_Int4.md) |
| `--awq`、`--scale-estimation`、`--dataset` | 提升精度，见 [缩放估计与 AWQ](1908_Tools_OV_AWQ.md) |
| `--trust-remote-code`                    | 允许加载模型仓库中的自定义代码，注意安全                     |

## 提示

`--trust-remote-code` 会执行仓库里的代码，只对可信来源使用，见 [blob
校验与供应链](1950_Tools_OV_SupplyChain.md)。

## Reference

  - [Optimum Intel
    CLI](https://huggingface.co/docs/optimum/intel/openvino/export)
