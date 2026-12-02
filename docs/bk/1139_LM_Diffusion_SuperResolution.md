-----

| Title     | LM Diffusion SuperResolution                           |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-02T12:26:24Z`                                 |
| Updated @ | `2026-12-02T12:26:24Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1139) |

-----

# 图像超分与修复

**图像超分辨率（SR）**把低分辨率图放大并恢复细节；**图像修复（Restoration）**去除噪声、模糊、压缩伪影、划痕，甚至修复老照片
/ 人脸。扩散模型把"恢复"推向了**生成式恢复（Generative
Restoration）**：不仅复原，还**合理地"想象"丢失的细节**。属于
[LM RoadMap](0858_LM_RoadMap.md)，基础见 [VAE 与 Latent
压缩](1136_LM_Diffusion_VAE.md)。

## 任务谱系

| 任务                         | 说明                                                                |
| -------------------------- | ----------------------------------------------------------------- |
| **单图超分（SISR）**             | ×2 / ×4 / ×8 放大，经典任务                                              |
| **盲超分 / 真实世界超分（Real-ISR）** | 退化未知且复杂（噪声 + 模糊 + 压缩 + 下采样混合）                                     |
| **去噪 / 去模糊 / 去 JPEG 伪影**   | 恢复清晰                                                              |
| **人脸修复**                   | 对模糊 / 低质人脸重建（身份保持）                                                |
| **老照片修复 / 上色 / 划痕去除**      | 综合修复                                                              |
| **视频超分 / 插帧 / 增强**         | 时间一致性                                                             |
| **Inpainting / 去水印 / 去物体** | 生成式填充，见 [图像编辑 InstructPix2Pix](1138_LM_Diffusion_ImageEditing.md) |
| **HDR / 低光增强 / 去雾 / 去雨**   | 专项恢复                                                              |
| **文档 / 文字图像超分**            | OCR 前处理，见 [文档与 OCR 理解](1123_LM_VLM_DocumentOCR.md)                |

表中两列：任务、说明。

## 方法演进

``` mermaid
flowchart LR
    A["插值：双线性 / 双三次"] --> B["CNN 回归：SRCNN / EDSR / RCAN（PSNR 高、偏模糊）"] --> C["GAN：SRGAN / ESRGAN / Real-ESRGAN（锐利但可能有伪纹理）"] --> D["Transformer：SwinIR / HAT"] --> E["扩散模型：SR3 / StableSR / SUPIR / DiffBIR / SeeSR / OSEDiff"] --> F["一步 / 少步与 DiT：OSEDiff / PiSA-SR / FLUX-based SR"]
```

图中：从"保真但模糊"的回归，到"锐利但可能失真"的 GAN，再到"生成式、细节丰富"的扩散，最近趋势是**一步 / 少步**以加速。

### 感知—失真权衡

PSNR 高 ≠ 视觉好：像素回归（最小化
MSE）会给出**平均化的模糊解**；生成式方法追求**感知质量**，可能与真值有细节差异（"幻觉"）。

$$ \\text{PSNR}=10\\log\_{10}\\frac{\\text{MAX}^2}{\\text{MSE}} $$

其中：MAX 是像素最大值（8 bit 为 255）；MSE 是均方误差。PSNR / SSIM 衡量**保真**；LPIPS / FID /
NIQE / MUSIQ / CLIPIQA 衡量**感知质量**——两者存在 trade-off，选指标要对应需求。

## 主流方案

| 模型                                                                                             | 类型          | 特点                                                                           |
| ---------------------------------------------------------------------------------------------- | ----------- | ---------------------------------------------------------------------------- |
| **Real-ESRGAN**                                                                                | GAN         | **最流行的实用方案**：合成复杂退化训练，快、稳；有动漫专用版本（RealESRGAN\_x4plus\_anime）；易出现"油画感 / 过度平滑" |
| **SwinIR / HAT / DAT**                                                                         | Transformer | 经典 SR SOTA（PSNR 取向），较慢                                                       |
| **GFPGAN / CodeFormer / RestoreFormer**                                                        | 人脸修复        | 人脸先验 + 身份保持；CodeFormer 有保真—质量旋钮                                              |
| **SUPIR**                                                                                      | SDXL + 大规模  | 生成式恢复，**质量极高**，可用文本引导，显存与耗时大                                                 |
| **StableSR / DiffBIR / SeeSR / CCSR / PASD**                                                   | 扩散          | 基于 SD 先验 + 退化条件，细节丰富                                                         |
| **OSEDiff / PiSA-SR / TSD-SR / S3Diff**                                                        | **一步扩散**    | 蒸馏为单步，速度接近 GAN，质量接近多步扩散                                                      |
| **SD x4 Upscaler / SD Latent Upscaler**                                                        | 官方放大        | 图生图式放大                                                                       |
| **Tile ControlNet + 高分辨率重绘（Ultimate SD Upscale）**                                              | 工作流         | 分块放大 + 重绘增加细节（社区常用），见 [ControlNet](1129_LM_Diffusion_ControlNet.md)          |
| **Topaz / Magnific / Krea / Clarity Upscaler**                                                 | 商业 / 服务     | 创意放大（可大幅"添加细节"）                                                              |
| **视频：Real-ESRGAN-video / BasicVSR++ / VRT / SeedVR / STAR / Upscale-A-Video / Topaz Video AI** | 视频超分        | 时间一致性                                                                        |

表中三列：模型、类型、特点。

## 扩散做超分的原理

以低分辨率图 $y$ 为**条件**，在高分辨率图 $x$ 上做条件扩散：

$$ p\_\\theta(x\_{t-1}\\mid x\_t,y)\\quad\\text{（条件扩散）} $$

其中：$y$ 是低质量输入（可经编码器 / ControlNet / 通道拼接注入）；$x\_t$ 是含噪的高质量图。常见做法：

1.  **SR3 / 通道拼接**：把上采样后的 $y$ 与 $x\_t$ 拼接作为输入，端到端训练；
2.  **复用预训练文生图模型的先验**（StableSR、DiffBIR、SUPIR）：冻结或轻调 SD / SDXL，通过**退化编码器
    / 适配器 / ControlNet**注入 $y$，借助大模型对纹理的强先验；
3.  **保真控制**：时间步感知特征融合、**CFW（可控特征包装）**、颜色校正（AdaIN / 小波），避免颜色漂移；
4.  **分块（Tiled）处理**大图：重叠分块 + 融合，避免 OOM 与接缝；
5.  **一步化**：对多步扩散做**变分得分蒸馏（VSD）/ 对抗蒸馏**得到单步模型（OSEDiff 等）。

## 使用与工程

``` python
# Real-ESRGAN（快速实用）
from realesrgan import RealESRGANer
from basicsr.archs.rrdbnet_arch import RRDBNet
model = RRDBNet(num_in_ch=3, num_out_ch=3, num_feat=64, num_block=23, num_grow_ch=32, scale=4)
up = RealESRGANer(scale=4, model_path="RealESRGAN_x4plus.pth", model=model, tile=400, half=True)
out, _ = up.enhance(img_bgr, outscale=4)                   # tile 分块防显存溢出
```

要点：

1.  **场景选择**：
      - 追求**忠实 / 批量 / 速度**（电商图、扫描件）：Real-ESRGAN / 一步扩散；
      - 追求**最大感知质量 / 创意细节**（老照片、AI 图放大）：SUPIR / SeeSR / Magnific 式；
      - **人脸**：GFPGAN / CodeFormer（可调保真度）；
2.  **保真 vs
    创造**：生成式超分可能**改变细节**（皮肤纹理、文字、车牌）——对证件、医学、遥感、证据类图像**不应使用**，或明确标注；
3.  **文字与小细节**：易被"幻觉"成错误字符，需 OCR 验证；
4.  **分块与显存**：大图 tile + overlap（常 64 px）+ 羽化融合；
5.  **颜色校正**：扩散超分常有色偏，后接颜色匹配；
6.  **预处理**：先去噪 / 去压缩伪影再放大效果更好；
7.  **分辨率目标**：×2 通常稳定，×4 以上容易出伪纹理，可分两步 ×2；
8.  **两阶段工作流**（生成式）：低分辨率生成 → img2img / Tile 放大 + 低强度重绘（0.2–0.4）→ 后处理；
9.  **视频**：逐帧处理会闪烁，需时间一致性模型或光流约束，见 [视频生成
    Sora](1131_LM_Diffusion_VideoGeneration.md)；
10. **成本**：批处理服务按图计费，GPU 并发与排队，见
    [长任务与异步队列](1062_LM_Deploy_AsyncQueue.md)。

## 评估

| 类型           | 指标                                                                        |
| ------------ | ------------------------------------------------------------------------- |
| **全参考（有真值）** | PSNR、SSIM、**LPIPS**、DISTS                                                 |
| **无参考感知质量**  | NIQE、BRISQUE、**MUSIQ、MANIQA、CLIPIQA**                                     |
| **分布**       | FID（对真实退化数据集）                                                             |
| **人脸**       | 身份相似度（ArcFace 余弦）、LMD                                                     |
| **人评**       | 偏好盲测（MOS）                                                                 |
| **数据集**      | DIV2K、Flickr2K、RealSR、DRealSR、**RealLQ250**（真实退化）、Set5/Set14/Urban100（经典） |

表中两列：类型、指标。**报告要同时给出保真与感知指标**，并做人评。

## 伦理与风险

  - **"增强"可能制造不存在的细节**：用于司法 / 医学 / 监控时会误导（如把模糊人脸"还原"成另一个人）；
  - **深度伪造辅助**：高清化 / 人脸修复被滥用，见 [生成内容检测](1144_LM_AIGC_Detection.md)；
  - **版权 / 水印去除**：去水印功能的合规风险，见
    [版权与合规](1168_LM_Safety_Copyright.md)、[水印与生成内容检测](1167_LM_Safety_Watermark.md)；
  - 标注"AI 增强"，保留原图。

## Reference

  - [Real-ESRGAN](https://arxiv.org/abs/2107.10833)
  - [SwinIR](https://arxiv.org/abs/2108.10257)
  - [SUPIR: Scaling Up to Excellence](https://arxiv.org/abs/2401.13627)
  - [DiffBIR](https://arxiv.org/abs/2308.15070) /
    [StableSR](https://arxiv.org/abs/2305.07015)
  - [OSEDiff: One-Step Effective Diffusion Network for Real-World Image
    Super-Resolution](https://arxiv.org/abs/2406.08177)
  - [CodeFormer](https://arxiv.org/abs/2206.11253)
  - [The Perception-Distortion
    Tradeoff](https://arxiv.org/abs/1711.06077)
