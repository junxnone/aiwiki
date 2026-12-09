-----

| Title     | Tools OV SupplyChain                                   |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T10:56:11Z`                                 |
| Updated @ | `2026-12-09T10:56:11Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1950) |

-----

# blob 校验与供应链

模型文件、编译后的 blob 以及依赖包都可能被篡改。校验来源与完整性，是供应链安全的基本做法。

## 要校验的对象

| 对象          | 风险           | 措施                                               |
| ----------- | ------------ | ------------------------------------------------ |
| 下载的模型       | 被替换、含恶意序列化内容 | 校验哈希与签名；优先 safetensors、IR 等不执行代码的格式              |
| 编译后的 blob   | 被篡改后加载       | 加签或校验和，见 [NPU 离线编译](1942_Tools_OV_NPUOffline.md) |
| Python 依赖   | 投毒包          | 固定版本，使用哈希锁定                                      |
| OpenVINO 自身 | 假冒安装包        | 只用官方渠道                                           |

表说明：校验必须在加载之前完成。

## 哈希校验

``` python
import hashlib

def sha256(path):
    h = hashlib.sha256()
    with open(path, "rb") as f:
        for chunk in iter(lambda: f.read(1 << 20), b""):
            h.update(chunk)
    return h.hexdigest()

assert sha256("model.bin") == EXPECTED, "模型文件被改动"
```

其中：`EXPECTED` 来自可信渠道（发布页、签名清单），不要和模型放在同一个位置。

## 其他建议

  - 不加载来源不明的 pickle、`.pt` 文件，转换前先确认来源，见 [Hugging Face
    模型获取](1871_Tools_OV_HFDownload.md)。
  - 用 `pip install --require-hashes` 锁定依赖。
  - 容器镜像用摘要（digest）而不是可变 tag，见 [Docker 镜像](1843_Tools_OV_Docker.md)。
  - 总体安全建议见 [Security](0176_Tools_OV_Security.md)。

## Reference

  - [OpenVINO
    Security](https://docs.openvino.ai/2025/openvino-workflow/running-inference/integrate-openvino-with-your-application/model-representation.html)
