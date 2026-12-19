# Table of contents

* [../ (AppFrameThoughts)](../ZImgAppFrameThoughtsINDEX.md)
* [Excalidraw 源文件](../../../excalidraw/innodb.excalidraw)

* InnoDB 的页布局：文件头、页头、记录、页目录与文件尾：[PNG](page_layout.png) · [SVG](page_layout.svg)
* COMPACT 与 DYNAMIC 行格式：记录头、变长列长度、null 位图与列值：[PNG](row_format.png) · [SVG](row_format.svg)
* InnoDB 的 B+ 树：根、非叶子节点、叶子节点与双向链表：[PNG](btree_structure.png) · [SVG](btree_structure.svg)
* InnoDB 索引页的页目录：槽、记录链表与 infimum、supremum：[PNG](page_directory.png) · [SVG](page_directory.svg)
* InnoDB 的多版本：聚簇索引记录、undo log 链与 read view：[PNG](undo_mvcc.png) · [SVG](undo_mvcc.svg)
* InnoDB 的 redo log：512 字节的块、块头、块尾与 LSN：[PNG](redo_log.png) · [SVG](redo_log.svg)
* InnoDB 的 doublewrite buffer 与 change buffer：[PNG](doublewrite.png) · [SVG](doublewrite.svg)
* InnoDB 更新一行的写入路径：缓冲池、undo、redo 与 doublewrite：[PNG](read_path.png) · [SVG](read_path.svg)
