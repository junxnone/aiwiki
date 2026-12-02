-----

| Title     | LM Intro ModelDownload                                |
| --------- | ----------------------------------------------------- |
| Created @ | `2026-12-02T10:12:22Z`                                |
| Updated @ | `2026-12-02T10:12:22Z`                                |
| Labels    | \`\`                                                  |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/882) |

-----

# 模型下载与缓存管理

大模型权重动辄几 GB 到几百 GB，下载和存储管理是第一道门槛：**断点续传、镜像加速、缓存共享、磁盘清理、完整性校验**。属于 [LM
RoadMap](0858_LM_RoadMap.md)，生态入口见 [Hugging Face
生态入门](0881_LM_Intro_HuggingFace.md)。

## 下载来源

| 来源                    | 说明                                                                     |
| --------------------- | ---------------------------------------------------------------------- |
| Hugging Face Hub      | 最全，国内访问不稳定                                                             |
| ModelScope（魔搭）        | 国内镜像与社区，下载快                                                            |
| HF 镜像站（hf-mirror.com） | 通过 `HF_ENDPOINT` 切换                                                    |
| Ollama Library        | `ollama pull` 拉取 GGUF 量化模型，见 [本地运行大模型 Ollama](0883_LM_Intro_Ollama.md) |
| 厂商官网 / 对象存储           | 某些模型（如部分 LLaMA 版本）需申请链接                                                |
| Git LFS / `git clone` | 仓库镜像，大文件需 LFS                                                          |

表中两列：来源、说明。

## 常用下载方式

``` bash
# huggingface-cli（推荐，支持断点续传、并发）
pip install -U "huggingface_hub[cli]"
export HF_ENDPOINT=https://hf-mirror.com            # 国内镜像
export HF_HUB_ENABLE_HF_TRANSFER=1                  # 启用 Rust 加速传输（需 pip install hf_transfer）
huggingface-cli download Qwen/Qwen2.5-7B-Instruct --local-dir /data/models/qwen2.5-7b --local-dir-use-symlinks False
huggingface-cli download Qwen/Qwen2.5-7B-Instruct --include "*.safetensors" "*.json"   # 只下需要的文件
huggingface-cli download TheBloke/Llama-2-7B-GGUF llama-2-7b.Q4_K_M.gguf            # 只下某一个量化文件

# ModelScope
pip install modelscope
modelscope download --model Qwen/Qwen2.5-7B-Instruct --local_dir /data/models/qwen2.5-7b

# Gated 模型：先在网页同意条款，再用 token
huggingface-cli login            # 或 export HF_TOKEN=hf_xxx
# 命令行无法下载时的备用：aria2c 多线程 / wget -c 断点续传（先获取直链）
aria2c -x 16 -s 16 -c "https://huggingface.co/<repo>/resolve/main/<file>"
```

Python 方式：`snapshot_download(repo_id, local_dir=...,
allow_patterns=[...])`、`hf_hub_download(repo_id, filename)`。

## 缓存机制

HF 默认缓存在 `~/.cache/huggingface/hub`，目录结构：

``` text
models--Qwen--Qwen2.5-7B-Instruct/
├── blobs/        # 真实文件内容（按哈希命名，去重）
├── refs/         # 分支 / 标签 → commit
└── snapshots/<commit>/   # 指向 blobs 的符号链接，对应某个版本
```

  - 通过 `HF_HOME`、`HF_HUB_CACHE`、`TRANSFORMERS_CACHE`（旧）改变位置：`export
    HF_HOME=/data/hf`；
  - **同一模型多个版本共享相同 blob**，节省空间；
  - 多用户 / 多机器：把缓存目录放到共享存储（NFS）或使用只读预热的缓存；
  - 离线运行：`export HF_HUB_OFFLINE=1`，`from_pretrained(...,
    local_files_only=True)`；
  - Docker 镜像：把模型挂载为卷，**不要打进镜像**（镜像过大），见
    [容器镜像与依赖](1038_LM_Deploy_Container.md)。

<!-- end list -->

``` bash
huggingface-cli scan-cache                          # 列出缓存占用
huggingface-cli delete-cache                        # 交互式删除旧版本
du -sh ~/.cache/huggingface/hub/* | sort -h
```

## 磁盘规划与完整性

| 模型规模 | FP16 大小  | 建议预留           |
| ---- | -------- | -------------- |
| 7B   | 约 15 GB  | 30 GB（含不同量化版本） |
| 13B  | 约 26 GB  | 50 GB          |
| 70B  | 约 140 GB | 300 GB         |
| 405B | 约 810 GB | 2 TB           |

表中三列：模型规模、FP16 大小、建议预留。权重公式见 [模型与硬件匹配](0866_LM_Intro_HardwareMatch.md)。

  - **校验**：`sha256sum`，或 HF 的文件元数据 SHA；下载中断可能产生损坏文件，用 `huggingface-cli
    download` 会自动校验分片；
  - **加载速度**：safetensors 支持 `mmap`，把模型放在 NVMe SSD；
  - **大模型加载到显存**：`device_map="auto"`、`low_cpu_mem_usage=True` 避免 CPU
    内存翻倍；
  - **管理版本**：记录模型的 `repo_id + revision(commit) + 量化方式`，保证可复现。

## 常见问题

1.  **下载很慢 / 超时**：用镜像、`hf_transfer`、换网络或代理；
2.  **401 / 403**：gated 模型未申请；token 权限不足；
3.  **磁盘写满**：默认缓存在家目录，提前指定 `HF_HOME`；
4.  **加载时报文件损坏 / 缺失分片**：重新 `download` 校验；
5.  **LFS 指针文件**：`git clone` 后文件只有几百字节，需要 `git lfs pull`；
6.  **安全**：不要加载来源不明的 `.bin` / `.pt`（pickle 可执行代码），优先
    safetensors；`trust_remote_code` 谨慎，见
    [模型卡与许可证](0880_LM_Intro_ModelCardLicense.md)。

## Reference

  - [huggingface\_hub - Download
    files](https://huggingface.co/docs/huggingface_hub/guides/download)
  - [Understand
    caching](https://huggingface.co/docs/huggingface_hub/guides/manage-cache)
  - [ModelScope 文档](https://modelscope.cn/docs)
