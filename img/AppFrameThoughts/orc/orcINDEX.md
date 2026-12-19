# Table of contents

* [../ (AppFrameThoughts)](../ZImgAppFrameThoughtsINDEX.md)
* [Excalidraw 源文件](../../../excalidraw/orc.excalidraw)

* ORC 文件布局：魔数、stripe、Metadata、Footer 与 PostScript：[PNG](file_layout.png) · [SVG](file_layout.svg)
* Stripe 的三段结构：index streams、data streams 与 stripe footer：[PNG](stripe_layout.png) · [SVG](stripe_layout.svg)
* 类型树与每个列使用的 stream：[PNG](column_streams.png) · [SVG](column_streams.svg)
* 每种列类型使用的 stream 与 DATA 的内容：[PNG](type_encoding.png) · [SVG](type_encoding.svg)
* RLEv2 的四种子编码与 RLE v1 的对比：[PNG](rle_subencodings.png) · [SVG](rle_subencodings.svg)
* Row Index 的位置坐标与谓词下推过程：[PNG](row_index_positions.png) · [SVG](row_index_positions.svg)
* Bloom filter 的结构、哈希计算与求值顺序：[PNG](bloom_filter.png) · [SVG](bloom_filter.svg)
* 从 PostScript 到 row group 的读取路径：[PNG](read_path.png) · [SVG](read_path.svg)
