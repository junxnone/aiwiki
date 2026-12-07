-----

| Title     | Media Video WebRTC                                     |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-07T14:40:57Z`                                 |
| Updated @ | `2026-12-07T15:00:55Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1734) |

-----

# WebRTC 低延迟传输

WebRTC 是浏览器原生支持的实时通信技术，端到端延迟可低至 100–500
ms，广泛用于视频会议、云游戏、远程操控与安防视频的网页预览。对比传统流媒体见
[Video
Streaming](0771_Media_Video_Streaming.md)、[RTSP](1733_Media_Video_RTSP.md)。

## 延迟对比

| 协议                   | 典型延迟      | 浏览器支持         | 说明                       |
| -------------------- | --------- | ------------- | ------------------------ |
| HLS / DASH           | 3–30 s    | 是（MSE）        | 基于 HTTP 切片，易于 CDN 分发，延迟高 |
| LL-HLS / LL-DASH     | 1–3 s     | 是             | 低延迟版本                    |
| RTMP                 | 1–3 s     | 需转换（Flash 已废） | 推流常用                     |
| WebSocket + FLV/fMP4 | 0.5–2 s   | 是             | 自建简单方案                   |
| WebRTC               | 0.1–0.5 s | 是（原生）         | 实时交互，规模化成本较高             |

表中延迟为典型量级，WebRTC 延迟最低，但服务端扩展到大规模并发成本和复杂度更高。

## 核心组成

``` mermaid
flowchart LR
    A[浏览器 A] <-->|"信令: SDP offer/answer, ICE candidate (WebSocket/HTTP)"| SS[信令服务器]
    B[浏览器 B] <--> SS
    A <-.->|"P2P: STUN 发现地址"| B
    A <-->|"NAT 穿透失败: TURN 中继"| T[TURN 服务器]
    T <--> B
    A ==>|"SRTP 媒体 + DataChannel"| B
```

图中：信令服务器只用于交换连接信息（SDP 与 ICE 候选），媒体数据通过 STUN 探测的地址直接 P2P 传输；穿透不成功时，经 TURN
服务器中继。

| 组件                | 作用                                                                              |
| ----------------- | ------------------------------------------------------------------------------- |
| 信令                | 交换 SDP（媒体能力、编解码器）与 ICE 候选；协议未标准化，常用 WebSocket / HTTP（WHIP/WHEP 提供了标准化的 HTTP 接口） |
| ICE / STUN / TURN | NAT 穿透：STUN 获取公网地址，TURN 中继兜底                                                    |
| DTLS-SRTP         | 加密：用 DTLS 握手协商密钥，用 SRTP 传输媒体（强制加密）                                              |
| RTP / RTCP        | 媒体传输与质量反馈（底层同 [RTSP](1733_Media_Video_RTSP.md) 的 RTP）                           |
| DataChannel       | 基于 SCTP 的双向数据通道，可传控制指令、检测结果                                                     |

表中是 WebRTC 栈的主要组成部分。

## 低延迟如何实现

1.  **UDP + 抖动缓冲小**：不做可靠重传的全面保证，必要时用 NACK 重传、FEC 前向纠错、关键帧请求（PLI/FIR）。
2.  **拥塞控制**：GCC（Google Congestion Control）、TWCC
    根据延迟梯度和丢包动态调整码率，避免排队延迟累积。
3.  **编码**：使用 VP8/VP9/H.264/AV1，通常设置无 B 帧、低延迟预设、较小
    GOP，发送端按带宽调整码率与分辨率（simulcast / SVC
    支持多路质量）。
4.  **抖动缓冲（Jitter Buffer）**：自适应在“平滑”与“延迟”之间折中。

## 与 AI 视频分析结合

典型场景：摄像头 RTSP → 服务器解码 + 推理（见 [DeepStream / DL
Streamer](1735_Media_Tools_DeepStream.md)）→ 叠加结果 → WebRTC 推给浏览器实时预览。

实现方案：

| 方案                          | 说明                                                            |
| --------------------------- | ------------------------------------------------------------- |
| MediaMTX / go2rtc           | 把 RTSP 转 WebRTC（WHEP），配置简单                                    |
| GStreamer webrtcbin         | 在管线里加入 WebRTC 输出，见 [GStreamer](0109_Media_Tools_GStreamer.md) |
| aiortc（Python）              | 用 Python 实现 WebRTC，便于把 OpenCV / 模型帧作为视频轨道发出去                  |
| Janus / mediasoup / LiveKit | SFU（选择转发单元），支持多人与规模化                                          |

示例（aiortc 把处理后的帧发送给浏览器）：

``` python
from aiortc import VideoStreamTrack
from av import VideoFrame
class ProcessedTrack(VideoStreamTrack):
    async def recv(self):
        pts, time_base = await self.next_timestamp()
        frame = VideoFrame.from_ndarray(process(self.read_frame()), format="bgr24")
        frame.pts, frame.time_base = pts, time_base
        return frame
```

## 常见问题

| 问题          | 原因与处理                                                                 |
| ----------- | --------------------------------------------------------------------- |
| 连不上         | NAT 严格或防火墙限制 UDP → 配置 TURN；开放端口或使用 TCP/443 中继                         |
| 画面卡顿、马赛克    | 带宽不足；降低码率/分辨率；启用 simulcast                                            |
| 延迟逐渐增加      | 接收端处理慢、缓冲堆积；检查解码耗时，丢弃过期帧                                              |
| H.264 浏览器兼容 | 需要 Constrained Baseline / Profile-level-id 协商一致；硬件编码器输出需包含 SPS/PPS 重发 |
| 音视频同步       | 依赖 RTCP SR 的 NTP 时间戳映射                                                |

表中是部署中最常见的问题。

## 选型建议

  - 需要实时互动或百毫秒级延迟（远程操控、双向对讲）：WebRTC。
  - 只要网页看监控，可接受 1–2 秒：WebSocket-fMP4、LL-HLS 更易扩展。
  - 大规模观看：HLS + CDN。

## Reference

  - [WebRTC for the Curious](https://webrtcforthecurious.com/)
  - [WebRTC.org](https://webrtc.org/)
  - [WHIP / WHEP IETF
    drafts](https://datatracker.ietf.org/doc/draft-ietf-wish-whip/)
  - [aiortc](https://github.com/aiortc/aiortc)
