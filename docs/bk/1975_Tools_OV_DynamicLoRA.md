-----

| Title     | Tools OV DynamicLoRA                                   |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T10:59:43Z`                                 |
| Updated @ | `2026-12-09T10:59:43Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1975) |

-----

# 动态 LoRA

LoRA 用低秩矩阵对大模型做轻量微调：

$$W' = W + \\frac{\\alpha}{r},B A$$

其中 $W$ 是原权重，$A \\in \\mathbb{R}^{r \\times n}$、$B \\in \\mathbb{R}^{m
\\times r}$ 是低秩矩阵，$r$ 是秩，$\\alpha$ 是缩放系数。同一个基座模型可以挂载不同的 LoRA
适配器，得到不同风格或能力。

## 动态加载

“动态”指不重新导出模型，在运行时加载、切换适配器及其权重，而不必为每个适配器生成一份完整模型。

``` python
import openvino_genai as ov_genai

adapter = ov_genai.Adapter("my_lora.safetensors")
config = ov_genai.AdapterConfig(adapter, alpha=0.8)
pipe = ov_genai.LLMPipeline("base_model_dir", "CPU", adapters=config)

print(pipe.generate("你好", max_new_tokens=50))                          # 使用适配器
print(pipe.generate("你好", max_new_tokens=50, adapters=ov_genai.AdapterConfig()))  # 不用适配器
```

其中：

  - `Adapter` 读取 safetensors 格式的 LoRA 权重。
  - `alpha` 控制适配器强度，也可挂载多个适配器并分别设置强度。
  - 每次 `generate` 可以指定不同的适配器配置。

## 适用

| 场景      | 说明             |
| ------- | -------------- |
| 多风格文生图  | 同一基座，切换风格 LoRA |
| 多租户 LLM | 每个客户一个适配器      |
| 快速试验    | 无需反复导出         |

表说明：适配器小（通常几十 MB），切换成本低。

## 注意

  - 适配器必须与基座模型结构匹配。
  - 与权重压缩一起使用时，适配器通常保持较高精度，细节见 [LoRA
    修正](1909_Tools_OV_LoraCorrection.md)（那是另一种用途：补偿量化误差）。

## Reference

  - [Hu et al., LoRA: Low-Rank Adaptation of Large Language
    Models](https://arxiv.org/abs/2106.09685)
