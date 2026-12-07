-----

| Title     | ML Tasks Image Segmentation SAM2                       |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-07T14:26:29Z`                                 |
| Updated @ | `2026-12-07T14:58:11Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1694) |

-----

# SAM 2

SAM 2（Segment Anything Model 2，Meta，2024）把 [SAM](0414_LM_VLM_SAM.md)
从图像扩展到视频：用点、框或掩码提示一个目标，模型在整段视频中分割并跟踪它。图像可视为只有 1 帧的视频。

## 任务：可提示的视频分割

  - 输入：视频 + 任意帧上的提示（点击、框、掩码）。
  - 输出：目标在所有帧上的掩码（masklet，即时空掩码）。
  - 可以在后续任意帧继续修正提示（比如某帧分割错了，补一次点击，模型更新整段结果），交互式。

## 结构

``` mermaid
flowchart LR
    F[当前帧] --> E["图像编码器 Hiera (流式)"]
    E --> A["记忆注意力: 与记忆库交叉注意"]
    MB["记忆库: 最近帧 + 提示帧 + 目标指针"] --> A
    A --> D["掩码解码器 (含提示编码器)"]
    P[提示] --> D
    D --> O[掩码 + 遮挡预测]
    O --> ME[记忆编码器]
    ME --> MB
```

图中：当前帧特征先与记忆库做交叉注意力，融合此前帧的信息，再由掩码解码器结合提示输出掩码，并预测目标是否可见；输出掩码经记忆编码器写回记忆库。

## 记忆机制

记忆库是 SAM 2 区别于 SAM 的核心：

| 记忆内容                 | 说明                                      |
| -------------------- | --------------------------------------- |
| 最近 N 帧的记忆            | FIFO 队列，保留空间特征图，反映最近的目标外观与位置            |
| 提示帧的记忆               | 用户提示过的帧单独存储，保证被纠正的信息不丢                  |
| 目标指针（object pointer） | 从掩码解码器输出 token 提取的轻量向量，携带高层语义，帮助跨时间保持身份 |

表中三类记忆共同提供时序上下文。记忆注意力：

$$
\\mathrm{Attn}(Q\_t,K\_{mem},V\_{mem})=\\mathrm{softmax}\!\\left(\\frac{Q\_tK\_{mem}^{\\top}}{\\sqrt
d}\\right)V\_{mem} $$

其中：

  - $Q\_t$：当前帧特征生成的查询；$K\_{mem},V\_{mem}$：来自记忆库（含时间位置编码）的键与值
  - 当前帧特征借此“回忆”目标在过去的模样，从而克服遮挡、形变和外观变化

遮挡处理：模型额外预测“目标在当前帧是否可见”，目标被遮挡时不输出错误掩码，等目标重新出现再恢复。

## 数据与性能

  - SA-V 数据集：约 5.09 万视频、60 多万个
    masklet，用模型在环（model-in-the-loop）数据引擎构建，标注速度比
    SAM 逐帧标注快约 8.4 倍。
  - 视频分割上用更少的交互次数达到更高精度，图像分割上比 SAM 更准且快约 6 倍。
  - 后续 SAM 2.1 改进了遮挡与相似目标场景。

## 使用

``` python
from sam2.sam2_video_predictor import SAM2VideoPredictor
predictor = SAM2VideoPredictor.from_pretrained("facebook/sam2-hiera-small")
state = predictor.init_state(video_path)
predictor.add_new_points_or_box(state, frame_idx=0, obj_id=1, points=[[300, 200]], labels=[1])
for f, ids, masks in predictor.propagate_in_video(state): ...
```

## 应用与局限

  - 视频标注与预标注：一次点击得到整段掩码，见 [SAM 辅助标注](1740_Tools_Label_SAMAssist.md)。
  - 视频编辑、目标跟踪（可替代部分 [跟踪](1704_ML_Tasks_Image_Tracking_SOT.md) 任务）。
  - 局限：长视频记忆有限；多个相似目标互相遮挡时可能串 ID；快速运动、极小目标仍然困难；没有语义类别（需要配合分类/检测模型使用）。

## Reference

  - [Ravi et al., SAM 2: Segment Anything in Images and
    Videos](https://arxiv.org/abs/2408.00714)
  - [facebookresearch/sam2](https://github.com/facebookresearch/sam2)
