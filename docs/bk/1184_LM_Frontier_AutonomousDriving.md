-----

| Title     | LM Frontier AutonomousDriving                          |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-02T13:01:59Z`                                 |
| Updated @ | `2026-12-02T13:01:59Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1184) |

-----

# 自动驾驶大模型

自动驾驶的传统范式是**模块化流水线**（感知 → 预测 → 规划 → 控制）。大模型与端到端学习正在改变它：**端到端驾驶模型**、**VLM
/ VLA 驾驶**、**世界模型**与**大规模仿真**。属于 [LM RoadMap](0858_LM_RoadMap.md)，相关见
[具身智能与机器人](1180_LM_Frontier_Embodied.md)。

## 范式演进

``` mermaid
flowchart LR
    A["模块化：感知 → 预测 → 规划 → 控制（规则 + 专用模型）"] --> B["BEV 感知 + 学习式预测 / 规划（BEVFormer、UniAD）"] --> C["端到端：传感器 → 轨迹 / 控制（一体化可微）"] --> D["VLM / VLA 驾驶：语言推理 + 动作输出（EMMA、OpenEMMA、DriveVLM、Alpamayo）"] --> E["世界模型 + 仿真：生成未来、闭环评测与训练"]
```

图中：从分模块工程化，到可微分的端到端，再到引入语言与常识推理的 VLM / VLA，并用世界模型 / 仿真闭环训练与评测。

| 范式              | 特点                                     | 优缺点                                       |
| --------------- | -------------------------------------- | ----------------------------------------- |
| **模块化**         | 感知（检测 / 分割 / 跟踪）→ 预测 → 规划（规则 / 优化）→ 控制 | 可解释、易调试、可分模块验证；**信息逐级丢失**、模块间误差累积、长尾靠规则堆叠 |
| **端到端（E2E）**    | 原始传感器直接到轨迹 / 控制，联合训练                   | 信息无损、可随数据扩展（"数据驱动"）；**可解释与安全验证困难**、数据饥渴   |
| **混合 / 可解释端到端** | 端到端 + 中间可视化表示（BEV、占据、语义）               | 兼顾性能与可调试（UniAD、VAD、SparseDrive）           |

表中三列：范式、特点、优缺点。

## 关键技术

### 1\. BEV / 占据感知与端到端规划

  - **BEV（鸟瞰图）表示**：把多相机特征统一到 BEV 空间（**BEVFormer、LSS、BEVFusion**）；
  - **占据网络（Occupancy，Tesla）**：预测 3D 空间占据 /
    流，处理任意形状障碍物（**OccNet、SurroundOcc、OpenOccupancy**）；
  - **统一端到端框架**：\*\*UniAD（CVPR'23 最佳论文）\*\*以规划为导向串联检测 / 跟踪 / 地图 / 运动预测 /
    占据 /
    规划；**VAD（向量化）、SparseDrive、DiffusionDrive（扩散式轨迹规划）、Hydra-MDP、GenAD、DriveTransformer**；
  - **Tesla FSD v12+**：纯视觉端到端神经网络（"光子进，控制出"），**舍弃大量手写规则**；**Waymo
    EMMA、Wayve（LINGO / GAIA）、小鹏 / 理想 / 华为 / 蔚来 / 地平线 /
    元戎启行**等推出端到端量产方案（"一段式 / 两段式"）。

### 2\. VLM / VLA 驾驶：引入语言与常识

用多模态大模型获得**场景理解、常识推理、长尾泛化、可解释**：

| 方法                 | 说明                                                                                                                                                                    |
| ------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **VLM 作高层决策 / 解释** | **DriveVLM / DriveVLM-Dual**（VLM 慢思考给出场景描述、分析与决策提示，传统规划器快速执行）、**LMDrive、DriveGPT4、DriveLM（图问答式推理）、LeapAD、DiLu（LLM 驱动 + 记忆）、Reason2Drive、OmniDrive** 等                 |
| **VLA（输出轨迹 / 动作）** | **Waymo EMMA（Gemini 多模态，把规划表示为文本输出，端到端）**、OpenEMMA、**ORION / DriveMoE / AutoVLA / ReCogDrive / Alpamayo-R1（NVIDIA，含因果推理链）、Senna（VLM + 端到端）、Poutine、SimLingo（语言对齐驾驶）** |
| **链式推理驾驶（CoT）**    | 先感知—预测—决策推理，再输出轨迹（提升可解释与长尾表现）                                                                                                                                         |
| **双系统**            | **慢系统（VLM 低频、语义推理）+ 快系统（端到端 / 规则、高频、实时控制）**，对应机器人领域的 System 2 / System 1，见 [具身智能与机器人](1180_LM_Frontier_Embodied.md)                                                   |

表中两列：方法、说明。

### 3\. 世界模型与生成式仿真

  - **驾驶世界模型**：从历史观测 + 动作预测未来视频 / 占据 / 场景——**GAIA-1 /
    GAIA-2（Wayve）、DriveDreamer
    系列、Vista、GenAD（视频）、Copilot4D、OccWorld、Drive-WM、Cosmos-Drive（NVIDIA）、GEM、Epona、MaskGIT-based**；
  - **用途**：①**生成长尾 /
    危险场景**数据（雨雪、事故前夜、遮挡）；②**闭环评测**（在生成环境中"试驾"）；③**规划的想象力**（预测各候选轨迹后果）；④**数据增强**；
  - 技术基础见 [视频生成 Sora](1131_LM_Diffusion_VideoGeneration.md)；局限：物理 /
    几何一致性、动作可控性、长时程漂移。

### 4\. 仿真与评测

  - **仿真器**：\*\*CARLA、LGSVL、nuPlan（含闭环仿真）、MetaDrive、**Waymax**（Waymo，数据驱动）、**NAVSIM（非反应式伪仿真评测）、Bench2Drive（CARLA
    闭环 44 个场景）、HUGSIM / 3DGS
    重建的神经仿真（UniSim、NeuRAD、StreetGaussians、Drivestudio）**；
  - **开环 vs 闭环**：开环指标（L2 位移误差、碰撞率）**与实际驾驶性能相关性弱**（"Ego status
    就能拿高分"的争议，AD-MLP / BEV-Planner），业界转向**闭环 /
    伪闭环评测**（NAVSIM PDMS、Bench2Drive、nuPlan Reactive）；
  - **真实路测指标**：MPI（接管里程）、MPD（事故率）、**Waymo 的安全研究：在 5,670
    万英里中，相比人类，事故涉及伤害减少约 80–90%**。

## 数据与训练

  - **数据规模**：量产车队数据（Tesla 数十亿英里、国内车企千万级片段）；**数据闭环（Data Engine）**：影子模式挖掘
    corner case → 标注 / 自动标注（离线大模型 4D 自动标注）→ 训练 → 部署 → 再挖掘；
  - **开放数据集**：**nuScenes、Waymo Open Dataset（含 E2E 驾驶挑战）、Argoverse
    2、OpenScene / NAVSIM、BDD100K、ONCE、PandaSet、DriveLM-nuScenes /
    nuInstruct（语言标注）、Bench2Drive**；
  - **训练方法**：**模仿学习（行为克隆）**为主，易出现**因果混淆 / 分布漂移（DAgger）**；**强化学习 /
    闭环微调**在仿真中提升安全性（CarFormer、RAD、**GRPO 用于驾驶**）；**自监督预训练**（视频
    / 占据）；**知识蒸馏**（大模型教师 → 车端小模型）；
  - **规划输出**：回归轨迹、**扩散规划**（多模态轨迹分布）、**轨迹词表分类（VADv2：把规划视为 vocabulary
    上的分类）**、token 化动作（自回归）。

## 车端部署的约束

| 约束                                  | 说明 / 方案                                                                                                                                                                                                        |
| ----------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **算力与功耗**                           | 车规芯片（NVIDIA Orin 254 TOPS / Thor 1000+ TOPS、地平线征程 6、Tesla FSD 芯片、华为 MDC、高通 Ride）；大模型需**量化（INT8 / FP8 / INT4）、剪枝、蒸馏、稀疏**，见 [量化精度评估](1029_MO_Quantization_LLM_Evaluation.md)、[端侧与手机部署](1043_LM_Deploy_Mobile.md) |
| **实时性**                             | 控制回路 10–50 Hz、端到端延迟 \< 100–200 ms；VLM（数 Hz）只能作**异步慢系统**，需**缓存 / 流式 / 投机解码 / 小型化 VLM（Qwen-VL-2B 等）**                                                                                                            |
| **功能安全（ISO 26262、SOTIF ISO 21448）** | 需冗余、降级、**安全监控器（规则式 / 约束式兜底）**——"神经网络规划 + 确定性安全层"；故障安全策略                                                                                                                                                        |
| **可解释与可审计**                         | 监管 / 事故调查需要解释；语言推理链 / 中间表示 / 日志记录                                                                                                                                                                              |
| **OTA 与版本管理**                       | 持续更新的验证与回滚，见 [灰度与回滚](1054_LM_Deploy_Canary.md)                                                                                                                                                                 |
| **多传感器与冗余**                         | 视觉 / 激光雷达 / 毫米波 / 超声 / 高精地图（"重图 vs 轻图 / 无图"）；纯视觉与多传感融合的路线之争                                                                                                                                                    |

表中两列：约束、说明 / 方案。

## 评估与指标

| 类别        | 指标 / 基准                                                                                                   |
| --------- | --------------------------------------------------------------------------------------------------------- |
| **开环规划**  | L2 误差、碰撞率、路线完成度（nuScenes / Waymo）；**批评其与闭环相关性弱**                                                          |
| **伪闭环**   | **NAVSIM PDMS（无责碰撞、可行驶区域、进度、TTC、舒适度）**                                                                    |
| **闭环仿真**  | **Bench2Drive、CARLA Leaderboard（驾驶得分 DS、路线完成 RC、违规惩罚）**、nuPlan CLS-R/NR、Waymax、**HUGSIM、Cosmos / 神经重建仿真** |
| **长尾与推理** | DriveLM-Bench、LingoQA、**DriveBench（VLM 可靠性）**、VLM 的幻觉 / 视觉依赖检验                                            |
| **真实路测**  | 接管里程（MPI）、每百万英里事故、舒适度、乘客体验；**监管统计（加州 DMV 脱离报告）**                                                          |
| **安全性**   | 违规（闯红灯、逆行）、反应性（鬼探头）、对抗鲁棒（对抗贴纸、传感器干扰），见 [对抗攻击与鲁棒性](1158_LM_Safety_Adversarial.md)                          |

表中两列：类别、指标 / 基准。

## 挑战与争议

1.  **长尾问题**：稀有场景（异形车辆、施工、手势指挥、极端天气）的覆盖——数据 / 仿真 / VLM 常识共同攻坚；
2.  **因果混淆与捷径学习**：模型可能只依据"自车状态"外推而非理解环境；
3.  **可验证的安全性**：端到端黑盒如何证明"足够安全"？统计证据需**数十亿英里**（RAND 估算）；"可证明 / 形式化安全 +
    神经规划"研究（RSS 责任敏感安全）；
4.  **VLM 的幻觉与延迟**：错误语义可能导致危险决策；因此多作辅助 / 解释，决策仍有安全层兜底，见
    [幻觉检测与缓解](1162_LM_Safety_Hallucination.md)；
5.  **法规与责任**：L3 / L4 的责任划分、数据留存、OTA 合规；各国准入（中国智能网联汽车准入与"L2
    级辅助驾驶"宣传规范、UNECE R157、美国 NHTSA 事故报告、欧盟 AI Act
    高风险）见 [合规与监管概览](1160_LM_Safety_Regulation.md)；
6.  **隐私**：车外 / 车内摄像头数据（人脸 / 车牌）脱敏，见
    [隐私与数据泄露](1165_LM_Safety_Privacy.md)；
7.  **路线之争**：纯视觉（Tesla）vs 多传感融合（Waymo、国内多数）；高精地图 vs 无图；端到端 vs
    模块化（国内多采用"端到端 + 规则兜底"）；
8.  **Robotaxi 规模化**：Waymo
    已在多城市商业运营（每周数十万次付费行程），百度萝卜快跑、小马智行、文远知行等在国内与海外扩张，Tesla
    Robotaxi 试点——**运营成本、远程协助、监管**是关键。

## 实践与研究建议

1.  **学习路径**：nuScenes + UniAD / VAD / DiffusionDrive 复现 → **NAVSIM /
    Bench2Drive 闭环评测** → VLM（DriveLM、OpenEMMA）；
2.  **评测要用闭环 / 伪闭环**，并报告长尾子集；
3.  VLM 作**慢系统**与**可解释层**，**快系统与安全监控器必须确定性、可验证**；
4.  数据闭环：corner case 挖掘 + 生成式增强（世界模型）+ 自动标注；
5.  量化 / 蒸馏以适配车端算力；
6.  安全合规设计：功能安全、SOTIF、网络安全（ISO 21434），日志与可追溯，见
    [可解释性与可追溯](1161_LM_Safety_Interpretability.md)。

## Reference

  - [Planning-oriented Autonomous Driving
    (UniAD)](https://arxiv.org/abs/2212.10156)
  - [EMMA: End-to-End Multimodal Model for Autonomous Driving
    (Waymo)](https://arxiv.org/abs/2410.23262)
  - [DriveVLM: The Convergence of Autonomous Driving and Large
    Vision-Language Models](https://arxiv.org/abs/2402.12289)
  - [DriveLM: Driving with Graph Visual Question
    Answering](https://arxiv.org/abs/2312.14150)
  - [GAIA-1: A Generative World Model for Autonomous
    Driving](https://arxiv.org/abs/2309.17080)
  - [End-to-end Autonomous Driving: Challenges and
    Frontiers](https://arxiv.org/abs/2306.16927)
  - [Bench2Drive](https://arxiv.org/abs/2406.03877) /
    [NAVSIM](https://arxiv.org/abs/2406.15349)
  - [DiffusionDrive](https://arxiv.org/abs/2411.15139)
