-----

| Title     | LM Diffusion Samplers                                  |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-02T12:26:16Z`                                 |
| Updated @ | `2026-12-02T12:26:16Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1137) |

-----

# 采样器与步数

扩散模型的生成是**迭代去噪**：从噪声出发，每步调用网络预测并更新。**采样器（Sampler /
Scheduler）**决定每一步怎么走、需要多少步。它直接影响**质量、速度、多样性与确定性**。属于
[LM RoadMap](0858_LM_RoadMap.md)，模型见 [SDXL 与
SD3](1135_LM_Diffusion_SDXLSD3.md)。

## 扩散的采样观点

**前向**：逐步加噪
$x\_t=\\sqrt{\\bar\\alpha\_t},x\_0+\\sqrt{1-\\bar\\alpha\_t},\\epsilon$；**反向**：用网络
$\\epsilon\_\\theta(x\_t,t)$ 估计噪声并去噪。采样等价于求解**概率流 ODE** 或 **反向 SDE**：

$$ \\text{ODE：}\\ \\frac{dx}{dt}=f(x,t)-\\tfrac12 g(t)^2\\nabla\_x\\log
p\_t(x),\\qquad \\text{SDE：}\\ dx=\\big\[f-g^2\\nabla\_x\\log
p\_t\\big\]dt+g,d\\bar w $$

其中：$\\nabla\_x\\log p\_t$ 是得分函数（由 $\\epsilon\_\\theta$ 换算）；$f,g$
由噪声调度决定；ODE 是**确定性**路径，SDE 每步注入随机噪声（**祖先 /
随机采样**）。**采样器本质是 ODE / SDE
的数值求解器**：更高阶的求解器能用更少步数达到相同精度。

``` mermaid
flowchart LR
    N["纯噪声 x_T"] --> S1["第 1 步：预测并更新"] --> S2["…"] --> SN["第 N 步"] --> X["图像 x_0"]
```

图中：步数 $N$ 越大，数值求解越精确但越慢；好的采样器让较小 $N$ 就收敛。

## 采样器分类

| 类别                        | 采样器                                                        | 特点                                                 |
| ------------------------- | ---------------------------------------------------------- | -------------------------------------------------- |
| **一阶 ODE 求解**             | **DDIM**、**Euler**                                         | 简单、稳定，需较多步（20–50）；确定性                              |
| **祖先 / 随机**               | **Euler a（ancestral）**、DPM2 a、DPM++ 2S a                   | 每步重新注入噪声，**多样性强、不收敛**（步数变化会改变构图），适合创意；结果不可复现于不同步数  |
| **高阶多步 ODE（快速）**          | **DPM-Solver / DPM++ 2M**、**UniPC**、DEIS、iPNDM             | **10–25 步**即可高质量；DPM++ 2M（+Karras 调度）是 SD 社区最常用默认  |
| **SDE 变体**                | **DPM++ 2M SDE**、DPM++ SDE、SDE-DPMSolver++                 | 带随机性、细节更丰富；较慢                                      |
| **Heun（二阶）**              | Heun、DPM2                                                  | 精度高，每步 2 次网络调用                                     |
| **Flow / Rectified Flow** | **Euler（flow-matching）**、FlowMatchEulerDiscrete、UniPC-flow | SD3 / Flux 的标准；常配**时间偏移（shift）**                   |
| **一致性 / 少步**              | **LCM**、TCD、Hyper-SD、SDXL-Turbo / Lightning、DMD2           | **1–8 步**，见 [扩散模型加速 LCM](1140_LM_Diffusion_LCM.md) |
| **自适应步长**                 | RK45 / dopri5（ComfyUI 的 `dpm_adaptive`、`uni_pc_bh2`）       | 按误差调步长，较慢                                          |

表中三列：类别、采样器、特点。

## 噪声调度（Sigma Schedule）

采样器之外，**时间步 / 噪声水平的分布**同样重要：

| 调度                                             | 说明                                          | 使用建议                                 |
| ---------------------------------------------- | ------------------------------------------- | ------------------------------------ |
| **Normal / Linear**                            | 均匀时间步                                       | 基础                                   |
| **Karras（EDM）**                                | 对 $\\sigma$ 用 $\\rho=7$ 的幂次分布，**低噪声区分配更多步** | 与 DPM++ 搭配，**细节好**，SD1.5 / SDXL 常用   |
| **Exponential**                                | 对数均匀                                        | 某些 SDE 采样器                           |
| **SGM Uniform / Simple / Beta / DDIM Uniform** | ComfyUI 其他选项                                | 视模型调                                 |
| **Flow shift（SD3 / Flux）**                     | $t'=\\dfrac{s,t}{1+(s-1),t}$，把更多步放到高噪声区     | 分辨率越大，shift 越大（SD3 默认 3，Flux 按分辨率动态） |
| **Align Your Steps（AYS）**                      | 数学优化出的最优时间步                                 | 少步高质量                                |

表中三列：调度、说明、使用建议。

Karras 的 $\\sigma$ 序列：

$$
\\sigma\_i=\\Big(\\sigma\_{\\max}^{1/\\rho}+\\tfrac{i}{N-1}\\big(\\sigma\_{\\min}^{1/\\rho}-\\sigma\_{\\max}^{1/\\rho}\\big)\\Big)^{\\rho}
$$

其中：$\\sigma\_{\\max},\\sigma\_{\\min}$ 是起止噪声水平；$N$ 是步数；$\\rho$（常取
7）控制向低噪声端集中的程度；低噪声区决定细节，因此多分配步数能提升纹理质量。

## 步数与 CFG 的关系

  - **步数**：质量随步数先快速提升后饱和；SD1.5 / SDXL：DPM++ 2M Karras **20–30
    步**足够；Euler 需 30–50；**SD3 / Flux 20–30**；Turbo / Lightning /
    LCM 1–8；
  - **CFG 尺度**（见 [SDXL 与 SD3](1135_LM_Diffusion_SDXLSD3.md)）：SD1.5
    7–8，SDXL 5–7，SD3 3.5–5，LCM / Turbo 1–2（已蒸馏 CFG）；过高 → 饱和 / 伪影；
  - **步数 × CFG 联动**：高 CFG 常需配合 **CFG 调度 / 限制引导区间**（Guidance
    Interval、动态阈值、CFG++、APG）缓解过饱和；
  - **随机性 / 种子**：确定性采样器（DDIM、Euler、DPM++ 2M、UniPC）在固定种子与步数下可复现；祖先 / SDE
    采样器对步数敏感，结果不"收敛"；
  - 加步数不一定更好：过多步在祖先采样器上只是换花样。

## 选择建议

| 目标                          | 推荐                                                          |
| --------------------------- | ----------------------------------------------------------- |
| **通用高质量（SD1.5 / SDXL）**     | **DPM++ 2M Karras**（20–30 步）；追求细节可试 **DPM++ 2M SDE Karras** |
| **快速预览**                    | UniPC / DPM++ 2M，10–15 步                                    |
| **多样性 / 创意探索**              | Euler a / DPM++ SDE（接受不稳定）                                  |
| **可复现 / 做 XY 对比 / 图生图保持结构** | 确定性采样器（Euler、DPM++ 2M、DDIM）                                 |
| **SD3 / Flux**              | Euler（flow）+ 默认 shift，28 步左右                                |
| **极速**                      | LCM / Turbo / Lightning / Hyper-SD / DMD2，1–8 步             |
| **质量上限（不计时间）**              | Heun / 高步数 DPM++ 3M SDE / 自适应                               |

表中两列：目标、推荐。

``` python
from diffusers import DPMSolverMultistepScheduler, EulerAncestralDiscreteScheduler, UniPCMultistepScheduler
pipe.scheduler = DPMSolverMultistepScheduler.from_config(pipe.scheduler.config, use_karras_sigmas=True, algorithm_type="dpmsolver++")
img = pipe(prompt, num_inference_steps=25, guidance_scale=6.0, generator=torch.Generator("cuda").manual_seed(42)).images[0]
```

## 与图生图 / 编辑

  - **Denoising strength（去噪强度）**：图生图 / Inpaint 从中间时间步开始（保留原图结构）；强度
    0.3–0.5 轻修，0.7+ 大改；实际执行步数 ≈ 总步数 × 强度；
  - 采样器与强度共同影响"改多少"，见 [图像编辑
    InstructPix2Pix](1138_LM_Diffusion_ImageEditing.md)；
  - \*\*反演（DDIM Inversion）\*\*需要确定性采样器。

## 常见问题

1.  **画面发灰 / 过饱和**：CFG 过高，降低或用引导限制；
2.  **细节糊 / 不够锐**：增加步数、换 Karras 调度、用更好 VAE（见 [VAE 与 Latent
    压缩](1136_LM_Diffusion_VAE.md)）；
3.  **同种子不同步数构图变化大**：祖先采样器特性，改用确定性采样器；
4.  **少步蒸馏模型用了高 CFG**：应设低 CFG（1–2）；
5.  **采样器名称在不同工具中不一致**：A1111 / ComfyUI / diffusers 命名与实现略有差异；
6.  **性能**：二阶采样器每步 2 次前向，实际 NFE（网络调用次数）= 步数 × 阶数 × CFG 倍数，比较速度要看
    **NFE**。

## Reference

  - [Denoising Diffusion Implicit Models
    (DDIM)](https://arxiv.org/abs/2010.02502)
  - [Elucidating the Design Space of Diffusion-Based Generative Models
    (EDM / Karras)](https://arxiv.org/abs/2206.00364)
  - [DPM-Solver++](https://arxiv.org/abs/2211.01095)
  - [UniPC](https://arxiv.org/abs/2302.04867)
  - [Align Your Steps](https://arxiv.org/abs/2404.14507)
  - [Diffusers:
    Schedulers](https://huggingface.co/docs/diffusers/api/schedulers/overview)
