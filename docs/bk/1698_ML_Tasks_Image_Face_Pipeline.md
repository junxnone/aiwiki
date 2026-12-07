-----

| Title     | ML Tasks Image Face Pipeline                           |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-07T14:27:56Z`                                 |
| Updated @ | `2026-12-07T14:58:28Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1698) |

-----

# 人脸识别流程

人脸识别系统由人脸检测、关键点与对齐、特征提取、比对四步组成，每一步都会影响最终精度。特征提取的损失函数见
[ArcFace](0807_ML_Tasks_Image_Retrieval_ArcFace.md)，数据集见
[人脸数据集](0238_Datasets_Image2D_Face.md)。

## 整体流程

``` mermaid
flowchart LR
    I[图像] --> D["检测: MTCNN / RetinaFace"]
    D --> K["5 点关键点"]
    K --> A["相似变换对齐 112x112"]
    A --> F["特征提取 (ArcFace) 512 维"]
    F --> M["与库比对: 余弦相似度"]
    M --> T{">= 阈值?"}
    T -- 是 --> Y[同一人]
    T -- 否 --> N[不同人]
```

图中：图像依次经过检测、关键点定位、对齐、特征提取，得到的特征向量与库中特征比较，超过阈值判定为同一人。

## 人脸检测

| 方法          | 特点                                                 |
| ----------- | -------------------------------------------------- |
| MTCNN       | 三级级联（P-Net、R-Net、O-Net），同时输出框和 5 个关键点；对小脸召回一般，速度较慢 |
| RetinaFace  | 单阶段，基于 FPN 与上下文模块，输出框、5 点关键点（并可选 3D 稠密点），精度高，当前常用  |
| SCRFD、YuNet | 轻量、速度快，适合边缘设备                                      |

表中是常见检测器。检测器原理类似
[RetinaNet](0804_ML_Tasks_Image_Detection_RetinaNet.md)，只是增加了关键点回归。

## 人脸对齐

识别模型在统一姿态的人脸上训练，需要把检测到的人脸对齐到标准模板：用检测得到的 5 个关键点（双眼、鼻尖、两嘴角）与标准模板点估计相似变换（旋转
+ 缩放 + 平移，4 自由度），再做仿射变换到 112×112：

$$ \\min\_{s,R,t}\\ \\sum\_{i=1}^{5}\\left\\lVert s R
p\_i+t-p\_i^{\\text{tpl}}\\right\\rVert^2 $$

其中：

  - $p\_i$：检测到的第 $i$ 个关键点；$p\_i^{\\text{tpl}}$：标准模板中对应点
  - $s,R,t$：缩放、旋转、平移；用 Umeyama 方法有闭式解

对应仿射变换见 [Affine 仿射变换](0786_Media_Image_Affine.md)，OpenCV 中用
`cv2.estimateAffinePartial2D` 求得，再用 `cv2.warpAffine`
变换。使用相似变换（而非完整仿射）可避免脸被拉伸变形。

## 特征提取与比对

  - 网络：IResNet / MobileFaceNet 等，用 ArcFace 等角度间隔损失训练，输出 512 维特征并 L2 归一化。
  - 比对：余弦相似度 $\\cos\\theta=\\hat f\_1\\cdot\\hat f\_2$，值越大越相似。
  - 1:1 验证：两张脸是否同一人；1:N 识别：在库中检索最相似者，大库用 [FAISS](1697_Tools_FAISS.md)
    加速。
  - 活体检测、质量评估（模糊、遮挡、姿态）通常加在检测之后、识别之前。

## 阈值选择与 ROC

比对得到的是相似度分数，需要阈值决定“是否同一人”。两类错误：

  - 误接受率 FAR（False Accept Rate）：把不同人判成同一人。
  - 误拒绝率 FRR（False Reject Rate）：把同一人判成不同人。

$$ \\mathrm{FAR}(t)=\\frac{\#{\\text{不同人对且 }s\\ge
t}}{\#{\\text{不同人对}}},\\qquad
\\mathrm{TAR}(t)=\\frac{\#{\\text{同一人对且 }s\\ge t}}{\#{\\text{同一人对}}}
$$

其中：

  - $s$：一对样本的相似度分数；$t$：阈值
  - $\\mathrm{TAR}=1-\\mathrm{FRR}$：正确接受率

阈值升高：FAR 降低、TAR 也降低。把不同 $t$ 下的 (FAR, TAR) 画成 ROC 曲线。

选择方法：

1.  先由业务确定可接受的 FAR（门禁 $10^{-4}$–$10^{-5}$，支付更低），再取对应阈值，报告该 FAR 下的 TAR（如
    TAR@FAR=1e-4）。
2.  等错误率 EER（FAR=FRR 处）可用来快速比较模型，但不用于实际部署。
3.  阈值在验证集上选，并在与现场相似的数据上复核；光照、人种、年龄、佩戴口罩会改变分数分布。

评测基准：LFW（简单）、IJB-C（更真实，报告 TAR@FAR）、MegaFace。

## Reference

  - [Zhang et al., Joint Face Detection and Alignment using Multi-task
    Cascaded Convolutional Networks](https://arxiv.org/abs/1604.02878)
  - [Deng et al., RetinaFace](https://arxiv.org/abs/1905.00641)
  - [Deng et al., ArcFace](https://arxiv.org/abs/1801.07698)
  - [InsightFace](https://github.com/deepinsight/insightface)
