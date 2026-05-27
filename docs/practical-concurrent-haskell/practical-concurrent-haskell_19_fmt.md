# 13. 为 Hadoop Streaming 性能设计共享内存方法

本章讨论 Hadoop 和 Hadoop Streaming。它介绍了一种改进的 streaming 模型以及 Hadoop Streaming 的示例。

## Hadoop

Hadoop 是一个用 Java 编写的开源框架，实现了简单的编程模型。它用于以分布式方式处理集群上的海量数据集。Hadoop 应用程序基于共享存储和集群上的计算。Hadoop 的设计允许你从一台服务器扩展到数千台，每台机器都拥有自己的本地存储和计算能力。

Hadoop 架构（见图 13-1）包含以下组件。

*   `Hadoop Common`：其他 Hadoop 模块所需的 Java 库和工具。也包括启动 Hadoop 的文件。
*   `Hadoop YARN`：该框架负责调度任务并管理集群资源。
*   `Hadoop 分布式文件系统（HDFS）`：此文件系统允许对应用程序数据进行高吞吐量访问。
*   `Hadoop MapReduce`：这是基于 YARN 的系统，用于并行处理数据集。

![A431532_1_En_13_Fig1_HTML.gif](img/A431532_1_En_13_Fig1_HTML.gif)

图 13-1。Hadoop 架构（图片来自 `http://hadoop.apache.org`）

### 关于 MapReduce 的更多信息

Hadoop MapReduce 是 Hadoop 软件产品的一部分，它允许你编写应用程序，在拥有数千个节点的大型集群上并行处理大数据。我们之前已经简要介绍过 MapReduce。只需要执行两个程序。

*   `Map` 任务，将输入转换为一组（键，值）对。
*   `Reduce` 任务，将一个 `map` 任务的输出作为输入，并将初始的一组数据对缩减为一组更小的数据对。

你需要记住，`map` 总是第一个任务，随后是 `reduce`。通常，输入和输出存储在文件系统中。该框架负责调度和监控任务，当任务失败时，会重新执行。

在 `MapReduce` 框架中，集群的每个节点上都有一个主节点 `JobTracker` 和一个从节点 `TaskTracker`。`JobTracker` 管理资源，并调度和监控从节点的作业任务。从节点执行从主节点接收的任务，并定期向主节点发送任务状态。`JobTracker` 是 `MapReduce` 的关键点，因为如果它发生故障，其对应的作业将会中断。

### Hadoop 分布式文件系统

Hadoop 可以直接与多种分布式文件系统协同工作，但其特有的文件系统是 Hadoop 分布式文件系统（`HDFS`）。`HDFS` 的基础是 Google 文件系统（`GFS`）。它是专门为在拥有数千个节点的集群上运行而创建的。

`HDFS` 的架构基于主从模型，其中主节点只有一个 `NameNode`，其任务是管理文件系统的元数据；但有一个或多个从节点 `DataNode`，数据实际存储在这些节点上。在 `HDFS` 中，一个文件被分割成多个块，这些块存储在多个 `DataNode` 中。`NameNode` 决定块在 `DataNode` 上的分布。它还向 `DataNode` 发送指令以创建、删除或复制块。`DataNode` 在文件系统中执行读写操作，并根据接收到的指令创建、删除和复制块。如果没有在其他机器上设置 `SecondaryNameNode`（不同于 `NameNode`），文件系统将离线；但 `DataNode` 会在多台服务器上进行复制。不建议将 `DataNode`、`JobTracker` 和 `TaskTracker` 托管在同一系统上。

与其他文件系统一样，`HDFS` 提供了一个 shell 和命令，用于建立用户与 `HDFS` 之间的交互。以下是一个使用 `mkdir` 命令创建新目录的示例。

*   以下是 `mkdir` 的完整定义，其中 `-p` 选项表示该目录是沿 `path` 的一个父目录。
    ```
    hadoop fs -mkdir [-p]
    ```
*   以下是一些示例（来自官方文档）。
    ```
    hadoop fs -mkdir /user/hadoop/dir1 /user/hadoop/dir2
    hadoop fs -mkdir hdfs://nn1.example.com/user/hadoop/dir hdfs://nn2.example.com/user/hadoop/dir
    ```

完整的 shell 命令列表请参见 `https://hadoop.apache.org/docs/r2.7.2/hadoop-project-dist/hadoop-common/FileSystemShell.html`。

### Hadoop 的工作原理

Hadoop 按以下三个阶段工作。

#### 阶段 1

用户或应用程序为特定进程向 Hadoop 提交一个 Hadoop 作业客户端，提供以下信息。

*   输入和输出文件在 `HDFS` 中的存储位置。
*   需要以 JAR 格式提供的 Java 类，其中实现了 `map` 和 `reduce` 函数。
*   作业配置，当为特定作业设置不同参数时获取该配置。

#### 阶段 2

作业由 Hadoop 作业客户端提交。作业客户端为 `JobTracker` 提供配置，`JobTracker` 的工作方式如“关于 MapReduce 的更多信息”部分所述。`JobTracker` 按一定时间间隔向作业客户端发送状态和诊断信息。

#### 阶段 3

任务由 `TaskTrackers` 按照 `MapReduce` 的实现执行。`reduce` 的输出存储在文件系统的输出文件中。

## Hadoop Streaming

`Hadoop Streaming` 是 Hadoop 提供的一组附加工具，用于开发非 Java 语言编写的应用程序。简而言之，该工具会创建一个 `MapReduce` 作业，并将其提交到合适的集群。该工具还会监控作业的运行状态，直至其完成。其中有一个 Streaming JAR（Java 归档文件）充当着代码（来自非 Java 语言）和将脚本转换为 `MapReduce` 作业之间的桥梁。

用于 mapper 的 `Hadoop Streaming` 工作方式如下：mapper 接收一个脚本，当每个 mapper 初始化时，该脚本作为独立进程启动。当 mapper 任务运行时，输入被转换为行，然后发送到该进程的标准输入（`STDIN`）。同时，从标准输出（`STDOUT`）收集面向行的输出。收集到的行被转换为特定的 map/reduce 键值对，并作为 mapper 的输出。默认约定是，第一个字符到第一个制表符之间的字符表示键，该行剩余的字符表示值（制表符本身被排除）。如果没有制表符这种特殊情况，则表示没有值，整个行被视为键，值为空。此设置也可以自定义。

`Hadoop Streaming` 的 reduce 部分工作方式如下：reducer 接收一个脚本，然后每个 reducer 将脚本作为独立进程启动；之后，reducer 初始化。过程大致相反：键值对被转换为行并发送到进程的 `STDIN`，同时收集 `STDOUT` 中面向行的输出。收集到的行被转换为键值对，作为 reducer 的输出。mapper 的默认设置如下：第一个字符到第一个制表符之间的字符表示键，剩余字符表示值。这也可以自定义。

在 mapper 处理过程中，作业被启动，通信通过外部管道完成。`clientIn` 和 `clientOut` 用于从外部进程接收数据或向其发送数据。Hadoop 的 `map` 函数由 `Hadoop Streaming` 接口中的 `PipperMapper` 调用。map 的工作方式如前所述。reduce 的机制与 map 非常相似。

`Hadoop Streaming` 非常有用，但其性能并不理想。一篇研究论文指出，性能不佳是由于管道技术造成的。研究发现，随着输入规模的增加，性能会急剧下降。

Hadoop 的工作负载非常高。例如，在一个 streaming 作业中，系统需要进行与键值对数量成比例的管道读写调用。因此，读写次数非常高，导致性能下降。

### 改进的 Streaming 模型

有一种改进的 streaming 模型，称为 `ShmStreaming`，由 Longbin Lai 等人在 2013 年 IEEE 第 27 届高级信息网络与应用国际会议 (AINA) 发表的论文《ShmStreaming: A Shared Memory Approach for Improving Hadoop Streaming Performance》中提出并实现。

对于 `ShmStreaming`，Hadoop 的源代码改动极小，从而避免了错误和意外行为。同时，对外部程序的改动也最小。

当你使用 `ShmStreaming` 时，只需稍微修改配置文件，设置 `stream.map.input=shm`、`stream.map.output=shm`、`stream.reduce.input=shm` 和 `stream.reduce.output=shm` 即可。

传统方法与`ShmStreaming`的区别在于，程序会创建一个`SMStream`对象，并使用它进行读写，而不是使用`stdin`和`stdout`。以下是`SMStream`的一个示例。

```
1: class SMStream {
2: public :
3: //使用缓冲区大小初始化共享内存
4: SMStream(intbufSize =4096) ;
5: ˜ SMStream () ;
6: //将缓冲区写入共享内存
7: int write (char_buf, int size);
8: //从共享内存读取数据到缓冲区
9: int read (char_buf, int size);
10: };
```

在上述代码片段中，`SMStream`是一个类，其所有元素都是公开的（任何人都可以访问）。第四行是类的构造函数，每当`SMStream`被实例化（即创建对象）时调用；第五行是类的析构函数，当`SMStream`对象不再使用时调用，以释放为该对象分配的资源。接下来是`write`函数，它将特定数量的元素写入共享内存缓冲区；然后是与其对应的`read`函数，它从缓冲区中读取特定数量的元素。

对共享内存的访问需要进行同步，通常使用锁，并借助需要系统调用和上下文切换的信号量来实现。这种方法比管道实现更昂贵，因为每次访问内存时，都需要执行两个必要的操作：加锁和解锁。请记住，每次访问内存时，只能对一个键值对进行一次读取或写入。因为 streaming 通信遵循单一读-单一写（SRSW）模型。一个自然的选择是使用 FIFO（先进先出）队列来存储读取器和写入器的位置。当写入器将`n`字节数据推入 FIFO 时，指针前进`n`个位置。读取器类似：当它完成读取时，另一个指针移动。这里不需要锁。以下是提出的算法，其中读取和写入使用忙等待实现。`readFIFO`和`writeFIFO`尝试从 FIFO 读取/写入特定字节数，并返回实际完成的字节数。

```
function READ(buf, n)
while n > 0 do
read =  readFIFO(buf, n)
n =  n − read;
end while
end function
function WRITE(buf, n)
while n > 0 do
written =  writeFIFO(buf, n)
n =  n − written;
end while
end function
```

使用 FIFO 避免了锁，但同步仍然是必要的。忙等待方法也可能导致性能下降，因为当缓冲区不为空时，读取器无法读取数据。同样，如果缓冲区已满，写入器也无法写入。对于 Hadoop 来说，这意味着 mapper 会多次用于写入，而 reducer 则等待读取。因此，必须使用一种必要的技术来阻塞并在稍后恢复执行。当没有数据可读时，读取器被阻塞，而写入器将数据推入 FIFO。或者，当缓冲区已满时，写入器被阻塞，此时读取器从 FIFO 中读取数据，写入器可以恢复工作。为此，使用了信号量。以下是这种方法的伪代码。

```
// 全局变量
int batch_size = CONSTANT
semaphore sem_full(0), sem_empty(0)
// FIFO 状态标志
bool empty = 1, full = 0
// FIFO 已满/为空的次数
int times_full = 0, times_empty = 0
// 测试 FIFO 是否为空或满的函数
is empty(), is full()
function READ_WAIT(buf, n)
if not compare_and_swap(empty, 0, is empty()) then
if compare_and_swap(full, 1, 0) then
times_full = 0
sem_post(sem_full) // 唤醒写入器
end if
sem_wait(sem_empty) // 等待写入器
end if
READ(buf, n)
if full then
times_full = times_full + 1
if times_full > batch_size then
times_full = 0
sem_post(sem_full)
end if
end if
end function
function WRITE_WAIT(buf, n)
if not compare_and_swap(full, 0, is full()) then
if compare_and_swap(empty, 1, 0) then
times_empty = 0
sem_post(sem_empty) // 唤醒读取器
end if
sem_wait(sem_full) // 等待读取器
end if
WRITE(buf, n)
if empty then
times_empty = times_empty + 1
if times_empty > batch_size then
times_empty = 0
sem_post(sem_empty)
end if
end if
end function
```

### Haskell 中的 Hadoop Streaming

本节介绍一些可用于 Haskell 的工具，以便与 Hadoop Streaming 进行集成。

#### Haskell-Hadoop 库

有多种方式可以在 Haskell 中实现 Hadoop Streaming。其中一种方法是使用 Haskell-Hadoop，这是 Paul Butler 为 Hadoop Streaming 作业提出的一个 Haskell 接口（`https://github.com/paulgb/haskell_hadoop`）。它安装起来很方便。你只需在命令提示符窗口中运行 `cabal install` 命令即可。导入时使用 `Hadoop.MapReduce`。

当然，程序员需要编写 `map` 和 `reduce` 函数，其函数签名如下所示。

```
type Map = String -> [String]
type Reduce = String -> [String] -> [String]
```

如你所见，输入和输出都是字符串，因此程序员需要进行一些解析工作。

当我们使用 Hadoop 运行程序时，需要使用 streaming JAR，以及已使用选项 `-m`（用于 mapper）和 `-r`（用于 reducer）编译好的程序。

```
/path-to-hadoop/bin/hadoop
jar /path-to-hadoop/contrib/streaming/hadoop-[version]-streaming.jar
-input /path-to-input/
-output /path-to-output/
-mapper "/path-to-mapreduce/mapreduce-program -m"
-reducer "/path-to-mapreduce/mapreduce-program -r"
```

你已经了解了 Hadoop 的工作原理，并且知道需要提供输入和输出文件。

该库的作者指出，制表符用于分隔键（key）和值（value），而换行符则用于分隔记录。

以下是 Haskell-Hadoop 库作者给出的一个非常简单的示例。

```
module Main where
import Hadoop.MapReduce (mrMain, Map, Reduce)
wfMap :: Map
wfMap = words
wfReduce :: Reduce
wfReduce key values =
return $ key ++ " " ++ (show $ length values)
main = mrMain wfMap wfReduce
```

在该示例中，统计了一个文档中单词的出现频率。单词是由空格字符分隔的所有非空格字符。输出包含一系列键值对，每行一个，格式为单词后跟其在文档中出现的次数。

#### Hadron

另一种基于 Haskell 的 Hadoop Streaming 实现方案是名为 Hadron（[`https://github.com/Soostone/hadron`](https://github.com/Soostone/hadron)）的项目，由 Soostone 的研究人员提出。它比 `Haskell-Hadoop` 更复杂，但同时也更易于使用。本节将介绍 Ozgun Ataman 在其演讲“用 Haskell 征服 Hadoop”（[`https://vimeo.com/90189610`](https://vimeo.com/90189610)）中提供的示例。

以下是 Hadron 的一些特性。

- 通过 Streaming 接口将 Haskell 与 Hadoop 绑定。
- 它分多个步骤编排 Hadoop 作业，因此程序员无需手动调用 Hadoop。
- 程序员可以在 Hadoop 支持的每个系统上与输入或输出进行交互。
- MapReduce 步骤是完整类型化的。

- 它在 `Controller` 模块中包含了用于不同任务的组合子。
- 它内置了对不同类型连接操作的支持。

它包含三个模块：`Hadron.Basic`（单步 MapReduce）、`Hadron.Controller`（多阶段 MapReduce 作业）和 `Hadron.Protocol`（通过 `Protocol` 类型定义数据编码和解码的策略）。

现在我们来简要谈谈 Hadron 的一些要素。

Lens 对 Hadron 的开发至关重要。它们可以在 `lens` 包中找到，并可以作为 `Data.Lens` 导入。关于 Lens 的全面描述，可以参考 Simon Peyton Jones 的演讲“Lenses: Compositional Data Access And Manipulation”以及 Alejandro Serrano Mena 的著作 *Beginning Haskell: A Project-Based Approach*（Apress, 2014）。简而言之，Lens 代表了函数式引用，允许你查看、构造和使用作用于复杂数据类型上的函数。一个简单的定义是，`lens` 是一个值，它表示复杂类型与其某个组件之间的映射。作为面向对象编程的类比，它们可以被看作是 Haskell 中的 getter 和 setter，但功能强大得多。它们之所以重要，是因为它们让程序员能够深入关注复杂的数据结构。它们被组织成一个合理的组合子库，并且在组合、失败、多重性、转换和表示方面具有通用行为。一个非常简单的 lens 例子是 `_1`，它只作用于对（pair）的第一个元素。

当我们拥有一个 `lens` 时，我们可以执行以下操作：查看子部分，通过更改子部分来更改整体，以及将 lens 与另一个 lens 组合以进行更深入的查找。在大型应用中使用 lens 的一个很好的例子是 `lens-aeson`，它用于查询和修改 JSON 数据。

在继续介绍 Hadron 之前，让我们看看一些使用 `lens` 的操作。

让我们以一位员工为例来定义以下类型。

```haskell
data ShortAddress = ShortAddress {
_nameOfStreet :: String,
_no :: Int
} deriving (Eq, Show)
data Employee = Employee {
_nameOfEmp :: String,
_salaryOfEmp :: Int,
_addressOfEmp :: ShortAddress
} deriving (Eq, Show)
employee = Employee "Alice" 1000 (ShortAddress "Broadway" 10)
```

如果我们想要关注某个结构的一个字段，我们需要两个函数：一个用于获取/返回字段的值，另一个用于更新被关注的字段。下面的函数接受一个结构和一个被关注的字段作为参数，并对该被关注的字段执行两个操作。

```haskell
data LensRecord structure field = LensRecord {
viewField :: structure -> field,
setField :: field -> structure -> structure
}
```

让我们定义一个关注员工姓名的 `lens`。

```haskell
nameOfEmployee :: LensRecord Employee String
nameOfEmployee = LensRecord {
viewField = nameOfEmp,
setField = \a s -> s {nameOfEmp = a}
}
```

现在我们来使用它。

```haskell
setField nameOfEmployee "Bob" employee
```

现在，让我们关注街道字段和员工的短地址。

```haskell
street :: LensRecord ShortAddress String
street = LensRecord {
viewField = nameOfStreet,
setField = \a s -> s { nameOfStreet = a}
}
addressOfEmployee :: LensRecord Employee ShortAddress
addressOfEmployee = LensRecord {
viewField = _addressOfEmp,
setField = \a s -> s { addressOfEmp = a}
}
```

接下来，让我们看看如何组合 `lens`。假设我们想要更改员工的街道。

```haskell
composeRecords :: LensRecord s1 s2 -> LensRecord s2 a -> LensRecord s1 a
composeRecords (LensRecord v1 s1) (LensRecord v2 s2) = LensRecord {
viewField = v2 . v1,
setField = \a s -> s1 (s2 a (v1 s)) s
}
```

这里有一些例子。

```haskell
viewField (composeRecords addressOfEmployee street) employee
"Broadway"
setField (composeRecords addressOfEmployee street) "Fifth Avenue" employee
Employee {_nameOfEmp = "Bob", _salaryOfEmp = 1000, _addressOfEmp = ShortAddress {nameOfStreet = "Fourth Avenue", _no = 120}}
```

现在让我们看看 `Hadron.Basic`，它只执行一个 MapReduce 步骤。其类型为：

```haskell
type Mapper a k b = Conduit a IO (k, b)
type Reducer k a r = Conduit (k, a) IO r
```

其思想如下：当输入到来时，我们希望能够逐行获取，然后解析写入操作以收集其中的一部分，直到我们希望遇到一个键/值对。我们可能需要一行、10 行或 15 行才能满足某个键/值对，因此我们需要对每个输入的灵活性来满足特定的键/值对。这就是使用 `Conduit` 的原因。如果它们被更改，作者能够防止程序在运行期间出现意外行为。

`Conduit`（[`https://hackage.haskell.org/package/conduit`](https://hackage.haskell.org/package/conduit)）接收类型为 `a` 的输入项，直到遇到一个键/值对，该键/值对包含键 `k` 和值 `b`。reducer 接收键类型 `k` 和类型为 `a` 的输入，并产生类型为 `r` 的结果。

这个过程不会发生在相同的物理节点上。它可能涉及数千个节点，在其上运行 mapper 并给出结果，这些结果将由集群中其他节点上的 reducer 进一步处理。

有几个用于与 Hadoop 通信的 MapReduce 选项。

```haskell
-- | 单步 MR 作业的选项。
data MROptions = MROptions {
_mroPart :: PartitionStrategy
-- ^ 期望的传入键分区段数。
, _mroComparator :: Comparator
, _mroNumMap :: Maybe Int
-- ^ map 任务数量；
, _mroNumReduce :: Maybe Int
-- ^ reduce 任务数量；
, _mroCompress :: Maybe String
-- ^ 是否使用压缩
, _mroOutSep :: Maybe Char
-- ^ 输出分隔符
}
```

最底层是 `mapReduce` 组合子，它接受一个 `Prism`（`lens` 库的一种序列化形式，基本上将传入数据转换为 `ByteString`，然后再从 `a` 转换回 `ByteString`；本质上它是一个编码器与解码器的结合）。来自 Haskell 的类型 `a` 的输入被编码成 `ByteString`，然后在节点间进行混洗。最终结果从 `ByteString` 转换回类型 `a`。除了 `Prism`，其他参数还包括一个 `map` 函数、一个 `reduce` 函数以及两个 IO 函数。

```haskell
mapReduce
:: MROptions
-> Prism' B.ByteString a
-- ^ map 和 reduce 阶段之间数据的序列化
-> Mapper B.ByteString CompositeKey a
-> Reducer CompositeKey a B.ByteString
-> (IO (), IO ())
mapReduce mro mrInPrism f g = (mp, rd)
where
mp = mapperWith mrInPrism f
rd = reducerMain mro mrInPrism g
```

以上所有内容都是针对单步 MapReduce 的。正如你所见，这里没有类型安全性，因为我们主要处理`ByteString`。下一步是解决输入/输出的类型安全问题。这个问题的答案是`Protocol`类型，它本质上是一个记录，知道如何将类型`a`转换为类型`b`以及反向转换。`conduit`在`IO`上运行，因此它可以执行任意转换，甚至可以处理二进制文件。

```
data Protocol b a = Protocol {
protoEnc :: Conduit a IO b
, protoDec :: Conduit b IO a
}
type Protocol' a = Protocol B.ByteString a
instance Category Protocol
```

以下是一些开箱即用的协议。

- `idProtocol`是协议的标识。

    ```
    idProtocol :: Protocol' B.ByteString
    idProtocol = id
    ```

- `linesProtocols`解析行。

    ```
    linesProtocol :: Protocol' B.ByteString
    ```

- `base64SerProtocol`：获取一个 Haskell 对象，将其序列化（使用`cereal`库），进行 base64 编码，并更改行协议以使其成为`ByteString`块。

    ```
    base64SerProtocol :: Ser.Serialize a => Protocol' a
    ```

- 用于归档或 CSV 文件的协议：

    ```
    gzipProtocol :: Protocol B.ByteString B.ByteString
    csvProtocol :: (CSV b a) => CSVSettings -> Protocol b a
    ```

关于`Protocol`的更多内容…

- 通过序列化，协议知道如何从目标读取数据以及向目标写入数据。

- `prismToProtocol`从 lens 的 prisms 进行转换。

- 当数据不包含换行符时，它们可以扩展到不同的专有数据格式。

接下来，应定义接口允许执行的不同基本操作。这些操作将以数据类型的形式呈现（即，使用广义代数数据类型方法）。数据声明是一种同时声明类型构造函数和数据构造函数的方法。让我们看一个例子。

```
data Either a b = Left a | Right b
```

上述代码声明了一个`Either`类型构造函数和两个数据构造函数：`Left`和`Right`。在 Haskell 中，经典函数使用数据构造函数。

```
isLeft (Left a) = True
isLeft (Right b) = False
```

这等同于

```
type X a = Either a a
```

声明了一个名为`X`的类型函数；它有一个名为`a`的参数，该参数需要是某种类型，并且`X`返回某种类型。该函数不用于数据值，但可用于类型值。混合使用声明为“`data`”的类型构造函数和声明为“`type`”的函数，非常适合定义复杂类型。在这种方法中，类型构造函数类似于基本值，而类型函数是处理它们的方式。更多信息，请访问[`https://wiki.haskell.org/GADTs_for_dummies`](https://wiki.haskell.org/GADTs_for_dummies)。

由`ConI`类型定义的接口接受一个 MapReduce 程序，并使用`Connect`将其与输入和输出文件连接起来。然后为其提供一个`Protocol`，从而产生一个新的`Tap`，这意味着使用`MakeTap`创建临时文件。接下来，`BinaryDirTap`的主要目的是清除损坏的文件。它接受一个文件路径和一个过滤函数，执行一些智能操作，并产生一个可以被其他节点读取的干净的`Tap`。`SetVal`和`GetVal`非常简单——一个主节点可以设置一个值，其他节点可以读取该值。

```
data ConI a where
Connect :: forall i o. MapReduce i o
-> [Tap i] -> Tap o
-> Maybe String
-> ConI ()
MakeTap :: Protocol' a -> ConI (Tap a)
BinaryDirTap :: FilePath -> (FilePath -> Bool) -> ConI (Tap B.ByteString)
ConIO :: IO a -> ConI a
SetVal :: String -> B.ByteString -> ConI ()
GetVal :: String -> ConI (Maybe B.ByteString)
newtype Controller a = Controller { unController :: Program ConI a }
```

在上面的代码中，`Program`属于`operational`包，允许程序作为基本指令的序列。

我们提到了`Tap`，但让我们讨论一下它是什么。`Tap`是一个带有文件位置的协议，允许使用指定的协议对特定路径下的文件执行操作。

```
data Tap a = Tap
{ location :: [FilePath]
, proto :: Protocol' a
}
```

这些是底层类型。

```
data MapReduce a b = forall k v. MRKey k => MapReduce {
_mrOptions :: MROptions
-- ^ 仅影响此作业的 Hadoop 和 MapReduce 选项。
, _mrInPrism :: Prism' B.ByteString v
-- ^ map-reduce 步骤之间值的序列化。
, _mrMapper :: Mapper a k v
, _mrReducer :: Reducer k v b
}
```

上面的代码使用了`forall`关键字，它将新的类型变量显式引入作用域。让我们来看下面的例子。

```
data Toy a = forall x. Toy x (x -> a)
example1, example2 :: Toy Int
example1 = Toy "Hello world!" length
example2 = Toy 5 (+1)
```

在`example1`中，`String`是`x`的一个实例，但在`example2`中，`Int`是`x`的一个实例。尽管如此，`example1`和`example2`具有相同的类型——即`Toy Int`——因为`x`不是`Toy`的参数。存在类型允许定义一个具有异构类型组件值的单一类型。

因此，`MapReduce`被封装为一个数据记录；所有组合 MapReduce 程序的操作都被捕获，数据端点被捕获为“Taps”。

以下内容连接 MapReduce 程序。

```
— | 连接一个 MapReduce 程序与可观测的输入和输出（并为其命名）
connect
:: MapReduce a b -> [Tap a] -> Tap b -> Maybe String -> Controller ()
— | 连接一个 MapReduce 程序与输入，并写入一个临时输出 Tap
connect
' :: MapReduce a b -> [Tap a] -> Protocol' b -> Maybe String -> Controller (Tap b)
— | 动态创建一个 Tap（随机命名）
makeTap
:: Protocol' a -> Controller (Tap a)
— | 设置一个值到运行本地存储（但所有节点都可以访问此状态）
setVal
:: String -> B.ByteString -> Controller ()
— | 从运行本地存储读取一个值（即使在远程节点内运行期间也可以）
getVal
:: String -> Controller (Maybe B.ByteString)
— | 执行 IO（注意：仅用于副作用）
io:: IO a -> Controller a
```

控制器应用程序可以通过多种方式解释：编排 MapReduce 链或仅仅执行计算。

```
Orchestrate :: (MonadIO m) => Controller a -> HadoopEnv -> RerunStrategy -> ContState -> m ()
```

这在中央命令行节点上运行，并在 Hadoop 上启动 MapReduce 程序，启动 CLI 命令。它还处理有关 Hadoop Streaming 执行的一切。重要的是，它在执行的每一步都保留本地状态，并使其可供所有节点使用，确保它们在相关的 MapReduce 步骤运行期间访问相同的状态。

```
runMR :: (MonadIO m) => Controller a -> HadoopEnv -> RerunStrategy -> m ()
```

另一种代码路径仅由远程节点解释，这些节点执行 MapReduce 作业。相同的可执行文件会自动检测它是在 map 节点上运行还是在 reduce 节点上运行。

简而言之，这就是 Hadron 的工作原理。要编译和运行该程序，我们只需要使用以下命令，其中 `cabal-meta` 是 `cabal` 的一个具有更多功能的包装器（更多信息，请访问 [`https://hackage.haskell.org/package/cabal-meta`](https://hackage.haskell.org/package/cabal-meta)）。

```
cd emr-bundle
cabal-meta install
∼/emr-bundle$ hadron-demo
```

现在，让我们从 Hadron GitHub 页面上提供的官方示例中看一个使用 Hadron 的 MapReduce 示例。下面的示例是统计文档中单词出现的本地频率。

```haskell
{-# LANGUAGE BangPatterns              #-}
{-# LANGUAGE FlexibleContexts          #-}
{-# LANGUAGE NoMonomorphismRestriction #-}
{-# LANGUAGE OverloadedStrings         #-}
{-# LANGUAGE TupleSections             #-}
module Main where

import           Control.Category
import           Control.Lens
import qualified Data.ByteString.Char8 as B
import qualified Data.Conduit          as C
import qualified Data.Conduit.List     as C
import           Data.CSV.Conduit
import           Data.Default
import           Prelude               hiding (id, (.))

import           Hadron.Controller

main :: IO ()
main = hadoopMain [("app", app)] (LocalRun def) RSReRun
-- 注意路径是一个文件
source :: CSV B.ByteString a => Tap a
source = tap "data/sample.csv" (csvProtocol def)
-- 注意路径是一个文件夹
target :: CSV B.ByteString a => Tap a
target = tap "data/wordFrequency" (csvProtocol def)
truncated :: CSV B.ByteString a => Tap a
truncated = tap "data/truncated.csv" (csvProtocol def)
-- 注意输出是一个文件
wordCountTarget :: CSV B.ByteString a => Tap a
wordCountTarget = tap "data/wordCount.csv" (csvProtocol def)
mr1 :: MapReduce (Row B.ByteString) (Row B.ByteString)
mr1 = MapReduce def pSerialize mapper' Nothing (Left reducer')

mapper':: Mapper (Row B.ByteString) B.ByteString Int
mapper' = C.concatMap (map (\w -> (w, 1 :: Int)) . concatMap B.words)
reducer' :: Reducer B.ByteString Int (Row B.ByteString)
reducer'  = do
(!w, !cnt)  (k, cnt + x)) ("", 0)
C.yield [w, B.pack . show $ cnt]

-- | 统计 mr1 输出中的单词数量
mr2 :: MapReduce (Row B.ByteString) (Row B.ByteString)
mr2 = MapReduce def pSerialize mapper Nothing (Left r)
where
mapper :: Mapper (Row B.ByteString) String Int
mapper = C.map (const $ ("count", 1))
r :: Reducer (String) Int (Row B.ByteString)
r = do
cnt  m + i) 0
C.yield ["Total Count", (B.pack . show) cnt]
mr3 :: MapReduce (Row B.ByteString) (Row B.ByteString)
mr3 = MapReduce opts pSerialize mapper Nothing r
where
opts = def & mroNumReduce .∼ Just 0
mapper = C.map (\ v -> ((), map (B.take 5) v) )
r = Right (C.map id)
app :: Controller ()
app = do
let src = source
connect mr1 [src] target (Just "Counting word frequency")
connect mr2 [target] wordCountTarget (Just "Counting words")
connect mr3 [target] truncated (Just "Truncating all fields")
```

下一个示例与上一个示例功能相同，但使用了 Cloudera 服务。

```
{-# LANGUAGE BangPatterns              #-}
{-# LANGUAGE FlexibleContexts          #-}
{-# LANGUAGE NoMonomorphismRestriction #-}
{-# LANGUAGE OverloadedStrings         #-}
{-# LANGUAGE TupleSections             #-}
module Main where

import qualified Data.ByteString.Char8       as B
import           Data.Conduit ((=$=), yield)
import qualified Data.Conduit.List           as C
import           Data.CSV.Conduit
import           Data.Default

import           Hadron.Controller

main :: IO ()
main = hadoopMain [("count", app)] (HadoopRun clouderaDemo def) RSReRun
source :: Tap B.ByteString
source = tap "hdfs://localhost/user/cloudera/full_meta_4.csv.gz" idProtocol
target :: CSV B.ByteString a => Tap a
target = tap "hdfs://localhost/user/cloudera/wcOut1" (csvProtocol def)
mr1 :: MapReduce B.ByteString (Row B.ByteString)
mr1 = MapReduce def pSerialize mapper' Nothing (Left reducer')
mapper' :: Mapper B.ByteString CompositeKey Int
mapper' = intoCSV def =$= C.concatMap f
where
f :: [B.ByteString] -> [([B.ByteString], Int)]
f ln = concatMap (map (\w -> ([w], 1 :: Int)) . B.words) ln
reducer' :: Reducer CompositeKey Int (Row B.ByteString)
reducer' = do
(!w, !cnt)  (k, cnt + x)) ("", 0)
yield $ [w, B.pack . show $ cnt]
app :: Controller ()
app = connect mr1 [source] target (Just "Counting words")
```

## 总结

在本章中，你了解了：

*   Hadoop 的架构及其工作原理。

*   Haskell 中 Hadoop Streaming 的示例。