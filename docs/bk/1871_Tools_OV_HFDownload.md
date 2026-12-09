-----

| Title     | Tools OV HFDownload                                    |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T10:43:54Z`                                 |
| Updated @ | `2026-12-09T10:43:54Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1871) |

-----

# HuggingFace 模型获取

Hugging Face Hub 是获取预训练模型的主要来源。拿到模型后可以转换成 OpenVINO 格式，或直接下载已转换的版本。

## 三种路径

| 路径               | 说明                                                                     |
| ---------------- | ---------------------------------------------------------------------- |
| 下载已转换模型          | 见 [HuggingFace 上的 OpenVINO 模型库](1852_Tools_OV_HFModels.md)             |
| Optimum Intel 导出 | 一条命令导出，见 [Optimum Intel 导出](1872_Tools_OV_OptimumExport.md)            |
| 下载原模型自行转换        | 用 `ov.convert_model`，见 [PyTorch 转换详解](1856_Tools_OV_ConvertPyTorch.md) |

## 下载

``` python
from huggingface_hub import snapshot_download
path = snapshot_download("bert-base-uncased", local_dir="./bert")
```

其中：

  - `snapshot_download` 下载整个仓库，包含权重、配置、分词器。
  - 需要登录的模型先 `huggingface-cli login`。
  - 国内网络可设置镜像端点环境变量 `HF_ENDPOINT`。

## 注意

  - 看清许可证与使用限制。
  - 优先下载 `safetensors` 权重，更安全、加载更快。
  - 大模型下载前确认磁盘空间，转换还需要额外内存，见
    [大模型转换的内存问题](1855_Tools_OV_ConvertMemory.md)。

## Reference

  - [huggingface\_hub 文档](https://huggingface.co/docs/huggingface_hub)
