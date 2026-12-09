-----

| Title     | Tools OV CacheEncrypt                                  |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T10:56:07Z`                                 |
| Updated @ | `2026-12-09T10:56:07Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1948) |

-----

# 缓存加密

启用 `CACHE_DIR` 后，编译后的模型 blob 会写入磁盘。其中包含模型结构与权重，若模型需要保密，缓存也要保护。

## 回调式加解密

OpenVINO 的缓存支持加密回调：写入前加密，读取后解密。

``` python
import openvino as ov
import openvino.properties as props

def encrypt(data: bytes) -> bytes: ...
def decrypt(data: bytes) -> bytes: ...

core = ov.Core()
core.set_property({props.cache_dir: "./cache",
                   props.cache_encryption_callbacks: (encrypt, decrypt)})
compiled = core.compile_model("model.xml", "CPU")
```

其中：

  - `cache_encryption_callbacks` 接收一对函数，分别在写缓存前与读缓存后调用。
  - 属性名与可用性以所用版本为准，使用前核对文档。
  - 回调里的算法由应用选择，如 AES-GCM，密钥通过系统密钥库管理。

## 其他办法

| 办法      | 说明             |
| ------- | -------------- |
| 缓存放加密卷  | 用文件系统级加密，最简单   |
| 不启用缓存   | 每次重新编译，牺牲启动速度  |
| 运行时目录权限 | 限制缓存目录只有应用账户可读 |

表说明：回调方式最灵活，文件系统加密最省事。

## 相关

  - 模型文件本身的保护见 [模型加密实战](1947_Tools_OV_ModelEncrypt.md)。
  - 缓存基础见 [模型缓存](0943_Tools_OV_ModelCache.md)。

## Reference

  - [Model Caching
    Overview](https://docs.openvino.ai/2025/openvino-workflow/running-inference/optimize-inference/optimizing-latency/model-caching-overview.html)
