-----

| Title     | Tools OV SGXTEE                                        |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T10:56:09Z`                                 |
| Updated @ | `2026-12-09T10:56:09Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1949) |

-----

# SGX 与可信执行

可信执行环境（TEE）在硬件上隔离出一个加密的内存区域，即使操作系统或云管理员也无法读取。Intel SGX 与 TDX 是代表。把推理放进
TEE，可以保护模型与输入数据。

## 方案

``` mermaid
flowchart TD
    A[云主机 不可信] --> B[TEE 隔离区]
    B --> C[OpenVINO 推理]
    D[用户 远程证明] --> B
```

图说明：用户先通过远程证明确认隔离区运行的是预期代码，再把密钥与数据送进去。

## 常见实现

| 方案              | 说明                          |
| --------------- | --------------------------- |
| Gramine / SGX   | 用 LibOS 让未改动的应用运行在 SGX 中    |
| Intel TDX 机密虚拟机 | 整台虚拟机在加密内存里，使用更简单           |
| 机密容器            | 在 Kubernetes 中以 TEE 隔离的容器运行 |

表说明：TDX 的迁移成本通常比 SGX 低，SGX 的可信计算基更小。

## 与 OpenVINO 的配合

  - 模型以加密形式存放，通过远程证明获取密钥后在隔离区内解密，见
    [模型加密实战](1947_Tools_OV_ModelEncrypt.md)。
  - 官方安全文档给出 OpenVINO 与 Gramine 结合的思路，参见
    [Security](0176_Tools_OV_Security.md)。
  - 隔离区内性能有一定开销，内存换页尤其明显，需实测。

## 注意

  - 这是进阶主题，需要硬件、固件、证明服务多方支持。
  - 侧信道攻击仍需关注，TEE 不是万能。

## Reference

  - [Gramine](https://gramine.readthedocs.io/)
  - [Intel Trust Domain
    Extensions](https://www.intel.com/content/www/us/en/developer/tools/trust-domain-extensions/overview.html)
