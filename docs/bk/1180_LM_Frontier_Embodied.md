-----

| Title     | LM Frontier Embodied                                   |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-02T13:01:45Z`                                 |
| Updated @ | `2026-12-02T13:01:45Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1180) |

-----

# 具身智能与机器人

**具身智能（Embodied AI）**让 AI
拥有"身体"，在物理世界中**感知—决策—行动**。大模型为机器人带来**语义理解、常识推理、任务规划与自然语言交互**，催生了**视觉—语言—动作模型（VLA）**。属于
[LM RoadMap](0858_LM_RoadMap.md)，感知基础见 [LM VLM](0506_LM_VLM.md)。

## 机器人控制栈

``` mermaid
flowchart TD
    A["自然语言指令 / 目标"] --> B["高层规划：任务分解、常识、技能选择（LLM / VLM）"]
    B --> C["中层：技能 / 运动原语、可达性与可行性评估（Affordance）"]
    C --> D["低层控制：关节 / 末端执行器轨迹，力控制，实时闭环（策略网络 / 控制器）"]
    D --> E["机器人本体 + 传感器（相机、深度、力觉、本体感觉、触觉）"]
    E --> F["感知：视觉、状态估计、场景理解"] --> B
```

图中：高层"想做什么"由大模型负责，低层"怎么动"由学习到的策略 / 控制器负责，二者之间需要接地（grounding）与实时闭环。

## 技术路线

### 1\. LLM / VLM 作高层规划器（模块化）

| 方法                 | 说明                                   | 代表                                                                                                         |
| ------------------ | ------------------------------------ | ---------------------------------------------------------------------------------------------------------- |
| **LLM 任务规划 + 技能库** | 语言指令 → LLM 生成步骤 → 映射到预训练技能（抓取、放置、导航） | **SayCan**（LLM 提议 × 价值函数评估可行性）、Inner Monologue（加入环境反馈）、Code as Policies（LLM 写调用感知 / 控制 API 的代码）、ProgPrompt |
| **VLM 接地的规划与可操作性** | 用 VLM 在图像中标注可操作区域、关键点、轨迹             | **VoxPoser**（3D 价值图）、**MOKA、ReKep（关键点约束）**、PIVOT、RoboPoint                                                 |
| **世界知识 + 视觉推理**    | 利用 VLM 的常识与空间推理                      | **Embodied-CoT**、Gemini Robotics-ER（具身推理）、RoboBrain                                                        |
| **优点**             | 利用大模型常识，零样本泛化，可解释                    | —                                                                                                          |
| **缺点**             | 低层依赖手写 / 预训练技能；规划与执行**接地差距**；延迟高     |                                                                                                            |

表中三列：方法、说明、代表。

### 2\. 端到端 VLA（视觉—语言—动作）

**VLA**：直接把**图像 + 语言指令（+ 机器人状态）→ 输出动作**，常基于预训练 VLM，把**动作表示为 token**
或用**扩散 / 流匹配头**生成连续动作。

``` mermaid
flowchart LR
    I["多视角图像"] --> VE["视觉编码器"] --> L["VLM / LLM 主干"]
    T["语言指令 + 本体状态"] --> L
    L --> A1["动作 token（离散化）"] --> D1["反量化为连续动作"]
    L --> A2["动作专家：扩散 / 流匹配头 → 动作块（action chunk）"]
```

图中：VLM 主干理解视觉与指令，动作可用离散 token 自回归输出，或由扩散 / 流匹配的动作专家生成连续动作块。

| 模型                                                                    | 特点                                                                                       |
| --------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| **RT-1 / RT-2（Google）**                                               | RT-2 把动作离散为文本 token，**用互联网 VLM（PaLI-X / PaLM-E）与机器人数据联合微调**，涌现语义泛化（"把香蕉放到 π 的数字上"）       |
| **OpenVLA（斯坦福等）**                                                     | 7B 开源 VLA（Llama 2 + DINOv2 + SigLIP），Open X-Embodiment 数据训练，**LoRA 微调**适配新机器人；动作离散 token |
| **Octo、RDT-1B、Diffusion Policy**                                      | 扩散策略生成多模态动作分布；RDT 为双臂扩散基础模型                                                              |
| **π0 / π0.5 / π0-FAST（Physical Intelligence）**                        | **VLM + 流匹配动作专家**，高频连续控制（50 Hz）、复杂灵巧任务（叠衣服、装箱）；π0.5 加强开放世界泛化；FAST 压缩动作 token             |
| **Gemini Robotics / Gemini Robotics-ER（DeepMind）**                    | 基于 Gemini 的 VLA 与具身推理模型，灵巧操作与跨具身泛化                                                       |
| **GR00T N1 / N1.5（NVIDIA）**                                           | 人形机器人基础模型：**双系统（System 2 慢思考 VLM + System 1 快速扩散动作）**，用真实 + 合成 + 视频数据                    |
| **Helix（Figure）**                                                     | 人形机器人双系统 VLA（7–9 Hz 的 VLM + 200 Hz 的运动策略），整机上半身全身控制                                      |
| **TinyVLA、SmolVLA（HF）、MiniVLA、CogACT、HPT、Magma、Dita、UniVLA、RoboVLMs** | 轻量 / 开源 / 统一动作空间 / 跨具身研究                                                                 |
| **LBM（TRI）Large Behavior Models**                                     | 大规模行为克隆预训练                                                                               |

表中两列：模型、特点。

### 3\. 世界模型与视频预测

用**视频生成 / 预测模型**作为"想象"：预测动作后果、生成规划轨迹、合成训练数据：

  - **Genie / Genie 2 / 3、Cosmos（NVIDIA 世界基础模型）、UniSim、DreamerV3、V-JEPA
    2（含机器人规划）、Dreamer / TD-MPC2**；
  - **用途**：数据增广与**合成演示**、**策略评估（在世界模型里"试跑"）**、视觉规划（生成目标图像 /
    视频，再用逆动力学得动作：UniPi、SuSIE、Vidar），见 [视频生成
    Sora](1131_LM_Diffusion_VideoGeneration.md)；
  - 局限：物理一致性、长时程累积误差、动作可控性。

### 4\. 强化学习与仿真

  - **仿真训练 + Sim-to-Real**：Isaac Sim / Isaac
    Lab、MuJoCo、Genesis、ManiSkill、RoboCasa、**域随机化**、系统辨识，\*\*足式运动（四足
    / 人形：用 RL 在仿真训练，零样本迁移）\*\*已成熟（Boston Dynamics、Unitree、Agility）；
  - **LLM 自动设计奖励**：\*\*Eureka（NVIDIA）\*\*用 LLM 写奖励函数，迭代优化，超过人类专家奖励；
  - **RL 微调 VLA**（RL4VLA、ConRFT、π-RL）：真实 / 仿真在线学习提升成功率；
  - **离线 RL / 模仿学习**：行为克隆 + 示范数据（遥操作）。

## 数据：最大瓶颈

| 数据类型               | 说明                                                                                 | 规模 / 例子                                                                                           |
| ------------------ | ---------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| **真实遥操作示范**        | 人用 VR / 主从臂 / 外骨骼遥控采集，质量高                                                          | **Open X-Embodiment（22 种机器人、百万轨迹）、DROID、BridgeData V2、AgiBot World、RT-1 数据、Aloha / Mobile ALOHA** |
| **无本体人类视频**        | 人类第一视角视频（Ego4D、Ego-Exo4D、EPIC-KITCHENS、Something-Something）、手持夹爪采集（**UMI 通用操作接口**） | 规模大，但缺动作标注（需逆动力学 / 潜动作 / 手部姿态映射）                                                                  |
| **仿真合成**           | 大规模自动生成（MimicGen / GR00T-Dreams / Cosmos 合成）                                       | 可扩展，存在 sim-to-real 差距                                                                             |
| **互联网图文 / 视频**     | VLM 预训练提供语义与常识                                                                     | 海量                                                                                                |
| **机器人自主采集 / 在线交互** | 部署中收集，数据飞轮                                                                         | —                                                                                                 |

表中三列：数据类型、说明、规模 / 例子。**与 LLM
不同，机器人数据不存在"互联网规模"的免费来源**，且**跨具身（embodiment）差异**（臂数、自由度、相机位置、控制频率）使数据难复用——因此"**跨具身预训练
+ 小数据微调**"成为主线。

## 核心挑战

| 挑战                         | 说明                                                                                                                                        |
| -------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| **数据稀缺与规模定律**              | 机器人数据比文本少数个数量级；VLA 的缩放规律刚起步                                                                                                               |
| **实时性与控制频率**               | 低层控制要 50–1000 Hz，大模型推理慢 → **双系统（慢思考 + 快控制）**、动作块（action chunking，一次预测多步）、小型化 / 蒸馏 / 量化，见 [量化精度评估](1029_MO_Quantization_LLM_Evaluation.md) |
| **泛化**                     | 新物体 / 新场景 / 新机器人 / 光照与干扰下性能下降；长尾                                                                                                          |
| **长时程任务与错误恢复**             | 多步任务累积误差；需重规划与失败检测                                                                                                                        |
| **精细操作（Dexterous / 接触丰富）** | 灵巧手、柔性物体、力 / 触觉反馈                                                                                                                         |
| **安全性**                    | 物理世界中的错误有实际伤害；人机共处安全、力限制、急停、形式化安全约束                                                                                                       |
| **接地与空间推理**                | VLM 对 3D 几何 / 距离 / 可操作性理解不足                                                                                                               |
| **评测与可复现**                 | 真实机器人评测昂贵、难复现；仿真基准与真实相关性有限                                                                                                                |
| **硬件成本与可靠性**               | 人形 / 灵巧手昂贵、耐久性差                                                                                                                           |

表中两列：挑战、说明。

## 评测基准与平台

  - **仿真**：**CALVIN、LIBERO、SimplerEnv（真实—仿真对齐评测）、ManiSkill、RLBench、Meta-World、BEHAVIOR-1K、RoboCasa**；
  - **具身问答 / 推理**：**OpenEQA、EmbodiedBench、ERQA、RoboVQA、EmbSpatial**；
  - **导航**：Habitat、AI2-THOR（ProcTHOR）、R2R / VLN、ObjectNav；
  - **真实机器人评测**：Open X-Embodiment 评估、RoboArena（分布式真实机器人对战评测）、各厂商内部套件；
  - 指标：**任务成功率**、泛化（未见物体 / 指令 / 场景）、完成时间、安全违规。

## 硬件与产业

  - **机械臂**：Franka、UR、Kinova、xArm、**ALOHA / SO-100（开源低成本）/
    LeRobot（Hugging Face 的开源机器人学习库与低成本套件）**；
  - **人形与足式**：Tesla Optimus、Figure 03、Unitree G1 / H1、Agility Digit、1X
    NEO、Boston Dynamics Atlas、**优必选、智元、银河通用、星动纪元**；
  - **移动操作与家居 / 工业 / 物流 / 仓储**为首批落地场景；
  - 生态：**LeRobot**、**ROS 2**、**NVIDIA Isaac / GR00T**、**Cosmos**；
  - 趋势：**机器人基础模型 + 云边协同**，大模型规划与本地小模型控制。

## 实践路线（入门 / 研究）

1.  **模拟器起步**（MuJoCo / ManiSkill / LIBERO），复现 Diffusion Policy / ACT；
2.  用 **LeRobot + SO-100 / ALOHA** 做低成本真实机器人遥操作采集与模仿学习；
3.  微调开源 VLA（OpenVLA / SmolVLA / π0 开源版）到自己的任务，使用 LoRA，见 [LoRA
    秩与目标层选择](0972_LM_FT_LoRARank.md)；
4.  高层规划使用 LLM / VLM（工具调用接技能库），见 [Function
    Calling](1085_LM_Agent_FunctionCalling.md)、[Agent
    架构与规划](1087_LM_Agent_Architecture.md)；
5.  加入**安全层**（工作空间限制、力阈值、急停、人工监督）；
6.  评估：多种初始条件下的**成功率统计**，报告置信区间，见
    [评测集构建](1149_LM_Eval_DatasetConstruction.md)。

## Reference

  - [RT-2: Vision-Language-Action Models Transfer Web Knowledge to
    Robotic Control](https://arxiv.org/abs/2307.15818)
  - [OpenVLA](https://arxiv.org/abs/2406.09246)
  - [π0: A Vision-Language-Action Flow Model for General Robot
    Control](https://arxiv.org/abs/2410.24164)
  - [Do As I Can, Not As I Say
    (SayCan)](https://arxiv.org/abs/2204.01691)
  - [Diffusion Policy](https://arxiv.org/abs/2303.04137)
  - [Open X-Embodiment](https://arxiv.org/abs/2310.08864)
  - [GR00T N1](https://arxiv.org/abs/2503.14734)
  - [Eureka: Human-Level Reward Design via Coding
    LLMs](https://arxiv.org/abs/2310.12931)
  - [LeRobot](https://github.com/huggingface/lerobot)
