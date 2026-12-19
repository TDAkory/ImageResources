# Table of contents

* [../ (AppFrameThoughts)](../ZImgAppFrameThoughtsINDEX.md)
* [Excalidraw 源文件](../../../excalidraw/cassandra.excalidraw)

* Cassandra SSTable 的组件及其作用：[PNG](sstable_components.png) · [SVG](sstable_components.svg)
* Cassandra 的 partition 与行在 Data.db 中的布局：[PNG](partition_layout.png) · [SVG](partition_layout.svg)
* Cassandra 定位 partition 的过程：bloom filter、index summary 与 index 文件：[PNG](index_lookup.png) · [SVG](index_lookup.svg)
* Cassandra 的 commit log：段文件、头部、mutation 与同步标记：[PNG](commitlog.png) · [SVG](commitlog.svg)
* Cassandra 的压缩块：块头、压缩数据与校验和：[PNG](compressed_chunk.png) · [SVG](compressed_chunk.svg)
* Cassandra 的写入、flush 与 compaction：[PNG](flush_compaction.png) · [SVG](flush_compaction.svg)
* Cassandra 读取一个 partition 的过程：[PNG](read_path.png) · [SVG](read_path.svg)
* Cassandra 的 tombstone 在读取和 compaction 中的处理：[PNG](tombstone_handling.png) · [SVG](tombstone_handling.svg)
