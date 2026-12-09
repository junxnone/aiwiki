-----

| Title     | Tools OV ModelEncrypt                                  |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T10:56:05Z`                                 |
| Updated @ | `2026-12-09T10:56:05Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1947) |

-----

# 模型加密实战

模型是有价值的资产，随应用分发时可能被拷贝。OpenVINO 支持读取内存中的模型，因此可以把 IR
加密保存，运行时解密后直接从内存加载，不在磁盘上留明文。

## 流程

``` mermaid
flowchart LR
    A[IR xml + bin] -->|开发侧加密| B[加密文件]
    B -->|分发| C[应用]
    C -->|运行时解密到内存| D[core.read_model 内存读取]
```

图说明：磁盘上始终是密文，明文只存在于进程内存。

## 示例

``` python
import openvino as ov
from cryptography.fernet import Fernet   # 仅作示例，实际按自己的密钥管理方案

key = load_key()                        # 从安全来源获取，不要写死在代码里
xml = Fernet(key).decrypt(open("model.xml.enc", "rb").read())
bin_ = Fernet(key).decrypt(open("model.bin.enc", "rb").read())

core = ov.Core()
model = core.read_model(model=xml.decode(), weights=ov.Tensor(np.frombuffer(bin_, dtype=np.uint8)))
compiled = core.compile_model(model, "CPU")
```

其中：

  - `read_model(model=字符串, weights=张量)` 支持从内存读取 IR，不需要落盘。
  - 加密算法与密钥管理由应用负责，OpenVINO 本身不提供加密。

## 注意

  - 解密后的内存仍可被有权限的进程读取，加密只提高门槛，不能防住有调试权限的攻击者。
  - 编译缓存不能留明文，见 [缓存加密](1948_Tools_OV_CacheEncrypt.md)。
  - 威胁模型与更多建议见 [Security](0176_Tools_OV_Security.md)。

## Reference

  - [Model
    Encryption](https://docs.openvino.ai/2025/openvino-workflow/running-inference/integrate-openvino-with-your-application/model-representation.html)
