-----

| Title     | ML Tasks Image Tracking SORT                           |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-07T14:30:16Z`                                 |
| Updated @ | `2026-12-07T14:58:49Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1703) |

-----

# 多目标跟踪：SORT、DeepSORT 与 ByteTrack

多目标跟踪（MOT）采用“检测 +
关联”范式（tracking-by-detection）：每帧先用检测器得到框，再把当前帧的检测与已有轨迹关联起来，给每个目标分配稳定的
ID。检测见 [检测总览](0152_ML_Tasks_Image_Detection.md)。

## 流程

``` mermaid
flowchart LR
    A[新一帧检测框] --> M["代价矩阵: IoU / 外观距离"]
    T["已有轨迹: 卡尔曼预测位置"] --> M
    M --> H[匈牙利算法匹配]
    H --> U[匹配成功: 更新轨迹]
    H --> N[未匹配检测: 新建轨迹]
    H --> L[未匹配轨迹: 丢失计数, 超时删除]
```

图中：用卡尔曼滤波预测每条轨迹在当前帧的位置，与检测框计算代价矩阵，用匈牙利算法求最优匹配；成功的更新、未匹配的检测新建轨迹、长时间未匹配的轨迹删除。

## SORT

最简单的在线跟踪器，只用位置信息：

1.  **卡尔曼滤波**：对每个目标建立匀速运动模型，状态为：

$$ \\mathbf{x}=\[u,v,s,r,\\dot u,\\dot v,\\dot s\]^{\\top} $$

其中：

  - $(u,v)$：框中心；$s$：面积；$r$：宽高比（假设恒定）
  - $\\dot u,\\dot v,\\dot s$：对应的速度，卡尔曼滤波预测下一帧状态并用检测结果更新，平滑噪声

<!-- end list -->

2.  **关联**：以预测框与检测框的 IoU 为代价（见
    [IoU](0383_ML_Metrics_Detection_IoU.md)），用匈牙利算法（`scipy.optimize.linear_sum_assignment`）匹配，IoU
    低于阈值的匹配丢弃。
3.  轨迹管理：连续命中若干帧才确认；连续丢失 $T\_{lost}$ 帧则删除。

优点：极快（几百 FPS，仅受检测器限制）；缺点：目标被遮挡、交叉后 ID 切换（ID switch）多，因为没有外观信息。

## DeepSORT

在 SORT 上加入外观特征，降低遮挡后的 ID 切换：

  - 用一个 ReID 网络（见 [ReID](1699_ML_Tasks_Image_ReID.md)）提取每个检测框的 128
    维外观特征，轨迹保存最近若干帧特征。
  - 关联代价综合运动与外观：

$$ c\_{ij}=\\lambda,d^{(1)}(i,j)+(1-\\lambda),d^{(2)}(i,j) $$

其中：

  - $d^{(1)}$：卡尔曼预测与检测的马氏距离（运动一致性），超过卡方阈值的配对被屏蔽

  - $d^{(2)}$：轨迹的历史外观特征与检测特征之间的最小余弦距离

  - $\\lambda$：权衡系数，目标常被遮挡时更依赖外观

  - 级联匹配：优先匹配“最近刚出现过”的轨迹，再匹配丢失更久的，避免长时间丢失的轨迹抢占。

代价：需要额外 ReID 网络，速度下降，且外观特征在拥挤、衣着相似场景中不一定可靠。

## ByteTrack

观察：被遮挡的真实目标，检测得分往往较低；传统做法直接丢弃低分框，造成轨迹断裂。ByteTrack 的做法：

1.  把检测框按得分分成高分框（\> $\\tau\_{high}$）与低分框（$\\tau\_{low}$ –
    $\\tau\_{high}$）。
2.  第一次关联：高分框与所有轨迹匹配（用 IoU，可结合外观）。
3.  第二次关联：未匹配的轨迹与低分框再匹配（只用 IoU）；这一步能把被遮挡的目标找回，同时背景上的低分误检由于找不到对应轨迹而被丢弃。
4.  未匹配的高分框新建轨迹；未匹配轨迹保留一段时间等待重现。

特点：不需要外观模型，简单高效，在 MOT17 / MOT20 上达到当时最优（MOTA 80.3，IDF1
77.3），成为很多工程方案的默认选择。

## 对比

| 方法                 | 外观特征                 | 速度 | 遮挡鲁棒性         |
| ------------------ | -------------------- | -- | ------------- |
| SORT               | 无                    | 最快 | 弱             |
| DeepSORT           | ReID 特征              | 中  | 较好，依赖 ReID 质量 |
| ByteTrack          | 无（利用低分框）             | 快  | 好             |
| BoT-SORT / OC-SORT | 可选外观 + 相机运动补偿 / 观测中心 | 中  | 更好            |

表中对比四类跟踪器。实际使用：Ultralytics 内置 `tracker=bytetrack.yaml / botsort.yaml`：

``` python
from ultralytics import YOLO
model = YOLO("yolo11n.pt")
results = model.track("video.mp4", tracker="bytetrack.yaml", persist=True)
```

评价指标见 [MOT 指标](1743_ML_Metrics_Tracking.md)。单目标跟踪方法见
[相关滤波跟踪](1661_CV_Tracking_Correlation.md) 与
[孪生网络跟踪](1704_ML_Tasks_Image_Tracking_SOT.md)。

## Reference

  - [Bewley et al., Simple Online and Realtime Tracking
    (SORT)](https://arxiv.org/abs/1602.00763)
  - [Wojke et al., Simple Online and Realtime Tracking with a Deep
    Association Metric (DeepSORT)](https://arxiv.org/abs/1703.07402)
  - [Zhang et al., ByteTrack](https://arxiv.org/abs/2110.06864)
