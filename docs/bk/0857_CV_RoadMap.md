-----

| Title     | CV RoadMap                                            |
| --------- | ----------------------------------------------------- |
| Created @ | `2026-11-30T06:37:44Z`                                |
| Updated @ | `2026-12-08T04:48:40Z`                                |
| Labels    | \`\`                                                  |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/857) |

-----

# [CV RoadMap](https://junxnone.github.io/jstools/mdfishbone/?md=https://junxnone.github.io/aiwiki/0857_CV_RoadMap.md&base=https://junxnone.github.io/aiwiki/%23)

## 1 入门与全局

  - 总览
      - [x] [CV 计算机视觉](/0371_CV)
      - [x] [CV Tools](/0063_CV_Tools)
      - [x] [Image Tasks 总览](/0420_ML_Tasks_Image)
      - [x] [视觉任务对照与选型](/1628_ML_Tasks_Image_TaskTable)
  - 技术演进史
      - [x] [CV 技术演进史](/1629_CV_History)
  - 实践项目
      - [x] [入门项目 手写数字与猫狗分类](/1630_CV_Practice_Classification)
      - [x] [进阶项目 目标检测落地](/1631_CV_Practice_Detection)
      - [x] [工业项目 缺陷检测](/1632_CV_Practice_Defect)
      - [x] [论文复现与消融实验方法](/1633_CV_Practice_Reproduce)
  - 数学与信号基础
      - [x] [采样定理](https://junxnone.github.io/math/#/0103_信号与傅里叶变换_采样定理)
      - [x] [滤波器](https://junxnone.github.io/math/#/0104_信号与傅里叶变换_滤波器)
      - [x]
        [刚体变换与齐次坐标](https://junxnone.github.io/math/#/0136_线性代数_线性变换_刚体变换与齐次坐标)
      - [x] [Math
        RoadMap](https://junxnone.github.io/math/#/0161_RoadMap)
      - [x] [卷积与互相关 可分离性](/1634_CV_Math_Convolution)
      - [x] [二维 DFT 与频域滤波](/1635_CV_Math_DFT2D)
      - [x] [齐次坐标与射影变换 消失点](/1636_CV_Math_Projective)

## 2 图像基础

  - 图像表示
      - [x] [Media 总览](/0417_Media)
      - [x] [2D 图像](/0035_Media_Image_2DImage)
      - [x] [Image Format](/0782_Media_Image_Format)
      - [x] [直方图](/0342_Media_Image_Histogram)
  - 图像压缩
      - [x] [JPEG DCT 量化与压缩伪影](/1637_Media_Image_Compression_JPEG)
      - [x] [PNG 无损压缩与滤波](/1638_Media_Image_Compression_PNG)
  - 动态范围
      - [x] [位深 动态范围与 HDR](/1639_Media_Image_HDR)
  - 色彩
      - [x] [Color 总览](/0126_Media_Image_Color)
      - [x] [色彩模型](/0125_Media_Image_Color_Model)
      - [x] [YUV](/0121_Media_Image_Color_Model_YUV)
      - [x] [色彩空间](/0041_Media_Image_Color_Space)
      - [x] [色彩空间转换](/0120_Media_Image_Color_Space_Transform)
      - [x] [Gamma](/0783_Media_Image_Color_Gamma)
      - [x] [色域](/0124_Media_Image_Color_Gamut)
  - 几何变换与重采样
      - [x] [Resize](/0347_Media_Image_Resize)
      - [x] [最近邻插值](/0397_CV_NearestNeighborInterpolation)
      - [x] [Affine 仿射变换](/0786_Media_Image_Affine)
      - [x] [透视变换](/0345_Media_Image_PT)
      - [x] [双线性 双三次与抗混叠](/1640_Media_Image_Interpolation)
      - [x] [高斯金字塔与拉普拉斯金字塔](/1641_Media_Image_Pyramid)

## 3 成像与相机

  - 成像系统
      - [x] [Camera 总览](/0107_Media_Image_Camera)
      - [x] [Sensor](/0788_Media_Image_Camera_Sensor)
      - [x] [Exposure](/0789_Media_Image_Camera_Exposure)
      - [x] [Bayer](/0784_Media_Image_Bayer)
      - [x] [ISP](/0785_Media_Image_ISP)
      - [x] [像素格式](/0119_Media_Image_Camera_PixelFormat)
      - [x] [镜头：焦距 视场 景深 分辨率 远心](/1642_Media_Image_Camera_Lens)
      - [x] [光源类型 照明方式与频闪](/1643_Media_Image_Camera_Lighting)
  - 工业相机
      - [x] [GenICam](/0106_Media_Image_Camera_GenICam)
      - [x] [Aravis](/0108_Media_Image_Camera_GenICam_Aravis)
      - [x] [低延迟](/0037_Media_Image_Camera_LowLatency)
      - [x] [定拍 vs 飞拍](/0038_Media_Image_Camera_定拍飞拍)
  - 相机模型与标定
      - [x] [Calibration 标定](/0787_Media_Image_Camera_Calibration)
      - [x] [相机内参](/0547_Media_Image_Camera_相机内参)
      - [x] [相机坐标系](/0548_Media_Image_Camera_相机坐标系)
      - [x] [畸变模型 去畸变与鱼眼](/1644_Media_Image_Camera_Distortion)
      - [x] [手眼标定 eye-in-hand 与 AX=XB](/1645_Media_Image_Camera_HandEye)
      - [x] [标定精度评估](/1646_Media_Image_Camera_Calibration_Accuracy)

## 4 传统图像处理

  - 点运算与增强
      - [x] [二值化](/0099_CV_BIN)
      - [x] [直方图均衡](/0100_CV_HE)
      - [x] [CLAHE](/0341_OpenCV_CLAHE)
      - [x] [Gamma 校正](/0783_Media_Image_Color_Gamma)
      - [x] [对比度拉伸 自动曝光与白平衡](/1647_CV_Enhance_Contrast)
  - 空间滤波
      - [x] [Image Filtering](/0363_OpenCV_IP_Filter)
      - [x] [GaussianBlur](/0320_OpenCV_IP_Filter_GaussianBlur)
      - [x] [双边滤波](/0317_OpenCV_IP_Filter_bilateralFilter)
      - [x] [medianBlur](/0442_OpenCV_IP_Filter_medianBlur)
      - [x] [Sobel](/0443_OpenCV_IP_Filter_Sobel)
      - [x] [常见噪声模型](/1648_CV_Noise)
      - [x] [非局部均值 NLM 与 BM3D](/1649_CV_Denoise_NLMBM3D)
  - 形态学与轮廓
      - [x] [膨胀腐蚀](/0344_OpenCV_IP_Filter_morphology)
      - [x] [distanceTransform](/0346_OpenCV_IP_misc_distanceTransform)
      - [x] [Contours](/0343_OpenCV_IP_shape_Contours)
      - [x] [连通域标记 统计与过滤](/1650_CV_ConnectedComponents)
  - 边缘
      - [x] [边缘](/0065_CV_Edge)
      - [x] [Canny](/0101_CV_Edge_Canny)
      - [x] [结构张量](/0070_CV_StructureTensor)
  - 频域
      - [x] [频域滤波：低通 高通 带阻与陷波](/1651_CV_FrequencyFilter)
      - [x] [小波分解与去噪](/1652_CV_Wavelet)

## 5 特征与传统视觉任务

  - 局部特征
      - [x] [图像特征](/0064_CV_Feature)
      - [x] [Moravec Corner](/0066_CV_Feature_Moravec)
      - [x] [Harris Corner](/0067_CV_Feature_Harris)
      - [x] [Blob Detection](/0068_CV_Blob)
      - [x] [SIFT](/0069_CV_Feature_SIFT)
      - [x] [FAST BRIEF 与 ORB](/1654_CV_Feature_ORB)
      - [x] [SURF](/1653_CV_Feature_SURF)
      - [x] [HOG 特征与行人检测](/1655_CV_Feature_HOG)
  - 匹配与几何
      - [x] [BRISK 特征匹配](/0348_OpenCV_Brisk)
      - [x] [模板匹配](/0433_OpenCV_IP_MatchTemplate)
      - [x] [霍夫变换](/0071_CV_HoughTransform)
      - [x] [特征匹配：暴力匹配与 ratio test](/1656_CV_Matching)
      - [x] [FLANN](/0122_ML_NNS_KDTree_FLANN)
      - [x] [RANSAC 估计单应性与分解](/1657_CV_Geometry_Homography)
      - [x] [对极几何：本质矩阵 基础矩阵 八点法 三角化](/1658_CV_Geometry_Epipolar)
      - [x] [图像拼接：配准 曝光补偿与融合](/1659_CV_Stitching)
  - 运动分析
      - [x] [光流](/0559_CV_OpticalFlow)
      - [x] [运动侦测](/0243_ML_Tasks_MD)
      - [x] [帧差法与背景建模 MOG2](/1660_CV_Motion_Background)
      - [x] [相关滤波跟踪 KCF CSRT 与 OTB](/1661_CV_Tracking_Correlation)
  - 传统分割与识别
      - [x] [传统图像分割](/0158_CV_TIS)
      - [x] [传统 OCR](/0199_CV_TOCR)
      - [x] [分水岭算法](/1662_CV_Segmentation_Watershed)
      - [x] [GrabCut 与图割](/1663_CV_Segmentation_GrabCut)
      - [x] [视觉词袋 BoW 与分类流程](/1664_CV_BoW)

## 6 OpenCV 实战

  - 基础
      - [x] [OpenCV](/0105_OpenCV)
      - [x] [读写总览](/0426_OpenCV_IO)
      - [x] [Image](/0361_OpenCV_IO_Image)
      - [x] [Mat](/0473_OpenCV_IO_Mat)
      - [x] [Video](/0352_OpenCV_IO_Video)
      - [x] [RTSP Camera](/0351_OpenCV_IO_RTSPCamera)
      - [x] [Core 总览](/0425_OpenCV_Core)
      - [x] [OpenCV.js](/0339_OpenCV_js)
      - [x] [Debug OpenCV](/0434_OpenCV_Debug)
  - 模块
      - [x] [Image Processing 总览](/0316_OpenCV_IP)
      - [x] [UseCase 总览](/0362_OpenCV_UC)
      - [x] [Mat 与 ndarray 以及 BGR 与 RGB](/1665_OpenCV_Python_NumPy)
  - 性能优化
      - [x] [CPU Optimizations](/0438_OpenCV_CPUOpt)
      - [x] [HAL Universal Intrinsics](/0435_OpenCV_HAL)
      - [x] [OpenCV with IPP](/0430_OpenCV_IPP)
      - [x] [OpenCV with OpenCL](/0432_OpenCV_OpenCL)
      - [x] [TAPI](/0436_OpenCV_TAPI)
      - [x] [parallel\_for\_](/0437_OpenCV_ParallelFor)
      - [x] [G-API](/0439_OpenCV_GAPI)
      - [x] [Performance Test](/0431_OpenCV_PerfTest)

## 7 视觉深度学习基础

  - CNN 基础
      - [x] [Convolution](/0009_ML_Op_Convolution)
      - [x] [Pooling](/0268_ML_Op_Pooling)
      - [x] [Global Average Pooling](/0267_ML_Op_Pooling_GAP)
      - [x] [BatchNorm](/0614_ML_Op_Norm_BatchNorm)
      - [x] [感受野与有效感受野](/1666_ML_Op_Convolution_ReceptiveField)
      - [x] [空洞卷积](/1667_ML_Op_Convolution_Dilated)
      - [x] [深度可分离卷积](/1668_ML_Op_Convolution_Depthwise)
      - [x] [转置卷积与上采样](/1669_ML_Op_Convolution_Transposed)
      - [x] [可变形卷积](/1670_ML_Op_Convolution_Deformable)
  - 经典 CNN
      - [x] [分类网络总览](/0061_ML_Tasks_Image_Classification)
      - [x] [分类网络 History](/0166_ML_Tasks_Image_Classification_History)
      - [x] [LeNet](/0024_ML_Tasks_Image_Classification_LeNet)
      - [x] [AlexNet](/0027_ML_Tasks_Image_Classification_AlexNet)
      - [x] [VGGNet](/0146_ML_Tasks_Image_Classification_VGGNet)
      - [x] [Inception](/0049_ML_Tasks_Image_Classification_Inception)
      - [x] [ResNet](/0051_ML_Tasks_Image_Classification_ResNet)
      - [x] [DenseNet](/0799_ML_Tasks_Image_Classification_DenseNet)
      - [x] [SENet](/0800_ML_Tasks_Image_Classification_SENet)
      - [x]
        [EfficientNet](/0801_ML_Tasks_Image_Classification_EfficientNet)
      - [x] [ConvNeXt
        设计演进](/1671_ML_Tasks_Image_Classification_ConvNeXt)
  - 轻量网络
      - [x] [MobileNet](/0045_ML_Tasks_Image_Classification_MobileNet)
      - [x] [Xception](/0050_ML_Tasks_Image_Classification_Xception)
      - [x] [CSPNet](/0385_paper_CSPNet)
      - [x] [分组卷积与通道混洗](/1672_ML_Op_Convolution_Group)
      - [x] [Ghost 模块](/1673_ML_Tasks_Image_Classification_GhostNet)
  - Vision Transformer
      - [x] [Vision Transformer 总览](/0226_ML_Transformer_Vision)
      - [x] [ViT](/0223_ML_Transformer_ViT)
      - [x] [DeiT](/0253_ML_Transformer_DeiT)
      - [x] [T2T-ViT](/0227_ML_Transformer_T2TViT)
      - [x] [Swin 窗口注意力与层级特征](/1674_ML_Transformer_Swin)
      - [x] [状态空间模型用于视觉](/1675_ML_Tasks_Image_Vision_Mamba)
  - 训练与迁移
      - [x] [损失函数](/0281_ML_Arch_Func_LossFunction)
      - [x] [数据增强 AutoAugment](/0256_ML_PreP_DataAug_AutoAugment)
      - [x] [迁移学习与微调](/1676_ML_Transfer_Finetune)
      - [x] [对比学习 SimCLR 与 MoCo](/1677_ML_SSL_Contrastive)
      - [x] [MAE 掩码自编码器](/1678_ML_SSL_MAE)
      - [x] [DINO 与 DINOv2 自监督](/1679_ML_SSL_DINOv2)
      - [x] [timm 与 torchvision 模型库](/1680_Tools_timm)

## 8 目标检测

  - 两阶段
      - [x] [检测总览](/0152_ML_Tasks_Image_Detection)
      - [x] [RCNN](/0057_ML_Tasks_Image_Detection_RCNN)
      - [x] [Fast RCNN](/0058_ML_Tasks_Image_Detection_FastRCNN)
      - [x] [Faster RCNN](/0059_ML_Tasks_Image_Detection_FasterRCNN)
      - [x] [RCNN 系列对比](/0060_ML_Tasks_Image_Detection_RCNNs)
      - [x] [FPN](/0803_ML_Tasks_Image_Detection_FPN)
  - 单阶段
      - [x] [SSD](/0802_ML_Tasks_Image_Detection_SSD)
      - [x] [RetinaNet](/0804_ML_Tasks_Image_Detection_RetinaNet)
      - [x] [YOLO 系列](/0053_ML_Tasks_Image_Detection_YOLO)
      - [x] [YOLO V1](/0054_ML_Tasks_Image_Detection_YOLO_V1)
      - [x] [YOLO V2](/0055_ML_Tasks_Image_Detection_YOLO_V2)
      - [x] [YOLO V3](/0056_ML_Tasks_Image_Detection_YOLO_V3)
      - [x] [YOLO V5](/0379_ML_Tasks_Image_Detection_YOLO_V5)
      - [x] [YOLO tiny](/0052_ML_Tasks_Image_Detection_YOLO_tiny)
      - [x] [Ultralytics 训练流程与数据格式](/1681_Tools_Ultralytics)
      - [x] [解耦头与 Anchor-Free](/1682_ML_Tasks_Image_Detection_Decoupled)
      - [x] [YOLOv9 与 YOLOv10
        差异](/1683_ML_Tasks_Image_Detection_YOLO_V9V10)
      - [x] [YOLO11 与 NMS-free](/1684_ML_Tasks_Image_Detection_YOLO_V11)
  - Anchor-Free 与 DETR
      - [x] [FCOS](/1685_ML_Tasks_Image_Detection_FCOS)
      - [x] [CenterNet](/1686_ML_Tasks_Image_Detection_CenterNet)
      - [x] [DETR](/0165_paper_DETR)
      - [x] [Deformable DETR](/0484_paper_DeformableDETR)
      - [x] [DINO](/0483_paper_DINO)
      - [x] [RT-DETR 实时 DETR](/1687_ML_Tasks_Image_Detection_RTDETR)
  - 开放词汇检测
      - [x] [GLIP](/0463_LM_VLM_GLIP)
      - [x] [Grounding DINO](/0464_paper_GroundingDINO)
      - [x] [YOLO-World](/0465_paper_YOLOWorld)
      - [x] [OWL-ViT 开放词汇检测](/1688_ML_Tasks_Image_Detection_OWLViT)
  - 检测要素
      - [x] [检测 Loss](/0805_ML_Tasks_Image_Detection_Loss)
      - [x] [BBox Format](/0488_Datasets_Image2D_Detection_BBox)
      - [x] [IoU](/0383_ML_Metrics_Detection_IoU)
      - [x] [GIoU](/0232_ML_Metrics_Detection_GIoU)
      - [x] [小目标检测：SAHI 切片
        多尺度与特征金字塔](/1689_ML_Tasks_Image_Detection_SAHI)
      - [x] [旋转框检测：表示与旋转 IoU](/1690_ML_Tasks_Image_Detection_OBB)
      - [x] [Anchor 设计与聚类](/1691_ML_Tasks_Image_Detection_Anchor)
      - [x] [NMS Soft-NMS 与 WBF](/1692_ML_Tasks_Image_Detection_NMS)

## 9 图像分割

  - 语义分割
      - [x] [分割总览](/0159_ML_Tasks_Image_Segmentation)
      - [x] [FCN](/0160_ML_Tasks_Image_Segmentation_FCN)
      - [x] [UNet](/0161_ML_Tasks_Image_Segmentation_UNet)
      - [x] [Deeplab](/0162_ML_Tasks_Image_Segmentation_Deeplab)
      - [x] [PSPNet](/0806_ML_Tasks_Image_Segmentation_PSPNet)
      - [x] [Dice Loss](/0283_ML_Arch_Func_LossFunction_DiceLoss)
  - 实例分割
      - [x] [实例分割](/0167_ML_Tasks_Image_Segmentation_Instance)
      - [x] [MaskRCNN](/0163_ML_Tasks_Image_Segmentation_MaskRCNN)
      - [x] [Mask Scoring
        RCNN](/0164_ML_Tasks_Image_Segmentation_MSRCNN)
      - [x] [IS-Net](/0734_paper_ISNet)
      - [x] [Mask2Former
        与全景分割](/1693_ML_Tasks_Image_Segmentation_Mask2Former)
      - [x] [全景分割 PQ 指标](/0713_ML_Metrics_Segmentation_PQ)
  - 基础模型
      - [x] [SAM](/0414_LM_VLM_SAM)
      - [x] [SAM 2 视频分割与记忆机制](/1694_ML_Tasks_Image_Segmentation_SAM2)
      - [x] [图像抠图：Trimap 与无 Trimap](/1695_ML_Tasks_Image_Matting)
  - 评估
      - [x] [分割指标](/0231_ML_Metrics_Segmentation)

## 10 识别 检索与人脸

  - 图像检索
      - [x] [检索总览](/0278_ML_Tasks_Image_Retrieval)
      - [x] [CBIR](/0155_ML_Tasks_Image_Retrieval_CBIR)
      - [x] [Siamese
        Network](/0153_ML_Tasks_Image_Retrieval_CBIR_SiameseNetwork)
      - [x] [Triplet
        Network](/0156_ML_Tasks_Image_Retrieval_CBIR_TripletNetwork)
      - [x] [VLAD](/0154_ML_Tasks_Image_Retrieval_CBIR_VLAD)
      - [x] [ArcFace](/0807_ML_Tasks_Image_Retrieval_ArcFace)
      - [x] [ANN 近似最近邻](/0103_ML_NNS_ANN)
      - [x] [HNSW](/0334_ML_NNS_ANN_HNSW)
      - [x] [IVF 倒排索引与乘积量化 PQ](/1696_ML_NNS_ANN_IVFPQ)
      - [x] [FAISS 使用](/1697_Tools_FAISS)
  - 人脸与行人
      - [x] [人脸数据集](/0238_Datasets_Image2D_Face)
      - [x] [人脸识别流程：检测 对齐 比对与阈值](/1698_ML_Tasks_Image_Face_Pipeline)
      - [x] [行人重识别 ReID](/1699_ML_Tasks_Image_ReID)
  - 细粒度与长尾
      - [x] [细粒度识别：局部定位与注意力](/1700_ML_Tasks_Image_FineGrained)
      - [x] [长尾识别：重采样 重加权与损失](/1701_ML_Tasks_Image_LongTail)
      - [x] [少样本学习：原型网络与 CLIP](/1702_ML_Tasks_Image_FewShot)

## 11 跟踪 姿态与其他任务

  - 深度学习多目标与单目标跟踪
      - [x] [多目标跟踪：SORT DeepSORT
        ByteTrack](/1703_ML_Tasks_Image_Tracking_SORT)
      - [x] [单目标跟踪：SiamFC 与 Transformer
        跟踪](/1704_ML_Tasks_Image_Tracking_SOT)
  - 视频理解
      - [x] [视频理解：双流 3D 卷积 视频 Transformer
        与动作定位](/1705_ML_Tasks_Video_Action)
  - 人体与关键点
      - [x] [关键点数据集](/0248_Datasets_Image2D_KeyPoint)
      - [x] [人体姿态估计与手部关键点](/1706_ML_Tasks_Image_Pose)
      - [x] [关键点指标 OKS](/0717_ML_Metrics_Keypoint)
  - 低层视觉
      - [x] [高光去除](/0540_ML_Tasks_Image_SHR)
      - [x] [Uformer](/0539_paper_Uformer)
      - [x] [LaMa 图像修复](/0404_LM_VLM_LaMa)
      - [x] [图像超分：SRCNN 到 ESRGAN
        与真实场景超分](/1707_ML_Tasks_Image_SuperResolution)
      - [x] [深度去噪](/1708_ML_Tasks_Image_Denoise)
      - [x] [运动模糊与去模糊](/1709_ML_Tasks_Image_Deblur)
      - [x] [低光增强：Retinex 与深度方法](/1710_ML_Tasks_Image_LowLight)
  - 深度与光流估计
      - [x] [单目深度估计：相对深度与 Depth Anything](/1711_ML_Tasks_Image_Depth)
      - [x] [深度光流：FlowNet 与 RAFT](/1712_ML_Tasks_Image_OpticalFlow)

## 12 OCR 与文档

  - OCR 总览
      - [x] [OCR 总览](/0200_ML_Tasks_Image_OCR)
      - [x] [传统 OCR](/0199_CV_TOCR)
      - [x] [OCR Metrics](/0190_ML_Tasks_Image_OCR_Metrics)
  - 文本检测
      - [x] [CTPN](/0197_ML_Tasks_Image_OCR_CTPN)
      - [x] [EAST](/0193_ML_Tasks_Image_OCR_EAST)
      - [x] [DBNet](/0778_ML_Tasks_Image_OCR_DBNet)
  - 文本识别
      - [x] [CRNN](/0196_ML_Tasks_Image_OCR_CRNN)
      - [x] [CTC](/0189_ML_Tasks_Image_OCR_CTC)
      - [x] [SVTR](/0779_ML_Tasks_Image_OCR_SVTR)
      - [x] [TrOCR](/0780_ML_Tasks_Image_OCR_TrOCR)
      - [x] [Donut](/0781_ML_Tasks_Image_OCR_Donut)
      - [x] [DeepSeek-OCR](/0790_ML_Tasks_Image_OCR_DeepSeekOCR)
  - 工具与工程
      - [x] [PaddleOCR](/0791_ML_Tasks_Image_OCR_PaddleOCR)
      - [x] [Tesseract](/0792_ML_Tasks_Image_OCR_Tesseract)
      - [x] [OCR 数据增强](/0203_ML_Tasks_Image_OCR_Augmentation)
  - 文档解析
      - [x] [版面检测](/1713_ML_Tasks_Image_OCR_Layout)
      - [x] [表格结构识别](/1714_ML_Tasks_Image_OCR_Table)
      - [x] [公式识别](/1715_ML_Tasks_Image_OCR_Formula)
      - [x] [文档解析流水线](/1716_ML_Tasks_Image_OCR_DocParsing)

## 13 视觉异常检测与工业视觉

  - 异常检测
      - [x] [Image Anomaly Detection](/0277_ML_Tasks_Image_Anomaly)
      - [x] [MVTec](/0323_ML_Tasks_Image_Anomaly_MVTec)
      - [x] [算法落地实践](/0521_ML_Tasks_Image_Anomaly_Pipeline)
      - [x] [anomalib](/0321_Tools_anomalib)
      - [x] [异常检测指标](/0711_ML_Metrics_Anomaly)
      - [x] [PaDiM](/0322_paper_PaDiM)
      - [x] [PatchCore](/0535_paper_PatchCore)
      - [x] [STFPM](/0324_paper_STFPM)
      - [x] [Reverse Distillation](/0749_paper_ReverseDistillation)
      - [x] [EfficientAD](/0748_paper_EfficientAD)
      - [x] [FastFlow](/0736_paper_FastFlow)
      - [x] [DRAEM](/0744_paper_DRAEM)
      - [x] [WinCLIP](/0468_paper_WinCLIP)
      - [x] [异常缺陷生成](/0517_ML_Tasks_Image_Anomaly_Synthesis)
  - 工业视觉系统
      - [x] [缺陷数据集](/0245_Datasets_Image2D_Defect)
      - [x] [缺陷图片生成](/0403_x_DefectGen)
      - [x] [工业视觉：需求 节拍 视野与精度](/1717_x_Industrial_Requirement)
      - [x] [相机 镜头 光源选型流程](/1718_x_Industrial_Selection)
      - [x] [工业视觉数据采集与标注规范](/1719_x_Industrial_Data)
      - [x] [工业视觉验收指标与漂移监控](/1720_x_Industrial_Acceptance)
      - [x] [亚像素边缘与角点](/1721_CV_Subpixel)
      - [x] [视觉测量：像素当量与不确定度](/1722_CV_Measurement)
  - 更多方法
      - [x] [更多方法见 AI RoadMap](/0855_RoadMap)

## 14 3D 视觉

  - 基础
      - [x] [3D 总览](/0076_3D)
      - [x] [3D 图像](/0039_Media_Image_3DImage)
      - [x] [旋转矩阵](/0234_3D_Cloud_RM)
      - [x] [旋转表示：欧拉角 万向锁与四元数](/1723_3D_Rotation)
  - 3D 相机
      - [x] [3D Camera](/0040_3D_Camera)
      - [x] [双目](/0307_3D_Camera_双目)
      - [x] [结构光](/0308_3D_Camera_结构光)
      - [x] [ToF 相机原理与多径干扰](/1724_3D_Camera_ToF)
      - [x] [双目视差与深度关系及 SGM](/1725_3D_Camera_Stereo_Disparity)
  - 点云
      - [x] [点云总览](/0423_3D_Cloud)
      - [x] [降采样](/0285_3D_Cloud_Sampling)
      - [x] [离群点移除](/0287_3D_Cloud_SOR)
      - [x] [特征描述子总览](/0424_3D_Cloud_Features)
      - [x] [FPFH](/0299_3D_Cloud_Features_FPFH)
      - [x] [点云法向量：PCA 估计与朝向一致](/1726_3D_Cloud_Normal)
  - 配准与重建
      - [x] [配准总览](/0235_3D_Algos_Registration)
      - [x] [RANSAC](/0595_3D_Algos_Registration_RANSAC)
      - [x] [ICP](/0086_3D_Algos_Registration_ICP)
      - [x] [3D 重建](/0305_3D_Algos_Reconstruction)
      - [x] [SfM 与 COLMAP](/1727_3D_Algos_SfM)
      - [x] [视觉 SLAM：里程计 回环与 ORB-SLAM](/1728_3D_Algos_SLAM)
      - [x] [NeRF 体渲染原理与加速](/1729_3D_Algos_NeRF)
      - [x] [3DGS 表示 渲染与训练](/1730_3D_Algos_3DGS)
  - 3D 深度学习与位姿
      - [x] [3D 深度学习综述](/0233_3D_DL)
      - [x] [PointNet++](/0541_paper_PointNet)
      - [x] [FoundationStereo](/0542_paper_FoundationStereo)
      - [x] [FoundationPose](/0549_paper_FoundationPose)
      - [x] [SAM-6D](/0545_paper_sam6d)
      - [x] [PointPillars 与体素 BEV 3D 检测](/1731_3D_DL_PointPillars)
  - 工具
      - [x] [PCL](/0077_3D_Tools_PCL)
      - [x] [Open3D：基础操作 配准与重建](/1732_3D_Tools_Open3D)

## 15 视频 多模态与生成

  - 视频
      - [x] [Video 总览](/0036_Media_Video)
      - [x] [Video Codec](/0770_Media_Video_Codec)
      - [x] [硬件编解码](/0772_Media_Video_HWCodec)
      - [x] [Video Streaming](/0771_Media_Video_Streaming)
      - [x] [FFmpeg](/0774_Media_Tools_FFmpeg)
      - [x] [GStreamer](/0109_Media_Tools_GStreamer)
      - [x] [RTSP 与 RTP 协议](/1733_Media_Video_RTSP)
      - [x] [WebRTC 低延迟传输](/1734_Media_Video_WebRTC)
      - [x] [DeepStream 与 DL Streamer
        视频分析流水线](/1735_Media_Tools_DeepStream)
  - 视觉语言模型
      - [x] [VLM 总览](/0506_LM_VLM)
      - [x] [CLIP](/0448_paper_CLIP)
      - [x] [CLIP Finetune](/0487_paper_CLIP_Finetune)
      - [x] [LLaVA](/1117_LM_VLM_LLaVA)
      - [x] [VLM 架构：视觉编码器与投影层](/1736_LM_VLM_Architecture)
      - [x] [文档 VQA 与图表理解](/1737_LM_VLM_DocVQA)
  - 生成
      - [x] [Diffusion Model](/0512_x_DM)
      - [x] [Stable Diffusion](/0402_LM_VLM_StableDiffusion)
      - [x] [Latent Space](/0455_LM_VLM_LatentSpace)
      - [x] [GAN 基础](/1738_ML_Generative_GAN)
      - [x] [VAE](/1136_LM_Diffusion_VAE)
      - [x] [ControlNet](/0407_paper_ControlNet)
      - [x] [LoRA](/0406_LM_FT_LoRA)
      - [x] [视频扩散模型](/1739_LM_Diffusion_Video)

## 16 数据 标注与评估

  - 数据集
      - [x] [Datasets 总览](/0017_Datasets)
      - [x] [图像数据集](/0018_Datasets_Image2D)
      - [x] [ImageNet](/0031_Datasets_Image2D_Classification_ImageNet)
      - [x] [COCO](/0247_Datasets_Image2D_COCO)
      - [x] [PascalVOC](/0092_Datasets_Image2D_PascalVOC)
      - [x] [Cityscapes](/0093_Datasets_Image2D_Segmentation_Cityscapes)
      - [x] [LVIS](/0094_Datasets_Image2D_Segmentation_LVIS)
      - [x] [3D 数据集](/0087_Datasets_3D)
  - 标注
      - [x] [标注工具总览](/0006_Tools_Label)
      - [x] [CVAT](/0073_Tools_Label_CVAT)
      - [x] [Labelme](/0074_Tools_Label_Labelme)
      - [x] [LabelImg](/0250_Tools_Label_LabelImg)
      - [x] [SAM 辅助标注与模型预标注](/1740_Tools_Label_SAMAssist)
      - [x] [标注规范审核与一致性度量](/1741_Datasets_Label_Guideline)
      - [x] [检测数据集格式对比与转换](/1742_Datasets_Image2D_Format)
  - 指标
      - [x] [指标总览](/0138_ML_Metrics)
      - [x] [分类指标](/0137_ML_Metrics_Classification)
      - [x] [检测指标 AP mAP](/0382_ML_Metrics_Detection_APmAPAR)
      - [x] [COCO 指标](/0384_ML_Metrics_Detection_COCO)
      - [x] [分割指标](/0231_ML_Metrics_Segmentation)
      - [x] [多目标跟踪指标：MOTA MOTP IDF1 HOTA](/1743_ML_Metrics_Tracking)
      - [x] [图像质量指标：PSNR SSIM LPIPS FID](/1744_ML_Metrics_Image_Quality)
  - 数据增强
      - [x] [AutoAugment](/0256_ML_PreP_DataAug_AutoAugment)
      - [x] [几何与色彩增强及标注同步变换](/1745_ML_PreP_DataAug_Geometric)
      - [x] [Mixup CutMix 与 Mosaic](/1746_ML_PreP_DataAug_MixMosaic)
      - [x] [合成数据 域随机化与域适应](/1747_ML_PreP_DataAug_Synthetic)

## 17 部署与性能优化

  - 模型优化
      - [x] [模型性能优化总览](/0471_MO)
      - [x] [量化总览](/0312_MO_Quantization)
      - [x] [知识蒸馏总览](/0207_MO_KD)
      - [x] [CNN 结构化剪枝](/1748_MO_Pruning_CNN)
      - [x] [NMS 的 CPU 与 GPU 实现及后处理融合](/1749_MO_Postprocess_NMS)
  - OpenVINO
      - [x] [OpenVINO 总览](/0185_Tools_OV)
      - [x] [Inference Engine](/0180_Tools_OV_IE)
      - [x] [NNCF](/0451_Tools_OV_NNCF)
      - [x] [OpenVINO 优化](/0509_Tools_OV_Optimizations)
      - [x] [GPU Impl](/0531_Tools_OV_OPs_GPUImpl)
      - [x] [benchmark\_app](/0937_Tools_OV_BenchmarkApp)
      - [x] [OpenVINO 同步与异步推理](/1750_Tools_OV_AsyncInfer)
  - 硬件基础
      - [x] [硬件
        RoadMap](https://junxnone.github.io/xwiki/#/0339_Hardware_RoadMap)
      - [x] [SIMD
        原理](https://junxnone.github.io/xwiki/#/0007_Hardware_SIMD)
      - [x] [GPU 与 CPU
        的区别](https://junxnone.github.io/xwiki/#/0389_Hardware_GPU_VsCPU)
      - [x]
        [媒体引擎与视频编解码](https://junxnone.github.io/xwiki/#/0440_Hardware_GPU_MediaEngine)
      - [x] [Roofline
        模型](https://junxnone.github.io/xwiki/#/0406_Hardware_Perf_Roofline)
      - [x]
        [硬件选型指南](https://junxnone.github.io/xwiki/#/0450_Hardware_Practice_Selection)
  - 边缘与端侧
      - [x] [Jetson 平台与 TensorRT](/1751_Tools_Jetson_TensorRT)
      - [x] [边缘设备功耗约束](/1752_Hardware_Edge_PowerBudget)
      - [x] [NPU Impl](/0575_Tools_OV_OPs_NPUImpl)
      - [x] [手机 NPU 与端侧算子支持](/1753_Tools_Mobile_NPU)
      - [x] [端侧量化与精度](/1754_MO_Quantization_Edge)
  - OpenCV DNN 部署
      - [x] [OpenCV DNN 模块：加载 ONNX 与后端对比](/1755_OpenCV_DNN)
  - 端到端流水线与服务化
      - [x] [延迟预算分解与流水线并行零拷贝](/1756_x_Pipeline_LatencyBudget)
      - [x] [服务化框架 动态批处理与 GPU 利用率](/1757_x_Pipeline_Serving)

## 18 相关 RoadMap

  - 相关路线
      - [x] [AI RoadMap](/0855_RoadMap)
      - [x] [OpenVINO RoadMap](/0859_Tools_OV_RoadMap)
      - [x] [OpenCV RoadMap](/1758_OpenCV_RoadMap)
      - [x] [硬件
        RoadMap](https://junxnone.github.io/xwiki/#/0339_Hardware_RoadMap)
      - [x] [性能优化
        RoadMap](https://junxnone.github.io/opt/#/0077_RoadMap)
      - [x] [Math
        RoadMap](https://junxnone.github.io/math/#/0161_RoadMap)
