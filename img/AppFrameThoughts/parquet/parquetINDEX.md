# Table of contents

* [../ (AppFrameThoughts)](../ZImgAppFrameThoughtsINDEX.md)
* [Excalidraw 源文件](../../../excalidraw/parquet.excalidraw)

* Parquet 文件布局：魔数、row group、footer 与 footer 长度：[PNG](file_layout.png) · [SVG](file_layout.svg)
* Footer 元数据：FileMetaData、schema、RowGroup、ColumnChunk 与 ColumnMetaData 的层次：[PNG](metadata_tree.png) · [SVG](metadata_tree.svg)
* Column chunk 的组成：dictionary page、data page 与 PageHeader 的字段：[PNG](column_chunk_pages.png) · [SVG](column_chunk_pages.svg)
* Data Page v1 与 v2 的字节布局与压缩范围：[PNG](data_page_v2.png) · [SVG](data_page_v2.svg)
* Dictionary 编码与 RLE/bit-packing 混合编码的字节布局：[PNG](dictionary_rle.png) · [SVG](dictionary_rle.svg)
* 嵌套列的 definition level 与 repetition level：[PNG](nested_levels.png) · [SVG](nested_levels.svg)
* Column Index 与 Offset Index 的结构和剪枝过程：[PNG](column_index_pruning.png) · [SVG](column_index_pruning.svg)
* 从 footer 到 page 的读取路径：[PNG](read_path.png) · [SVG](read_path.svg)
