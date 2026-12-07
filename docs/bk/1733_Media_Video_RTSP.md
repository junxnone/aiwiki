-----

| Title     | Media Video RTSP                                       |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-07T14:40:53Z`                                 |
| Updated @ | `2026-12-07T15:00:50Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1733) |

-----

# RTSP 与 RTP 协议

安防摄像头、IPC、视频网关最常见的取流协议是 RTSP。它是控制协议，真正传输音视频数据的是 RTP。流媒体整体见 [Video
Streaming](0771_Media_Video_Streaming.md)，OpenCV 取流见 [RTSP
Camera](0351_OpenCV_IO_RTSPCamera.md)。

## 分工

| 协议                                 | 作用                       | 端口 / 传输                |
| ---------------------------------- | ------------------------ | ---------------------- |
| RTSP（Real Time Streaming Protocol） | 会话控制：播放、暂停、停止，类似视频的“遥控器” | TCP 554                |
| SDP（Session Description Protocol）  | 描述媒体：编码格式、端口、参数          | 随 RTSP 的 DESCRIBE 返回   |
| RTP（Real-time Transport Protocol）  | 承载实际媒体数据（带序号与时间戳）        | UDP（或交织在 RTSP 的 TCP 中） |
| RTCP                               | 传输质量反馈（丢包、抖动）与同步         | UDP，RTP 端口 + 1         |

表中四个协议的分工：RTSP 管控制，RTP 管数据，RTCP 管反馈。

## RTSP 会话流程

``` mermaid
sequenceDiagram
    participant C as 客户端
    participant S as 摄像头/服务器
    C->>S: OPTIONS (查询支持的方法)
    C->>S: DESCRIBE rtsp://ip/stream
    S-->>C: 200 OK + SDP
    C->>S: SETUP (协商传输方式与端口)
    S-->>C: 200 OK + Session
    C->>S: PLAY
    S-->>C: 200 OK
    S-)C: RTP 媒体数据 (+ RTCP)
    C->>S: TEARDOWN
```

图中：客户端依次发送 OPTIONS、DESCRIBE（拿到 SDP）、SETUP（建立传输）、PLAY（开始播放），服务器随后推送 RTP
数据；结束时发送 TEARDOWN。

URL
形式：`rtsp://user:password@192.168.1.10:554/Streaming/Channels/101`（路径因厂商而异）。

## 传输方式：UDP 与 TCP

| 方式                        | 说明                      | 优缺点                    |
| ------------------------- | ----------------------- | ---------------------- |
| RTP over UDP              | 单独的 UDP 端口收发            | 延迟低；易丢包花屏，穿越防火墙/NAT 困难 |
| RTP over TCP（interleaved） | RTP 包封装在 RTSP 的 TCP 连接中 | 不丢包、易穿透网络；丢包时重传导致延迟累积  |

建议：局域网、低延迟优先用 UDP；跨网络、Wi-Fi、画面花屏时用 TCP。OpenCV 用 FFmpeg 后端时可指定：

``` python
import os
os.environ["OPENCV_FFMPEG_CAPTURE_OPTIONS"] = "rtsp_transport;tcp"
cap = cv2.VideoCapture("rtsp://...", cv2.CAP_FFMPEG)
```

## RTP 包结构

固定 12 字节头部：

| 字段          | 作用                             |
| ----------- | ------------------------------ |
| V(2)、P、X、CC | 版本、填充、扩展、CSRC 计数               |
| M（标记位）      | 视频中通常表示一帧的最后一个包                |
| PT（负载类型）    | 编码类型（动态类型 96–127 由 SDP 指定）     |
| 序列号（16 位）   | 每包 +1，用于检测丢包、乱序                |
| 时间戳（32 位）   | 采样时刻（视频常用 90 kHz 时钟），用于同步与播放节奏 |
| SSRC        | 同步源标识                          |

表中为 RTP 头关键字段。H.264 的 RTP 封装（RFC 6184）：每个 NAL 单元作为一个包，若大于 MTU（约 1400
字节）则分片为 FU-A；SPS/PPS 通过 SDP（sprop-parameter-sets）或流内携带。关于编码，见
[Video Codec](0770_Media_Video_Codec.md)。

## 常见问题与排查

| 现象      | 常见原因与对策                                                                                  |
| ------- | ---------------------------------------------------------------------------------------- |
| 连接超时    | 网络不通、账号错误、路径错、并发连接数达到摄像头上限                                                               |
| 花屏、马赛克  | UDP 丢包 → 改 TCP；I 帧丢失需等待下一个关键帧；增大接收缓冲                                                     |
| 延迟大（几秒） | 播放器/解码缓冲、关键帧间隔（GOP）过长、TCP 重传；降低缓冲、缩短 GOP（见 [低延迟](0037_Media_Image_Camera_LowLatency.md)） |
| 帧率不稳    | 网络抖动、解码速度不足，需要硬件解码（见 [硬件编解码](0772_Media_Video_HWCodec.md)）                               |
| 断流后不恢复  | 实现重连与看门狗，检测时间戳是否前进                                                                       |

表中为现场最常见的问题。

## 工具

``` bash
ffprobe rtsp://ip/stream                 # 查看编码与分辨率
ffplay -rtsp_transport tcp rtsp://ip/stream
gst-launch-1.0 rtspsrc location=rtsp://ip/stream latency=100 ! rtph264depay ! h264parse ! avdec_h264 ! autovideosink
```

[FFmpeg](0774_Media_Tools_FFmpeg.md) 与
[GStreamer](0109_Media_Tools_GStreamer.md) 都能收取 RTSP；GStreamer 的
`latency` 参数控制抖动缓冲。服务端可用 MediaMTX（rtsp-simple-server）转发和重新分发。多路接入见
[多路视频吞吐](1735_Media_Tools_DeepStream.md)。

## 局限

RTSP 不适合直接在浏览器播放（没有原生支持），需要转 WebRTC / HLS / WebSocket-FLV，见
[WebRTC](1734_Media_Video_WebRTC.md)。

## Reference

  - [RFC 2326 RTSP](https://www.rfc-editor.org/rfc/rfc2326) / [RFC 7826
    RTSP 2.0](https://www.rfc-editor.org/rfc/rfc7826)
  - [RFC 3550 RTP](https://www.rfc-editor.org/rfc/rfc3550)
  - [RFC 6184 RTP Payload Format for H.264
    Video](https://www.rfc-editor.org/rfc/rfc6184)
