# 16. MapReduce

本章的目标是阐述在云应用开发中使用增量和迭代过程技术的重要性。诸如 PageRank 之类的智能应用对不断变化的数据集执行迭代计算。我们将指出，为了对整个大型 MapReduce 迭代作业实现所需的数据集变更，迭代计算代价过于高昂。

我们通过实现基于增量和迭代计算的解决方案，介绍了表征数据集变化的主要元素。您将看到这些变化如何仅影响数据集中的极小部分。


## 增量与迭代技术

迭代计算是众多领域云应用中的重要组成部分。网页搜索引擎中的 PageRank 算法就是一个很好的例子，用于优化的梯度下降算法则是另一个典型。这些算法在推荐系统或链接预测中应用尤为广泛。在大量（可能为非结构化）数据中搜索数据是一项巨大挑战，因为获取结果可能需要数小时甚至数天。同时，数据极具动态性，可能每分钟都在变化，因此需要快速获得结果，以保证所得结果的准确性。如果算法运行的数据不是最新的，那么结果很可能是过时或不准确的。为了获得准确结果，频繁刷新数据的迭代计算非常重要。遗憾的是，这开销巨大，因此需要具备对非结构化数据进行增量处理的能力。正如我们在前几章中讨论的，MapReduce 是云环境中数据分析最常用的平台。

迭代算法会在每次迭代中对给定的数据集执行相同的计算，从而不断改进结果。当连续两次迭代结果的差异足够小时，算法就会停止。这里涉及两种类型的数据：静态数据（即输入数据集）和动态数据（即每次迭代的输出）。

当前迭代的结果与上一次迭代的结果仅有细微差别。连续两次迭代的输出很少相互依赖。在当前迭代中更新的元素只会影响下一次迭代中的少量元素，因此某些部分会比其它部分收敛得更快。这些技术在图论中有所应用，特别是当顶点（节点）的变化会影响其邻居节点的情况。对于某些算法，更新可以异步完成，从而消除了迭代之间的壁垒。

由于收敛速度慢，许多迭代算法并不适合当前的系统。过去几年提出和开发的迭代算法——例如 HaLoop、Twister（由 J. Ekanayake、H. Li、B. Zhang、T. Gunarathne、S. H. Bac、J. Qiu 和 G. Fox 在题为《Twister: a runtime for iterative mapreduce》的文章中提出）、Stateful Bulk Processing（由 D. Logothetis、C. Olston、B. Reed、K. C. Webb 和 K. Yocum 在题为《Stateful bulk processing for incremental analytics》的文章中提出）、Naiad 和 Incoop——都是为了进一步支持增量与迭代技术而开发的，但并非所有这些都可靠。这些算法在实现时都非常轻量级。如果我们专注于任务调度循环并考虑缓存机制，迭代计算的效率将会得到提升。系统还需要其他特定的分析和转换任务。对于大型数据集，处理将在多个系统上实现，这些系统需要通过工作流框架来管理工作。在 MapReduce（以及其他训练大型数据集的模型中），有必要监控预处理数据的数据流，并为训练算法和后处理分别配备特定的系统。

有一些理由支持将迭代集成到数据流中，而不是为不同的任务创建专门的系统。

- 不再需要管理框架，因为将迭代直接集成到数据流中，可以将分析管道视为一个统一的元素。
- 数据流可以轻松优化。
- 数据流适用于分布式算法，并在机器学习领域得到广泛应用。

某些算法属于异步迭代计算，尤其是那些更新大量参数的机器学习和数据挖掘算法。同步算法基于图；更新依赖于参数的值。例如，在《i² MapReduce: Incremental Iterative MapReduce》工作论文中，作者 Yanfeng Zhang 和 Shimin Chen 提出并实现了一种名为 Map-Reduce Bipartite Graph（MRBGraph）的模型，用于说明包含映射器和归约器之间循环的迭代与增量计算。在同步方法中，所有参数同时并行更新，输入来自上一次迭代的参数值。在异步方法中，参数的更新基于参数输入的最新值。研究表明，异步方法通常比同步方法更高效。

迭代算法主要基于 `update`（更新）函数。`update` 函数表示一个无状态的过程，它会改变顶点 V 范围内（即存储在 V 及所有邻居顶点和对应边中的数据）的数据，并设置后续在另一个顶点上执行 `update` 函数。

确保同时运行的 `update` 函数的范围不会重叠。这导致了基于迭代算法的完全一致模型。这是一件好事，但也有其不便之处：由于 `update` 函数需要在至少相隔两个顶点的差异下运行，并行性受到限制。在大多数情况下，`update` 函数并不使用范围中的所有数据。边一致性（edge consistency）的一个好处是，对 `update` 函数的顶点和相邻边的访问由读写操作表示；但对于相邻顶点，访问是只读的。这提高了并行性，因为一个 `update` 函数的范围重叠很少，可以安全地并行运行。这也允许所有函数并行运行，从而实现最大并行性。

我们在本节中多次提到了 PageRank 算法。该算法背后是基于概率论和线性代数的概念。谷歌使用它来显示与用户输入的关键词相关的链接。以下是该算法的 Haskell 实现。可从 [`https://github.com/derekchiang/Haskell-Page-Rank/blob/master/pagerank.hs`](https://github.com/derekchiang/Haskell-Page-Rank/blob/master/pagerank.hs) 下载。该解决方案和思路由 Derek Chiang 提出并实现。



```haskell
import           Data.Map    (Map, empty, insert, insertWith, lookup,
mapWithKey, member, size)
import           Data.Maybe  (fromJust)
import           Debug.Trace (trace)
import           Prelude     hiding (lookup)
import           Text.Printf (printf)
type Node = Int
type PRValue = Double
type PageRank = Map Node PRValue
type InboundEdges = Map Node [Node]
type OutboundEdges = InboundEdges
parseLine :: (InboundEdges, OutboundEdges, Node) -> String -> (InboundEdges, OutboundEdges, Node)
parseLine (iEdges, oEdges, maxNode) line =
let ws = words line
(from, to) = (read $ ws !! 0, read $ ws !! 1)
in (insertWith ++ plusNode to [from] iEdges,
insertWith ++ plusNode from [to] oEdges,
max to (max maxNode from))
where
plusNode :: [Node] -> [Node] -> [Node]
plusNode new_node old_node =
new_node ++ old_node
newPageRank :: Int -> PageRank
newPageRank n =
let v :: Double = 1 / fromIntegral n
in go n v empty
where
go :: Int -> Double -> PageRank -> PageRank
go 0 _ pr = pr
go n v pr =
go (n-1) v $ insert (n-1) v pr
-- postProcess 的目标是处理没有出边的节点，
-- 在这种情况下，这些节点应被视为拥有指向其他所有节点的出边。
postProcess :: (InboundEdges, OutboundEdges, Node) -> (InboundEdges, OutboundEdges)
postProcess (iEdges, oEdges, maxNode) =
let numNodes = maxNode + 1
newIEdges = addAllNodes (numNodes-1) iEdges
in loop (numNodes-1) newIEdges oEdges
where
loop :: Int -> InboundEdges -> OutboundEdges -> (InboundEdges, OutboundEdges)
loop n iEdges oEdges
| n < 0 = (iEdges, oEdges)
| n `member` oEdges = loop (n-1) iEdges oEdges
| otherwise =
let newIEdges = mapWithKey (\k v -> if k /= n then v ++ [n] else v) iEdges
newOEdges = insert n [] oEdges
in loop (n-1) newIEdges newOEdges
-- 此函数确保每个节点都是 InboundEdges 映射中的键
addAllNodes :: Int -> InboundEdges -> InboundEdges
addAllNodes n iEdges
| n < 0 = iEdges
| n `member` iEdges = addAllNodes (n-1) iEdges
| otherwise = addAllNodes (n-1) $ insertWith (\new old -> new ++ old) n [] iEdges
parseGraph :: String -> (InboundEdges, OutboundEdges, PageRank)
parseGraph input =
let ls = lines input
(iEdges, oEdges) = postProcess $ foldl parseLine (empty, empty, 0) ls
numNodes = size iEdges
in (iEdges, oEdges, newPageRank numNodes)
loopProcess :: Int -> Double -> InboundEdges -> OutboundEdges -> PageRank -> PageRank
loopProcess 0 _ _ _ pageRank = pageRank
loopProcess n dampingFactor iEdges oEdges pageRank =
let newPageRank = loop' ((size pageRank) - 1) empty
in loopProcess (n-1) dampingFactor iEdges oEdges newPageRank
where
loop' :: Int -> PageRank -> PageRank
loop' n pr
| n < 0 = pr
| otherwise = loop' (n-1) (insert n (calcPR n dampingFactor iEdges oEdges pageRank) pr)
calcPR :: Int -> Double -> InboundEdges -> OutboundEdges -> PageRank -> Double
calcPR n d iEdges oEdges pageRank =
(1 - d) + d * (sum (map (\m -> (1 / fromIntegral (length (oEdges ! m))) * (pageRank ! m)) (iEdges ! n)))
process :: String -> Int -> Double -> PageRank
process input numIters dampingFactor =
let (iEdges, oEdges, pageRank) = parseGraph input
in loopProcess numIters dampingFactor iEdges oEdges pageRank
main :: IO ()
main = do
putStrLn "迭代次数是多少？"
numIters <- getLine
f <- readFile "input.txt"
-- 阻尼因子默认值为 0.85
writeFile "output.txt" $ show $ process f (read numIters :: Int) 0.85
```

这展示了迭代算法的工作原理。Haskell 也提供了一个已实现的 PageRank 版本，可以通过导入 `graph-utils` 包中的 `Data.Graph.PageRank` 模块来使用。你可以使用

```
pageRanks :: Graph gr => gr a b -> Double -> Double -> RankDic
```

为图中的每个页面计算排名，其中存储了如下的 PageRank 数据。

```
type RankDic = Map Node Double
```

### MapReduce 中的迭代计算

现在，让我们看看迭代计算在 MapReduce 中是如何工作的。

用户向迭代算法发送一组 MapReduce 作业。每个迭代必须至少包含一个作业。在每次迭代中，`map` 函数处理来自前一次迭代的结果和初始数据输入（即静态和动态数据），`reduce` 函数则合并中间数据，以输出当前迭代的动态数据。在分布式环境中，这些数据存储在分布式文件系统中，并作为下一次迭代的输入。通常，每次迭代通过一个作业完成。这就是为什么迭代计算在原生的 MapReduce 中效率不高的原因。MapReduce 的扩展提高了其在迭代计算中的效率。主要有两个方向。

-   第一个方向基于在单个 MapReduce 作业中创建内部数据流，所有计算都在此完成。采用这种方法，`reduce` 函数的结果直接发送给 `map` 函数。这降低了启动开销（因为动态数据无需从文件系统读取）。
-   缓存迭代不变数据，即输入数据，使得输入数据仅在第一次迭代中被读取一次。

MapReduce 中迭代技术的一个有趣应用是 Yucheng Low 等人提出的用于分布式计算的 GraphLab 框架的扩展。图中的数据首先通过特定领域的知识或分布式图划分启发式方法进行分区。每个分区的元素（一个元素称为一个原子）数量为 `k`，远大于机器的数量。每个原子以二进制压缩列表的形式存储在一个独立的文件中，该列表包含图生成命令（例如 `AddVertex` 或 `AddEdge`）。在每个原子中，包含了与分区边界相邻的顶点和边的信息。一个原子索引文件包含了顶点与其它原子文件位置之间的连接关系。该索引文件中的信息可以看作是一个元图，其中顶点是 `k` 个原子，边是原子之间的连接。

用户在分布式文件系统上构建原子图。哈希分区是一种适用于 MapReduce 的技术。图的构建需要对每个顶点和边执行 `map` 函数，而每个 `reduce` 函数则收集一个原子文件。原子文件的好处在于，可以在不从头重新执行整个流程的情况下进行修改。

数据并行 Haskell（DPH）是迭代计算的一个很好的 Haskell 示例（本节中的示例也可在 [`https://wiki.haskell.org/GHC/Data_Parallel_Haskell`](https://wiki.haskell.org/GHC/Data_Parallel_Haskell) 找到）。它是 GHC 的一个扩展，包含了用于嵌套数据并行（即，并行地对集合中的每个元素应用函数，并进行嵌套的并行调用）的库，利用了多核 CPU。目前，DPH 已不再由社区维护。最后一次更新是在 2012 年。当前版本提供了基于迭代计算创建应用程序的主要优势。

DPH 是一个附加组件。它的重点是向量化以及在多核系统上的并行执行。向量化的特点是，对 DPH 代码进行复杂的转换，将嵌套的数据并行转换为扁平的数据并行。这种转换对于并行执行的代码非常有用，并且能极大地简化负载均衡。嵌套的程度是固定的，用户不能创建自己的数据类型。主要的方法是使用不规则并行。如果你想获取这个库，请在命令提示符窗口中运行以下命令。

```
$ cabal update
$ cabal install dph-examples
```

在这些包中，也包含了一些安装好的示例。



DPH 在 Haskell 中引入了一种新的数据类型——并行数组（parallel arrays），以及针对这些数组的操作。如果你想定义一个并行数组，请使用`[:`和`:]`代替`[`和`]`。

- `[:e:]`表示并行数组的类型，其中包含类型为`e`的元素。
- `[:x, y, z:]`表示一个包含三个元素`x`、`y`、`z`的并行数组。
- `[:x+1 | x <- xs :]`表示一个数组推导式。

以下是列表（lists）与并行数组（parallel arrays）之间的区别：

- 并行数组具有严格的数据结构，这意味着如果使用了一个元素，那么所有其他元素也会被用到。因此，这些元素会以并行方式处理。
- 并行数组不能通过归纳方式定义。为了确保并行性，它们被视为一个整体。这就是它们无法被归纳定义的原因。
- 并行数组总是有限的。它们具有`foldP`函数，该函数是无向的，并且要求`input`函数是可结合的。一些聚合函数（如`permuteP`）在标准库中未实现。

下面是一个计算两个并行数组点积的示例。这里使用了并行数组推导式。

```
dotp :: Num a => [:a:] -> [:a:] -> a
dotp xs ys = sumP [:x * y | x <- xs | y <- ys:]
```

这是另一种实现版本。

```
[:x * y | (x, y) <- zipP xs ys:]
```

前面版本的`dotP`非常简单，但目前无法在此版本中编译和运行，因此我们需要对其进行修改。GHC 需要通过一种称为基于 DPH 的向量化（vectorization over DPH）的技术应用一些变换，以便将其从嵌套数据并行性转换为扁平数据并行性。

由于类型类不可用，我们不应当在并行代码中使用重载操作。由于此限制，`dotP`仅在`Double`类型上实现。

```
dotp_double :: [:Double:] -> [:Double:] -> Double
dotp_double xs ys = sumP [:x * y | x <- xs | y <- ys:]
```

由于存在数据类型限制，向量化无法应用于某些语言结构，因此`Prelude`不能完整使用。但 DPH 在`Data.Array.Parallel.Prelude`中提供了一个有限版本的`Prelude`，以及针对以下数值类型的额外模块： `Data.Array.Parallel.Prelude.Int`、`Data.Array.Parallel.Prelude.Double`、`Data.Array.Parallel.Prelude.Float`、`Data.Array.Parallel.Prelude.Word8`和`Data.Array.Parallel.Prelude.Bool`。实际上，这些模块包含相同的操作，但它们是针对单一数据类型具体实现的。要在具有不同类型元素的数组上使用相同的操作，需要导入所有相应的模块。如果程序员需要一个这些模块中未包含的函数，那么他需要自行实现并对其进行向量化。

为了编译和运行`dotp_double`，我们需要添加以下限定的导入语句。

```
import qualified Prelude
import Data.Array.Parallel
import Data.Array.Parallel.Prelude
import Data.Array.Parallel.Prelude.Double
```

我们需要注意向量化代码与非向量化代码之间的交互。简单类型可以在两者中使用并传递。并行数组不能直接传递，但`PArray`类型可以传递。有一个特殊的`Prelude`会导出`fromPArrayP`，这是一个针对并行数组中元素类型特定的转换函数。接下来，我们需要为我们的点积创建一个包装器（wrapper），该包装器将被导出并用于非向量化代码中。

```
dotp_wrapper :: PArray Double -> PArray Double -> Double
{-# NOINLINE dotp_wrapper #-}
dotp_wrapper v w = dotp_double (fromPArrayP v) (fromPArrayP w)
```

包装器应该是`NOINLINE`的，因为它不应被内联到非向量化代码中。

要使用并行数组的语法，我们需要通过`ParallelArrays`启用它。我们应该通过添加`-fvectorise`选项来告诉编译器我们将对一个模块进行向量化。代码要么整体向量化到一个模块中，要么完全不进行向量化，因此强烈建议将向量化代码和非向量化代码保持在不同的模块中。因此，对于`dotP`示例，我们得到以下内容。

```
{-# LANGUAGE ParallelArrays #-}
{-# OPTIONS_GHC -fvectorise #-}
module DotP (dotp_wrapper)
where
import qualified Prelude
import Data.Array.Parallel
import Data.Array.Parallel.Prelude
import Data.Array.Parallel.Prelude.Double
dotp_double :: [:Double:] -> [:Double:] -> Double
dotp_double xs ys = sumP [:x * y | x <- xs | y <- ys:]
dotp_wrapper :: PArray Double -> PArray Double -> Double
{-# NOINLINE dotp_wrapper #-}
dotp_wrapper v w = dotp_double (fromPArrayP v) (fromPArrayP w)
```

这段代码存储在一个名为`DotP.hs`的文件中。它按如下方式编译，使用`-Odph`（启用一些针对 DPH 的优化）和`-fdph-par`（选择标准的 DPH 后端库）。

```
ghc -c -Odph -fdph-par DotP.hs
```

最后一步是创建一个主模块，在其中调用向量化代码。此模块不进行向量化，这允许进行输入和输出。此外，两个列表被转换为并行数组，然后计算它们的点积，最后显示结果。

```
import Data.Array.Parallel
import Data.Array.Parallel.PArray (PArray, fromList)
import DotP (dotp_wrapper)  -- import vectorised code
main :: IO ()
main
= let v      = fromList [1..10]    -- convert lists...
      w      = fromList [1,2..20]  -- ...to parallel arrays
      result = dotp_wrapper v w    -- invoke vectorised code
  in
    print result                     -- print the result
```

该模块按你之前看到的方式编译。

```
ghc -c -Odph -fdph-par Main.hs
```

然后将两个模块链接到一个名为`dotp`的可执行文件中。

```
ghc -o dotp -threaded -fdph-par -rtsopts DotP.o Main.o
```

`-threaded`选项链接到基于多线程的 GHC 运行时。`-fdph-par`链接到 DPH 后端。`-rtsopts`确定参与代码执行的线程数量。

并行执行在非常大的数据集上非常高效，并且其好处显而易见。我们可以生成更大的输入数据，如下所示。

```
import System.Random (newStdGen)
import Data.Array.Parallel
import Data.Array.Parallel.PArray (PArray, randomRs)
import DotP (dotp_wrapper)  -- import vectorised code
main :: IO ()
main
= do
    gen1 <- newStdGen
    gen2 <- newStdGen
    let v = randomRs n range gen1
        w = randomRs n range gen2
    print $ dotp_wrapper v w   -- invoke vectorized code and print the result
  where
    n     = 10000        -- vector length
    range = (-100, 100)  -- range of vector elements
```

要使用我们生成的数据，只需遵循前面的步骤即可。



### 基于 MRBGraph 的增量迭代处理

您已经看到，将`reduce`函数的结果直接发送给`map`函数能够提升性能。这种循环将被建模为 MapReduce 二分图（MRBGraph）。`map`函数处理一条状态数据记录和一条结构数据记录。`reduce`函数处理中间数据，生成另一条状态数据记录，该记录将被发送给相应的映射器。在这种类型的图中，我们找到两种类型的节点：映射器节点和归约器节点。经过混洗的中间数据由从映射器到归约器的边（MR-边）表示，而迭代的状态数据则由从归约器到映射器的边（RM-边）表示。MRBGraph 的状态在每次迭代中都会得到改善，只有当 MRBGraph 的状态稳定（收敛状态）时，算法才会停止。

基于 MRBGraph 的增量迭代处理包括利用上一次收敛的状态数据。增量迭代处理的性能将得到提升。从收敛状态开始，第一次迭代产生的数据与输入数据仅存在一个微小的差异`ΔD`。`ΔD`中的变化可能包括对初始数据`D`的插入、修改或删除。因此，在 MR-边中，状态会受到影响，因为只有映射器会对数据执行这些操作。

只有`D(0)`和`D(2)`受到`ΔD`的影响，因此只需执行`mapper0`和`mapper2`。在执行它们之后，接下来归约器会在 MR-边`mapper0`和`mapper2`的末端运行。正在运行的归约器会将对应未运行归约器的 MR-边的上一次收敛 MR-边状态与最新的 MR-边状态合并。当归约器将结果发送给相应的映射器时，第一次迭代就完成了。正如预期的那样，RM-边中的部分动态状态数据可能会根据上一次迭代进行修改；因此，只有与已修改的 RM-边相对应的映射器需要运行。直到最后一次迭代，将会有一定数量的 RM-边和 MR-边发生变化，这将导致 MRBGraph 进入另一个状态。

此方法旨在避免不必要的计算。只有当输入状态或数据结构与上一次迭代相比发生变化时，`map`函数才会运行；只有当相应 MR-边的状态发生变化时，`reduce`函数才会运行。

为了实现 MRBGraph，归约器的输出会被发送回正确的映射器。根据 Zhang 和 Chen 的研究，这种行为被建模为 MRBGraph。从理论角度来看，映射器将作用于状态数据记录`r ^k (i)`和结构数据记录`S(i)`。归约器作用于中间数据，并对数据记录的状态`r ^(k+1)(i)`进行更新，该更新后的状态会被发送回正确的映射器，并复制到多个映射器上以备下一次迭代使用。

您必须考虑到在 MRBGraph 中，有两种类型的顶点：映射器顶点和归约器顶点。

### 本章小结

本章讨论了增量策略和迭代策略的以下方面和技术。

-   在应用中使用 MapReduce 的重要性，包括主要的优点和缺点
-   增量技术和迭代技术，以及如何将其整合到开发过程中
-   使用 MRBGraph 进行增量迭代处理
-   MapReduce 中的迭代计算
-   数据并行 Haskell (DPH)，重点介绍嵌套数据并行性

## 大数据与大型集群

MapReduce 代表了一种简单的编程模型，用于生成和处理大型数据集的应用程序。程序员需要做的就是实现`map`和`reduce`函数，如下所示：`map`函数处理一个`(key, value)`对，生成一个中间的`(key, value)`对列表；`reduce`函数将`map`函数生成的列表作为参数，合并所有对应相同中间键的中间值。

采用这种编程模型的程序，默认情况下会并行实现，并且可以在大型节点集群上运行。数据的分区方式、程序在集群中的执行调度、故障处理以及集群节点之间的通信都由运行时系统管理。

这样，任何程序员，即使没有并行和分布式编程经验，也能利用分布式系统提供的资源。采用 MapReduce 模型，应用程序具有可扩展性，因为可以在大量节点上处理 TB 级别的数据。自其出现以来，Google 的集群中每天都有成千上万个 MapReduce 作业被实现和执行。

为了更好地理解 MapReduce，本章包含了 Jeffrey Dean 等人在工作论文中提出的原始实现的一些技术细节，该论文可在[`https://static.googleusercontent.com/media/research.google.com/en//archive/mapreduce-osdi04.pdf`](https://static.googleusercontent.com/media/research.google.com/en//archive/mapreduce-osdi04.pdf)获取。

### 编程模型

正如其他涉及 MapReduce 的章节所述，输入由一组`(key/value)`对表示，输出则是另一组这样的对。程序员只需实现`map`和`reduce`函数。提醒一下，`map`函数将初始的键值对集合作为输入，并输出一个由这些键值对组成的中间列表，其中具有相同键的值会被分组，这些分组后的数据成为`reduce`函数的输入，`reduce`函数输出最终的键值对集合。一次`reduce`函数调用通常输出一个值或不输出任何值。它通过迭代器接收中间值，这在处理无法放入内存的大型数据列表时非常有用。

### 主节点数据结构

主节点只存储少量数据结构：对于每个映射步骤和每个归约步骤，都会保留任务的状态（其类型包括：空闲、进行中、已完成），以及非空闲状态的工作机器 ID。此外，主节点管理中间文件的路径，并使其可供映射或归约任务使用。如果一个已完成的映射任务输出了`R`个中间文件路径，主节点会存储每个文件的位置和大小。这些信息仅在映射任务完成时更新，并且会增量地向正在进行中的归约任务发送通知。

### 容错机制

由于需要处理大量数据，MapReduce 确保工作不会因故障而受到影响。

#### 工作节点故障

主节点会不时检查每个工作节点。如果工作节点未及时响应，则会被标记为故障。当一个工作节点完成一项任务时，该任务的状态变为空闲，这意味着它可以被调度到另一个工作节点上执行。当一个任务正在运行，但运行它的工作节点发生故障时，该任务会被重置为空闲状态，可供其他工作节点使用。当一个工作节点发生故障时，已完成的映射任务需要重新运行，因为它们的输出存储在本地工作节点上，因此一旦发生故障，输出将无法访问；但是

归约任务不需要重新执行，因为其结果被全局存储。当映射任务因故障而重新执行时，所有正在运行的归约任务都会收到此情况的通知，并开始从当前正在执行该映射任务的新工作节点读取数据（如果它们尚未从发生故障的工作节点读取过数据）。

#### 主节点故障

主节点会不时地将其状态写入主节点数据结构，记录检查点。如果一个主节点任务宕机，则会启动它的一个副本，从最后一个记录的检查点开始重新执行工作。如果只有一个主节点任务可用，那么整个 MapReduce 过程将被取消。用户可以检查是否发生了这种情况；并且可以重新启动 MapReduce 过程。



### 局部性

网络带宽对计算环境的影响不大。由于输入数据存储在本地工作节点上，因此网络带宽得以保留。Google 文件系统将每个文件划分为大小为 64MB 的数据块。每个数据块通常会在不同机器上存储多个副本（一般为三个）。数据按需传输。所有位置信息都告知主节点，主节点会规划一个映射任务（在工作节点上运行），该任务包含所有输入数据的一个副本。如果该工作节点发生故障，任务将由邻近的工作节点（例如，与故障节点处于同一网络中的工作节点）执行。通常，更多映射任务的输入数据是在本地读取的，因此不会占用网络带宽。

### 任务粒度

映射过程被划分为 `M` 个组件，归约过程被划分为 `R` 个组件。`M` 和 `R` 的值大于工作节点的数量。由于一个工作节点可同时执行多个任务，负载均衡得以改善。

发生故障时的恢复速度也得到了提升：如果一个工作节点发生故障，其任务会被分发到其他工作节点上。系统的性能描述如下：主节点执行的调度操作数量与 `M+R` 成正比，并在内存中保存 `MR` 个状态。（空间复杂度很小，因为 `O(MR)` 个状态中，每个映射任务和归约任务仅包含约 1 字节的数据。）

此外，用户通常会对 `R` 进行约束，因为每个归约任务都会将其结果“写入”一个不同的输出文件。在实践中，`M` 的选择会使得每个单独任务的输入数据量大约在 16 至 64 MB 之间（这导致本地优化效果更显著）。`R` 是我们预期使用的工作节点数量的一个小倍数。MapReduce 计算通常设置为 `M = 200000`、`R = 5000`，并使用 2000 个工作节点。

### 备份任务

导致 MapReduce 操作总执行时间延长的原因在于存在“掉队者”机器，这些机器在处理计算中最后几个任务时耗费了大量时间。

在集群系统中，你可以调度不同的任务，这可能会由于 CPU、内存、本地磁盘，甚至更糟的网络带宽问题，导致 MapReduce 代码执行缓慢。此外，还可能存在诸如机器初始化代码中的缺陷，或是禁用处理器缓存的错误。

存在一种用于减少掉队者的通用机制。当 MapReduce 操作即将完成时，主节点的执行程序会调度备份任务来处理仍在进行中的剩余任务。当主任务或备份任务执行完成时，该任务即被标记为已完成。你可以优化这一机制，使其通常会增加该操作在计算过程中所使用的资源。此策略有助于减少基于 MapReduce 的大型操作的完成时间。

### 分区函数

作为初始设定，用户会选择需要实现的归约任务和输出文件的数量 (`R`)。通过应用一个分区函数（该函数使用哈希处理中间键，例如 `hash (key) mod R`），数据被划分到这些任务中。这种方式似乎分区效果良好。当然，也存在使用其他基于键的函数进行数据分区的情况。针对此类特殊情况，MapReduce 库包含特殊的分区函数。例如，当输出是 URL 时，用户希望同一主机的所有输入都位于同一个文件中。为此，可以使用 `hash (Hostname(urlkey)) mod R` 来分区数据，从而使同一主机的所有输出 URL 都位于同一个文件中。

### 数据处理技术的实现

本节介绍在 Haskell 中实现 MapReduce 单子（monad）的方法。该实现也可在 `https://git://github.com/Julianporter/Haskell-MapReduce.git` 获取。以下示例在内存中实现了 MapReduce，充分考虑并采用了最佳的方案来分发任务，并利用高级线程和传统的映射器尽可能在最短时间内提供服务。



```haskell
-- | 定义 `MapReduce` 单子并导出必要函数的模块。
--
--   Mapper / reducer 被泛化为类型为
--   `a -> ([(s,a)] -> [(s',b)])` 的函数，这些函数通过单子的 bind
--   操作进行组合。 生成的单子通过调用 `runMapReduce` 在初始数据上执行。
--
--   对于仅希望编写使用类型为 `([s] -> [(s',b)])` 的函数的传统 map / reduce 算法的程序员，
--   提供了一个包装函数 `liftMR`，用于将此类函数转换为适当的单子函数。
module Parallel.MapReduce.Simple (
-- * 类型
MapReduce,
-- * 函数
--
-- ** 单子操作
return, (>>=),
-- ** 辅助函数
run, distribute, lift) where
import Data.List (nub)
import Control.Applicative (())
import Control.Monad (liftM)
import Control.DeepSeq (NFData)
import System.IO
import Prelude hiding (return,(>>=))
import Data.Digest.Pure.MD5
import Data.Binary
import qualified Data.ByteString.Lazy as B
import Control.Parallel.Strategies (parMap, rdeepseq)
-- | 并行 map 函数；它在功能上必须与 `map` 相同，
--   以某种方式将计算分布到所有可用节点上。
pMap :: (NFData b) => (a -> b)                  -- ^ 应用的函数
-> [a]                                  -- ^ 输入
-> [b]                                  -- ^ 输出
pMap = parMap rdeepseq
-- | `Monad` 的泛化版本，依赖于一对 `Tuple`，
--   当应用 `>>=` 时，这两个 `Tuple` 都会改变。
class MonadG m where
return :: a                             -- ^ 值。
-> m s x s a                    -- ^ 插入该值的转换
-- 通过将所有键值替换为指定值，
-- 使数据保持不变。
(>>=)  :: (Eq b,NFData s'',NFData c) =>
m s a s' b                      -- ^ 初始处理链
-> ( b -> m s' b s'' c )        -- ^ 要附加到其上的转换
-> m s a s'' c                  -- ^ 扩展的处理链
-- | 提供 MapReduce 单子（严格来说是广义单子）的基本类型。
-- 在定义中，
-- `(s,a)` 是输入数据列表中的条目类型，`(s',b)` 是输出数据列表中的条目类型，
-- 其中 `s` 和 `s'` 是数据类型，`a` 和 `b` 是键类型。
--
-- `MapReduce` 表示由一个或多个 MapReduce 阶段应用于数据的转换。
-- 输入数据的类型为 `[(s,a)]`，输出数据的类型为 `[(s',b)]`，
-- 其中 `s` 和 `s'` 是数据类型，`a`、`b` 是键类型。
--
-- 其结构有意对应用程序程序员保持不透明。
newtype MapReduce s a s' b = MR { runMR :: [(s,a)] -> [(s',b)] }
-- | 使 MapReduce 成为 `MonadG` 的实例
instance MonadG MapReduce where
return = ret
(>>=)  = bind
-- | 通过将所有键值替换为指定值，将值插入 `MapReduce`，
-- 同时保持数据不变。
ret :: a                                        -- ^ 值
-> MapReduce s x s a                    -- ^ 将值插入 `MapReduce` 的转换
-- 通过将所有键值替换为指定值，
-- 使数据保持不变。
ret k = MR (\ss -> [(s,k) | s  ss])
-- ^ 将泛化 mapper / reducer 应用到处理链的末尾以扩展该链。
bind :: (Eq b,NFData s'',NFData c) =>
MapReduce s a s' b              -- ^ 单子的初始状态
-> (b -> MapReduce s' b s'' c)          -- ^ 要附加到其上的转换
-> MapReduce s a s'' c                  -- ^ 扩展的转换链
bind f g = MR (\s ->
let
fs = runMR f s
gs = map g $ nub $ snd  fs
in
concat $ pMap (`runMR` fs) gs)
-- | 在给定初始数据的情况下执行一个 MapReduce MonadG。 因此，给定
--   一个 `MapReduce` `m` 和初始数据 `xs`，我们通过执行
--
--   `run m xs`
--   将 `m` 表示的转换应用到 `xs` 上。
run :: MapReduce s () s' b                      -- ^ 表示所需处理的 `MapReduce`
-> [s]                          -- ^ 初始数据
-> [(s',b)]                     -- ^ 将处理应用于数据的结果
run m ss = runMR m [(s,()) | s  s                         -- ^ 要哈希的值
-> Int                                  -- ^ 其哈希值
hash s = sum $ map fromIntegral (B.unpack h)
where
h = encode (md5 $ encode s)
-- | 在处理开始时使用的函数，用于确定要使用的处理线程数。
--   应将其作为构建 `MapReduce` 的起点。
--   因此，一个通用的 `MapReduce` 应该看起来像
--
--   `distribute >>= f1 >>= . . . >>= fn`
distribute :: (Binary s) => Int                 -- ^ 用于分布初始数据的线程数
-> MapReduce s () s Int         -- ^ 完成此操作所需的 `MapReduce`
distribute n = MR (\ss -> [(s,hash s `mod` n) | s  ss])
-- | 将 mapper / reducer 提升到 `MapReduce` 单子中的包装函数。
--   应用程序程序员可以使用此函数将他们的 mapper / reducer 透明地应用到 MapReduce 中，
--   而无需了解 MapReduce 实现的任何细节。
--
--   因此，仅使用传统 mapper 和 reducer 的通用 `MapReduce` 应该看起来像
--
--   `distribute >>= lift f1 >>= . . . >>= lift fn`
lift :: (Eq a) => ([s] -> [(s',b)])             -- 签名形式的传统 mapper / reducer
--  `([s] -> [(s',b)]`
-> a                                    -- 输入键
-> MapReduce s a s' b                   -- 包装为 `MapReduce` 实例的 mapper / reducer
lift f k = MR (\ss -> f $ fst  filter (\s -> k == snd s) ss)
```

## 总结

本章介绍了一种可用于大型集群和大数据环境的 MapReduce 解决方案。我们讨论了在为此类环境开发解决方案时需要考虑的具体思路，例如：

- 创建概念性编程模型
- 高级主数据结构
- 容错性
- 局部性与工作节点的存储位置
- 任务粒度
- 备份任务
- 分区技术
- 实现数据处理技术
