# 10. Haskell 与大数据

我们已经在第 8 章中讨论过大数据。在本章中，我们将更深入地概述大数据及其面临的挑战。本章涵盖数据的生成方式，并介绍大数据中使用的一些工具和方法，同时展示一个 Haskell 中的 MapReduce 示例。

## 关于大数据的更多内容

通常，在处理数据时，我们主要需要完成四个步骤：数据的生成、采集、存储和分析（后者将在“Haskell 中的 MapReduce”一节中介绍）。

### 数据生成

大数据的第一个阶段是数据的生成。互联网上充满了数据。我们随处可见：搜索记录、不同论坛的帖子、对话记录等等。通过分析互联网上的数据，我们可以学到很多东西。单独来看，我们可以发现一个用户的习惯；但整体来看，通过情感分析，我们可以发现不同的趋势、习惯，甚至情感特征。这些数据复杂且多样，因为它们来自全球不同的地点，且来源分布广泛。目前，大数据的主要来源包括：来自公司的运营和商业数据、来自物联网（IoT）的物流和传感器数据、社交平台数据，以及来自研究领域的数据等。传统 IT 架构和基础设施无法处理如此规模的数据，传统系统也无法对其进行分析。

#### 公司数据

2013 年，`IBM` 发布了一份名为《大数据在现实世界中的应用》的分析报告，得出的结论是：大数据的一个重要来源是企业，其数据涉及商业或分析数据。其中大部分是静态的，属于历史数据，结构清晰，由关系数据库管理系统（`RDBMS`）处理。其中重要的一部分是内部数据，包括生产、库存、销售和财务数据。

过去几年中，已经产生了大量数据。据预测，企业产生的数据每 1.2 年翻一番。因此，需要能够实时处理数据的系统，这样这些数据才有价值。亚马逊就是一个很好的例子，它执行大量的终端操作（数百万个订单），并且每天有超过 50 万次查询。其他例子还包括沃尔玛或 `Akamai`。

#### 物联网数据

物联网是另一个重要的数据生成源。近年来，传感器的使用量有所增加。智慧城市、工业企业、农业、医疗记录等领域产生了大量数据。物联网生成的数据具有以下特性：

- **大规模**：采用分布式部署来处理海量数据。
- **多样性**：数据从不同的设备（个人电脑、笔记本电脑、平板电脑、智能手机等）采集，因此天生具有多样性。
- **时空关联性**：传感器生成的数据可以进行地理定位，并附带生成时间。这在统计和分析中非常有用，可以提供关于特定地理区域的精确信息。

#### 生物医学数据

通过创建智能、有效且精确的模型和理论环境，可以更好地理解生物过程。这类数据非常有用，因为它可用于预测、判断系统状态，甚至辅助决策。大数据在生物医学领域有许多应用；例如，在人类基因组计划中，由基因测序产生的数据会根据应用需求（不同化学产品的组合、诊断、个体治疗等）进行特殊分析。对一个人体基因进行测序所收集的原始数据总量可达 `100,600 GB`。

#### 其他领域的数据生成

通过开发能够轻松获取易于分析数据的技术和方法，各个研究领域都取得了诸多进步。以下是收集了大量数据的科学领域示例。

- **生物学**。`GenBank` 数据库包含核苷酸序列。每两个月会发布一次新数据。根据 `GenBank` 网站 (`https://www.ncbi.nlm.nih.gov/genbank`) 的信息：“`GenBank` 第 218.0 版 (2017 年 2 月 13 日) 包含 199,341,377 条传统记录，涵盖 228,719,437,638 个碱基对的序列数据。此外，还有 409,490,397 条 `WGS` 记录，包含 1,892,966,308,635 个碱基对的序列数据；151,431,485 条 `TSA` 记录，包含 133,517,212,104 个碱基对的序列数据；以及 1,438,349 条 `TLS` 记录，包含 636,923,295 个碱基对的序列数据。……未经压缩的 `GenBank` 第 216.0 版平面文件需要约 `818 GB`（仅序列文件）的存储空间。”
- **天文学**。斯隆数字巡天项目 (`SDSS`)，作为天文学领域规模最大的项目，自 2008 年以来已生成 `25 TB`（`1 TB = 1 000 000 000 000 字节`）的数据；但随着其望远镜图像质量的提升，预计每晚收集的数据量将超过 `20 TB`。
- **物理学**。大型强子对撞机（2008 年 `Atlas` 项目）每秒生成 `2 PB`（`1 PB = 1 000 000 000 000 000 字节`）的数据；一年内，它收集了 `10 TB` 的运行数据。

### 数据收集

数据生成后，下一步是从不同来源进行收集。以下是数据收集的方法。

- **日志文件**。代表数据来源的系统会在特定时间自动生成日志文件。通常，日志文件包含有关该系统活动的信息。例如，`Web` 服务器通常有三种类型的日志文件，其中包含用户行为的信息：公共格式 (`NCSA`)、扩展格式 (`W3C`) 和 `IIS` 格式 (`Microsoft`)——全部采用 `ASCII` 格式。有时，日志信息会存储在数据库中，因为查询效率更高。此外，日志信息可能是财务数据或网络流量数据。
- **检测**。使用传感器检测特定类型的数据，并通过信道将其传输到收集站点。
- **数据收集技术**。包括网络爬虫（用于搜索系统，下载并存储网页）、分词系统、任务系统和索引系统。

我们不会继续讨论数据如何传输到存储系统。接下来，我们将讨论一些用于大数据存储的工具。

### 数据存储

在大数据中，数据存储的主要方法是分布式存储系统，该系统利用更多服务器进行数据存储和数据副本复制。通常，数据被分割成较小的部分，存储在不同的服务器上。存储系统至少需要具备以下特性。

- **一致性**。确保同一原始数据的所有副本保持一致。
- **可用性**。确保数据随时可用，即使在服务器或虚拟机发生故障时也是如此。这就是数据被分割并且同一数据的副本存储在不同位置的原因。
- **容错性**。确保即使在网络故障的情况下，数据仍然可用且可管理。

大数据存储系统在架构顶层有三个层次。

- **文件系统**。表示存储系统上文件的命名方式、存储的逻辑位置、检索方式等。文件系统的例子包括 Google 的 `GFS`（Google 文件系统）和 `Colossus`。`HDFS`（Hadoop 分布式文件系统）和 `Kosmosfs` 是源自 `GFS` 的开源系统，此外还有微软的 `Cosmos`、脸书的 `Haystack` 等。
- **传统数据库**。是以便于操作为目的组织起来（通常存储在表中）的数据集合。然而，在最近几年，非关系型的 `NoSQL`（不仅仅是 `SQL`）数据库正被越来越多地使用。它们的目标是处理大规模分布式数据。你将在下一小节中看到一些 `NoSQL` 数据库的例子。
- **编程模型**。代表用于创建软件应用程序的一组概念。`MapReduce` 是这种编程模型的一个著名例子。

#### 数据库技术

由于传统数据库系统无法处理大数据，因此开发了 `NoSQL` 数据库系统来应对这一挑战，并且它们已成为大数据的核心组成部分。`NoSQL` 数据库分为三类。

- **键值数据库**。是一种基本的数据模型，其中数据与对应的键一起存储。这些键是唯一的，查询基于其值进行。此类数据库的例子包括亚马逊使用的 `Dynamo`，以及领英使用的 `Voldemort`。
- **列式数据库**。与传统数据库相似，但它们的重点是对列（而非行）进行查询。例子包括 Google 的 `BigTable`；最初由脸书开发、现为开源的 `Cassandra`；以及 `BigTable` 的开源版本 `HBase` 和 `HyperTable`。`HBase` 的编程语言是 `Java`，它是 `Apache Hadoop` 的一个组件。
- **文档型数据库**。允许你存储复杂数据，同时也提供为数据存储键的功能。例子包括以二进制 `JSON` (`BSON`) 形式存储数据的 `MongoDB`、`SimpleDB`，以及用 `Erlang` 编写的 `Apache CouchDB`。

#### 模型与工具

正如你所看到的，大数据是以分布式方式存储的、大量复杂的数据。经典的并行模型（消息传递接口 (`MPI`)、开放多处理 (`OpenMP`)）无法很好地处理大数据，因此需要开发另一种模型。以下是大数据中最常用的模型和系统。

- **MapReduce**。这个编程模型非常简单，但在拥有许多 `PC` 集群的大规模计算中非常有用。`MapReduce` 只有两个主要函数：`map` 和 `reduce`，这些函数需要由程序员编写。`map` 函数的输入是一个键值对列表，输出是一个中间列表。下一步是合并具有相同键的值，并传输给 `reduce` 函数，其任务是简化输入维度，最终生成一个更小的列表。
- **Dryad**。主要结构是一个有向无环图，其中顶点代表程序，边代表通道。操作在节点上执行，数据通过通道发送。
- **All-Pairs**。该模型专门为生物特征识别、生物信息学和数据挖掘而开发。简而言之，其主要方法是根据给定的函数，比较来自不同数据集的成对元素。

-   `Pregel`。由谷歌开发，旨在处理大规模图数据。`Dryad` 和 `Pregel` 之间还有其他区别，但就并行性而言，区别在于：在 `Pregel` 中，用户函数在一个超步内并发地在多个顶点上执行；而在 `Dryad` 中，顶点在一个阶段内并发地执行。

### Haskell 中的 MapReduce

本节中的示例属于 [`http://www.well-typed.com/blog`](http://www.well-typed.com/blog) 的作者。如你所见，MapReduce 处理键值对形式的数据，这些键值对是在两个函数上应用压缩后的此类对的列表后产生的。在 Haskell 中，该算法的类型如下：

```
-- Map-Reduce 骨架的类型（由用户提供）

data MapReduce k1 v1 k2 v2 v3 = MapReduce {

    mrMap    :: k1 -> v1 -> [(k2, v2)]

  , mrReduce :: k2 -> [v2] -> v3

}

-- 由驱动器实现的 Map-Reduce 骨架

localMapReduce :: Ord k2 => MapReduce k1 v1 k2 v2 v3 -> Map k1 v1 -> Map k2 v3
```

最初，一个映射（map）是键值对的形式，其中键的类型为 `k1`，值的类型为 `v1`。通过使用“Map”（即 `mrMap`），这些键值对被转换为一个键值对列表，其中键的类型变为 `k2`，值的类型变为 `v2`。一个重要的观察结果是，生成的列表中可能包含多个具有相同键的键值对，这在实际中是非常可能的。MapReduce 驱动器将所有具有相同键的值聚合在一起，然后，“Reduce”（`mrReduce`）将类型为 `v2` 的值列表归约为一个类型为 `v3` 的单个值。

假设我们想要统计多个文档中的单词数量；也就是说，我们想要将 MapReduce 的 `FilePath` `Document` 转换为 `Word Frequency`。让我们使用以下代码。

```
{-# LANGUAGE TupleSections #-}

countWords :: MapReduce FilePath Document Word Frequency Frequency

countWords = MapReduce {

    mrMap    = const (map (, 1) . words)

  , mrReduce = const sum

}
```

接下来，我们使用 Cloud Haskell 的主从（master-slave）方法，其中从节点处理 Map 任务，任务通过工作窃取（work stealing）机制进行分发。Reduce 仅在单台机器上执行，因此不会被分发。在下面的单词计数示例中，MapReduce 的实现是单态的。因此，从节点需要执行的任务使用的是 MapReduce 骨架中的 `mrMap`。

```
mapperProcess :: (ProcessId, ProcessId, Closure (MapReduce String String String Int Int))

             -> Process ()

mapperProcess (master, workQueue, mrClosure) = do

    us <- getSelfPid

    go undefined mr

  where

    mr = unClosure mrClosure

    go :: ProcessId -> MapReduce String String String Int Int -> Process ()

    go us mr = do

        [match $ \(key, val) -> send master (mrMap mr key val) >> go us mr

        , match $ \()         -> return ()

        ]

    ]

remotable ['mapperProcess]
```

我们观察到，从节点需要一个 MapReduce 骨架的 `Closure`（闭包），但由于它包含函数，因此不可序列化。

以下是主节点的实现。

```
distrMapReduce :: Closure (MapReduce String String String Int Int)

               -> [NodeId]

               -> Map String String

               -> Process (Map String Int)

distrMapReduce mrClosure mappers input = do

    mr <- unClosure mrClosure

    master <- getSelfPid

    workQueue <- newEmptyMVar

    -- 将工作分配给映射器

    forM_ (Map.toList input) $ \kv -> putMVar workQueue kv

    -- 生成从节点

    forM_ mappers $ \nid -> do

        them <- spawn nid ($(mkClosure 'mapperProcess) (master, workQueue, mrClosure))

        -- （可选择）记录它们

    -- 等待部分结果

    partials <- replicateM (Map.size input) expect

    -- 在此节点上进行归约

    return (reducePerKey mr . groupByKey . concat $ partials)
```

以下是实现的其余部分，其中完成了单词的计数。

```
countWords_ ::  MapReduce FilePath Document Word Frequency Frequency

countWords_  = countWords

remotable ['countWords_]

distrCountWords :: [NodeId] -> Map FilePath Document -> Process (Map Word Frequency)

distrCountWords = distrMapReduce ($(mkClosure 'countWords_) ())
```

接下来，我们展示另一个示例，它使用 MapReduce 方法实现了 k-means 算法。k-means 算法将一组元素分类到 n 个类别中。它会执行若干次迭代，直到收敛为止。

-   该算法有 n 个簇中心。集合中的每个点选择一个中心，使得该点与中心之间的距离最小。
-   对于每个新簇，计算其新的中心。

初始中心可以随机选择。

当然，初始中心的选择会对结果产生影响。图 10-3 对相同的点集应用了相同的 k-means 算法，但使用了不同的初始中心。

MapReduce 用于 k-means 算法的一次迭代。每个映射节点上的任务是 k-means 算法的第一步。在归约步骤中，计算簇的新中心。

```
type Point    = (Double, Double)

type Cluster  = (Double, Double)

average :: Fractional a => [a] -> a

average xs = sum xs / fromIntegral (length xs)

distanceSq :: Point -> Point -> Double

distanceSq (x1, y1) (x2, y2) = a * a + b * b

  where

    a = x2 - x1

    b = y2 - y1

nearest :: Point -> [Cluster] -> Cluster

nearest p = minimumBy (compare `on` distanceSq p)

center :: [Point] -> Point

center ps = let (xs, ys) = unzip ps in (average xs, average ys)

kmeans :: Array Int Point -> MapReduce (Int, Int) [Cluster] Cluster Point ([Point], Point)

kmeans points = MapReduce {

    mrMap    = \(lo, hi) cs -> [ let p = points ! i in (nearest p cs, p)

                               | i <- [lo..hi] ]

  , mrReduce = \c ps -> (ps, center ps)
```

## 多态实现

之前，我们更改了`distrMapReduce`的类型，因为在单词计数示例中需要匹配`MapReduce`骨架的类型。我们可以在不改变实现的情况下更改类型。以下是`distrMapReduce`的多态版本。

```haskell
distrMapReduce :: (Serializable k1, Serializable v1, Serializable k2,
Serializable v2, Serializable v3, Ord k2)
=> Closure (MapReduce k1 v1 k2 v2 v3)
-> [NodeId]
-> ((Map k1 v1 -> Process (Map k2 v3)) -> Process a)
-> Process a
```

不过，这个泛化方案存在一个小问题。让我们以通用形式来思考映射器。它们需要做什么？乍一看，它应该期望接收具有特定类型的消息。为了进行类型匹配，它需要了解类型`(k1, v1)`的一些信息。下一步，当消息到来时，它将一个类型为`[(k2, v2)]`的列表发送给主节点。只有当映射器知晓如何序列化类型为`[(k2, v2)]`的值时，这才有可能实现。

`distrMapReduce`从`Serializable`类型类的约束中获取这些信息。不幸的是，在 Haskell 中没有明确的方法来处理这些参数，更不用说提供一种将它们序列化并发送到映射器节点的方式了。不过，我们可以将类型类约束定义为一个显式的字典。

```haskell
data SerializableDict a where
SerializableDict :: Serializable a => SerializableDict a
```

类型为`SerializableDict`的对象不能直接被序列化，但静态的`SerializableDict`可以。因此，序列化的定义变为：

```haskell
distrMapReduce :: forall k1 k2 v1 v2 v3 a.
(Serializable k1, Serializable v1, Serializable k2,
Serializable v2, Serializable v3, Ord k2)
=> Static (SerializableDict (k1, v1))
-> Static (SerializableDict [(k2, v2)])
-> Closure (MapReduce k1 v1 k2 v2 v3)
-> [NodeId]
-> ((Map k1 v1 -> Process (Map k2 v3)) -> Process a)
-> Process a
```

这或许有些复杂，但变更点在于需要静态类型信息来将这类信息传输到映射器。我们省略了具体实现。可以在`distributed-process-demos`包中找到它；基本原理在`distributed-static`包的文档中有说明。

`distrMapReduce`的多态版本与单态版本面临同样的困难；例如，“分布式单词计数”可以按如下方式实现。

```haskell
dictIn :: SerializableDict (FilePath, Document)
dictIn = SerializableDict
dictOut :: SerializableDict [(Word, Frequency)]
dictOut = SerializableDict
countWords_ :: () -> MapReduce FilePath Document Word Frequency Frequency
countWords_ () = countWords
remotable ['dictIn, 'dictOut, 'countWords_]
distrCountWords :: [NodeId] -> Map FilePath Document -> Process (Map Word Frequency)
distrCountWords mappers input =
distrMapReduce $(mkStatic 'dictIn)
$(mkStatic 'dictOut)
($(mkClosure 'countWords_) ())
mappers
(\iteration -> iteration input)
```

创建必要的`SerializableDict`很容易（`SerializableDict`只有一个构造函数，且不接收任何参数！）。请注意，单词计数器只调用了一次迭代函数；这在分布式 k-means 中并不适用。

## 分布式 k-means

以下展示 k-means 的分布式版本。与最初的（本地）实现相比，修改不多：新增了`go`，其余部分（`segments`、`dividePoints`、`pointsPerMapper`和`numPoints`）展示了如何将每个分段发送到映射器对应的节点。

起点是`Map (Int, Int) [Cluster]`。输入集合包含分段信息，该映射中的键对应这些分段。例如，键`(20, 39)`表明映射器应对`[20..39]`范围内的点计算簇。当前中心就是此映射中的值。

接下来，会得到一个类型为`[(Cluster, Point)]`的列表，其中包含点与簇之间的关联。在归约步骤中，会创建`Map Cluster ([Point], Point)`。它提供了每个簇的点集及其中心。

此实现仅允许 k-means 算法进行单次迭代，但在实际应用中，我们需要迭代多次。以下是支持多次迭代的版本。

```haskell
localKMeans :: Array Int Point

             -> [Cluster]

             -> Int

             -> Map Cluster ([Point], Point)

localKMeans points cs iterations = go (iterations - 1)

  where

    mr :: [Cluster] -> Map Cluster ([Point], Point)

    mr = localMapReduce (kmeans points) . trivialSegmentation

    go :: Int -> Map Cluster ([Point], Point)

    go 0 = mr cs

    go n =  mr $ snd (Map.elems $ go (n-1))

trivialSegmentation :: [Cluster] -> Map (Int, Int) [Cluster]

trivialSegmentation cs' = Map.fromList [(bounds points, cs')]
```

你已经注意到，每次迭代中的点集保持不变；但它应该由映射节点进行分发。以下是该示例中主进程的任务。

-   初始化映射器
-   管理 MapReduce 过程
-   终止映射器

`distrMapReduce`的类型被修改为：

```haskell
distrMapReduce :: Closure (MapReduce (Point, Point) [Cluster] Cluster

               Point ([Point], Point))

               -> [NodeId]

               -> ((Map (Point, Point) [Cluster] ->

                    Process (Map Cluster ([Point], Point))) -> Process a)

               -> Process a
```

在这段代码中，`distrMapReduce mrClosure mappers p`，进程`p`用于管理 map-reduce 任务。

这种修改很有用，但整个点集会被传输到所有节点，即使每个节点只对其中的子集进行操作。作为提示，MapReduce 驱动器需要进行泛化。

# 总结

在本章中，你了解了：

*   数据（来自结构化和非结构化数据集）为提取相关信息所需经历的各个阶段。

*   MapReduce 编程模型在 Haskell 中的两个示例。

```
dictIn :: SerializableDict ((Int, Int), [Cluster])
dictIn = SerializableDict
dictOut :: SerializableDict [(Cluster, Point)]
dictOut = SerializableDict
remotable ['kmeans, 'dictIn, 'dictOut]
distrKMeans :: Array Int Point
-> [Cluster]
-> [NodeId]
-> Int
-> Process (Map Cluster ([Point], Point))
distrKMeans points cs mappers iterations =
distrMapReduce $(mkStatic 'dictIn)
$(mkStatic 'dictOut)
($(mkClosure 'kmeans) points)
mappers
(go (iterations - 1))
where
go :: Int
-> (Map (Int, Int) [Cluster] -> Process (Map Cluster ([Point], Point)))
-> Process (Map Cluster ([Point], Point))
go 0 iteration = do
iteration (Map.fromList $ map (, cs) segments)
go n iteration = do
clusters <- iteration (Map.fromList $ map (, cs) segments)
go (n - 1) iteration
segments :: [(Int, Int)]
segments = let (lo, hi) = bounds points in
dividePoints (hi - lo + 1) 0
dividePoints :: Int -> Int -> [(Int, Int)]
dividePoints pointsLeft offset
| pointsLeft <= pointsPerMapper = [(offset, offset + pointsLeft - 1)]
| otherwise = let offset' = offset + pointsPerMapper in
(offset, offset' - 1)
: dividePoints (pointsLeft - pointsPerMapper) offset'
pointsPerMapper :: Int
pointsPerMapper =
ceiling (toRational numPoints / toRational (length mappers))
numPoints :: Int
numPoints = let (lo, hi) = bounds points in hi - lo + 1
```