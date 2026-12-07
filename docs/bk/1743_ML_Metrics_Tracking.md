-----

| Title     | ML Metrics Tracking                                    |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-07T14:43:45Z`                                 |
| Updated @ | `2026-12-07T15:01:29Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1743) |

-----

# 多目标跟踪指标：MOTA、MOTP、IDF1 与 HOTA

多目标跟踪（MOT）同时涉及检测、定位和身份保持，没有单一指标能全面反映。不同指标侧重点不同，需组合解读。跟踪方法见
[多目标跟踪](1703_ML_Tasks_Image_Tracking_SORT.md)，检测指标见 [检测指标 AP
mAP](0382_ML_Metrics_Detection_APmAPAR.md)。

## 基础概念

每一帧把预测轨迹点与真值按 IoU（见 [IoU](0383_ML_Metrics_Detection_IoU.md)）或距离匹配，得到：

  - TP：匹配成功的预测；FP：未匹配的预测（误检）；FN：未匹配的真值（漏检）；
  - IDSW（ID Switch）：同一真值目标的匹配身份发生变化的次数；
  - 整个序列累加，用于计算以下指标。

## MOTA 与 MOTP

$$
\\mathrm{MOTA}=1-\\frac{\\sum\_t\\big(FN\_t+FP\_t+IDSW\_t\\big)}{\\sum\_t
GT\_t} $$

其中：

  - $FN\_t,FP\_t,IDSW\_t$：第 $t$ 帧的漏检数、误检数、身份切换数；$GT\_t$：第 $t$ 帧的真值目标数
  - MOTA 可以为负（错误数超过真值数）；值越高越好

$$ \\mathrm{MOTP}=\\frac{\\sum\_{t,i}d\_{t,i}}{\\sum\_t c\_t} $$

其中 $d\_{t,i}$ 为第 $t$ 帧第 $i$ 个匹配对的定位误差（距离或 $1-$IoU），$c\_t$ 为该帧匹配数；MOTP
只反映匹配上的框的定位精度。

MOTA 的局限：把 FN、FP、IDSW 一视同仁，但 FN 和 FP 的数量通常远多于 IDSW，所以 MOTA
主要由检测质量决定，对关联（身份保持）不敏感。

## IDF1

IDF1 度量身份保持，以“轨迹级”匹配：把预测轨迹与真值轨迹做全局一对一匹配，使 IDTP 最大：

$$ \\mathrm{IDF1}=\\frac{2,IDTP}{2,IDTP+IDFP+IDFN} $$

其中：

  - $IDTP$：被正确分配到同一身份的检测数；$IDFP$：身份匹配错误的预测数；$IDFN$：身份匹配错误的漏掉的真值数
  - 即以身份匹配为前提的 F1 分数，更强调长时间正确跟随同一目标

## HOTA

HOTA（Higher Order Tracking Accuracy，2020）把检测与关联统一为一个均衡的指标，并在多个定位阈值
$\\alpha$ 上平均：

$$
\\mathrm{HOTA}*\\alpha=\\sqrt{\\mathrm{DetA}*\\alpha\\cdot\\mathrm{AssA}*\\alpha},\\qquad
\\mathrm{HOTA}=\\int*{0}^{1}\\mathrm{HOTA}\_\\alpha,d\\alpha $$

其中：

  - $\\mathrm{DetA}\_\\alpha=\\frac{TP}{TP+FN+FP}$：检测准确率（阈值 $\\alpha$ 下）
  - $\\mathrm{AssA}\_\\alpha$：关联准确率，对每个 TP 计算该目标的轨迹关联的 Jaccard
    指数（$\\frac{TPA}{TPA+FNA+FPA}$）再平均
  - 积分实际用 $\\alpha=0.05,0.10,\\ldots,0.95$ 共 19
    个阈值的平均；几何平均使得检测或关联任一项差都会拉低总分

另外可以分别报告 DetA、AssA、LocA（定位）、DetRe/DetPr、AssRe/AssPr，以便分析瓶颈。

## 对比

| 指标                    | 侧重                      | 局限                |
| --------------------- | ----------------------- | ----------------- |
| MOTA                  | 检测错误（FN、FP）为主           | 对关联不敏感；可为负        |
| MOTP                  | 匹配框的定位精度                | 不反映漏检与误检          |
| IDF1                  | 身份保持（轨迹级）               | 对检测质量不敏感          |
| HOTA                  | 检测与关联均衡 + 定位阈值平均        | 计算较复杂，但目前最推荐      |
| IDSW                  | 身份切换次数                  | 绝对数，不归一化，需要结合序列长度 |
| Mostly Tracked / Lost | 轨迹被跟踪 \>80% / \<20% 的比例 | 阈值较粗              |

表中为主要指标，建议同时报告 HOTA、MOTA、IDF1，分别对应综合、检测、身份。

## 工具与数据集

  - 工具：`TrackEval`（官方评测，支持 MOTChallenge、KITTI、DanceTrack
    等）、`motmetrics`（py-motmetrics）；
  - 数据集：MOT17、MOT20（行人，密集）、DanceTrack（运动相似、外观相近，难关联）、BDD100K、KITTI；
  - 公共检测 vs 私有检测：MOTChallenge 区分两种设置，比较方法时要保持一致。

<!-- end list -->

``` python
import motmetrics as mm
acc = mm.MOTAccumulator(auto_id=True)
acc.update(gt_ids, hyp_ids, mm.distances.iou_matrix(gt_boxes, hyp_boxes, max_iou=0.5))
print(mm.metrics.create().compute(acc, metrics=["mota", "motp", "idf1", "num_switches"], name="seq"))
```

## 如何使用指标指导改进

  - MOTA 低、DetA 低：先提升检测器；
  - IDF1/AssA 低而检测好：改进关联（引入外观特征、运动模型、低分框，见
    [ByteTrack](1703_ML_Tasks_Image_Tracking_SORT.md)）；
  - IDSW 集中在遮挡/交叉处：加强 ReID（见 [ReID](1699_ML_Tasks_Image_ReID.md)）与轨迹找回。

## Reference

  - [Bernardin & Stiefelhagen, Evaluating Multiple Object Tracking
    Performance: The CLEAR MOT
    Metrics](https://jivp-eurasipjournals.springeropen.com/articles/10.1155/2008/246309)
  - [Ristani et al., Performance Measures and a Data Set for
    Multi-Target, Multi-Camera Tracking
    (IDF1)](https://arxiv.org/abs/1609.01775)
  - [Luiten et al., HOTA: A Higher Order Metric for Evaluating
    Multi-Object Tracking](https://arxiv.org/abs/2009.07736)
  - [JonathonLuiten/TrackEval](https://github.com/JonathonLuiten/TrackEval)
