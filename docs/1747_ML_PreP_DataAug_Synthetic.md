---
Title | ML PreP DataAug Synthetic
-- | --
Created @ | `2026-12-07T14:45:20Z`
Updated @| `2026-12-07T15:01:48Z`
Labels | ``
Edit @| [here](https://github.com/junxnone/aiwiki/issues/1747)

---
# 合成数据、域随机化与域适应

真实数据昂贵、稀缺或存在隐私问题（缺陷、自动驾驶极端场景、医学、机器人抓取）。用渲染引擎或生成模型合成数据，并配合域随机化和域适应缩小“合成与真实”的差距（sim-to-real gap），已成为重要的数据来源。基础增强见 [基础数据增强](1745_ML_PreP_DataAug_Geometric.md)。

## 合成数据的优势与代价

| 优势 | 代价 |
|---|---|
| 标注免费且精确（框、掩码、深度、姿态、法向） | 合成与真实存在域差距，直接训练的模型在真实数据上会掉点 |
| 可以覆盖稀有、危险、难采集场景 | 需要建模与渲染的工程投入 |
| 可控变量（光照、姿态、背景），便于分析 | 逼真度与多样性之间需要权衡 |
| 无隐私问题 | 缺陷、纹理等真实细节难以完全还原 |

表中概括合成数据的取舍。

## 生成途径

| 途径 | 说明 | 代表 |
|---|---|---|
| 渲染引擎 | 用 3D 模型 + 光照 + 材质渲染，输出完美标注 | BlenderProc、NVIDIA Omniverse Replicator、Unity Perception、Unreal、Isaac Sim |
| 贴图合成（Copy-Paste） | 把抠出的目标粘贴到不同背景上 | Cut-Paste-Learn，见 [Mosaic/Copy-Paste](1746_ML_PreP_DataAug_MixMosaic.md) |
| 生成模型 | 用 GAN / 扩散模型生成图像，再用条件或预标注得到标签 | [缺陷图片生成](0403_x_DefectGen.md)、[异常缺陷生成](0517_ML_Tasks_Image_Anomaly_Synthesis.md)、[ControlNet](0407_paper_ControlNet.md) |
| 物理仿真 | 传感器级仿真（LiDAR、相机噪声） | CARLA、AirSim |

表中从渲染到生成模型。缺陷场景的常用做法：把缺陷纹理（真实切片或程序生成）融合到良品图像上，再用泊松融合、边缘平滑避免明显边界。

## 域差距

合成与真实的差距来源：外观（纹理、光照、噪声、传感器特性）、内容分布（物体组合、姿态分布）、标注风格。

## 域随机化

Tobin 等（2017）的思想：与其追求逼真，不如在仿真中大范围随机化无关因素，使真实世界被当作“又一个随机样本”。

```mermaid
flowchart LR
    A[3D 资产] --> R["随机化: 光照/材质/纹理/相机/背景/干扰物/噪声"]
    R --> S[渲染大量图像 + 标注]
    S --> T[训练模型]
    T --> E[在真实图像上评估]
```

图中：渲染时对非关键因素做大范围随机采样，让模型学会忽略它们，只关注任务相关特征，从而泛化到真实域。

随机化的因素：

- 光照：数量、位置、颜色、强度、HDRI 环境贴图；
- 物体：纹理、颜色、材质（反光、粗糙度）、尺寸与姿态；
- 背景：随机真实图片（COCO）或随机纹理，加入干扰物体（distractors）；
- 相机：焦距、位置、噪声、模糊、曝光，贴合真实相机参数；
- 后处理：叠加噪声、JPEG 压缩、颜色抖动，缩小传感器差距。

结构化域随机化（SDR）保持场景的合理结构（如车在路上）以保留任务相关的上下文。

## 域适应

有少量或无标注的真实数据时，让模型适应目标域：

| 类别 | 做法 |
|---|---|
| 图像级对齐 | 用 CycleGAN 等把合成图转成“真实风格”，保留标注 |
| 特征级对齐 | 对抗训练（DANN）使特征提取器无法区分域，或最小化 MMD 等域间距离 |
| 自训练 | 用源域模型对目标域无标注数据伪标注，高置信度样本加入训练，迭代 |
| 微调 | 在合成数据上预训练，再用少量真实数据微调（简单且往往最有效） |
| 测试时适应 | 推理时调整 BN 统计量等（TENT） |

表中从图像级到特征级再到自训练。DANN 的目标：

$$
\min_{F,C}\max_{D}\ \ \mathcal L_{cls}(C(F(x_s)),y_s)-\lambda\,\mathcal L_{dom}(D(F(x)),d)
$$

其中：

- $F$：特征提取器；$C$：任务分类/检测头；$D$：域判别器；$x_s,y_s$：源域（合成）图像与标签
- $\mathcal L_{dom}$：判别器区分样本来自源域还是目标域的损失，$d$ 为域标签；$\lambda$：权衡系数
- 通过梯度反转层使 $F$ 学到域不变特征：任务有用、域判别器分不出来

## 实践建议

1. **混合训练**：合成 + 真实混合比单独使用合成更好；真实数据即使很少也应加入；
2. **先小实验**：用少量合成数据 + 少量真实数据，评估合成对真实验证集的提升，再决定是否扩大规模；
3. **验证集必须是真实数据**，不能用合成验证，否则指标虚高；
4. **关注难样本**：用合成补足失败案例的类别（稀有缺陷、遮挡、极端光照）；
5. **逼真度与多样性**：先保证多样性（随机化），再逐步提升关键因素的逼真度（材质、反射）；
6. 生成模型合成缺陷时，检查标注（缺陷位置/掩码）是否与生成内容一致，避免“标签噪声”；
7. 记录合成数据的版本与参数，保证可复现。

适用场景：工业缺陷检测（见 [缺陷检测项目](1632_CV_Practice_Defect.md)）、机器人抓取与位姿估计（如 [FoundationPose](0549_paper_FoundationPose.md) 使用大规模合成数据训练）、自动驾驶。

## Reference

- [Tobin et al., Domain Randomization for Transferring Deep Neural Networks from Simulation to the Real World](https://arxiv.org/abs/1703.06907)
- [Ganin et al., Domain-Adversarial Training of Neural Networks](https://arxiv.org/abs/1505.07818)
- [Denninger et al., BlenderProc](https://arxiv.org/abs/1911.01911)
- [Nikolenko, Synthetic Data for Deep Learning](https://arxiv.org/abs/1909.11512)


