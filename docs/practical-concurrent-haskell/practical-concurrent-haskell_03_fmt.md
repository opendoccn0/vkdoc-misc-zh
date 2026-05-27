# 1. 引言

本书《实用并发 Haskell：大数据应用》的总体目标是为专业人士、学者和学生提供关于 `Haskell` 编程语言的全面技巧、实践案例及专题研究，该语言用于开发面向商业环境的专业软件解决方案，例如云计算和大数据。本书并非通用的编程入门教材。你需要熟悉自己的操作系统并拥有一个文本编辑器。

要全面理解 `Haskell` 及其在云计算、大数据等现代技术中的应用，了解 `Haskell` 的起源至关重要。

当我们讨论面向云计算的 `Haskell` 时，必须从类似 `Erlang` 的视角来审视。在 `Haskell` 中进行并发和分布式编程可能是一项具有挑战性的任务，但一旦完成并与云环境良好集成，你将获得一个强大、可靠、高效、安全且可移植的软件应用平台。

使用 `Haskell` 进行云计算编程需要通用的网络传输 `API`，导入并使用用于向远程节点发送静态闭包的库，以及利用分布式编程 `API` 的强大功能。

通用网络传输后端是针对 `TCP`（传输控制协议——代表最常用的互联网通信协议之一）和内存消息类型开发的，同时还有其他一些适用于 Windows Azure 的实现。

## 什么是 `Haskell`？

`Haskell` 是一种懒惰的纯函数式编程语言。之所以称为“懒惰”，是因为它只计算那些确定特定问题正确答案所需的表达式。我们可以观察到，与“懒惰”相对的是“严格”，这意味着其求值策略和机制描述了许多常见的编程语言，如 `C`、`C++` 和 `Java`。

通常，求值策略用于对函数调用或调用的参数进行求值，这些调用会传入各种类型的值。例如，通过引用进行传值调用，该引用指定函数在继续求值函数体及其内容之前先对参数进行求值。两个能力被传递给函数：第一，查找参数当前值的能力；第二，通过赋值语句修改它的能力。第二种策略称为归约策略，专用于λ演算；它与求值策略类似。

归约策略的目标是展示如何通过连续的归约步骤将复杂表达式简化为简单表达式。实际上，归约策略是一个函数，它将一个包含待归约表达式的λ演算项映射到一个特定的可归约表达式。数十年来，数理逻辑学家一直在研究该系统的性质。求值策略描述之间的表面相似性曾导致编程语言研究人员推测这两种策略是相同的——这一观点可以在 20 世纪 80 年代初的流行书籍中看到；但正如我们所指出的，它们是不同的概念。λ演算并非本书的主题，但λ演算代表了数理逻辑中的一个形式系统，用于表达基于函数抽象和应用的运算，这些运算使用了变量绑定和替换。

在实践中，大多数编程语言（如 `C#` 和 `Java`）对函数策略使用传值调用和传引用调用。`C++` 作为一种底层语言，结合了不同的参数传递概念。`Haskell`（纯函数式语言）和 `R` 等非纯函数式语言则使用按需调用。

为了说明求值策略是如何工作的，我们有两个例子：一个用 `C++`，一个用 `Haskell`。

以下是第一个简单的 `C++` 示例，它模拟了传引用调用，该示例来自维基百科（[`en.wikipedia.org/wiki/Evaluation_strategy`](https://en.wikipedia.org/wiki/Evaluation_strategy)）。

```
void modify(int p, int* q, int* r) {
p = 27;     // 按值传递：仅修改局部参数
*q = 27;     // 按值或引用传递，需查看调用点以确定
*r = 27;     // 按值或引用传递，需查看调用点以确定
}
int main() {
int a = 1;
int b = 1;
int x = 1;
int* c = &x;
modify(a, &b, c);    // a 按值传递，b 通过创建指针按引用传递（传值调用），
                    // c 是按值传递的指针
                    // b 和 x 被改变
return 0;
}
```

第二个示例使用 `Haskell`。你可以通过使用按需调用来观察求值策略，这代表了按名调用的记忆化版本：如果传递给函数的参数被求值，那么该值会被存储以供后续重复使用。

```
cond p x y = if p then x else y
loop n = loop n
z = cond True 42 (loop 0)
```

`Haskell` 被称为纯函数式语言，因为它不允许副作用；通过研究不同的例子，我们可以观察到 `Haskell` 使用一套单子系统来将所有不纯的计算与程序的其余部分隔离开。关于单子的更多信息，请参见第 2 章。

`Haskell` 中的副作用是隐藏的，因此泛化到任何单子类型的操作在运行时可能会也可能不会产生副作用，这取决于所使用的具体单子。简而言之，“副作用”意味着每次 `IO` 操作后，系统的状态都可能发生改变。由于函数可以改变状态——例如改变变量的内容，我们可以说该函数具有副作用。

`Haskell` 是一种函数式语言，因为程序的求值过程等同于以最纯粹、最自然的数学方式对函数进行求值。这与 `C` 和 `Java` 等标准语言不同，在这些语言中，求值过程以语句序列的形式一个接一个地发生——被称为命令式语言/范式。在过去几年中，像 `F#` 或 `Swift` 这样不纯的函数式语言得到了越来越多的采用。

在创建云计算应用时，理解 `Haskell` 程序的结构并遵循一些基本步骤（将在第 2 章中描述）非常重要。让我们概述这些步骤。

*   在最顶层，`Haskell` 软件由一组模块构成。这些模块使得能够控制所有包含的代码，并在云中大型分布式软件中复用代码。

*   模块的顶层由一系列声明组成。声明用于定义普通值、数据类型、类型类以及一些固定信息等内容。

*   在更低一层是表达式。在 `Haskell` 编写的软件应用中定义表达式的方式非常重要。表达式表示具有静态类型的值。表达式是 `Haskell` 编程的核心。

*   在最后一层是词法结构，它捕捉了软件在文本文件中的具体表现形式。

## 一点 `Haskell` 历史

要完整讨论 `Haskell` 的历史是一项艰巨的任务。以下是摘自《`Haskell` 98 报告》（[`https://www.haskell.org/onlinereport/`](https://www.haskell.org/onlinereport/)）。

> 1987 年 9 月，在俄勒冈州波特兰举行的函数式编程语言和计算机架构会议（`FPCA '87`）上召开了一次会议，讨论函数式编程社区中一个不幸的局面：已经出现了十几种非严格纯函数式编程语言，它们在表达能力和语义基础上都很相似。与会者强烈共识是，这类函数式语言更广泛的应用因缺乏通用语言而受到阻碍。会议决定成立一个委员会来设计这样一种语言，以促进新思想的更快交流，为实际应用程序开发提供稳定基础，并作为一个工具鼓励其他人使用函数式语言。本文档描述了该委员会努力的成果：一种名为 `Haskell` 的纯函数式编程语言，以逻辑学家 `Haskell B. Curry` 的名字命名，他的工作为我们大部分工作提供了逻辑基础。

由于云计算和大数据对发展中的技术产生的巨大影响，`Haskell` 每天都在不断发展。重点集中在以下几个方面。

- 语法元素：模式守卫、递归 `do` 表示法、词法作用域类型变量、元编程功能

- 类型系统的创新：多参数类型类、函数依赖、存在类型、局部全称多态和任意秩类型

- 控制扩展：单子状态、异常和并发

正如我们所提到的，本书并非 `Haskell` 入门指南。我们提醒您有两个标准：98 和 2010。主要的编译器 `GHC` 以不同方式扩展了这些语言。建议您阅读《`Haskell` 98 报告》和《`Haskell` 2010 语言报告》（[`https://www.haskell.org/onlinereport/haskell2010/`](https://www.haskell.org/onlinereport/haskell2010/)）；两者均可在互联网上免费获取。

## 云与 `Haskell`

本节讨论为云环境设计分布式进程和实现进程的问题。与其他初始实现相比，目的不是改变 `API`。`API`，例如将 `Erlang` 风格的并发和分布式编程结合到 `Haskell` 中以提供通用网络传输 `API` 的努力、旨在将静态闭包发送到远程节点的库，或是用于分布式编程的非常丰富的 `API`，都是我们在使用 `Haskell` 为云环境开发应用过程中可以使用的几个例子。真正的目标是在网络层和传输层获得更多灵活性，例如共享内存、`IP` 和 `HPC` 互连以及配置（即邻居发现启动和调整网络参数）。在使用 `Haskell` 设计和实现云应用软件时，最好同时考虑两种方案，如图 1-1 和图 1-2 所示。

![A431532_1_En_1_Fig1_HTML.jpg](img/A431532_1_En_1_Fig1_HTML.jpg)

图 1-1. `Haskell` 云模块依赖关系（图片来源于 [`http://haskell-distributed.github.io/wiki/newdesign.html`](http://haskell-distributed.github.io/wiki/newdesign.html)）

图 1-1 指出了 Cloud Haskell 初始启动实现中不同模块之间的一些依赖关系。箭头表示依赖关系的方向。

图 1-1 表明初始实现使用基于 `TCP/IP`（`Haskell` network (`IP`) 库）的单一特定传输。

![A431532_1_En_1_Fig2_HTML.jpg](img/A431532_1_En_1_Fig2_HTML.jpg)

图 1-2. 设计模块（图片来源于 [`http://haskell-distributed.github.io/wiki/newdesign.html`](http://haskell-distributed.github.io/wiki/newdesign.html)）

图 1-2 展示了新设计中提供的各种模块。我们将一个通用系统分为两层：`Cloud Haskell` 层和网络传输层。每层都有一个后端包，可与不同的传输方式一起使用。

根据官方文档（`http://haskell-distributed.github.io/wiki/newdesign.html`），建议使用 `Haskell` 设计和开发的应用程序使用 `Cloud Haskell` 层。

> 完整的应用程序必然依赖于特定的 `Cloud Haskell` 后端，并且需要（希望是微小的）代码更改来切换后端。然而，可以编写仅依赖于 `Cloud Haskell` 包的可重用分布式算法库。

以下代码示例 `CountingSomeWords` 说明了在分布式编程环境中如何使用必要的导入，以及如何使它们与 `MapReduce` 协同工作。

```haskell
module CountingSomeWords
( Document
, countingWordsLocally
, countingWordsDistributed
, __remoteTable
) where
import Control.Distributed.Process
import Control.Distributed.Process.Closure
import MapReduce
import MonoDistrMapReduce hiding (__remoteTable)
import Prelude hiding (Word)

type DocumentsWithWords  = String
type SomeWord      = String
type HowOften = Int
type countWords = Int

countingSomeWords :: MapReduce FilePath DocumentsWithWords SomeWord HowOften HowOften
countingSomeWords = MapReduce {
    aMap    = const (map (, 1) . words)
  , aReduce = const sum
  }

countingWordsLocally :: Map FilePath DocumentsWithWords -> Map SomeWord HowOften
countingWordsLocally = localMapReduce countWords

countingSomeWords_ :: () -> MapReduce FilePath DocumentsWithWords SomeWord HowOften HowOften
countingSomeWords_ () = countingSomeWords

remotable ['countWords_]

countingWordsDistributed :: [NodeId] -> Map FilePath DocumentsWithWords -> Process (Map SomeWord HowOften)
countingWordsDistributed = distrMapReduce ($(mkClosure 'countWords_) ())
```

下一个示例将展示如何在 `Haskell` 中使用云计算最重要的特性之一。

```haskell
module MapReduce
( -- * Map-reduce 框架和实现
  MapReduce(..)
, localMapReduce
  -- * Map-reduce 算法组件
, reducePerKey
, groupByKey
  -- * 从 Data.Map 重导出
, Map
) where

import Data.Typeable (Typeable)
import Data.Map (Map)
import qualified Data.Map as Map (mapWithKey, fromListWith, toList)
import Control.Arrow (second)

-- | MapReduce 框架
data MapReduce k1 v1 k2 v2 v3 = MapReduce {
    mrMap    :: k1 -> v1 -> [(k2, v2)]
  , mrReduce :: k2 -> [v2] -> v3
  } deriving (Typeable)

-- | map-reduce 算法的本地（非分布式）实现
--
-- 这可被视为 map-reduce 的规范；请参阅
-- /Ralf Laemmel 的《Google 的 MapReduce 编程模型再探讨》/ ()
localMapReduce :: forall k1 k2 v1 v2 v3. Ord k2 =>
  MapReduce k1 v1 k2 v2 v3
  -> Map k1 v1
  -> Map k2 v3
localMapReduce mr = reducePerKey mr . groupByKey . mapPerKey mr

reducePerKey :: MapReduce k1 v1 k2 v2 v3 -> Map k2 [v2] -> Map k2 v3
reducePerKey mr = Map.mapWithKey (mrReduce mr)

groupByKey :: Ord k2 => [(k2, v2)] -> Map k2 [v2]
groupByKey = Map.fromListWith (++) . map (second return)

mapPerKey :: MapReduce k1 v1 k2 v2 v3 -> Map k1 v1 -> [(k2, v2)]
mapPerKey mr = concatMap (uncurry (mrMap mr)) . Map.toList
```

## 本书结构

本书包含两部分。