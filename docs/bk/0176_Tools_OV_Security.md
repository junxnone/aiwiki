-----

| Title     | Tools OV Security                                     |
| --------- | ----------------------------------------------------- |
| Created @ | `2021-08-10T15:08:09Z`                                |
| Updated @ | `2026-12-02T10:47:24Z`                                |
| Labels    | \`\`                                                  |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/176) |

-----

# Security

训练好的模型往往是有价值的知识产权，部署到边缘设备上时可能被拷贝；推理服务对外开放时又会引入访问控制问题。本文整理 OpenVINO
目前的安全相关做法：**保护模型文件**（加密、运行时解密、缓存和 blob 的加密）、**保护推理服务**（Model
Server 的访问控制）、**注意来源不明的二进制**。需要强调：OpenVINO 本身**不提供**模型加密、解密和认证，要用
OpenSSL 之类的第三方工具实现，并遵循密码学的最佳实践。

> 状态说明：曾经被官方文档称为主要安全措施的 **OpenVINO Security Add-on（OVSA）**
> 已停止维护，项目不再接受补丁，GitHub 仓库在 2024-10-28
> 归档为只读；官方的安全指南页面里仍保留着对它的引用，但新项目不应再依赖它，附录里保留它的历史介绍。早期的 DL
> Workbench（带 `authentication tokens` 访问控制）也已停止维护，见
> [Workbench](0178_Tools_OV_Workbench.md)。

## 保护模型文件

``` mermaid
flowchart LR
    A[IR 或框架模型] -->|开发机上加密| B[密文模型文件]
    B -->|部署到设备 磁盘上一直是密文| C[设备]
    C -->|运行时 解密到临时内存| D[明文缓冲区]
    D -->|read_model 从内存读取| E[ov.Model]
    E -->|compile_model| F[CompiledModel]
```

图中：

  - 模型在开发机上优化、转换之后加密，部署到设备上；**磁盘上始终是密文**。
  - 运行时才解密，而且只解密到一块临时内存里，再用 `read_model` 从内存缓冲区读入，不落盘。
  - 关键结论：明文模型只在进程内存里短暂存在；解密密钥怎么保管是整个方案的关键。

### 从内存读入解密后的模型

``` python
import numpy as np
import openvino as ov

def decrypt(data: bytes) -> bytes:
    ...      # 用你自己的加密库解密，例如 AES-GCM，并校验完整性

xml_text = decrypt(open("model.xml.enc", "rb").read()).decode("utf-8")
bin_bytes = decrypt(open("model.bin.enc", "rb").read())

core = ov.Core()
model = core.read_model(model=xml_text, weights=ov.Tensor(np.frombuffer(bin_bytes, dtype=np.uint8)))
compiled = core.compile_model(model, "CPU")
```

其中：

  - `read_model(model, weights)` 第一个参数是 IR 的 XML
    文本，第二个参数是权重（`.bin`）数据，都可以来自内存。
  - C++ 里对应 `ov::Core::read_model(const std::string& model, const
    ov::Tensor& weights)`。ONNX 等单文件格式目前没有从内存读外部权重的方法，调用时 `weights` 传一个空的
    `ov::Tensor`。
  - 已经编译好的模型（blob）要加密时：把 blob 加密保存，运行时解密后用 `core.import_model(stream,
    "CPU")` 导入；blob 的来龙去脉见 [Blob](0183_Tools_OV_CompileTool.md)。
  - 解密用的密钥建议用硬件保护，比如 Intel SGX（Software Guard
    Extensions）可以保护解密操作的秘密并把它绑定到设备上。

### 缓存和 blob 的加密

  - **模型缓存**：`compile_model` 的配置里传
    `CACHE_ENCRYPTION_CALLBACKS`（一对加密、解密回调），写缓存时加密，读缓存时解密，目前
    CPU 和 GPU 插件支持，其他插件上设置不会生效，见 [模型缓存](0943_Tools_OV_ModelCache.md)。
  - **GenAI 的加密 blob**：OpenVINO 2025.4 起，GenAI 支持加密的 blob
    格式，模型权重和相关文件以密文存储和传输，应用只需很少的代码改动，见
    [OpenVINO GenAI](0946_Tools_OV_GenAI.md)。

## 保护推理服务：Model Server

| 风险            | 措施                                                                                  |
| ------------- | ----------------------------------------------------------------------------------- |
| 未授权调用生成式接口    | 给生成式端点设置 API key（`--api_key_file` 或环境变量 `API_KEY`），不设置则不要求授权                        |
| 服务暴露面过大       | 用 `--rest_bind_address`、`--grpc_bind_address` 限定监听的网卡，默认是所有网卡                       |
| 跨域访问          | CORS 选项（`--allowed_origins`、`--allowed_methods`、`--allowed_headers`）默认是 `*`，生产环境要收紧 |
| 请求里带本地文件或远程媒体 | 默认不支持；需要时用 `--allowed_local_media_path`、`--allowed_media_domains` 白名单放行             |
| 畸形或恶意 JSON 请求 | `--json_max_complexity` 限制请求体的复杂度，超出直接拒绝                                            |

表中：这些参数都在 [OpenVINO Model Server](0945_Tools_OV_OVMS.md)
里；生产环境还应该放在受信任的网络里，或者前面加反向代理做 TLS 和认证。

## 来源不明的二进制

blob（编译后的模型）是和设备相关的二进制产物，**不是只有原始模型和权重才有供应链风险**：

  - OpenVINO 2026.4.1 修复了 blob
    导入时元数据解析的整数溢出漏洞，并给兼容性字符串解析加了递归深度限制，拒绝加载被篡改或伪造的
    blob。
  - 所以不要加载从不可信渠道下载的 blob；官方也说明 blob 导入导出主要用于开发，不建议把预编译 blob 直接用于生产。
  - 及时升级 OpenVINO 版本，并对模型文件、blob 做哈希或签名校验。

## 附录：Security Add-on（历史）

OVSA 曾经的思路是用「加密模型 + 许可证」控制模型的使用权，配合 Model Server：

  - 角色：**Model Developer** 加密模型并生成 License；**Independent Software
    Vendor（ISV）** 提供 License 验证服务；**User** 拿到加密模型和 License，在 OpenVINO
    Model Server 中部署，运行时向 License 服务验证。
  - 隔离：用 KVM 虚拟机做隔离环境，并结合 TPM（dTPM 或 fTPM）保存密钥；组件包括导入模型和生成 License
    的工具、License Service、Runtime（客户端）。
  - 安装流程很长：验证 TPM、开启硬件虚拟化（`kvm-on`）、安装 KVM 与 QEMU（2.12.0 以上）、安装 libtpm /
    swtpm 和 tpm2 系列工具、配置网络、创建 `ovsa_isv` 和 `ovsa_runtime` 两个虚拟机、配置
    OVSA、启动 License Server。

<!-- end list -->

``` mermaid
flowchart LR
    MD[Model Developer] -- 加密的模型 + License --> U[User]
    ISV[Independent Software Vendor] -- License 验证服务 --> U
    U --> MS[OpenVINO Model Server 部署模型]
```

图中：

  - **Model Developer** 把模型加密并生成许可后分发；**ISV** 提供 License 验证服务；**User**
    拿到密文模型和 License，在 Model Server 里部署，运行时向 License 服务验证。
  - 关键结论：模型以密文形式分发，只有持有有效 License
    的运行环境才能使用；这个项目已停止维护，上面的「保护模型文件」一节才是现在可行的做法。

## Reference

  - [OpenVINO
    Security（官方文档）](https://docs.openvino.ai/2026/documentation/openvino-security.html)
  - [OpenVINO Security
    Add-on（仓库，已归档）](https://github.com/openvinotoolkit/security_addon)
  - [Model Caching
    Overview（含缓存加密）](https://docs.openvino.ai/2026/openvino-workflow/running-inference/optimize-inference/optimizing-latency/model-caching-overview.html)
  - [OpenVINO 2025.4 Release Notes（加密
    blob）](https://github.com/openvinotoolkit/openvino/releases/tag/2025.4.0)
  - [OpenVINO 2026.4.1 Release Notes（blob
    导入加固）](https://github.com/openvinotoolkit/openvino/releases/tag/2026.4.1)
  - [Intel Software Guard
    Extensions](https://software.intel.com/en-us/sgx)
