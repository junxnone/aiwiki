-----

| Title     | 3D Tools                                              |
| --------- | ----------------------------------------------------- |
| Created @ | `2023-06-16T02:42:02Z`                                |
| Updated @ | `2026-11-29T12:25:23Z`                                |
| Labels    | \`\`                                                  |
| Edit @    | [here](https://github.com/junxnone/aiwiki/issues/419) |

-----

# 3D Tools

  - PCL
  - Open3D
  - ...

## 对比

| 工具                          | 语言           | 特点                                   |
| --------------------------- | ------------ | ------------------------------------ |
| [PCL](0077_3D_Tools_PCL.md) | C++          | 功能全面的点云库：滤波、配准、分割、重建等                |
| Open3D                      | C++ / Python | 现代化的 3D 数据处理库，Python 接口友好，含可视化与配准、重建 |

表中：对比结论：C++ 工程和完整算法选 PCL；快速原型和 Python 工作流选 Open3D。

## PCL 文章

  - 安装：[Windows](0078_3D_Tools_PCL_Install_Windows.md)、[Linux](0079_3D_Tools_PCL_Install_Linux.md)、[Install](0337_3D_Tools_PCL_Install.md)
  - 文件格式：[PCD](0400_3D_Tools_PCL_IO_PCD.md)、[PLY](0401_3D_Tools_PCL_IO_PLY.md)
  - 处理：[Downsampling](0082_3D_Tools_PCL_Downsampling.md)、[RangeImage](0084_3D_Tools_PCL_RangeImage.md)、[SAC](0314_3D_Tools_PCL_SAC.md)、[Bbox](0315_3D_Tools_PCL_Bbox.md)
