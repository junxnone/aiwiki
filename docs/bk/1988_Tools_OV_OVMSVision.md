-----

| Title     | Tools OV OVMSVision                                    |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-09T11:02:06Z`                                 |
| Updated @ | `2026-12-09T11:02:06Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1988) |

-----

# 视觉模型部署

OpenVINO Model Server（OVMS）把模型封装成网络服务，客户端通过 gRPC 或 REST
调用。视觉模型是最典型的场景。基础介绍见 [Model
Server](0945_Tools_OV_OVMS.md)。

## 启动

``` bash
docker run -d --rm -p 9000:9000 -p 8000:8000 \
  -v $(pwd)/models:/models openvino/model_server:latest \
  --model_name resnet --model_path /models/resnet \
  --port 9000 --rest_port 8000
```

其中：

  - `/models/resnet/1/` 下放 IR 文件，数字目录是版本号，见
    [多模型与版本管理](1990_Tools_OV_OVMSVersions.md)。
  - `--port` 是 gRPC 端口，`--rest_port` 是 REST 端口。

## 客户端调用

``` python
import numpy as np, requests

x = np.random.rand(1, 3, 224, 224).astype(np.float32)
resp = requests.post("http://localhost:8000/v1/models/resnet:predict",
                     json={"instances": x.tolist()})
print(np.array(resp.json()["predictions"]).argmax())
```

其中：REST 接口兼容 TensorFlow Serving 风格；也支持 KServe v2 协议。数据量大时 gRPC 效率更高。

## 要点

| 项   | 说明                                                        |
| --- | --------------------------------------------------------- |
| 预处理 | 可以放进模型，减少网络传输，见 [预处理 API 详解](1886_Tools_OV_PrePostAPI.md) |
| 批处理 | 配置 `batch_size` 或使用动态形状                                   |
| 设备  | `--target_device GPU`                                     |
| 性能  | 客户端并发请求，服务端多流，见 [吞吐量优化](1919_Tools_OV_ThroughputOpt.md)   |

表说明：服务化的收益来自多客户端共享一个已编译模型。

## Reference

  - [OVMS
    Quickstart](https://docs.openvino.ai/2025/model-server/ovms_docs_quick_start_guide.html)
