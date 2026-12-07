-----

| Title     | Datasets Image2D Format                                |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-07T14:43:40Z`                                 |
| Updated @ | `2026-12-07T14:43:40Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1742) |

-----

# 检测数据集格式：COCO、VOC、YOLO 对比与转换

目标检测数据集有三种最常见的标注格式：COCO（JSON）、Pascal
VOC（XML）、YOLO（TXT）。框坐标的定义、是否归一化各不相同，转换时最容易出错。数据集介绍见
[COCO](0247_Datasets_Image2D_COCO.md)、[PascalVOC](0092_Datasets_Image2D_PascalVOC.md)，框格式见
[BBox Format](0488_Datasets_Image2D_Detection_BBox.md)。

## 三种格式对比

| 项    | COCO                       | Pascal VOC                     | YOLO                           |
| ---- | -------------------------- | ------------------------------ | ------------------------------ |
| 文件   | 整个数据集一个 JSON（或每个 split 一个） | 每张图一个 XML                      | 每张图一个 TXT                      |
| 框表示  | `[x_min, y_min, w, h]`，像素  | `xmin, ymin, xmax, ymax`，像素    | `x_c, y_c, w, h`，相对图宽高归一化到 0–1 |
| 类别   | `category_id`（从 1 起，可不连续）  | 类别名称字符串                        | 类别索引（从 0 起，连续）                 |
| 分割   | 多边形或 RLE                   | 可选单独掩码图                        | 多边形归一化点序列（YOLO-seg）            |
| 额外信息 | 图像信息、`iscrowd`、`area`、关键点  | `difficult`、`truncated`、`pose` | 无                              |

表中三种格式的核心差异。同一个框在三种格式下的表示（图像 640×480，框左上 (100,50)，宽 200，高 150）：

  - COCO：`[100, 50, 200, 150]`
  - VOC：`xmin=100, ymin=50, xmax=300, ymax=200`
  - YOLO：`x_c=(100+200/2)/640=0.3125, y_c=(50+150/2)/480=0.2604,
    w=200/640=0.3125, h=150/480=0.3125`

YOLO 转换公式：

$$ x\_c=\\frac{x\_{min}+x\_{max}}{2W},\\quad
y\_c=\\frac{y\_{min}+y\_{max}}{2H},\\quad
w=\\frac{x\_{max}-x\_{min}}{W},\\quad h=\\frac{y\_{max}-y\_{min}}{H} $$

其中 $W,H$ 为图像宽高（像素），$x\_{min},x\_{max},y\_{min},y\_{max}$ 为像素框坐标；反向转换时乘回
$W,H$。

## 文件示例

COCO：

``` json
{"images": [{"id": 1, "file_name": "a.jpg", "width": 640, "height": 480}],
 "annotations": [{"id": 1, "image_id": 1, "category_id": 1, "bbox": [100, 50, 200, 150],
                  "area": 30000, "iscrowd": 0}],
 "categories": [{"id": 1, "name": "person"}]}
```

VOC：

``` xml
<annotation><size><width>640</width><height>480</height></size>
  <object><name>person</name><difficult>0</difficult>
    <bndbox><xmin>100</xmin><ymin>50</ymin><xmax>300</xmax><ymax>200</ymax></bndbox>
  </object></annotation>
```

YOLO（`a.txt`）：

``` text
0 0.3125 0.2604 0.3125 0.3125
```

## 转换脚本

VOC → YOLO：

``` python
import xml.etree.ElementTree as ET, os
classes = ["person", "car"]
def voc2yolo(xml_path, out_dir):
    r = ET.parse(xml_path).getroot()
    W, H = int(r.find("size/width").text), int(r.find("size/height").text)
    lines = []
    for o in r.iter("object"):
        c = classes.index(o.find("name").text)
        b = o.find("bndbox")
        x1, y1, x2, y2 = [float(b.find(k).text) for k in ("xmin", "ymin", "xmax", "ymax")]
        lines.append(f"{c} {(x1+x2)/2/W:.6f} {(y1+y2)/2/H:.6f} {(x2-x1)/W:.6f} {(y2-y1)/H:.6f}")
    name = os.path.splitext(os.path.basename(xml_path))[0] + ".txt"
    open(os.path.join(out_dir, name), "w").write("\n".join(lines))
```

COCO → YOLO：

``` python
import json, os
def coco2yolo(json_path, out_dir):
    d = json.load(open(json_path)); imgs = {i["id"]: i for i in d["images"]}
    cats = {c["id"]: i for i, c in enumerate(sorted(d["categories"], key=lambda c: c["id"]))}  # 重映射为 0 起连续
    out = {}
    for a in d["annotations"]:
        if a.get("iscrowd"): continue
        im = imgs[a["image_id"]]; x, y, w, h = a["bbox"]
        out.setdefault(im["file_name"], []).append(
            f'{cats[a["category_id"]]} {(x+w/2)/im["width"]:.6f} {(y+h/2)/im["height"]:.6f} {w/im["width"]:.6f} {h/im["height"]:.6f}')
    for fn, ls in out.items():
        open(os.path.join(out_dir, os.path.splitext(fn)[0] + ".txt"), "w").write("\n".join(ls))
```

也可使用现成工具：`pylabel`、`fiftyone`、Roboflow
导出、`ultralytics.data.converter.convert_coco`。

## 常见坑

| 坑                     | 说明与对策                                                    |
| --------------------- | -------------------------------------------------------- |
| 坐标基准                  | COCO 的 `[x,y,w,h]` 是左上角，而 YOLO 的 $x\_c,y\_c$ 是中心；混淆会整体偏移 |
| 像素 vs 归一化             | YOLO 为 0–1，VOC / COCO 为像素；图像被缩放后标注需同步                    |
| 类别 ID 起点              | COCO 从 1 起且不连续（80 类的 id 最大到 90），YOLO 从 0 起连续，必须重映射       |
| 坐标是否含边界               | VOC 某些数据集坐标从 1 起（含边界），转换时可能需要 −1                         |
| 越界框                   | 转换后裁剪到 \[0, W\]、\[0, H\]，过滤宽或高 ≤ 0 的框                    |
| `iscrowd`/`difficult` | 需决定是否保留；评测时通常会忽略                                         |
| EXIF 旋转               | 手机图片带 EXIF 方向，读取尺寸后与标注坐标对不上，应先按 EXIF 纠正                  |
| 文件对应                  | 图像与标注文件同名、同目录结构，检查丢失                                     |

表中是转换时最常见的陷阱，建议转换后用可视化脚本随机抽 20 张图画框检查，这是最有效的验证。

## Reference

  - [COCO Data Format](https://cocodataset.org/#format-data)
  - [Ultralytics Dataset
    Formats](https://docs.ultralytics.com/datasets/detect/)
  - [Pascal VOC Annotation
    Format](http://host.robots.ox.ac.uk/pascal/VOC/)
