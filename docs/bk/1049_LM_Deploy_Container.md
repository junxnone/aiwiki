-----

| Title     | LM Deploy Container                                    |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-02T11:30:39Z`                                 |
| Updated @ | `2026-12-02T11:30:39Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1049) |

-----

# 容器镜像与依赖

LLM 推理依赖复杂：\*\*CUDA 驱动、CUDA
Toolkit、PyTorch、推理引擎、FlashAttention、NCCL……\*\*版本稍有不匹配就崩溃。**容器化**把环境固化成镜像，是部署一致性与可复现的基础。属于
[LM RoadMap](0858_LM_RoadMap.md)，上层编排见 [LM Deploy
Kubernetes](0850_LM_Deploy_Kubernetes.md)。

## 兼容性层次

``` mermaid
flowchart TD
    A["宿主机：NVIDIA 驱动（向后兼容 CUDA 运行时）"] --> B["NVIDIA Container Toolkit：把 GPU 设备与驱动库挂载进容器"]
    B --> C["容器：CUDA runtime / cuDNN / NCCL"]
    C --> D["Python 环境：PyTorch + 推理引擎 + 依赖"]
    D --> E["模型权重（镜像内置 或 卷挂载）"]
```

图中：驱动装在宿主机，容器内只含 CUDA 用户态库；通过 NVIDIA Container Toolkit 接入 GPU。

**要点**：

1.  **驱动版本 ≥ 容器 CUDA 版本要求**（NVIDIA 驱动对 CUDA 运行时向后兼容，如驱动 550 支持 CUDA ≤
    12.4；使用 *forward compatibility package* 可在老驱动上跑新 CUDA，限数据中心卡）；
2.  **容器里不要装驱动**，只装 CUDA 运行时 / 工具链；
3.  **PyTorch 的 CUDA 版本**（如 `cu121`、`cu124`）、**推理引擎 wheel** 与 CUDA 要匹配；
4.  **GPU 架构（SM 版本）**：H100 = 9.0，A100 = 8.0，4090 = 8.9，B200 = 10.0；自编译
    kernel（FlashAttention、vLLM）需包含目标架构（`TORCH_CUDA_ARCH_LIST`）。

## 基础镜像选择

| 来源             | 示例                                                                                                                             | 特点                    |
| -------------- | ------------------------------------------------------------------------------------------------------------------------------ | --------------------- |
| **NVIDIA NGC** | `nvcr.io/nvidia/pytorch:24.xx-py3`、`nvcr.io/nvidia/tritonserver`、`nvcr.io/nvidia/tensorrt-llm/release`                         | 优化、测试充分，体积大（10–20 GB） |
| **官方引擎镜像**     | `vllm/vllm-openai`、`lmsysorg/sglang`、`ghcr.io/huggingface/text-generation-inference`、`ghcr.io/ggerganov/llama.cpp:server-cuda` | 开箱即用，版本固定             |
| **CUDA 基础镜像**  | `nvidia/cuda:12.4.1-cudnn-runtime-ubuntu22.04`                                                                                 | 精简，自己装 Python 与依赖     |
| **自建多阶段镜像**    | builder 编译、runtime 精简                                                                                                          | 体积小、可控                |

表中三列：来源、示例、特点。**推荐直接用官方引擎镜像并固定 tag / digest**。

## Dockerfile 示例（基于 vLLM 官方镜像定制）

``` dockerfile
FROM vllm/vllm-openai:v0.9.0
# 1 固定额外依赖版本（使用 lock / constraints）
COPY requirements.lock /tmp/
RUN pip install --no-cache-dir -r /tmp/requirements.lock
# 2 不把大权重打进镜像：使用卷挂载 / 启动时预拉取（见下）
ENV HF_HOME=/models/hf HF_HUB_ENABLE_HF_TRANSFER=1 VLLM_WORKER_MULTIPROC_METHOD=spawn
EXPOSE 8000
HEALTHCHECK --interval=30s --timeout=5s --start-period=600s CMD curl -f http://localhost:8000/health || exit 1
ENTRYPOINT ["vllm", "serve"]
CMD ["/models/qwen2.5-7b-instruct", "--max-model-len", "16384", "--gpu-memory-utilization", "0.9"]
```

``` bash
docker run --gpus all --ipc=host --shm-size=16g -p 8000:8000 -v /data/models:/models \
    myrepo/llm-serving:2025.06 /models/qwen2.5-7b-instruct
```

关键参数：`--gpus`（NVIDIA Container Toolkit）、`--ipc=host` 或足够的
`--shm-size`（多进程 / NCCL 共享内存）、`--ulimit
memlock=-1`（RDMA）、挂载模型卷与缓存卷。

## 权重放哪里

| 方式                                   | 优点                   | 缺点                       |
| ------------------------------------ | -------------------- | ------------------------ |
| **镜像内置权重**                           | 部署自包含、版本绑定           | 镜像巨大（几十–几百 GB），拉取慢，更新代价高 |
| **卷挂载（本地 NVMe / 共享 NFS / 并行文件系统）**   | 镜像小、权重可独立更新、多 Pod 共享 | 需要预先放置，注意读取带宽            |
| **启动时从对象存储 / HF 拉取**                 | 灵活                   | 冷启动慢，依赖外部服务（需镜像站 / 缓存）   |
| **预热 DaemonSet / 节点本地缓存**            | 兼顾                   | 运维复杂                     |
| **流式加载（Run:ai Model Streamer、模型快照）** | 加速冷启动                | 需专用组件                    |

表中三列：方式、优点、缺点。通常**镜像放代码环境、权重走卷**，见 [模型热更新](1048_LM_Deploy_HotReload.md)。

## 依赖管理最佳实践

1.  **锁定版本**：`pip-compile` / `uv lock` / `poetry.lock`，记录
    PyTorch、CUDA、vLLM、transformers、flash-attn 的精确版本；
2.  **镜像按 digest 固定**（`@sha256:...`），避免 tag 漂移；
3.  **多阶段构建**：编译依赖（nvcc、gcc）在 builder，runtime 只拷贝产物，缩小体积与攻击面；
4.  **构建缓存**：分层把变化少的依赖放前面；使用 BuildKit 缓存；
5.  **镜像体积**：LLM 镜像 10–30 GB 常见；使用镜像加速 / 预拉取 / 懒加载（stargz / nydus）；
6.  **安全**：非 root 运行、扫描漏洞（Trivy）、最小权限、只读文件系统（缓存目录除外）；
7.  **SBOM 与签名**（cosign）满足合规；
8.  **与硬件解耦**：为不同 GPU 架构构建多个 tag（`-cu124-sm90`）；
9.  **健康检查与启动超时**足够长；
10. **日志与指标**输出到 stdout / Prometheus，见 [可观测
    日志指标追踪](1058_LM_Deploy_Observability.md)。

## 多厂商与特殊环境

  - **AMD ROCm**：`rocm/vllm`、`rocm/pytorch`，设备映射 `--device=/dev/kfd
    --device=/dev/dri`；
  - **Intel XPU / Gaudi**：`intel/...` 镜像，设备 `/dev/dri` 或 Habana
    runtime，见 [OpenVINO GenAI](1019_LM_Infer_OpenVINOGenAI.md)；
  - **国内网络**：使用镜像仓库代理（阿里云 ACR、华为 SWR）、Hugging Face 镜像（hf-mirror）、PyPI
    镜像；
  - **离线 / 内网**：预先导出镜像 tar（`docker save`）与权重，私有 Registry，见
    [私有化部署方案](1050_LM_Deploy_OnPremise.md)。

## 常见问题

1.  `CUDA error: no kernel image is available`：编译架构与 GPU 不符；
2.  `libcuda.so not found`：未装 NVIDIA Container Toolkit 或未加 `--gpus`；
3.  NCCL 共享内存不足：`--shm-size` / `--ipc=host`；
4.  镜像与驱动不兼容：升级驱动或降低 CUDA 版本；
5.  拉镜像 / 模型太慢：预热节点、就近 Registry；
6.  容器内时区 / 字体 / locale 影响多语言输出与日志；
7.  容器被 OOM Killer 杀死：限制 CPU 内存（权重加载时需要页缓存与临时内存）。

## Reference

  - [NVIDIA Container
    Toolkit](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/index.html)
  - [CUDA 兼容性](https://docs.nvidia.com/deploy/cuda-compatibility/)
  - [vLLM Docker
    部署](https://docs.vllm.ai/en/latest/deployment/docker.html)
  - [NVIDIA NGC Catalog](https://catalog.ngc.nvidia.com/)
  - [Docker 多阶段构建](https://docs.docker.com/build/building/multi-stage/)
