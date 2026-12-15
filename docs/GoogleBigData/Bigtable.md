---
title: Bigtable
createTime: 2026/11/20 17:00:15
permalink: /article/7ul6vyi0/
---
# Bigtable

Google大数据三驾马车完结。老实说看完Bigtable论文我已没有那种初看到GFS后感到十分惊艳的感觉了，可能是由于这段时间自己在分布式相关的学习越来越深入，加上Bigtable的思想本身就融入了现代分布式的方方面面，所以很多内容我都习以为常了，比如SSTable之类的（我第一次听说原来SSTable是在Bigtable中被提出来的）。还有一点，Bigtable不是列式存储数据库，而是宽列式。

[原文链接](https://research.google/pubs/bigtable-a-distributed-storage-system-for-structured-data/)

## 模型

Bigtable就是经典的KV存储数据库，但它的key包含多个信息。

$$
(row:string, column:string,time:int64) → string
$$

对于每一行，任何读写操作都是原子的。而一张表的所有数据并不会存放在一起，而是会一个范围一个范围的分开，每个范围叫做一个tablet，是分布式和负载均衡的最小单元。为了良好的空间局部性，我们在将网址作为key的时候习惯倒过来写，这样相同根域名的内容可以挨在一块。

对于列，每个key长成$family:qualifier$的形式。列的key会被分组成为column families，这也是访问控制的最小单元。一个column family示例是language，该family用于存储网页的编写语言。我们在该family中仅使用一个column key，该key用于存储每个网页的language ID。

由(row, column(family:qulifier))我们可以定位到一个cell，但此时还没结束。一个cell中存储了多个时间戳的数据（即一个数据在不同时间的版本）。cell中的数据是按时间戳倒序排列来保证能尽快读到最新的数据。Bigtable有GC机制，可以让我们只保存最近n条数据。

所以，要在Bigtable精确找到一条数据，我们需要这样指定信息：

```c++
// Open the table
Table *T = OpenOrDie("/bigtable/web/webtable");
// Write a new anchor and delete an old anchor
RowMutation r1(T, "com.cnn.www");
r1.Set("anchor:www.c-span.org", "CNN");
r1.Delete("anchor:www.abc.com");
Operation op;
Apply(&op, &r1);
```

```c++
Scanner scanner(T);
ScanStream *stream;
stream = scanner.FetchColumnFamily("anchor");
stream->SetReturnAllVersions();
scanner.Lookup("com.cnn.www")
for (; !stream->Done(); stream->Next()) {
  printf("%s %s %lld %s\n",
    scanner.RowName(),
    stream->ColumnName(),
    stream->MicroTimestamp(),
    stream->Value());
}
```

以上代码是论文提供的API示例。

## 基建

Bigtable依赖[GFS](./GFS.md)来存储日志和文件，存储格式被称作SSTable。SSTable通常在末尾有一个block index，方便我们可以通过二分查找快速定位到对应的block。

Bigtable的依赖于Chubby服务，一个使用了Paxos算法的分布式锁服务。Bigtable主要用Chubby来保证master的唯一性、存储数据的引导加载位置、管理tablet server、存储schema、存储访问控制信息。如果Chubby宕机，Bigtable也会不可用。好在实际情况有多个Bigtable实例和多个Chubby实例，服务挂掉的概率很低。

## 实现

Bigtable分为三个部分：client、master server、很多个tablet server。如前所述，这是个很经典的单主模式。联想回到GFS，实际数据的移动并不经过master节点，master节点只负责“指挥交通”。

我们采用类似于B+树的三级层次结构来存储tablet的位置信息。第一层是root tablet的位置信息，存在Chubby中，包含一个METADATA表存放所有所有tablet信息。root tablet就是METADATA表的第一项，但特殊的是它永远不会被分裂，这是为了保证tablet位置层级数不会超过3。client会缓存tablet位置信息，如果缓存脏了，那么它会递归地向上遍历tablet位置层级结构。即便这些操作都不经过GFS，全部在内存中，但我们还是希望它更快，所以client会预取tablet的位置信息。

Bigtable的数据被持久化在GFS中。每次对数据的更改操作都会写入一个commit log和redo records。这些先被存储在内存中一块有序缓冲区叫做memtable。如果要恢复一个tablet，就先读它的元数据，包含构成tablet的SSTable列表以及一组redo point。

memtable有大小和数量上限，空间不够的话他们的数据就会被写进SSTable。这些压缩操作太过经典，不过多赘述，总之是可以在后台异步完成。这样的数据存储格式十分适合写多读少的应用，受LFS影响深远。

## 改进

这里只挑部分说。

Bigtable中压缩的最小单元是SSTable中的block。虽然这样会损失一点可压缩空间，但是每次读取我们就不需要解压缩整个文件。许多client采用两阶段定制压缩方案。第一阶段采用Bentley和McIlroy提出的方案，该方案在较大的窗口内对较长的共同字符串进行压缩。第二阶段则采用一种快速压缩算法，该算法在数据的小型16KB窗口内搜索重复序列。实际证明这两种算法性能都很好，尤其是当我们在Bigtable中存储同一值的多个版本时。

为了提升读取性能，Bigtable使用了两级缓存。Scan Cache是一种更高层次的缓存，它缓存了由SSTable接口返回给tablet server代码的键值对。Block Cache是一种较低层次的缓存，它缓存了从GFS中读取的SSTable block。前者适合频繁读取相同数据的应用（时间局部性），后者适合频繁读取临近数据的应用（空间局部性）。

如果我们将每个tablet的commit log存在分开的日志文件中，GFS受不了庞大的兵法写入。所以我们尝试使用单个日志文件，可这又会造成日志恢复的缓慢（毕竟我们要先找到自己的日志在哪）。所以Bigtable通过将commit log按照key排序，方便查找对应日志。每个tablet server有两个日志写入线程，这样当其中一个线程性能表现不佳时，另一个可以及时顶上。

当master将tablet移动时，源tablet server会首先做一次最小压缩，做完后会再做一次简化版的压缩，来将后续到达还未压缩的数据压缩。在第二次小型压缩完成后，tablet即可加载到另一台tablet server上，且无需对日志条目进行任何恢复操作。
