-----

| Title     | Tools OV Text2Video                                    |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T10:57:54Z`                                 |
| Updated @ | `2026-12-09T10:57:54Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1964) |

-----

# 文生视频

文生视频模型在图像扩散的基础上增加时间维度，生成连贯的多帧画面。它们通常体积大、显存消耗高。

## 结构

``` mermaid
flowchart LR
    A[文本] --> B[文本编码器]
    B --> C[时空 DiT 去噪]
    N[噪声视频潜变量] --> C
    C --> D[3D VAE 解码]
    D --> E[视频帧序列]
```

图说明：潜变量多了时间维，去噪网络同时建模空间与时间；解码器输出一串帧。

## 在 OpenVINO 中

  - 这类模型体量大（数十亿参数），部署的关键是权重压缩与内存管理，见 [权重压缩](0560_Tools_OV_NNCF_WC.md) 与
    [内存占用优化](1921_Tools_OV_MemoryOpt.md)。
  - OpenVINO Notebooks 中有文生视频的示例，随模型更新，具体支持的模型与步骤以其为准，见 [OpenVINO
    Notebooks](0936_Tools_OV_Notebooks.md)。
  - 流程一般是分别转换文本编码器、去噪网络、解码器三个子模型，再用 Python 串联。

## 资源估计

视频潜变量大小为：

$$N\_{\\mathrm{latent}} = T\_{\\mathrm{lat}} \\times H\_{\\mathrm{lat}}
\\times W\_{\\mathrm{lat}} \\times C$$

其中 $T\_{\\mathrm{lat}}$
是时间维压缩后的帧数，$H\_{\\mathrm{lat}}$、$W\_{\\mathrm{lat}}$
是空间压缩后的高宽，$C$ 是通道数。分辨率和帧数增加会使注意力计算成倍增长。

## 建议

  - 先用低分辨率、短时长验证流程。
  - 子模型可分设备放置，如文本编码器放 CPU、去噪网络放 GPU，见 [AUTO / HETERO /
    MULTI](0578_Tools_OV_OPs_PluginScheduling.md)。
  - 图像版本见 [文生图](1962_Tools_OV_Text2Image.md)。

## Reference

  - [OpenVINO
    Notebooks](https://github.com/openvinotoolkit/openvino_notebooks)
