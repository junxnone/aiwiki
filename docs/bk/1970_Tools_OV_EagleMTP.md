-----

| Title     | Tools OV EagleMTP                                      |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T10:59:33Z`                                 |
| Updated @ | `2026-12-09T10:59:33Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1970) |

-----

# EAGLE 与 MTP

EAGLE 与 MTP（Multi-Token Prediction）是两类让模型自己提供草稿的投机解码方法，不依赖独立的小模型。

## EAGLE

EAGLE
在目标模型最后一层特征上训练一个轻量的草稿头：用目标模型已有的隐层特征预测下一步，比独立小模型更准，接受率更高。草稿头结构小，额外开销少。

## MTP

MTP 在训练时就让模型同时预测未来多个 token，因此多出几个预测头。推理时直接用这些头给出候选，再由主头验证。部分较新的开源大模型原生带有
MTP 头。

``` mermaid
flowchart LR
    A[隐层特征] --> B[主头 预测 t+1]
    A --> C[MTP 头 预测 t+2 ...]
    C --> D[候选 token]
    D --> E[主模型验证]
```

图说明：额外的预测头一次给出多个候选，之后由主头验证，保证输出不变。

## 对比

| 方法    | 草稿来源   | 需要额外训练    | 说明                                         |
| ----- | ------ | --------- | ------------------------------------------ |
| 草稿模型  | 独立小模型  | 否（用现成小模型） | 见 [投机解码](1968_Tools_OV_SpecDecoding.md)    |
| 提示词查找 | 提示中的片段 | 否         | 见 [提示词查找解码](1969_Tools_OV_PromptLookup.md) |
| EAGLE | 特征级草稿头 | 是         | 接受率高                                       |
| MTP   | 模型自带多头 | 训练期已包含    | 需模型原生支持                                    |

表说明：越依赖模型本身，接受率越高，但也越依赖模型是否提供对应结构。

## 在 OpenVINO 中

这类方法的支持随 OpenVINO 与 GenAI 版本逐步加入，涉及的模型与配置请查阅发布说明和 GenAI
文档。使用前先确认所用版本是否已支持，并用
[基准与对比方法](0938_Tools_OV_Benchmark.md) 评估实际收益。

## Reference

  - [Li et al., EAGLE: Speculative Sampling Requires Rethinking Feature
    Uncertainty](https://arxiv.org/abs/2401.15077)
