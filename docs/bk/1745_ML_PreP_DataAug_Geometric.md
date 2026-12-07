-----

| Title     | ML PreP DataAug Geometric                              |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-07T14:45:11Z`                                 |
| Updated @ | `2026-12-07T15:01:39Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1745) |

-----

# 基础数据增强：几何、色彩与标注同步变换

数据增强通过对训练图像施加随机变换，扩大数据多样性、提升泛化。基础增强包括几何变换和色彩/噪声扰动；检测、分割、关键点任务还需要对标注做同步变换。自动搜索增强策略见
[AutoAugment](0256_ML_PreP_DataAug_AutoAugment.md)。

## 几何增强

| 变换                       | 说明                   | 注意                                                                    |
| ------------------------ | -------------------- | --------------------------------------------------------------------- |
| 水平翻转                     | 左右镜像                 | 对文字、方向敏感任务（如 OCR、左右对称部件）不可用；姿态估计需交换左右关键点编号                            |
| 垂直翻转                     | 上下镜像                 | 仅适用于遥感、显微等无固定方向场景                                                     |
| 旋转                       | 小角度（±10–30°）或 90° 倍数 | 旋转后产生空白角，需要填充；检测框旋转后需重新计算外接框                                          |
| 随机裁剪 / RandomResizedCrop | 随机裁出一部分并缩放到固定大小      | 训练中最常用；裁剪可能裁掉目标，需要保证标注框保留足够的可见面积                                      |
| 缩放 / 平移                  | 随机尺度、位置偏移            | 增强尺度鲁棒性，见 [Resize](0347_Media_Image_Resize.md)                        |
| 仿射 / 透视                  | 剪切、透视扭曲              | 见 [Affine](0786_Media_Image_Affine.md)、[透视变换](0345_Media_Image_PT.md) |

表中列出常见几何增强及注意点；增强强度要与真实分布的变化范围匹配，不要产生现实中不可能出现的样本。

## 色彩与噪声增强

| 变换                    | 说明                                                                                                             |
| --------------------- | -------------------------------------------------------------------------------------------------------------- |
| 亮度 / 对比度 / 饱和度 / 色相抖动 | ColorJitter，增强光照与相机差异的鲁棒性，参数见 [Gamma](0783_Media_Image_Color_Gamma.md)、[色彩空间](0041_Media_Image_Color_Space.md) |
| 灰度化                   | 以一定概率转灰度，减少对颜色的依赖                                                                                              |
| 高斯模糊 / 运动模糊           | 模拟失焦与抖动                                                                                                        |
| 高斯 / 椒盐 / 泊松噪声        | 见 [噪声模型](1648_CV_Noise.md)；模拟传感器噪声                                                                             |
| JPEG 压缩               | 模拟传输压缩，见 [JPEG](1637_Media_Image_Compression_JPEG.md)                                                          |
| 随机擦除 / Cutout         | 随机遮挡一块区域，增强对遮挡的鲁棒性                                                                                             |

表中色彩增强不改变几何，因此标注无需变化。工业场景要谨慎：若颜色是判别缺陷的关键，不要用强色彩抖动。

## 对标注的同步变换

几何变换必须同步作用在标注上：

| 标注类型 | 同步规则                                                                      |
| ---- | ------------------------------------------------------------------------- |
| 分类标签 | 无需变化                                                                      |
| 检测框  | 用同一变换作用于框的四个顶点，取外接矩形；裁剪后截断到图像范围，丢弃面积过小或可见比例过低的框                           |
| 分割掩码 | 同一几何变换，插值用最近邻（不能用双线性，否则产生非法类别值，见 [插值](1640_Media_Image_Interpolation.md)） |
| 关键点  | 同变换作用于坐标；翻转需交换左右对称点；出界的点置为不可见                                             |
| 旋转框  | 变换后重新计算角度，见 [旋转框](1690_ML_Tasks_Image_Detection_OBB.md)                   |

表中是各标注的同步规则。以水平翻转为例，像素坐标框 $(x\_{min},x\_{max})$ 翻转后：

$$ x'*{min}=W-x*{max},\\qquad x'*{max}=W-x*{min} $$

其中 $W$ 为图像宽度；y 坐标不变。（YOLO 归一化格式则 $x\_c'=1-x\_c$。）

更一般的仿射变换 $\\mathbf p'=A\\mathbf p$ 作用于框的四个角点，再取新点集的外接框：

$$ x'\_{min}=\\min\_i x'*i,\\ x'*{max}=\\max\_i x'*i,\\
y'*{min}=\\min\_i y'*i,\\ y'*{max}=\\max\_i y'\_i $$

其中 $(x'\_i,y'\_i)$ 为变换后的第 $i$ 个角点。旋转时外接框会比真实目标大，旋转角越大框越松，可考虑使用旋转框或掩码。

## 工具库

使用支持“图像 + 标注联合变换”的库，避免手写出错：

``` python
import albumentations as A
tf = A.Compose([
    A.RandomResizedCrop(640, 640, scale=(0.5, 1.0)),
    A.HorizontalFlip(p=0.5),
    A.ColorJitter(0.2, 0.2, 0.2, 0.05, p=0.8),
    A.GaussNoise(p=0.2),
], bbox_params=A.BboxParams(format="coco", label_fields=["labels"], min_visibility=0.3))
out = tf(image=img, bboxes=boxes, labels=labels)
```

Albumentations（框、掩码、关键点）、`torchvision.transforms.v2`（同样支持
TVTensors：图像、框、掩码同步）、imgaug、Kornia（GPU 增强）。

## 使用原则

1.  增强应反映部署时可能出现的变化，而不是越强越好；
2.  验证集/测试集不做随机增强（只做缩放、归一化）；
3.  把增强后的样本可视化抽查，确认框、掩码仍然对齐；
4.  过强会使训练欠拟合，可以在最后若干 epoch 关闭强增强（如
    [Mosaic](1746_ML_PreP_DataAug_MixMosaic.md)）；
5.  增强带来的收益在小数据集上更明显；先从基础增强开始，再引入
    [Mixup/Mosaic](1746_ML_PreP_DataAug_MixMosaic.md) 与
    [合成数据](1747_ML_PreP_DataAug_Synthetic.md)。

## Reference

  - [Albumentations](https://albumentations.ai/docs/)
  - [torchvision transforms
    v2](https://pytorch.org/vision/stable/transforms.html)
  - [Shorten & Khoshgoftaar, A survey on Image Data Augmentation for
    Deep
    Learning](https://journalofbigdata.springeropen.com/articles/10.1186/s40537-019-0197-0)
