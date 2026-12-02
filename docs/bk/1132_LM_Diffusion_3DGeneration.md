-----

| Title     | LM Diffusion 3DGeneration                              |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-02T12:19:44Z`                                 |
| Updated @ | `2026-12-02T12:19:44Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1132) |

-----

# 3D 生成

**3D 生成**用 AI 从文本 / 图像生成三维资产（网格、点云、神经辐射场、高斯泼溅），服务于游戏、影视、电商、AR /
VR、机器人与数字孪生。难点是**3D 数据远少于 2D**，以及**多视角一致性**。属于 [LM
RoadMap](0858_LM_RoadMap.md)，2D 基础见 [LM VLM
StableDiffusion](0402_LM_VLM_StableDiffusion.md)。

## 3D 表示

| 表示                   | 说明                                                         | 特点                    |
| -------------------- | ---------------------------------------------------------- | --------------------- |
| **网格（Mesh）+ 纹理**     | 顶点 / 面 / UV / PBR 材质                                       | **产业标准**，可直接用于引擎与 DCC |
| **点云**               | 无连接的 3D 点（含颜色）                                             | 简单，缺少表面               |
| **体素 / SDF / 占据场**   | 规则网格上的占据 / 符号距离                                            | 规整，分辨率受限              |
| **NeRF（神经辐射场）**      | MLP 表示 $(x,y,z,\\theta,\\phi)\\to(\\text{颜色},\\sigma)$，体渲染 | 逼真新视角合成；渲染慢，难编辑       |
| **3D 高斯泼溅（3DGS）**    | 数百万带属性的各向异性高斯，光栅化渲染                                        | **实时渲染**、质量高；非网格，需转换  |
| **Triplane / 隐式潜变量** | 三个正交特征平面                                                   | 生成模型常用的紧凑表示           |

表中三列：表示、说明、特点。体渲染（NeRF）：

$$
C(\\mathbf{r})=\\int\_{t\_n}^{t\_f}T(t),\\sigma(\\mathbf{r}(t)),\\mathbf{c}(\\mathbf{r}(t),\\mathbf{d}),dt,\\quad
T(t)=\\exp\!\\Big(-\\int\_{t\_n}^{t}\\sigma(\\mathbf{r}(s)),ds\\Big) $$

其中：$\\mathbf{r}(t)$ 是相机射线上的采样点；$\\sigma$ 是体密度；$\\mathbf{c}$
是视角相关颜色；$T(t)$ 是从近端到 $t$ 的透射率；对射线积分得到像素颜色。

## 技术路线

``` mermaid
flowchart TD
    A["3D 生成"] --> B["1 优化式（SDS 蒸馏 2D 扩散模型）：DreamFusion / Magic3D / ProlificDreamer"]
    A --> C["2 多视图扩散 + 重建：Zero123 / SyncDreamer / MVDream / Era3D → 稀疏视图重建（LRM）"]
    A --> D["3 前馈式 3D 原生生成（3D 扩散 / 自回归）：Shap-E / LRM / Instant3D / TripoSR / TRELLIS / Hunyuan3D / Rodin / CLAY"]
    A --> E["4 自回归网格生成：MeshGPT / MeshAnything / PolyGen"]
```

图中：四条路线——优化式（慢但无需 3D 数据）、多视图扩散 + 重建、前馈 3D 原生生成（快、当前主流）、直接生成网格拓扑。

### 1\. Score Distillation Sampling（SDS）

**DreamFusion（2022）**：用预训练 2D 文生图扩散模型当"评审"，优化一个 NeRF，使其**任意视角渲染图**都被 2D
模型认为符合文本：

$$
\\nabla\_\\theta\\mathcal{L}*{\\text{SDS}}=\\mathbb{E}*{t,\\epsilon}\\Big\[w(t)\\big(\\hat\\epsilon\_\\phi(x\_t;y,t)-\\epsilon\\big)\\frac{\\partial
x}{\\partial\\theta}\\Big\] $$

其中：$\\theta$ 是 3D 表示参数；$x=g(\\theta)$ 是渲染图；$x\_t$
是加噪后的渲染；$\\hat\\epsilon\_\\phi$ 是 2D 扩散模型对噪声的预测；$y$
是文本；$w(t)$ 是权重。**无需 3D 训练数据**，但每个物体需**数十分钟到数小时优化**，且易出现 **Janus
问题**（多头）、过饱和、细节差。改进：Magic3D、ProlificDreamer（VSD）、DreamGaussian（3DGS，加速到分钟级）、GaussianDreamer。

### 2\. 多视图扩散 + 重建

先生成同一物体的**多视角一致图像**，再重建 3D：

  - **Zero-1-to-3**：基于相机位姿条件，从单图生成新视角；
  - **MVDream / SyncDreamer / Era3D / Wonder3D /
    Zero123++**：一次生成一组一致的多视图（含法线）；
  - 然后用 **LRM（Large Reconstruction Model）**（Transformer 从少量视图前馈预测
    triplane / 3DGS）或传统重建（NeuS、Instant-NGP）得到 3D。**Instant3D / LGM /
    GRM** 等把整个流程缩到秒级。

### 3\. 前馈 3D 原生生成（当前主流）

直接在 3D 潜空间用扩散 / Transformer 生成：

  - **Shap-E、LRM、TripoSR、InstantMesh**：单图 → 3D，秒级；
  - **CLAY / Rodin（Deemos）、Meshy、Tripo、Hunyuan3D 2.x（腾讯）、TRELLIS（微软，结构化
    3D 潜变量，可输出 3DGS / 网格 / 辐射场）、Step1X-3D、Direct3D**：大规模 3D
    数据（Objaverse-XL 等）训练，**生成几何高质量 + PBR 贴图**；
  - 常见**两阶段**：先生成无纹理几何（如 SDF / 网格），再用多视图扩散 / 纹理模型生成 PBR 材质；
  - 输出可直接导入 Blender / Unity / Unreal。

### 4\. 网格 / 拓扑生成

**MeshGPT、MeshAnything、PolyGen、Meshtron、MeshXL**：把网格表示为**离散 token
序列**，用自回归 Transformer 直接生成**艺术家风格的低面数、规整拓扑**网格（区别于 Marching
Cubes 得到的稠密三角网格）。

## 相关任务

| 任务                    | 说明              | 代表                                                                                   |
| --------------------- | --------------- | ------------------------------------------------------------------------------------ |
| **图像 / 视频 → 3D 场景重建** | 从多视图重建真实场景      | **3DGS、NeRF、COLMAP、DUSt3R / MASt3R / VGGT（前馈相机与几何）**                                 |
| **文本 → 3D 场景 / 房间**   | 生成环境            | LucidDreamer、Text2Room、WonderWorld、Marble（World Labs）、Genie 3（世界模型）                  |
| **3D 人体 / 数字人**       | 参数化人体（SMPL）+ 外观 | 见 [数字人与虚拟角色](1186_LM_Frontier_DigitalHuman.md)                                       |
| **4D（动态 3D）**         | 带时间的 3D / 动画    | 4D-fy、AnimateAnyone 3D、视频生成 → 4D，见 [视频生成 Sora](1131_LM_Diffusion_VideoGeneration.md) |
| **3D 编辑 / 纹理**        | 文本 / 指令编辑已有 3D  | Instruct-NeRF2NeRF、TEXTure、Paint3D                                                   |
| **CAD / 参数化**         | 生成可编辑 CAD 模型    | CAD-GPT、CADCrafter、Text2CAD                                                          |
| **场景布局 / 室内设计**       | 家具摆放生成          | Holodeck、LayoutGPT（LLM 做布局）                                                          |
| **3D 理解（VLM）**        | 点云 / 3D 问答      | PointLLM、3D-LLM、LL3DA                                                                |

表中三列：任务、说明、代表。

## 评测

  - **几何**：Chamfer Distance、F-Score、IoU（有真值时）；
  - **外观 / 对齐**：CLIP Score、渲染图 FID / KID、**VBench-3D / T³Bench /
    GPTEval3D**（用 VLM 评审）；
  - **多视角一致性**与**拓扑质量**（面数、非流形、UV 质量）；
  - **人评**偏好；
  - 实际可用性：能否直接用于游戏引擎、是否需要重拓扑与修补。

## 工程流程与注意

1.  **前处理**：单图输入需**去背景 + 居中 + 规范视角**（物体居中、白底、较正面 3/4 视角效果最好）；
2.  **后处理**：网格清理、重拓扑（Instant Meshes、Blender Quad Remesher）、减面、UV 展开、烘焙法线
    / PBR；
3.  **格式**：glTF / GLB、OBJ、FBX、USD、PLY（3DGS）；
4.  **算力**：前馈模型数秒–数十秒（单 GPU）；SDS 方法数十分钟起；3DGS 实时渲染；
5.  **提示技巧**：简洁明确的物体描述（"一个风格化的木制宝箱"），避免复杂场景；先用图像模型生成理想参考图再图生 3D，往往更稳，见
    [提示词与负向提示](1142_LM_Diffusion_Prompting.md)；
6.  **局限**：薄结构 / 透明物体 / 复杂拓扑 / 精确尺寸 / 文字；背面幻觉；一致性；
7.  **商用 / 许可**：Objaverse 数据混合许可证，模型许可证需核对，见
    [版权与合规](1168_LM_Safety_Copyright.md)；
8.  与 2D 生成协作：关键帧 → 3D → 渲染 / 动画。

## Reference

  - [DreamFusion](https://arxiv.org/abs/2209.14988)
  - [3D Gaussian Splatting](https://arxiv.org/abs/2308.04079) /
    [NeRF](https://arxiv.org/abs/2003.08934)
  - [LRM: Large Reconstruction Model](https://arxiv.org/abs/2311.04400)
  - [TRELLIS: Structured 3D Latents](https://arxiv.org/abs/2412.01506)
  - [Hunyuan3D 2.0](https://arxiv.org/abs/2501.12202)
  - [Zero-1-to-3](https://arxiv.org/abs/2303.11328) /
    [MVDream](https://arxiv.org/abs/2308.16512)
  - [Objaverse-XL](https://arxiv.org/abs/2307.05663)
