# Table of contents

* [../ (AppFrameThoughts)](../ZImgAppFrameThoughtsINDEX.md)
* [Excalidraw 源文件](../../../excalidraw/clickhouse.excalidraw)

* MergeTree 的四层结构与子流文件内部：[PNG](layout_overview.png) · [SVG](layout_overview.svg)
* Table、逻辑分区与 Part 目录的对应关系：[PNG](part_layout.png) · [SVG](part_layout.svg)
* Wide 与 Compact 的四个子流及 granule 排列：[PNG](wide_compact.png) · [SVG](wide_compact.svg)
* Granule 的行范围、稀疏主键采样与末尾边界：[PNG](granule_primary_index.png) · [SVG](granule_primary_index.svg)
* 压缩块的字段位置与 mark 的两个坐标：[PNG](compressed_block.png) · [SVG](compressed_block.svg)
* 从主键条件定位 G1 的两个 String 子流并重建 yz：[PNG](read_path.png) · [SVG](read_path.svg)
