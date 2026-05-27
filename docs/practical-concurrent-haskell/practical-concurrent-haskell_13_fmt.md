# 8. 大数据中使用的调试技术

在本章中，你将了解大数据的含义，以及如何将 Haskell 与大数据集成。同时，你还会学习一些调试技术。

## 数据科学

对数据精通的专家们——无论是在企业、开放办公室还是慈善机构——都对数据科学抱有极大且日益增长的兴趣。然而，能够成功处理大规模信息的专家供应却十分有限，这一点从数据工程师、数据研究员、分析师和数据调查员迅速上涨的薪资中可见一斑。

在麦肯锡全球研究院近期的一份综述中，一位专家指出：“缺乏充分利用大数据所需的分析和管理人才，是（美国）当前面临的一项重大且紧迫的挑战。”

该报告称，到 2018 年，美国将有 400 万至 500 万个需要数据分析能力的岗位。大量职位可能通过培训或再培训来填补。届时将需要 150 万名具备调查和专业技能的经理和审查员，他们“能够提出正确的问题，并有效消化大数据分析的结果”。

信息变得廉价且无处不在。我们正在将数百年间产生的简单内容数字化，同时从网络日志、手机、传感器、仪器和交易中收集新型信息。现有数字化信息的数量正在以惊人的速度增长——每两年翻一番，并改变着我们的生活方式。国际商业机器公司（IBM）估计，2012 年每天产生 25 亿千兆字节（GB）的信息，这占了历史全部可用数据的 90%。《福布斯》杂志的一篇文章指出，数据正以前所未有的速度涌现，到 2020 年，地球上每个人每秒钟将产生约 1.7 兆字节的新数据。

与此同时，为了理解和利用从众多活动领域收集而来的海量非结构化数据，新技术也在不断发展。这些技术提供了一种在包含不同类型数据的所有可用信息中识别模式的方法，有助于推动学术研究、改善人类生活条件，并促进商业和社会发展。大数据的崛起可以拓展我们对从物理和自然系统到人类社会和经济行为等各个方面的理解。

实际上，现在经济的每个领域所能获取的信息量，都远超十年前的水平。当今的组织正以超过其从中获取价值的能力积累着新信息。每个组织面临的问题是如何有效利用信息——不仅是它们自己的信息，还包括所有可获取且重要的信息中的绝大部分。

我们从这些新近可获取的信息中挖掘社会和经济价值的能力，受到了专业知识匮乏的限制。处理这些信息需要特殊的新技能和工具。这些信息往往过于庞大，无法装入一台个人电脑、用传统数据库管理或使用标准设计软件进行处理。与过去经过整理的信息相比，这些信息也更加异构。数字化内容、音频、视频、传感器数据和博客内容常常是混乱、不完整且非结构化的。这类信息通常来源不明、质量存疑，并且在很多时候必须与其他信息相结合才能发挥作用。处理用户生成的内容还引发了隐私、安全和道德问题。

数据科学正随着社会学和软件工程领域的融合而兴起。它处理非结构化和结构化的信息，是一个涵盖数据清洗、准备和调查等所有相关环节的领域。数据科学是数学、统计学、编程和批判性思维的统一。它要求能够以巧妙的新方式发现和观察信息，并对信息进行净化、准备和调整。从根本上说，它是试图从数据中理解信息时所使用的各种系统方法的总称。

数据科学在众多领域都有应用，包括互联网搜索、数字广告、医疗保健、旅游、游戏和能源管理等。

## 大数据

`大数据`是指那些规模或复杂程度极高，以至于传统信息处理应用无法应对的数据集。其起源可追溯至 1990 年。为理解这一技术，本节将提供对大数据的全面描述。

### 特点

到目前为止，`大数据`尚无标准定义。科学界普遍认为大数据具有以下三个特征。

-   **数据量**。2012 年，每天大约产生 2.5 艾字节（25 亿吉字节）的信息。这一数据量大约每两年翻一番。如今，每秒通过网络传输的信息量比 20 年前整个网络的信息量还要大。这使得组织有机会在单个数据集中处理高达数拍字节的信息——而且这些信息并不局限于网络。例如，据估计，沃尔玛从其客户交易中收集了超过 2.5 拍字节的信息。1 拍字节等于 1 千万亿字节，或约 2000 万个文件柜的内容。1 艾字节则是其 1000 倍，即 10 亿吉字节。

-   **数据速度**。对于某些应用而言，数据生成的速度比数据量更为关键。实时或近乎实时的数据使组织能够比其竞争对手更协调地运作。快速获取有用信息对公司来说是一大优势。

-   **数据多样性**。大数据来源于社交媒体上的消息、更新和图片；传感器发送的数据；从 `GPS` 收集的数据；以及许多其他来源。许多最关键的大数据来源相对较新。例如，来自社交媒体的大量数据，其历史与社交媒体系统本身一样长。`Facebook` 于 2004 年创立；`Twitter` 于 2006 年创立。手机也是如此；如今它们拥有与个人、活动和地点相关的海量信息。因此，传统的企业数据组织数据库已不适合处理海量信息。与此同时，存储、内存、处理、传输能力等成本的下降，意味着现有昂贵的信息收集方法正迅速变得极为保守。

以上特征被称为 3V，由 `META` 集团（现为 `Gartner`）的分析师道格·莱尼于 2001 年提出。尽管这 3V 已被业界广泛接受，但在某些报告中，`大数据`被视为 5V。另外两个 V 如下所示。

-   **数据真实性**。这指的是数据的混乱程度或我们对数据的信任度。对于许多类型的大数据而言，其质量和精确性较难控制（想想带有标签、语法错误、随意讨论的 `Twitter` 帖子，以及可疑的可靠性和准确性）；然而，`大数据`和分析技术现在允许我们处理这类信息。这些信息的数量通常可以弥补其质量或准确性的不足。

-   **数据价值**。能够获取海量信息固然很好；但除非能将其转化为有价值的东西，否则它将毫无用处。因此，最后一个 V 可以被视为大数据中最重要的 V。对于任何旨在收集和影响海量信息的努力，组织都必须提出商业上的理由。人们很容易陷入炒作陷阱，在不充分了解成本和收益的情况下就开展大数据相关活动。

图 8-1 展示了大数据的综合特征。

![A431532_1_En_8_Fig1_HTML.gif](img/A431532_1_En_8_Fig1_HTML.gif)

**图 8-1.** 大数据表示为 5V

### 工具

当我们处理数据时，数据会经历多个阶段，直到提取出有用的信息。让我们来看看从大数据中提取信息的流程中涉及的各阶段，以及每个类别中使用的部分工具。

#### 存储与管理

传统数据库系统无法处理大量数据，因此开发了新的存储和管理系统。

-   **`Hadoop`**。`Hadoop` 已成为大数据的代名词。它是一个用于在计算机集群上对海量数据集进行分布式处理的开源编程框架。这意味着数据可以按需伸缩而不会损坏硬件。`Hadoop` 为任何类型的数据提供巨大的存储容量、强大的处理能力以及无限处理任务或作业的空间。

-   **`Cloudera`**。基本上，它是 `Hadoop` 的一个品牌版本，增加了额外的管理功能。它帮助企业构建一个数据中心，允许员工更好地访问信息。由于包含开源组件，`Cloudera` 帮助企业管理其 `Hadoop` 系统。它们还提供一定程度的*信息安全*，这对于敏感或个人数据非常重要。

-   **`MongoDB`**。可视为关系型数据库的替代选择。它非常适合变化迅速的数据，或非结构化/半结构化数据。常见用途包括为便携式应用程序、商品库存、实时个性化、内容管理以及跨多个框架提供单一视图的应用程序存储数据。

-   **`Talend`**。这是一家提供开源技术的公司。其最出色的产品之一是主数据管理，它结合了实时信息、应用程序和流程整合，以确保数据质量。

#### 数据清洗

拥有数据固然重要，但从数据中提取知识更为关键。直接使用数据集获取信息有点复杂，因为在许多情况下，数据是非结构化的。以下产品可清洗数据集并将其转换为可用的形式。

-   **`OpenRefine`** 是一个免费的用于清洗数据的工具。即使数据是非结构化的，也可以快速、简便地探索数据集。

-   **`DataCleaner`** 是一个将半结构化数据集转换为易于读取的已清洗数据集的工具。

#### 数据挖掘

数据挖掘是指在数据库内部发现知识，而不是将网站页面中的信息分离到数据库中。数据挖掘的重点是获取预测结果，这有助于决策制定。以下是数据挖掘最常用的工具。

-   **`RapidMiner`** 是一个用于预测分析的设备。它功能强大、易于使用，并且背后有一个开源社区支持。你甚至可以通过其专用 `API` 将自己的特定技术添加到 `RapidMiner` 中。

-   **`IBM SPSS Modeler`** 包含一套完整的数据挖掘技术。它整合了文本分析、实体分析以及决策管理和优化。

其他数据挖掘产品包括 `Oracle Data Mining` (`ODM`)、`TeraData`、`FrameData` 和 `Kaggle`。

#### 编程语言

某些语言为大数据提供了很好的支持。以下是其中最流行的几种。

-   **`R`** 是一种用于统计和图形处理的语言。

-   **`Python`** 已成为最常用的编程语言之一。它灵活、免费，并且包含许多用于数据管理和分析的库。它还用于需要高度可扩展性的网络应用程序。

#### 用于大数据的 `Haskell`

当然，`Haskell` 是大数据领域最重要的语言之一。以下是 `Haskell` 为处理大型数据集提供的一些工具。

-   `hspark`

-   `Hadron`

-   `Cloud Haskell`

-   `ZeroMQ`

-   `Krapsh` 库

接下来，我们将简要介绍这些 `Haskell` 工具。

# 一些 Haskell 库与技术

## Hspark

`hspark` 是一个受 Apache Spark 启发的新库，适用于分布式内存计算。它通过网络中的节点执行简单的 Map-Reduce 任务。

`hspark` 实现了一种易于扩展的领域特定语言（DSL），用于指定任务。它接收集群配置作为输入，并将任务翻译为一组分布式作业，利用了 `distributed-process` Cloud Haskell 库。

以下是 `hspark` 的组成部分：

- `上下文（Context）`：提供集群信息。
- `弹性分布式数据集（RDD）领域特定语言`：用于表达 `hspark` 任务。
- `执行（Execution）`：负责执行 `RDD` 及其依赖。

让我们来看一下 Alp Mestanogullari 和 Mathieu Boespflug 使用 `hspark` 的“Hello World！”示例（[www.tweag.io/posts/2016-02-25-hello-sparkle.html](http://www.tweag.io/posts/2016-02-25-hello-sparkle.html)）。该示例运行在 Amazon 集群上。

```
#### 构建
$ stack build hello
#### 打包
$ mvn package -f sparkle -Dsparkle.app=sparkle-example-hello
#### 运行
$ spark-submit --master 'spark://IP:PORT' sparkle/target/sparkle-0.1.jar
```

以下代码统计输入文件中包含至少一个“a”字符的行数。

```
{-# LANGUAGE OverloadedStrings #-}
{-# LANGUAGE StaticPointers #-}
import Control.Distributed.Spark as RDD
import Data.Text (isInfixOf)
main :: IO ()
main = do
conf  "a" `isInfixOf` line)) rdd
numAs <- RDD.count as
putStrLn $ show numAs ++ " lines with the letter 'a'."
```

### Hadron

`Hadron` 库的目标是在复杂且敏感的 Hadoop Streaming MapReduce 领域中使用类型安全性。它将在第 13 章中更详细地介绍。

以下是其主要特点：

- 通过 `Streaming` 接口绑定到 Hadoop。
- 分多步操作 Hadoop 任务，因此程序员无需手动调用 Hadoop。
- 允许用户与 Hadoop 分布式文件系统（HDFS）、Amazon S3 或 Hadoop 支持的其他系统中的输入/输出数据进行交互。
- 使得设计和维护一系列冗长复杂的任务更加容易。
- 提供对 map 端连接的内置支持。
- 提供来自 `Controller` 模块的许多组合子，涵盖简单任务。

它提供了三个模块：

- `Hadron.Basic`：构建一个 MapReduce 步骤，但不建议直接使用。
- `Hadron.Controller`：自动化多阶段 map-reduce 任务的编排。
- `Hadron.Protocol`：根据 `Protocol` 类型描述数据编码/解码策略。

### Cloud Haskell

`Cloud Haskell` 是一个用于分布式并发的库。它将在第 9 章中介绍。该库旨在为编写集群程序提供支持。其提供的模型是消息传递通信，与 Erlang 非常相似。

它作为分布式进程提供。以下是它的一些特性：

- 利用异步消息传递构建并发程序。
- 构建分布式计算程序。
- 构建容错系统。
- 运行在不同的网络传输实现上。
- 支持静态值（远程通信所必需的）。

`Cloud Haskell` 的一个重要目标是分离传输层和进程层，使得传输后端不依赖于任何东西。可以使用 `Control.Distributed.Process` 创建新的连接。

### ZeroMQ

`ZeroMQ` 库是经典套接字接口的扩展，增加了通常由特定消息中间件产品提供的特性。其套接字提供了异步消息队列、多种消息模型、消息过滤等的抽象。

`zeromq4-haskell` 包用于绑定到 `ZeroMQ` 库。以下是使用 `ZeroMQ` 显示套接字输入的示例（[gitlab.com/twittner/zeromq-haskell](https://gitlab.com/twittner/zeromq-haskell)）。

```
{-# LANGUAGE OverloadedStrings #-}
import Control.Monad
import System.Exit
import System.IO
import System.Environment
import System.ZMQ4.Monadic
import qualified Data.ByteString.Char8 as CS
main :: IO ()
main = do
args  [, ...]"
exitFailure
runZMQ $ do
sub <- socket Sub
connect sub "tcp://localhost:5556"
subscribe sub ""
forever $ do
receive sub >>= liftIO . CS.putStrLn
liftIO $ hFlush stdout
```

上述代码定义了一个套接字，然后打印它接收到的数据。

### Krapsh 库

该项目探索了一种在 Apache Spark 之上运行复杂工作流的替代 API。它可在 [github.com/krapsh/kraps-haskell](https://github.com/krapsh/kraps-haskell) 获取。

#### 开发者视角

通过此 API，可以利用不同的编程语言在 Spark 之上应用复杂的转换。其优点是不需要与 Java 对象通信。每种编程语言只需实现一个不依赖于 Java 虚拟机特定功能的接口，并且可以使用标准的 REST 技术来实现。

目前正在使用 Haskell 编程语言开发一组绑定，并作为参考实现。尽管在数据科学中用途有限，但它是一个有用的工具，用于设计跨多种编程语言工作的、原则性强的 API。

#### 用户视角

引用 Krapsh 库 GitHub 页面上的 README 文件，以下是 Krapsh 库的一些特性：

- **惰性计算**：在需要结果之前，不会向 Spark 发起任何调用。与标准 Spark 接口不同，即使是 `collect()` 或 `sum()` 等聚合操作也是惰性的。这使得 Krapsh 能够对计算进行全局程序分析，并做出目前 Spark 无法实现的优化。
- **强检查**：得益于惰性求值，可以在评估之前检查完整的数据科学管道的正确性。这在组合多个笔记本或命令时非常有用。例如，Spark 中的许多有趣操作（如机器学习算法）都涉及聚合步骤。在 Spark 中，这样的步骤会中断程序分析，并阻止 Spark 分析器检查后续转换。Krapsh 不受此类限制，可以一次性检查整个管道。
- **自动资源管理**：由于 Krapsh 具有管道的全局视图，它可以检查何时需要缓存或取消缓存数据。它能够自动调度缓存和取消缓存操作，并且拒绝运行在缓存方面可能不正确的程序（例如，在再次访问数据之前就发生了取消缓存操作）。
- **复杂嵌套管道**：计算可以任意嵌套和组合。它允许将操作中的复杂序列概念性地浓缩为单个高级操作。这对于在高层调试和理解管道非常有用，而不会被每个步骤的实现细节分心。这遵循了与 TensorFlow 相同的方法。
- **稳定格式且语言无关**：复杂的管道可以用一种编程语言存储为 JSON 文件，并在另一种编程语言中读取/恢复。如果程序在同一个会话中运行，那么其他语言可以访问缓存的数据。

## Haskell 与数据科学

作为一种编程语言，Haskell 提供了一些吸引人的特性。具体来说，它是目前少数几种非严格（non-strict）的语言之一，这意味着即使某些子表达式没有值，整个表达式仍可以有值；这使其无需对所有内容进行求值。代码也因此可以更简洁，因为函数不需要所有参数都固定就能运行。

当处理那些可能需要稍后才调用的函数时，这一点尤其有价值：不必立即对所有内容求值，只在必要时才使用它们（递归就是一个很好的例子）。

非严格性决定了 Haskell **计算什么**，而**如何计算**同样重要——这就是惰性求值（lazy evaluation）。它通过尝试减少程序中最高层级函数的求值来影响归约顺序，这意味着函数的参数仅在必要时才会被求值。虽然这可能导致惰性求值在复杂度上与急切求值（eager evaluation）相同甚至更优，但也可能使代码引发空间泄漏。因此，结论是：惰性求值的时间性能更好，但可能导致空间泄漏。

# Haskell 在数据科学中的应用

因此，得益于 Haskell 的非严格性和惰性求值，它可以利用像 `bind`（`>>=`）这样的函数，这些函数在尚无法获取某个值时非常有用，而 `bind` 会选择何时调用该函数。本质上，控制权由 `bind` 函数掌握。此外，你还可以标记那些源自不纯计算的值，并控制求值顺序。

Haskell 被广泛应用于许多领域，包括金融服务和生物信息学。[美银美林](http://www.baml.com/)、BAE Systems、Capital IQ、爱立信、Facebook、Google、Glyde、Intel、[IVU 交通技术公司](http://www.ivu.de/uk/products/public-transport/)、微软和 NVIDIA 等都位列使用 Haskell 的知名公司名单中。

Haskell 拥有大量通常不对外公开的金融代码，但它却是许多博客文章和分析的主题，内容涉及如何构建与 Excel 交互的高效、强大的流式处理框架。

Haskell 往往比较耗内存。如果不谨慎避免，就可能发生内存泄漏。这削弱了它在处理大规模数据集时的应用，但这些问题其实很容易预防。这意味着，需要随时了解新的惰性数据在何处产生，并判断这是否合理。那些严格的数据类型以及属于 `UNPACK` 编译指示的数据类型可以减少空间占用和泄漏。

对于严格数据类型，有两种编译指示：`Strict` 和 `StrictData`（后者是 `Strict` 的一个子集）。使用 `Strict` 时，构造函数的字段以及绑定（如 `let`、`where`、`case` 函数参数）都会被设为严格。`StrictData` 几乎相同，但它仅通过使用严格注解（即 `!`）应用于构造函数的字段。

```
data T = T !Int !Int
```

在上述定义中，没有一个构造函数字段会导致空间泄漏，因为在调用构造函数时，它们都会被完全求值为 `Int` 类型。（关于 `Strict` 和 `StrictData` 编译指示的更多信息，请访问 [`https://wiki.haskell.org/Performance/Data_types`](https://wiki.haskell.org/Performance/Data_types) 或 [`http://blog.johantibell.com/2015/11/the-design-of-strict-haskell-pragma.html`](http://blog.johantibell.com/2015/11/the-design-of-strict-haskell-pragma.html) ）。

`UNPACK` 编译指示告诉编译器，构造函数中某个字段的内容需要被打包到构造函数本身中，从而消除一层间接引用。以下示例来自官方文档（ [`https://downloads.haskell.org/~ghc/8.0.2/docs/html/users_guide/`](https://downloads.haskell.org/%7Eghc/8.0.2/docs/html/users_guide/) `glasgow_exts.html#unpack-pragma`）。它生成了一个构造函数 `T`，其中包含两个无装箱浮点数。

```
data T = T {-# UNPACK #-} !Float
{-# UNPACK #-} !Float
```

请注意，如果使用不当，这种方法可能并非优化。例如，当检查 `T` 构造函数并将浮点数传递给一个非严格函数时，它需要（自动地）再次装箱——这个过程需要额外的计算。为了生效，`UNPACK` 编译指示应与 `–o` 选项一起使用（通过该选项可以避免拆箱）。

Haskell 提供了一个非常有用的库，名为 `vector`，它在数据科学中非常常用。其他有用的库包括 `ad`、`linear`、`vector-space`、`statistics`、`compensated` 和 `log-domain`。它们各有不同，我们鼓励你进一步探索这些库。

Haskell 中最好的稠密矩阵库是 `hmatrix`，它质量良好，并遵循通用公共许可证（GPL）。这些库的一个缺点是它们不如 `vector` 库那样流畅。`Repa` 库是另一个不错的选择，它针对图像和并行矩阵运算（如离散傅里叶变换 DFT）进行了优化。

如果需要使用图形处理器（GPU），那么使用 `Accelerate` 库提供的算法会非常容易实现。

以下是 Haskell 在数据科学领域表现优异的主要原因。

*   类型系统兼具设计语言功能，能固化思维

*   能及早捕获错误，支持大胆重构（与 Ruby 或 Python 相比）

*   Haskell 中函数的纯特性对于长期解决方案/应用程序来说是一大优势

*   保持在非常高的抽象层级，同时仍能获得稳定的性能

*   `QuickCheck` 非常出色，测试质量更高

*   简单的多核并发

*   并行算法的前景光明

## 调试技术

大数据的调试技术与 Haskell 的经典调试技术相同。例如，Microsoft Azure 为 Haskell 提供了支持。有关 Microsoft Azure 云平台的更多信息，请访问 [`https://docs.microsoft.com/en-us/azure`](https://docs.microsoft.com/en-us/azure)。

在本节中，我们给出一个如何使用 Azure 和 Haskell 的简单示例。它来自 Phil Freeman 的博客短教程《Haskell on Azure》（[`http://blog.functorial.com/posts/2012-04-29-Haskell-On-Azure.html`](http://blog.functorial.com/posts/2012-04-29-Haskell-On-Azure.html)）。该示例使用了 `azure-servicebus` 包。

Microsoft Azure 提供存储服务（表、队列和 blob 存储服务），并暴露了 REST API。下面，我们将 `Happstack` Web 服务器与 `blaze-html` 结合使用，构建一个简单的记笔记 Web 应用程序。您可以轻松地将其替换为其他特定的 Web 服务器。

```
module Main where
import Data.Maybe
import Control.Monad
import Control.Monad.Trans
import System.Time
import System.Directory
import Happstack.Server
import qualified Text.Blaze.Html4.Strict as H
import qualified Text.Blaze.Html4.Strict.Attributes as A
import Network.TableStorage
import Text.Blaze ((!), toValue)
```

下一步是定义将要使用的账户。它包含一个服务端点、一个用户名和密钥。

此示例使用开发账户，这意味着运行该示例的计算机上应已安装并运行着 Windows Azure 存储模拟器。

```
account :: Account
account = developmentAccount
```

当将账户部署到过渡环境或生产环境时，可以将 `developmentAccount` 替换为对 `defaultAccount` 的调用，该调用会从 Azure 管理门户中提取账户信息。

该应用程序非常简单。它包含三部分：将存在多个笔记本，可以查看笔记本中的最新笔记，还可以在特定笔记本中添加新笔记。必要时，可以根据笔记本的容量对笔记进行分段。在表存储模型中，这意味着正在使用的笔记本由笔记实体的分区键确定。

我们应该允许生成一个新的键。我们将根据插入日期对笔记 ID 进行排序，以便最新的笔记首先显示。我们将基于当前时间生成一个键，从较大值中减去时间的秒数部分，以反转生成的键的顺序。

```
newId :: IO String
newId = do
  (TOD seconds picos) <- getClockTime
  return $ show (9999999999 - seconds) ++ show picos
```

有了上述代码，我们现在可以实现添加新笔记的方法。这将是一个 `POST` 方法，通过请求体中表单编码的数据接收参数。

生成键之后，它使用 `insertEntity IO` 操作将刚生成的笔记对象添加到表 `notes` 中。笔记的元素是 `author` 和 `text` 属性，它们都是字符串列。

如果添加过程成功完成，则会执行重定向和获取操作以显示新添加的笔记；否则，会显示一条错误消息——即 `500 - Internal Server Error`。

# Azure Notes Web App Implementation

```
postNote :: ServerPartT IO Response
postNote = do
  methodM POST
  tmp  internalServerError $ toResponse err
    Right _ -> seeOther ("?partition=" ++ partition) $ toResponse ()
```

当选择一个笔记本时，会显示最新的 10 条笔记。这是通过使用 `queryEntity` 函数实现的，该函数从表中检索笔记，并根据分区键对它们进行过滤。

```
getNotes :: ServerPartT IO Response
getNotes = do
  methodM GET
  partition  internalServerError $ toResponse err
    Right notes -> ok $ setHeader "Content-Type" "text/html" $ toResponse $ root partition notes
```

上述实现使用了一个非常简单的查询，但有一个名为 `tablestorage` 的包允许更复杂的查询，包括一次应用多个过滤器。

如果函数调用成功完成，则返回一个使用 `blaze-html` 创建的 HTML 页面；否则，会显示一个 500 错误代码。`root` 函数执行这些操作。

```
root :: String -> [Entity] -> H.Html
root partition notes = H.html $ do
  H.head $
    H.title $ H.toHtml "Notes"
  H.body $ do
    H.h1 $ H.toHtml "Add Note"
    H.form ! A.method (toValue "POST") $ do
      H.input ! A.type_ (toValue "hidden") ! A.name (toValue "partition") ! A.value (toValue partition)
      H.div $ do
        H.label ! A.for (toValue "text") $ H.toHtml "Text: "
        H.input ! A.type_ (toValue "text") ! A.name (toValue "text")
      H.div $ do
        H.label ! A.for (toValue "author") $ H.toHtml "Author: "
        H.input ! A.type_ (toValue "text") ! A.name (toValue "author")
      H.div $
        H.input ! A.type_ (toValue "submit") ! A.value (toValue "Add Note")
    H.h1 $ H.toHtml "Recent Notes"
    H.ul $ void $ mapM displayNote notes
```

页面有一个表单，用户可以在其中提交新笔记，表单包含用于输入文本和作者参数的文本区域。分区键作为一个隐藏字段给出，但用户可以通过更改查询字符串来修改它。

接下来是一个表单，列出当前笔记本（分区键）中的最新笔记。这些最新笔记借助 `displayNote` 函数显示。

```
displayNote :: Entity -> H.Html
displayNote note = fromMaybe (return ()) $ do
  text <- edmString "text" note
  author <- edmString "author" note
  return $ H.li $ do
    H.toHtml "'"
    H.toHtml text
    H.toHtml "'"
    H.i $ do
      H.toHtml " says "
      H.toHtml author
```

`edmString` 辅助函数用于从通过查询检索到的可用列中提取类型为字符串的列。

这个返回 `Maybe` 值的函数，当列名具有字符串值时返回 `Just` 字符串；如果没有该列或列类型不是字符串，则返回 `Nothing`。不同列类型的函数可以在 `tablestorage` 包中找到。

我们使用两条路由——`getNotes` 和 `postNotes`——来创建 Web 应用程序。

```
routes :: [ServerPartT IO Response]
routes = [ getNotes, postNote ]
```

`main` 函数定义了创建 `notes` 表（如果不存在）的约束。使用 `createTableIfNecessary` 函数来检查这一点。

```
main :: IO ()
main = do
  result  putStrLn err
    Right _ -> simpleHTTP nullConf $ msum routes
```

为了部署应用程序，需要使用 `cspack` 和 `csrun` 命令行工具。

需要一些基本的配置文件。Web 服务器将作为辅助角色运行，这需要在 `ServiceDefinition.csdef` 文件中进行设置。我们需要添加一个辅助角色定义，如下所示。

```
--
--   
--     
--       
--         
--       
--     
--     
--       
--     
--   
-- 
```

`ServiceConfiguration.*.cfg` 文件应包含一个具有相同辅助角色名称的角色节。

```
--
--   
--   
-- 
```

构建应用程序后，会得到一个可执行文件 `Main.exe`，需要将其放在 WebServer 角色的子目录下。用于构建部署的命令是：

```
-- cspack /copyOnly ServiceDefinition.csdef
```

然后可以使用以下命令在本地部署该包：

```
-- csrun Notes.csx ServiceConfiguration.Local.cscfg
```

在此步骤中，可用的操作包括：添加笔记、显示笔记内容，以及通过简单地编辑查询字符串切换到另一个笔记本。

要将应用程序部署到 Azure，需要使用以下命令构建一个 `cspkg` 文件（注意，代码中的开发账户凭据需要替换为管理门户的凭据）：

```
-- cspack ServiceDefinition.csdef
```

接下来，我们将介绍一些可应用于大数据的调试方法。

### 堆栈跟踪

较新版本的 `GHC` 允许在抛出错误时转储（代价中心的）堆栈跟踪。要启用此功能，请使用 `-prof` 编译，并使用 `+RTS -xc` 运行。（由于只会打印代价中心堆栈，您可能需要将 `-fprof-auto -fprof-cafs` 添加到聚合项目中，以在跟踪中包含所有定义。）自 `GHC` 7.8 版本起，可以使用 `errorWithStackTrace` 函数自动转储堆栈跟踪。

以下是一个简单示例。

```
crash = sum [1,2,3,undefined,5,6,7,8]
main  = print crash
> ghc-7.6.3 test.hs -prof -fprof-auto -fprof-cafs && ./test +RTS -xc
*** Exception (reporting due to +RTS -xc): (THUNK_2_0), stack trace:
GHC.Err.CAF
--> evaluated by: Main.crash,
called from Main.CAF:crash_reH
test: Prelude.undefined
```

`CAF`（常量应用形式）是一种超组合子，它不是 lambda 抽象。它包括常量表达式和部分函数。`CAF` 不包含自由变量，因为它是超组合子；但实际上，它也不包含任何变量，因为它们不是 lambda 抽象。不过，它可能包含引用另一个 `CAF` 的标识符。

```
x 3 where x = (*) 2
```

`CAF` 可以放置在程序的顶层。它可以编译成所有用户共享的图形的一部分，或者编译成在首次使用图形检查时覆盖自身的共享代码。以下 `CAF` 可以无限地放置在程序顶层，但也可能在一个或多个函数内的代码中访问。如果每个函数都关联了它所引用的 `CAF` 列表，垃圾回收器就可以回收这类结构。当一个函数被垃圾回收器标记为目标时，其关联的 `CAF` 也会被回收。

`ints = from 1` 其中 `from n = n : from (n+1)`

以下是 `errorWithStackTrace` 的一个示例。

```
import GHC.Stack
main = putStrLn $! (show $! fact  7)
fact :: Int -> Int
fact 0 = 1
fact 1 =1
fact 3 = errorWithStackTrace "error"
fact n | n > 0 = n * fact (n-1)
| otherwise = errorWithStackTrace "wrong"
∼/D/r/testTraceing $ ghc -prof -fprof-auto main.hs
[1 of 1] Compiling Main             ( main.hs, main.o )
Linking main ...
∼/D/r/testTraceing $ ./main
main: error
Stack trace:
Main.fact (main.hs:(6,1)-(10,74))
Main.main (main.hs:3:1-36)
Main.CAF ()
```

## Printf 及其同类

`Printf` 调试是一种跟踪执行流程并打印目标值的技术。在屏幕上打印消息的最简单方法是使用 `Debug.Trace.trace`。

```
trace :: String -> a -> a
```

根据其库文档，当调用 `trace` 时，它会先输出第一个参数字符串，然后返回第二个参数作为结果。

以下是 `trace` 的常见使用场景。

```
myfun a b | trace ("myfun " ++ show a ++ " " ++ show b) False = undefined
myfun a b = ...
```

其优点是启用和禁用 `trace` 的操作只需一行注释即可完成。

您应该记住，由于惰性求值，只有当 `trace` 包装的值被请求时，跟踪信息才会打印。

`trace` 函数位于 `base` 包中。`htrace` 包定义了一个类似于 `base` 包中的 `trace` 函数；但它为了更好的视觉效果添加了空格。在 Hackage 页面上的调试类中可以找到其他工具。

对于这种方法，一个更强大的替代方案是 `Hood`，它与当前的 `ghc` 发行版配合良好。`Hugs` 已将其集成。添加 `import Observe` 并在代码中开始嵌入观察点。请注意，由于 `Hugs` 已不再开发，它仅适用于希望实验或探索系统的读者；例如：

```
import Hugs.Observe
f'  = observe "Informative name for f" f
f x = if odd x then x*2 else 0
然后在 hugs 中：
Main> map f' [1..5]
[2,0,6,0,10]
>>>>>>> Observations  10
, \ 4  -> 0
, \ 3  -> 6
, \ 2  -> 0
, \ 1  -> 2
}
```

上述代码会生成一份关于 `f` 所有调用及每次调用结果的报告。`GHood` 库为 `Hood` 增加了图形支持。

## Safe 库

`safe` 函数库属于 `Prelude`，它可能会导致崩溃。如果您收到一条错误消息（例如 `pattern match failure, head []`），您可以使用 `headNote`（“额外信息”）来获取针对该特定 `head` 调用的更详细错误信息。`safe` 库同样包含一些函数，这些函数包含默认值，并根据需要将其计算包装在 `Maybe` 中。

## 跟踪的离线分析

最成熟的调试方法位于跟踪的离线分析中。以下工具用于学术研究。它们可能与旧版本的 Haskell 配合使用。

### Haskell Tracer HAT

[`Hat`](http://projects.haskell.org/hat) 可能是最成熟的源代码级跟踪器。它是一个庞大的工具套件。

传统 Haskell 跟踪器的缺陷在于它们可能改变整个程序或需要特定的运行时框架。它们通常不能与最新的库完美配合，但您仍然可以时常使用它们。

### Hoed：轻量级Haskell跟踪器和调试器

`Hoed` 是一个跟踪器和/或调试器，它引入了 `HAT` 的许多技术。它可以在未转换的库中使用。与传统的跟踪器相比，它可用于调试更多的程序。

要定位一个失败，您需要对怀疑的函数进行注释，然后照常进行编译。程序运行时，它会检索关于目标函数的数据。最后一步是在网络浏览器上连接到一个调试会话。

## GHCi 中的动态断点

`GHCi` 调试器支持活动断点和中间变量观察。

可以直接在 GHCi 命令提示符的代码中设置断点，如下例所示。

```
*main:Main> :break Main 2
Breakpoint set at (2,15)
*main:Main> qsort [10,9..1]
```

作用域内的局部绑定。

```
x :: a, xs :: [a], left :: [a], right :: [a]
qsort2.hs:2:15-46> :sprint x
x = _
qsort2.hs:2:15-46> x
```

上述是一个没有类型且未被求值的计算。`seq` 用于强制求值。`:print` 用于恢复其类型。

```
qsort2.hs:2:15-46> seq x ()
()
qsort2.hs:2:15-46> :p x
x - 10
```

当到达一个断点时，可以探索作用域内的绑定，并像在 GHCi 提示符中一样启用表达式的求值。在 `:print` 指令中可以探索惰性特性。关于如何在 Haskell 中使用断点的全面描述位于 [`https://downloads.haskell.org/~ghc/7.4.1/docs/html/users_guide/ghci-debugger.html`](https://downloads.haskell.org/%7Eghc/7.4.1/docs/html/users_guide/ghci-debugger.html)。

## 源代码定位错误

`LocH` 库为 `assert` 提供了封装，用于生成源代码定位错误的异常。以下示例定位了 `fromJust`：

```
import Debug.Trace.Location
import qualified Data.Map as M
import Data.Maybe
main = do print f
f = let m = M.fromList
[(1,"1")
,(2,"2")
,(3,"3")]
s = M.lookup 4 m
in fromJustSafe assert s
fromJustSafe a s = check a (fromJust s)
```

这将产生如下结果：

```
$ ./a.out
a.out: A.hs:12:20-25: Maybe.fromJust: Nothing
```

这可以通过使用 `LocH` 预处理器自动完成。例如，一个像下面这样运行失败的程序……

```
$ ghc A.hs --make -no-recomp
[1 of 1] Compiling Main             ( A.hs, A.o )
Linking A ...
$ ./A
A: Maybe.fromJust: Nothing
```

可以通过添加以下一行代码将其转换为源代码定位的错误信息：

```
import Debug.Trace.Location
```

最后一步是重新编译：

```
$ ghc A.hs --make -pgmF loch -F -no-recomp
[1 of 1] Compiling Main             ( A.hs, A.o )
Linking A ...
$ ./A
A: A.hs:14:14-19: Maybe.fromJust: Nothing
```

## 其他技巧

当使用 `GHC` 时，如果出现错误条件，程序会在控制台中显示堆栈跟踪。

### 定位库函数中的错误

在程序中定位运行时类型不匹配错误最简便的方法（这类错误通常源自提供 `head`、`tail`、`fromJust` 或类似函数的库），是避免使用这些函数；作为替代，建议使用显式模式匹配。

以下是一个示例：

```
g x = h $ fromJust $ f x,
```

此例中 `g`、`f` 和 `h` 函数的引用丢失了。当 `f` 返回 `Nothing` 时，错误便会出现。请考虑以下替代写法：

```
g x = let Just y = f x in h y,
```

GHC 会显示：

```
Main: M1.hs:9:11-22:
Irrefutable pattern failed for pattern Data.Maybe.Just y
```

这便指出了错误的来源。

### 神秘的解析错误

GHC 提供了 `-ferror-spans` 选项来指示错误表达式的起始和结束位置（例如，`\x:xs->x` 应写作 `\(x:xs)->x`）。

### 无限循环

为避免无限循环，我们以带一个参数调用的`loop`函数为例进行说明。

1.  激活`-fbreak-on-error`选项（在GHCi中使用`:set -fbreak-on-error`）。

2.  使用`:trace`调用语句（`:trace loop 'a'`）。

3.  当程序在循环中被阻塞时，按下Ctrl+C，以便调试器中断该循环。

4.  利用`:history`和`:back`命令定位循环所在位置。

### 总结

在本章中，你了解了：

*   大数据的含义以及获取相关信息所需经历的阶段。

*   Haskell如何与大数据集成，以及实现此功能的工具。

*   调试技术。