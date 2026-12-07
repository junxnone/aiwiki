-----

| Title     | Media Image Compression PNG                            |
| --------- | ------------------------------------------------------ |
| Created @ | `2026-12-07T14:10:58Z`                                 |
| Updated @ | `2026-12-07T14:54:24Z`                                 |
| Labels    | \`\`                                                   |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/1638) |

-----

# PNG 无损压缩

PNG 是无损格式，适合截图、图标、标注掩码和需要精确像素值的工业图像。它先做逐行预测滤波，再用 DEFLATE 压缩。

## 压缩流程

``` mermaid
flowchart LR
    A[原始像素] --> B[逐行滤波]
    B --> C[DEFLATE: LZ77 + Huffman]
    C --> D[PNG 数据块 IDAT]
```

图中：滤波不压缩数据，只是把像素变换成更容易压缩的残差；真正的压缩由 DEFLATE 完成。

## 五种行滤波

每一行选一种滤波类型，对每个字节计算与“预测值”的差：

| 类型      | 预测值                          |
| ------- | ---------------------------- |
| None    | 0                            |
| Sub     | 左侧像素                         |
| Up      | 上方像素                         |
| Average | 左与上的平均                       |
| Paeth   | 在左、上、左上中选最接近线性预测 $a+b-c$ 的那个 |

表中右列是各滤波用于预测当前像素的值，输出为当前值减预测值（模 256）。

Paeth 预测：

$$ p = a + b - c $$

其中：

  - $a$：左侧像素；$b$：上方像素；$c$：左上像素
  - 选择 $a,b,c$ 中与 $p$ 距离最小者作为预测值

平滑图像经过滤波后残差集中在 0 附近，DEFLATE 因此能高效压缩。

## 特点与使用建议

  - 无损：解码后与原图逐像素一致，适合保存分割掩码、深度图（16 位）。
  - 支持 8/16 位、调色板、alpha 通道。
  - 压缩率取决于图像内容：照片压缩率远低于 JPEG，噪声多的图几乎压不动。
  - 压缩级别（0–9）只影响编码耗时与体积，不影响画质。
  - 深度学习训练数据中，标注掩码务必用 PNG，不要用 JPEG，否则类别边界会被污染。

与 [JPEG 压缩](1637_Media_Image_Compression_JPEG.md) 相比：JPEG 体积小但有损，PNG
无损但体积大；工业检测推荐无损保存原图。

## Reference

  - [PNG Specification](https://www.w3.org/TR/png/)
  - [libpng](http://www.libpng.org/pub/png/libpng.html)
