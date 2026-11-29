-----

| Title     | Hot AIGC Tools                                        |
| --------- | ----------------------------------------------------- |
| Created @ | `2023-11-08T15:13:08Z`                                |
| Updated @ | `2026-11-29T12:29:50Z`                                |
| Labels    | \`\`                                                  |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/456) |

-----

# AIGC Tools

AIGC（AI Generated Content，人工智能生成内容）工具：用生成模型自动生成图像、动画等内容。

## 图像生成

  - Stable Diffusion
  - Midjourney
  - DALL-E
  - ImageGen
  - 豆包
  - 其他国产大模型...

## 动画生成

  - AnimateDiff

## 对比

| 工具               | 类型          | 特点                                                                                                               |
| ---------------- | ----------- | ---------------------------------------------------------------------------------------------------------------- |
| Stable Diffusion | 开源模型        | 可本地部署、可微调（见 [Stable Diffusion](0402_LM_VLM_StableDiffusion.md)、[SD webui](0440_LM_VLM_StableDiffusion_WebUI.md)） |
| Midjourney       | 闭源在线服务      | 画面风格强，通过 Discord 等使用                                                                                             |
| DALL-E           | 闭源 API / 产品 | 与 ChatGPT 等产品结合，文字理解较好                                                                                           |
| ImageGen         | 闭源（Google）  | 文生图模型                                                                                                            |
| 豆包等国产大模型         | 在线服务        | 中文提示词友好                                                                                                          |
| AnimateDiff      | 开源          | 在 Stable Diffusion 之上加入运动模块，生成短动画                                                                                |

表中：

  - **类型**：开源可本地运行，还是闭源通过服务使用；**特点**：该工具的主要优势
  - 对比结论：需要可控和可微调选 Stable Diffusion 系；追求开箱即用的效果选在线服务

## 相关技术

  - 个性化微调：[DreamBooth](0405_LM_FT_DreamBooth.md)、[LoRA](0406_LM_FT_LoRA.md)
  - 图像编辑：[DragGAN](0429_LM_VLM_DragGAN.md)、[LaMa](0404_LM_VLM_LaMa.md)
