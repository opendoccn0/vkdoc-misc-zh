# 更多单子：现在用于推荐

你只需要重复调用`generateNextLk`，并传递上一轮的频繁项集和层数。这正是`unfoldr`的用武之地。因此，给定`generateL1`返回的初始频繁项集`l1`，生成所有频繁项集的一种可行方案如下所示。这个表达式将成为 Apriori 算法完整实现的一部分。

```
concat $ unfoldr (generateNextLk minSupport transactions) (1, l1)
```

最后一步是生成满足最小置信度的关联规则。Apriori 算法在此处的工作方式如下：从之前步骤中取出一个频繁项集*I*。然后，将该集合划分为两个不相交的集合*A*和*B*，且*A*非空。每个划分将产生一条规则 `A => B`，并需检查其是否达到最小置信度。对于每个频繁项集的所有可能划分都应执行此操作，这些划分可通过`powerset`函数获得。这正适合于列表单子。Haskell 代码是对此描述的直译：

```
generateAssocRules :: Double -> [Transaction] -> [FrequentSet]
                   -> [AssocRule]
generateAssocRules minConfidence transactions sets =
  do FrequentSet fs <- sets
     subset@(_:_) <- powerset $ S.toList fs
     let ssubset = S.fromList subset
         rule = AssocRule ssubset (fs `S.difference` ssubset)
     guard $ ruleConfidence transactions rule > minConfidence
     return rule

powerset :: [a] -> [[a]]
powerset [] = [[]]
powerset (x:xs) = powerset xs ++ map (x:) (powerset xs)
```

剩下的工作就是将所有这些函数拼接成一个实际的`apriori`函数。该函数接收数据集以及最小支持度和置信度，并返回满足这些要求的关联规则。我选择采用直接风格，将每个函数的结果传递给下一个函数，当然也可以使用`let`为每一步绑定变量，或者采用无点风格编写。

```
import Data.List (unfoldr)

apriori :: Double -> Double -> [Transaction] -> [AssocRule]
apriori minSupport minConfidence transactions =
  generateAssocRules minConfidence transactions
  $ concat $ unfoldr (generateNextLk minSupport transactions)
                     (1, generateL1 minSupport transactions)
```

### 搜索问题

计算机科学中的许多问题，当将其视为*搜索问题*时，能得到更好的解决。在搜索问题中，你虽然不知道如何直接得到答案，但你有办法探索可能的解空间，并且可以一直探索直到找到正确答案。通常，探索空间的方式类似于一棵树的形状。从一个可能的解出发，你可以生成一组其他可能的解来检查。这样，寻找所需值的过程就与遍历树非常相似。

### 图中的路径

图是使用这种方法解决的问题的一个良好来源。在本节中，你将看到其中一个实例。前几章介绍了只能旅行到特定时间点的时间机器的概念。现在你需要解决的问题是：找出两个年份之间的所有可能旅程。与之前的例子一样，模型将由一个边列表`(start, end)`构成的图来表示。同时假设图中不存在自环（即，不存在两个分量均为相同年份`y`的边`(y,y)`）。让我们思考一下函数的签名。你要寻找的是一个路径列表，每条路径表示为一个年份列表，连接节点`start`和节点`end`。

因此，你需要图结构和两个节点，结果将是一个节点列表的列表。

```
paths :: [(Int,Int)] -> Int -> Int -> [[Int]]
paths edges start end = undefined -- 在此处编写代码
```

请记住，在实际应用中，你会改用性能强大得多的`Data.Graph`模块，该模块在[第 4 章](https://doi.org/10.1007/978-1-4842-8581-7_4)中介绍过。然而，为了便于阐述，本节我将使用一个裸的二元组列表来对图进行建模。


```haskell
Prelude`函数`undefined`通常用作尚未编写代码的占位符。尝试执行此函数将导致错误，但它对于设计代码的整体结构很方便，可以用`undefined`标记那些稍后将被填充的漏洞。

与任何搜索算法一样，有几种情况需要处理。在一般情况下，您必须获取所有起点为`start`的节点（`o`，`t`），并找到这些边的目标与您想要结束的年份之间的路径。这个逻辑可以很容易地通过列表单子（`list monad`）和`guard`函数组合来编码。如您所见，以下代码几乎是刚才描述的逻辑的直接翻译：

```
import Control.Monad

paths :: [(Int,Int)] -> Int -> Int -> [[Int]]
paths edges start end =
  do (e_start, e_end) <- edges
     guard $ e_start == start
     subpath <- paths edges e_end end
     return $ start:subpath
```

然而，这段代码还不完全正确，因为您需要管理已到达旅程目标年份的情况。在这种情况下，您需要向这些路径添加一条额外的路径，该路径只有一个年份，该年份同时是起点和终点。为此，您可以使用`(:)`构造函数将元素附加到`e_paths`的开头。然而，在以下代码中，我选择使用`return`和`mplus`来展示`MonadPlus`函数如何在此场景中使用：

```
paths :: [(Int,Int)] -> Int -> Int -> [[Int]]
paths edges start end =
  let e_paths = do (e_start, e_end) <- edges
                   guard $ e_start == start
                   subpath <- paths edges e_end end
                   return $ start:subpath
  in if start == end
     then return [end] `mplus` e_paths
     else e_paths
```

如果您有一个像下面这样的图：

```
graph1 :: [(Int, Int)]
graph1 = [(2013,501),(2013,1004),(501,2558),(1004,2558)]
```

您可以在 GHCi 中轻松获取从 2013 年到 2558 年的所有路径。

```
*Chapter7.Graph> paths graph1 2013 2558
[[2013,501,2558],[2013,1004,2558]]
```

### 逻辑单子（The Logic Monad）

然而，当以朴素的方式探索搜索空间时，循环可能会产生问题。例如，取另一个图，其中 501 年和 1004 年之间存在一个循环：

```
graph2 :: [(Int, Int)]
graph2 = [(2013,501),(501,2558),(501,1004),(1004,501),(2013,2558)]
```

2013 年和 2558 年之间的路径列表是无限的（您总可以在 501 年和 1004 年之间再循环一次）。但是您仍然可以获取这些路径的一个有限集合，如下例所示：

```
*Chapter7.Graph> take 3 $ paths graph2 2013 2558
[[2013,501,2558],[2013,501,1004,501,2558],
 [2013,501,1004,501,1004,501,2558]]
```

这里的问题是路径`[2013,2558]`永远不会被找到，因为列表单子中体现的搜索策略需要首先找到所有经过 501 年的子路径（因为它是在探索边列表时被较早发现的）。这是由于每次遍历列表时，都是按照它们出现的顺序进行的。然而，这些子路径的列表是无限的，因此计算永远不会到达考虑`(2013,2558)`边的那一点。在这种情况下，将`(2013,2558)`写在`(2013,501)`之前可以解决问题，但我们通常不想依赖这些细节。

为了更好地控制搜索的进行方式，我将引入`Logic`单子，它可以在 Hackage 的`logict`包中的`Control.Monad.Logic`模块中找到（请记住，您可以使用`cabal install`安装它，或将其添加为项目的依赖项）。默认情况下，该单子的行为与列表单子相同，因此之前示例中的几乎所有代码现在只需更改函数的类型签名即可生效。

```
import Control.Monad.Logic

pathsL :: [(Int,Int)] -> Int -> Int -> Logic [Int]
pathsL edges start end =
  let e_paths = do (e_start, e_end) <- choices edges
                   guard $ e_start == start
                   subpath <- pathsL edges e_end end
                   return $ start:subpath
```


# 排版结果

在`if start == end then return [end] mplusè_paths else e_paths`中，

`choices :: [a] -> Logic a`

`choices` = `msum . map return`

## 第 7 章 更多单子：现在开始做推荐

唯一重要的新增内容是对新定义的 `choices` 函数的调用。该函数允许你在 `Logic` 计算中将一个列表转化为一组成功结果。这是通过返回列表中的每个元素（通过 `map return`），然后使用 `msum` 将这些成功结果合并在一起实现的。

在这个阶段，使用 `Logic` 单子的定义与使用列表实现的定义存在同样的问题。如果你使用来自 `Control.Monad.List` 模块的 `observeMany` 函数取出前三个解，你会观察到相同的遍历行为——即首先探索所有经过 501 年节点的路径。

```
*Chapter7.Graph> import Control.Monad.Logic
*Chapter7.Graph Control.Monad.Logic> observeMany 3 (pathsL graph2 2013 2558)
[[2013,501,2558],[2013,501,1004,501,2558],[2013,501,1004,501,1004,501,2558]]
```

为了解决这个问题，`Logic` 引入了一组**公平**（fair）的运算符，也就是说，这组运算符不会对计算中的任何可能分支给予优先权。

你可以看到 `mplus`（用于合并结果的常用函数，它先取第一个参数的所有结果，再取第二个参数的所有结果）与 `interleave`（每次需要新元素时，从两个参数中各取一个）之间的区别。

```
*Chapter7.Graph Control.Monad.Logic> [1,2] `mplus` [3,4]
[1,2,3,4]
*Chapter7.Graph Control.Monad.Logic> [1,2] interleave [3,4]
[1,3,2,4]
```

还有一个 `(>>=)` 的公平替代品，名为 `(>>-)`。然而，由于绑定运算符不同，你不能再使用 `do` 表示法。因此，你需要对 `pathsL` 函数进行脱糖处理，并使用单子原语重写它，正如练习 7-4 所要求的。

`choices` 的定义取自 Edward Z. Yang 的文章《Adventures in Three Monads》。

## 第 7 章 更多单子：现在开始做推荐

### 练习 7-4. 对单子表示法进行脱糖处理

使用第 6 章中讲解的规则，用 `(>>=)` 和 `return` 重写 `pathsL` 函数，不再使用 `do` 表示法。请记住，`guard` 是一个普通函数，而非特殊语法，因此你不需要对它做任何不同于其他函数的处理。

将 `(>>=)` 替换为 `(>>-)` 后，得到了路径算法的下一个迭代版本。

```haskell
pathsLFair :: [(Int,Int)] -> Int -> Int -> Logic [Int]
pathsLFair edges start end =
    let e_paths = choices edges >>- \(e_start, e_end) ->
                  guard (e_start == start) >>
                  pathsLFair edges e_end end >>- \subpath ->
                  return $ start:subpath
    in if start == end then return [end] interleave e_paths else e_paths
```

现在问题消失了。边以不同的顺序被访问，这种顺序为所有元素赋予了公平的优先权，你也能得到 `[2013,2558]` 这条路径了。

```
*Chapter7.Graph Control.Monad.Logic> observeMany 3 $ pathsLFair graph2 2013 2558
[[2013,501,2558],[2013,2558],[2013,501,1004,501,2558]]
```

这个例子仅对 `logict` 包的功能做了浅显的展示。该包还提供了更多组合子，允许程序员以逻辑编程风格进行编程，支持回溯、截断、条件分支等功能，因此如果你需要实现其他搜索问题的解决方案，我鼓励你查阅其文档。`Logic` 也是一个示例，展示了单子如何被用来将其他计算范式嵌入到 Haskell 内部，同时又不失其原生风格。

### 单子与列表，重探

到目前为止，你已经看到列表作为单子被用于返回多个值的模型中。在本节中，你将学习单子与列表相关的另外两种方式：首先，是执行类似常规列表操作（例如 map 和 fold）但工作在单子环境中的函数；其次，是列表推导语法如何被扩展以适用于任何单子。

## 第 7 章 更多单子：现在开始做推荐

### 在单子下合并值



在某些情况下，你可能希望对列表中的所有元素执行一个计算，但该计算发生在单子（monad）内部，而非一个纯函数。针对这些情况，`Control.Monad` 模块包含了一系列以 `M` 结尾的函数，这些函数提供了与常见列表函数类似的功能。在本节中，你将获得一个关于这些函数的高层概览，并了解在哪些场景中应用它们。

这些函数中的第一个是 `mapM`，其类型为 `Monad m => (a -> m b) -> [a] -> m [b]`。`mapM` 函数将一个单子函数应用于列表中的每个元素，并在你所使用的单子内部将每个元素的执行过程串联起来。例如，假设你有一个简单的函数，用于将一个字符串前置到另一个字符串前面。但不是使用额外的参数，而是想使用通过 `Reader` 单子建模的某种全局上下文。

```haskell
import Control.Monad.Reader

addPrefix :: String -> Reader String String
addPrefix s = ask >>= \p -> return $ p ++ s
```

现在，如果你有一个字符串列表，你想将同一个字符串前置到所有这些字符串前面，直觉上可能会使用 `map`。然而，`map` 并不是解决办法。我们可以通过查看你想执行的表达式的类型来试着找出原因。

```haskell
*Chapter7.UnderAMonad> :t map addPrefix
map addPrefix :: [String] -> [Reader String String]
```

使用 `map` 得到的并不是一个能将列表中所有字符串都前缀化的函数。相反，返回值是一个计算（computations）列表，其中每个计算都需要一个上下文来执行其动作。如果你使用 `mapM`，所有这些计算都将处于同一个 `Reader` 单子之下，因此能共享一个上下文。事实证明，这正是你需要的。

```haskell
addPrefixL :: [String] -> Reader String [String]
addPrefixL = mapM addPrefix
```

你可以通过在解释器中测试来检查该函数是否按预期工作。

```haskell
*Chapter7.UnderAMonad> runReader (addPrefixL ["one","two"]) "**-"
["**-one","**-two"]
```

**第七章 更多单子：现在看建议**

在某些情况下，你并不关心计算的结果，而只关心函数对列表元素产生的其他副作用。例如，假设你想使用 `Writer` 单子记录一系列数据。在这种情况下，你并不真正关心返回值，只关心字符串被追加到计算的日志中。针对这些情况，`mapM` 有一个名为 `mapM_` 的变体，它不返回此类值。以下是如何使用它来编写日志函数：

```haskell
import Control.Monad.Writer

logInformation :: [String] -> Writer String ()
logInformation = mapM_ (\s -> tell (s ++ "\n"))
```

你同样可以使用解释器来检查该函数是否按预期工作。

```haskell
*Chapter7.UnderAMonad> runWriter $ logInformation ["one","two"]
((),"one\ntwo\n")
```

`Control.Monad` 模块还提供了函数 `forM` 和 `forM_`，它们分别是 `mapM` 和 `mapM_` 的参数反转版本。也就是说，列表作为第一个参数，函数作为第二个参数。使用 `forM`，你可以写出非常像 Java 或 C# 中 for-each 循环的代码。前面的函数可以重写如下：

```haskell
logInformation infos = forM_ infos $ \s -> tell (s ++ "\n")
```

`mapM` 和 `forM` 实际上是更通用的 `sequence` 函数的特化版本，该函数在同一单子上下文下执行一组单子值的所有动作。`sequence` 的类型是 `Monad m => [m a] -> m [a]`。练习 7-5 为你编写 `sequence` 和 `mapM` 的定义提供了提示。

**练习 7-5. `sequence` 和 `mapM` 的定义**

尝试编写 `sequence` 的定义。使用 `do` 记法和模式匹配来实现。与任何其他列表函数一样，你应考虑空列表以及列表有头有尾的情况。请记住，`x <- v` 从类型为 `v :: m a` 的单子中“提取”出包装的值，并将其绑定为类型为 `x :: a` 的值。

对于 `mapM` 函数，提示是将其写为另外两个函数的组合。你应该使用的函数已经在前述的“从共享上下文中为字符串列表添加公共前缀”的例子中展示过。




# 第 7 章 更多单子：现在来谈推荐功能

请注意，`sequence`（以及`mapM`和`forM`）的行为主要取决于计算发生时所用的单子。例如，如果你要序列化的是一个`Maybe`值列表，其行为是：仅当列表中所有元素都是`Just`值时，才返回`Just`；如果列表中任一元素是`Nothing`，则返回`Nothing`。这一行为源自`(>>=)`在`Maybe`中的运作方式。

与模块提供“升级版”映射函数类似，它也提供了在单子框架下工作的折叠函数。执行该任务的函数是`foldM :: Monad m => (a -> b -> m a) -> a -> [b] -> m a`。注意，这里没有左折叠和右折叠的区分：`foldM`始终执行左折叠（如果你需要向右折叠，只需在应用该函数前反转列表即可）。日志记录功能再次为你展示了使用此函数的场景。这次，我将呈现一个阶乘版本，它除了计算结果外，还会记录求值所需的折叠步数。代码使用了`(>>)`而非`do`表示法，因为这样代码更加简洁。

```
factorialSteps :: Integer -> Writer (Sum Integer) Integer
factorialSteps n = foldM (\f x -> tell (Sum 1) >> return (f*x)) 1 [1 .. n]
```

遍历过程中的最后一个函数是`filterM`，它基于单子谓词过滤列表中的一些值。在 Haskell 社区中，常使用`filterM`和列表单子来简洁地定义返回列表*幂集*的函数。

```
powerset :: [a] -> [[a]]
powerset = filterM (\_ -> [False,True])
```

该函数的运作核心在于利用了列表单子下计算的非确定性。`powerset`函数并未简单地返回`True`或`False`来决定是否将元素包含在过滤后的列表中，而是使用了一个返回两种选择的表达式（如果将`[False,True]`重写为返回`False` `mplus` `return True`，这一点会更清晰）。每个元素的所有可能选择将生成一组可能的**状态**：每个状态对应原列表的一个子集。

除了`mapM`、`forM`、`sequence`、`foldM`和`filterM`之外，还有诸如`zipWithM`和`replicateM`等其他函数，它们作为列表函数的对应物存在，并在各种场景下都能发挥作用。我鼓励你在 Hackage 上阅读它们的文档。

# 第 7 章 更多单子：现在来谈推荐功能

### LiftM 与 ap

在上一章中，你了解到每个单子都包含一个名为`liftM`的函数，其类型为`Monad m => (a -> b) -> m a -> m b`。这个函数允许你将任何纯函数转换为在单子上运作的函数（通常称为*提升*）。正如你已看到的，这使得每个`Monad`都是一个`Functor`。这一方法延续到你面对一个需要提升的、具有多个参数的函数。针对这种情况，`Control.Monad`模块提供了`liftM2`、`liftM3`等函数，它们将具有两个、三个或更多参数的函数转换为单子形式。

然而，需要一组针对不同参数数量的函数家族，这与 Haskell 代码通常追求的优雅似乎不太一致。人们期望存在一种适用于任意参数数量的解决方案。

这个解决方案确实存在，它叫做`ap`。这个函数的类型为`Monad m => m (a -> b) -> m a -> m b`。签名上的这一微小变化允许你将这些函数链式组合。例如，假设你想提升`compare`函数。首先，将整个函数包装到单子中，以满足第一个参数的类型。你可以这样操作：`Prelude> :t return compare`

```
return compare :: (Monad m, Ord a) => m (a -> a -> Ordering)
```

接着，使用`ap`来传入第一个参数。然后，你会得到另一个期望少一个参数的函数。你可以将`ap`视为在使用单子时对`($)`的替代。因此，假设`x`的类型为`m a`，你会得到：


好的，作为高级文档工程师和翻译员，我将遵循您的注意事项和示例，将提供的英文文本翻译成中文。


`return compare àp\` x :: (Monad m, Ord a) => m (a -> Ordering)`

最后，你可以再次使用 `ap` 来喂入最后一个参数并得到最终结果。

根据经验法则，你可以将任何形如 `liftMn f x1 x2 ... xn` 的调用替换为返回 `f àp\` x1 àp\` x2 àp\` ... àp\` xn`。这种能力在另一个重要的 Haskell 类型类 `Applicative` 中扮演着重要角色，该类型类将在[第 10 章](https://doi.org/10.1007/978-1-4842-8581-7_10)中介绍。

### Monad 推导式

列表推导式语法与 `do` 记法之间的相似性并非巧合。

事实上，在 Haskell 的早期，即 1992 年，Philip Wadler 就提出了一种适用于任何单子的通用语法。然而，最终决定将任意单子的 `do` 记法分开保留，而推导式语法仅用于列表。2011 年，GHC 编译器中引入了重新设计的单子推导式，可以通过 `MonadComprehensions` 扩展来启用。

理解单子推导式语法的最佳方式是将其与你应该已经熟悉的 `do` 记法进行比较。第一条转换规则指出，语法推导式中的生成器对应于 `do` 记法中的绑定。或者更简单地说，`e <- m` 在两种语法中保持不变。推导式开头的表达式在 `do` 记法中会被转换为对 `return` 的调用。利用这两条规则，你可以翻译上一章中关于 `Maybe` 的例子，该例子如下所示：

```
purchaseValueWithDo :: Integer -> Maybe Double
purchaseValueWithDo purchaseId
  = do n <- numberItemsByPurchaseId purchaseId
       productId <- productIdByPurchaseId purchaseId
       price <- priceByProductId productId
       return $ fromInteger n * price
```

将其转换为推导式语法如下：

```
{-# LANGUAGE MonadComprehensions #-}
purchaseValueWithDo :: Integer -> Maybe Double
purchaseValueWithDo purchaseId =
  [ fromInteger n * price
  | n <- numberItemsByPurchaseId purchaseId
  , productId <- productIdByPurchaseId purchaseId
  , price <- priceByProductId productId ]
```

另一方面，你已经看到推导式允许比简单的生成器丰富得多的语法。单子推导式也可以与该其他语法一起使用，但在许多情况下，这样做需要单子实现比仅仅 `Monad` 更强的类型类。守卫就是一个例子，它被转换为对 `guard` 函数的调用，因此表达式必须封装在 `MonadPlus` 实例中。这是一个例子：

```
[ price | price <- priceByProductId productId, price > 5.0 ]
```

前面的代码将被转换为以下内容：

```
do price <- priceByProductId productId
   guard price > 5.0
   return price
```

分组和并行推导式也分别需要实例化 `MonadGroup`（提供 `mgroupWith`）和 `MonadZip`（提供 `mzip`）类型类的单子。然而，Haskell 平台仅为列表单子提供了这些实例，第三方包也只对那些结构类似的数据类型（例如数据库表）实现了这些类型类，所以我在此不会深入探讨更多细节。

对于列表推导式来说，变换的理解有些棘手。通常，像 `[ g x1 ... xn | x1 <- m1, ..., xn <- mn, then f by e ]` 这样的表达式会被转换为以下内容：

```
do (x1, ..., xn) <- f (\(x1, ..., xn) -> e)
                     (do x1 <- m1
                         ...
                         xn <- mn
                         return (x1, ..., xn))
   return g x1 ... xn
```

这段代码相当复杂，但它可以帮助你理解为什么一个复杂的表达式能工作。例如，在[第 3 章](https://doi.org/10.1007/978-1-4842-8581-7_3)中，你可以找到以下表达式：`[x*y | x <- [-1,1,-2], y <- [1,2,3], then sortWith by x]`。使用转换规则，该表达式等价于以下内容：

```
do (x, y) <- sortWith (\(x, y) -> x)
                      (do x <- [-1,1,2]
                          y <- [1,2,3]
                          return (x,y))
   return $ x*y
```

这些转换（即使在表面上看起来只是讲述同一事物的不同方式，因此显得重复）可以通过阐明单子到底是什么以及它们与其他计算结构的关系来帮助你理解。例如，如果你了解 Scala，你可能知道像下面这样的表达式：

```
for (x <- List(-1,1,2) ; y <- List(1,2,3) if x < y) yield x*y
```

会被编译器翻译如下。考虑到 Scala 使用面向对象的记法，`map` 和 `flatMap` 被写为列表的方法，匿名函数通过 `=>` 而非 `->` 引入。

```
List(-1,1,2).flatMap(x => List(1,2,3).withFilter(y => x < y).map(y => x*y))
```

你在这里可以看到的是，其思想与 Haskell 中的单子推导式相同。两种语言的主要区别在于，Scala 决定使用 `flatMap` 来建模类单子的结构，而 `flatMap` 等同于本章开头介绍的 `join` 组合子。但是，正如你之前所见，这两种定义是等价的。

你可以在其他意想不到的地方找到单子思想。例如，C# 的最新版本引入了一种类似 SQL 的语法。在语言参考中，你会找到从这种语法到标准函数调用的转换。参与这种转换的重要方法之一是 `SelectMany`，其签名如下：

```
public static IEnumerable<TResult> SelectMany<TSource, TResult> (
  this IEnumerable<TSource> source
, Func<TSource, IEnumerable<TResult>> selector )
```

语法有点冗长，但很容易理解。参数化类型的类型参数放在 `<` 和 `>` 之间。此外，方法签名中的所有类型参数都必须显式给出（这就是为什么方法名后面有 `<TSource, TResult>` 的原因）。函数类型没有特殊的语法，它仅仅被称为 `Func`。因此，如果我必须将此签名翻译成 Haskell，它看起来如下所示：

```
selectMany :: IEnumerable TSource
           -> (TSource -> IEnumerable TResult)
           -> IEnumerable TResult
```

但这正是 `(>>=)` 单子函数的类型签名！这表明你也可以从基本的 SQL 语法开始，引出单子的概念。事实上，这种类似 SQL 的语法现在被用于最初未预料到的方式，例如管理任务，但当你考虑到它们与单子的关系时，这就说得通了。

我举这些其他语言的最后几个例子的希望是，你能将 Haskell 的核心概念之一——单子，与你可能从其他语言编程经验中已经了解的知识联系起来。

### 组合单子

在本章和上一章中，我一直在谨慎地选择只使用一个单子的例子（即使是作为 `Reader`、`Writer` 和 `State` 的联合体工作的 `RWS`，也只是一个单子）。然而，很明显，在某些情况下，你需要组合多个单子来架构你的代码。许多算法最好被解释为 `State`（用于维护一些内部数据）和 `Maybe` 给你的失败可能性（组合）的组合。在本节中，你将看到单子是如何组合的，特别关注*单子变换器*。

在某些情况下，你可以自行组合单子。让我们以一个函数为例，该函数将获取图中两点之间的所有可能路径（就像前面介绍的 `paths` 函数），但会将路径作为 `Writer` 单子的输出进行管理。

```
import Control.Monad
import Control.Monad.Writer

pathsWriter :: [(Int,Int)] -> Int -> Int -> [[Int]]
pathsWriter edges start end = map execWriter (pathsWriter' edges start end)

pathsWriter' :: [(Int,Int)] -> Int -> Int -> [Writer [Int] ()]
pathsWriter' edges start end =
  let e_paths = do (e_start, e_end) <- edges
                   guard $ e_start == start
                   subpath <- pathsWriter' edges e_end end
                   return $ do tell [start]
                               subpath
  in if start == end then tell [start] : e_paths else e_paths
```



```markdown
注意此段代码中的两点。首先，它使用了列表的 `Monoid` 实例，并在 `Writer` 中对其进行了应用。其次，你必须显式地管理单子中的变化。这一点在代码中清晰可见，因为存在一个嵌套的 `do` 块。在这里，这个块的作用是在执行子路径的 `Writer` 计算之前，通过 `tell` 操作创建一个新的 `Writer` 计算，并告知起始年份。最后，你还需要手动考虑如何执行已创建的计算；在此例中，解决方案是将 `execWriter` 映射到 `pathsWriter'` 返回的每一个元素上。

在这个例子中，代码依然清晰易读，每个单子的使用位置都得到了明确的界定（`do` 块的前半部分使用列表单子来遍历可能的路径，而 `Writer` 部分则被限定在嵌套块中）。然而，如果代码变得更为复杂，你可能需要在代码中间手动调用 `execWriter`，并将该计算产生的状态送入下一个 `Writer` 块。显然，对于单子的组合，需要一个更好的解决方案。

### 单子转换器

*单子转换器* 是 Haskell 中用于将多个单子的效果组合成一个新单子的首选方法。其他组合计算效果（如失败、状态等）的方法一直被（并将继续被）提出，但转换器仍然是使用最广泛的选项。`transformers` 和 `mtl` 包（Monad Transformer Library 的缩写）有数百个依赖它们的包。简而言之，一个单子转换器接收某个*基础单子*，并将其转换为一个具有额外计算效果的*新单子*。例如，在前面的代码中，我使用了类型 `[Writer [Int] ()]`，这可以被看作是将列表单子 `[()]`（它增加了非确定性）进行转换，以添加额外的输出（以 `Writer [Int]` 单子的形式）。形式化地说，单子转换器是一个具有以下结构的数据类型：

`MonadT e1 ... en m a`

让我们逐个解析这个通用转换器类型，以理解其通用结构：

- `MonadT` 是单子转换器的名称。它通常与转换器添加效果的单子名称一致。例如，`StateT` 为其他单子添加状态功能，`ListT` 添加非确定性，`ReaderT` 添加只读上下文，依此类推。
- `e1 ... en` 代表单子转换器可能需要任何额外的类型变量。多数情况下，没有额外的类型变量，例如 `MaybeT` 或 `ListT`；或者只有一个，例如需要内部状态类型的 state 转换器；但在某些情况下，例如 `RWST` 转换器，它就需要多个（`RWST` 需要一个用于只读上下文，一个用于只写输出，一个用于状态）。
- 然后，需要被转换或包装（这两个术语可互换使用）的单子出现在 `m` 类型变量的位置。
- `MonadT e1 ... en m` 的结果本身必须是一个单子，因此它需要一个额外的参数 `a` 来使其成为预期的 `* -> *` 类型。

由于这种结构，通过转换得到的单子看起来很像一个洋葱，其核心是一个内部单子，外部是多层为该基础单子添加额外功能的外壳。这样做的缺点是，内层中的计算必须被“提升”到最外层。这个功能由 `MonadTrans` 类型类（所有单子转换器的类）中唯一的函数 `lift` 提供。

```haskell
class MonadTrans t where
  lift :: Monad m => m a -> t m a
```

例如，如果你想将之前的代码转换为使用单子转换器，你必须在访问 `edges` 参数时包含一个 `lift`，以便使用 `do` 表示法。通过这个额外的调用，类型变成了示例中使用的单子。

`lift edges :: WriterT [Int] [] ()`

这样，你可以使用单子转换器重写示例。注意嵌套的 `do` 块已经消失了。如前所述，需要对 `edges` 进行 `lift`；但请注意，当使用 `tell` 时则不需要，因为这是单子最外层的功能。同时，代码已更改为使用 `MonadPlus` 的函数 `mplus`，而不是更具体的列表构造函数 `(:)`。

```haskell
import Control.Monad.Writer

pathsWriterT' :: [(Int,Int)] -> Int -> Int -> WriterT [Int] [] ()
pathsWriterT' edges start end =
  let e_paths = do (e_start, e_end) <- lift edges
                   guard $ e_start == start
                   tell [start]
                   pathsWriterT' edges e_end end
  in if start == end then tell [start] `mplus` e_paths else e_paths
```

与其他单子一样，每个单子转换器都有一个对应的函数，用于根据此类单子所需的额外信息来运行计算。在此示例中，代码使用 `execWriterT` 代替 `execWriter`，它返回包装在内部单子中的只写输出，在本例中为列表。

```haskell
pathsWriterT :: [(Int,Int)] -> Int -> Int -> [[Int]]
pathsWriterT edges start end = execWriterT (pathsWriterT' edges start end)
```

需要牢记的一点是，单子转换器不是*可交换的*。也就是说，结果单子的计算效果取决于其他转换。例如，单子 `StateT s []` 可以表示那些每条路径都有不同结果和不同内部状态的非确定性计算。但 `ListT (State s)` 表示那些可以返回多个结果，但状态在所有分支之间共享的计算。

一个经验法则是，效果的堆叠顺序与它们在转换器洋葱中出现的顺序直觉上相反。这与前面的描述一致：`StateT s []` 首先将状态加入组合中，然后将带有状态的结果包装成非确定性；而 `ListT (State s)` 首先将非确定性加入结果，然后为整个结果添加状态。

考虑下面这个结合了 `Reader` 和 `Writer` 的例子，前者是外层（因此使用 `tell` 时需要 `lift`，因为 `tell` 作用于 `Writer` 层）：

```haskell
import Control.Monad.Reader

readerWriterExample :: ReaderT Int (Writer String) Int
readerWriterExample = do x <- ask
                         lift . tell $ show x
                         return $ x + 1
```

当你执行该函数时，可以看到前述效果堆叠顺序相反的事实。最外层的调用对应于 `runWriter`（它是内部单子），而内层调用对应于 `runReaderT`（它“剥离”一层）。

```
*Chapter7.CombiningMonads> runWriter (runReaderT readerWriterExample 3)
(4,"3")
```

练习 7-6 将帮助你理解在涉及复杂单子栈的示例中 `lift` 是如何工作的，并进一步学习效果堆叠的顺序。

#### 练习 7-6. 同时处理两个状态

编写一个计算数字阶乘的函数。但不要使用通常的实现方式，而是采用基于两个状态的方法：一个用于保存递减的计数器，另一个用于保存阶乘结果。一种方法是将状态保存为一个元组，但本练习希望你使用 `StateT Integer (State Integer)` 单子来实现状态。因此，你必须使用 `lift` 来访问其中一个内部状态。运行该单子计算的最终代码应类似于 `execState (execStateT factorial x) 1`。

表 7-1 展示了每种最常见单子的内部表示方式，以及单子转换器如何改变基础单子 `m`。这些信息将是理解前面关于列表和状态的例子的关键。

| 单子 | 转换器 | 内部表示 | 转换描述 |
| :--- | :--- | :--- | :--- |
| `Identity` | `IdentityT` | `A` | `m a` 表示无转换。 |
| `[]` | `ListT` | `[a]` | `m [a]` 表示非确定性。如前所述，要获得对搜索策略的更多控制，请使用 `logict` 包中的 `Logic` 和 `LogicT`。 |
| `Maybe` | `MaybeT` | `Maybe a` | `m (Maybe a)` 表示可能失败的计算。 |
```


# 单子变换器

`Maybe a` 表示可能失败的计算。这个变换器不在 `mtl` 中，而是在一个独立的 `MaybeT` 包中。

`Reader r`、`ReaderT r`：`r -> a`、`r -> m a`：一个只读上下文类型 `r` 可用。

`Writer w`、`WriterT w`：`(a, w)`、`m (a, w)`：计算输出一个只写值类型 `w`，其中 `w` 必须是 `Monoid`。

`State s`、`StateT s`：`s -> (a, s)`、`s -> m (a, s)`：内部保持一个类型为 `s` 的内部状态。

要使用此表，请描述您想要的单子“洋葱”。递归地应用规则，在每种情况下将类型变量 `m` 替换为内部单子。例如，让我们这样做来描述 `StateT s Maybe` 和 `MaybeT (State s)` 之间的区别：

- `StateT s Maybe a = s -> Maybe (a, s)`，因此失败同时影响结果和状态。整个计算要么失败，要么不失败。
- `MaybeT (State s) a = (State s) (Maybe a) = s -> (Maybe a, s)`，其中失败仅影响结果，而不影响内部状态。

您肯定注意到了包含一个我之前没有介绍过的名为 `Identity`（可在 `Control.Monad.Identity` 模块中找到）的单子。这个单子不会为计算增加任何效果。`return` 是恒等函数，`bind` 仅仅是函数应用。这个单子的目的是作为单子“洋葱”的最内层单子，这允许您仅使用单子变换器来构建整个单子栈。例如，在 `mtl` 包中，`Reader r` 实际上被定义为 `ReaderT r Identity`。

### 单子类

到目前为止，变换器功能在 `transformers` 和 `mtl` 包中都可用。但是 `mtl` 包以一种巧妙的方式构建，并包含一个类型类层次结构，以消除大多数 `lift` 调用的需要。这样一来，使用变换器并不比使用从零开始构建的单子更困难。

以 `Reader` 单子为例。这个单子的基本操作是 `ask`、`local` 和 `reader`，这些是需要泛化的函数（其他函数，如 `asks`，可以使用它们编写）。在 `Control.Monad.Reader` 中，您可以找到 `MonadReader` 类型类，它由这些函数组成。

```haskell
class Monad m => MonadReader r m | m -> r where
  ask :: m r
  local :: (r -> r) -> m a -> m a
  reader :: (r -> a) -> m a
```

**注意**：在类型类声明中，您可以看到一个额外的信息：`m -> r`。这被称为函数依赖（functional dependency），将在第 [13](https://doi.org/10.1007/978-1-4842-8581-7_13) 章详细讨论。

然后，`mtl` 为每个包含 `ReaderT` 作为一层的单子变换器组合定义了 `MonadReader` 的实例。使用它们，您无需为使用 `ask`、`local` 和其他上下文处理函数而编写显式的 `lift`。对于其他单子变换器，也定义了类似的类型类和多个实例的组合：`MonadWriter`、`MonadState` 和 `MonadLogic`（`MonadLogic` 存在于 `logict` 包中）。与列表和 `Maybe` 中功能对应的类型类是通过 `MonadPlus` 获得的。

例如，如果您使用 `mtl` 包处理变换器，您可以重写之前的示例，无需显式调用 `lift` 来访问 `Writer` 层，如下所示：

```haskell
readerWriterExample :: ReaderT Int (Writer String) Int
readerWriterExample = do
  x <- ask
  tell $ show x
  return $ x + 1
```

但是这些类型类不仅有助于减少 `lift` 调用的需求，还使您能够给出涵盖特定单子层结构以及支持某些功能量的任何单子层结构的类型签名。这里有一个例子。

假设您想将之前的 `readerWriterExample` 函数包含在您的工具库中，并且您使用前面给出的类型签名来这样做。您将得到一个过于具体的函数。您只能使用签名中声明的精确单子组合来运行该函数。但是您编写的代码支持在任何包含 `ReaderT` 和 `WriterT` 功能的“洋葱”中运行。因此，您应该追求通用性，这可以通过使用单子类而不是显式栈来实现。

```haskell
readerWriterExample :: (MonadReader Int m, MonadWriter String m) => m Int
readerWriterExample = do
  x <- ask
  tell $ show x
  return $ x + 1
```

**注意**：上述代码需要启用 `FlexibleContexts` 扩展。否则，您会得到错误：`Non type-variable argument in the constraint: MonadReader Int m`。原因是 Haskell 标准不允许像 `Int` 这样的具体类型出现在约束中；上述扩展解除了此限制。

重要的部分以粗体显示。函数内部使用的单子功能信息编码在类型类约束中。在示例中，`m` 代表一个单子，它同时支持 `Reader` 和 `Writer` 功能。

为了证明这段代码确实是通用的，以下解释器会话使用 `ReaderT Int (Writer String)` 和 `RWS Int String Int` 单子（这里状态部分未被使用，但它仍然是一个支持 `MonadReader` 和 `MonadWriter` 操作的单子）运行相同的单子函数：

```haskell
*Chapter7.CombiningMonads> runWriter (runReaderT readerWriterExample 3)
(4,"3")
*Chapter7.CombiningMonads> runRWS readerWriterExample 3 0
(4,0,"3")
```

因此，如果您需要公开一个产生单子值的函数，与其使用显式单子（如 `Reader`、`Writer` 等），更好的做法是针对相应的类型类进行编程。这样，您将获得更好的可重用性，因为您库的用户可以使用任何他们想要的、嵌入了相应功能的变换器单子。

### 变换器 vs. MTL

正如本节开头所述，Haskell 平台中有两个不同的包支持单子变换器。`transformers` 包是核心包；它提供了所有单子变换器和 `MonadTrans` 类型类。`mtl` 包包含了该功能，外加单子类。如果您要导出的函数的类型包含单子，您应该尝试使用单子类，从而使用 `mtl`。

本节中的示例将在 `mtl` 中使用。如果您想改用 `transformers`，您需要将导入从 `Control.Monad.Something` 更改为 `Control.Monad.Trans.Something`。

在练习 7-7 中，您将创建一个使用多个单子变换器的函数 `paths`。请记住使用我刚刚解释的相应类型类来编程它。

### 练习 7-7: 单子变换器上的路径

编写一个新版本的 `pathsWriter`，它将图保存在一个只读上下文中。这意味着您需要使用 `MonadReader`（用于处理图）和 `MonadWriter`（用于处理路径）的功能，并包装基础的列表单子。为了检查函数的通用性，请使用两个不同的单子来提供所需的功能：`ReaderT r (WriterT w []) a` 和 `RWST r w s a`。

我想强调单子变换器对 Haskell 程序员的重要性。为您的应用程序设计一个单子栈，并在开发过程中添加或移除层是很常见的。然而，这并不意味着您的代码应该变得混乱不堪，每个函数都调用任何单子功能。使用类型类进行抽象的 `mtl` 解决方案允许您显式地说明每个函数中使用了哪些单子层，从而带来更好的可组合性和更高的可重用性。

### 总结



# 第七章：更多单子

本章深入探讨了上一章引入的单子概念。

- 本章解释了**列表单子**，它模拟了可能返回多个值的非确定性计算。你了解了如何使用这个单子来实现搜索问题。
- 当列表单子无法对搜索过程提供足够控制时，`Logic` 单子可以实现公平的合取与析取。
- 你学习了 `Monad` 的一个重要扩展，称为 `MonadPlus`，它允许你模拟失败和选择。通过使用其函数 `mzero` 和 `mplus`，你现在知道如何实现 Apriori 规则学习算法。
- 本章涵盖了单子实用函数的高级视图，例如 `sequence`、`mapM` 等。
- 你学习了如何将*列表推导式*语法推广到任何单子，通过 `MonadComprehensions` GHC 扩展来实现。这让你能够将 Haskell 单子与 Scala 和 C# 中的其他概念联系起来。
- 最后，你学习了如何使用*单子变换器*来组合不同的单子。

## 第八章：多核工作

Haskell 所体现的纯函数式编程的主要优势之一，是能够轻松实现并行运行代码。没有副作用意味着所有数据依赖关系在代码中都是显式的。因此，编译器（以及你）可以安排相互之间没有依赖关系的不同任务并行执行。

`Par` 单子让你能够明确指出代码中哪些部分会从并行运行中获益。`Par` 支持的模型允许你使用*期货*模型和*数据流并行*方法来编写代码。然后，一个调度器负责使用并行线程来运行你的代码。`Par` 是一个强大的抽象，因为你无需管理线程的创建和销毁；只需让库来完成它的工作即可。

然而，在某些情况下，多个并行任务需要以 `Par` 无法表达的方式共享资源。例如，在时间机器商店中，多个客户可能同时购买一些物品，这意味着多个数据库更新操作将同时发生。在这些场景中，确保资源以正确的方式并发访问至关重要。Haskell 的特色是**软件事务内存**，它利用从数据库系统中引入的事务概念来控制这种行为。

最后，你可能希望将计算任务分散到分布于网络中的多个节点上。连接这些节点的方法之一就是使用*消息队列*。在本章中，我们将了解如何使用 AMQP（一种消息队列协议）来交换简单的消息。

### 并行、并发与分布式

*并行编程*、*并发编程*和*分布式编程*这些术语之间总是存在一些混淆。*并发*是一种编程模型，它将计算设计为多个、通常是独立的控制线程。系统可以交错执行这些计算，也可以并行运行它们，但在任何情况下，给人的印象都是它们都在异步工作。并发应用程序的一个典型例子是 Web 服务器。许多客户端同时请求服务，从程序员的角度来看，每个请求都是独立且异步发生的。

在大多数情况下，这些线程需要访问某些共享资源。此时，你必须确保并发访问不会导致系统状态不一致。为此，人们开发了许多编程技术，包括锁、信号量和通道。在 Haskell 中，一种称为*软件事务内存（STM）*的模型将数据库中的原子事务概念引入到你的代码中，以实现支持回滚的乐观并发。

*并行*是指同时在多个计算机核心上执行代码的一种方式。并发任务通常并行运行以获得更好的性能。这种速度提升也可以应用于那些并非设计为并发、但其数据依赖关系允许算法的某些部分彼此独立运行的任务。想想快速排序算法：在每一步，列表被分成两部分，每部分分别排序。在这种情况下，这两个子列表的后续排序可以并行进行。

对于后一种情况，Haskell 是完美的平台。纯计算不会相互干扰，它们的数据依赖关系完全显式。稍后将介绍的 `Par` 单子遵循这一思路，并实现了任务的并行处理。

在许多情况下，并行和并发之间的混淆源于有副作用的语言。在 Java 或 C 等语言中，任何代码片段都可以访问和修改全局状态。因此，任何程度的并行都必须同时处理对这些共享资源的访问，因此在并发编程中是必需的。在那个语境下，你无法真正将两者分开。

并行编程通常与在同一计算机系统的不同核心（微处理器或 GPU）上运行任务相关联。但工作也可以分布在通过网络通信的不同计算机之间。这就是*分布式编程*发挥作用的地方。由于系统中的每个参与者都独立于其他参与者，任务的协调必须采用与单系统并行编程不同的方式。此外，通过网络进行通信在发生故障或高延迟时会带来限制。出于所有这些原因，分布式编程需要其他技术。

最大的挑战之一是确保可靠的通信：在网络上，消息可能会丢失、重复或乱序到达。在某些情况下，需要将消息路由到不同的参与者，或从可用池中选择一个参与者以高效执行。解决此问题的一个标准方法是引入一个中间*消息代理*。AMQP 是处理消息队列的常用协议。有多种实现方式；RabbitMQ 是广泛使用的一种。`amqp-worker` 包提供了一个简单的接口，用于通过此协议交换消息，并利用了几种 Haskell 特有的技术。

**小贴士** “并发是关于*同时处理*很多事情。并行是关于*同时做*很多事情。” – Rob Pike

Haskell 在并行、并发和分布式编程领域的范围，远大于本章将展示的内容。这里解释的库可以以许多其他方式使用，并且 Hackage 上还有许多其他包可用。对于并行编程，有 `parallel` 包，它提供了策略方法。并行不仅适用于处理器。`Accelerate` 可以构建在 GPU 上运行的代码。Haskell 的 `base` 包在 `Control.Concurrent` 模块中提供了用于并发的底层功能，包括可变内存位置 (`MVars`) 和信号量。`distributed-process` 包集引入了 Erlang 风格的参与者，它们可以共享代码和数据。Simon Marlow 所著的 *《Haskell 中的并行与并发编程》* 一书比本章更深入地描述了其中的几种技术。

### Par 单子

本节将重点介绍名为 `monad-par` 的并行编程包。该库中的函数主要围绕 `Par` 单子以及使用 `IVars` 进行



# 第 8 章：多核并行计算

### 异步未来（Futures）

我们先从一个简单的任务开始：对多个数字进行质因数分解。单个数字的质因数分解算法很简单：尝试用递增的自然数进行除法运算。如果某次除法余数为零，该数即为一个质因数。然后用原始数字除以该质因数，并重复上述过程。如果最终除数与被除数相等，则说明已找到最后一个质因数。以下是用 Haskell 实现的代码：

```
findFactors :: Integer -> [Integer]
findFactors 1 = [1]
findFactors n = let oneFactor = findFactor n 2
                 in oneFactor : (findFactors $ n `div` oneFactor)

findFactor :: Integer -> Integer -> Integer
findFactor n m | n == m = n
               | n `mod` m == 0 = m
               | otherwise = findFactor n (m + 1)
```

在程序的某个阶段，你需要对两个不同数字进行质因数分解。实现该功能的代码非常直观：

```
findTwoFactors :: Integer -> Integer -> ([Integer],[Integer])
findTwoFactors x y = (findFactors x, findFactors y)
```

但这种函数的效率并不高。即使系统拥有多个处理器，对 `x` 和 `y` 的质因数分解计算仍会按顺序执行（假设它们需要同时被完全求值）。

理想的情况是让 `findFactors x` 与 `findFactors y` 同时计算，如图 8-1 所示。

![图 8-1. 两个质因数分解的并行计算](img/index-284_1.jpg)

通过使用 `monad-par` 包，你可以轻松指示系统并行运行这两个 `findFactors` 调用。在 `Control.Monad.Par` 模块中，有一个名为 `spawnP` 的函数。我们来仔细看看它的类型签名：

```
spawnP :: NFData a => a -> Par (IVar a)
```

`spawnP` 的功能是将某个计算与程序其余部分并行执行。但从其签名中可以看到三个要点。首先，它要求被运行的计算类型必须支持 `NFData` 类型类。

如果你还记得，这是 `deepseq` 包中定义的类型，用于确保计算被完全求值。`spawnP` 施加这一约束，是为了确保代码确实能并行执行。如果没有这个约束，惰性求值模型可能导致计算在其他时间执行，从而丧失并行性的优势。由于 `spawnP` 能精确控制计算何时执行，因此 `monad-par` 的并行模型被称为*确定性并行*。

第二个要点是，结果被封装在 `Par` 类型中。这个类型是并行计算运行的单子。最后，`spawnP` 的返回值并非直接的结果值，而是一个 `IVar`。`IVar` 是一种*异步未来*，它承诺在请求时计算的结果可用。要从 `IVar` 中获取计算结果，必须调用 `get` 函数。若计算已完成，该函数会立即返回；若尚未完成，则会阻塞执行直到结果可用。这与 Scala 或 C# 的任务并行库（Task Parallel Library）中的模型相同。

只有 `Par` 单子内部才能调用 `spawnP` 和 `get`。要执行所有任务，你需要调用 `runPar` 并传入完整的并行计算流程。以下是一个改进版的 `findTwoFactors`，它在当前线程保持对 `y` 的质因数分解计算的同时，为 `x` 的质因数分解创建一个并行任务：

```
import Control.DeepSeq
import Control.Monad.Par

findTwoFactors :: Integer -> Integer -> ([Integer],[Integer])
findTwoFactors x y = runPar $ do
  factorsXVar <- spawnP $ findFactors x
  let factorsY = findFactors y
  _ = rnf factorsY
  factorsX <- get factorsXVar
  return (factorsX, factorsY)
```



注意调用 `deepseq` 库中的 `rnf` 来完全计算 `y` 的因式分解。

按上述步骤操作并不能立即创建并行任务；你还需要额外两步。首先，必须使用*线程化运行时*编译程序，这能让 GHC 生成使用多线程的代码。为此，请在 Cabal 文件中添加 `-threaded` 选项。

```cabal
executable chapter8
  hs-source-dirs: src
  main-is: Main.hs
  build-depends: base >= 4, monad-par, deepseq
  ghc-options: -Wall -threaded
```

此外，你需要为程序传递使用多个核心的参数。请记住，使用 `cabal` 或 `stack` 时，需要在传递给可执行文件的参数前加上两个短横线。

```shell
$ cabal run chapter8 -- +RTS -N2
```

`+RTS` 选项表示 Haskell 运行时参数的开头。具体而言，`-N2` 表示应使用两个处理器。你最多可以指定系统中的处理器数量。如果愿意，你也可以单独指定 `-N` 而不带数字，让 Haskell 运行时自行决定使用的处理器数量。

![index-286_1.jpg](img/index-286_1.jpg)

## 第 8 章 多核心并行

### 使用 IVar 的数据流并行

`monad-par` 包不仅提供了 future（未来值），还提供了一种更广泛的并行计算声明模型。你无需直接生成并行计算，而是指定几个计算步骤，这些步骤通过 `IVar` 共享中间结果。这些变量通过 `new` 创建。任务可以通过 `put` 函数向 `IVar` 写入数据，并通过 `get` 获取结果。请注意，`IVar` 是一种一次性写入变量。

我们来考虑为一个客户构建包含产品账单的信件的例子。这里将有四个不同的任务。一个任务会在数据库中搜索客户信息，另一个任务则对产品执行同样的操作。这些任务中的每一个都会通过相应的 `IVar` 与其他任务通信。另外两个任务将获取这些信息，并生成信件正文和信封文本。图 8-2 展示了这个图形。

***图 8-2.** 信件构建的数据流图*

以这种方式构建的计算总是遵循由 `IVar` 连接的任务图的结构。因此，这种模型被称为*数据流编程*。这种方法的主要优点是所有数据依赖关系都是显式的；它们恰好是由 `IVar` 指定的那些依赖关系。`monad-par` 库利用这些信息以并行方式调度任务。

以下代码实现了图 8-2 中的数据流图。请注意，在使用此模型和 `IVar` 时，使用 `fork` 替代 `spawnP`，`fork` 期望一个类型为 `Par ()` 的计算。

```haskell
printTicket :: Int -> Int -> [(Int,String)] -> [(Int,String)] -> String
printTicket idC idP clients products = runPar $ do
  clientV <- new
  productV <- new
  fork $ lookupPar clientV idC clients
  fork $ lookupPar productV idP products
  envV <- new
  letterV <- new
  fork $ printEnvelope clientV envV
  fork $ printLetter clientV productV letterV
  envS <- get envV
  letterS <- get letterV
  return $ envS ++ "\n\n" ++ letterS

lookupPar :: (Eq a, NFData b) => IVar (Maybe b) -> a -> [(a,b)] -> Par ()
lookupPar i _ [] = put i Nothing
lookupPar i x ((k,v):r) | x == k = put i $ Just v
                        | otherwise = lookupPar i x r

printEnvelope :: IVar (Maybe String) -> IVar String -> Par ()
printEnvelope clientV envV = do
  clientName <- get clientV
  case clientName of
    Nothing -> put envV "Unknown"
    Just n  -> put envV $ "To: " ++ n

printLetter :: IVar (Maybe String) -> IVar (Maybe String) -> IVar String -> Par ()
printLetter clientV productV letterV = do
  clientName <- get clientV
  productName <- get productV
  case (clientName, productName) of
    (Nothing, Nothing)      -> put letterV "Unknown"
    (Just n, Nothing)       -> put letterV $ n ++ " bought something"
```



# 第 8 章 多核并行处理

将数据流依赖关系与实际并行执行分离的一个有趣好处是，可以采用多种策略来调度任务。默认情况下，`monad-par`使用所谓的直接调度器。另外还有两种调度器可用：只需导入 `Control.Monad.Par.Scheds.Spark` 或 `Control.Monad.Par.Scheds.Trace` 替代 `Control.Monad.Par`，即可使用对应的调度器。

### 并行化 Apriori 算法

在本节的最后，让我们看看如何增强 Apriori 算法以使其并行执行。代码将基于[第 7 章](https://doi.org/10.1007/978-1-4842-8581-7_7)的实现。

如果你在处理列表，`monad-par`包中包含一个`parMap`函数。该函数的目的是对列表中的每个元素执行函数，并将每次应用并行化。为每个元素生成一个任务看似有些过度，但调度器会考虑系统中可用的核心数量。为了应用这个`parMap`函数，我们先将`generateL1`从单子风格改写为显式调用`map`和`concatMap`。以下代码与第[7](https://doi.org/10.1007/978-1-4842-8581-7_7)章中的代码完全等效：

```
generateL1 minSupp transactions =
  let c1 = noDups $
        concatMap (\(Transaction t) ->
          map (FrequentSet . S.singleton) $ S.toList t)
        transactions
      l1NotFiltered
        = map (\fs -> (fs, setSupport transactions fs > minSupp)) c1
  in concatMap (\(fs,b) -> if b then [fs] else []) l1NotFiltered
```

由于算法中的大部分时间都花在计算支持度上，因此选择这部分进行并行执行。此前，计算支持度是在`filter`内部完成的，它同时计算支持度并决定是否保留列表中的事务。现在这两项任务被拆分：在`l1NotFiltered`处计算集合支持度，然后在最终的`concatMap`中决定是否包含某个元素。之后，你只需将`map`改为`parMap`，并将整个计算包裹在`runPar`中，以利用 Apriori 算法中的数据流并行性。结果如下：

```
generateL1 minSupp transactions = runPar $ do
  let c1 = noDups $
        concatMap (\(Transaction t) ->
          map (FrequentSet . S.singleton) $ S.toList t)
        transactions
  l1NotFiltered
    <- parMap (\fs -> (fs, setSupport transactions fs > minSupp)) c1
  return $ concatMap (\(fs,b) -> if b then [fs] else []) l1NotFiltered
```

**注意：** 请记住，要使用`monad-par`，你的数据类型必须实例化`NFData`。

在某些情况下，这并非创建并行任务的最佳策略。不必使用`parMap`，你可以将列表对半分割，直到达到某个最小长度。一旦列表足够小，最好以顺序方式执行映射，因为创建并行任务会有一些开销。这是在新版`generateNextLk`函数中实现的方式。

```
generateNextLk :: Double -> [Transaction] -> (Int, [FrequentSet])
                  -> Maybe ([FrequentSet], (Int, [FrequentSet]))
generateNextLk _ _ (_, []) = Nothing
generateNextLk minSupp transactions (k, lk) =
  let ck1 = noDups $ [ FrequentSet $ a `S.union` b
                     | FrequentSet a <- lk, FrequentSet b <- lk
                     , S.size (a `S.intersection` b) == k - 1 ]
      lk1 = runPar $ filterLk minSupp transactions ck1
  in Just (lk1, (k+1, lk1))

filterLk :: Double -> [Transaction] -> [FrequentSet] -> Par [FrequentSet]
filterLk minSupp transactions ck =
  let lengthCk = length ck
  in if lengthCk <= 5
      then return $ filter (\fs -> setSupport transactions fs > minSupp) ck
      else let (l,r) = splitAt (lengthCk `div` 2) ck
           in do lVar <- spawn $ filterLk minSupp transactions l
                 lFiltered <- get lVar
                 rVar <- spawn $ filterLk minSupp transactions r
                 rFiltered <- get rVar
                 return $ lFiltered ++ rFiltered
```



# 如你所见，`monad-par`库能轻松为现有代码添加并行能力。该库的重点在于**未来值**（futures）和**数据流编程**（dataflow programming）。不过也存在其他方法。例如，`parallel`库使用了名为`Eval`的另一种单子，用于定义如何并行遍历特定数据结构。你可以在 Haskell 维基上找到关于此类及其他软件包的更多信息。1

### 并行化含副作用的任务

尚未介绍带有任意副作用的计算。但作为参考，了解`monad-par`包提供了另一个用于并行的单子会很有趣，该单子名为`ParIO`，位于`Control.Monad.Par.IO`模块中，它允许副作用。其接口与纯`Par`相同，只是运行计算时需通过`runParIO`函数实现。

请注意，该实现不保证各任务的执行顺序，因此结果将呈现副作用的不确定顺序。

许多操作列表或采用分治骨架的算法，都可以通过`monad-par`库轻松转化为并行算法。在练习 8-1 中，你需要对本书介绍的另一种数据挖掘算法——K 均值算法进行此操作。

#### 练习 8-1：并行 K 均值算法

编写第 6 章中开发的 K 均值算法的并行版本。为简化任务，你可以参考最初未使用单子的实现版本。请记住，在使用`parMap`等函数时，要权衡创建并行任务的开销是否超过其收益。

1 可参考[wiki.haskell.org/Applications_and_libraries/Concurrency_and_parallelism](http://wiki.haskell.org/Applications_and_libraries/Concurrency_and_parallelism)。

### 软件事务内存

在本节中，你将探讨多个执行线程相互交互并共享资源的问题；即*并发性*开始发挥作用。Haskell 允许你以经典方式设计并发工具（使用锁、信号量等），但本节将展示函数式编程风格如何使你运用更强大的抽象机制——*软件事务内存*。

开始之前，你应明确并发代码被视为副作用代码。当多个线程异步执行并共享资源时，它们执行操作的顺序会影响可观测的结果。相比之下，在纯代码中，函数求值的顺序无关紧要，因为结果总是相同的。

你将在下一章学习更多关于如何处理任意副作用的知识。目前只需知道，Haskell 使用一个名为`IO`的特殊单子，你可以在其中使用副作用。在代码中，有副作用和无副作用编程的唯一区别在于是否使用`do`表示法。

#### 资源的并发使用

让我们从一个简单示例开始 Haskell 的并发编程之旅：模拟多位客户从商店购买产品。初步近似中，仅考虑“时间机器商店”赚取金额的变化。创建这三个线程的代码如下：

```haskell
import Control.Concurrent

main :: IO ()
main = do v <- newMVar 10000
          forkIO $ updateMoney v
          forkIO $ updateMoney v
          forkIO $ updateMoney v
          _ <- getLine
          return ()

updateMoney :: MVar Integer -> IO ()
updateMoney v = do m <- takeMVar v
                   putStrLn $ "正在更新数值，当前值为 " ++ show m
                   putMVar v (m + 500) -- 假设单价固定
```

首先需要了解如何创建新的执行线程。



通过`Control.Concurrent`模块中的`forkIO`函数可以实现这一点。该函数接受一个类型为`IO ()`的动作作为参数，并开始并行执行该代码。

**注意**：`forkIO`会返回一个线程标识符，允许你暂停和停止刚刚创建的线程。然而，`Control.Concurrent`模块的功能不会在本书中详细介绍。

如你所见，`main`函数创建了三个运行相同代码的线程。接下来的问题是如何让这些线程协作并共享资源，因为默认情况下它们之间无法通信。答案是使用`MVar`——一个可以保存可变变量的盒子，该变量可以被读取或更新。在分叉线程之前，使用`newMVar`函数创建其中一个盒子，并将其作为参数传递给每个线程。这样，线程就能够以可变变量的形式访问共享资源。

每个线程可以使用`takeMVar`读取`MVar`的值，并使用`putMVar`写入新值。使得这种类型对并发有用的，是它在多个线程存在时表现出的特殊行为。你应该将`MVar`视为一个要么持有某个元素、要么为空的盒子。当你使用`takeMVar`时，要么读取其中持有的值并使盒子变空，要么阻塞直到有元素被放入其中。

相反，`putMVar`要么在盒子为空时写入新值，要么等待。此外，这些函数保证，如果线程被阻塞，则只有一个线程会被唤醒，并且线程将按先进先出的顺序得到服务，这意味着没有任何线程会独占所有事件。

请注意，代码末尾包含对`getLine`的调用。此函数的目的是等待用户输入。你需要它的原因是，当主线程结束其计算时，任何由`forkIO`创建的其他线程都会随之终止。因此，如果你想看到其他线程的效果，就需要添加一种方式让主线程继续执行。等待用户输入就是实现这一点的一种方法。

为了添加一些不同的操作，让我们新增一种线程，它只读取当前的货币值并将其打印在屏幕上。由于无需执行任何计算，你可以使用`readMVar`函数，它相当于先执行`takeMVar`再使用相同的值执行`putMVar`。那么，其代码如下所示：

```
readMoney :: MVar Integer -> IO ()
readMoney v = do m <- readMVar v
                 putStrLn $ "The current value is " ++ show m
```

为了让事情更有趣，我们再添加一个 3 到 15 秒之间的随机延迟。下面的函数使用`randomRIO`计算随机数（更多有关随机数的内容将在下一章介绍），然后调用`threadDelay`，该函数会让线程暂停若干微秒。请注意，使用`randomRIO`函数时，需要添加对`random`包的依赖。

```
import System.Random

randomDelay :: IO ()
randomDelay = do r <- randomRIO (3, 15)
                 threadDelay (r * 1000000)
```

最后，你可以编写一个`forkDelay`函数，该函数会生成`n`个线程，每个线程在开始前都有随机等待时间。

```
import Control.Monad

forkDelay :: Int -> IO () -> IO ()
forkDelay n f = replicateM_ n $ forkIO (randomDelay >> f)
```

创建五个更新线程和五个读取线程的实现方式如下：

```
main :: IO ()
main = do v <- newMVar 10000
          forkDelay 5 $ updateMoney v
          forkDelay 5 $ readMoney v
          _ <- getLine
          return ()
```

**注意**：所有与`MVar`相关的函数都不会强制对插入其中的数据进行求值。这可能会引发问题，因为执行某些代码的开销可能会在很久之后、在另一个计算的上下文中才被支付。你可能需要查看`strict-concurrency`包，以获取`MVar`的严格版本。

### 原子事务

让我们继续看一个更复杂的例子。核心思想仍然是客户购买特定产品，但在此例中，会涉及多个资源。



# 第 8 章 多核并行处理

第一个返回值仍将是商店赚取的金额，第二个返回值则是商店的当前库存，需要更新以反映已售出一件商品。与之前的情况类似，会添加一些额外的线程来读取金额和库存：

```haskell
main :: IO ()
main = do v <- newMVar 10000
          s <- newMVar [("a",7)]
          forkDelay 5 $ updateMoneyAndStock "a" 1000 v s
          forkDelay 5 $ printMoneyAndStock v s
          _ <- getLine -- 等待完成
          return ()

updateMoneyAndStock :: Eq a => a -> Integer
                    -> MVar Integer -> MVar [(a,Integer)] -> IO ()
updateMoneyAndStock product price money stock =
  do s <- takeMVar stock
     let Just productNo = lookup product s
     if productNo > 0
       then do m <- takeMVar money
               let newS = map (\(k,v) -> if k == product
                                         then (k,v-1)
                                         else (k,v)) s
               putMVar money (m + price) >> putMVar stock newS
       else putMVar stock s

printMoneyAndStock :: Show a => MVar Integer -> MVar [(a,Integer)] -> IO ()
printMoneyAndStock money stock = do m <- readMVar money
                                     s <- readMVar stock
                                     putStrLn $ show m ++ "\n" ++ show s
```

![](img/index-295_1.png)

你的第一印象可能是这段代码相当复杂。然而，你希望在库存尚有足够商品可售时才能更新库存和价格。如果无法完成购买，你也不希望阻塞对资金共享变量的访问。因此，你需要为这两种情况做好规划，并在交易不成功时恢复初始库存。

除了表面上的复杂性，这段代码还存在其他与多并发场景相关的问题。可能会出现某个`updateMoneyAndStock`线程占用了库存变量，然后`printMoneyAndStock`线程获取了资金变量的情况。此时整个执行过程被阻塞：更新线程因无法获取资金变量的所有权而必须阻塞，打印线程则因无法访问库存而无法继续。这正是*死锁*的典型实例。图 8-3 描绘了这种情形：每条竖线代表一个线程的执行。

***图 8-3.** 死锁示例*

另一个问题可能发生在下面这种情况：两个更新线程 U1 和 U2，以及一个我称之为 R 的读取线程。有可能 U1 更新了资金变量，紧接着 R 读取了该变量，获得了 U1 售出商品后的资金数额。然而，随后 U1 可以继续执行，并且整个 U2 也会被执行。到那时，库存变量将包含 U1 和 U2 两者的更改，而 R 获取的库存信息与其从资金变量获得的值不一致。在这种情况下，问题在于线程可能获得对*数据不一致的视角*。

这两个问题在多个代理同时更新和查询某些数据的系统中很常见。数据库系统就是最好的例子。解决方案以*事务*的形式出现。事务是一种计算过程，保证能够独立于其他事务可靠运行，并且始终拥有数据的一致视图。事务提供了一种假象，即整个计算过程作为数据库内的一个原子块运行，并确保数据保持其完整性。

`stm`包将这一思想引入 Haskell 编程领域。使用这个库，你可以定义代码块，系统会将其作为原子单元运行。在代码中，每个事务都被转换为`STM`单子内的计算。这个名称是软件事务内存（Software Transactional Memory）的缩写，这是该库所使用的事务实现技术。举例来说，以下是更新线程的一个版本，但使用了`STM`而非`MVar`：

```haskell
import Control.Concurrent.STM

updateMoneyAndStockStm :: Eq a => a -> Integer
                       -> TVar Integer -> TVar [(a,Integer)] -> STM ()
updateMoneyAndStockStm product price money stock =
  do s <- readTVar stock
```


```haskell
let Just productNo = lookup product s
```

```
if productNo > 0
```

```
then do m <- readTVar money
   let newS = map (\(k,v) -> if k == product
                              then (k,v-1)
                              else (k,v)) s
   writeTVar money (m + price) >> writeTVar stock newS
```

这里，我在讨论 ACID 事务，它确保每个事务后的原子性和一致性。大多数 SQL 数据库遵循 ACID 模型。其他数据库系统遵循 BASE 范式，该范式保证最终一致性。

# 第 8 章 在多个核心上工作

```
else return ()
```

使用 `stm` 时，应该使用 `TVar` 而非 `MVars`。与前者不同，`TVar` 可以按需多次读取和写入。因此，如果购买无法完成，无需重新写回库存。

`STM` 单子中的计算不能直接执行。相反，你必须调用 `atomically` 函数，将事务转移到 `IO` 单子中。例如，要延迟执行 `updater` 事务五次，你需要将 `main` 函数修改为如下形式：

```
main :: IO ()
main = do v <- newTVarIO 10000
          s <- newTVarIO [("a",7)]
          forkDelay 5 $ atomically $ updateMoneyAndStockStm "a" 1000 v s
          _ <- getLine -- 等待完成
          return ()
```

拥有像 `atomically` 这样的函数的一大优势是，你可以界定代码中哪些部分需要作为事务运行，哪些不需要。这对性能至关重要。保持事务性保证的成本很高，应尽可能少用。

### 回滚事务

处理数据库时，经常会遇到当前事务无法执行的情况。这通常涉及数据应维护的约束条件。例如，只有当某产品的对应库存数量大于零时，才能从商店库存中售出该商品。当中止事务时，你希望世界状态恢复到之前的时间点，仿佛从未发生过任何计算。这种操作称为*回滚*。

`stm` 包不仅将事务的原子性保证引入了 Haskell 世界，还提供了回滚某些代码片段的能力。要表示事务无法继续，你需要使用 `retry` 函数。例如，考虑客户想用卡支付的场景。首先，你需要检查卡系统是否正常工作。如果结果为否，则无法继续。

# 第 8 章 在多个核心上工作

```
payByCard :: Eq a => a -> Integer
          -> TVar Integer -> TVar [(a,Integer)] -> STM ()
payByCard product price money stock =
   do working <- isCardSystemWorking
      if not working
        then retry
        else updateMoneyAndStockStm product price money stock

isCardSystemWorking :: STM Bool
isCardSystemWorking = ...  -- 检查卡系统状态的代码已省略
```

使用 `retry` 的代码具有特殊行为。初次描述时，事务会反复执行，直到最终找到成功的场景。当然，这种方法会显得过度。在内部，`stm` 会跟踪哪些 `TVar` 影响该事务，并且仅当其中任何一个发生变化时才重新执行代码。不必手动实现这一功能，使得代码更加模块化和可维护。

前述示例还展示了事务的*组合性*。由于事务只是 `STM` 单子的一个值，你可以将多个事务组合成一个更大的事务。在示例中，卡系统检查与资金及库存更新分别定义，然后合并为更大的 `payByCard` 事务。

虽然 `retry` 是一个强大的工具，但在某些情况下，你可能希望选择一条不同于等待变量变化及不变量满足的路径。对于这些情况，`stm` 提供了 `orElse` 组合子。通常，`t1 orElse t2` 的行为如同 `t1`。然而，当 `t1` 调用 `retry` 时，`t1` 的效果会被回滚，然后执行 `t2`。


# 排版后的内容

如果`t2`成功结束，则不再做更多工作。如果`t2`也调用`retry`，则*整个*`òrElsè t2`事务会被重启。

下面的示例使用`orElse`来实现先尝试用卡支付，如果不行，则启动现金交易的行为：

```
pay :: Eq a => a -> Integer
-> TVar Integer -> TVar [(a,Integer)] -> STM ()
pay product price money stock
  = payByCard product price money stock `òrElsè`
    payByCash product price money stock
```

```
payByCash :: Eq a => a -> Integer
-> TVar Integer -> TVar [(a,Integer)] -> STM ()
payByCash = ... -- 省略了请求现金的代码
```

在练习 8-2 中，你可以利用你的事务知识来构建一个时间机器系统。

**练习 8-2. 穿越时空**

时间机器商店也提供时间旅行的服务。然而，顾客必须遵守一些限制：同一时刻最多只能有*n*个人在旅行（因为公司只有*n*台时间机器），并且绝对不能让两个人同时处于同一年代。

开发一个小型应用程序，其中顾客由不同的线程模拟，并通过谨慎使用`stm`库来始终满足这些限制。提示：使用一个共享的`TVar`来保存人们正在旅行的年份，并使用`retry`来阻止不满足规则的顾客进行旅行。

**生产者-消费者队列**

到目前为止，重点一直放在使用共享变量进行通信的线程上。

但在并发世界中，两个线程之间共享数据的方式还有很多。更重要的是，数据不仅可以在线程之间共享，还可以跨不同的进程或网络的不同部分共享。在本节中，你将了解如何使用队列来实现生产者-消费者模型。

例如，组织商店的一种方式是拥有多个前端线程或进程，以及一个后端。前端负责询问执行事务可能需要的所有信息。然而，它们不负责处理订单。这个责任属于后端。

**单进程队列**

如果你希望将所有计算保持在一个进程中，你可能会考虑使用`STM`来处理对数据的并发访问。如果只能使用`TVar`来实现这个解决方案，那将非常困难。你需要一个确定数量的可能进行通信的前端，并且后端必须时刻关注那些变量是否有新信息。更好的解决方案是停止使用`TVar`，转而使用*队列*。

`stm`包提供了几种队列。最简单的一种叫做`TQueue`。

你可以使用`writeTQueue`将新元素放入队列。此队列对可能排队等待的元素数量没有任何限制（除了系统中可用内存的明显限制），因此`writeTQueue`函数永远不会阻塞线程。相反的操作，即从队列中获取第一个元素，是通过`readTQueue`完成的。如果队列为空，线程将被阻塞。

在这个模型中，前端充当*生产者*；它为队列创建新元素，而后端则是从队列中获取信息的*消费者*。使用队列进行完整编排的实现可以如下所示：

```
import Control.Monad

main = do q <- newTQueueIO
          forkIO $ backend q        -- 创建一个后端
          replicateM_ 10 $ forkIO (frontend q) -- 创建 10 个前端
          _ <- getLine
          return ()

backend :: TQueue (String,Integer) -> IO ()
backend q = do
  m <- newTVarIO 10000
  s <- newTVarIO [("a",7)]
  forever $ atomically $ do (product,price) <- readTQueue q
                            pay product price m s

frontend :: TQueue (String,Integer) -> IO ()
frontend q = do (product,price) <- ... -- 从客户端获取购买信息
                atomically $ writeTQueue q (product,price)
```

其他类型的队列可以按两个轴进行分类。表 8-1 展示了四种可能性的名称。该表还给出了每个队列所在的包。这两个维度如下：

*   队列是*有界*大小还是*无界*。在有界队列的情况下，创建此类队列时需要将最大元素数量作为参数。当调用相应的`write`函数时，如果队列已满，线程将被阻塞，直到有更多空间可用。
*   队列是否*可关闭*。已关闭的队列无法再接收任何项目。发生这种情况时，每次对`write`函数的调用都会被有效地丢弃，每次`read`都会返回`Nothing`。请注意，队列关闭时的行为和队列为空时的行为是完全不同的。

**表 8-1. STM 队列的类型**

|           | **无界**               | **有界**               |
| :-------- | :--------------------- | :--------------------- |
| 不可关闭  | `TQueue` (包 `stm`)    | `TBQueue` (包 `stm`)   |
| 可关闭    | `TMQueue` (包 `stm-chans`) | `TBMQueue` (包 `stm-chans`) |

这两个维度可以组合成表 8-1 中的四种方式。

使用队列有助于设计练习 8-2 中的系统。实际上，练习 8-3 要求你使用队列来使商店中的客户管理更加公平。

**练习 8-3. 为旅行者排队**

在之前的练习中，所有顾客都试图同时访问有限数量的时间机器。这可能带来公平性问题，因为如果有多个线程在等待，`stm`不保证哪个线程会从`retry`中被唤醒。

另一种解决方案涉及使用一个队列，顾客将他们的请求放入其中，并由一个主线程在时间机器空闲时分配它们。使用`TBQueue`实现此解决方案。

**使用 AMQP 的消息队列**

先前解决方案的主要缺点是队列只能由来自同一进程的线程使用。但在许多情况下，你希望前端和后端是不同的、隔离的程序，甚至可能运行在网络中不同的机器上。这种情况下的主要问题是通信和资源共享：如何确保消息在进程之间正确传输，以及如何确保所有进程对消息队列有一致的视图。

Haskell 中有许多库可用于通过网络进行通信，从`network`包开始。然而，编写自己的消息传递协议似乎不是一个好主意。通信被认为是计算机科学中一个棘手的领域，因为很多事情都可能出错：消息可能丢失、重复、乱序到达，或者只是到达得非常晚。幸运的是，如果我们引入一个消息代理，我们就不需要编写任何这些代码。

*消息代理*只是一个程序，其唯一作用是管理节点和进程之间的通信。它们最基本的功能是连接端点，有时通过将消息转发给多个接收者。许多代理还引入了消息队列的概念，消息被保存直到它们被以某种方式处理。大多数支持队列的已部署消息代理使用*高级消息队列协议*，或 AMQP，这是本节的重点。

**安装 RabbitMQ**

为了运行本节中的代码，你需要在你的机器上有一个兼容 AMQP 的代理。我建议使用 RabbitMQ，可从[www.rabbitmq.com](http://www.rabbitmq.com)获取。该服务器运行在 Linux、Windows 和 Mac OS X 上，你也可以将其作为 Docker 镜像使用。在下面的代码中，我假设你已经在默认端口 5672 上以默认安全配置运行了 RabbitMQ，这样我们就可以以`guest`身份访问它。

AMQP 最简单的消息模型涉及四个元素，所有这些元素都在...



### AMQP 消息模型

在图 8-4 中，第一个概念是*队列*（`queues`），它存储一系列消息。每个队列通过一个名称来标识。接下来我们有*生产者*（`producers`）和*消费者*（`consumers`），它们分别向特定队列写入和读取消息。注意，这种区分并不绝对，因为同一个程序可能既向同一个队列发送消息，也从中接收消息。当我们讨论消息队列时，这三个元素显然都会涉及。

![](img/index-303_1.png)

**图 8-4.** AMQP 消息模型的高级视图

在此基础上，AMQP 定义了交换器（`exchange`）的概念。一个*交换器*是生产者和队列之间的中介。在这种消息模型中，生产者从不直接写入队列。相反，每条消息都被发送到一个交换器，由交换器决定消息应该被投递到哪个或哪些队列中。例如，考虑一条日志消息：不同的进程可能只想监听特定的严重级别。我们可以将每个级别建模为一个队列。在这种情况下，交换器根据我们的特定日志策略来分发消息。

AMQP 处理更多的通信需求。例如，你可以将消息队列用作工作队列（`work queue`）：在这种情况下，多个进程可以消费消息，但每条消息只能被消费一次。因此，消费者必须确认它们已经处理了一条消息，才能将其从工作队列中移除。

交换器的概念也被极大地泛化了：你可以拥有具有不同主题的队列，消费者可以订阅这些主题。如果你对这些可能性感兴趣，我强烈建议你查看 RabbitMQ 教程。

### Haskell 中的 AMQP

Hackage 上有多个用于 AMQP 通信的库。`amqp` 包提供了对协议完整特性集的访问，但代价是接口较为复杂。在此基础上，我们有 `amqp-conduit`，它将消息队列暴露为流（`streams`）（`conduit` 流式处理库将在下一章讨论）。在本节中，我们将研究 `amqp-worker`，它提供了一个简单的函数式接口。

**注意**：在撰写本文时，`amqp-worker` 仅与 `resource-pool` 的 0.2.x 系列版本兼容，因此你需要在你的 Cabal 文件中将后者约束为版本 < 0.3。

`amqp-worker` 的主要特点之一是其使用类型级别的机制来确保以正确的方式访问队列。具体来说，消息不仅仅被视为一个单纯的字节序列，而是被视为一个具体 Haskell 类型的表示。为了实现其目标，`amqp-worker` 要求你在使用队列之前先声明它们。你可以通过创建一个 `Queue` 类型的值来做到这一点。

```haskell
{-# LANGUAGE OverloadedStrings #-}

import Network.AMQP.Worker

import Control.Exception -- needed later

type Order = (String, Integer)

ordersQueue :: Queue Direct Order
ordersQueue = let testExchange = exchange "test"
              in queue testExchange "orders"
```

`queue` 函数接收两个参数。第二个参数是要连接的消息队列的名称，如果该队列不存在，则会创建它。正如我们之前讨论的，每个队列都与一个交换器相关联，因此我们还需要预先通过给交换器命名来声明它。任何连接到同一个交换器和同一个队列的客户端都能够发送和接收消息。类型签名中明确的一点是，`ordersQueue` 处理的是 `Order` 类型的消息。在本例中，我们的数据使用简单的元组表示，但 `amqp-worker` 也可以处理程序员自定义的类型。

**OVERLOADEDSTRINGS**

你可能已经注意到，我们需要启用 `OverloadedString` 扩展才能编译此代码。这是因为字面量 `"test"` 和 `"orders"` 的类型不是 `String`（Haskell 中的默认类型），而是 `Text`（在与其它语言互操作时常用的一种不同的表示）。我们将在第 [10](https://doi.org/10.1007/978-1-4842-8581-7_10) 章讨论这两者之间的区别以及如何在它们之间进行转换。

下一步是初始化连接。最简单的方法是使用一个包含所有连接数据的大字符串（尽管你不应该在真正的生产环境中使用这种方法，因为密码在代码中是可见的）。一旦连接建立，我们需要初始化我们想要使用的交换器和队列——仅仅编写定义它们的代码是不够的。这个过程的结果是一个连接标识符，我们随后用它来与 RabbitMQ 服务器进行通信。

```haskell
initialize :: IO Connection
initialize = do
  conn <- connect (fromURI "amqp://guest:guest@localhost:5672")
  initQueue conn ordersQueue
  return conn
```

对队列执行的最简单操作是发送消息。在我们的例子中，这正是前端所做的。一旦你有了数据，你只需要调用 `publish`。编译器确保你想要发送的消息类型与为队列声明的类型匹配。

```haskell
frontend :: Connection -> IO ()
frontend conn = do (product, price) <- ... -- get info
                   publish conn ordersQueue (product, price)
                   putStrLn "Message sent"
```

另一面是后端。在这种情况下，代码稍长一些。让我展示一下，然后逐步讨论：

```haskell
import Control.Concurrent.STM

backend :: Connection -> IO ()
backend conn = do
  m <- newTVarIO 1000
  s <- newTVarIO [("a", 7)]
  putStrLn "Starting backend..."
  worker def conn ordersQueue onBackendError (onBackendMessage m s)

onBackendMessage :: TVar Integer -> TVar [(String, Integer)]
                 -> Message Order -> IO ()
onBackendMessage m s Message { value = (product, price) }
  = do putStrLn $ "Received order " ++ show (product, price)
       atomically $ pay product price m s

onBackendError :: WorkerException SomeException -> IO ()
onBackendError e = putStrLn $ "ERROR: " ++ show e
```

在我们之前的代码基础上，我们仍然使用两个 `TVar` 来处理程序的状态。资金由变量 `m` 表示，当前库存由变量 `s` 表示。这是 Haskell 程序中一种非常常见的模式：每当需要保持一些可变状态时，就使用一个事务变量（`transactional variable`）来确保你的程序免于死锁和任何类型的竞态条件。

`amqp-worker` 的新特性来自于对 `worker` 的调用。这个函数接收连接和要监听的队列。可以提供额外的选项，但在此示例中，通过使用 `def` 将它们设置为默认值。每当一条消息到达队列时，可能会触发两个事件：

*   处理消息时可能发生某些错误。这时会调用错误处理器，在本例中是 `onBackendError`。该函数会附带问题的描述信息被调用，以便进一步检查，尽管在上述代码中我们只是打印了它。
*   如果消息成功到达，则会调用另一个处理器。在上述代码中，它是 `onBackendMessage`。信息（在本例中为 `Order` 类型）被包装在一个 `Message` 类型中，该类型包含关于投递的额外信息。如果我们对这些额外信息不感兴趣，我们可以直接获取内部消息作为 `value` 字段。请注意，实际调用 `pay` 的工作与我们使用 `TQueue` 的旧版本保持一致。

### 整合程序

为了完成我们的程序，我们需要将所有部分组合在一起。为了便于测试，我们将有一个单一的可执行文件，它根据从命令行调用它的方式来充当后端或前端。在 Haskell 中，可以通过调用 `System.Environment` 中的 `getArgs` 函数来获取命令行参数。




如果您不完全理解我们在这里使用 monadic 表示法的方式，请不要担心；下一章将专门介绍使用 `IO` monad 的输入和输出。

```
import System.Environment

main :: IO ()
main = do conn <- initialize
          args <- getArgs
          case args of
            "backend" : _ -> backend conn
            "frontend" : _ -> do frontend conn
                                 _ <- getLine
                                 return ()
```

**注意**：在调用 `frontend` 之后添加额外的 `getLine` 是必要的，以便在程序退出前给 `amqp-worker` 一些时间来发送消息。如果进程在调用 `publish` 后立即结束，消息可能无法正确投递。

要将这个简单的示例扩展到真实的网络，需要进行更多的工作来正确配置 `RabbitMQ`。如果您的通信模式很简单，`amqp-worker` 库可能就能很好地满足您的需求。这个库唯一的缺点是它固定了一种简单的消息传递模式；如果您需要更复杂的功能，可以切换到更广泛的 `amqp`。

# 第 8 章 在多个核心中工作

### 总结

在本章中，您了解了 Haskell 生态系统中一些关于并行、并发和分发的包。

*   `Par` monad 通过*futures*提供简单的并行性，这些*futures*是并行启动的计算，您可以在稍后的某个时间点请求其结果。
*   您了解了 monad 如何允许围绕*数据流*图的概念生成并行计算，其中依赖关系通过 `IVar` 定义。
*   在 GHC 中，可以通过 `forkIO` 创建新线程，并通过 `MVar` 共享信息来实现基本的*并发*。
*   在某些情况下，您需要以原子操作的形式对共享资源进行更长时间的访问。在这种情况下，您可以通过 `stm` 库使用*事务*。
*   除了简单的 `TVar` 变量，`stm` 库还提供了对几种类型的*队列*的抽象。示例主要关注 `TQueue`，它是一种非边界且不可关闭的队列。
*   最后，您了解了使用 `amqp-worker` 包通过消息队列进行通信的基础知识。

## 第 9 章 处理文件：IO 和 Conduit

在第一部分和第二部分中，您了解了纯求值的基础知识，以及它如何帮助并行化和分发代码。然而，有时您需要进入副作用的世界。我们将从查看 Haskell 中的简单输入和输出开始。开始时，信息将通过控制台输入，输出将打印在屏幕上。之后，您将学习如何使用持久化的数据存储方式，以及如何读写磁盘上的文件。

带有副作用的计算可能在很多方面出错；也许数据已损坏，或者网络连接断开。Haskell 包含一个异常机制，可以发出这些情况的信号，并允许您做出反应。在纯计算中，您一直使用 `Maybe` 和 `MonadPlus` 来处理错误场景。在本章结束时，您将清楚 Haskell 中不同错误处理方式之间的关系。

Haskell 惰性求值模型的一个问题是它给输入和输出带来了一些不可预测性。Haskell 社区提出了几种流式数据处理库来解决这个问题。本章将讨论 `conduit`，以及该库在处理文件和网络方面的一些应用。了解了所有这些信息后，您将准备好使用二进制序列化格式将客户端和产品数据保存到磁盘。为此，还将介绍 `binary` 库。

### 基本输入和输出

为了开始 Haskell 程序中副作用的旅程，让我们创建一些与控制台的简单交互。这些小示例将帮助您发现所涉及的概念。我们要看的第一个代码段是一个可执行程序，它只是在控制台打印“Hello Beginning Haskell!”。

© Alejandro Serrano Mena 2022
A. Serrano Mena, *Practical Haskell*, [`doi.org/10.1007/978-1-4842-8581-7_9`](https://doi.org/10.1007/978-1-4842-8581-7_9)

第 9 章 处理文件：IO 和 Conduit

```
module Main where

main :: IO()
main = putStrLn "Hello Beginning Haskell!"
```

第二个示例稍微复杂一些。在这个示例中，程序询问一个地点，并根据给定的名称决定你应该穿越到哪个时间点。算法相当简单；这段代码的重要部分是如何从用户那里获取信息，并如何将信息贯穿整个程序。

```
main = do putStrLn "Where do you want to travel?"
          place <- getLine
          let year = (length place) * 10
          putStrLn $ "You should travel to year " ++ show year
```

如果你运行这个程序，输出将如下所示。（像往常一样，**粗体**表示需要输入的部分，而程序字体会用于程序的输出。）

```
Where do you want to travel?
India
You should travel to year 50
```

#### 缓冲

在某些系统中，尤其是在 Windows 中，您可能会发现执行程序时根本没有输出。这个问题与*缓冲*有关。为了提高效率，您发送到文件（或控制台）的信息不会直接写入（或显示），而是会被缓冲，直到收集到一定数量的数据。您可以通过 `hSetBuffering` 更改每个句柄使用缓冲的方式。这个函数最常见的用法是让系统在每个换行符后刷新内容，编码如下：

```
import System.IO

main = do hSetBuffering stdout LineBuffering -- 启用行缓冲
          -- 继续执行其余部分
```

`hSetBuffering` 还有另一个可能的值，即 `NoBuffering`，它使系统完全不使用缓冲。但是，您应该谨慎。在 Windows 中将 `NoBuffering` 与控制台函数结合使用可能会导致问题。

第 9 章 处理文件：IO 和 Conduit

查看示例中使用的函数的签名是很有趣的。获取签名的最简单方法是在解释器中使用`:t`命令。

```
*Chapter9.BasicInputOutput> :t putStrLn
putStrLn :: String -> IO ()
*Chapter9.BasicInputOutput> :t getLine
getLine :: IO String
```

我们一直使用的 `do` 表示法以及包装在另一种类型（此处为 `IO`）内部的数据类型应该给您一个提示，即您确实是在一个 monad 内部工作。在前面的章节中，您看到了 `State` 表示携带状态的计算，`Maybe` 表示可能失败的计算，等等。`IO` 为某段代码带来了执行副作用的能力。在前面的示例中，它被用于打印到控制台和从控制台获取信息。

`IO` 与到目前为止考虑的其他 monad 之间有一个重要区别。对于其他 monad，有一些方法可以检查结果值（例如，使用 `Maybe` 进行模式匹配）或运行 monad（使用类似于 `runState` 的函数）。这样，您可以返回到没有相应 monad 的上下文中。

相比之下，`IO` *没有逃生出口*。没有操作可以将 `IO t` 值转换为普通的 `t` 值¹。这就是 Haskell 如何在对涉及副作用的计算（必须在 `IO` monad 内部工作）和其他计算之间施加一道屏障。您希望确保一个在签名中没有 `IO` 的函数是纯净的、无副作用的且引用透明的。此外，在特定应用程序中对 `IO` 的每次调用都必须从最初的 `main` 函数（它具有 `IO ()` 类型）开始。

**注意**：对于 Haskell 编译器，一个纯表达式与一个涉及副作用并存在于 `IO` 中的表达式的处理方式必须不同。然而，从程序员的角度来看，`IO` 与其他任何 monad 没有区别。它只是恰好将副作用引入了计算中。

¹ 这个断言并非完全正确。存在一些可以执行这种转换的方法。



# 第 9 章：处理文件：IO 与管道 (Conduit)

Haskell 的 `Prelude` 模块提供了若干用于与终端交互的函数。

除了前面提到的 `putStrLn`（它会打印一行文本并另起新行）之外，你还可以使用 `putStr`（打印字符串但不附加换行符）和 `putChar`（仅向屏幕打印一个字符）。

在常见情况下，如果待打印的数据还不是字符串，但可以通过 `show` 函数进行转换，那么你可以使用 `print`。下面是一个简单示例，其中要求用户输入名和姓，然后系统显示一个 `Person` 类型的值：

```
main = do putStrLn "First name?"
          fName <- getLine
          putStrLn "Last name?"
          lName <- getLine
          putChar '>' >> putChar ' '
          print $ Person fName lName
```

顺便提一下，`Person` 和 `Client` 数据类型在第 4 章中声明如下：

```
data Person = Person { firstName :: String, lastName :: String }
  deriving (Show, Eq, Ord)

data Client i = GovOrg  { clientId :: i, clientName :: String }
              | Company { clientId :: i, clientName :: String
                        , person :: Person, duty :: String }
              | Individual { clientId :: i, person :: Person }
  deriving (Show, Eq, Ord)
```

所有这些输出函数的返回类型都是 `IO ()`。请记住，`()` 是*单元类型*，该类型只有一个值，令人困惑的是这个值也命名为 `()`。在 Haskell 编程中，它通常用于标识那些没有返回值、但会对你所关心的上下文产生影响的单子计算。

除了 `putStr` 及其相关函数外，其他在其返回类型中使用 `()` 的函数还包括 `tell`（来自 `Writer` 单子）和 `put`（来自 `State` 单子）。

与此对应的另一类函数是接收用户输入的函数。其中最常用的是 `getLine`；它的任务是收集用户按下回车键之前的所有输入。然而，你可能希望逐个字符地获取输入，这可以通过 `getChar` 实现。最后，在某些情况下，你可能希望获取直到文件结束标记为止的所有输入。这在类 Unix shell 中进程间通过管道传输数据时很常见。`getContents` 函数提供了此功能。

### Haskeline

如果你打算创建一个命令行应用程序，`Prelude` 提供的那些简单函数无法为最终用户提供最佳体验。特别是，你可能想提供命令历史记录或自动补全功能。

`haskeline` 库正是为此任务设计的。该库的核心是 `InputT` 单子转换器，它提供了这些特性。前面询问个人信息示例可以重写如下：

```
import System.Console.Haskeline

main = runInputT defaultSettings $ do
  fName <- getInputLine "First name? "
  lName <- getInputLine "Last name? "
  case (fName, lName) of
    (Just f, Just l) -> outputStrLn $ show (Person f l)
    (_ , _ )         -> outputStrLn "I cannot identify you"
```

与标准 `Prelude` 的一个区别是，输入函数将其返回值包装在 `Maybe` 中，以应对输入可能比预期提前结束的情况。

由于 `IO` 是一个单子，你可以使用第 6 章和第 7 章中介绍的大量函数。你可能记得，任何单子都是一个函子，因此你可以直接在 `IO` 上使用 `fmap`。例如，你可以重构下面使用变量 `s` 的代码，因为 `s` 仅用于将信息传递给 `upperS`：

```
import Data.Char

main = do s <- getLine
          let upperS = map toUpper s
          putStrLn upperS >> putStrLn upperS
```

变成更简洁的形式，直接生成 `upperS`：

```
main = do upperS <- fmap (map toUpper) getLine
          putStrLn upperS >> putStrLn upperS
```

另一种可能性是使用 `foldM` 累积一些信息。以下代码遍历整个客户列表，并针对每个客户询问用户是否应将其纳入特殊的 VIP 名单：

```
import Control.Monad (foldM)

createVIPList :: Show a => [Client a] -> IO [Client a]
createVIPList = foldM (\lst c -> do
  putStrLn $ "\nShould " ++ show c
         ++ "be included as VIP? "
  answer <- getLine
  case answer of
    'Y':_ -> return $ c:lst
    _     -> return lst) []
```

接下来考虑一下当 `IO` 值*处于*某个容器内部时会发生什么，这很有趣。例如，你可能想创建一个操作列表，并根据用户的某些输入来执行其中某个操作。这正是下面这段代码所做的：

```
main = do actionName <- getLine
          case lookup actionName listOfActions of
            Just action -> action  -- execute action
            Nothing     -> putStrLn "Unknown action"

listOfActions :: [(String, IO ())]
listOfActions = [
  ("greet", do name <- getLine
               putStrLn $ "Hello " ++ name),
  ("sum" ,  do putStrLn "First number:"
               n1 <- fmap read getLine
               putStrLn "Second number:"
               n2 <- fmap read getLine
               putStrLn $ show n1 ++ "+" ++ show n2
                       ++ "=" ++ show (n1+n2))]
```

花点时间思考这类代码的执行方式与你预期有何不同，这一点很重要。在大多数编程语言中，调用 `lookup` 会触发对 `listOfActions` 的求值。然后，所有对 `getLine` 或 `putStrLn` 的调用都会被执行，因为它们出现在 `listOfActions` 的主体中。然而，在此 Haskell 代码中，副作用只有在将操作解包为某个 `t` 类型的 `IO t` 并请求执行它时才会执行——这发生在标注为 “execute action” 的代码行。一个重要的推论是：与函数一样，`IO` 值是 Haskell 中的*一等公民*，可以像其他任何值一样进行组合、作为参数传递以及作为返回值返回。

### 随机性

让我们从输入输出中稍作休息，考虑一下 Haskell 中的随机性问题。为此，我将演示一个时间机器在旅程中途发生故障的模拟。当故障发生时，时间旅行者会陷入一种令人不安的体验：落在一个随机的时空点，对机器外面的世界一无所知。

以下代码使用了 `random` 包中 `System.Random` 模块的 `randomRIO` 函数，来模拟从某个起点开始的随机行走——也就是故障的时间机器进行的一系列随机时空跳跃。`randomRIO` 函数需要要获取值的上下界，在此例中被设为 0 和 3000。由于行走可能是无限的，代码仅打印最初的十次跳跃。

```
{-# LANGUAGE ScopedTypeVariables #-}

import Control.Monad.Loops
import System.Random

main = do (initial :: Int) <- fmap read getLine
          jumps <- unfoldrM (\_ -> do next <- randomRIO (0, 3000)
                                      if next == initial
                                        then return Nothing
                                        else return $ Just (next, next))
                            initial
          print $ take 10 jumps
```

**注意** 在上述代码中，我使用了展开操作的单子版本，即 `unfoldrM`。但是，你在常见的 `Control.Monad` 模块中是找不到它的。相反，你需要从 `monad-loops` 包中导入 `Control.Monad.Loop`。这是一个有趣的模块，你应该将其加入你的单子编程工具清单。

既然你已经知道如何从控制台读写数据以及如何生成随机值，现在就可以开发小型控制台游戏了。练习 9-1 要求你完成这项任务。

#### 练习 9-1. 赢取一次时间旅行之旅

然而，它被认为极其不安全，因为它可能会破坏 Haskell 代码所依赖的若干不变性。这种不安全转换的主要用途是与那些不区分纯函数和副作用的语言进行互操作。



### 开发一个猜数字游戏

开发一个小游戏，玩家可以在商店中的一台机器上赢得一次时间旅行。游戏应生成一个 3 到 17 之间的随机数。然后，玩家有五次猜测该数字的机会。如果玩家猜对了，程序将显示一条祝贺消息。如果猜错了，程序将显示一条鼓励玩家再试一次的消息。

在开发游戏时，尝试思考如何模块化和抽象代码；数字的范围或猜测次数可以转化为参数。

之前的代码在`main`函数中完成了工作，其类型为`IO ()`。对`randomRIO`的调用不是在`let`块中进行的，这表明该函数也可以在`IO`上下文中工作。你可以通过询问解释器其类型来验证这一点。

```
*Chapter9.Randomness> import System.Random
*Chapter9.Randomness System.Random> :t randomRIO
randomRIO :: Random a => (a, a) -> IO a
```

### 随机性与 IO 上下文

让我们思考一下为什么随机性需要`IO`上下文才能工作。主要原因在于`randomRIO`破坏了纯 Haskell 代码中的引用透明性；并非每次调用`randomRIO`都会返回相同的结果。这一事实意味着编译器可能无法执行某些优化。例如，在纯代码中，如果你有一段代码`g (f x) (f x)`，它可以被重写为`let h = f x in g h h`，这少调用了一次`f`，从而减少了工作量。但如果你这样写：

```
do x <- randomRIO (0, 10)
   y <- randomRIO (0, 10)
   return g x y
```

这不能被重写为以下代码：

```
do z <- randomRIO (0, 10)
   return g z z
```

代码不能被重写，因为对`randomRIO`的两次调用可能返回不同的随机值。在存在副作用的情况下，Haskell 代码的许多其他优良性质也会被破坏，因此你无法使用等式推理等工具。除了可维护性之外，这也是将纯代码和`IO`代码分开的另一个原因。

此外，对该函数的任何调用都必须更新全局随机生成器，该生成器由系统保存在内存中。这是一个重要的副作用。如果你不想使用这个全局变量且被迫使用`IO`，你可以创建涉及随机值的纯函数，前提是你提供了初始随机生成器，即类型为`StdGen`的值。相应的纯函数会同时返回一个随机值和用于生成下一个值的生成器。例如，之前的代码可以“纯化”为在`StdGen`值上工作，如下所示：

```
import Data.List

getJumps :: StdGen -> Int -> [Int]
getJumps gen initial = unfoldr (\g -> let (next, nextG) = randomR (0, 3000) g
                                      in if next == initial
                                         then Nothing
                                         else Just (next, nextG))
                                gen
```

你可以通过`mkStdGen`使用固定种子创建`StdGen`值，或者通过`getStdGen`获取全局种子。因此，初始的随机代码（也会输出结果）可以这样写：

```
main = do (initial :: Int) <- fmap read getLine
          gen <- getStdGen
          print $ take 10 $ getJumps gen initial
```

### 有价值的经验

这个例子提供了一个宝贵的教训：在许多情况下，你可以将带有副作用的函数拆分为多个纯函数。还有一个驱动函数在`IO`中运行，负责在线程之间传递信息。通过这种方式，你的代码将更易于维护。

### 文件操作

在了解了如何处理副作用以及如何与控制台通信之后，下一步是在持久化位置上进行读写操作。换句话说，你将学习如何读写系统上的文件。在某些情况下，文件会变成可以执行某些操作的对象，例如将文件从一个位置移动到另一个位置，或从磁盘中删除一个文件。本节将深入探讨在 Haskell 平台中提供此功能的函数。

#### 读写操作

`Prelude`提供了对文件进行批量操作的函数，可以将整个字符串写入文件或从文件中读取。涉及的函数包括用于输出的`writeFile`或`appendFile`，以及用于输入的`readFile`。一种可能性是读取客户列表，并为每个客户决定他们是否赢得了前往某个时间点的时间旅行（对于第二部分，代码使用`randomRIO`）。主要假设是文件的每一行包含一个客户，因此你可以使用`Data.String`中的`lines`函数，该函数在换行符边界处分割字符串。

```
{-# LANGUAGE ScopedTypeVariables #-}
import Data.String
import System.Random

main = do clients <- fmap lines $ readFile "clients.db"
          clientsAndWinners
            <- mapM (\c -> do (winner :: Bool) <- randomIO
                              (year :: Int ) <- randomRIO (0, 3000)
                              return (c, winner, year))
                    clients
          writeFile "clientsWinners.db" $ concatMap show clientsAndWinners
```

然而，仅使用这些操作会对性能产生严重影响：从文件读取的信息完全保存在内存中，而要写入文件的数据必须在写入之前组装成一个字符串。在许多情况下，你会希望获得进一步的控制。例如，你可能只想读取文件的一行，或者在处理过程中逐步写入磁盘信息，而不是等待整个进程完成。你应该查看的模块是`System.IO`。

#### 文件句柄操作

与大多数编程语言一样，使用文件的流程包括：首先打开一个文件句柄，然后对文件执行任何需要的操作，最后关闭对文件的访问。句柄跟踪系统处理文件所需的所有内部信息。

第一步由`openFile`操作处理。该函数的参数是文件路径（文档显示此参数的类型是`FilePath`，但它只是`String`的同义词）和打开模式，打开模式可以是读取、写入（或两者兼有）或追加。结果将是一个文件句柄。除了打开你自己的文件外，你还可以使用任何预定义的句柄，如`stdin`、`stdout`或`stderr`，它们分别映射到标准输入、输出和错误（通常来自控制台）。

逆操作——关闭文件——通过`hClose`函数完成。与任何其他编程语言一样，在完成文件操作后关闭文件非常重要，因为打开的句柄会消耗机器资源。

要读写文件，你可以使用之前控制台函数的泛化版本，它们可以在任何文件句柄上工作。这些函数都以`h`为前缀，因此你有`hGetChar`、`hGetLine`、`hGetContents`、`hPutChar`、`hPutStr`和`hPutStrLn`。此外，你可以使用`hIsEOF`查询系统是否已完成文件读取。有了这些工具，你可以编写一个更高效的版本，一次从文件中读取一行。

```
import System.Environment
import System.IO

main = do (inFile:outFile:_) <- getArgs
          inHandle <- openFile inFile ReadMode
          outHandle <- openFile outFile WriteMode
          loop inHandle outHandle
          hClose inHandle
          hClose outHandle
  where loop inHandle outHandle = do
          isEof <- hIsEOF inHandle
          if not isEof
            then do client <- hGetLine inHandle
                    (winner :: Bool) <- randomIO
                    (year :: Int ) <- randomRIO (0, 3000)
                    hPutStrLn outHandle $ show (client, winner, year)
                    loop inHandle outHandle
            else return ()
```

你可能已经注意到，代码没有硬编码输入和输出文件名，而是通过`getArgs`函数获取它们。这个函数位于`System.Environment`中，返回传递给可执行命令的所有命令行参数的列表。



# 文件处理：IO 与 Conduit

由于打开文件、操作文件以及随后关闭句柄是常见任务，Haskell 平台包含一个特殊的`withFile`函数，它负责处理文件，只期望你提供要执行的操作。例如，前面的代码可以写成如下形式：

```
main = do (inFile:outFile:_) <- getArgs
          withFile inFile ReadMode $ \inHandle ->
            withFile outFile WriteMode $ \outHandle ->
              loop inHandle outHandle
```

其中`loop inHandle outHandle = do ...`

此外，`withFile`会防范处理文件时可能发生的错误，确保文件句柄始终被关闭。在下一节中，你将学习如何处理处理文件时可能出现的错误（例如，数据损坏、不符合特定模式的文件等）。

了解如何读写文件信息，再加上使用`show`和`read`进行字符串的编组，提供了一种将客户和产品信息保存到磁盘的方法。在练习 9-2 中，你将被要求根据客户的类别将客户分类到多个文件中。

## 第 9 章 文件处理：IO 与 Conduit

### 练习 9-2：客户分类

请记住，时光机商店的客户可以是个人、公司或政府组织。目前，商店将所有客户的记录保存在一个文件中。每一行包含一个客户，并且通过对其使用`show`函数进行编码。

在本练习中，编写一个小型可执行程序，读取这些客户的信息并生成另外三个文件。每个文件应包含三个可能类别之一的所有客户。

到目前为止，代码只是将每个文件中的数据作为字符串读取。但现实中，可能发生两种不同的情况。第一种是文件包含文本；另一种是文件中的信息是原始二进制数据。此外，在第一种情况下，可能使用了不同的编码将文本数据转换为字节序列。`hSetEncoding`函数用于更改句柄的当前编码。`System.IO`模块包含许多编码器，包括`latin1`、`utf8`、`utf16`和`utf32`，以及它们的大端和小端版本。如果你想确保优胜者的输出文件内容以 UTF-8 写入，你应在进入循环之前修改代码。

```
withFile outFile WriteMode $ \outHandle -> do
  hSetEncoding outHandle utf8
  loop inHandle outHandle
```

无论如何，在下一章中你会看到，在处理文件时使用`String`很少是最佳选择。相反，你应该使用`ByteString`和`Text`值。在这种情况下，编码问题首先出现，你总是需要指定如何将字节序列转换为文本值。

## 文件处理

现在让我们转向另一系列可以对文件执行的操作。移动、复制和删除不涉及文件中存储的数据，而是涉及文件本身。对于这些操作，Haskell 平台包含了`directory`包，它的使用非常直接。

函数`renameFile`、`copyFile`和`removeFile`来自`System.Directory`模块，分别负责移动、复制和删除系统中的文件。这里需要重点注意的是，这些操作都不支持对目录进行操作，仅支持文件。

由于前述函数无法处理文件夹，`directory`为它们提供了一组不同的函数。以下列表列举了最重要的几个：

- `getDirectoryContents` 返回文件夹内所有元素的列表。
- `createDirectory` 在系统中创建一个新文件夹。但是，如果目录已存在或某些父目录不存在，它可能会失败。`createDirectoryIfMissing`则处理了这两种情况。
- `renameDirectory` 允许你在系统中移动文件夹。请注意，如果目标路径已存在，可能会发生错误。
- `removeDirectory` 从系统中删除一个文件夹。通常，如果目录不为空，则无法删除。另一方面，`removeDirectoryRecursive`会删除文件夹内的每个元素，然后删除文件夹本身。

除了编码问题，处理文件时的另一个大问题是文件路径的格式，它根据底层操作系统的不同而变化。例如，Windows 使用驱动器字母作为路径前缀，并允许使用`\`和`/`来分隔部分，而 Unix 和 Mac OS X 系统仅允许使用`/`作为分隔符。由于 Haskell 社区认为系统间的互操作性是一个重要问题，Haskell 平台中包含了一个抽象了这些问题的库；它的名字是`filepath`。

这个库中最重要的函数是`</>`，它将两个路径段组合成一个更大的路径。例如，如果你想读取`config`文件夹中的`database.settings`文件中的某些数据库配置，最正确的方式如下：

```
withFile ("config" </> "database.settings") ReadMode $ \handle -> ...
```

相反，你可能希望将某个文件路径分割成文件所在的目录和文件名。你可以使用`splitFileName`来实现。例如，以下是一些代码，它从命令行参数获取输入文件名，并在同一文件夹内写入一个名为`example`的文件：

```
import System.FilePath

main = do (file:_) <- getArgs
          let (folder, _) = splitFileName file
          withFile (folder </> "example") WriteMode $ \handle -> ...
```

在某些情况下，不仅限于分割文件夹和文件名，而是获取所有路径段的列表可能更有用。在这种情况下，你可以改用`splitDirectories`。

最后，`filepath`包含用于处理扩展名的函数。你可以使用`<.>`为现有文件路径添加扩展名。反过来，你可以使用`splitExtensions`生成文件名及其所有扩展名的元组。该包包含许多其他实用工具，例如替换扩展名、仅删除最后一个扩展名等。当你在应用程序中需要处理文件路径时，查阅`filepath`文档会很有帮助。

**注意**：再次强调，永远不要自己编写组合扩展名、添加扩展名或执行任何其他涉及文件路径的任务的方法。相反，请使用`filepath`包，以确保你的代码正确且可互操作。

#### 错误处理

在处理输入输出或许多其他类型的副作用（如打印或通过网络通信）时，可能会发生多种错误。在之前的所有示例中，当尝试打开系统中不存在的文件时，程序只会崩溃。了解如何检测并从这些错误条件中恢复非常重要。

但在继续讨论 IO 上下文中的错误处理之前，我将先讨论纯代码中如何处理错误，这是你在本书前面已经了解过的主题。这样，你会注意到纯错误与异常之间的区别。后者是 IO 中用于发出异常情况信号的机制。

#### 纯错误

到目前为止，当一个操作无法执行时，最常见的处理方式是返回一个`Maybe`值。例如，当一个函数不适用于某个值的某些构造器时，例如对空列表`[]`应用`head`，或获取个人客户的公司名称时，就会发生这种情况。这样，如果发生任何问题，调用函数将得到`Nothing`作为结果。


```markdown
##### Haskell 中的错误处理：`Maybe` 与 `Either`

不幸的是，`Maybe` 并不是一种精确指定发生了什么错误的方式。你可以声明操作未成功，但无法说明原因。在许多情况下，这些信息是相关的：由于连接不可用而导致的数据库事务失败，与由于某些约束被违反而导致的失败是不同的。对于这些场景，一个有用的类型是 `Either`，它的声明非常简单，如下所示：

```
data Either a b = Left a | Right b
```

例如，如果 `x :: Either Int String`，那么 `x` 可以包含一个整数值（此时会使用 `Left` 构造子），也可以包含一个字符串值（此时会被包装在 `Right` 构造子中）。

按照惯例，使用 `Either` 进行错误处理时，当计算成功时使用 `Right`，而在失败场景中使用 `Left`。因此，如果 `r` 是正确的结果类型，而 `e` 是你用来指定可能错误的类型，那么 `Either e r` 是在函数中惯用的类型。举例来说，让我们定义一个 `companyName` 的版本，它能告诉你为什么无法获取公司客户的名称。

```
data CompanyNameError = GovOrgArgument | IndividualArgument

companyName :: Client i -> Either CompanyNameError String
companyName Company { clientName = n } = Right n
companyName GovOrg { } = Left GovOrgArgument
companyName Individual { } = Left IndividualArgument
```

这个函数的用户现在可以对结果进行模式匹配，并在需要时找出错误的类型。

```
printCompanyName :: Client i -> IO ()
printCompanyName c = case companyName c of
    Right n -> putStrLn n
    Left GovOrgArgument -> putStrLn "传入了一个政府组织"
    Left IndividualArgument -> putStrLn "传入了一个个人"
```

使用 `Maybe` 还是 `Either` 来指定操作是否成功，这种二分法通常是头痛的根源。当你使用的库采用了与你应用程序中决定使用的不同错误规范风格时，这会变得尤其痛苦。幸运的是，`errors` 包中的 `Control.Error.Util` 模块包含了一些有用的函数，用于在不同风格之间进行转换。涉及这些转换的函数的签名如下：

```
hush :: Either a b -> Maybe b
note :: a -> Maybe b -> Either a b
```

本质上，你使用 `hush` 来忘记 `Either` 值中的任何具体错误，如果计算失败，则只返回 `Nothing`。在另一个方向上，你需要指定在 `Maybe` 值为 `Nothing` 的情况下返回哪个错误值。该函数的名称是对其用法的提示；你需要为可能的错误值“添加一条注释”。

决定使用 `Maybe` 还是 `Either` 虽然困难，但也可能对整个应用程序产生影响，因此你可能会考虑抽象处理错误的方式。Haskell 的类型类正是你需要的工具。

在第[7 章](https://doi.org/10.1007/978-1-4842-8581-7_7)中，你学习了如何使用 `MonadPlus` 来返回声明了错误条件的值，并使用其 `mplus` 运算组合多个这样的值，并返回那些没有错误的值。如果你使用 `MonadPlus`，你可以使用 `Maybe` 或列表，分别用 `Nothing` 和空列表来表示错误。不幸的是，`Either` 不能成为 `MonadPlus` 的实例。问题在于该类型类中的 `mempty` 运算不能有任何参数。因此，如果需要返回错误，你无法指定要包装在 `Left` 构造子中的值。

`mtl` 包包含了一个 `MonadPlus` 的推广，`Maybe` 和 `Either` 都可以为其提供实例；它的名字是 `MonadError`。任何支持这个类型类的类型都必须提供两个不同的操作，如其声明所需。

```
class Monad m => MonadError e m | m -> e where
    throwError :: e -> m a
    catchError :: m a -> (e -> m a) -> m a
```
```


# 第九章 处理文件：IO 与 Conduit

第一个操作负责发出失败信号。如你所见，它满足了 `mempty` 未能满足的要求；它额外接受一个参数，即要返回的错误值。例如，`companyName` 函数可以通用化，使其既适用于 `Maybe` 也适用于 `Either`，如下所示：

```haskell
{-# LANGUAGE FlexibleContexts #-}

import Control.Monad.Except

companyName :: MonadError CompanyNameError m => Client i -> m String
companyName Company { clientName = n } = return n
companyName GovOrg { } = throwError GovOrgArgument
companyName Individual { } = throwError IndividualArgument
```

对于 `MonadPlus` 而言，`mplus` 函数很适合用来从错误中恢复。

本质上，`x \`mplus\` y` 在此上下文中被描述为：如果 `x` 代表成功则返回其值，否则如果 `x` 代表失败则返回 `y`。这个操作也已被泛化：`catchError` 具有相同的任务，但在操作失败时能够访问对应 `throwError` 的错误值。例如，我们创建一个函数，它调用 `companyName`，并在失败时使用 `MonadError` 返回一个预定义的空白值。

```haskell
companyNameDef :: MonadError CompanyNameError m => Client i -> m String
companyNameDef c = companyName c `catchError` (\_ -> return "")
```

除了 `MonadError` 类型类之外，`mtl` 和 `transformers` 还包含一个 `ExceptT` 单子转换器，你可以将其添加到你的栈中。理解其任务的最佳方式是通过思考 `MaybeT` 转换器，换句话说，就是思考那些可能失败的计算，并额外增加一个标签来在适当情况下指明错误。`errors` 包也提倡使用 `ExceptT`，并提供了在 `MaybeT` 和 `ExceptT` 栈之间进行转换的函数。

```haskell
hushT :: Monad m => ExceptT a m b -> MaybeT m b
noteT :: Monad m => a -> MaybeT m b -> ExceptT a m b
```

> **注意：** 这种类比在列表的情况下不太适用，因为 `mplus` 是两个列表的连接，因此会返回两个分支中的所有成功值。

> **注意：** `Either`、`MonadError` 和 `ExceptT` 在命名约定上的不一致有其历史原因。旧版本的 `transformers` 包含一个 `ErrorT` 单子转换器，以及 `MonadError` 类。该类型已被弃用，因为它对错误类型施加了不必要的约束，并已被 `ExceptT` 取代。

### 安全函数

由于 Haskell 库的历史发展，`Prelude` 模块中的一些函数没有一种纯函数式的方法来处理错误。一个典型的例子是 `head`。当应用于 `[]` 时，该函数会抛出一个异常（只能在 `IO` 单子内捕获，你将在下一节看到）而不是返回某种错误表示。

为了解决这个问题，`safe` 包提供了许多常见函数的版本，这些版本以更友好的方式失败。例如，`head` 有一个名为 `headMay` 的版本，它返回包装在 `Maybe` 中的值，从而允许你在空列表时返回 `Nothing`；以及 `headDef`，它接受一个额外的参数作为默认值，在空列表的情况下返回。

### 捕获异常

我已经讨论过，与外部世界打交道会引入一整类新的错误，例如文件不存在或连接丢失。对于这类事件，Haskell 提供了一种*异常机制*。异常与之前讨论的纯错误有两个主要区别：

- 纯错误可以在任何地方抛出和捕获，通常只需对计算的最终值进行模式匹配即可。相比之下，异常只能在 `IO` 上下文中处理（但仍可以从任何地方抛出）。
- 使用 `Either` 时，你需要预先指定执行某些代码时可能发生的每一个可能的错误。



#### Haskell 异常机制入门

Haskell 的异常机制是可扩展的。这一决定允许新的副作用以新的方式失败，但同时也损害了代码的可分析性，因为你无法事先预知可能抛出哪种异常。

与异常相关的所有工作的入口点是 `Control.Exception` 模块。本节其余部分的代码示例将假定此模块已包含在导入列表中。在许多情况下，你需要在函数体和 `let` 声明中指定异常类型；在所有示例中，我们将假定已启用 `ScopedTypeVariables` GHC 扩展。

让我们从一个示例开始，该示例为最初通过使用 `readFile` 和 `writeFile` 从客户数据库写入获胜者列表的函数添加了异常处理。

```haskell
import Control.Exception
import System.IO.Error
import System.Random

main = do clients <- fmap lines $ readFile "clients.db"
          clientsAndWinners
            <- mapM (\c -> do (winner :: Bool) <- randomIO
                              (year :: Int ) <- randomRIO (0, 3000)
                              return (c, winner, year))
                     clients
          writeFile "clientsWinners.db" $ concatMap show clientsAndWinners
            `catch` (\(e :: IOException) -> if isDoesNotExistError e
                                            then putStrLn "文件不存在"
                                            else putStrLn $ "其他错误：" ++ show e)
```

首先要注意的是 `catch` 函数的使用。思路很简单：你声明要运行的主代码，然后为特定类别的异常声明一个处理程序。第二件需要注意的事情是，代码明确提到了要使用该代码处理的*异常类型*。

在这个特定例子中，你感兴趣的类型是 `IOException`，它描述了那些与输入输出有关的异常。一个 `IOException` 类型的值编码了关于所发生问题类型的额外信息。你可以通过 `System.IO.Error` 模块中的一组函数来查询它。在示例中，我们关注的是不存在的文件，并通过 `isDoesNotExistError` 函数进行检查。

Haskell 异常机制是动态且可扩展的这一事实，使得类型规范成为处理错误场景的重要部分。Haskell 平台中函数引发的预定义异常集也包含在 `Control.Exception` 模块中。此集合包括（但不限于）`ArithException`（表示发生了诸如下溢或除零之类的数值错误）、`ErrorCall`（允许处理对 `error` 的调用）以及 `PatternMatchFail`（当没有模式匹配特定值时抛出）。

以下代码要求用户输入两个整数，并显示它们的商。可能引发两种异常。首先，用户可能输入非数字内容，这将导致 `read` 内部调用 `error`。其次，另一个可能的问题是除零。如你所见，每种异常都有自己的处理程序。

```haskell
main = do (n1 :: Int) <- fmap read getLine
          (n2 :: Int) <- fmap read getLine
          putStrLn $ show n1 ++ " / " ++ show n2
                     ++ " = " ++ show (n1 `div` n2)
            `catch` (\(_ :: ErrorCall) -> putStrLn "读取数字时出错")
            `catch` (\(e :: ArithException) -> case e of
                                                DivideByZero -> putStrLn "除零错误"
                                                _            -> putStrLn $ "其他异常: " ++ show e)
```

这些异常类型在某种意义上与 `IOException` 不同。`IOException` 值需要通过专用函数来查询所发生问题的种类，而这些类型被定义为简单的 ADT（代数数据类型），因此你可以使用模式匹配来发现问题的根源。

`Control.Exception` 模块包含许多用于处理异常的其他 `catch` 变体。其中之一是 `catches`，它接收一个针对不同异常的处理程序列表。例如，之前的代码也可以使用该函数编写，而无需多次调用 `catch`。

```haskell
main = do ...
          `catches`
            [ Handler (\(_ :: ErrorCall) -> putStrLn "读取数字时出错")
            , Handler (\(e :: ArithException) -> case e of ...)]
```



#### 另一种可能性：使用 `handle`

另一种方式是使用 `handle`，它本质上是参数顺序反转的 `catch`。当待执行代码较长而错误处理代码较短时，通常会使用 `handle`，因为它能在一开始就凸显异常处理逻辑。以下是实现相同除法运算代码的第三种写法：

```haskell
main = handle (\(_ :: ErrorCall) -> ...) $
       handle (\(e :: ArithException) -> ...) $
       do (n1 :: Int) <- fmap read getLine
          ...
```

#### 桥接异常与纯计算

在某些情况下，你希望将异常视为纯计算中的错误来处理。如果其他错误来源本身就是纯计算，这种做法能让代码更易读。设想一个从数据库验证某些值的场景：此时数据库连接代码可能抛出异常，而验证逻辑则会使用 `Maybe` 或 `Either`。桥接这两个世界的方法是通过 `try` 函数，它返回一个 `Either` 值，其 `Right` 可包含正常结果，`Left` 则存放抛出的异常。

#### 异常过滤器：`catchJust`、`handleJust` 和 `tryJust`

每个异常处理函数都有一个对应的以 `Just` 结尾的版本：`catchJust`、`handleJust` 和 `tryJust`。这些函数额外接受一个*异常过滤器*作为参数，该过滤器决定特定异常应由当前处理器捕获还是重新抛出。这些过滤器以异常值作为参数，并必须返回一个 `Maybe` 值：若返回 `Nothing`，则异常应被重新抛出；若返回 `Just e`，则异常由对应的 `catch` 代码处理。你已经遇到了一个适用此场景的情形：在所有可能的 `ArithException` 值中，我们真正关心的只有 `DivisionByZero`。因此，你可以使用 `catchJust` 来确保其他异常都能被正确重新抛出。

```haskell
main = catchJust (\e -> if e == DivideByZero then Just e else Nothing)
                 (do (n1 :: Int) <- fmap read getLine
                     (n2 :: Int) <- fmap read getLine
                     putStrLn $ show n1 ++ " / " ++ show n2
                             ++ " = " ++ show (n1 `div` n2)
                         `catch` (\(_ :: ErrorCall) -> putStrLn "Error reading number"))
                 (\_ -> putStrLn "Division by zero")
```

# 第 9 章：处理文件——IO 与 Conduit

**注意：** 正如你所见，Haskell 的异常机制远比其他语言强大。除了按类型定义处理器外，`catchJust` 等函数还允许你对是否捕获特定异常进行动态检查。使用 `catchJust` 及类似函数，能确保你只处理已知如何应对的异常，而其余异常则被正确重新抛出给后续处理器。

#### 特定捕获 vs. 全部捕获

`catchJust` 等组合子让你能明确指定每个处理器应捕获哪些异常。但在某些情况下，处理器的意图恰恰相反：捕获代码中可能抛出的所有异常。解决方案在于仔细审视不同类型异常之间的关联。

具体来说，Haskell 异常形成一种*层次结构*。每个异常类型 `E` 都有一个父异常类型 `P`，这表示 `E` 异常是 `P` 异常的子集。该层次结构的根节点是 `SomeException` 类型。总之，若想添加一个能捕获应用中所有可能异常的处理器，你的代码应类似这样：

```haskell
main = do ...
          `catch` (\(e :: SomeException) -> ...) -- 未捕获的异常
```

#### 使用 `finally` 确保清理工作

大多数将异常作为错误机制的编程语言，除了提供抛出和捕获异常的方法外，还会提供一种方式来确保某段代码即使在异常发生时也能执行。这通常用于包含清理代码或释放资源。例如，当你打开一个文件句柄时，需要确保即使处理过程中发生异常，该句柄也能被关闭。在 Haskell 中，这一功能通过 `finally` 函数实现。它可以用于创建更健壮的代码版本，例如将获胜客户名单写入文件。

```haskell
main = do (inFile:outFile:_) <- getArgs
          inHandle <- openFile inFile ReadMode
          outHandle <- openFile outFile WriteMode
          ( loop inHandle outHandle
```


# 第 9 章：文件处理：IO 与 Conduit

`finally` (`do hClose inHandle` `hClose outHandle`) 其中 `loop inHandle outHandle = ...`

然而，这段代码并不完全正确。具体来说，有可能在*打开*任意一个文件时抛出异常。在这种情况下，你不能使用 `finally`，因为未打开句柄就调用 `hClose` 是不正确的。处理资源时通常采用三阶段流程：获取资源，执行操作，释放资源。即使在处理过程中出现异常，你也希望释放资源，但如果获取失败，你则不希望执行那段代码。

在 Haskell 中，这种模式通过 `bracket` 函数得以明确体现。编写前述代码最正确的方式如下：

```
main = do (inFile:outFile:_) <- getArgs
          bracket (openFile inFile ReadMode)   -- 获取 inHandle
                  hClose                        -- 释放 inHandle
                  (\inHandle -> bracket (openFile outFile WriteMode)
                                        hClose
                                        (\outHandle -> loop inHandle outHandle))
          where loop inHandle outHandle = ...
```

在练习 9-3 中，你可以通过改进练习 9-2 来应用你关于异常的新知识。

**练习 9-3. 更好的客户端分类**

为你为练习 9-2 编写的代码添加异常处理。

### 抛出异常

既然你已经了解了如何捕获异常，现在是时候学习如何*抛出*异常了。如果你希望重用 `Control.Exception` 中任何预定义的异常类型，只需在 `IO` monad 内调用 `throwIO`，或者如果你希望从纯代码中抛出异常，可以调用 `throw`（但请记住，处理程序仍然需要在 `IO` monad 内部）。以下简单示例通过重用 `NoMethodError` 异常类型来实现这一点。

```
main = do throw $ NoMethodError "我不知道该做什么"
          `catch` (\(e :: SomeException) ->
                     do putStr "抛出了一个异常: "
                        putStrLn $ show e)
```

通常，你会希望抛出一个新的自定义类型异常，该类型描述了代码中可能发生的那些异常。要将某个类型用作异常，你需要为其创建 `Show`、`Typeable` 和 `Exception` 类型类的实例。谢天谢地，Haskell 的派生机制让你免于编写所有样板代码。下面的代码声明了认证系统中的异常类型：

```
{-# LANGUAGE ScopedTypeVariables, DeriveDataTypeable #-}
import Data.Typeable

data AuthenticationException = UnknownUserName String
                             | PasswordMismatch String
                             | NotEnoughRights String
                             deriving (Show, Typeable)

instance Exception AuthenticationException
```

现在你可以像使用任何内置异常类型一样使用你的新异常类型了。

```
main = do throw $ UnknownUserName "Alejandro"
          `catch` (\(e :: AuthenticationException) -> ...)
```

#### `Typeable` 类型类

Haskell 的异常机制大量使用了 `Typeable` 类型类。此类允许你在运行时获取值的类型信息（因为 Haskell 通常会在编译后擦除所有类型信息以提高性能）。`Typeable` 也可以用在 `Data.Dynamic` 模块中，为动态值创建接口，你可以在运行时将这些值转换为其他类型。

与其他情况一样，将异常功能封装在类型类中，可以让编写代码更容易，使其可在多个 monad 栈和你的库用户间重用。在大多数情况下，之前介绍的 `MonadError` 类型类应该足以覆盖带有异常的栈。如果你想要真正泛化 `Control.Exception` 的函数和接口，我推荐使用 `exceptions` 包中的 `MonadCatch` 类型类。

**注意** 强烈不建议在纯代码中抛出异常。相反，你应该努力使用其他类型的错误传播机制，例如 `Maybe` 或 `Either`。在 `IO` 代码中，异常可能使代码更简洁清晰（例如，使用一个记录所有关键错误的最后机会异常处理程序），但仍不应过度使用。

### 使用 Conduit 进行流式数据处理

前面章节中介绍的输入/输出框架通常被称为*经典 I/O* 或*惰性 I/O*。它从 Haskell 最初版本开始就一直被包含在内。然而，其工作方式与 Haskell 语言固有的惰性交互不佳，从而引发了所谓的*流式数据处理问题*。因此，人们开发了几种*流库*，以优雅高效的方式解决与此交互相关的问题。

#### 惰性输入/输出的问题

让我们考虑以下简单的代码片段。你打开一个文件，获取其内容，关闭文件，然后处理刚刚获取的信息。初看起来这应该没问题：`hGetContents` 读取所有信息，然后你通过 `hClose` 确保句柄被关闭。

```
main = do h <- openFile "/some/text/file" ReadMode
          s <- hGetContents h
          hClose h
          print s
```

然而，如果你运行这段代码，屏幕上要么得到一个空字符串，要么是一个错误信息。

```
$ cabal run chapter9-stream
file: hGetContents: 非法操作 (对已关闭句柄的延迟读取)
```

但是，如果你交换打印和关闭操作的顺序，一切就能正常工作。仅仅改变顺序就产生差异，这揭示了输入/输出操作与程序中每个元素被求值的时间点之间的交互问题。由于 Haskell 的惰性特性，`s` 的值直到需要时才会被求值，而这发生在调用 `print` 时。但在那个时刻，句柄已经被关闭了，因此 `hGetContents` 无法从文件中获取任何信息。在这种情况下，程序的行为不符合你的预期。

一种可能的解决方案是使用 `seq` 或 `deepseq` 强制求值 `s`。虽然这是一个可行的解决方案，但它有两个问题。第一个是效率问题：强制整个字符串会将其全部读入内存，消耗稀缺的系统资源。如果你想要更聪明，只强制求值你需要的字符串，你会遇到维护和组合性的问题。例如，哪个函数应该负责将某个确定的值读入内存？你如何预先知道整个应用程序中哪些值是需要的？

更糟糕的解决方案是在应用程序的整个生命周期中保持文件句柄打开。但这显然会带来获取资源而不释放的问题。文件可能算是便宜的资源，但当谈到网络或数据库连接时，这就变得不可行了。

惰性和 IO 可能带来更多意外。假设在前面的代码中执行 `hGetContents` 期间抛出了一个异常。这个异常不会被生成字符串的代码块看到，而是会在该值被使用的地方看到。这意味着在使用 `s` 的纯计算的中间，可能会冒出一个异常，并且如果不借助 `IO`，就无法处理它。此外，你的代码会失去可预测性，因为你无法总是确定使用某个值是否会导致执行某些 IO 计算。

正如你所见，使用 `System.IO` 暴露的简单句柄模型，给资源何时释放以及异常何时可能被抛出带来了不可预测性。强制求值或保持句柄打开等可能的解决方案无疑效率低下。这就是所谓的*流式数据处理问题*。

Haskell 社区针对此问题提出了一些解决方案，



流式库的形式。这些库通常提供一个抽象，数据以*流*的形式来自某个资源。此外，生成数据的资源的获取和释放方式变得更加可预测。在许多情况下，流式库还能提升性能，因为它们可以确保只有执行操作所需的数据被加载到内存中。

Hackage 上的几个库都是围绕这个思想构建的。最初的方法由 Oleg Kiselyov 开发，体现在`iteratee`和`enumerator`包中。

## 第 9 章 处理文件：IO 与 Conduit

之后，其他库提供了更便捷易用的接口，包括`pipes`、`io-streams`和`conduit`。这三个库都在实际项目中被使用。

我现在将重点介绍`conduit`库，因为它已被用于后续介绍的其他库中，例如用于数据库连接的`Persistent`。除了核心库之外，还有许多其他库将`conduit`连接到不同的数据源。无论如何，`conduit`库中的概念与其他任何库中的概念是相似的。

#### 介绍 Conduits

`conduit`基于由不同角色生产、修改和消费的数据流。例如，如果“获胜客户”示例使用`conduit`建模，则会有一个角色从文件提供字符串流，另一个角色修改该流以添加每个客户是否获胜的信息，最后还有一个角色将该流转换为系统中的一个新文件。

参与数据处理共有三种角色。`Source`提供待消费的值流。`Source`的例子包括从磁盘文件获取文本数据、从网络连接读取数据以及获取列表中的每个元素。相反的行为，即消费值流而不产生任何进一步流（但可能产生某个最终值），由`Sink`建模，例如将数据写入磁盘或通过网络连接发送。对列表求和也可以看作是一种`Sink`，因为它将一组值转化为单个值。最后，我们有流转换器（最初称为`conduits`），它们消费输入流并产生输出流。

一个重要特性是，每个角色都能以安全且可预测的方式负责获取和释放其资源。例如，一个“写入文件”的`Sink`可以在数据流开始时打开一个句柄，并在输入流结束时安全地关闭该句柄。此外，仅在需要流的下一个部分时才请求数据，这有助于实现更好的性能。

`Source`、`Sink`和`Conduit`之间的分离曾经是`conduit`包公共接口的一部分，但现在已经不是了。在当前的版本中，该库使用单一类型`ConduitT i o m r`。第一个参数`i`表示输入流中值的类型；第二个参数`o`表示输出流的值的类型。

第三个参数`m`应是一个单子（Monad），它定义了在处理流时可能发生的副作用（实际上，`ConduitT`是一个单子变换器）。例如，一个从文件读取数据的`Source`会将其`m`参数设置为`IO`。最后，参数`r`定义了最终结果的类型。只需一个类型的技巧在于，当不产生输出时将参数设为`Void`，如果不需要输入或不产生有意义的结果时则设为`()`。

完整的数据流通过（`.|`）*连接*或*融合运算符*建立。当然，只有当上一个`ConduitT`的输出类型与下一个的输入类型匹配时，才能将它们组合起来。最后，要运行流中的操作，你需要调用`runConduit`，如果未涉及副作用，则调用`runConduitPure`。



让我们看几个涉及最基本流——列表的例子。所有以这种方式使用列表的相关函数都位于 `Data.Conduit.List` 模块中。

`sourceList` 函数按顺序生成一个包含列表中每个元素的流。`fold` 函数消费该流，并对所有元素折叠一个特定函数，最终产生结果。让我们在解释器中看一个例子。

```
*Chapter9.Stream> import Data.Conduit
*Chapter9.Stream Data.Conduit> import qualified Data.Conduit.List as L
*Chapter9.Stream Data.Conduit L> let c = L.sourceList [1 .. 5] .|
                                                L.fold (+) 0
*Chapter9.Stream Data.Conduit L> runConduitPure c
```

`Data.Conduit.List` 包含许多其他作用于流的操作，它们与列表函数具有相似的接口。其中一个有用的函数是 `map`，它将一个函数应用于流中的每个元素，并生成一个包含每个应用结果的新流。你也可以在流上使用 `filter` 来剔除那些不感兴趣的值。作为一个例子，让我们计算 1 到 20 中所有奇数的平方和。

```
> :{
| runConduitPure $ L.sourceList [1 .. 20] .| L.filter odd
|                .| L.map (\x -> x*x) .| L.fold (+) 0
| :}
```

与列表的情况一样，展开是生成流的另一种方式，在此场景下由 `unfold` 函数提供。在接下来的例子中，你将看到它如何用于生成一个无限的自然数流，并从中通过 `isolate` 仅取出前十个数。该示例还展示了 `consume` 的用法，它将一个流转换为一个简单的列表。

```
> :{
| runConduitPure $ L.unfold (\x -> Just (x,x+1)) 1
|                .| L.isolate 10 .| L.consume
| :}
[1,2,3,4,5,6,7,8,9,10]
```

这些与列表相似的操作为你提供了很多可能性，但了解如何创建你自己的 conduit 也很有意思。在 `ConduitT` 上下文中，你可以访问四种用于构建流的功能：

- `await` 尝试获取输入流中的下一个元素。如果成功，则将其包裹在 `Just` 中返回。如果流中不再有元素，则返回 `Nothing`。
- 输入流也可以在 `ConduitM` 内部进行操作。`leftover` 允许你将某个值放回到输入流中。此时，文档不鼓励你放回那些并非通过调用 `await` 获取的元素。
- `yield` 是用于将值发送到输出流的函数。
- 你所编码的 `ConduitT` 的返回值，只需使用单子的 `return` 方法即可指定。

作为示例，让我们创建一个简单的 conduit，它接收一个 `Clients` 流，并返回该流中出现的每个人（无论是个人还是公司的一部分）。

```
people :: Monad m => ConduitT (Client i) Person m ()
people = do client <- await
            case client of
              Nothing -> return ()
              Just c  -> do case c of
                              Company { person = p }    -> yield p
                              Individual { person = p } -> yield p
                              _                         -> return ()
            people
```

注意，代码不必为输入流中的每个元素都返回一个输出流元素；政府组织没有被 yield。通过这种方式，你可以实现过滤器。你可以在解释器中验证这可以作为一个普通的 `Conduit` 使用。

```
> :{
| runConduitPure $
|   L.sourceList [ GovOrg 1 "NASA", Individual 2 (Person "A" "S")]
|   .| people .| L.consume
| :}
[Person {firstName = "A", lastName = "S"}]
```

需要注意的是，如果你将某个单子 `m` 包裹在 `ConduitT` 中，那么流数据的结果将会存在于该单子 `m` 内部。假设你想统计作为客户的政府组织的数量。你可以用一个简单的计数器来构建，但为了演示，我们使用 `State` 来实现。由于 `ConduitT` 是一个单子变换器，你需要在 `State` 动作之前插入对 `lift` 的调用。此外，这个 conduit 不产生任何输出流，因此我们将第二个类型参数设置为 `Void` 以表明这一点。

```
import Control.Monad.State

countGovOrgs :: MonadState Int m => ConduitT (Client i) Void m Int
countGovOrgs = do client <- await
                  case client of
                    Nothing -> do n <- lift $ get
                                  return n
                    Just c  -> do case c of
                                    GovOrg { } -> lift $ modify (+1)
                                    _          -> return ()
                                countGovOrgs
```

一旦你将 `countGovOrgs` 连接到一个数据源并使用 `runConduit`（不是 `runConduitPure`，因为我们使用了单子的效果）执行它，你得到的结果仍然需要在支持 `MonadState` 的单子上执行。在这种情况下，你只关心状态，因此 `execState` 是你需要获取结果的函数。

```
main = let clients = [ GovOrg 1 "Zas"
                     , Individual 2 (Person "Alejandro" "Serrano")]
           conduitGovOrgs = L.sourceList clients .| countGovOrgs
       in print $ execState (runConduit conduitGovOrgs) 0
```

作为利用底层其他单子能力的额外 conduit 示例，让我们在此框架中实现“获胜客户”中间步骤。与代码使用 `randomRIO` 类似，你可以使用 `print` 或任何其他 `IO` 动作。

```
import Control.Monad.Trans
import System.Random

winners :: ConduitT (Client i) (Client i, Bool, Int) IO ()
winners = do client <- await
             case client of
               Nothing -> return ()
               Just c  -> do (w :: Bool) <- lift $ randomIO
                             (y :: Int)  <- lift $ randomRIO (0, 3000)
                             yield (c, w, y)
             winners
```

练习 9-4 应该能帮助你熟练掌握 conduit 的习惯用法。

**练习 9-4. CONDUIT 工具函数**

将第 3 章介绍的列表函数移植到流上。具体来说，请编写 `unfold`（应基于生成器生成值的流）、`map`（将函数应用于流的所有元素）、`filter`（用于丢弃其中部分元素）以及 `fold`（计算整个流上二元操作的折叠）的定义。

### 通过 Conduit 访问文件

推动你考虑使用 conduit 的问题并非关于列表，而是关于更好地访问文件，以获得更好的性能和更高的可预测性。现在是时候考虑 conduit 生态系统为此任务提供的函数了，这些函数位于 `conduit-extra` 包的 `Data.Conduit.Binary` 模块中。

接口很简单：函数 `sourceFile` 和 `sourceHandle` 从文件生成流，而 `sinkFile` 和 `sinkHandle` 则消费一个流，将其写入文件。这两类函数的区别在于，以 `File` 结尾的函数负责打开和关闭对应文件的句柄，而以 `Handle` 结尾的函数则必须提供一个已打开的句柄，*并且不会*在最后关闭文件。前者提供了 conduit 的所有特性，而后者则便于轻松实现互操作。

一个小细节是，这些流提供的不是 `String` 值，而是 `ByteString` 值。后一种类型是处理字节数据更有效的方式。下一章将完整介绍 `bytestring` 包中定义的 `ByteString`，以及如何将其与 `String` 相互转换。但对于“获胜客户”这个简单示例，每一行都需要附加一些额外信息，你唯一需要知道的是 `pack` 可以将 `String` 转换为 `ByteString`。以下是相应的代码：

```
import qualified Data.ByteString.Char8 as BS
import qualified Data.Conduit.Binary as B
import Data.Monoid

winnersFile :: (Monad m, MonadIO m)
            => ConduitT BS.ByteString BS.ByteString m ()
winnersFile = do
  client <- await
  case client of
    Nothing -> return ()
    Just c  -> do (w :: Bool) <- liftIO $ randomIO
                  (y :: Int ) <- liftIO $ randomRIO (0, 3000)
                  yield $ c <> BS.pack (" " ++ show w ++ " " ++ show y)
                winnersFile
```



你可能已经注意到，`winnersFile` 代码并未直接引用 IO 单子，而是引用了一个名为 `MonadIO` 的类型类。这是一个支持在其内部调用 IO 操作的所有单子栈的类。`MonadIO` 类型类添加的特殊功能是通过 `liftIO` 提升计算。

根据你掌握的信息，让所有参与者协同工作来读写文件，应该像以下代码一样简单。请注意 `lines` 函数，它会按换行符将文件分隔成多个部分。

```
main = runConduit $
  B.sourceFile "clients.db" .| B.lines .| winnersFile
  .| B.sinkFile "clientsWinners.db"
```

但编译器会拒绝这样的代码。此时，你需要之前通过 `MonadIO` 约束引入的额外通用性。`Data.Conduit.Binary` 模块中创建源或汇的操作，使用了 conduit 包（更准确地说，是 resource 包）中的一项额外机制，以安全的方式处理资源的打开和关闭。唯一的区别是，你需要使用 `runConduitRes` 而不是 `runConduit`：

```
main = runConduitRes $
  B.sourceFile "clients.db" .| B.lines .| winnersFile
  .| B.sinkFile "clientsWinners.db"
```

现在，你可以确信文件会在需要时被打开和关闭。

### ResourceT 包

在之前的例子中，你看到了 conduit 如何使用 `ResourceT` 来管理资源的分配和释放。这个单子转换器位于 resourcet 包中，是 `Control.Exception` 中 `bracket` 函数的泛化。具体来说，你可以使用它的 `allocate` 函数来获取一个资源以及一个释放操作，当控制权离开 `ResourceT` 块时，该释放操作会被确保调用。

如果只提供这一功能，那么使用 `ResourceT` 替代 `bracket` 将毫无益处。但前者还允许你通过调用 `release` 函数以及 `allocate` 返回的标识符，显式地释放资源。

这个包对于实现稀缺资源的管理器很有用。如果你的意图是使用资源池来共享资源，那么你还应该关注 `resource-pool` 包，它可以轻松地与 `resourcet` 结合使用。

### 超越文本文件

在本章开始时，我提到 IO 允许你访问大量资源并执行多种副作用。然而，到目前为止，我们只关注了与控制台的交互和访问磁盘上的文本文件。本节将介绍两个在 conduit 中工作但涉及网络编程和 Haskell 数据二进制序列化的示例。

#### 基础网络编程

`conduit-extra` 包不仅提供基于 conduit 的文件系统接口。其 `Data.Conduit.Network` 模块还为网络编程提供了开箱即用的源和汇。不过有一个简化：使用此接口时，网络中的参与者要么是服务器（监听传入连接），要么是客户端（连接到服务器），但不能同时兼任两者。此外，连接始终通过 TCP 运行。底层包提供的网络接口允许更广泛的行为，但在实践中，这两种模式对于大多数应用来说已经足够。

在服务器和客户端中，除了连接参数外，该模块都期望一个类型为 `AppData -> IO r` 的值，其中结果 `r` 在服务器和客户端中有所不同。类型为 `AppData` 的值用于分别检索可以从中读取和写入连接的源和汇。还存在使用 `AppData -> m r` 的泛化版本，其中 `m` 支持 IO 操作，但此处不讨论。

将要开发的网络应用是查看“获奖客户”的另一种方式。在这个例子中，客户端将发送从控制台获取的名称，服务器将返回关于该客户是否中奖的信息。服务器中的主 Conduit 与之前的练习类似。唯一的增加是调用 `putStrLn` 来在屏幕上打印用户名。

```haskell
{-# LANGUAGE ScopedTypeVariables #-}

import Control.Monad.Trans
import qualified Data.ByteString.Char8 as BS
import Data.Conduit
import Data.Monoid
import System.Random

isWinner :: ConduitT BS.ByteString BS.ByteString IO ()
isWinner = do
  client <- await
  case client of
    Nothing -> return ()
    Just c -> do
      lift $ BS.putStrLn c
      (w :: Bool) <- liftIO $ randomIO
      (y :: Int ) <- liftIO $ randomRIO (0, 3000)
      yield $ c <> BS.pack (" " ++ show w ++ " " ++ show y)
      isWinner
```

下一步是创建将数据输入流连接到服务器并将输出流连接到每个客户端的 conduit。为此，你可以通过 `appSource` 和 `appSink` 函数访问代表连接的源和汇。

```haskell
import Data.Conduit.Network

serverApp :: AppData -> IO ()
serverApp d = runConduit $ appSource d .| isWinner .| appSink d
```

最后一步是在入口点启动服务器。`runTCPServer` 负责此任务，它需要参数：监听的端口以及要接受的连接类型。你可以通过 IPv4 或 IPv6 或特定地址来限制连接。本例中，任何客户端都受欢迎。

```haskell
{-# LANGUAGE OverloadedStrings #-}
import Network.Socket

main :: IO ()
main = withSocketsDo $ runTCPServer (serverSettings 8900 "*") serverApp
```

**注意：** 在 Windows 系统上，你需要先初始化网络子系统，然后才能通过该通道进行任何通信。你可以像之前那样，将对主代码的调用包裹在 `Network.Socket` 模块（来自 `network` 包）的 `withSocketsDo` 调用来实现这一点。该函数在其他操作系统上没有效果，因此你应该始终包含它以保持最大的跨平台兼容性。

另一方面，客户端则简单得多。在 `runTCPClient` 函数创建连接后，它必须将从命令行获得的名称写入 `appSink`，这将把该信息发送到服务器。一旦返回了一些信息，它就直接打印到屏幕上。总代码看起来是这样的：

```haskell
{-# LANGUAGE OverloadedStrings #-}
import Network.Socket
import System.Environment

main :: IO ()
main = withSocketsDo $ do
  (name:_) <- getArgs
  runTCPClient (clientSettings 8900 "127.0.0.1") (clientApp name)

clientApp :: String -> AppData -> IO ()
clientApp name d = do
  runConduit $ (yield $ BS.pack name) .| appSink d
  runConduit $ appSource d .| (do
    Just w <- await
    lift $ BS.putStrLn w)
```

如你所见，conduit 允许你用相同的抽象来处理磁盘中的文件和网络连接。这使得在不同资源之间重用数据转换函数变得容易，就像本示例中 `isWinner` 所做的那样。

**注意：** `network` 包使用更传统的套接字方法提供网络接口。你可以使用该包创建套接字，并仍然通过 `sourceSocket` 和 `sinkSocket` 函数来访问数据。

#### 二进制序列化

在 Haskell 生态系统中，有两个主要的库可以将 Haskell 值自动序列化为二进制数据。也就是说，它将某个值转换为字节流，稍后可以读取该字节流来重建该值。这些数据可以通过网络发送、写入磁盘，或者通常像任何其他字节编码信息一样使用。



这些库是`binary`和`cereal`。两者提供几乎相同的接口。唯一的区别是，使用`binary`时，你引用`Data.Binary`模块中的`Binary`类型类；而使用`cereal`时，则应使用`Data.Serialize`模块中的`Serialize`类型类。还有对应的包用于通过流执行序列化：`binary-conduit`和`cereal-conduit`。在惰性和性能方面重要的区别是，`cereal`是严格的，而`binary`是惰性的。这意味着，例如，`binary`可以处理无限的数据流（例如通过网络连接提供的数据），而`cereal`不能。另一方面，`binary`的惰性行为在某些情况下可能会产生令人惊讶的结果。

由于两者非常相似，本节将只关注`binary`和`binary-conduit`。要能够序列化你自己的数据类型，第一件事是实例化`Binary`类型类。在 GHC 7.2.1 之前，你必须手动编写实例的代码，但从那个版本开始，编译器可以为你编写实例。因此，我不会深入探讨`Binary`实例的细节。

假设你想使用`Binary`的自动派生来序列化[第 2 章](https://doi.org/10.1007/978-1-4842-8581-7_2)和[第 3 章](https://doi.org/10.1007/978-1-4842-8581-7_3)中介绍的`Person`数据类型的值。首先，你需要启用 GHC 的`DeriveGeneric`扩展。然后，你可以在数据类型的`deriving`子句中包含`Generic`。`Generic`的实例包含特定数据类型声明的构造器和参数的信息。利用这些信息，`binary`可以构建一个完整的`Binary`实例，因此你只需要声明它，而无需提供任何函数实现。对于`Person`，完整代码如下：

```haskell
{-# LANGUAGE DeriveGeneric #-}

import Data.Binary (Binary)
import GHC.Generics (Generic)

data Person = Person { firstName :: String, lastName :: String }
  deriving (Show, Read, Generic)

instance Binary Person
```

另一种选择是启用一个小型 GHC 扩展，它允许我们在数据定义中直接指明要派生`Binary`。

```haskell
{-# LANGUAGE DeriveAnyClass #-}

data Person = Person { firstName :: String, lastName :: String }
  deriving (Show, Read, Generic, Binary)
```

一旦你有了`Binary`实例，就可以访问`decode`和`encode`函数，它们分别将`ByteString`与对应的值相互转换。`binary-conduit`包包装了这些函数，允许你提供来自`encode`的值流，或消费来自`decode`的值流，依次序列化每个值。以下示例将一个人列表序列化到磁盘。将`binary`引入游戏的具体代码以粗体显示。

```haskell
import Data.Conduit
import qualified Data.Conduit.List as L
import qualified Data.Conduit.Binary as B
import qualified Data.Conduit.Serialization.Binary as S

main = runConduitRes $
  L.sourceList clients .| S.conduitEncode .| B.sinkFile "people.db"
  where clients = [Person "Alejandro" "Serrano", Person " Doctor" "Who?"]
```

反向操作也很简单。唯一的区别是使用`conduitDecode`而不是`conduitEncode`。以下示例获取一个`Person`元素流，并将它们输出到屏幕：

```haskell
import Control.Monad.Trans

main = runConduitRes $
  B.sourceFile "people.db"
  .| S.conduitDecode
  .| L.mapM_ (\(p :: Person) -> lift $ putStrLn $ show p)
```

重要的是，`binary`知道它正在反序列化哪种类型的值，这可以通过对它们使用其他函数或显式编写类型签名（如示例中所示）来实现。在用编写本书时使用的`binary`版本中，如果你将`Person`改为`String`，代码仍然可以正常工作，但会生成一个包含四个字符串的流，而不是两个`Person`。

### 逗号分隔值



# 数据序列化与文本处理

#### CSV 格式序列化

另一种简单的数据保存或传输格式是逗号分隔值（Comma-Separated Values），通常简称为 CSV。得益于 `cassava` 包及其编解码桥接库 `cassava-conduit`，将 Haskell 值转换为这种格式与之前介绍的二进制序列化一样简单。

实际上，唯一的区别在于：你需要为 `ToRecord` 和 `FromRecord` 编写实例，而不是 `Binary`。与之前的情况类似，所有这些实例都可以自动生成。请记住，你只需选择以下选项之一：要么使用独立的实例声明，要么使用 `DeriveAnyClass` 扩展并将 `FromRecord` 和 `ToRecord` 添加到 `deriving` 子句中。如果你同时添加了两种代码，GHC 会报告重复实例错误。

```haskell
import Data.Csv (FromRecord, ToRecord)

-- 选项 1: 使用独立实例
instance FromRecord Person
instance ToRecord Person

-- 选项 2: 使用 DeriveAnyClass
data Person = Person { firstName :: String, lastName :: String }
  deriving (Show, Read, Generic, FromRecord, ToRecord)
```

#### 从二进制到 CSV 的编码转换

将编码方式从二进制格式转换为 CSV，只需将后者的 `conduitEncode` 函数替换为前者的 `toCsv`。解码过程则需要稍多一些工作，如下代码所示：

```haskell
import qualified Data.Csv as Csv
import qualified Data.Csv.Conduit as Csv
import System.IO.Error

main = runConduitRes $
  B.sourceFile "people.db"
  .| Csv.fromCsvLiftError (userError . show) 
       Csv.defaultDecodeOptions Csv.NoHeader
  .| L.mapM_ (\(p :: Person) -> lift $ putStrLn $ show p)
```

从 CSV 解码时可能会出现问题。文件中的数据数量或格式可能不符合创建相应类型值的要求。与 Haskell 生态系统中的其他部分一样，`cassava-conduit` 强制你决定如何处理这些错误。最简单的策略是将 CSV 解码错误映射为 conduit 运行所在单子所理解的错误。在上面的代码中，这个单子是 `IO`，其错误类型是 `IOException`。我们使用了最简单的机制：使用 `show` 将错误转换为字符串，然后直接抛出该字符串作为异常，不进行进一步的检查。

除了错误映射之外，解码器还需要知道一些选项，包括值之间的分隔符以及文件是否包含带有列标题的首行。在上面的示例中，我们使用了默认设置，这意味着值之间以逗号分隔。

> **更好的序列化方案**
> 
> 当需要查询和转换大量数据时，本章介绍的所有序列化机制都不是很高效，因为必须将完整的数据集加载到内存中并进行解码。更好的解决方案是使用数据库管理系统来存储信息。第 [12 章](https://doi.org/10.1007/978-1-4842-8581-7_12) 专门介绍如何在 Haskell 中连接数据库，以及如何存储和查询其中的数据。在第 [11 章](https://doi.org/10.1007/978-1-4842-8581-7_11) 中，我将讨论另一种常见的交换格式：JSON。

### 本章小结

本章涵盖了如何与“外部世界”进行交互，并解释了如何处理副作用。

- **IO 单子** 被介绍为为计算中的*副作用*提供上下文的单子。此外，我们还探讨了 Haskell 如何将纯计算与带副作用的计算分离开来。
- 你学习了如何使用“经典 I/O”方法从*控制台*和磁盘上的*文件*进行读写。
- 另一个副作用来源是*随机性*，它由 `random` 包提供。
- 本章介绍了在纯代码中处理*错误*的方式，特别讨论了 `Either` 类型。
- 带副作用的计算为*异常*打开了大门，这是一种在 `IO` 内部处理错误场景的可扩展但非纯正的方式。
- “经典 I/O”在与惰性交互时存在若干缺陷。`conduit` 库基于流抽象为这些问题提供了解决方案。
- 最后，你学习了如何在多种场景下使用 `conduit`，例如文件读写、网络通信以及将 Haskell 值序列化为各种格式。

---

## 第 10 章：构建与解析文本

上一章打开了副作用的大门，包括将数据从 Haskell 应用程序保存到磁盘或通过网络发送数据。然而，唯一介绍的真正序列化机制是通过 `binary` 包实现的二进制序列化。

在许多情况下，数据的*文本表示*比二进制表示更可取。尽管文本格式通常体积大得多，但文本编码的数据对人类读者更易读，从而使你的程序更容易检查和调试。此外，许多交换格式（如 XML 或 JSON）以文本形式对数据进行编码，并添加了用于结构化信息的纯文本标签。

Haskell 在处理文本方面拥有强大的功能，这正是本章的重点。

正如你将看到的，内置的 `String` 数据类型在许多情况下并不是最佳选择，它应该被更高效的替代方案（如 `ByteString` 和 `Text`）所取代。你也不应该使用简单的字符串拼接来构建输出文本；你的程序应该使用*构建器（Builder）*。

相反的操作——从文本表示中解码信息——被称为解析。Haskell 提供了一种使用组合子（combinators）的解析方法，`attoparsec` 库就是其代表。有趣的是，解析引入了一些新的类型类，其中最重要的是 `Applicative`。

### 五种文本数据类型

在几乎任何编程语言中，正确处理文本都是一项艰巨的任务。在文本数据这个简单概念的背后，总是存在着与编码和内存表示相关的微妙问题。本节将讨论如何在 Haskell 代码中以最正确、最高效的方式处理文本。

到目前为止，你一直在使用 `String` 数据类型来表示文本值，它只是 `[Char]` 的同义词，即字符列表。`String` 的主要优点是它简单的模型允许任何处理列表的函数也能处理文本。由于列表是 Haskell 的核心组成部分，这是一个重要的特性。`String` 的另一个优点是它对 Unicode 的支持。你可能没有尝试过，但你用 `String` 编写的任何代码都能完美地处理中文、希腊语或西里尔字母字符。

其缺点是，这种易用性是以牺牲性能为代价的。尽管 GHC 对 `String` 进行了大量的优化，但与其它语言中使用的原始表示相比，无论是在时间上还是在内存上都存在一些开销。当你处理大量文本（例如，为 Web 应用程序生成输出）时，你需要尽可能最佳的性能。

此时，两个功能需求发生了冲突，你需要进行权衡：

- 你希望将字符串视为纯*字节流*。如果你不给原始字节赋予任何额外的含义，你可以显著提高性能，因为操作系统通常提供专门的操作来快速地在内存和磁盘之间移动大块字节数据。
- 这些字节具有*特定的含义*。为了恢复其含义，你需要考虑数据所使用的编码。相同的字节在解释为仅包含拉丁字符的字符集时，与使用 UTF-8 解码时可能表示不同的含义。因此，如果你关心字符串中实际编码的字符，在执行操作时必须小心谨慎。目标是拥有一个在保证正确性的同时尽可能高性能的数据类型。



# Haskell 字符串处理与文本解析

在 Haskell 中，`Haskell Platform` 将 `String` 数据类型拆分为另外两种不同的类型。当你需要快速实现但仅将文本视为原始字节时，应选择来自 `bytestring` 包的 `ByteString` 类型。

`Text` 类型（打包在 `text` 包中）专注于描述 Unicode 字符串，同时保持良好的性能。

**注意：** `String` 适合实验和开发的原型阶段，因为 Haskell 使 `String` 易于使用。然而，在编写实际代码时，你应该使用 `ByteString` 或 `Text`。此外，做出此选择还会使你考虑其他重要问题，例如编码。

![](img/index-352_1.png)

## 第 10 章 构建和解析文本

除了这种关注点上的区别外，这两个库还提供了其对应数据类型的严格（strict）和惰性（lazy）版本。请记住严格性与惰性所展现的微妙平衡。使用严格的 `ByteString` 或 `Text` 意味着你可能会评估超出预期的文本块。另一方面，惰性可能会带来上一章讨论的一些问题。

表 10-1 展示了两个维度以及你应该导入以获取每组功能的模块。注意，对于惰性 Unicode 数据，你可以同时使用惰性 `Text` 和内置的 `[Char]`。

**表 10-1.** 用于文本数据的 Haskell Platform 模块

|          | **严格** | **惰性** |
|----------|----------|----------|
| 原始字节流 | `Data.ByteString` | `Data.ByteString.Lazy` |
| Unicode 数据 | `Data.Text` | `Data.Text.Lazy` 或 `[Char]` |

与决定使用哪种类型同样重要的是了解如何在这些不同表示之间进行转换。例如，你可能需要将调用 `getLine` 获取的某些 `String` 插入到 `Text` 值中。另一种常见场景是从文件或网络获取一些输入作为字节流（描述为 `ByteString` 值），并将其解码为 `Text` 值。图 10-1 总结了这些类型之间的所有可能路径。

**图 10-1.** 文本数据类型之间的转换

关于图 10-1 有两点需要说明。第一点，严格类型和惰性类型之间的转换可以通过 `toStrict` 和 `fromStrict` 实现，但也可以通过 `toChunks` 和 `fromChunks` 实现。所有这些函数都在惰性版本对应的模块中可用，即 `Data.Text.Lazy` 或 `Data.ByteString.Lazy`。区别在于，以 `Strict` 结尾的函数消耗或产生严格版本，而以 `Chunks` 结尾的函数消耗或产生严格值的*列表*。以下是其中两个签名：

```
toStrict :: Data.ByteString.Lazy.ByteString -> Data.ByteString.ByteString
toChunks :: Data.ByteString.Lazy.ByteString -> [Data.ByteString.ByteString]
```

这个小的区别允许你即使在使用严格版本时也能保留一定程度的惰性，因为列表中的元素只会在需要时才会被评估。

`Text` 和 `ByteString` 之间没有单一的转换方法，而是有一系列转换方法，这些方法位于 `Data.Text.Encoding` 和 `Data.Text.Lazy.Encoding` 模块中。每个函数在其名称中都包含了用于解释原始字节流的编码方式。例如，`encodeUtf8` 使用 UTF-8 将某些文本转换为字节表示；`decodeLatin1` 执行相反的操作，但使用 Latin-1 编码的文本。

**注意：** 在 `Data.ByteString.Char8` 和 `Data.ByteString.Lazy.Char8` 模块中定义了从 `String` 到 `ByteString` 的直接转换。但是，它们将每个字符视为 8 位值，丢弃任何额外的信息（大多数字符需要超过一个字节才能编码）。因此，使用这些模块中的函数可能会导致信息丢失，应谨慎使用。

除了它们之间的转换之外，`ByteString` 和 `Text` 的外部接口几乎相同。出于这个原因，通常建议导入相应的模块。



# 限定形式下的模块

函数与你在 `String` 中使用的基于列表的函数也颇为相似。它们的主要区别在于 `Text` 和 `ByteString` 值并未定义构造器，因此你需要用 `cons` 来替代 `(:)` 添加单个字符的操作，并用 `head` 和 `tail` 来替代模式匹配。另一方面，诸如 `map`、`reverse`、`foldr` 或 `foldl` 这类常见函数的名称保持不变，如下例所示：

```
*Chapter10.Text> **import qualified Data.Text as T**

*Chapter10.Text T> **:t T.pack "Hello Text type"**
T.pack "Hello Text type" :: T.Text

*Chapter10.Text T> **import Data.Char**

*Chapter10.Text T Data.Char> **T.map toUpper (T.pack "Hello Text type")**
"HELLO TEXT TYPE"

*...> **T.intercalate (T.pack ",") (map T.pack ["apples","oranges"])**
"apples,oranges"

*Chapter10.Text T Data.Char> **T.length (T.pack "A Text example")**
```

`Text` 和 `ByteString` 都是 `Monoid` 类型类的实例。这一点非常有用，因为 `(<>)` 运算符等同于拼接操作，这是对这些类型进行的常见操作。

```
*...> **(T.pack "Hello ") <> (T.pack "Beginning Haskell")**
"Hello Beginning Haskell"
```

使用 `Text` 或 `ByteString` 代替 `String` 仍然存在一个缺点：代码中会充满对 `T.pack` 的调用来转换字面量。由于这些包的普及性，GHC 开发者引入了一个扩展，允许你直接以字符串字面量的形式写入常量值，让编译器负责插入相应的 `pack` 调用（在许多情况下，`pack` 调用会被进一步优化，字面量会被直接编译成其 `Text` 或 `ByteString` 表示）。这个扩展叫做 `OverloadedStrings`。以下示例在 GHCi 中启用了该扩展，并直接构造了一个 `Text` 值：

```
*Chapter10.Text T Data.Char Data.Monoid> **:set -XOverloadedStrings**

*Chapter10.Text T Data.Char Data.Monoid> **T.map toUpper "Hello Text type"**
"HELLO TEXT TYPE"
```

请注意，在某些情况下，你可能需要引入一个显式的类型签名来明确你要创建的文本值的类型。但在大多数情况下，Haskell 的类型推断都能做出判断。

在上一章中，我介绍了 `Data.Conduit.Binary` 中用于处理磁盘文件的函数，以及 `Data.Conduit.Network` 中用于处理网络连接的类似函数。在那时，输入输出流的类型是 `ByteString`，这与前面讨论的原始字节处理方式兼容。如果你想处理 `Text` 数据，则需通过某种编码方式进行转换，使用 `Data.Conduit.Text` 中的 Conduits。该模块中的函数接受一个编解码器（如 `utf8`）作为参数。以下是使用 Conduit 的“获胜客户”应用程序的最终版本：

```
{-# LANGUAGE OverloadedStrings #-}

import Control.Monad.Trans
import Data.Conduit
import qualified Data.Conduit.Binary as B
import qualified Data.Conduit.List as L
import qualified Data.Conduit.Text as T
import Data.Text

main :: IO()
main = runConduitRes $
  B.sourceFile "clients.db" .| **T.decode T.utf8** .|
  T.lines .| winnersFile .| L.concatMap (\x -> [x, "\n"]) .|
  **T.encode T.utf8** .| B.sinkFile "clientsWinners.db"

winnersFile :: (Monad m, MonadIO m) => ConduitT Text Text m ()
winnersFile = ... -- 与上一章相同，但使用 Text
```

**注意**：除了使用 Conduit，你还可以通过“经典 I/O”方法直接以 `Text` 或 `ByteString` 形式访问文件。这些函数位于 `Data.Text.IO` 和 `Data.ByteString.IO` 包中，并且与它们对应的 `String` 版本同名。

### 构建如风驰电掣

到目前为止，这些示例展示了以多种方式处理文本数据块，但还没有展示一个将客户列表存储到磁盘的完整示例。不过这应该并不复杂；一种方法就是生成一个大的 `Text` 值，然后使用 Conduit 将其保存。



由于数据的目的在于被其他应用程序回读，你应该为表示方式施加一些结构。具体来说，我为`Client`选择的编码方式如下：

- 每个客户单独写为一行。因此，该文件包含一个以换行符分隔的客户列表。这允许之后通过`lines`实现更快的读取。
- 每个客户的数据以`client`开头，构成信息的字段将写在括号内，并以逗号分隔的列表形式呈现。
- 每行的第一个字段指定客户的类型。在每种情况下，将使用`gov`、`com`或`ind`。
- 由于换行符、逗号和括号字符用于特殊用途，在每种表示内部，这些字符将被替换为`\n`、`\,`、`\(`和`\)`。
- 嵌入的`Person`数据类型的规则相同，但信息前附加的是`person`而不是`client`。

使用`Text`的实现很直接。

```haskell
{-# LANGUAGE OverloadedStrings #-}

import Data.Conduit
import qualified Data.Conduit.Binary as B
import qualified Data.Conduit.List as L
import qualified Data.Conduit.Text as T
import Data.Monoid
import Data.Text

saveClients :: FilePath -> [Client Int] -> IO ()
saveClients fpath clients = runConduitRes $
  L.sourceList clients .| L.map clientToText
  .| L.concatMap (\x -> [x, "\n"]) -- 在客户之间写入'\n'
  .| T.encode T.utf8 .| B.sinkFile fpath

clientToText :: Client Int -> Text
clientToText (GovOrg i n) =
  "client(gov," <> escapeString (show i) <> "," <> escapeString n <> ")"
clientToText (Company i n p d) =
  "client(com," <> escapeString (show i) <> "," <> escapeString n <> ","
  <> personToText p <> "," <> escapeString d <> ")"
clientToText (Individual i p) =
  "client(ind," <> escapeString (show i) <> "," <> personToText p <> ")"

personToText :: Person -> Text
personToText (Person f l) = "person(" <> escapeString f <> "," <> escapeString l <> ")"

escapeString :: String -> Text
escapeString = replace "\n" "\\n" . replace "," "\\," .
              replace "(" "\\(" . replace ")" "\\(" . pack
```

然而，虽然其简洁性毋庸置疑，但这段代码效率极低。每连接两个元素，就必须创建一个新的`Text`值，这会带来分配内存、复制数据以及跟踪该值并在不再需要时释放它的一些开销。此外，将整数值转换为`Text`需要通过`show`函数先中间转换为`String`。

`text`和`bytestring`包都提供了一个`Builder`数据类型，可用于高效地生成大型文本值。其诀窍在于，`Builder`本身不是一个值，而是编码了如何从其组成部分构建大型文本值。

然后，你执行`Builder`，最终生成你寻找的字符串。在这最后一步执行中，可以进行许多优化。例如，`Builder`知道最终结果会有多长，因此它可以一次分配所需的全部内存。

`Builder`由三个基本块构建而成。你可以使用`singleton`函数从单个字符构建一个`Builder`，或者使用`fromString`、`fromText`或`fromLazyText`之一从较大的字符串值构建一个。然而，下面的代码利用了`OverloadedStrings`扩展，这允许你从字符串字面量创建一个`Builder`。最后，`Builder`通过`Monoid`（`<>`）进行连接，就像`Text`值一样。下面的代码是前一代码的完整替换，其中使用`Builder`而不是`Text`：

```haskell
import qualified Data.Text.Lazy.Builder as B
import qualified Data.Text.Lazy.Builder.Int as B

clientToText :: Client Int -> B.Builder
clientToText (GovOrg i n) =
  "client(gov," <> B.decimal i <> B.singleton ','
  <> B.fromText (escapeString n) <> B.singleton ')'
clientToText (Company i n p d) =
  "client(com," <> B.decimal i <> B.singleton ','
  <> B.fromText (escapeString n) <> B.singleton ','
  <> personToText p <> B.singleton ','
```



```haskell
<> B.fromText (escapeString d) <> B.singleton ')'
```

```haskell
clientToText (Individual i p) =
  "client(ind," <> B.decimal i <> B.singleton ','
  <> personToText p <> B.singleton ')'
```

```haskell
personToText :: Person -> B.Builder
personToText (Person f l) =
  "person(" <> B.fromText (escapeString f) <> B.singleton ','
  <> B.fromText (escapeString l) <> B.singleton ')'
```

你可能已经注意到，代码中也导入了 `Data.Text.Lazy.Builder.Int` 模块。该模块提供了 `decimal` 组合子，这是一个用于将整数值快速转换为文本的 `Builder`。如果你更倾向于使用十六进制，可以改用 `hexadecimal`。

要获取最终的 `Text` 值，只需在 `Builder` 上调用 `toLazyText`。顾名思义，你得到的不会是严格的 `Text` 值，而是*惰性*的。请记住，无论在何种情况下，你都可以使用 `toStrict` 函数在需要时将该值转换为严格值。让我们看一个在 GHCi 中构建客户描述的示例。

```
> let co = (Company 1 "Black Hole" (Person "John" "Smith") "Traveller")
> B.toLazyText $ clientToText co
"client(com,1,Black Hole,person(John,Smith),Traveller)"
```

由于 conduit 使用的是严格的 `ByteString` 而非惰性版本，因此使用 `Builder` 的新版 `saveClients` 必须在某个时刻调用 `toStrict`。具体实现体现了这一点。

```haskell
import qualified Data.Text.Lazy as LT

saveClients fpath clients = runConduitRes $
  L.sourceList clients .| L.map clientToText
  .| L.map (LT.toStrict . B.toLazyText)
  .| L.concatMap (\x -> [x, "\n"]) -- 在客户记录之间写入换行符
  .| T.encode T.utf8 .| B.sinkFile fpath
```

`bytestring` 库在 `Data.ByteString.Builder` 和 `Data.ByteString.Lazy.Builder` 模块中分别为严格和惰性 `ByteString` 提供了 `Builder`。

请注意，`ByteString` 的 `Builder` 目的不是生成文本内容，而是生成原始字节流。因此，你可以使用它通过新的组合子创建自己的*二进制*格式。例如，该库提供了 `in16LE` 和 `word64BE` 等函数，这些函数可以直接将具有特定比特位数（8、16、32 或 64）且采用大端序或小端序格式的某些值作为原始数据包含进来。

**注意**：请记住，当要生成大型 `Text` 值或大型字节流时，要使用 `Builder`。与单纯的字符串拼接相比，它们能提供更高的效率，且不会损失任何表达能力。

你可以使用这里展示的相同技术，让客户将产品和购买信息写入磁盘。练习 10-1 将指导你完成此过程。

**练习 10-1. 构建产品和购买记录**

为以下数据类型编写 `Builder`，用于对时光机器商店中的产品和购买记录进行编码：

```haskell
data Product = Product { id :: Int, name :: String, price :: Double
                       , description :: String }
data Purchase = Purchase { client :: Client Int, products :: [Product] }
```

你可以使用任何想要的表示形式。但是，请确保正确转义字符，以便后续其他应用程序能够读取该文件。

### 使用 attoparsec 进行解析

虽然高效生成输出非常有用，但应用程序通常还需要将那些值读回来。你可以使用文本格式在应用程序之间交换信息，例如 Web 前端、会计程序、库存应用程序等。

处理模式识别问题最高效的方法是使用*解析器*。通常，你会创建一个独立于源代码的语法描述文件（即字符串将遵循的结构描述）。然后，解析器生成器将该描述转换为用特定编程语言编写的可执行代码。这些解析器生成器最著名的例子包括用于 C 语言的 `bison` 或 `yacc`、用于 Java 语言的 `ANTLR` 和 `JavaCC`，以及用于 Haskell 语言的 `Happy`。

本节的重点不是这些解析器生成器，而是你可以在 Hackage 中找到的 `attoparsec` 包。使用 `attoparsec` 时，你可以在 Haskell 代码*内部*使用一组组合子来描述你的语法。这种方法的好处是，在编写解析器时，你可以利用 Haskell 编程语言的模块化和复用特性。例如，你可以声明一个函数，该函数将一个解析器作为参数，并生成另一个与所给参数相同但运行两次的解析器。

**注意**：在以下示例中，代码将使用 `Data.Attoparsec.Text` 模块，该模块创建适用于 `Text` 值的解析器。如果你有兴趣解析 `ByteString`，则应使用 `Data.Attoparsec` 模块。

解析器最简单的例子是，它需要匹配一个精确的字符串才能成功。对应的组合子很自然地被称为 `string`，它将要匹配的字符串作为参数。在解释器中，让我们尝试对几个不同的字符串运行一个仅能成功匹配 `"hello"` 的解析器.1。

```haskell
*Chapter10.Parsing> :set -XOverloadedStrings
*Chapter10.Parsing> import Data.Attoparsec.Text
*Chapter10.Parsing Data.Attoparsec.Text> parse (string "hello") "hello"
Done "" "hello"
```

1. 失败时的消息可能因你使用的 `attoparsec` 版本而异。

```haskell
*Chapter10.Parsing ...> parse (string "hello") "hello world"
Done " world" "hello"
*Chapter10.Parsing ...> parse (string "hello") "bye bye"
Fail "bye bye" [] "string"
*Chapter10.Parsing ...> parse (string "hello") "he"
Partial _
*Chapter10.Parsing ...> feed (parse (string "hello") "he") "llo"
Done "" "hello"
```

如你所见，最终执行解析器的函数叫做 `parse`。它第一个参数是要解码的格式描述，第二个参数是待匹配的字符串。然而，解析的结果可能有点令人惊讶。

*   解析器的执行*消耗*了字符串的*一部分*；剩余部分留给后续处理。结果的 `Done` 构造函数包装了解析过程未使用的部分，以及成功匹配的字符串。在示例中，解析 `"hello"` 没有剩余字符串，而解析 `"hello world"` 则使 `" world"` 仍然可用。
*   在某些情况下，解析器的执行会失败；这由结果的 `Fail` 构造函数描述。
*   第三个可能的返回值是 `Partial`。这凸显了 `attoparsec` 的一个重要特性：它*增量式*地解析字符串。在这个例子中，当你输入 `"he"` 时，`attoparsec` 没有足够的数据来完成解析器的运行，因此它会提供一个回调函数供你提供更多输入。这通过 `feed` 实现。在这个例子中，如果你输入 `"llo"`，就会得到一个成功的解析结果。

`attoparsec` 包含一些针对不同类型数字的内置解析器，例如：用于整数值的 `decimal`、`hexadecimal` 或 `signed`；用于精确分数的 `rational`；以及用于浮点数值的 `double`。让我们试试其中一个。

```haskell
*Chapter10.Parsing Data.Attoparsec.Text> parse decimal "78 cents"
Done " cents" 78
```

如你所见，返回值不是一个字符串，而是可以从字符串开头解析出的*实际整数值*。这是 `attoparsec` 的另一个重要特性：你创建的解析器会在解析过程中逐步构建 Haskell 值。结果的类型编码在 `Parser` 类型的类型变量中，该类型代表了 `attoparsec` 的基本构建块。例如，`decimal` 的类型是 `Integral a => Parser a`。

`string` 和数值解析器是可以用来构建更大解析器的基本构建块。为此，你需要能够以某种方式组合解析器的组合子。第一个是 `(<|>)`，它代表两个解析器的*析取*（或关系）。如果第一个解析器在某输入上未成功，则尝试第二个。假设你想匹配 `"hello"` 或 `"bye"`。



```haskell
以下 GHCi 输出展示了如何实现这一点。请注意，`(<|>)` 组合子位于 `Control.Applicative` 模块中（你很快就会明白原因），并且代码使用的是 `parse` 的一个变体 `parseOnly`，它通过 `Either` 返回解析的成功或失败结果。

```
*> import Control.Applicative
*> parseOnly (string "hello" <|> string "bye") "hello"
Right "hello"
*> parseOnly (string "hello" <|> string "bye") "bye!"
Right "bye"
*> parseOnly (string "hello" <|> string "bye") "aloha" -- 应失败
Left "string"
```

**注意**，被组合起来的解析器的结果类型必须一致。

下一步是按**顺序**组合多个解析器。这里有一个小细节：由于每个解析器都会返回一个结果，你需要告诉 `attoparsec` 如何组合这些结果。这是通过 `(<$>)` 和 `(<*>)` 组合子实现的。第一个组合子紧跟在用于组合结果的函数之后使用，第二个则用于逐个传递参数（如果该函数有多个参数的话）。为了说明清楚，我们来定义一个解析器，它接受 `hello` 或 `bye` 后跟一个数字，并构建一个类型为 `GreetingYear` 的值。

```haskell
{-# LANGUAGE OverloadedStrings #-}

import Control.Applicative
import Data.Text
import Data.Attoparsec.Text

data GreetingYear = GreetingYear Text Int

greetingYearParser :: Parser GreetingYear
greetingYearParser = GreetingYear <$> (string "hello" <|> string "bye")
                                  <*> decimal
```

若不涉及解析，这段代码可以用 `($)` 应用函数（替代 `(<$>)`）和简单的空格（替代 `(<*>)`）来编写。如你所见，解析器组合子的接口类似于常规的 Haskell 代码，这使其易于使用。通过 `(<$>)` 和 `(<*>)`，你可以将常规函数*提升*到处理包裹在 `Parser` 中的值。让我们来看看这两种操作的类型。

```haskell
(<$>) :: (a -> b) -> Parser a -> Parser b
(<*>) :: Parser (a -> b) -> Parser a -> Parser b
```

第一个本质上是你熟悉的老朋友 `fmap`，它能让纯函数作用于函子的元素。`Parser` 是 `Functor` 的一个实例。在前面的例子中，你有以下内容：

```haskell
GreetingYear :: Text -> (Int -> GreetingYear)
(string "hello" <|> string "bye") :: Parser Text
GreetingYear <$> (string "hello" <|> string "bye")
  :: Parser (Int -> GreetingYear)
```

`(<*>)` 函数则帮助你为函数提供更多参数。或者，从另一个角度来看，`(<*>)` 会解包 `Parser` 内部的函数，并应用一个参数。

```haskell
GreetingYear <$> (string "hello" <|> string "bye")
  :: Parser (Int -> GreetingYear)
decimal :: Parser Int
GreetingYear <$> (string "hello" <|> string "bye") <*> decimal
  :: Parser GreetingYear
```

得益于柯里化函数，你可以迭代使用 `(<*>)` 来依次应用多参数函数的每一个参数。

有时，仅使用 `(<$>)` 和 `(<*>)` 并不足以创建可维护的 `Parser`。例如，假设你想识别与之前相同的模式，但问候语和数字之间需要有一个空格。你几乎拥有了所有必要的构建模块，但如何识别单个字符呢？这可以通过 `char` 函数来实现。现在，你可以编写类似如下的代码：

```haskell
greetingYearParserS :: Parser GreetingYear
greetingYearParserS = (\g _ y -> GreetingYear g y)
                      <$> (string "hello" <|> string "bye")
                      <*> char ' ' <*> decimal
```

请注意，原本看起来更优雅的 `GreetingYear` 应用已被一个仅用于丢弃某些参数的抽象所取代。如果你要修改这个解析器（例如，要求在问候语后增加一个 `!` 字符），你将需要重新组装一个新的抽象，并小心地丢弃新增的不必要数据。显然，这是不可维护的。`Control.Applicative` 模块提供了 `(<*>)` 的一个版本，即 `(<*)`，它用于描述某些输入应被解析，但不会用于构建任何更大结构的情况。使用它，上面的代码变成了下面这样：
```



# `greetingYearParserS :: Parser GreetingYear`

`greetingYearParserS = GreetingYear`
`<$>` (`string "hello" <|> string "bye"`)
`<*` `char ' '` `*>` `decimal`

现在开始为上一节中生成的 `Client` 输出构建解析器。首先，我们需要一种解析名称的方法，同时要考虑到之前概述的转义规则（记住，字符 `,`、`\n`、`(`、`)` 被替换成了反斜杠加字符本身）。让我们创建一个返回单个字符的解析器，即 `satisfy` 组合子，它能匹配满足特定谓词的任意字符；`notInClass` 函数（只有当元素不在某个集合中时才返回 `True`）将会非常有用。此外，当遇到 `\` 以及类似的组合时，我们希望返回对应的单个字符，这时会用到 `const` 函数。

`aChar :: Parser Char`
`aChar = (const ',') <$> (string "\\,")`
`<|> (const '\n') <$> (string "\\n")`
`<|> (const '(') <$> (string "\\(")`
`<|> (const ')') <$> (string "\\)")`
`<|> satisfy (notInClass ",\n()")`

# 第 10 章 构建与解析文本

这里的目标是重复调用这个解析器，直到遇到不匹配的输入。一种实现方式是创建一个新的 `Parser`，使其能够自递归调用。在每一步中，它会将一个字符前置到稍后要返回的 `String` 值前。但你也需要一个基准情况，当遇到不匹配的字符时就会应用这个情况。创建一个返回某个值但不消耗任何输入的 `Parser` 的方法是使用 `pure :: a -> Parser a`。有了这些要素，代码可以写成如下形式：

`aString :: Parser String`
`aString = ((:) <$> aChar <*> aString) <|> (pure "")`

这种模式在解析器中很常见（如果你了解一些语法理论，这个操作称为*克莱尼星号*，是该理论的基础之一），因此 `Control.Applicative` 提供了一个 `many` 函数，它可以反复迭代解析器，直到找不到匹配的输入为止。结果是一个由内部解析器类型所构成的列表，在本例中是 `[Char]`。

`aString = many aChar`

一旦你知道了如何解析转义字符串和整型数字，就可以为 `Person` 和 `Client` 创建解析器了。下面的代码非常直接；这里唯一新引入的函数是 `(<$)`，它是一个丢弃第一个参数的应用程序函数，其作用与 `(<*)` 类似。

`aPerson :: Parser Person`
`aPerson = Person <$ string "person(" <*> aString`
`<* char ',' <*> aString <* char ')'`

`aClient :: Parser (Client Int)`
`aClient = GovOrg <$ string "client(gov," <*> decimal`
`<* char ',' <*> aString <* char ')'`
`<|> Company <$ string "client(com," <*> decimal`
`<* char ',' <*> aString <* char ','`
`<*> aPerson <* char ',' <*> aString <* char ')'`
`<|> Individual <$ string "client(ind," <*> decimal`
`<* char ',' <*> aPerson <* char ')'`

# 第 10 章 构建与解析文本

你可以使用解释器来检查解析器是否能正确处理构建器的输出。

```
*> let co = Company 1 "Black Hole Inc." (Person "John" "Smith") "Traveller"
*> let b = clientToText co
*> let c = Data.Text.Lazy.toStrict $ Data.Text.Lazy.Builder.toLazyText b
*> parseOnly aClient c
```

`Right (Company {clientId = 1, clientName = "Black Hole Inc.",`
`person = Person {firstName = "John", lastName = "Smith"},`
`duty = "Traveller"})`

为了结束对 `attoparsec` 的简要介绍，我将引入 `Data.Attoparsec.Combinator` 模块。在该模块中，你可以找到能够匹配许多其他典型模式的解析器组合子。例如，`option` 可以帮助你构建处理可选输入的解析器。调用 `option` 时需要两个参数。第二个参数是尝试匹配输入的解析器；如果匹配不成功，`option` 的调用会返回第一个参数给定的值。

还有许多其他组合子可以帮助你以多种方式匹配元素列表。例如，`sepBy` 可以解析一个带有某种分隔符的列表。这在客户端列表中就是这种情况；一个针对它的 `Parser` 会重复调用 `aClient`，但会预期在它们之间出现换行符。



```haskell
parseClients :: Parser [Client Int]

parseClients = sepBy aClient (char '\n')
```

该模块还提供了用于解析以`1`结尾的列表的函数，例如`many1`、`sepBy1`等。在这种情况下，列表必须至少包含一个元素才能解析成功。

练习 10-2 要求你解析练习 10-1 中的产品和购买记录。你可以通过此任务掌握 `attoparsec` 接口及其提供的 `many` 组合器。

**练习 10-2. 解析产品与购买记录**

为你在练习 10-1 中编写的函数可能生成的输出创建解析器。建议事先阅读 Hackage 上的 attoparsec 文档，以便更好地了解其提供的内置解析器。

# 第 10 章 文本构建与解析

正如 `Builder` 可以与 `conduit` 配合使用一样，`Parser` 也可以用于从文本输入中生成值流。在这种情况下，它既可以作为接收器直接返回值本身，也可以为后续处理提供信息。该功能由 `conduit-extra` 包中的 `Data.Conduit.Attoparsec` 模块提供。

利用此包，构建一个加载上一节 `Builder` 生成的文件中所有客户端的函数，仅需简单串联三个处理环节：首先，将文件读取为 `ByteString`；其次，将其解码为 `Text` 值；最后，解析这些信息。

```haskell
loadClients :: FilePath -> IO [Client Int]
loadClients fPath = runConduitRes $
  B.sourceFile fPath .| T.decode T.utf8 .| sinkParser parseClients
```

### 引入新类型类

`(<$>)` 和 `(<*>)` 并非存在于某个 `attoparsec` 专属模块，而是位于它们自己的 `Control.Applicative` 模块中，这暗示了这些组合器在其他场景下也同样有用。研究这些提升操作如何与其他类型协同工作将颇具意义。

例如，假设它们也适用于 `Maybe` 值，那么类型签名将如下所示：

```haskell
(<$>) :: (a -> b) -> Maybe a -> Maybe b
(<*>) :: Maybe (a -> b) -> Maybe a -> Maybe b
```

结合使用这些函数，可以提升一个函数使其作用于可能为空的值：当某些参数缺失时返回 `Nothing`，当所有参数都可用时返回 `Just`。让我们通过解释器运行一些示例来确认这一点。

```
*Chapter10.TypeClasses> import Control.Applicative
*Chapter10.TypeClasses Control.Applicative> (+) <$> Just 2 <*> Just 3
Just 5
*Chapter10.TypeClasses Control.Applicative> (+) <$> Just 2 <*> Nothing
Nothing
```

# 第 10 章 文本构建与解析

如果 `Parser` 和 `Maybe` 都能使用相同的函数，这表明你遇到了一个新的类型类，即 `Applicative`。在本节中，你将了解 `Applicative` 以及其他几个相关的类型类。我已经讨论过 `(<$>)` 与 `fmap` 的相似性，这为探讨它与 `Functor` 类型类的关系打开了大门；同时你也看到了 `Maybe` 也是 `Applicative` 的一个实例，因此它可能与 `Monad` 也存在某种关联。

#### Applicative

我现在将介绍基本的 `Applicative` 类型类。`(<*)` 和 `(*>)` 函数也属于该类型类，但它们具有默认定义，稍后会进行讲解。该类型类的基本函数定义如下：

```haskell
class Functor f => Applicative f where
  pure :: a -> f a
  (<*>) :: f (a -> b) -> f a -> f b
```

你已经对 `(<*>)` 有了一些直观理解；它允许你提取某个位于类型 `f` 上下文中的函数，并将一个参数应用于它。这正是 `Applicative` 类型类的主要优势：当所有内容都处于同一上下文中时能够进行计算。在以下示例中，函数和参数都包裹在 `Maybe` 中，`(<*>)` 允许你执行函数应用：

```
*Chapter10.TypeClasses ...> Just (+) <*> Just 2 <*> Just 3
Just 5
*Chapter10.TypeClasses ...> Just (+) <*> Just 2 <*> Nothing
Nothing
*Chapter10.TypeClasses ...> Nothing <*> Just 2 <*> Just 3
Nothing
```



# 第 10 章 构建与解析文本

正如你在第三个示例中看到的，待应用的函数和参数都可以是 `Just` 或 `Nothing`。直观来说，当没有函数可应用时，就无法返回任何结果，如前所示。

类型类中的第二个函数是 `pure`。观察其类型 `a -> f a`，你就能猜到它的作用：它将某个纯值包装到上下文 `f` 中。例如，使用 `Maybe` 时，`pure` 等价于 `Just`。因此，你可以将之前代码中的前两个示例改写如下：

```
*Chapter10.TypeClasses ...> (pure (+) <*> pure 2 <*> pure 3) :: Maybe Int
Just 5
*Chapter10.TypeClasses ...> pure (+) <*> Just 2 <*> Nothing
Nothing
```

在使用 `Applicative` 时，经常需要将某个纯函数包装起来，然后将其应用到多个参数上。为此，`(<$>)` 被创建出来，其定义非常简单：

```
(<$>) :: (a -> b) -> f a -> f b
f <$> x = pure f <*> x
```

#### Applicative 定律

正如 `Monoid`、`Functor`、`Monad` 以及许多其他类型类一样，`Applicative` 不仅规定了一些函数，还要求满足一些定律。具体定律如下：

```
pure id <*> x = x, 或 id <$> x = x
(.) <$> x <*> y <*> z = x <*> (y <*> z)
f <*> pure x = pure ($ x) <*> f
f <$> pure x = pure f <*> pure x = pure (f x)
```

前三条定律确保了 `Applicative` 能与常规函数良好协作。恒等函数在 `f` 内部仍然是恒等函数，函数组合和函数应用也体现在 `Applicative` 内部。最后一条定律表明，`pure` 计算无论是在外部执行然后提升，还是逐步提升，其结果都不会改变。

到目前为止，你已经看到 `Parser` 和 `Maybe` 都是 `Applicative` 的实例。你的老朋友 `[]` 也属于这个群体。正如[第 7 章](https://doi.org/10.1007/978-1-4842-8581-7_7)所述，列表可用于模拟非确定性，这正是其 `Applicative` 实例所做的。例如，如果你有一组可应用的函数和一组可作为参数的数据，`(<*>)` 会返回一个包含所有两两组合应用的列表。

```
*> import Data.Char
*> [("Hello, " ++), \x -> "HEY, " ++ map toUpper x] <*> ["Alex", "John", "Paul"]
["Hello, Alex","Hello, John","Hello, Paul","HEY, ALEX","HEY, JOHN","HEY, PAUL"]
```

`(<$>)` 函数对于描述以下计算非常有用：一个固定的函数可能被赋予多个不同的参数。例如，让我们为几个人创建多种问候语。

```
*> (++) <$> ["Hello, ", "Good bye, "] <*> ["Alex", "John", "Paul"]
["Hello, Alex","Hello, John","Hello, Paul","Good bye, Alex","Good bye, John","Good bye, Paul"]
```

#### Functor、Applicative 与 Monad

在前一节使用 `(<$>)` 的过程中，有一些有趣的现象。`(<$>)` 的签名与 `Functor` 的 `fmap` 相同。

```
(<$>) :: Applicative f => (a -> b) -> f a -> f b
fmap  :: Functor f     => (a -> b) -> f a -> f b
```

此外，`(<*>)` 与 `Monad` 中的 `(=<<)` 函数（即 `(>>=)` 的反转参数版本）也很相似。

```
(<*>) :: Applicative f => f (a -> b) -> f a -> f b
(=<<) :: Monad f       => (a -> f b) -> f a -> f b
```

确实，你已经看到 `Maybe` 和 `[]` 都是单子，同时也是 `Applicative` 的实例。在本节中，我将阐明这些重要类型类之间的关系。

首先，`Applicative` 类型类要求每个 `Applicative` 也必须是一个 `Functor`。此外，前一个类型类的定律暗示了 `fmap` 的定义必须与 `(<$>)` 完全一致。然而，正如在解析器上下文中讨论的那样，`Applicative` 比 `Functor` 更强大。这是因为使用 `Functor`，你只能将只有一个参数的函数移动到适当的上下文中。如果你想应用一个带有两个参数的函数 `f`，那么应用一次 `fmap` 来消除一个参数，会得到以下类型：

```
fmap   :: (a -> b -> c) -> f a -> f (b -> c)
fmap f :: f a -> f (b -> c)
fmap f x :: f (b -> c)
```



# 构建与解析文本

仅凭`Functor`能做得很有限，因为它无法获取`f`上下文中的函数。但如果`f`是`Applicative`，你就可以使用`(<*>)`来持续提供参数。从`Functor`到`Applicative`的扩展赋予了你使用任意数量参数函数的能力。

`Monad`和`Applicative`类型类之间也存在直接关联。简而言之，每个`Monad`同时也是`Applicative`，这意味着迄今为止介绍的所有单子也都可以使用`Applicative`接口。你可以通过回忆第[7 章](https://doi.org/10.1007/978-1-4842-8581-7_7)中引入的函数`ap`来验证这一点，该函数用于将`liftM`泛化为任意数量的参数。

```
ap :: Monad m => m (a -> b) -> m a -> m b
```

这与`Applicative`中`(<*>)`的签名完全一致，且作用相同。第 7 章还讨论了如何将`liftMn f x1 ... xn`转换为下面更具扩展性的版本：

```
return f `ap` x1 `ap` ... `ap` xn
```

这与你在用`pure`和`(<*>)`定义`(<$>)`时使用的模式相同。具体来说，它表明如果某个类型是`Monad`的实例，你可以通过将其`Applicative`实例中的`pure`函数设为与`return`相等来定义该函数。

当然，由于`Applicative`和`Monad`并不等价，且`Applicative`在类层次结构中处于更高位置，因此必然存在某些用`Monad`可以而仅用`Applicative`无法完成的操作。答案在于审视本章前面介绍的`(<*>)`和`(=<<)`的不同签名。差异显而易见：`(<*>)`的第一个参数必须是`f (a -> b)`类型，而`(=<<)`的第一个参数类型则是`a -> f b`。

这意味着，使用单子作为函数的参数可以改变下一步要执行的函数（因为你返回了`f b`），而在`Applicative`中，函数的参数仅影响当前步骤的执行，但不影响后续步骤。为了说明这一点，考虑以下情况：你想使用一个函数，该函数根据第一个参数是否为`1`，来决定是对数字加一还是翻倍：

```
\x -> if x == 1 then Just (+ 1) else Just (* 2)
```

如果你使用`(<*>)`应用一个参数，会得到以下类型：

```
(\x -> if x == 1 then pure (+ 1) else pure (* 2)) <$> Just 1
:: (Num a) => Maybe (Maybe (a -> a))
```

此时，`Applicative`类型类就无能为力了：你无法通过`(<$>)`或`(<*>)`来解开`Maybe`的两层包装。然而，第 7 章介绍的单子上的`join`函数恰好具有你需要的签名：`Monad m => m (m a) -> m a`。因此，如果你使用单子，就可以将这两层“融合”为一层并继续执行。

这并不一定意味着单子接口总是优于`Applicative`接口。事实上，使用单子时，你可以通过运行时计算的值来影响执行流程，这使得分析内部运行机制变得更加困难。但在解析库中，你希望检查计算的结构，这样就能应用许多优化措施，使解析过程更加高效。因此，`attoparsec`选择了`Applicative`接口。

### 编写更易读的单子代码

在本章和第 7 章中，你看到了许多在`Functor`、`Applicative`和`Monad`中表达相同概念的不同方式。

```
fmap f x = f <$> x = do y <- x; return (f x) = liftM f x
f <$> x <*> y = return f `ap` x `ap` y
pure x = return x
```

这些等式可以帮助你编写更易读的代码，尤其是在使用单子时。例如，考虑以下代码：

```
do name <- getLine
   let upperName = map toUpper name
   putStrLn upperName
```



在之前的章节中，我主张使用`fmap`移除中间的`let`步骤，但通过`(<$>)`可以写得更接近常规函数应用。

```haskell
do upperName <- map toUpper <$> getLine
   putStrLn upperName
```

或者，使用`Monad`函数甚至可以更简短：

```haskell
putStrLn =<< (map toUpper <$> getLine)
```

在编写代码时，找到平衡可读性和简洁性的最佳方式始终很重要。

**可选**

我已经讨论过`(<$>)`和`(<*>)`函数，但在使用解析器时，您看到了另一个重要的函数：`(<|>)`。它属于`Alternative`类型类，其定义如下所示：

```haskell
class Applicative f => Alternative f where
    empty :: f a
    (<|>) :: f a -> f a -> f a
    some :: f a -> f [a]
    some v = (:) <$> v <*> many v
    many :: f a -> f [a]
    many v = some v <|> pure []
```

如您所见，`Alternative`类型类与`MonadPlus`非常相似。它通过`empty`提供了失败的可能性，通过`(<|>)`提供了选择，这与`mempty`和`mplus`的工作方式类似。例如，您可以使用它来返回多个`Maybe`可能性之一，即第一个是`Just`的值。

```haskell
*Chapter10.TypeClasses> import Control.Applicative
*Chapter10.TypeClasses Control.Applicative> Nothing <|> Just 2 <|> Just 3
Just 2
```

**注意**：事实上，任何是`MonadPlus`的类型既是`Monad`也是`Alternative`。

## 第 10 章 构建和解析文本

`some`和`many`函数旨在用于解析器类似的环境中。

如果您有一个计算`v`，它持有或返回类型`t`的元素，您可以使用`many`和`some`重复运行它，并得到一个类型`t`的元素列表。不同之处在于，使用`many`您可能会得到一个空列表，而`some`强制要求至少返回一个元素。这些函数在解析器之外很少使用，因为在许多情况下，递归定义不允许它们终止。

**可遍历**

现在介绍了许多新的类型类，是时候看看最后一个“结构性”类型类了，容器和上下文是其示例。它的名字是`Traversable`，定义如下：

```haskell
class (Functor t, Foldable t) => Traversable t where
    traverse :: Applicative f => (a -> f b) -> t a -> f (t b)
    traverse f = sequenceA . fmap f
    sequenceA :: Applicative f => t (f a) -> f (t a)
    sequenceA = traverse id
    mapM :: Monad m => (a -> m b) -> t a -> m (t b)
    mapM f = unwrapMonad . traverse (WrapMonad . f)
    sequence :: Monad m => t (m a) -> m (t a)
    sequence = mapM id
```

这看起来有点吓人，所以我们先做一些简化。如果您仔细观察，`Traversable`类型类定义了两组函数：一组用于`Applicative`（包含`traverse`和`sequenceA`），另一组用于`Monad`（包含`mapM`和`sequence`），除了类型类约束外，它们的签名是相同的。因此，您只需要学习其中一组即可。

`[]`是`Traversable`的一个例子。对于这种情况，`sequence`和`sequenceA`的类型如下：

```haskell
sequenceA :: Applicative f => [f a] -> f [a]
sequence :: Monad m => [m a] -> m [a]
```

这些函数告诉您如何从类型`f a`的计算列表转换为一个内部包含列表的单一计算。假设您想让`f`或`m`等于`Maybe`，它既是`Applicative`又是`Monad`。那么该情况下的具体类型如下：

```haskell
sequenceA, sequence :: [Maybe a] -> Maybe [a]
```

如果您将`Maybe`视为具有某种效果，那么`sequence`和`sequenceA`所做的就是将所有这些效果“移出列表”。由于`Maybe`带来的效果是失败的可能性，您可以预期运行这些函数中的任何一个只有在列表中的每个元素都是`Just`时才会成功；否则，它需要将失败“移出列表”，这只能通过整体返回`Nothing`来实现。您可以在解释器中验证这一点确实是如此。

```haskell
*Chapter10.TypeClasses> import Data.Traversable
*Chapter10.TypeClasses Data.Traversable> sequenceA [Just 2, Just 3, Just 4]
Just [2,3,4]
```



*第十章·类型类 Data.Traversable* > `sequenceA [Just 2, Nothing, Just 4]`  
`Nothing`

`Control.Monad` 中的 `sequence` 函数（仅用于列表）有一个更具体的版本，早在[第 7 章](https://doi.org/10.1007/978-1-4842-8581-7_7)就曾用于同一目的：执行单子值列表中的所有动作，并返回这些动作的结果。

`sequence` 和 `sequenceA` 函数也常被描述为“交换两个函子”。观察它们的类型，你会发现你从 `t (f a)` 开始，最终得到 `f (t a)`。`t` 和 `f` 的顺序被颠倒了；这正是*交换*的含义。此外，由于 `t` 是 `Traversable`，它应当是一个 `Functor`；而由于 `f` 是 `Applicative`，它也必须是一个 `Functor`。这意味着有些结构（如列表和 `Maybe`）能够以常规方式“进入”每一种可能的效应内部。

让我们看看另一组函数：`traverse` 和 `mapM`。此时，回忆一下 `Control.Monad` 中 `mapM` 函数的用法可能会对你有所帮助。通常，看待这些函数的方式是将其视为“带有额外效应的 `fmap`”。第一个参数是一个函数，它返回某个值，并在过程中附带一些额外的计算效应。该函数被应用于 `Traversable` 值中包含的每一个元素，所有效应被合并并提取到返回结构的外部。

## 第十章 构建与解析文本

现在，让我们再次审视 `Traversable t` 为 `[]` 且 `Applicative f` 为 `Maybe` 的特例。`traverse` 和 `mapM` 的具体签名如下：

`traverse, mapM :: (a -> Maybe b) -> [a] -> Maybe [b]`

在此情况下，第一个参数被应用于列表中的每一个元素。然而，由于最终需要返回一个 `Maybe` 值，你唯一能做的就是在第一个参数的每次调用都返回 `Just` 时，才返回 `Just`。

所有这些函数的一个重要特征是，它们会尊重所操作的 `Traversable` 的结构。例如，如果 `traverse` 应用于一个包含五个元素的列表，那么结果列表也将包含五个元素，外加任何额外效应。这一点很重要，因为它意味着这些函数只能改变包含的值，而不能改变它们遵循的模式。这使得它更接近于 `fmap`，并且衍生出多种应用场景。例如，在[第 6 章](https://doi.org/10.1007/978-1-4842-8581-7_6)中，我提到了遍历透镜（traversed lens），它允许你进入容器内部，检索或更新其中每个元素的值。现在你可以理解这个名称背后的原因了，以及为什么 `Traversable` 正是你需要的类型类。

`Traversable` 的文档还规定，结构是从左到右遍历的。这个细节对于 `Functor`（因为不产生额外效应）或 `Foldable`（因为底层使用的幺半群是可结合的）并不重要。但在 `Traversable` 的情况下，按不同顺序执行动作可能会导致结果不同。试想 `Applicative f` 或 `Monad m` 是 `IO` 单子或 `Writer` 单子的情形。

为一个特定的容器实现 `Traversable` 看似复杂，但实际上很容易。以 `BinaryTree2` 类型为例，该类型是在[第 4 章](https://doi.org/10.1007/978-1-4842-8581-7_4)中引入的。

```
data BinaryTree2 a = Node2 a (BinaryTree2 a) (BinaryTree2 a)
                   | Leaf2
                     deriving Show
```

在练习 4-8 和 4-9 中，你被要求实现其 `Functor` 和 `Foldable` 实例。`Functor` 实例通常遵循这样的模式：将相应函数应用于结构中的每个值，然后在每个子结构上递归调用 `fmap`。`Foldable` 实例执行类似的工作，但在其间应用幺半群运算。因此，实例看起来是这样的：

```
instance Functor BinaryTree2 where
  fmap f (Node2 x l r) = Node2 (f x) (fmap f l) (fmap f r)
  fmap _ Leaf2 = Leaf2

instance Foldable BinaryTree2 where
```



```haskell
foldMap f (Node2 x l r) = (f x) <> (foldMap f l) <> (foldMap f r)
foldMap _ Leaf2 = mempty
```

编写 `Traversable` 实例的最佳途径是通过 `traverse`，它自身构成了最小完整定义。`traverse` 函数之前被介绍为“带效果的 `fmap`”。你唯一需要做的就是遵循与 `fmap` 相同的结构，但要确保沿途使用了 `Applicative`。

```haskell
instance Traversable BinaryTree2 where
  traverse f (Node2 x l r) = Node2 <$> f x
                              <*> traverse f l
                              <*> traverse f r
  traverse _ Leaf2 = pure Leaf2
```

由于这些实例始终遵循相同的结构，GHC 能够自动推导它们。你只需在源文件中启用一系列扩展即可做到这一点。

```haskell
{-# LANGUAGE DeriveFunctor, DeriveFoldable, DeriveTraversable #-}
```

然后修改 `BinaryTree2` 定义中的 deriving 部分。

```haskell
deriving (Show, Functor, Foldable, Traversable)
```

**不要过度设计：直接使用 JSON**

本章的重点是构建和解析文本，这通常是繁琐且容易出错的工作。每次想要添加一些新数据时，都必须同时修改两个部分并保持它们同步，以便构建器生成的输出能够被解析器消费。

相反，如果能使用一个库来帮助以文本方式交换信息，那就太好了。如果可能的话，最好使用一种在许多语言和平台上通用的格式，因为未来工具之间的互操作可能是一个需求。JSON 格式提供了所有这些特性。它在语言和平台之间几乎拥有通用支持，并且使用简单的文本表示，使得人和计算机都能轻松处理。此外，JSON 是 Web 上数据交换的*事实标准*，因此使用它打开了用 Haskell 创建 Web 应用程序的大门。

一个 `Client` 可以用 JSON 表示为以下形式：

```json
{ "type": "company", "id": 1, "name": "Black Hole Inc."
, "person": { "first": "John", "last": "Smith" }, "duty": "Traveller" }
```

在这个简短的示例中，你可以看到几乎所有构建 JSON 值的方式。首先，你有基本类型，例如数字、布尔值和字符串，它们用字面量表示。从这些基本值，你可以构建数组（此处未显示，但使用与 Haskell 列表相同的语法编写）或对象（即键值映射）。此外，还有特殊的 `null` 值。在这个例子中，完整值是一个包含四个键值的对象，其中 `person` 键包含一个嵌套对象。

好消息是，Haskell 社区已经提出了一种简单而高效的库来读写 JSON 值。它的名字是 `aeson`，其用法围绕着一个小的数据类型展开。

```haskell
data Value = Object Object
           | Array Array
           | String Text
           | Number Number
           | Bool Bool
           | Null
```

如之前所述，每个构造器对应一种可以在 JSON 中找到的值类型。

让我们从编写用于转换 JSON 表示和 `Client` 值的函数开始。将数据转换为 JSON 值的大部分工作涉及将数据包裹在相应的构造器中。在创建 `Object` 的情况下，最简单的方法是通过 `object` 函数，该函数接受一个由键值对组成的列表作为参数。每个键值对被定义为 `key .= value`。转换到 JSON 的代码如下所示：

```haskell
{-# LANGUAGE OverloadedStrings #-}

import Data.Aeson
import Data.Text

clientToJSON :: Client Integer -> Value
clientToJSON (GovOrg i n) =
  object [ "type" .= String "govorg"
         , "id" .= Number (fromInteger i)
         , "name" .= String (pack n) ]

clientToJSON (Company i n p d) =
  object [ "type" .= String "company"
         , "id" .= Number (fromInteger i)
         , "name" .= String (pack n)
         , "person" .= personToJSON p
         , "duty" .= String (pack d) ]

clientToJSON (Individual i p) =
  object [ "type" .= String "individual"
         , "id" .= Number (fromInteger i)
         , "person" .= personToJSON p ]

personToJSON :: Person -> Value
```



# 排版后的内容

```haskell
personToJSON (Person f l) = object [ "first" .= String (pack f)
                                   , "last"  .= String (pack l) ]
```

如果现在想从 JSON 值重新创建 `Person`，你需要检查每个键是否存在。可以通过 `aeson` 的 `Value` 所使用的 `KeyMap` 函数（类似于 `Map` 中的那些函数）来完成此操作。

> 2 该模块是在 `aeson` 2.0 中引入的；在此之前，使用的是来自 `unordered-containers` 的常规 `HashMap`。在撰写本文时，Haskell 生态系统仍处于从旧版 aeson 1.5 迁移的过程中。

```haskell
import qualified Data.Aeson.KeyMap as M

jsonToPerson :: Value -> Maybe Person
jsonToPerson (Object o) = do
  String f <- M.lookup "first" o
  String l <- M.lookup "last"  o
  return $ Person (unpack f) (unpack l)
jsonToPerson _ = Nothing
```

访问 JSON 值中的字段有多种方法。正如你在第 6 章中所见，透镜（lenses）对于在对象内部进行此类导航非常有用。`microlens-aeson` 包提供了一组函数，旨在简化使用 `aeson` 的 `Value` 进行开发。在这个特定例子中，你可以使用 `key`，它提供了对对象中具名字段的访问。由于该键可能不存在，你不使用 `(^.)`，而是使用其对应物 `(^?)`，它可能返回 `Nothing`。之前的代码可以重写如下：

```haskell
import Lens.Micro ((^?))
import Lens.Micro.Aeson

jsonToPerson :: Value -> Maybe Person
jsonToPerson j = do
  String f <- j ^? key "first"
  String l <- j ^? key "last"
  return $ Person (unpack f) (unpack l)
```

`Lens.Micro.Aeson` 模块中另一个有趣的成员是 `nth`，给定一个索引，如果所考虑的 JSON 值是数组，它会获取该位置的元素。对于其余的原始 JSON 类型，`microlens-aeson` 提供了组合子 `_Number`（及其两个变体 `_Double` 和 `_Integer`，用于自动转换为特定的数值类型）、`_String` 和 `_Bool`。

无论如何，直接匹配 `Value` 并不是在 `aeson` 中从 JSON 解码信息的推荐方式。相反，你应该使用 **JSON 解析器**。该 `Parser` 的接口与 `attoparsec` 中的类似；特别是，它也使用 `Applicative` 函数。主要区别在于解析器的基本构建块集。在 `aeson` 中，你使用 `(.:)`，它根据给定的键提取一个值。从 JSON 转换为 `Person` 最常见的方式如下：

```haskell
import Data.Aeson.Types
import Control.Applicative

jsonToPerson :: Value -> Parser Person
jsonToPerson (Object o) = Person <$> o .: "first" <*> o .: "last"
jsonToPerson _          = Control.Applicative.empty
```

用于来回转换 JSON 的函数通常不会单独定义，而是作为 `aeson` 提供的 `ToJSON` 和 `FromJSON` 类型类的一部分。让我们将它们添加到 `Person` 类型的代码中。

```haskell
instance ToJSON Person where
  toJSON = personToJSON

instance FromJSON Person where
  parseJSON = jsonToPerson
```

使用 `ToJSON` 和 `FromJSON` 的巨大好处在于，`aeson` 为许多类型包含了大量预定义的实例。例如，一旦你为 `Person` 编写了它，你还可以序列化人员列表、包含 `Person` 的对象等等。特别是，让我们使用刚刚定义的实例来定义 `Client` 的解析器以及对应的 `ToJSON` 和 `FromJSON` 实例。请注意，`FromJSON` 允许你接受更通用类型的标识符。

```haskell
{-# LANGUAGE FlexibleInstances #-}

jsonToClient :: FromJSON i => Value -> Parser (Client i)
jsonToClient (Object o) =
  case M.lookup "type" o of
    Just (String "govorg")     -> GovOrg     <$> o .: "id" <*> o .: "name"
    Just (String "company")    -> Company    <$> o .: "id" <*> o .: "name"
                                            <*> o .: "person"
                                            <*> o .: "duty"
    Just (String "individual") -> Individual <$> o .: "id"
                                            <*> o .: "person"
    _                          -> Control.Applicative.empty
jsonToClient _ = Control.Applicative.empty

instance ToJSON (Client Integer) where
  toJSON = clientToJSON

instance FromJSON i => FromJSON (Client i) where
  parseJSON = jsonToClient
```



## 第 10 章：构建与解析文本

使用解释器，你可以看到转换为 JSON 的过程是正确的。

```
*> :{ 
*| toJSON $ Company (1 :: Integer) "Black Hole Inc." 
*| (Person "John" "Smith") "Traveller" 
*| :}
Object fromList [("name",String "Black Hole Inc.")
,("duty",String "Traveller")
,("person",Object fromList [("last",String "Smith")
,("first",String "John")])
,("id",Number 1.0),("type",String "company")]
```

要执行反向操作，你需要调用 `fromJSON`，它会使用给定的 `Value` 运行 `Parser`，并生成一个 `Result`，其结果可能为 `Success` 或 `Error`。请注意，代码使用了显式签名来告诉解释器需要使用的 `FromJSON` 实例。

```
*> :{ 
*| fromJSON $ toJSON $ 
*| Company (1 :: Integer) "Black Hole Inc." 
*| (Person "John" "Smith") "Traveller" :: Result (Client Integer)
*| :}
Success (Company { clientId = 1, clientName = "Black Hole Inc."
, person = Person {firstName = "John", lastName = "Smith"}
, duty = "Traveller" })
```

一旦你知道了如何与 aeson 的 `Value` 进行相互转换，下一步就是将那些 `Value` 转换为实际的文本表示。要生成文本，你只需要使用 `encode`，它会返回一个 `ByteString`。在从文本转换为 JSON 的情况下，你有几种选择：

- `decode` 接收一个 `ByteString`，解析文本以生成 aeson 的 `Value`，然后使用 `FromJSON` 将该 `Value` 转换为其他类型。结果被包裹在 `Maybe` 中以指示失败。
- `eitherDecode` 执行相同的任务，但在失败的情况下，错误信息会通过 `Either` 的 `Left` 构造器返回。
- 你可以分两步执行。首先，aeson 提供了 `json`，一个从 `ByteString` 到 `Value` 的 attoparsec `Parser`。然后，你可以调用 `fromJSON` 来生成最终的数值。

一个小细节是，aeson 中的编码和解码操作都基于惰性 `ByteString`。我们已经看到，其他库（如 `conduit`）使用的是严格 `ByteString`。在这些情况下，你需要执行一个转换，如下面的代码所示：

```
import Data.Conduit
import qualified Data.Conduit.Binary as B
import qualified Data.Conduit.List as L
import qualified Data.ByteString.Lazy as LB

saveClients :: FilePath -> [Client Integer] -> IO ()
saveClients fPath clients = runConduitRes $
    yield (toJSON clients) .| L.map (LB.toStrict . encode)
    .| B.sinkFile fPath
```

练习 10-3 要求你使用 JSON 将产品和购买信息保存到文件中。

### 练习 10-3：产品和购买的 JSON 表示

为练习 10-1 中引入的 `Product` 和 `Purchase` 数据类型编写 `ToJSON` 和 `FromJSON` 实例。然后，使用 aeson 和 conduit 创建一个应用程序，读取以 JSON 形式表示的 `Product` 列表，并显示平均价格。

`ToJSON` 和 `FromJSON` 实例总是遵循相同的模式：`ToJSON` 将构造器的每个字段写入 JSON 的键值对中，如果数据类型有多个构造器，则额外添加一个用于识别构造器的字段（例如 `Client` 示例中的 `type`）。`FromJSON` 则只是尝试读取每个这样的键。Haskell 会尽可能地避免样板代码，而这正是一个典型的例子。如果你不需要任何特殊行为，aeson 可以为你编写这些实例。

为此，你需要在 GHC 中启用 `DeriveGeneric` 扩展，并将 `Generic` 添加到 `deriving` 子句的实例列表中，正如我们在上一章中为 Binary 和 CSV 所做的那样。一个 `Generic` 实例包含了数据类型中构造器和字段的信息。然后，你只需要编写 `ToJSON` 和 `FromJSON` 的空实例，利用 `Generic` 信息，aeson 会完成其余工作。以下是 `Client` 版本的代码：

```
{-# LANGUAGE DeriveGeneric #-}

import GHC.Generics

data Client i = ... deriving (Show, Generic)
data Person = ... deriving (Show, Read, Generic)

instance ToJSON i => ToJSON (Client i)
instance FromJSON i => FromJSON (Client i)
instance ToJSON Person
instance FromJSON Person
```

这些自动派生的实例将使用构造器中声明的字段名称作为键。因此，它只适用于使用记录语法声明数据类型的情况。如果你的类型有多个构造器，用于区分它们的键被称为 `tag`。

### 解析命令行参数

每当你遇到某种涉及解析的操作时，你很可能会发现一个 `Applicative` 接口与之对应。除了通过 aeson 进行 JSON 解码之外，另一个有用的包是 `optparse-applicative`，它有助于描述和组织应用程序的命令行参数集。

例如，下面展示了如何定义用于一个预期接受两个参数的应用程序的参数：一个包含客户列表的文件名，以及另一个指定信息是否以 JSON 格式保存的参数。

```
import Options.Applicative

data Args = Args String Bool -- 保存参数的数据类型

args :: Parser Args -- 读取参数
args = Args <$> strOption (long "file" <> help "要加载的客户数据库")
        <*> switch (long "json" <> help "数据库是否使用 JSON")

argsInfo :: ParserInfo Args -- 定义参数及帮助文本
argsInfo = info args fullDesc

main :: IO ()
main = do Args fPath json <- execParser argsInfo
          ...
```

`Applicative` 的巨大优势在于，它为那些乍看起来不一定相关的任务提供了一个通用接口。它正被广泛使用，如今，`Applicative` 被认为是 Haskell 中像 `Functor` 和 `Monad` 一样的基础类型类。

### 总结

在本章中，你学习了如何在 Haskell 中处理各种与文本相关的情况。

-   你了解了 `String`、`ByteString` 和 `Text` 类型之间的区别，以及它们各自的用途。
-   `text` 和 `bytestring` 都提供了 `Builder` 类型，允许你高效地生成文本数据。
-   通过 `attoparsec` 包，你了解了反向操作——解析。该库使用组合子方法来生成模块化且易于阅读的解析器。
-   你了解了 `Applicative` 类型类，其能力介于 `Functor` 和 `Monad` 之间。你还学习了 `Alternative` 和 `Traversable` 类型类。
-   最后，我讨论了如何使用 `aeson` 库进行 JSON 的双向转换。

## 第 11 章：安全数据库访问

在前两章中，你了解了如何访问文件系统以持久地读取和保存信息。你已经掌握了处理自定义文件格式或树状信息表示（例如 JSON）所需的所有工具。

然而，在大多数生产系统应用程序中，你并不是直接处理文件。相反，会使用*数据库管理系统*（DBMS）来存储应用程序的信息并保证其安全。此外，大多数 DBMS 提供了诸如事务、日志记录、恢复和复制等功能，这些功能对于维护、错误防护和可扩展性非常有用。本章将为你提供一个关于 Haskell 生态系统中数据库访问多种可能性的宏观概述，特别是那些使你能够访问基于 SQL 的关系型 DBMS 的库。

在本章中，我将介绍两个特定的库：*Persistent* 和 *Esqueleto*。这些库并不绑定于任何特定的 DBMS，而是为它们提供了一个抽象层。



```markdown
你可能选择使用的`DBMS`。使用`Persistent`的主要优势在于，它允许使用用户定义的 Haskell 抽象数据类型与数据库进行交互，这些类型会自动与数据库格式相互转换，无需额外干预（类似于面向对象世界中的对象关系映射器）。这确保了在处理数据库代码时具有高度的类型安全性。`Esqueleto`是`Persistent`的配套库，专注于基于 SQL 的`DBMS`的特定功能。

### 数据库访问全景

只需访问`Hackage`网站，查看“Database”标签下列出的库的数量（撰写本文时超过 400 个），你就会发现 Haskell 拥有强大的数据库访问库生态系统。总的来说，这些库可以分为三类：

1.  Haskell 本地实现的数据库。这类库的主要例子是`acid-state`，它允许你将 Haskell 数据类型直接保存到磁盘。这种方法的主要缺点是会影响与其他系统和语言的互操作性。
2.  用于访问特定`DBMS`的库，例如`sqlite-simple`、`mysql-simple`、`pgsql-simple`（用于一些最知名的关系型数据库）或`MongoDB`。这些库对于相应`DBMS`的用户来说易于理解，但同时也与特定的系统选择绑定，使得迁移变得困难。
3.  多个`DBMS`的抽象层，它们为多个系统提供一个通用接口（通常附带每个系统的特定连接器）。每个库所涵盖的`DBMS`范围各不相同；有些只关注关系型、基于 SQL 的数据库，而其他一些则试图包含非关系型数据库。这些库的主要优势在于，可以在保持应用程序中几乎全部数据库访问代码不变的情况下，重新评估对`DBMS`的选择。这非常符合 Haskell 的可重用性哲学。

### 在多个 DBMS 之上进行抽象

在`Hackage`中，你会找到一组专注于 SQL 领域的包，这是数据库用户中最大的一类。其中，`HDBC`（Haskell 数据库连接库）和`hsql`隐藏了每个`DBMS`的具体细节，但直接暴露了 SQL 模型（表、行和列），没有进行进一步的抽象。你只需插入你想要使用的特定`DBMS`对应的包（例如`hsql-mysql`或`HDBC-postgresql`）。这为你作为开发者提供了这些系统的全部功能，允许使用预编译语句或控制事务边界。然而，在使用这些库时，你需要手动编写 SQL 语句，这通常是错误的来源，并且之后你需要将结果（使用特定的 SQL 值数据类型给出）编组到你自己的数据类型中。由于这些问题，这些包通常不直接使用，而是作为更高级库的依赖项。

**提示：** 在不同数据库系统上提供通用层的库是最值得研究的。只需学习一个，你就能访问到大量数据库。

在这个更高的层次上，你会找到`HaskellDB`。其开发者的想法是暴露 SQL 数据库所构建的抽象：关系代数。因此，你使用投影或限制等基本操作来处理，这些操作可以描述你能够向数据库提出的所有查询。此外，表的模式也嵌入在 Haskell 代码中，因此你可以保证所有查询的安全性（你不会访问不存在的列，也不会比较不同类型的列）。`HaskellDB`的主要缺点是它暴露的抽象不如 SQL 查询广为人知，因此要使用它，你必须重新学习如何表达某些概念。

### 介绍 Persistent 和 Esqueleto

`Persistent`（在`Hackage`和`Stackage`中包名为`persistent`）同时支持关系型和非关系型`DBMS`，这有助于在需要增强应用程序可扩展性时，在这两个世界之间进行过渡。

使用`Persistent`时，你仍然使用你的 Haskell 数据类型（即，你不需要从你的`Client`类型进行编组或编组到该类型），并且该库会自动生成所有的胶水代码（通过使用模板 Haskell）。这为你的数据库语句提供了真正的类型检查，从而防止了大量因此产生的应用程序错误。

如果你有面向对象编程的背景，你可能会在这个描述中认识到对象关系映射（ORM）的概念，它也负责将一个类与数据库中的特定表连接起来。然而，因为它是在一个体现纯度的函数式语言中实现的，`Persistent`不会自动保存你对存储着某一行信息的值所做的任何更改。相反，你需要显式地请求插入、更新和删除操作。

`Persistent`的一个缺点是它只支持所有允许你连接的数据库所共有的操作。由于这包括关系型和非关系型`DBMS`，因此共同的基础有时是有限的。例如，你无法轻易表达两个表的连接（在 SQL 意义上），因为像`MongoDB`这样的`DBMS`没有这个概念。为此，已经开发了一些库，它们在某个方向上扩展`Persistent`，同时限制了可应用的数据库。`Esqueleto`就是这种情况，它是一种领域特定语言，用于在 Haskell 内部使用`Persistent`模型表达 SQL 查询。

`Persistent`本身在三个领域包含了大量相关功能：以一种可与常规 Haskell 数据类型一起使用的方式描述数据库的*模式*，创建并将现有数据库的模式适配到新数据库中并添加或删除列（这称为*迁移*功能），以及对数据库中的信息执行实际操作（插入、更新、删除和查询）。

### 连接

`DBMS`是执行实际存储和从数据库检索信息的软件。工作流程非常简单：你向`DBMS`发送一条语句，它执行一些工作，然后返回一些值或操作成功的信息。但在发送语句之前，你需要知道如何建立与`DBMS`的初始连接。

如果你环顾四周，你会发现除了基本的`persistent`包之外，还有许多其他包，其名称来源于`persistent-`与`DBMS`名称的组合（例如`persistent-sqlite`）。这些包中的每一个都为特定的系统提供了一个*后端*，即与该系统通信并理解其返回结果所需的代码。

**注意：** 在`Hackage`中，还有其他以`persistent-`开头的包（例如`persistent-map`）。通常，只有那些带有“Database”标签的包才与`Persistent`相关。

每个后端都提供了两种与相应系统通信的方式：
```



通过单一连接或创建连接池（一组由不同操作复用的开放连接，用于增强资源共享能力并提升性能）。对于第一种情况，每个后端都提供 `withDBMSConn` 函数，该函数根据每个特定系统所需的参数生成连接。此连接可随后作为参数传递给 `runSqlPersistM` 函数，该函数用于执行一系列数据库操作。例如，以下是将 `Client`（包含名字、姓氏、地址、国家和年龄）插入保存在 `example.db` 文件中的 SQLite 数据库所需的代码。请注意，此时代码无法编译，因为你尚未提供数据库中实体的定义。

你将在后续页面中学习如何实现这一点。

```haskell
{-# LANGUAGE OverloadedStrings, TypeApplications #-}

import Database.Persist.Sqlite -- 来自 persistent-sqlite
import Control.Monad.Logger -- 来自 monad-logger

exampleConn = runNoLoggingT $
  withSqliteConn @(NoLoggingT IO) "example.db" $ \conn ->
    liftIO $ flip runSqlPersistM conn $ do
      spain <- insert $ Country "Spain"
      _client1 <- insert $ Client "Alejandro" "Serrano" "Home Town, 1" spain 30
      return ()
```

上述代码使用了一些高级 GHC 扩展。首先，`withSqliteConn` 函数需要一个包含数据库路径的 `Text` 值。因此，我使用了 `OverloadedStrings` GHC 扩展，以便在代码中使用字符串字面量语法来编写该值。另一个扩展 `TypeApplications` 则用于指定 `withSqliteConn` 操作所在的单子。在旧版 GHC 中，你需要使用类型注解，但在新版中，可以直接通过 `@T` 语法指定类型。在此例中，我们选择了一个带有虚拟日志接口的 IO 单子包装器，即 `NoLoggingT`。该日志接口来自 persistent 重度使用的 `monad-logger` 包。

由于打开连接并在数据库中执行操作非常常见，许多后端都为这些简单场景提供了专门的 `runDBMS` 便捷函数。例如，使用 `runSqlite` 可以将前面的代码写得更简洁。这样做省去了你手动通过多个函数传递 `conn` 值的步骤，如下例所示。同时，虚拟日志接口也会被自动选择，因此你无需调用 `runNoLoggingT`。在其他所有方面，这两段代码可以互换使用。

```haskell
exampleConn = runSqlite @IO "example.db" $ do
  spain <- insert $ Country "Spain"
  _client1 <- insert $ Client "Alejandro" "Serrano" "Home Town, 1" spain 30
  return ()
```

创建连接池通常与创建单一连接一样简单。你不再使用 `withDBMSConn`，而是使用对应的 `withDBMSPool` 函数，该函数需要输入数据库的连接信息以及保持打开状态的最大连接数。然后，使用 `runSqlPersistMPool` 函数执行待处理的操作。以下是一个针对 SQLite 的相同示例，但使用了包含十个连接的连接池（在这个小示例中使用连接池意义不大；更合理的做法是在不同操作之间共享连接池）。请注意，该代码与单一连接示例的相似程度。

```haskell
examplePool = runNoLoggingT $
  withSqlitePool @(NoLoggingT IO) "example.db" 10 $ \pool ->
    liftIO $ flip runSqlPersistMPool pool $ do
      spain <- insert $ Country "Spain"
      _client1 <- insert $ Client "Alejandro" "Serrano" "Home Town, 1" spain 30
      return ()
```

不同数据库管理系统之间的连接方法差异较大。表 11-1 简要说明了每个常见系统的参数。

**表 11-1.** Persistent 后端的连接参数

| DBMS | 单一连接 | 连接池 | 参数 |
| :--- | :--- | :--- | :--- |
| SQLite | `withSqliteConn` | `withSqlitePool` | 仅需文件路径，或使用 `":memory:"` 创建临时内存数据库。 |



# 数据库连接与持久化

## 数据库连接

#### PostgreSQL

- `withPostgresqlConn`
- `withPostgreSqlPool`

连接字符串格式如下：

```
"host=h port=p user=u password=p dbname=db"
```

#### MySQL

- `withMySQLConn`
- `withMySQLPool`

值为`ConnectionInfo`类型。提供默认的`defaultConnectionInfo`值，它连接到`localhost`中的`test`数据库，其`connectHost`、`connectUser`等字段可根据需要进行修改。

#### MongoDB

- `withMongoDBConn`
- `withMongoDBPool`

需要一组不同的数据库参数，包括`host`、`port`、`authentication`和`idle time`。注意：池化版本需要额外两个参数，分别用于指定条带数量（`stripes`）和每个条带的连接数（`connections per stripe`）。

### 模式与迁移

如前所述，**Persistent**需要数据库模式的描述以确保类型安全。此外，它还需要关于此模式与用于表示数据的实际**Haskell**数据类型之间映射的信息。为了整合所有这些，**Persistent**使用相当复杂的类型来编码所有不变量和关系。在本书的当前阶段，这些类型中使用的许多技术尚未介绍。第[13 章](https://doi.org/10.1007/978-1-4842-8581-7_13)将提供所有这些信息。

好消息是，你无需关心所有这些，因为**Persistent**附带了一个名为`persistent-template`的包，它能够从单一的数据库模式描述中生成所有必要的代码（**Haskell**数据类型、某些类型类的实例、用于编组的胶水代码）。在本章的剩余部分，我假设你的项目已将`persistent`和`persistent-template`列在依赖项中，此外还包括**SQLite**后端。

**注意** `persistent-template`使用**Template Haskell**生成其所有代码。你在第[6 章](https://doi.org/10.1007/978-1-4842-8581-7_6)中初步了解了**Template Haskell**。简要提醒一下，**Template Haskell**是**GHC**的元编程工具，这意味着在编译时，一个函数可以生成新的代码或操作已有的代码。

### 描述实体

我从时光机商店的一个简单示例开始：描述一个用于存储客户信息的数据库。为简化问题，假设客户始终是个人，其信息由名字、姓氏、地址和年龄组成。以下代码定义了一个用于存储此信息的数据库实体。该定义将在后续用于与数据库中的正确表或文档进行通信。

```haskell
{-# LANGUAGE TemplateHaskell, QuasiQuotes, OverloadedStrings,
             DataKinds, TypeFamilies, EmptyDataDecls,
             MultiParamTypeClasses, FlexibleContexts, UndecidableInstances,
             GADTs, DerivingStrategies, GeneralizedNewtypeDeriving #-}

import Database.Persist.TH

mkPersist sqlSettings [persistLowerCase|
  Client
    firstName String
    lastName  String
    address   String
    age       Int
    deriving Show
|]
```

首先需要启用几个语言扩展（列在`{-# LANGUAGE #-}`编译指示中，并且会根据**Persistent**版本而变化），然后调用`mkPersist`。此函数需要生成代码的设置以及数据库的描述。在此例中，通过传递`sqlSettings`作为第一个参数，代码生成器将遵循**SQL**标准约定¹。后一个参数没有使用通常的**Haskell**语法，而是使用了*准引用*：介于`[`、`|`和`|]`之间的代码不会由**Haskell**编译器解析，而是由自定义读取器（此处为`persistLowerCase`）解析。因此，需要了解的是如何为这个准引用器表达数据库模式。

**警告** 请注意，在准引用内部，你不再编写**Haskell**代码，而是编写定制的**Persistent**语法。学习一门额外的（尽管很小）语言被一些人视为`persistent-template`库的一个缺点。

如你所见，每个要存储的实体都有一个代码块。在此例中，只有一个实体，即`Client`。然后，你可以找到构成该实体的所有字段：先是字段名，接着是类型。最后，你可以像定义任何其他**Haskell**数据类型一样包含一个`deriving`子句。这些是最基础的构造；随着本章的深入，你将看到更多内容。

**提示** 如果在准引用中的实体名称旁边写上`json`（例如`Client json`），**Persistent**将自动派生来自*aeson*包的`ToJSON`和`FromJSON`实例。这在下一章（你将学习如何使用**Haskell**创建 Web 应用）中会非常有用。

由于代码使用`persistLowerCase`作为准引用器，每个实体将映射到一个表，每个字段映射到一列，其名称由驼峰式（标识符中的每个单词以大写字母开头）转换为下划线式（标识符中的不同单词由下划线分隔）。在此示例中，数据将保存在名为`client`的表中，列名为`first_name`、`last_name`、`address`和`age`。如果你想保留驼峰式名称，则需要使用`persistUpperCase`而不是`persistLowerCase`。

除了连接数据库的胶水代码，`mkPersist`还会生成表示实体中每个字段的数据类型构造函数。这些构造函数的名称通过将实体名称与每个字段名称拼接而成，采用驼峰式。在此例中，你将获得`ClientFirstName`、`ClientLastName`等。特别地，这意味着你可以在不同实体中使用相同的字段名（例如，在个人实体和公司实体中都使用`name`字段），因为前缀会将它们区分开。这与**Haskell**的记录不同，后者不能共享字段名。

你可能已经注意到，到目前为止还没有任何关于*标识符*的描述，即没有指明表的主键。主键是唯一确定表中一行的信息，在**SQL**环境中常用。**Persistent**开发者认为标识符这个概念也很有趣，这就是为什么模式总是为每个实体定义一个隐式的`id`字段。总之，除了所有显式声明的字段外，你还有一个`ClientId`字段，表示每行的唯一标识符。

此标识符字段除了用于性能考虑外，还用于从一个实体引用另一个实体，或在一个实体中嵌入另一个实体。例如，让我们添加关于每个客户居住国家的信息。一个简单的解决方案是为国家名称添加另一个`String`字段。然而，正如数据库理论所示，这不是一个好主意，因为你会浪费大量空间来存储重复信息，更糟糕的是，当同一个国家名称书写不一致时（例如"United States" vs. "US" vs. "USA"），可能会出现问题。正确的解决方案是创建一个新的实体来存储国家信息，并在`Client`中引用它（这在数据库术语中称为*规范化*）。这正适合使用标识符字段。新的模式声明如下：

```haskell
mkPersist sqlSettings [persistLowerCase|
  Country
    name String
    deriving Show

  Client
    firstName String
    lastName  String
    address   String
    country   CountryId
    age       Int
    deriving Show
|]
```

---

<a id="fn1">¹</a> 这并不意味着你不能在非关系型数据库管理系统（DBMS）中使用此定义。这只是意味着用于表示信息的选择（例如使用整数作为主键）更适合**SQL**数据库而非其他数据库。



# 排版后的文本

通过此模式定义，上一节展示的插入操作已成为正确的 Haskell 代码。请注意，`Persistent` 为每个实体创建了对应的数据类型。可以将这种数据类型理解为一条记录，其唯一的构造函数名称与所定义的实体名称相同。因此，在示例中生成了 `Country` 和 `Client` 这两个构造函数。另需说明的是，`insert` 会返回新实体在数据库中的标识符，代码中使用该标识符来引用客户记录中的国家 `"Spain"`。

#### 标识符的特殊性

在大多数数据库中，标识符列仅仅是另一个列，其特殊之处在于它在所有行中唯一，并且通常会自动递增。然而，您已经看到 `Persistent` 以特殊方式处理这些字段。这是为什么呢？

主要原因在于，通过为每个实体的标识符设置专门的数据类型，可以避免混淆不同实体的标识符。在此示例中，`ClientId` 与 `CountryId` 将是不同的类型，因此当需要 `ClientId` 类型的值时，您无法传入 `CountryId` 类型的值。

第二个原因在于，通过隐藏标识符的具体表示细节，`Persistent` 能更好地支持不同的数据库；它可以根据最终使用的数据库管理系统选择相应的表示方式。例如，MongoDB 提供一种名为 `ObjectId` 的特殊类型，专门用于标识对象。这与 SQL 数据库采用的方式有所不同。

我已讨论了 `Persistent` 如何为每个实体生成特殊的标识符字段。然而，在其他情况下，还存在其他*唯一性约束*，即一组能唯一标识数据库中某个值的字段。由于这些字段的组合值在数据库中只能出现一次，因此数据库管理系统必须对其加以保护以防止重复。通过这种方式，数据库可以有效防止该类不正确数据的产生。

## 安全的数据库访问

此外，插入和更新操作的额外开销通常远小于保证唯一性所能带来的性能提升。

唯一性约束需在它所引用的实体内部通过赋予名称来声明，该名称必须以大写字母开头（在以下示例中，所有约束均以 `Unique` 作为前缀，但这并非强制要求），然后列出约束中包含的字段。例如，您可以认为姓氏、名字、地址和国家的组合可以唯一标识数据库中的一位客户，因此为其添加唯一性约束是合理的。此外，国家也可以由其名称唯一标识（没有两个国家共享相同的名称）。以下是实现此操作的代码，其中省略了其他一些实体和字段：

```haskell
mkPersist sqlSettings [persistLowerCase|

Country

...

UniqueCountryName name

deriving Show

Client

...

UniqueClient firstName lastName address country

deriving Show

|]
```

为了数据挖掘的目的，保存每位客户的年龄会很有帮助。然而，并非所有客户都乐意提供这一信息，因此最好将其设为可选。这对应于 SQL 中的*可为空*列概念，以及 Haskell 中包装在 `Maybe` 中的值。实际上，`Persistent` 正是使用 `Maybe` 来指示字段值是可选的。如果您想让年龄可选，请将声明从 `age Int` 改为 `age Int Maybe`。

除了年龄，记录客户性别信息也很有用。在本书开头部分，我曾讨论过在 Haskell 中使用布尔值来表示性别并非正确的选择。相反，您应该使用专门针对该任务的数据类型。这能增强类型安全性，并消除因不一致映射（`True` 表示男性还是女性？）导致的错误。

同样的论证也适用于 `Persistent`。当您需要从一组值中保存某个字段的值时，请勿使用 `Boolean` 或整数。当这组值数量庞大且会随时间变化（例如国家）时，您已经了解如何解决这个问题。对于固定的小值集合，最佳方案是在 Haskell 中使用枚举类型，并在实体的声明中使用其类型（在此示例中，创建一个 `Gender` 数据类型，并在 `Client` 实体中添加 `gender Gender` 字段声明）。唯一的障碍在于，您需要包含一些额外代码来使新数据类型对 `Persistent` 可用，并且由于 Template Haskell 的限制，必须在单独的文件中执行此操作。在这种情况下，请首先在一个新的 `Chapter11.Gender` 模块中编写以下代码：

```haskell
{-# LANGUAGE TemplateHaskell #-}

module Chapter11.Gender where

import Database.Persist.TH

data Gender = Male | Female

deriving (Show, Read, Eq)

derivePersistField "Gender"
```

关键部分是调用 `derivePersistField`。现在，在包含模式声明的文件中，导入这个新模块，并添加一行 `gender Gender Maybe`（将性别信息设为可选也是一个好选择）。现在，`Client` 值看起来像这样：

```haskell
Client "Alejandro" "Serrano" "Home Town, 1" spain (Just 25) (Just Male)
```

以上信息构成了模式语言的基础，但还有更多功能可用。因此，我强烈建议您在声明实体之前，先查阅 `Persistent` 文档[2](https://github.com/yesodweb/persistent/tree/master/docs) 或 *Yesod 之书*[3](http://www.yesodweb.com/book/persistent)。

### 创建数据库

现在来看相反的场景。假设您尝试运行与章节引言中类似的代码，向一个完全空的数据库添加一个国家和一个客户。示例如下：

```haskell
runSqlite @IO "example.db" $ do
  spain <- insert $ Country "Spain"
  client1 <- insert $ Client "Alejandro" "Serrano"
                          "Home Town, 1" spain
                          (Just 30) (Just Male)
  return ()
```

当您通过可执行文件或 GHCi 执行此代码时，将会收到类似以下的错误信息：

```
chapter11: user error (SQLite3 returned ErrorError while attempting to
perform prepare "INSERT INTO \"country\"(\"name\") VALUES(?)": no such table: country)
```

此错误的原因很简单。您已经声明了如何将实体映射到数据库，但代码中引用的那些表尚不存在。好消息是，正如我在本章引言中所述，`Persistent` 包含自动创建或调整数据库以匹配模式预期格式的功能。这个适应过程称为数据库的*迁移*。

在 `Persistent` 中执行迁移包含两个步骤。首先，您需要告诉 `Persistent` 生成将迁移数据库的代码。为此，库再次使用 Template Haskell，并且您需要再次添加模式声明。由于使用相同的模式来创建映射和迁移是很常见的，您可以使用便捷函数 `share` 将准引用代码同时传递给这两个函数。具体来说，这意味着您只需将对 `mkPersist` 的调用修改为：

```haskell
share [mkPersist sqlSettings, mkMigrate "migrateAll"] [persistLowerCase|
```

第二步是通过调用 `runMigration` 来执行迁移，其参数是传递给 `mkMigrate` 的名称。例如，您可以使用以下代码在 SQLite 数据库中生成表：

```haskell
runSqlite @IO "example.db" $ runMigration migrateAll
```



如果在两次数据库插入操作之前加入那行代码，你将看到迁移日志输出到屏幕上。该日志应该类似于以下内容。从输出中可以看到，实体中的所有字段和约束是如何自然地被转换为 SQL 世界中的表格。

```
Migrating: CREATE TABLE "country"("id" INTEGER PRIMARY KEY,"name" VARCHAR NOT NULL,CONSTRAINT "unique_country_name" UNIQUE ("name"))
Migrating: CREATE TABLE "client"("id" INTEGER PRIMARY KEY,"first_name" VARCHAR NOT NULL,"last_name" VARCHAR NOT NULL,"address" VARCHAR NOT NULL,"country" INTEGER NOT NULL REFERENCES "country","age" INTEGER NULL,"gender" VARCHAR NULL,CONSTRAINT "unique_client" UNIQUE ("first_name","last_name","address","country"))
```

需要注意的是，迁移只能添加和删除列；代码无法判断一个字段名何时被更改为另一个字段名。然而，添加新字段这一简单情况引发了一个问题：对于已经存在的那些行，应该写入什么值？解决方案是向字段添加一个新属性，即 `default`，该属性定义了在迁移情况下要写入的值。

**警告**：`default` 属性仅适用于迁移。它不会对你实际的 Haskell 代码产生任何影响，也不允许你将该字段的值保留为未定义状态。

作为示例，让我们向 `Country` 实体添加一个 `canWeSend` 字段，用于表示是否可以将时间机器及配件运送到该特定国家/地区。由于你已经创建了表并添加了一些值，迁移过程需要知道要写入该字段的值。如果你认为最佳选择是 `True`（可以运送到数据库中已有的所有国家/地区），则必须将模式定义修改如下：

```haskell
share [mkPersist sqlSettings, mkMigrate "migrateAll"] [persistLowerCase|
Country
  name String
  canWeSend Bool default=True
  UniqueCountryName name
  deriving Show
Client
  ...
|]
```

侧边栏“使用现有数据库”展示了如何处理表名和列名与实体及字段不匹配的旧数据库。然后，练习 11-1 将指导你定义在本章中用于产品的实体。

### 使用现有数据库

你已经了解了如何使用迁移来创建或调整现有数据库，使其符合 `persistent` 所期望的表模式。然而，一个相当常见的场景是访问一个已经存在的数据库。

在这些情况下，你可以指定 `sql` 属性来更改实体和字段映射到的表名。此外，你可以在实体上指定 `id` 属性，以声明表中包含标识符的列。以下是 `Country` 的示例：

```haskell
Country sql=my_country_table id=the_country_identifier
  name String
  canWeSend Bool default=True sql=send_there_is_possible
  UniqueCountryName name
  deriving Show
```

表名将是 `my_country_table`。名为 `the_country_identifier` 的列将被视为 ID 列。

### 练习 11-1：定义产品

将 `Product` 实体的定义添加到数据库中。该实体必须包含每个产品的名称和描述、价格（作为 `Double` 值）以及库存数量。

请注意，`persistent` 不允许在字段中使用 `Integer` 值。相反，你应该使用 `Int64`，它表示适合 64 位的整数值。

最后，让我们为商店中的购买添加一个简单的定义。一次购买将是一个客户、一个单一产品（客户可能订购了多个单位）以及支付的总金额的集合（这里隐含了一个假设：每次购买只包含一种产品）。在这种情况下，实体 `Purchase` 将关联一个 `Client` 和一个 `Product`，因此你需要使用它们的标识符，如下代码所示：

```haskell
share [mkPersist sqlSettings, mkMigrate "migrateAll"] [persistLowerCase|
...
Client
  ...
Product
  ...
Purchase
  client ClientId
  product ProductId
  number Int
  amount Double
  deriving Show
|]
```

### 查询

查询是你可以对数据库执行的最基本操作之一。深入了解从数据源中选择数据的各种选项，对于获得应用程序所需的性能至关重要。正如你将在本节中看到的，`Persistent` 提供了多种查询数据的方式，而 `Esqueleto` 则通过 SQL 专属运算符（如连接）进一步扩展了该功能。

**注意**：在本章的其余示例中，我将仅展示语句。如果你想执行其中任何语句，请将它们包装在 `runSqlite` 调用中（或其他数据库的对应版本），就像迁移示例中那样。代码不会显示所有签名，因为其中一些包含将在后面介绍的类型系统特性（第 [13](https://doi.org/10.1007/978-1-4842-8581-7_13) 章）。在这些情况下，GHC 会正确推断签名，因此你仍然可以复制粘贴书中的示例。

#### 通过标识符或唯一性查询

由于数据库中的每个实体都被 `Persistent` 添加了一个唯一标识符，因此查询数据库的最简单方式就是通过给定的标识符请求一个值。这可以通过 `get` 函数完成，该函数返回的值包装在 `Maybe` 中。可能会出现给定标识符没有关联值的情况。例如，你在 `Purchase` 实体中定义了 `client` 字段来存储 `ClientId`；该标识符之后可用于检索客户的所有信息。以下代码执行了该任务：

```haskell
import Database.Persist.Sql

getPurchaseClient p = get (purchaseClient p) -- 返回 Maybe Client
```

如果你有标识符但并非从之前的查询中获得，因此它被包装在适当的标识符构造函数中，你仍然可以使用该类型的 `Key` 来查找对象。尽管最好避免，但可能需要这种选项，例如，当你从 Web 应用程序的路由中获取标识符时（URL 类似于 `/clients/5`，其中 `5` 是客户标识符）。例如，根据标识符请求 `Client` 的代码如下：

```haskell
getClientById n = get $ ClientKey n
```

另一种标识值的方法之前讨论过：唯一性约束。对于每个这样的约束，`Persistent` 都会生成一个构造函数，该函数以其定义中所有字段的值作为参数。然后，你可以使用 `getBy` 函数通过该数据组合查询数据库。例如，你之前在实体 `Client` 上定义了一个 `UniqueClient` 约束，因此你可以像下面这样使用其中一个进行查询：

```haskell
getClientByInfo :: MonadIO m
               => String -> String -> String -> String
               -> SqlPersistT m (Maybe Client)
getClientByInfo fName lName addr cnName = do
  cn <- getBy $ UniqueCountryName cnName
  case cn of
    Just (Entity cId _) ->
      do cl <- getBy $ UniqueClient fName lName addr cId
         case cl of
           Just (Entity _ client) -> return $ Just client
           Nothing -> return Nothing
    Nothing -> return Nothing
```



### 格式优化后的文本

需要注意，`getBy` 的返回结果不仅包含你请求的值，而是将该值对应的标识符与值本身组合在一起，以`Entity`数据类型的形式提供。在上一个示例中，你可以看到`getBy`的两种不同用法：一种是通过国家名称查找其标识符（注意在`Entity`模式匹配中，只有标识符实际绑定到了变量上），另一种是查找具有特定个人属性且属于该国家的客户。

#### 选择多个实体

当你不仅通过标识符执行查询，还基于实体中的其他字段进行查询时，数据库的全部威力才得以释放。此外，用于提出查询的语言通常具有很强的表达能力。例如，你可以查询所有来自美国且在过去几年中至少购买了两件产品的客户，以便为那个地区的客户制定更好的营销方案。

这类查询通常不能保证只返回一个结果或没有结果，而是可能生成一组满足查询条件的值。你可以要求 Persistent 使用两种不同的方式来表示这个集合：要么作为 `conduit` 库中的 `Source`，要么作为普通列表。你也可以选择仅返回集合中的第一个值，并将其包装在 `Maybe` 中。如果查询选中的集合为空，那么你将得到 `Nothing` 作为返回值。

在另一个维度上，你可以要求 Persistent 显示查询匹配到的每个值的全部字段集（即，属于实体的所有字段），或者只返回它们的标识符。在第一种情况下，字段信息被包装在一个 `Entity` 构造器中（就像`getBy`所做的那样），该构造器既包含实体也包含其标识符。在六种可能的组合中，有五种在 Persistent 中有对应的函数，如表 11-2 所示。

**第 11 章 安全数据库访问**

***表 11-2.** Persistent 中的查询函数*

| **作为 Source** | **作为列表** | **仅返回 Maybe 中的第一个结果** |
| :--- | :--- | :--- |
| 标识符与值 | `selectSource` | `selectList` | `selectFirst` |
| 仅标识符 | `selectKeys` | `selectKeysList` | 不可用 |

表 11-2 中列出的所有函数都具有相同的参数并且使用方式相同，因此在示例中我将使用`selectList`，因为它既能简单地展示输出，又能让你对数据库中发生的事情有一个大致的了解。

两个参数中的第一个是*过滤器*列表。每个过滤器将一个或多个字段的值约束为满足指定条件。例如，你可能要求`Client`的年龄大于 18。编写这些过滤器的方式是使用 Persistent 为实体中每个字段创建的构造器之一以及一组内置运算符。例如，年龄过滤器表示为`ClientAge >=. Just 18`（你需要包含 `Just`，因为年龄是一个可选字段，所以其值被包装在 `Maybe` 中）。

除了简单的相等和排序运算符（`==.`）和（`!=.`）——注意“不等于”使用类 C 语法书写，而不是 `(/=.)`——以及（`>.`）、（`>=.`）、（`<.`）和（`<=.`）之外，Persistent 还支持一个用于检查字段值是否属于所需值集合的运算符，即（`<-.`）读作“in”以及其否定形式（`/<-.`）读作“not in”。在下面的示例中，我使用该运算符查询所有来自西班牙或德国且年龄大于 18 的客户。注意在创建实际查询之前，我需要先获取这些国家的标识符。

```
getAdultsOfSpainAndGermany :: MonadIO m => SqlPersistT m [Entity Client]
getAdultsOfSpainAndGermany = do
    es <- getBy $ UniqueCountryName "Spain"
    de <- getBy $ UniqueCountryName "Germany"
    let countries = map entityKey (catMaybes [es, de])
    selectList [ ClientCountry <-. countries, ClientAge >=. Just 18 ] []
```



如果你只想知道满足条件的客户数量，你可能会想对结果列表直接应用 `length`。然而，这样做效率并不高，因为你会从数据库中提取大量数据，然后又将其丢弃。`(/=.)` 用于更新查询，如下节所示。

之后，你应该使用 `count` 函数，它只返回满足查询条件的值的数量。下面是一个示例：

```
countAdultsOfSpainAndGermany :: MonadIO m => SqlPersistT m Int
countAdultsOfSpainAndGermany = do
  es <- getBy $ UniqueCountryName "Spain"
  de <- getBy $ UniqueCountryName "Germany"
  let countries = map entityKey (catMaybes [es, de])
  count [ ClientCountry <-. countries, ClientAge >=. Just 18 ]
```

有时，之前介绍的运算符不足以或不便于表达析取查询。在这些情况下，你可以使用“或”运算符 `(||.)` 将两个过滤器列表合并成一个查询。例如，假设你想获取来自西班牙和美国的达到法定购买酒精饮料年龄的客户。然而，这两个国家的法定年龄并不相同。在西班牙是 18 岁，而在美国是 21 岁。因此，查询必须反映这一事实：获取年龄大于 18 岁的西班牙客户或年龄大于 21 岁的美国客户，如下代码所示：

```
getAdultsOfSpainAndUS :: MonadIO m => SqlPersistT m [Entity Client]
getAdultsOfSpainAndUS = do
  Just (Entity esId _) <- getBy $ UniqueCountryName "Spain"
  Just (Entity usId _) <- getBy $ UniqueCountryName "United States of America"
  selectList ( [ ClientCountry ==. esId, ClientAge >=. Just 18 ]
               ||. [ ClientCountry ==. usId, ClientAge >=. Just 21 ] )
             []
```

我一直在默默地向 `selectList` 添加一个空列表作为第二个参数。这个列表代表查询的*选项*，它不会影响结果本身，而会影响结果的呈现方式。一个典型的选项是按一个或多个字段排序。在前面的例子中，如果你想按年龄从大到小返回客户，你需要将选项列表改为 `[ Desc ClientAge ]`。如你所见，指定排序方式是通过使用构造器 `Asc` 或 `Desc`，以及对应字段的构造器来实现的。

其他选项用于仅提取结果的一个子集。如果你将整个结果集视为一个有序列表，`OffsetBy` 允许你丢弃开头的一些元素，只返回从某个位置开始到结尾的元素；而 `LimitTo` 则将返回值的数量限制在某个数值以内，忽略超出该数量的元素。这些选项对于在 Web 应用中实现信息分页非常有用。例如，在商店中，你可能会决定以每页 10 个商品的方式展示产品。因此，第 *n* 页（从 1 开始）将展示从元素 `(n-1)*10` 开始的十个产品（`Persistent` 的结果是从零开始索引的）。获取这些产品的相应查询如下：

```
getProductsPage n -- returns [Entity Product]
  = selectList [ ] [ Asc ProductPrice, LimitTo 10, OffsetBy ((n-1)*10) ]
```

#### 使用 Esqueleto 进行 SQL 查询

仅使用 `get`、`getBy`、`selectList` 和 `count`（一个之前未介绍过的、仅返回结果数量的版本），让我们尝试获取所有购买了超过三件商品的客户所在的国家。下面的实现分几个步骤完成。它首先获取所有可能的买家，然后计算每个买家的购买次数，筛选出购买超过三次的买家，最后获取剩余的所有国家。

请注意代码相当复杂，并且对数据库进行了多次往返查询。

```
getCountriesWithBigBuyers :: MonadIO m => SqlPersistT m [Country]
getCountriesWithBigBuyers = do
  buyers <- selectKeysList [ ] [ ]
  buyersPurchases <- mapM (\b -> count [ PurchaseClient ==. b ]
                            >>= \c -> return (b,c)) buyers
```

```haskell
let buyersPurchases' = filter (\(_,c) -> c > 3) buyersPurchases

mapM (\(b,_) -> do Just cl <- get b
                   Just cn <- get $ clientCountry cl
                   return cn)
      buyersPurchases'
```

如果你熟悉关系型数据库，你可能会想到用查询中的某个特性来解决这个问题：*连接（joins）*。然而，`Persistent` 的目标是同时支持非关系型数据库，因此你无法使用连接功能。

# 第 11 章 安全数据库访问

**注意：** 说实话，`persistent` 确实支持向数据库发送原始查询。但这意味着没有了类型检查和自动编组，你就失去了使用该库的所有优势。

正如我之前介绍的，解决这个问题的方法是使用另一个库，即 `Esqueleto`。`esqueleto` 包支持编写经过类型检查的 SQL 查询。此外，它复用了 `Persistent` 中的模式定义，使其成为后者的绝佳伴侣。

与之前的情况类似，你可以用两种不同的数据结构返回结果。`select` 函数将查询到的值以列表形式展示，而 `selectSource` 则将其封装到 conduit source 中。两者都以一个 `SqlQuery` 作为参数，因此你需要专注于如何构造该类型的值。这个单一参数必须是某种 monadic 类型，所以通常在此处使用 `do` 代码块。在该 monad 内部，可以调用多个专用函数来指定查询。

首先要做的是选择要查询的实体。为此，你需要使用 `from`。在其最简单的形式中，我们提供一个表作为参数，其中包含了要查询的实体类型；但正如我们稍后将看到的，我们也可以通过提供连接来查询多种类型的实体。`from` 返回的是对数据库中实体的一个或多个引用。然后，我们可以使用 `where_`（注意末尾的 `_`，这是为了避免与 `where` 关键字冲突）在对实体字段的表达式内指定限制条件，该表达式可能包含以下内容：

-   使用 `(^.)` 访问实体的字段。
-   使用 `val` 包装的常量值，或使用 `valList` 包装的常量值列表。
-   使用 `(==.)`、`(!=.)` 以及 `Persistent` 中使用的其他运算符进行比较，注意 `(<-. )` 改名为 `in_`，`(/<-. )` 改名为 `notIn`。
-   使用 `(&&.)`（表示“与”）和 `(||.)`（表示“或”）对多个约束进行分组。请注意，这与普通的 `Persistent` 不同，因为后者没有合取运算符；列表中的过滤器集合是隐式合取的。

另一个可用的函数是 `orderBy`，它接受一个表达式列表，形式为 `asc (实体 ^. 字段)` 或 `desc (实体 ^. 字段)`，分别表示对这些字段的升序和降序排列。举一个简单的例子，让我们返回所有年龄超过 25 岁的客户，并按姓氏和名字排序。注意，由于多个名称与 `Persistent` 冲突，我们使用了带限定符的导入 `Database.Esqueleto`。但在大多数情况下，你会用后者完全替代前者，因此没有冲突。

```haskell
import Database.Esqueleto.Experimental ((^.), (?.))
import qualified Database.Esqueleto.Experimental as E

getPeopleOver25 :: MonadIO m => SqlPersistT m [Entity Client]
getPeopleOver25 =
  E.select $ do
    client <- E.from $ E.table @Client
    E.where_ $ client ^. ClientAge E.>. E.just (E.val 25)
    E.orderBy [ E.asc (client ^. ClientLastName),
                E.asc (client ^. ClientFirstName) ]
    return client
```

代码明确了 `ClientAge` 是一个 `Maybe` 值。与该字段比较的常量值必须先被 `val` 包装，然后再被 `just` 包装。

**注意：** 在撰写本文时，本章中使用的函数位于实验性模块中。不过，计划在短期内将其作为主要的 `esqueleto` 模块。

monad 的返回值可能并非所有被查询的实体；可能只有部分信息与后续步骤相关，其余的信息可以被丢弃。例如，让我们尝试获取所有来自西班牙或德国且年龄超过 25 岁的客户信息。正如你在以下代码中看到的，我选择了 `Client` 和 `Country` 作为要查询的实体，确保两个实体正确关联（`Client` 中的 `Country` 与 `Country` 标识符相同），并对国家名称和客户年龄进行限制。最后，我只返回客户信息，而不返回国家名称。

```haskell
getPeopleOver25FromSpainOrGermany
  :: MonadIO m => SqlPersistT m [Entity Client]
getPeopleOver25FromSpainOrGermany =
  E.select $ do
    client <- E.from $ E.table @Client
    country <- E.from $ E.table @Country
    E.where_ $
      (client ^. ClientAge E.>. E.just (E.val 25))
      E.&&. (country ^. CountryName `E.in_` E.valList [ "Spain", "Germany" ])
      E.&&. (client ^. ClientCountry E.==. country ^. CountryId)
    E.orderBy [ E.asc (client ^. ClientLastName)
              , E.asc (client ^. ClientFirstName) ]
    return client
```

这里，你实际上看到了一个连接示例，该连接隐式地体现在客户所在国家与代表该国家本身的实体之间的关联中。`Esqueleto` 允许你更明确地使用 `InnerJoin` 构造函数作为 `from` 的参数。然后，通过 `on` 函数，你指定实体连接的条件。前面的例子可以改写如下：

```haskell
getPeopleOver25FromSpainOrGermanyJoin
  :: MonadIO m => SqlPersistT m [Entity Client]
getPeopleOver25FromSpainOrGermanyJoin =
  E.select $ do
    client `E.:&` country <- E.from $
      E.table @Client `E.innerJoin` E.table @Country
        `E.on` \(client `E.:&` country) ->
          client ^. ClientCountry E.==. country ^. CountryId
    E.where_ $
      (client ^. ClientAge E.>. E.just (E.val 25))
      E.&&. (country ^. CountryName `E.in_` E.valList [ "Spain", "Germany" ])
    E.orderBy [ E.asc (client ^. ClientLastName)
              , E.asc (client ^. ClientFirstName) ]
    return client
```

除了内连接，`Esqueleto` 还支持外连接，这在许多情况下非常有用。

为了结束对 `Esqueleto` 的快速介绍，现在你需要学习如何像在 SQL 中一样表达 *分组（grouping）*。分组本身通过 `groupBy` 函数完成，该函数接受一个字段作为参数进行分组。然后，你可以在其他字段上使用 *聚合（aggregation）* 运算符，如 `sum_`、`min_`、`max_`、`avg_` 或 `countRows`，来对每个组的所有值执行该操作。详细解释这些操作的工作原理会花费很长时间，而这更适合交给一本关于 SQL 的书籍来完成，`Esqueleto` 正是从其概念中汲取养分。

作为分组的一个例子，让我们尝试计算每个客户在购买中花费的金额。为此，思路是按 `Client` 标识符对所有 `Purchase` 实体的信息进行分组，然后使用 `sum_` 聚合器。注意，需要左外连接来聚合那些尚未购买任何产品的客户。

```haskell
getMoneyByClient
  :: MonadIO m => SqlPersistT m [(Entity Client, E.Value (Maybe Double))]
getMoneyByClient =
  E.select $ do
    client `E.:&` purchase <- E.from $
      E.table @Client `E.leftJoin` E.table @Purchase
        `E.on` \(client `E.:&` purchase) ->
          E.just (client ^. ClientId) E.==. purchase ?. PurchaseClient
    E.groupBy (client ^. ClientId)
    let s = E.sum_ (purchase ?. PurchaseAmount)
    return (client, s)
```

`Esqueleto` 支持的语言确实富有表现力，允许你表达远超此处解释范围的查询。对于那些需要对关系型数据库执行强大查询的场景，我的建议是更详细地阅读其文档，以发现其构造的全部通用性。

### 插入、更新与删除


# 第 11 章 安全访问数据库

本章开头介绍了通过`insert`向数据库中插入新值的方法。该函数返回分配给已保存新值的标识符，当需要在其他数据库值中引用该值时非常方便。然而，在某些情况下，由于唯一性约束冲突，值可能无法插入。如果发生这种情况，建议改用`insertUnique`，它会返回一个`Maybe`值——当值无法插入时返回`Nothing`。

我提到过 Persistent 遵循纯函数式范式，因此对数据库值的所有修改必须显式声明。修改值最简单的方法是使用`replace`。该函数接受一个标识符和某个实体类型的值，并用新值替换数据库中原先与该标识符对应的已保存值。例如，确保数据库中所有名称首字母大写的简单但效率较低的方法如下：

```
import Data.Char

capitalizeNamesSlow :: MonadIO m => SqlPersistT m ()
capitalizeNamesSlow = do
  clients <- selectList [] []
  mapM_ (\(Entity ident client) ->
    let c:rest = clientFirstName client
    in replace ident
      $ client { clientFirstName = (toUpper c):rest })
    clients
```

这种方案效率较低，因为它需要将所有数据从数据库加载到程序中，再为每个客户回传所有信息。在简单场景下，同样的任务可以直接在数据库端完成，无需往返传输任何数据。当操作涉及常量赋值或仅包含值中的数值数据时，Persistent 支持进行此类原地更新。执行此操作的函数是`updateWhere`；它只需两个参数：一个过滤器列表（用于指定数据库中哪些元素将受更改影响）和一个原地更新列表。每个更新使用字段名、一个更新运算符（`=.`用于直接赋值，`+=.`、`-=`、`*=`或`/=`用于数值运算）以及作为更新参数的常量值来表示。

例如，假设决定提供 10%的折扣。但您不想对所有产品都给予如此大的折扣，因为对于昂贵产品来说，这个折扣过高。解决方案是：对价格高于 10000 的所有产品仅提供 3%折扣。以下代码以 10000 为分界线，分别应用 3%或 10%的折扣：

```
discount :: MonadIO m => SqlPersistT m ()
discount = do
  updateWhere [ ProductPrice <=. 10000 ] [ ProductPrice *=. 0.9 ]
  updateWhere [ ProductPrice >. 10000 ] [ ProductPrice *=. 0.97 ]
```

与查询类似，Persistent 无法通过单一表达式表达某些更新条件。因此，您要么使用多次查询和更新，要么借助更强大的语言（如 Esqueleto）。对于后一种情况，需要将对`select`和`from`的调用改为对`update`的调用。

该函数接受另一个函数作为参数，其类型将告知 Esqueleto 哪些实体受变更影响。要在更新块内执行查询，可以使用`subSelectUnsafe`，其工作方式类似`select`，但只允许返回单个结果。

使用`update`替代`select`时，允许在 monad 中使用一个额外的函数：`set`。该函数用于描述要在数据库中执行的更改。它首先接受要修改的值，然后接受一个原地更新列表（与 Persistent 中类似）。举个例子，假设您决定采用更优惠的折扣政策：仅对销量不佳的产品应用折扣。您将低销量定义为购买总量小于 10。可以使用以下代码一次性完成查询和更新：

```
betterDiscount :: MonadIO m => SqlPersistT m ()
betterDiscount = E.update $ \product -> do
  let totalAmount = E.subSelectUnsafe $ do
        purchase <- E.from $ E.table @Purchase
        E.where_ $ product ^. ProductId
          E.==. purchase ^. PurchaseProduct
        E.groupBy (purchase ^. PurchaseProduct)
        return $ E.sum_ (purchase ^. PurchaseAmount)
  E.where_ $ E.isNothing totalAmount
    E.||. totalAmount E.<. E.just (E.val (10 :: Double))
  E.set product [ ProductPrice E.*=. E.val 0.9 ]
```

现在进入任何数据库最棘手的部分。经过一段时间后，可能出于空间或效率原因需要删除部分已存储信息。如果知道如何通过标识符或具有唯一性约束的字段集来唯一标识要删除的值，删除操作会很简单。第一种情况可以使用`delete`函数，第二种情况则提供了`deleteBy`函数。

然而，有时需要删除满足特定条件的一组值。使用已知函数意味着先通过`selectKeysList`获取值标识符，然后使用`delete`对所有标识符进行映射操作。

但考虑到本章所学内容，您可能期望有一个函数能在不进行任何数据库与应用间数据往返的情况下完成此任务。确实存在这样的函数：它叫做`deleteWhere`（与`updateWhere`类似）。

例如，作为清理数据库的方式，您可能想删除所有库存为零的产品。假设库存永远不会出现负数，对应的 Persistent 调用如下：

```
cleanProductStock :: MonadIO m => SqlPersistT m ()
cleanProductStock = deleteWhere [ ProductInStock ==. 0 ]
```

然而，仔细思考后会发现，即使这段代码完全正确，也可能对数据库造成危险。如果客户购买了某个已无库存的产品，则该行会因为对应产品不再存在于数据库中，导致对该产品标识符的引用失效。解决此问题的一种方法是创建更好的查询，检查没有`Purchase`实体关联该产品。同样地，Persistent 本身不允许表达这类代码；您需要使用 Esqueleto 及其`delete`函数——该函数的工作方式与`update`类似，但会删除结果值。请注意以下代码中`notExists`函数如何执行关联采购的检查：

```
cleanProductStock' :: MonadIO m => SqlPersistT m ()
cleanProductStock' = E.delete $ do
  product <- E.from $ E.table @Product
  E.where_ $
    (product ^. ProductInStock E.==. E.val 0)
    E.&&. (E.notExists $ do
      purchase <- E.from $ E.table @Purchase
      E.where_ (purchase ^. PurchaseProduct
        E.==. product ^. ProductId))
```

如您所见，使用 Persistent 和 Esqueleto 对数据库值执行更新和删除操作都很容易。学习过程的核心在于理解如何为受这些操作影响的值创建良好的约束条件。这展现了使用 Haskell 等高级编程语言的优势之一：您可以简洁地表达领域概念，并专注于应用程序的规则。

### 本章小结

在本章中，您学习了 Haskell 如何允许您以类型安全的方式与数据库管理系统进行交互。



• 你了解了 Hackage 中的数据库访问库概览，重点转向了那些提供多层数据库抽象能力的库。

• 具体来说，所选择的库是 `Persistent` 和 `Esqueleto`，它们允许你访问关系型和非关系型数据库，并以**类型安全**的方式操作数据，从而降低编写非法查询的可能性，而直接使用原始数据库语句时很容易出现这类问题。

• 你学习了如何通过连接池以及不通过连接池来连接数据库。

• 你接触了用于指定数据库模式的语言，其理念是利用这些信息结合 Template Haskell 来生成大量数据类型和用于与 DBMS 通信的胶水代码，并自动迁移数据库。

• 本章大部分内容都围绕查询展开，无论是通过标识符、一组具有唯一约束的字段，还是通用的任意字段。对于那些 `Persistent` 无法满足的场景（如连接查询），引入了 `Esqueleto`。

• 最后，你阅读了如何使用这些库执行插入、更新和删除操作。

## 第 12 章

## Web 应用程序

在本书中，你一直在为这一刻做准备：你已经学会了如何保存客户和产品信息，并掌握了几种挖掘数据中有趣模式的算法。现在，是时候为客户创建一个用于购物的界面了。这些数据将成为 K-means 和 Apriori 算法的输入。

为此类应用创建界面最具有互操作性且可以说是最广泛使用的方式是编写 Web 应用程序。你的客户将期望只需在浏览器中输入网址，就能浏览产品列表、将其放入虚拟购物车，并最后完成支付。因此，本章将重点介绍如何使用 Haskell 构建 Web 应用程序。

此类应用的开发分为两部分。第一部分是后端，包括一个监听 HTTP 请求、返回并更新客户、产品和购买信息的服务器。在这部分任务中，你将重用前几章的大量知识，并学习 WAI（Haskell 中 Web 应用程序的基础技术）以及 `digestive-functors`（一个使用应用式风格处理表单的库）。

然后，重点将转向前端，即最终在客户端浏览器中运行、向后端发送正确请求的代码。通常，这部分会使用 JavaScript 编写；但正如你将看到的，如果使用 Elm 这样的语言，就可以复用大部分 Haskell 知识。这将引导我们思考如何以函数式风格管理一个有状态的图形化应用。

### Haskell Web 生态系统

Web 应用程序正成为与用户交互的标准方式。这种方法有很多好处：你无需为客户端可能访问应用的每个系统都创建不同的可执行文件（尽管你仍然需要考虑浏览器之间的互操作性问题），也无需用户下载或执行任何二进制代码。一切都在浏览器内顺畅运行。

© Alejandro Serrano Mena 2022  
A. Serrano Mena 著，《实用 Haskell》，[`doi.org/10.1007/978-1-4842-8581-7_12`](https://doi.org/10.1007/978-1-4842-8581-7_12#DOI)

如果你查看 Hackage，会发现处理 Web 应用程序的包数量在不断增加。这些包涵盖了从使用类似其他语言框架模式的传统方式，到组合应用的实验性方法（在这最后一类中，函数式响应式编程 (FRP) 库正变得流行）。

鉴于可能性众多，我将像之前介绍访问数据库管理系统一样，为你概述开发 Web 应用程序时可以使用的几个最重要的库。当然，本章不可能涵盖 Haskell 中与 Web 应用程序相关的所有内容。它将重点介绍少数几个库：后端选用的是 WAI、`blaze-html`、`Hamlet` 和 `digestive-functors`。对于前端，我将介绍一种不同于 Haskell 但基于其理念的语言：Elm。

### Web 应用程序

在其他语言生态系统中，开发 Web 应用程序通常会使用一个 *web 框架*。这样的框架通常是一个一体化的库，将所有功能集成在一起。然而，Haskell 开发者通常追求更高的模块化，Hackage 中最常见的模式是开发一套共享部分名称（例如，所有以 `yesod` 开头的包）但不相互依赖即可完全独立运行的包。这意味着你可以通过从不同项目中抽取不同组件来构建 Web 应用程序，而最终代码完全不会变得混乱。实际上，本章介绍的时光机器商店将同时使用来自不同项目的路由、模板和表单处理库。

Haskell 社区以 *Web 应用程序接口（WAI）* 的形式为所有 Web 框架奠定了基础。原则上，你可以使用任何支持此接口的服务器来运行代码（就像你可以使用许多 servlet 引擎运行 Java Web 应用程序一样）。但在实践中，生产环境仅使用 Warp 服务器。WAI 相当简单，事实上，本章我们将直接与该接口交互，而不是引入一个更大的框架。尽管如此，如果你需要用 Haskell 构建生产级 Web 应用程序，了解当前最常用的框架仍然非常有用。由于这是一个不断变化的过程，最新的 Haskell Web 框架列表（包括下面提到的框架）及其网站链接可以在 [wiki.haskell.org/Web/Frameworks](http://wiki.haskell.org/Web/Frameworks) 查询。

*Happstack* 是目前最资深的框架之一。`Happstack` 最突出的应用之一是 `clckwrks`，一个内容管理系统。其主包 `happstack-server` 提供了访问几乎所有 HTTP 请求和响应信息的能力，包括压缩、cookies 或身份验证。在此基础上，`Happstack` 用户通常会添加 `happstack-foundation` 作为依赖项，这会引入许多在 `Happstack` 环境中协同工作良好的包。通常，数据处理通过 `acid-state` 包进行，路由通过 `web-routes` 包完成，表单处理则使用 `reform`。虽然没有首选模板引擎，但文档中列出了 HSP（Haskell Server Pages）、`Heist` 和 `Hamlet`。HSP 背后的理念类似于其他模板语言，如 JavaServer Pages (JSP)：你编写想要生成的 HTML，并嵌入手写的小段 Haskell 代码作为装饰。

*Snap* 是另一个基于 WAI 构建的流行框架。Snap 的设计有两个主要特点。第一是重点为开发者提供编写模块化组件（称为 *snaplets*）的工具，以便后续组合，而不是追求单体应用。第二是使用 `Heist` 作为其模板库，它会使用纯 HTML 结合特殊标签来从应用的其他层请求信息。



# Chapter 12: Web Applications

### Compiling to JavaScript

Thus far, the frameworks I've discussed handle applications on the backend (also called the *server side*). They allow you to generate HTML pages, which are what the user will eventually see. Unfortunately, HTML itself cannot describe all the behaviors expected in dynamic web pages, so developers need to resort to JavaScript. Every modern browser contains a JavaScript interpreter that exposes a vast array of functionality to the user and allows the creation of complex applications (think of the various web pages that display interactive maps).

The problem is that you might not want to write your entire frontend (or client side) in JavaScript. JavaScript is a language that mixes imperative and prototype-oriented paradigms. Even though it incorporates some features of the functional paradigm, its syntax, and more importantly its concepts, are very different from Haskell's. Using the same language on both the backend and frontend reduces the mental effort required when working on both parts and increases the possibility of sharing code between them.

However, getting browsers to support a new language is just a fantasy. JavaScript is the language where all efforts converge. Therefore, many compilers, in addition to producing binary code, also include an option to generate JavaScript as output. You can then use your preferred programming language to write dynamic web pages while retaining the universal support JavaScript enjoys in browsers. Moreover, the speed and quality of JavaScript implementations today are quite impressive. The entire functional community is working towards this goal, and several Haskell-inspired languages can already be compiled to JavaScript.

Some projects like `GHCJS`, `WebGHC`, and `Haste` modify the GHC compiler itself to output this alternative representation. These projects have different areas of focus, ranging from allowing any application compiled by GHC to execute seamlessly in a web environment (replicating the entire runtime) to attempting to balance full compatibility with GHC and better interoperability with other JavaScript code. Unfortunately, these projects don't seem to have gained traction among Haskell practitioners, and at the time of writing, developing with them is not as straightforward as with `GHC`.

Another approach is to create a completely new language, but one that is strongly based on Haskell's syntax and concepts. There are two major projects in this area. `PureScript` is the closest language to Haskell and shares a powerful type system with it. The main difference is that code is not executed lazily but uses the most common execution model inherited from JavaScript. At the other end of the spectrum is `Elm`, which removes some of Haskell's features (like type classes) to provide a simpler language. Yet we still have higher-order functions, pattern matching, and many of Haskell's defining features. `Elm` will be the focus of our chapter on frontends.

As with the case of web frameworks, many other languages and packages support compilation to JavaScript. You can get the latest list of pointers to documentation at [wiki.haskell.org/The_JavaScript_Problem](http://wiki.haskell.org/The_JavaScript_Problem).

### RESTful Structure

Before starting to code, I will introduce some general patterns in application design based on the Representational State Transfer (REST) principles. Many of these concepts are visible in numerous other web frameworks both within and outside the Haskell world.

The core idea is that a web application provides access to a set of *resources* that can be queried or modified. In a time machine store, information about customers or products are examples of resources. Each of these resources is accessed via a unique identifier, which in a web application is the URL. For example, `/clients` could be the identifier for the list of all customers, while `/product/3` might identify information for the product whose identifier in the database is the number 3.

Since the URL is the key to understanding which data a request must query or affect, the chosen web framework should include good support for specifying URL patterns and pointing them to the correct executing code. Each of these patterns is called a *route*. For example, you could describe the route for a product as `/product/<number>`, meaning that when any URL starting with `/product/` followed by a number is found, some processing code will be executed.

For each resource, an application can have several *request methods*, each being a specific operation on the resource. For the web applications that are the focus of this chapter, the most commonly used request methods are `GET`, which retrieves a specific object or lists elements in a collection; `POST`, used to create a new element within a specific resource; `PUT`, which replaces the entire information of a resource with the new information provided by the request; and `DELETE`, which removes a resource from the system. The REST architectural style imposes several constraints on the behavior of each method (for example, `GET` should not modify the resource at all). You can read many books on this topic, so I won't delve into the details here.

Finally, for each supported combination of resource identifier and request method, the application should give a response using a standard format. When using REST over `HTTP`, this means using HTTP status codes (for example, returning a 404 error when a resource is not found) and encoding the queried information in HTML, XML, or JSON. Additionally, the consumer can specify a list of supported response types, and the server should try its best to satisfy that requirement.

### Backend with WAI

In this section, you will develop the backend for the time machine store. Due to space limitations, I will mainly focus on querying and updating product information. Support for customers and purchases is left as a good exercise to integrate much of what you have learned so far.

#### Simple Skeleton



#### 第 12 章：Web 应用程序

首先要设置一个包含可执行节的项目，该节将启动服务器，并添加 `wai`、`warp` 和 `http-types` 作为依赖项。你在前四章中已经完成了这些步骤。现在在第 12-1 节练习中重复这些步骤，为商店创建基础。请记住，本书示例下载中的 [Apress.com](http://apress.com) 目录页中包含练习解答。

### 练习 12-1：设置项目

使用 `cabal` 或 `stack` 创建一个名为 `chapter12` 的新 Cabal 包。此包应包含一个将生成 `time-machine-store` 可执行文件的节。将 `wai`、`warp` 和 `http-types` 添加为该可执行文件的依赖项。

现在你可以开始构建 Web 应用程序了。以下展示了一个简单的应用程序，无论请求如何，它都返回相同的字面内容：

```haskell
{-# LANGUAGE OverloadedStrings #-}

import Network.HTTP.Types
import Network.Wai
import Network.Wai.Handler.Warp

main :: IO ()
main = run 3000 $ \request respond ->
  respond $ responseLBS ok200 [] $
    mconcat [ "<html><body>"
            , "  <h1>Hello Practical Haskell!</h1>"
            , "</body></html>"]
```

应用程序的入口点 `main` 函数通过 `run` 函数在端口 3000 启动你的 Web 应用程序。WAI 的美妙之处在于它定义应用程序的方式如此简单且函数式：它实际上是一个接收请求作为参数的*函数*。然而，在返回响应的方式上，这种美妙之处稍显缺失：你并非直接返回函数的结果，而是需要显式地使用给定的 `respond` 函数来发送响应。HTTP 响应至少需要一个状态码（例如前面来自 `http-types` 包的 `ok200`）和一些内容。WAI 原生支持多种数据源；这里我们使用 `ByteString`，但如果你要发送某些静态资源，也可以直接使用文件路径。

**注意：** 在上面的代码块中，我们使用了 `OverloadedStrings` 扩展来将字面 `ByteStrings` 写成字符串字面量。事实上，本章中的大部分代码都使用了它，因为路由和 HTML 模板都使用了与 `String` 不同的字符串类类型。

> 在旧版本的 WAI 中，响应实际上是按照这种方式定义的，即作为函数的结果。可惜的是，这使得确定性的资源处理变得困难，因为无法明确内容发送的时间点。当前版本避免了这些问题；在调用 `respond` 函数后，你可以安全地关闭数据库句柄，因为此时你的响应已保证由 Web 服务器处理。

你可以通过在命令行构建包并调用它来检查你的 Web 应用程序是否正常工作。然后将浏览器指向 `http://localhost:3000/` 来运行应用程序，并在屏幕上显示结果。

之前的 Web 应用程序过于简单，从未检查用户的*请求*。在请求参数中包含了大量可用信息，比如*方法*（是 GET 还是 POST）以及请求的*路径*或*路由*。提取这些信息并进行模式匹配的方式，为你的 Web 应用程序带来了一种良好的声明式体验。

```haskell
main :: IO ()
main = run 3000 app

app :: Application
app request respond =
  case (parseMethod (requestMethod request), pathInfo request) of
    (Right GET, ["about"]) ->
      respond $ responseHtml ok200 $
        mconcat [ "<html><body>"
                , "  <h1>Hello Practical Haskell!</h1>"
                , "</body></html>"]
    _ ->
      respond $ responseHtml notFound404
        "<h1>Not found :(</h1>"
```

现在，我们只在 `/about` 路由返回“Hello Practical Haskell!”内容，因此对所有其他请求返回知名的 404 HTTP 状态码是一个良好的习惯。请注意，在这种情况下，Haskell 编译器中的穷举性检查如何帮助我们确保 `/about` 之外的路由也得到处理。

前一个示例中引入的另一个变化是将 Web 应用程序与请求处理逻辑分离。



## 第 12 章 Web 应用程序

**练习 12-2：重构应用程序**

将每个处理器（`/about` 的处理器以及通用的 "未找到" 处理器）提取到各自的定义中。

### 从数据库展示产品

现在让我们进入本节的主要任务：展示产品信息。

对数据的访问将通过 Persistent 库完成（因此，你应将 `persistent`、`persistent-template` 和 `persistent-sqlite` 作为依赖项包含进来），使用与第 11 章相同的模式。在示例中，我将假设数据库模式定义在 `Chapter12.Database` 模块中。

需要对 `main` 函数进行两处修改，以使应用程序能够访问数据库。首先，确保通过 Persistent 描述的模式与实际数据库模式一致。如你所知，这可以通过迁移来实现，并且迁移应该是 `main` 中首先出现的内容。

每次访问数据库时，原则上我们可以使用 `runSqlite` 建立新连接并执行操作，因为任何 WAI 应用程序都可以运行任何 `IO` 操作。然而，创建连接池的性能更高，为此我们可以使用 `resource-pool` 包提供的工具。

```haskell
import Data.Pool
import qualified Database.Persist.Sqlite as Db
import Control.Monad.Logger
import Control.Monad.Trans
import Control.Monad.IO.Class

mainDb :: IO ()
mainDb = do
  Db.runSqlite "example.db" $ Db.runMigration migrateAll
  runNoLoggingT $ Db.withSqlitePool "example.db" 10 $ \pool ->
    liftIO $ run 3000 (app pool)

app :: Pool SqlBackend -> Application
app pool request respond = ...
```

连接池的创建通过常用的 `withSqlitePool` 函数完成。请注意，我们暂时未使用该连接池，而是将其引用传递给我们的 `app` 函数。通过使用 `runSqlPersistMPool` 函数，我们可以在需要时才在连接池管理的某个连接中执行数据库操作。

回到产品部分，每个产品将通过诸如 `/product/n` 的 URL 访问，其中 *n* 是数据库管理系统为该产品分配的唯一标识符。这意味着我们的路径必须包含两个部分，第一部分是字面字符串 product。此外，我们必须确保第二部分是实际的十进制数字；`text` 包中包含一个专门的 `Data.Text.Read` 模块，用于检测简单模式，在这种情况下非常实用。

```haskell
{-# LANGUAGE RecordWildCards #-}
import qualified Data.Text.Read as Read

app :: Pool SqlBackend -> Application
app pool request respond =
  case (parseMethod (requestMethod request), pathInfo request) of
    (Right GET, ["product", productIdParam])
      | Right (productId, "") <- Read.decimal productIdParam -> do
          product <- flip runSqlPersistMPool pool $
            Db.get $ ProductKey productId
          case product of
            Just Product { .. } -> respond $ responseHtml ok200 $
              mconcat [ "<html><body>"
                      , "  <h1>Hello Practical Haskell!</h1>"
                      , "</body></html>"]
            Nothing -> respond $ responseHtml notFound404
              "<h1>Product not found :(</h1>"
    _ ->
      respond $ responseHtml notFound404
        "<h1>Not found :(</h1>"
```

其余代码是如前所述的第 11 章中通过标识符访问值并组合返回 HTML 值的直接数据库访问。代码使用了记录通配符来轻松绑定 `Product` 记录中的变量。

当找不到产品标识符时，响应状态码将设置为 404，采用与上一节中 "未找到" 路由相同的方法。



在前面的代码中，我们替您省去了通过简单字符串拼接来构建结果 HTML 页面所需的丑陋代码。当看到 Haskell 编译器能在如此多的领域中为您进行大量检查之后，您应该会问：是否有工具可以帮助编写 HTML 代码，确保关闭所有标签、利用缩进来识别文档结构等？答案是肯定的：我将向您介绍两个采用不同路径实现此功能的库。

第一个选择是 `blaze-html` 包。其理念是每个 HTML 元素都由一个函数表示，该函数的最后一个参数是一个单子（monadic）值，代表嵌套在该元素内的所有标签。这样，您可以通过编写嵌套的 `do` 代码块来在 Haskell 代码中模拟文档结构。另一个主要组合子是 `(!)`，它允许您为每个元素包含 HTML 属性。

由于 (X)HTML 标准有多个版本，`blaze-html` 提供了不同的包，用于定义每个版本中接受的标签和属性。在下面的代码中，我重写了产品处理器，使用 `blaze-html` 替代了字符串拼接。请注意，您需要调用 `toHtml` 来将字符串转换为 `blaze-html` 可消费的值，并通过 `renderHtml` 将 `blaze-html` 的值转换为 `Text`，以便作为处理器的一部分返回。

```
import qualified Text.Blaze.Html5 as H
import qualified Text.Blaze.Html5.Attributes as A
import Text.Blaze.Html.Renderer.Text (renderHtml)

app pool request respond =
  case (parseMethod (requestMethod request), pathInfo request) of
    (Right GET, ["product", productIdParam])
      ...
      case product of
        Just Product { .. } -> respond $ responseHtml ok200 $
          renderHtml $
          H.html $ do
            H.head $
              H.title "时间机器商店"
            H.body $ do
              H.h1 $ H.toHtml productName
              H.p H.! A.id "descr" $ H.toHtml productDescription
        Nothing -> ...
```

以类型安全的方式嵌入 HTML 值的第二个选择是使用名为 *Shakespeare* 的模板系统。该包的显著特点是使用准引用（quasiquotation）来提供更接近 Web 上使用的不同语法模式。这里我们将探讨的是 *Hamlet*，它能返回格式良好的 HTML。

```
{-# LANGUAGE QuasiQuotes, TemplateHaskell #-}
import Text.Hamlet

app pool request respond =
  case (parseMethod (requestMethod request), pathInfo request) of
    (Right GET, ["product", productIdParam])
      ...
      case product of
        Just Product { .. } -> respond $ responseHtml ok200 $
          renderHtml [shamlet|
<html>
  <head>
    <title>时间机器商店
  <body>
    <h1> #{productName}
    <p id=descr> #{productDescription}
|]
        Nothing -> ...
```

Hamlet 模板使用起始标签的方式与 HTML 相同。然而，缩进才是标记嵌套结构的语法元素，因此不需要结束标签，正如你在前面的示例中所见。任何时候，你都可以通过 `#{}` “转义”到 Haskell 世界，括号内表达式的结果将在该点被安全地打印出来。

在这个简单的 web 应用中，`shamlet` 函数用于解析 HTML 代码块。这是一个简单的函数，仅返回一个 `Html` 值，该值可以使用 `renderHtml`（与 `blaze-html` 中介绍的相同）进行渲染。但 Shakespeare 还提供了其他更强大的准引用器：

- `hamlet` 函数允许你使用 *类型安全 URL*。其理念是使用 ADT 定义 web 应用中所有可能的路由。每个构造器将描述一个 URL 模式及其参数集。然后，你无需手动构建 HTML 链接，只需在需要链接时指定这些构造器之一。`web-routes` 包会生成使用该特性所需的大部分样板代码。

- `ihamlet` 函数为混合体增加了*国际化*支持。你可以为模板创建通用文档结构，然后为 web 应用支持的每种语言包含不同的消息。



最后，针对这些函数，Hamlet 提供了对应的以 `File` 结尾的函数（`shamletFile`、`hamletFile`、`ihamletFile`），用于从外部文件读取模板。通过这种方式，你可以将数据的视图与服务器端的逻辑分离开来。

Hamlet 不仅包含用于变量的标签和括号，还包含针对构建 HTML 页面时常见的简单场景的控制结构。例如，以下代码使用 `$forall` 遍历数据库中的所有产品，并为每个产品在表格中写入一行：

```
app pool request respond =
  case (parseMethod (requestMethod request), pathInfo request) of
    ...
    (Right GET, ["products"]) -> do
      products <- flip runSqlPersistMPool pool $ Db.selectList [] []
      respond $ responseHtml ok200 $
        renderHtml [shamlet|
<html>
  <head>
    <title>时光机器商店
  <body>
    <h1>产品列表
    <table>
      <tr>
        <th>名称
        <th>描述
      $forall Db.Entity _ p <- products
        <tr>
          <td>#{productName p}
          <td>#{productDescription p}
|]
```

练习 12-3 要求你实现与之前为产品相同的功能，但现在你要为时光机器商店的客户实现这一功能。

**练习 12-3：查询客户信息**

新增路由 `/clients` 和 `/client/:clientId`，以 HTML 格式返回所有客户以及特定客户的信息。使用本讲中介绍的任意模板系统来生成 HTML 输出。

### 使用表单插入新产品

目前，你只掌握了编写使用 URL 信息进行响应的路由的工具。但当需要用户交互式地提供数据时，界面应当呈现一个表单，而 Web 应用程序则应将来自该表单的信息作为输入。如何以优雅且可组合的方式实现这一点，将是本节的主要话题。

在 Web 应用程序中，与表单相关的工作有很多（且乏味）：信息可能来自不同的来源（例如查询参数和 HTML 表单），你需要手动将 `Text` 转换为所需格式，并处理错误输入。相反，你应该力求在 Web 应用程序中集中描述每个表单，以便在不同处理程序之间重用（例如，你的产品表单既可以用于创建新产品，也可以用于更新现有产品的信息）。

在本 Web 应用程序中，你将用于表单处理的包名为 `digestive-functors`。该库的一个有趣特性是使用了应用函子风格，使得表单处理具有与使用 `aeson` 处理 JSON 相同的风格——这一点已在本书中讨论过。`digestive-functors` 包还将构建值所需的数据描述与验证，以及该表单的可视化方式分离开来，从而提供了一种模块化的表单处理方法。

使用该库构建的每个表单都必须构建一个特定类型的值，该值通常是你数据库模式中使用的类型之一。此外，`Form` 类型（描述页面中每个表单的类型）需要一个类型变量来描述错误将以何种格式呈现。对于该类型构造函数中的每个参数，你必须指定表单中的哪个字段将处理其值、HTML 表单中可以拥有的基本字段类型之一、空表单的初始值以及任何所需的额外验证。例如，以下是一个针对 `Country` 类型的表单，它需要一个字符串和一个布尔值，并以字符串形式显示错误。请注意，字段是使用 `string` 或 `bool` 函数指定的，而初始值则包裹在 `Maybe` 中指定。

```haskell
import Text.Digestive

countryForm :: Monad m => Form String m Country
countryForm = Country <$> "name" .: string Nothing
                     <*> "send" .: bool (Just True)
```

**注意**：`aeson` 和 `digestive-functors` 都包含一个名为 `(.:)` 的函数。请注意这一点；如果你在同一个源文件中同时使用这两个模块，则需要对至少其中一个模块进行限定。



#### 表单验证与展示

为了进一步验证，你必须将其中一个简易规范包裹在`validate`或`check`中。二者的区别在于：`validate`还可以将值解析为新的类型（可能是另一种类型），而`check`仅是一个布尔谓词，保持原值不变。这两个函数都需要额外输入一条错误消息，当值不满足要求时，该消息将提供给用户。以下代码实现了一个用于`Product`值的表单；它使用`validate`将字符串转换为数字，并使用`check`将库存中的可能商品数量限制为大于或等于 0：

```haskell
import Text.Digestive.Util

productForm :: Monad m => Form String m Product
productForm
  = Product <$> "name" .: string Nothing
            <*> "description" .: string Nothing
            <*> "price" .: validate isANumber (string Nothing)
            <*> "inStock" .: check "Must be >= 0" (>= 0)
                               (validate isANumber (string Nothing))

isANumber :: (Num a, Read a) => String -> Result String a
isANumber = maybe (Error "Not a number") Success . readMaybe
```

一旦你有了表单的描述，就该定义用户将如何*看到*它。你需要创建的代码应获取表单的*视图*（即表单定义加上每个字段的值），并返回 HTML 输出。

有一些包可以将表单与本章开头介绍的大多数模板系统集成。在本节中，我将以`blaze-html`为例，因此你需要添加`digestive-functors-blaze`作为依赖项。

**注意**：你可能需要放宽依赖求解器的约束，才能在更新的 GHC 版本中安装`digestive-functors`。你可以使用`--allow-newer`（在 Cabal 中）或将`allow-newer: true`添加到你的`stack.yaml`文件中，以使项目能够编译。在你的 Haskell 旅程中，你肯定会遇到这个问题，因为社区通常需要一段时间才能“跟上”每个新的 GHC 版本。

`Text.Digestive.Blaze.Html5`模块包含了 HTML 标准支持的所有输入类型的函数。每个函数至少接受它所引用的字段名称以及它处理的视图作为参数。除了输入控件之外，这个包还可以为输入标签和与每个字段相关的错误生成代码。以下是一个展示产品表单信息的可能方式。注意包含`inputSubmit`以创建提交按钮。

```haskell
import qualified Text.Blaze.Html5 as H -- 来自之前的示例
import Text.Digestive.Blaze.Html5

productView :: View H.Html -> H.Html
productView view = do
  form view "/new-product" $ do
    label "name" view "名称："
    inputText "name" view
    H.br
    inputTextArea Nothing Nothing "description" view
    H.br
    label "price" view "价格："
    inputText "price" view
    errorList "price" view
    label "inStock" view "库存数量："
    inputText "inStock" view
    errorList "inStock" view
    H.br
    inputSubmit "提交"
```

现在，让我们创建当 Web 应用程序的用户想要添加新产品时将显示的表单。由于没有关于该新产品的信息，你应该使用`productForm`中定义的初始数据来显示表单。这是通过使用`getForm`创建一个空视图完成的。你可以通过调用`productView`将该视图的表单集成到更大的网页中，如下代码所示：

```haskell
app pool request respond =
  case (parseMethod (requestMethod request), pathInfo request) of
    ...
    (Right GET, ["new-product"]) -> do
      view <- getForm "product" productForm
      respond $ responseHtml ok200 $ renderHtml $
        H.html $ do
          H.head $ H.title "时光机商店"
          H.body $ productView (fmap H.toHtml view)
```

**注意**：`getForm`返回一个`View String`值（因为`productForm`的定义类型为`Form String m Product`），而`productView`需要一个`View H.Html`值。你可以通过使用`fmap`在每个字段上映射`H.toHtml`来从前者转换到后者，如上代码所示。



# 格式转换背后的理念

你应该将表单中的错误从`String`类型映射为`HTML`表示。

## 第 12 章 Web 应用程序

当浏览器将表单发送回 Web 应用程序时，使用的是`POST`请求方法而不是`GET`。因此，在这种情况下，你必须读取用户发送的值，然后如果值正确则将新产品写入数据库，或者返回带有错误信息的同一表单。关键在于从`getForm`更改为`postForm`，后者不使用初始数据，而是使用来自请求的字段和值字典。除了这一变化外，该请求的代码非常简单。如果输入数据有效（`postForm`返回一个`Just`值），则连接数据库并重定向到产品页面；否则，返回相同的表单（`productView`函数将负责显示错误）。请注意，`post`函数位于一个不同的包中，即`wai-digestive-functors`，你应该将其包含为依赖项。

```
import Network.Wai.Digestive

app pool request respond =
  case (parseMethod (requestMethod request), pathInfo request) of
    ...
    (Right POST, ["new-product"]) -> do
      (view, product) <- postForm "product" productForm
                          (\_ -> bodyFormEnv undefined request)
      case product of
        Just p -> do
          ProductKey newId <- flip runSqlPersistMPool pool $ Db.insert p
          respond $ redirect $ "/product/" <> show newId
        Nothing -> respond $ responseHtml ok200 $ renderHtml $
          H.html $ do
            H.head $ H.title "Time Machine Store"
            H.body $ productView (fmap H.toHtml view)
```

本节作为使用`WAI`在`Haskell`中构建`REST` Web 应用程序的良好入门。为了巩固你脑海中的概念，你应该尝试按照练习 12-4 的建议完成后端应用程序。之后，如果你对`Haskell`中的 Web 应用程序感兴趣，可以更深入地研究`WAI`（例如，如何处理会话或 Cookies），特别是通过查阅`wai`和`wai-extra`包的文档，或者了解前面提到的任何其他框架。

## 第 12 章 Web 应用程序

### 练习 12-4 注册客户端

创建一个新的处理器，用于在`/register`路由上注册客户端。与产品的情况类似，你需要为`GET`和`POST`请求方法添加处理器。

提示：你可能希望阅读`digestive-functors`中`choice`组合器的文档，以了解如何在你的`HTML`表单中构建一个包含可能国家的下拉列表。

### 使用 Elm 的前端

本节致力于使用`Elm`为“时间机器商店”Web 应用程序创建丰富的用户前端。与上一节类似，由于篇幅限制，讨论仅限于对`Elm`生态系统的浅显介绍，以及如何使用前面描述的后端展示一些产品。

#### 在系统中安装 Elm

`Elm`网站位于[elm-lang.org](http://elm-lang.org)，在撰写本文时，其主页上有一个大型的安装按钮。在 Windows 和 Mac 上，建议使用安装程序，它还会在系统中设置正确的路径；在 Linux 上，需要手动进行此设置。

在本节中，我们将使用`Elm`的一个快速应用程序开发工具：`elm reactor`。通常，为了使用这些基于`JavaScript`的语言，你需要创建一个配套的网页，将代码编译为`JavaScript`，然后从页面中调用它。每一步都很简单，但对于一些简单的例子来说，这会带来相当大的开销。相比之下，使用`reactor`，你只需要将一个文件夹初始化为项目，然后将浏览器直接指向一个`Elm`源文件。代码就会被编译并执行，无需任何进一步配置。

正如我刚才提到的，第一步是将一个文件夹设置为项目。为此，只需在命令行中移动到该文件夹，然后运行`elm init`。应该会创建一个新的`elm.json`文件和`src`文件夹。前者描述代码所在的位置以及项目所依赖的包：



# 第 12 章 Web 应用

```json
{
    "type": "application",
    "source-directories": ["src"],
    "elm-version": "0.19.1",
    "dependencies": {
        "direct": { ... },
        "indirect": { ... }
    },
    ...
}
```

让我们从一个非常简单的 Elm 应用开始，这个应用仅用于向某人问候。该人的姓名不会变化；你只能通过在代码中设置正确的变量来更改它。然而，这个小型应用已经包含了所谓**Elm 架构**的大部分组件。

```elm
import Browser
import Html exposing (..)

main = Browser.sandbox { init = init
    , update = \_ model -> model
    , view = view }

type alias Model = { currentName : String }

init : Model
init = { currentName = "Alejandro" }

view : Model -> Html ()
view model = div [] [ text "Hello, ", text model.currentName, text "!"]
```

在解释应用如何工作之前，让我先说明如何使用`elm reactor`来运行应用。在你创建项目的终端中，运行`elm reactor`命令。

```
$ elm reactor
```

访问<http://localhost:8000>查看你的项目仪表板。

![项目仪表板截图](img/index-436_1.png)

现在打开浏览器并进入指定网站。你会看到一个文件列表。导航到存放源文件的`src`文件夹，然后点击对应你应用的文件。如果一切顺利，你应该会在屏幕上看到一句醒目的*“Hello, Alejandro!”*。否则，编译器的输出会直接显示在浏览器窗口中，这是诊断应用为何无法运行的非常有用的方式。

如图 12-1，r 所示，Elm 架构的最简版本要求我们提供三个组件：**模型**，即应用保存的数据；**更新函数**，描述模型如何响应诸如用户输入等事件进行更新；以及**视图**，指定如何将模型中的数据渲染为 HTML。而模型则由两部分定义：首先，你需要声明一个数据类型，定义应用所有可能的状态；此外，你还必须指定初始状态。

***图 12-1.** 简单 Elm 架构*

在这个例子中，模型仅仅是一个字符串。不过在代码中，我们使用了一种 Haskell 类型系统中没有的类型，即*记录*或*行*。我们的`Model`类型由一条数据构成，该数据可通过标识符`currentName`访问。如果仔细观察下面的视图函数，你会发现我们使用`model.currentName`来访问该信息。这些继承自 JavaScript 的类型提供了一种简单的方式来收集信息，无需处处使用构造函数。`init`函数指定了该字段的初始值；你可以随意在此处填入自己的名字。

`view`函数描述了如何将`Model`类型的值转换为 HTML 文档。这并不令人意外：Elm 的标记方法与之前讨论的`blaze-html`包遵循类似的思路。

通过使用`Browser.sandbox`，我们将模型的初始状态和视图组合在一起。该函数还需要一个`update`函数，但目前这个函数永远不会改变模型。不过在这里它并不重要，因为我们尚未在应用中设置任何触发事件的情境，因此`update`函数不会被调用。接下来，让我们看看应用的新版本，在这个版本中你可以更改被问候的人：

```elm
import Browser
import Html exposing (..)
import Html.Attributes exposing (..)
import Html.Events exposing (onInput, onClick)

main = Browser.sandbox { init = init, update = update, view = view }

type alias Model = { currentName : String, textboxName : String }

init : Model
init = { currentName = "Alejandro", textboxName = "Alejandro" }

type Msg = TextboxChanged String
         | MakeCurrent

update : Msg -> Model -> Model
update msg model = case msg of
    TextboxChanged nm -> { model | textboxName = nm }
```



# 排版后内容

`MakeCurrent` -> { model | currentName = model.textboxName }

## 第 12 章 Web 应用程序

`view : Model -> Html Msg`

```
view model =
    div []
        [ div [] [ text "你好，", text model.currentName, text "!"]
        , input [ placeholder "在此输入您的姓名"
                , value model.textboxName
                , onInput TextboxChanged ] []
        , button [ onClick MakeCurrent ] [ text "向我问好！" ]
        ]
```

我做的第一件事是扩展模型，使其包含当前名称和文本框中当前保存的信息。一种可能性是让问候语与文本框的值完全同步，但在这个例子中，用户必须明确点击一个“向我问好！”按钮。这样，我们就看到了一个稍微复杂一点的工作流程。

接下来要看的是`view`的定义。除了前面的一行文本，我们现在有了一个输入元素（对应文本框）和一个按钮元素。在这两种情况下，我们都为可能的事件设置了处理程序：在文本框的情况下，当文本改变时；在按钮的情况下，每当它被点击时。与许多图形界面工具包不同，这些处理程序不指定要运行的函数，而是指定要发送的消息。

这引导我们进入`Msg`类型的定义，它声明了应用程序可以处理的所有可能消息。在我们的例子中，它们与用户界面元素紧密对应，但通常情况下，它们可能描述应用程序中的任何可能事件，比如数据的变化。`update`函数负责接收每条消息，并指定它们如何影响应用程序的底层模型。在这种情况下，`TextboxChanged`消息更新了模型中对应的字段，而`MakeCurrent`消息将名称从临时存储转移到永久存储。反过来，这会导致`view`函数运行，为用户产生可见的输出。

思考 Elm 架构的正确方式就像是一个状态机。`Model`类型中的每个构造函数定义了应用程序中的一个状态，以及它可能需要的任何附加数据。消息将应用程序移动到不同的状态。除了这个核心，我们需要一种方法来将数据的变化反映到外部——这就是`view`函数的作用。这种架构是在函数式世界中定义用户界面的一种非常常见的方式，并且它已经逐渐开始在这个小众领域之外获得关注。像 React 这样的流行项目使用了非常相似的思想。

### 检索产品

由模型、更新函数和视图组成的架构，如果你的应用程序是自给自足的，即所有数据都包含在初始状态或用户输入的产物中，那么它就能很好地工作。但对于许多（甚至几乎所有）网络应用程序来说，情况并非如此：数据在应用程序开始时并不存在，而是后来通过调用远程服务器（通常是你的应用程序后端）获得的。这种行为需要对 Elm 架构进行扩展。

建模超出应用程序控制范围且可能异步的操作的核心思想是使用命令。一个命令代表我们想要向外部世界请求的任何操作——具体是什么取决于你所使用的库。一旦命令完成工作并有一个最终值，就会向应用程序发送一条消息。这条消息的处理方式与任何用户输入相同：通过调用`update`函数来执行对模型的任何必要更改，然后更新视图。

在下面的例子中，我们将要根据给定的标识符请求一个产品的信息。我们假设后端返回给我们 JSON，这是在 Elm 中最容易解析的格式。对于这两个任务，我们需要向项目中添加一些依赖项。Elm 提供了内置命令来请求它们，而不是手动修改`elm.json`文件：

```
$ elm install elm/json
```



我在你的`elm.json`文件中找到了它，但属于“间接”依赖项。

是否需要将其移至“直接”依赖项以便更通用地使用？[Y/n]：`y` 成功！

`$ elm install elm/http`

这是我的计划：

...

成功！

`gloss`库使用了相同的概念，但面向的是 Haskell 中的 2D 游戏。

## 第 12 章 Web 应用

在深入探讨应用本身之前，我们先来看看 Elm 处理 JSON 解码的方式。正如之前讨论过的，Elm 既不支持类型类，也不能通过`Generic`自动派生，因此我们需要手动编写解码器。不过，这些解码器与你之前在[第 10 章](https://doi.org/10.1007/978-1-4842-8581-7_10)中手写的`FromJSON`实例非常相似。

那个用于在对象中查找指定字段的`(.:)`函数，现在简称为`field`；而对基本类型的解码则由一组基础解码器完成，例如`string`或`int`。

```
import Json.Decode exposing (Decoder, map2, field, string)

type alias Product = { name : String, description : String }

productDecoder : Decoder Product
productDecoder = map2 Product (field "name" string)
    (field "description" string)
```

随着引入 HTTP 调用，我们的模型变得更加复杂。与问候器程序一样，我们需要一个数据来保存文本框中当前的输入内容，以便后续查询。`Model`的其余部分则描述了 HTTP 调用的状态：可能尚未发起任何请求（因为应用处于`JustStarted`状态），请求可能正在进行中（`LoadingProduct`），或者请求可能以错误或成功结束。在后一种情况下，我们还会将请求的结果保存为`Product`类型。

```
type alias Model = { productId : String, productStatus : ProductStatus }

type ProductStatus = JustStarted
                  | LoadingProduct
                  | Error
                  | ProductData Product
```

我们处理的消息集也与之前的应用相当类似。我们有来自文本框输入变化和按钮点击的消息。在此基础上，我们又增加了第三种消息，用于表示 HTTP 调用已完成，以便我们查看结果。

```
import Http

type Msg = TextboxChanged String | Load
         | ReceivedInfo (Result Http.Error Product)
```

这意味着在`update`函数中需要多处理一种情况：

```
import Browser

update : Msg -> Model -> (Model, Cmd Msg)
update msg model = case msg of
    TextboxChanged pid -> ({ model | productId = pid }, Cmd.none)
    Load -> ( { model | productStatus = LoadingProduct }
            , Http.get
                { url = "http://practical.haskell/product/" ++ model.productId
                , expect = Http.expectJson ReceivedInfo productDecoder
                } )
    ReceivedInfo result -> case result of
        Ok p -> ({ model | productStatus = ProductData p }, Cmd.none)
        Err _ -> ({ model | productStatus = Error }, Cmd.none)
```

这并非函数唯一的改动。在此架构的修订版本中，更新操作还可能触发我们之前讨论过的命令。因此，该函数返回一个元组，包含模型和需要请求的命令列表。在此例中，大多数更新操作不触发命令，用`Cmd.none`表示。

在处理`Load`消息时，我们希望发起一个 HTTP 调用，如果请求成功，则应用`productDecoder`，然后发送`ReceivedInfo`消息。`init`函数也允许在 web 应用启动时发出一些命令。

```
init : () -> (Model, Cmd Msg)
init _ = ( { productId = "", productStatus = JustStarted } , Cmd.none )
```

我们仍需将这些组件整合起来。当引入命令后，前面提到的`Browser.sandbox`就不够用了，因此我们需要改用功能更强大的`Browser.element`。

```
main = Browser.element { init = init
                       , update = update
                       , subscriptions = \_ -> Sub.none
                       , view = view
                       }
```

在上述代码中，你可以看到`Browser.element`除了需要我在本章讨论的三个组件之外，还要求提供`subscriptions`。



### 订阅与事件流

通过订阅，您可以在应用程序中获取事件的*流*，这与命令不同，命令只返回*一条*消息。订阅的典型示例是时间：您可以请求每 `n` 秒获得一次滴答信号，系统在每次等待结束后发送相应的消息。在本示例中，我们不想订阅任何内容，因此将相应字段初始化为一个始终返回 `Sub.none` 的函数，这与我们最初的风格请求不使用任何命令（通过 `Cmd.none`）的方式相同。

缺失的部分是将模型转换为 HTML 元素的 `view` 函数。

练习 12-5 要求您实现此函数。

**练习 12-5：产品的视图**

在前面的应用程序中实现缺失的 `view` 函数。请记住，您需要至少有一个文本框，其更改会触发 `TextboxChanged` 消息，以及一个按钮，在点击时引发 `Load` 消息。

### Elm 语言

Elm 是一种非常高效的语言，尽管它缺少 Haskell 的某些特性。事实上，其设计者认为，更简单的语言使得在传统上只有 JavaScript 被使用的编程领域（即 Web 应用程序）中引入函数式编程变得更加容易。

### 同源策略

如果您在本地环境中执行所有这些示例，您的网页可能完全无法工作。在这种情况下，您肯定遇到了同源策略（*same origin policy*）。该策略在所有浏览器中都有实现，它禁止一个域中的页面从其他域获取信息。因此，本地页面可能无法向我们在后端使用的 `localhost:3000` 上的 Web 应用程序发送信息。

最简单的解决方案是在代码中添加一个允许来自任何域通信的标头。这可以通过使用 `wai-cors` 包并将您的应用程序包装为 `simpleCors app` 来轻松实现。通过这种方式，您通知浏览器服务器接受来自任何地方的调用。

#### 第 12 章：Web 应用程序

话虽如此，但很明显，您不应在创建的每个 Web 应用程序中都添加该标头，因为您可能会向其他域暴露信息。最佳解决方案是将后端和前端放在同一个域中。或者，您可以通过定义之前提到的包中的 `CorsResourcePolicy` 来包含一个受限制的允许客户端列表。

**总结**

本章是对 Haskell 中 Web 应用程序构建的介绍。

- 您学习了 Haskell 生态系统为 Web 应用程序所需的每个功能提供的众多库：路由、模板、表单处理等。
- 本章重点介绍了按照 *REST* 架构风格并使用 WAI 包开发的“时间机器商店”。
- 讨论了两种*模板系统*：`blaze-html`（提供了一组用于组合 HTML 文档的组合子）和 `Hamlet`（使用准引号将标记语言嵌入 Haskell 代码中）。
- 关于用户输入处理，您学习了 `digestive-functors` 库。
- 最后，介绍了 Elm，作为一种使用受 Haskell 启发的语言来编写丰富前端网页的方式，并演示了一个获取远程信息的小例子。

## 第 13 章：用于描述优惠的强类型

您已经完成了本书中的两个主要任务：实现一些用于分析客户及其购买行为的数据挖掘算法，以及研究将购买信息保存在持久化容器中的几种方法。本章是最后一个任务的起点：创建一个用于表达在“时间机器商店”中应用的优惠的*领域特定语言*（DSL）。您将提供一组组合子来创建这些优惠，这些从基本的优惠开始。

并非所有能用这种语言表达的优惠都是有效的。有趣的是，您可以使用类型系统来帮助避免许多错误的优惠，本章将教您实现这一目标所需的特性。

我将首先向您介绍*广义代数数据类型*（GADT），这是一种为数据类型创建更具体构造函数的方法。然后，您将看到如何使用不同的技术编码其他不变量。特别是，本章将讨论*函数依赖*（FD）、*类型族*（TF）以及*单例类型*。

阅读完本章后，您将对完整的 Haskell 类型系统有透彻的理解。您将能够理解使用这里描述的高级特性的代码，并且能够在自己的代码中使用它们。

### 领域特定语言

*领域特定语言*（DSL）通常指的是一种不旨在表达任何计算机程序，而是表达关于某个*特定*问题领域的数据或计算的语言。例如，SQL 可以被视为用于表达数据库查询的 DSL。

Haskell 不是 DSL，而是一种通用语言，因为它不绑定到任何特定的应用程序领域。

© Alejandro Serrano Mena 2022
A. Serrano Mena, *Practical Haskell*, [`doi.org/10.1007/978-1-4842-8581-7_13`](https://doi.org/10.1007/978-1-4842-8581-7_13)

DSL 的存在在计算机科学中并不新鲜。您使用的许多程序的核心都包含一个或多个 DSL。例如，CSS 是用于表达标记元素呈现属性的 DSL，正则表达式是用于表达字符串模式的 DSL，硬件设计人员使用特定语言设计电路，等等。

重申一下，DSL 的目的不是表达任何领域，而是一个特定的领域。这意味着 DSL 与您想要表达的内容紧密相连，允许您使用该领域所需的精确抽象来传达这些概念。

这带来了两个优势：

- 您不再需要开发人员在程序中编写业务规则。如果您的 DSL 真的使用针对目标领域的常见抽象来表达规则，那么该领域的专家可以自己编写规则。这减少了领域专家和程序员之间的隔阂。
- 您只需要实现一个通常很小的核心 DSL，然后使用新的抽象来构建系统的其余部分。这使得程序更易于编写、理解和维护，因为领域的抽象不会分散在不同的组件之间。

这些优势在软件工程过程中非常重要。因此，DSL 的概念变得越来越重要，许多问题现在都通过针对特定领域的自定义语言来解决。事实上，许多工具都致力于设计 DSL，而本章将论证 Haskell 是该领域中最好的工具之一。

### 在 Haskell 中嵌入您的语言

您设计的任何 DSL 最终都将集成到一个更大的应用程序中。该更大的应用程序将使用像 Haskell 这样的通用语言编写。因此，考虑 DSL 与另一种通常称为*宿主*语言结合的方式非常重要。

一种可能性是使 DSL 完全独立于宿主语言。在这种情况下，您需要为这种语言开发一整套工具。至少，您需要为该语言编写一个解析器。因此，您在设计中获得了很大的自由度，但实现起来需要付出很多努力。这种集成语言的方式，称为*外部*或*独立* DSL，当 DSL 构成应用程序的核心，并且您想提供额外工具（如调试器和 IDE 集成）时非常有用。可以将 HTML 视为此类 DSL 的完美示例。



相比之下，你也可以开发一种*嵌入式*或*内部*DSL，它利用宿主语言的部分结构来表达你的领域语言。这种方法的主要优势在于，你无需编写大量工具，并且宿主语言能帮助你在设计 DSL 时避免额外遍历来检测 DSL 中的非法值。此外，你不需要一次只使用一种 DSL；你可以将多个 DSL 嵌入到同一个应用程序中。其主要缺点是受限于宿主语言，特别是当发生错误时，DSL 的内部细节可能会暴露出来。Haskell 具备多项特性，使其成为嵌入式 DSL 的优秀宿主语言：

- 其强大的类型系统允许你表达 DSL 中有效值必须满足的不变式。这意味着 Haskell 提供的额外安全性也扩展到了你的语言中。
- Haskell 语法简洁，不会在你的 DSL 中引入过多奇怪的符号。通过运算符和混合缀应用，你可以让新语言的值表达接近自然语言描述。
- 类型类（特别是应用函子、单子以及`do`表示法）为表达 DSL 中的抽象概念提供了便捷框架。这意味着 Haskell 开发者可以使用熟悉的符号来处理许多概念。

本书中讨论的许多库实际上都是嵌入式 DSL：例如用于描述语法的解析器组合子`attoparsec`只需使用特殊函数；查询语言`Esqueleto`结合使用类型类和自定义数据类型；而`digestive-functors`则通过应用风格和一组处理表单值的基本方式来表达表单。正如你所见，每个 DSL 会根据自身便捷性不同，以不同方式利用 Haskell 的特性。

嵌入式 DSL 在 Haskell 中表达行为主要有两种趋势。

*浅嵌入*将语言中的值直接映射为它们在 Haskell 中的含义（这种含义称为语言的*解释*）。例如，假设你创建一个栈操作的 DSL，其浅嵌入会用 Haskell 函数表示每个操作，如下代码所示：

```haskell
pop :: [a] -> [a]
pop (x:xs) = xs
pop _ = error "empty stack"

push :: a -> [a] -> [a]
push x xs = x:xs

-- 语言中的某个值：其解释直接作用于栈
v :: [Int] -> [Int]
v = push 1 . pop . pop . push 2
```

*深嵌入*则将 DSL 的使用分为两部分。首先，使用 Haskell 数据类型将语言中的值表示为语法树。上述示例的深嵌入如下：

```haskell
data StackOps a = Pop (StackOps a) | Push a (StackOps a) | End

-- 同一个值表示为语法树
v :: StackOps Int
v = Push 1 $ Pop $ Pop $ Push 2 $ End
```

接着，你对语法树进行*解释*，将其转换为在 Haskell 中的含义。这样做的好处是可以在过程中添加额外优化；例如，`Pop`之后紧接`Push`相当于不执行任何操作。

```haskell
interpret :: StackOps a -> [a] -> [a]
interpret (Pop (Push _ ops)) stack = interpret ops stack
interpret (Pop ops) stack = tail $ interpret ops stack
interpret (Push e ops) stack = e : interpret ops stack
interpret End stack = stack
```

你已经看到深嵌入相对浅嵌入的两个优势。首先，你可以提供多种解释；即根据情况以不同方式处理嵌入式 DSL 的值。此外，你可以在生成含义之前检查语法树，并对值进行优化或统计分析。

在本章中，我将展示如何设计一个在 Haskell 内部深嵌入优惠语言。下一章将解释一个概念性工具——属性文法，以及该思想的具体实现`UUAGC`，它帮助你表达一种优惠应用于一篮子商品时的行为。

### 优惠语言

让我们创建一个用于表达时光机器商店优惠的 DSL。除了使管理人员能够直接编码优惠（这样你就不需要每次都手动实现），实现这门语言也是学习更多 Haskell 知识的好方法。对于第二个目标，你不需要一个庞大的语言，因此我会将核心 DSL 保持较小规模。作为一般准则，你应该尽量保持 DSL 最小化，因为小核心更容易处理。对于复杂需求，你可以编写函数，用你创建的简单语言生成复合表达式。

优惠语言首先需要提供商店可能使用的基本优惠。在本例中，有三种基本优惠：赠送某物、按百分比折扣、以及按绝对值折扣。通过这些基本优惠，你可以组合优惠和额外数据来生成 DSL 中的值。在此，组合可分为三组：

1. 语言可能将优惠限制为仅对某些产品有效。
2. 默认情况下，所有优惠的有效期无限长。该语言将提供方法来约束优惠的开始和结束日期，以延长优惠期限。
3. 语言允许你将两个优惠合并（例如，赠送一个免费气球外加 10%折扣），或仅取两者中最佳者（例如，要么给 10%折扣，要么给 5 美元折扣），或根据购买满足某个属性进行条件优惠（例如，仅当客户购买超过 100 美元的商品时才应用优惠）。

根据此描述，语法树的数据声明就很容易得出。

```haskell
data Offer a = Present a
             | PercentDiscount Float
             | AbsoluteDiscount Float
             | Restrict [a] (Offer a)    -- 产品限制 (1)
             | From Integer (Offer a)    -- 时间限制 (2)
             | Until Integer (Offer a)
             | Extend Integer (Offer a)
             | Both (Offer a) (Offer a)  -- 优惠组合 (3)
             | BetterOf (Offer a) (Offer a)
             | If (Expr a) (Offer a) (Offer a)
  deriving Show
```

在某些使用条件表达式的情况下，你可能需要表达当条件不满足时不提供任何优惠。为此，你需要一个"无优惠"值。一种方法是在数据类型中增加一个构造函数。然而，你可以看到 0 美元绝对折扣等效于无优惠。因此，你可以保持核心不变，并基于其他优惠来定义此优惠。

```haskell
noOffer :: Offer a
noOffer = AbsoluteDiscount 0
```

`Offer`类型代码中缺失的部分是`Expr`数据类型的声明，它将编码可能出现在购买条件中的表达式。这应包括购物篮中若干商品的数量和价格、这些数量之间的比较，以及条件之间的布尔组合（与、或、非）。请注意在以下代码中，如何通过`IVal`和`FVal`构造函数将基本整数和浮点数值提升到语言中：

```haskell
data Expr a
  = AmountOf a | PriceOf a                    -- 购物车中的信息
  | TotalNumberProducts | TotalPrice
  | IVal Integer | FVal Float                 -- 提升数值
  | (Expr a) :+: (Expr a) | (Expr a) :*: (Expr a)   -- 算术运算
  | (Expr a) :<: (Expr a) | (Expr a) :<=: (Expr a)  -- 比较运算
  | (Expr a) :>: (Expr a) | (Expr a) :>=: (Expr a)
  | (Expr a) :&&: (Expr a) | (Expr a) :||: (Expr a) | Not (Expr a)  -- 布尔运算
  deriving Show
```



例如，让我们表达这样一个优惠：“在接下来的 30 天里，你将享受这两种优惠中最好的一个：要么在最终账单上获得 10 美元的折扣并获赠一个气球，要么如果消费超过 100 美元，则获得 5% 的折扣。”该优惠的值如下：

```
v :: Offer String
v = Until 30 $ BetterOf (AbsoluteDiscount 10.0)
                       (Both (Present "balloon")
                             (If (TotalPrice :>: IVal 100)
                                 (PercentDiscount 5.0)
                                 noOffer))
```

这些数据类型是我们 DSL 的核心。但正如练习 13-1 所示，你可以添加一些辅助函数，以便更轻松地描述遵循相同模式的优惠。

**练习 13-1：优惠模式**

你已经看到，`noOffer` 可以用更基本的构造器来定义，从而保持核心语言的简洁。按照同样的思路，为以下优惠模式编写定义：

- `period f d o` 将把优惠 `o` 限制在从第 `f` 天开始的后续 `d` 天内。请记住，`From` 和 `Until` 的参数是具体的时间点，而不是时间段。
- `allOf os` 应是列表 `os` 中所有优惠的合取。

然后，表达以下优惠：“从第三天开始，持续五天，你将在时光机商店获得一个免费气球、一个免费巧克力松饼以及 10% 的折扣。”

检查你的表达式是否对应于使用核心 DSL 表达的正确优惠。

除了限制你能表达的基本优惠种类之外，DSL 中的所有值还必须满足两个进一步的要求。第一个是*礼物规则*：在一年中的某个时间，一次购物中免费赠送的礼物数量是有限的。因此，系统应检查该约束。第二个是*持续时间规则*：你不希望允许违反时间限制的优惠。在本章后面，你将学习如何强制执行这两条规则。

**为表达式语言增加安全性**

我在本章引言中强调过，Haskell 的强类型系统有助于你在 DSL 中禁止出现不正确的值。在我之前展示的第一个实现中，你可以毫无问题地创建此类不正确的值。请看以下示例，它通过取价格与某个其他表达式的析取来创建一个 `Expr` 值。但单独的价格并非布尔值，因此你无法赋予它任何意义。

```
incorrectExpression :: Expr Char
incorrectExpression = TotalPrice :||: (TotalNumberProducts :<: PriceOf 'a')
```

所有示例中通用的解决方法是，向 DSL 中涉及的类型添加一个标记，并对不同类型的值可以相互组合的方式加以约束：

-  数量、商品价格以及常量值（通过 `FVal` 或 `IVal` 构造器创建的）应被标记为数字。
-  比较运算只接受标记为数字的值作为参数，并产生一个标记为布尔的值。
-  布尔运算符只组合那些标记为布尔值的表达式。
-  优惠中的最终表达式必须被标记为布尔值。

向表达式添加此标记的完美方法是，向 `Expr` 数据类型添加一个新的类型参数。在这种情况下，`Expr a t` 将是一个关于类型为 `a` 的产品、标记为类型 `t` 的表达式。现在，如果构成表达式的每个组合子都是普通函数而非构造器，你就可以通过限制函数的签名来强制执行约束。这里有一个例子，但每个组合子都会有类似的函数：`(:||:) :: Expr a Bool -> Expr a Bool -> Expr a Bool`。

问题在于，普通的数据声明不允许你根据值的构造器返回不同的类型。所有构造器都*统一地*构造在 `data` 关键字之后声明的类型值。*广义代数数据类型*（GADT）解除了这一限制；现在，数据类型中的每个构造器都可以为所定义的类型返回一组不同的类型参数。也就是说，在 `Expr a t` 的定义中，你可以返回 `Expr a Bool`、`Expr Int Int` 等，但不能返回 `Offer Char`。

语法以相同的关键字 `data` 开头，后跟要定义类型的名称和类型变量。但不再是等号，你需要写 `where` 并通过签名列出构造器。你的表达式数据类型写成 GADT 后变为如下形式：

```
{-# LANGUAGE GADTs #-}
data Expr a r where
    AmountOf           :: a -> Expr a Integer
    PriceOf            :: a -> Expr a Float
    TotalNumberProducts :: Expr a Integer
    TotalPrice         :: Expr a Float
    IVal               :: Integer -> Expr a Integer
    FVal               :: Float -> Expr a Float
    (:+:)              :: Num n => Expr a n -> Expr a n -> Expr a n
    (:*:)              :: Num n => Expr a n -> Expr a n -> Expr a n
    (:<:)              :: Num n => Expr a n -> Expr a n -> Expr a Bool
    (:<=:)             :: Num n => Expr a n -> Expr a n -> Expr a Bool
    (:>:)              :: Num n => Expr a n -> Expr a n -> Expr a Bool
    (:>=:)             :: Num n => Expr a n -> Expr a n -> Expr a Bool
    (:&&:)             :: Expr a Bool -> Expr a Bool -> Expr a Bool
    (:||:)             :: Expr a Bool -> Expr a Bool -> Expr a Bool
    Not                :: Expr a Bool -> Expr a Bool
```

由于算术和比较运算符需要同时处理 `Integer` 和 `Float` 值，我们不能直接在那里使用一个类型。相反，我们使用了 `Num` 约束，因为这两个类型都是该类型类的实例。

现在，如果你试图用本节开头那个不正确的表达式来构建代码，将会得到一个编译错误，因为该表达式无法通过类型检查。这是使用强类型系统来约束 DSL 可以表达的值类型的第一个例子。

GADT 还解决了另一个稍后总会以某种形式出现的问题。假设你想用原来的 `Expr` 数据类型来解释一个表达式。这个解释将是一个函数，它接收一个由 `(name, price)` 对组成的产品列表，并返回将表达式应用于该列表的结果。由于表达式的结果可以是 `Integer`、`Float` 或 `Bool`，你需要一个和类型作为返回值。以下是 `(:||:)` 情况的解释代码片段；请注意你需要如何在代码中显式处理类型不匹配的情况：

```
data ExprR = EInt Integer | EFloat Float | EBool Bool

interpretExpr :: Expr a -> [(a,Float)] -> ExprR
interpretExpr (e1 :||: e2) list =
  case (interpretExpr e1 list, interpretExpr e2 list) of
    (EBool b1, EBool b2) -> EBool (b1 || b2)
    _                    -> error "type error"
interpretExpr ... = ...
```

但是如果你使用 GADT，就不再需要为表达式的结果创建特殊的数据类型，因为结果值可以依赖于 `Expr` 类型中的标记。这为你提供了一种实现多态性的新方式。以前，你可以返回输入类型子部分的值，而有了 GADT，该类型不必在所有构造器上都一致，从而使函数能够返回来自不同类型的结果值。看看 `(:||:)` 和 `(:+:)` 情况的解释函数是如何做到这一点的，如下所示：

```
interpretExpr :: Eq a => Expr a t -> [(a,Float)] -> t
interpretExpr (e1 :+: e2) list
    = interpretExpr e1 list + interpretExpr e2 list
interpretExpr (e1 :||: e2) list
    = interpretExpr e1 list || interpretExpr e2 list
interpretExpr ... = ...
```

这个解释函数仍然需要一些完善。练习 13-2 要求你完成这项工作。

**练习 13-2：完成表达式解释**



```haskell
{-# LANGUAGE EmptyDataDecls, GADTs #-}
```

请补充 `interpretExpr` 函数中针对 `Expr` 由常规 ADT 和 GADT 定义时的缺失代码。对于 `PriceOf` 情况，你需要考虑同一商品可能在购买清单中出现多次。

尽管这里你使用的是来自 `Prelude` 模块的内置类型来标记类型，但这并不妨碍你使用任何其他类型。实际上，你可能仅为了标记其他类型而创建新的数据类型。在这种情况下，声明中甚至不需要任何构造器，因为你永远不会使用它们。如果你启用了 `EmptyDataDecls` 扩展，则可以创建空数据声明。

我将举例说明这种方法的用途。在时光机器商店中，将有许多用户。但并非所有用户在商店中都拥有相同的角色；有些是管理员或商店经理（能够更改一切），有些是商店工作人员（仅允许更新数据库中的产品），有些是普通用户（负责购买商品）。你可以使用一组空数据类型来标记对商店的访问级别。

```haskell
data AllowEverything
data AllowProducts
data AllowPurchases

data Person = Person { firstName :: String, lastName :: String }

data User r where
    Admin        :: Person -> User AllowEverything
    StoreManager :: Person -> User AllowEverything
    StorePerson  :: Person -> User AllowProducts
    Client       :: Person -> User AllowPurchases
```

现在，一个只能由拥有全部权限的人员调用的函数，可以被定义为要求传入正确类型标记的值。

```haskell
changePurchaseFinalPrice :: User AllowEverything -> Purchase -> Float -> Purchase
changePurchaseFinalPrice = ...
```

## 第 13 章 用强类型描述优惠

时间旅行是一项累人的任务，因此你的时光机用户需要时不时吃点零食。然而，人们对他们能吃的食物有限制，例如素食、不含猪肉、低盐等。练习 13-3 要求你构建一个 GADT，用它来表示带有约束标记的零食。

### 练习 13-3. 时间旅行者的零食

创建一个 GADT，表示时光机商店中可能提供的一组零食。零食必须用一个类型进行标记，该类型定义它是否适合素食者以及是否含有猪肉。使用本节所示的空数据类型。

### 类型级编程

用额外信息标记类型的这个想法似乎相当成功，至少在表达式方面是如此。然而，你实现它的方式相当有限，因为你只能使用其他类型，并且只能将它们用作常量或你不检查的变量。

要拥有更强大的类型系统，一种方法是允许值（除了类型之外）也参与到其他类型中。例如，你可能希望用列表的长度来标记它们，并表达诸如“追加 `l1 l2` 的长度是 `l1` 和 `l2` 长度之和”这样的内容。如你所见，在这种情况下，标记不是另一种类型，而是一个数字（或者在 Haskell 的世界中是一个*值*）。*依赖类型系统*打破了 Haskell 在值和类型之间设置的最后一层障碍，允许你创建依赖于值的类型，就像之前讨论的用长度标记的列表那样。

然而，Haskell *并非*一种依赖类型语言；它在项或表达式的世界与类型的世界之间设置了明确的界限。在 Haskell 中，值只能依赖于其他值（通过常规函数参数）或依赖于类型（通过参数多态或特设多态），而类型只能依赖于其他类型（通过类型变量）。另一方面，禁止将项用作类型的参数。在使用 GADT 时，你使用了一些空数据类型作为标记。这种方法部分模拟了依赖类型，但只允许使用常量值进行标记，而无法对类型执行任何操作。本章的其余部分将介绍你可以用来描述类型操作的不同方法。所有这些方法统称为*类型级编程*技术。

#### 依赖类型语言

依赖类型是一个广泛的知识领域。随着时间的推移，预计 Haskell 将获得越来越多的这些特性。如果你想了解更多关于依赖类型的信息，可以阅读 Edvin Brady 所著的《Type-Drive Development with Idris》和《Programming in Idris: A Tutorial》1、Ulf Norell 与 James Chapman 合著的“Dependently Typed Programming in Agda”2、Adam Chlipala 所著的《Certified Programming with Dependent Types》3，或 Benjamin C. Pierce 等人所著的《Software Foundations》4（后两者使用 Coq）。

本章其余部分将介绍的编程技术通常被归类为 *高级* Haskell 特性。你不需要理解函数依赖和类型族的每一个细节，也能成为一名熟练的 Haskell 程序员。事实上，这些特性是近期才加入 Haskell 语言的，因此它们的应用尚未普及。

然而，类型级编程正成为一种日益重要的技术。较新的库，如 `Persistent` 和 `Yesod`，重度使用了这些特性。即使你在初读时可能会跳过这些内容，但你应该在未来重新学习它。这将有助于你理解这些库的许多错误信息和设计决策，并且也有助于你构建更好的应用程序。

#### 两种编程风格

Haskell 中的类型级编程的许多思想源于特设多态的增强。在 Haskell 中有两种不同的方式可以模拟依赖类型的部分功能：

* **函数依赖**（FDs）允许你约束类型类的参数。给定正确的约束，Haskell 编译器可以推断出一个唯一的类型，该类型可以被视为类型级函数的结果。
* **类型族**（TFs）允许你创建函数，根据一组其他类型来分配一个类型。最新版本的 GHC 包含两种类型族。*封闭类型族*最接近于直观的类型函数概念，而*开放类型族*类似于类型类，因为你可以随时为开放类型族添加新规则，就像你可以为类型类添加实例一样。

这两种方式具有同等的能力，因此原则上，你选择哪种方式来编码你的不变性并不重要。然而，在某些情况下，使用 FDs 更简单，而在另一些情况下，使用 TFs 更好。一个经验法则是，先使用 TFs（因为它们暴露的类型级概念更接近简单的 Haskell 层级），如果你需要在类型之间的关系中获得更强的表达能力，则使用 FDs。

**注意：** 尽管它们具有相同的能力，但在同一段代码中混合使用 FDs 和 TFs 可能会变得具有挑战性。因此，如果你依赖于一个使用了 FDs 或 TFs 的库，你应该使用相同的技术来避免进一步的问题。不过，这种情况可能会在更新版本的 GHC 编译器中得到改善。

#### 表示自然数



由于用于检查礼物规则的标记是自然数，在类型层面使用 FDs 或 TFs 表示它们之前，你必须了解如何将它们编码为值。本节将快速介绍自然数的概念。

如果你已经掌握自然数的标准数据类型及其加法、最大值、最小值的编码方式，可以跳过本节。

最常用的自然数数据类型表示法基于 19 世纪数学家朱塞佩·皮亚诺提出的公理。他特别给出了两条构建数字的规则：

- *零* 是一个自然数。
- 对于每个自然数 *n*，都存在 *n 的后继数*，这也是一个自然数。

你可以将这些公理用 Haskell 的数据声明编码如下：

```
data Number = Zero | Succ Number deriving Show
```

例如，数字 1 是 0 的后继数，数字 2 是 1 的后继数，以此类推。

```
one :: Number
one = Succ Zero

two :: Number
two = Succ one -- Succ (Succ Zero)
```

**注意**：你可以将这种自然数编码视为不关心元素内容的列表。那么，加法就是列表的拼接，取最小值就是返回元素数量最少的列表，依此类推。

接下来我们讨论操作。首先需要使用的是加法。与大多数 Haskell 数据类型一样，为`Number`设计函数的最佳方式是处理每个构造函数，并通过递归处理嵌套值。这里有两种不同的构造函数：

- 如果将 0 加到任何自然数 *y* 上，结果为 *y*。
- 如果将 *x* 的后继数加到 *y* 上，结果等于 *x* 与 *y* 之和的后继数。由于后继数等价于(+1)，你可以将其视为编码代数法则 *(x + 1) + y = (x + y) + 1*。

在 Haskell 语法中，`plus'`函数的分支编写如下：

```
plus' :: Number -> Number -> Number
plus' Zero y = y
plus' (Succ x) y = Succ (plus' x y)
```

例如，你可以通过计算 1 加 2 来测试函数是否正常工作：

```
*Chapter13.Numbers> plus' one two
Succ (Succ (Succ Zero))
```

从输出可以看出，结果是以这种方式表示的数字 3。

对于最大值，同样有两种情况需要考虑。首先，任一数字可能为 0，此时可以确定另一个数字大于或等于 0。另一种情况是当两个数字都是后继数，例如 *x + 1* 和 *y + 1*。此时，可以通过递归计算 *x* 和 *y* 的最大值，然后加 1 得到结果。

```
max' :: Number -> Number -> Number
max' Zero y = y
max' x Zero = x
max' (Succ x) (Succ y) = Succ (max' x y)
```

最小值函数的结构类似。练习 13-4 要求你编写完整的代码。

**练习 13-4. 自然数最小值**

编写一个类型为 `Number -> Number -> Number` 的函数 `min'`，计算两个自然数参数中的最小值。

**函数依赖**

正如前一节所述，*函数依赖* 是在 Haskell 中编码类型级别操作的方式之一。然而，FDs 的初衷是通过约束多参数类型类中可关联的类型集合，来增强类型类机制。本节将先探讨这个原始目标，然后转向如何通过 FDs 编码礼物规则。

**使用 FDs 的产品分类**

暂时跳出 offer 语言，专注于一个完全不同的问题。到目前为止，时光机商店中的所有产品都使用相同的数据类型`Product`表示。但是，描述时光机所需的信息，与描述书籍或服装所需的信息并不相同。因此，将`Product`设为类型类，并让数据类型代表不同的产品类别，可能是个有趣的方案。



# 第 13 章 用于描述商品的强类型

除了用不同字段来描述商品外，不同商品的使用方式也各不相同。例如，你乘坐时光机旅行，但阅读一本书。为每类商品指定可对其执行的操作会很有意义。这样一来，你就可以包含关于如何执行每个操作的具体说明，以及指定应该用哪个操作来测试该商品。

基于此讨论，任务是创建一个包含两个参数的 `Product` 类型类，一个参数定义商品类别，另一个参数定义该类别支持的操作。以下代码包含了商品价格和之前讨论的操作函数：

```
class Product p op where
  price :: p -> Float
  perform :: p -> op -> String
  testOperation :: p -> op
```

**注意：** 请记住，你需要启用 `MultiParamTypeClasses` 扩展，GHC 才能接受这段代码。

给定一个表示时光机及其操作的简单数据类型，编写其实例声明非常直接。以下代码展示了一种可能的方式：

```
data TimeMachine = TimeMachine { model :: String }
  deriving Show

data TimeMachineOps = Travel Integer | Park deriving Show

instance Product TimeMachine TimeMachineOps where
  price _ = 1000.0
  perform (TimeMachine m) (Travel y)
    = "正在用 " ++ m ++ " 穿越到 " ++ show y
  perform (TimeMachine m) Park
    = "正在停放时光机 " ++ m
  testOperation _ = Travel 0
```

当然，创建类型类的主要目的是编写一个能够处理任何种类 `Product` 的函数。例如，一个函数可以获取同一类别商品列表的总价，另一个函数可以对具体商品执行测试操作。定义如下：

```
totalAmount :: Product p op => [p] -> Float
totalAmount = foldr (+) 0.0 . map price

performTest :: Product p op => p -> String
performTest p = perform p $ testOperation p
```

问题在于，这段代码无法编译。相反，你会得到几个类似以下的错误信息：

```
src/Chapter13/CategoriesFnDeps.hs:
    无法推断 (Product p op0) 因使用 `price` 而产生
    来自上下文 (Product p op)
      由类型签名约束：
        totalAmount :: Product p op => [p] -> Float
      位置：src/Chapter13/CategoriesFnDeps.hs:
    类型变量 `op0' 不明确
    可能的修复：添加一个类型签名来固定这些类型变量
    注意：存在一个潜在的可用实例：
      instance Product TimeMachine TimeMachineOps
        -- 定义于 src/Chapter13/CategoriesFnDeps.hs:18:10
```

错误信息告诉你，没有足够的信息来推断每个商品类别对应哪种操作类型。但代码的意图是明确的。对于 `TimeMachine`，对应的操作类型是 `TimeMachineOps`，且只能是这个。编译器应该以某种方式推断出，当你使用 `TimeMachine` 时，操作总是属于 `TimeMachineOps`。

问题在于，目前的类型类声明并没有以任何方式声明这一意图。任何两种类型 `p` 和 `op` 都可以通过 `Product` 关联起来。例如，你可以添加一个将 `TimeMachine` 作为类别但使用图书操作的实例，如下所示：

```
data Book = Book { title :: String, author :: String, rating :: Integer }
  deriving Show

data BookOps = Read | Highlight | WriteCritique deriving Show

instance Product TimeMachine BookOps where
  price _ = 500.0
  perform _ _ = "什么？！"
  testOperation _ = Read   -- ??
```

编译器不会报错，因为代码完全合法。但现在你可以明白为什么 `totalAmount` 或 `performTest` 的定义会存在二义性了。因为有可能存在另一个与 `Product TimeMachine TimeMachineOps` 不同的声明实例。

解决方案是在类型类声明中添加一个约束，精确表达出对于某个特定类别的商品，只有一组可能的操作可用。这可以通过*函数依赖*来实现，这是数据库理论中的一个概念，恰好描述了这些场景。函数依赖写在类声明的头部，用 `|` 符号与名称和类型变量分隔，每个依赖之间用逗号分隔。每个函数依赖遵循相同的模式：`x1 ... xn -> y1 ... ym`，表示对于类型 `x1` 到 `xn` 的每种唯一替换，`y1` 到 `ym` 只有一种可能的复合值。请注意，你需要启用 `FunctionalDependencies` 扩展才能在自定义类型类中使用此语法。

在这种情况下，商品类别约束了操作，因此要添加的函数依赖是 `p -> op`。类型类定义的头部应修改为如下：

```
class Product p op | p -> op where
```

一旦你这样做了，编译器就会报错，指出为 `TimeMachine` 提供了两个不同的 `Product` 实例。

```
src/Chapter13/CategoriesFnDeps.hs:
    实例声明之间的函数依赖冲突：
      instance Product TimeMachine TimeMachineOps
        -- 定义于 src/Chapter13/CategoriesFnDeps.hs
      instance Product TimeMachine BookOps
        -- 定义于 src/Chapter13/CategoriesFnDeps.hs
```

现在编译器允许定义 `totalPrice` 和 `performTest`，因为它知道给定一个商品类别后，只有一组可能的操作可用，因此可以选择它们。

一旦你理解了何时需要在类型类声明中使用函数依赖，它们就会很有帮助。“单子类中的函数依赖”侧边栏描述了它们在单子类中的使用。然后，练习 13-5 提出了一个任务，帮助你理解这些概念。

### 单子类中的函数依赖

在第[7](https://doi.org/10.1007/978-1-4842-8581-7_7)章讨论支持在单子转换器中提升基本操作的类型类（`MonadState`、`MonadReader`、`MonadWriter` 等）时，函数依赖出现在类声明中，但当时并未解释。

像 `MonadState` 这样的类型类的关键在于，它同时声明了执行操作的单子和状态中保存的元素类型，因为这两者在某些操作的签名中都是必需的。函数依赖指出，给定一个具体的单子，状态值的类型会自动确定。例如，考虑 `State Int` 单子。从其签名中，你已经知道状态中保存的元素只能是 `Int` 类型。

### 练习 13-5. 商品与袋子

在商店中，有两种袋子可用：大号袋和小号袋。创建名为 `BigBag` 和 `SmallBag` 的新数据类型来表示每种袋子。然后，向 `Product` 类型类添加一个新参数，用于说明每类商品应使用哪种袋子。原则上，时光机应放入大号袋，而书籍只需要小号袋。仔细考虑额外的函数依赖。

### 使用函数依赖的向量

乍一看，函数依赖似乎与 Haskell 中的类型级操作无关。然而，再仔细思考一下，你会发现如何以这种方式编码类型级函数。

首先，让我们在类型级别创建自然数的表示。再次强调，最好的方法是使用空数据类型。原始声明中的每个构造子都需要一个空数据类型。对于数字，将使用两种：一种用于表示零标签，另一种用于后继。

```
{-# LANGUAGE EmptyDataDecls #-}
data Zero
data Succ n
```

**注意：** 请注意，在本节几乎所有示例中，代码都会使用越来越多的 GHC 扩展。这些扩展将通过 `LANGUAGE`



`pragma`。大多数扩展仅用于启用某些语法结构，如果您忘记启用，编译器会提示您启用它们，因此您无需过于担心。

仅使用刚刚给出的数据类型，您可以表示带有长度标记的列表。按照依类型语言中的惯例，带有数字标记的列表将被称为`Vect`。

```haskell
{-# LANGUAGE GADTs #-}

data Vect n a where
  VNil :: Vect Zero a
  VCons :: a -> Vect n a -> Vect (Succ n) a
```

为了检查我们的向量是否正确记录了长度，让我们请求解释器获取一个包含三个元素的列表的类型：

```
*Chapter12.VecFnDeps> :t VCons 'a' (VCons 'b' (VCons 'c' VNil))
VCons 'a' (VCons 'b' (VCons 'c' VNil)) :: Vect (Succ (Succ (Succ Zero))) Char
```

您可以看到`Vect`的第一个参数是使用皮亚诺编码的数字 3 的表示。这些附加信息的一个直接用途是创建一个完全类型安全的`head`，它只对至少包含一个元素的向量有效：

```haskell
headVect :: Vect (Succ n) a -> a
headVect (VCons x _) = x
```

事实上，如果您尝试与`VNil`进行模式匹配，编译器会拒绝此声明，因为空向量的长度不能是`(Succ n)`的形式。

## 第 13 章 用强类型描述优惠

现在是时候利用类型类系统了。每个类型级操作将被编码为一个类型类，该类将类型级操作的输入参数作为变量，并额外提供一个表示操作结果的变量。例如，类`Plus x y z`表示“`x`和`y`相加的结果是`z`”，或者换句话说`x + y = z`。但为了使其成为一个函数，您必须明确说明，对于任意一对值`x`和`y`，只有一个可能的结果`z`。使用函数依赖是完成这一任务的最佳方式。因此，表示类型级加法的完整类型类声明如下：

```haskell
{-# LANGUAGE MultiParamTypeClasses, FunctionalDependencies #-}

class Plus x y z | x y -> z
```

**注意** 由于`Plus`类型类仅用于其在类型级的结果，因此在其主体中包含任何函数都是不必要的。在这种情况下，Haskell 允许您从声明中省略`where`关键字。

类型类声明仅描述类型级函数的参数个数。为了表达构成操作的规则，您需要编写不同的实例。通常，这些实例对应于函数定义中的每个分支。让我们看看加法是如何实现的。

```haskell
{-# LANGUAGE FlexibleInstances, UndecidableInstances #-}

instance Plus Zero x x
instance Plus x y z => Plus (Succ x) y (Succ z)
```

这用逆向推理的风格表达了与皮亚诺加法相同的逻辑。第一个实例编码了将 0 加到某个数上的规则，其结果与第二个参数相同。第二条规则稍微微妙一些；它表达了如果您知道`x + y = z`，那么您可以推断出加法`(x + 1) + y`，其结果恰好是`z + 1`。

在某种意义上，该声明反转了您在参数上编写模式匹配的方式，并通过调用更小的实例来处理递归。

为了理解这种编码如何工作，练习 13-6 要求您以与向量类似的方式定义一棵带有高度标记的二叉树。

### 第 13 章 用强类型描述优惠

**练习 13-6. 带有高度标记的二叉树**

创建一个`BinaryTree`数据类型，它有两个构造器：只包含一个元素的`Leaf`，以及包含一个元素和两个子树的`Node`。该类型必须用树的高度进行标记。提示：使用类型类`Max`和函数依赖为皮亚诺数实现`max'`函数。

### 用函数依赖强制执行“礼物”规则

下一步是在`Offer`的声明中使用这些新数据类型和类型类。第一步是向类型添加一个变量。我们将使用这个额外的参数来标记优惠中包含的最大礼物数量。

```haskell
data Offer a p where
```

基本构造器`Present`应反映它附带一个礼物。另一方面，百分比折扣或绝对折扣都不会向优惠中添加任何礼物，因此它们的标记应为零。请记住，您需要使用皮亚诺数，而不是普通数字。

```haskell
  Present :: a -> Offer a (Succ Zero)
  PercentDiscount :: Float -> Offer a Zero
  AbsoluteDiscount :: Float -> Offer a Zero
```

组合多个优惠很简单：当两个优惠同时应用时，您会得到两者的礼物总和。

```haskell
  Both :: Plus p q r => Offer a p -> Offer a q -> Offer a r
```

如您所见，代码中包含一个带有`Plus`类型类的上下文。这表示如果`p + q = r`，那么一个带有`p`个礼物的优惠与另一个带有`q`个礼物的优惠的并集是一个带有`r`个礼物的优惠。如果您在解释器中检查一个测试礼物的类型，编译器将遵循`Plus`类型类的规则来获得最终类型。

以下是其输出示例：

```
*> :t let p = Present 'a' in Both p (BetterOf p (Both p p))
let p = Present 'a' in Both p (BetterOf p (Both p p))
  :: Offer Char (Succ (Succ (Succ (Succ Zero))))
```

第 13 章 用强类型描述优惠

另一个用于优惠的组合子是`BetterOf`。由于您无法预先知道会选择哪个分支，因此无法计算出该优惠的确切礼物数量。但是您仍然可以得到一些界限：您将始终获得至多两个子优惠中较大的礼物数量。这里，我们使用了您在练习 13-6 中被要求定义的`Max`类型类。

```haskell
  BetterOf :: Max p q r => Offer a p -> Offer a q -> Offer a r
```

另一个有趣的构造器是限制构造器，它应该取列表中元素数量与礼物数量之间的最小值。让我们再次遵循相同的步骤，使用函数依赖来编码这种类型级操作。声明一个带有额外参数作为结果的类型类，并指定最后一个参数在函数上依赖于其余所有参数。

```haskell
class Min x y z | x y -> z
```

对于函数定义中的每条规则，您必须包含一个实例声明。请记住，编程风格必须是逆向的；换句话说，您必须在完整结果之前指定递归条件。

```haskell
instance Min Zero y Zero
instance Min (Succ x) Zero Zero
instance Min x y z => Min (Succ x) (Succ y) (Succ z)
```

最后一部分是在构造器的声明中使用该类型类。由于我们需要知道列表中元素的数量，我们将从使用简单的列表`[a]`更改为使用带有长度标记的列表`Vect n a`。此外，我们将自己限制为非空列表。

```haskell
{-# LANGUAGE FlexibleContexts #-}

  Restrict :: Min (Succ n) p r => Vect (Succ n) a -> Offer a p -> Offer a r
```

完整的优惠语言还有一些构造器。练习 13-7 要求您编写剩余的构造器，并将所需的类型级函数编码为函数依赖。

### 第 13 章 用强类型描述优惠

**练习 13-7. 带有函数依赖的优惠**

包含剩余优惠语言的构造器：`From`、`Until`、`Extend`和`If`。按照本节中相同的技术编写它们。在条件语句的情况下，应采用与`BetterOf`相同的考虑：您无法总是计算出精确的值，但您可以近似它。

### 一种逻辑类型级语言

如果您曾经使用过逻辑编程语言，例如 Prolog 或 Datalog，您可能会发现您使用实例声明编码类型级函数的方式与在这些语言中编写谓词的方式之间存在一些相似之处。这种关系确实是正确的：使用函数依赖进行编程在 Haskell 类型系统中暴露了一种逻辑编程风格。



### 类型族

这种引入到 Haskell 中的额外范式，是函数依赖备受争议的主要原因。

程序员在从项级编码转向类型级编码时，不应改变编程风格。`类型族`（Type families），正如你稍后将看到的，在声明上具有更接近函数式的风格。

### 类型族

你已经见识过函数依赖如何帮助你构建更强健的类型系统。本节将展示如何运用*类型族*（TFs）的语言来表达相同类型的不变式。简言之，类型族就是类型层面的函数。它根据你提供的其他类型作为参数，以一种特设（ad hoc）方式给出一个类型，这与参数化多态形成对比。类型族可以出现在模块的顶层，也可以出现在类型类内部。你将在本节中了解它们各自的用途。

#### 使用类型族的向量

给定对应的项级定义，类型族的定义通常相当简单。在你一直在处理的示例中，你需要的第一个类型级函数是加法，我将先展示这个。之前用函数依赖（FDs）编码自然数的相同数据类型，将用于类型族。

```
{-# LANGUAGE EmptyDataDecls #-}

data Zero
data Succ n
```

`Vect` 数据类型也将被重用。

```
{-# LANGUAGE GADTs #-}

data Vect n a where
  VNil :: Vect Zero a
  VCons :: a -> Vect n a -> Vect (Succ n) a
```

一个类型族以 `type family` 关键字开头，后跟其名称和参数的声明以及 `where` 关键字。这第一行定义了类型级函数的签名。在签名之后，类型族通过对其参数进行模式匹配来定义。类型族与常规函数有两个小的语法差异。项级函数必须以小写字母开头，而类型族名称必须以大写字母开头。在此例中，代码将用名称 `Plus` 来指代类型层面的加法。另一个区别是，类型族的所有规则都必须缩进，这与常规函数中规则与签名对齐的做法不同。以下是使用类型族定义的加法：

```
{-# LANGUAGE TypeFamilies #-}

type family Plus x y where
  Plus Zero x = x
  Plus (Succ x) y = Succ (Plus x y)
```

如你所见，类型实例完全模仿了常规、项级自然数上 `(+)` 函数的定义。这种相似性使得如果你使用类型族，将代码从项级移植到类型级变得更加容易。

一个可以使用 `Plus` 定义的函数是两个向量的追加。如果你有一个长度为 *n* 的向量和另一个长度为 *m* 的向量，结果向量的长度为 *n+m*。编译器能够在以下代码中检查这一事实：

```
append :: Vect x a -> Vect y a -> Vect (Plus x y) a
append VNil ys = ys
append (VCons x xs) ys = VCons x (append xs ys)
```

**注意：** 上述代码使用了封闭类型族，这是从 GHC 编译器 7.8.1 版本起才有的扩展。为了获得最大的向后兼容性，你始终可以使用开放类型族，这将在下一节中介绍。

#### 使用类型族强制执行礼品规则

下一步是在 `Offer` 数据类型的定义中使用 `Plus`。与函数依赖的情况一样，基本构造器使用皮亚诺（Peano）数据类型来表示数字 0 和 1。

```
data Offer a p where
  Present :: a -> Offer a (Succ Zero)
  PercentDiscount :: Float -> Offer a Zero
  AbsoluteDiscount :: Float -> Offer a Zero
```

预计会用到 `Plus` 类型族的地方是 `Both` 构造器。当使用类型族时，你不需要在签名中编写类型上下文部分；你只需在期待类型的地方直接使用应用后的类型族即可。例如，在这个构造器中，`Plus p q` 被用来代替一个类型：

```
Both :: Offer a p -> Offer a q -> Offer a (Plus p q)
```

为了巩固你使用类型族编码类型级函数所需遵循的步骤，让我们对限制（restriction）采用同样的过程。回顾前面的章节，你会发现这种情况下需要定义一个类型级的最小值函数。以下代码使用类型族 `Min` 实现了这一点：

```
type family Min x y where
  Min Zero y = Zero
  Min x Zero = Zero
  Min (Succ x) (Succ y) = Succ (Min x y)
```

相应的 `Restrict` 构造器可以很容易地从函数依赖更新为类型族：

```
Restrict :: Vect (Succ n) a -> Offer a p -> Offer a (Min (Succ n) p)
```

与之前的情况一样，编写数据类型其余部分的情况是你的任务（见练习 13-8）。

##### 练习 13-8. 使用类型族的优惠

包括优惠语言中其余构造器：`From`、`Until`、`Extend`、`BetterOf` 和 `If`。此时，你会知道最后两种情况需要一个编码两个自然数最大值的类型级函数。使用类型族定义它。

#### 使用类型族的产品类别

关于 Haskell 中级类型编程的介绍指出，函数依赖和类型族具有相同的表达能力。你已经看到两者都能编码类型级函数，但仍旧存在的问题是如何使用类型族来解决产品类别问题。

一种可能性是定义一个类型族，为每种产品类型分配操作类型。按照前文指导，一个 `Operation` 函数可能如下所示：

```
type family Operation x where
  Operation TimeMachine = TimeMachineOps
  Operation Book = BookOps
```

然而，这并不是一个令人满意的解决方案。当你使用带函数依赖的类型类时，你可以在任何时刻通过一个新的实例声明来添加新产品及其对应的操作集合。但是，如果你采用我刚才展示的方法，使用上述类型族定义，你需要同时向 `Product` 类型类添加一个实例，并向 `Operation` 类型族添加一个新的等式。这使得类型类和类型族紧密耦合，从而降低了可维护性。

这个问题不在于使用类型族本身，而在于该类型族被定义为一个*封闭*类型族。GHC 支持两种类型族。我已经介绍过的封闭类型族在其定义之后无法添加更多规则。相反，*开放类型族*定义了一个部分函数，可以在代码的其他部分进行细化或扩充。

要将类型族定义为开放类型族，需要从其声明中去除最后的 `where` 关键字。

```
type family Operation x
```

每次你想向该类型族添加一条新规则时，你必须在 `type instance` 关键字之后将其包含在内。例如，之前产品和操作之间的两个关系将如下所示：

```
type instance Operation TimeMachine = TimeMachineOps
type instance Operation Book = BookOps
```

注意，在这种情况下，实例声明出现在与签名相同的层级，因为它们可能在不同模块中定义。

##### 类型实例不得重叠

封闭类型族和开放类型族之间有一个重要区别。封闭类型族遵循通常的求值模型。先尝试第一条规则；如果不匹配，则尝试第二条规则，依此类推，直到最终找到匹配为止。这之所以可行，是因为封闭类型族中的规则具有*确定的顺序*。然而，开放类型族中的规则来自不同、不相关的地方，并且没有顺序。如果编译器发现两个模式都能匹配，它将无法知道该选择哪一个。因此，GHC 强制要求类型实例声明不得重叠。



以较早给出的`Min`类型族定义为例。如果编译器必须计算`Min Zero Zero`的结果，则第一个和第二个规则都会匹配。编译器知道应该使用第一个规则，因为该类型族是封闭的。但如果你将`Min`定义为开放类型族（例如，因为你的`GHC`版本早于 7.8.1），则需要精化声明，使类型实例不重叠。你可以通过让第二个规则仅在第一个参数大于零时触发来实现这一点。

```
type instance Min Zero y = Zero
type instance Min (Succ x) Zero = Zero
type instance Min (Succ x) (Succ y) = Succ (Min x y)
```

现在，开放类型族`Min`的每次应用都只有一个规则可以匹配。

在许多使用函数依赖的场景中，你希望创建一个类型级函数，同时也强制类型类的每个实现者向该类型级函数添加一条新规则。或者从另一个角度看，你希望在类型类内部添加一个类型级函数。启用`TypeFamilies`扩展后，类型类声明可以同时包含项级和类型级函数签名，这正是你想要的。类型类内部的类型级签名被称为*关联类型*。

**注意**：请记住，类型有一个简单的种类系统（唯一的种类是`*`和类似`* -> *`的函数式种类），用于检查类型构造函数的应用是否正确。如果你不记得所有细节，可以参阅本书的第一部分，我曾在其中介绍过种类系统。

让我们看看如何将`Product`类型类重写，以使用关联类型代替函数依赖。如果你还记得原始定义，其中有一个表示产品类别的类型变量`p`和一个表示该类别的操作的变量`op`。后者在功能上依赖于前者，因此它是转为关联类型的完美候选。因此，新代码去掉了`op`参数，并添加了一个名为`Operation`的类型级函数，如下所示：

```
class Product p where
    type Operation p :: *
    price :: p -> Float
    perform :: p -> Operation p -> String
    testOperation :: p -> Operation p
```

以下代码在不同于之前定义的`Operation`类型族的模块中工作。如果你试图在定义`Operation`类型族的同时在类型类内部定义`Operation`，则会发生名称冲突，编译器将无法继续。

如你所见，旧声明中`op`出现的任何位置现在都被替换为`Operation p`，它返回对应于操作的类型。`Operation`的实现也必须出现在`Product`类型类的每个实例化中，如下面针对`TimeMachine`的实例：

```
instance Product TimeMachine where
    type Operation TimeMachine = TimeMachineOps
    price _ = 1000.0
    perform (TimeMachine m) (Travel y)
        = "Travelling to " ++ show y ++ " with " ++ m
    perform (TimeMachine m) Park
        = "Parking time machine " ++ m
    testOperation _ = Travel 0
```

与上一节类似，每个产品类别所需的袋子类型应在类型级别进行编码。练习 13-9 要求你使用关联类型来完成此操作。

**练习 13-9：产品和袋子，重做**

使用先前定义的数据类型`BigBag`和`SmallBag`，表示每个产品类别所需的袋子类型。为此，向`Product`类型类添加一个新的关联类型。最后，添加表达时间机器应使用大袋子，而书籍只需要小袋子的实例。

对于某个类型完全依赖于类型类中其余变量的简单场景（例如本节中的操作和袋子），关联类型通常更明确地表明每个实例中只能选择一种可能性。然而，函数依赖不应被忽视，因为它们允许更丰富的依赖表达。

类型族还为类型系统带来了最后一个补充。考虑以下函数`performTestFromOther`，它对一个完全不同的产品执行另一个产品的测试操作：

```
performTestFromOther p q = perform p $ testOperation q
```

现在的任务是给出一个尽可能抽象的类型签名，以允许该函数在尽可能多的场景中使用。一个初步近似是要求`p`和`q`具有相同的类型，并且该类型应实现`Product`类型类。事实上，如果你尝试为该函数添加以下类型签名，编译器将接受该定义：

```
performTestFromOther :: Product p => p -> p -> String
```

但这个签名过于严格。你并不需要两个参数具有相同的类型。你只需要它们支持相同的操作，即它们的`Operation`关联类型一致。这种需求可以在 Haskell 中使用*相等约束*`x ~ y`来表达，该约束表明在解析所有类型族之后，`x`和`y`必须在语法上相等。此情况最通用的约束如下：

```
performTestFromOther :: (Product p, Product q, Operation p ~ Operation q)
    => p -> q -> String
```

实际上，如果你尝试不给出显式类型签名就编译代码，`GHC`会给出这个更通用的类型作为提示。你可以直接将那个签名复制到你的代码中，移除开头的`forall`部分，因为该部分对于签名中的每个自由变量都是隐式的。以下是一个示例：

```
警告：无类型签名的顶层绑定：
performTestFromOther
    :: forall p p1.
    (Product p, Product p1, Operation p ~ Operation p1) =>
    p -> p1 -> String
```

相等约束在手写代码中并不常见，但对于理解`GHC`错误消息至关重要。在大多数类型族不一致的情况下，编译器会警告你有一个相等约束（带有`~`的约束）未被遵守。

**数据族**

严格来说，前面的章节并未介绍类型族，而是介绍了一个称为*类型同义词族*的子类。使用此类族时，你需要将已定义别处的类型同时用于参数和返回表达式类型。

还有另一种类型族，称为*数据族*，你可以直接为该族的每个实例列出构造函数，而不是使用另一种类型。例如，`Product`类型类及其`TimeMachine`实例也可以定义如下：

```
class Product p where
    data Operation p
    price :: p -> Float
    perform :: p -> Operation2 p -> String
    testOperation :: p -> Operation2 p

instance Product TimeMachine where
    data Operation TimeMachine = Travel Integer | Park
    price _ = 1000.0
    perform (TimeMachine m) (Travel y) = "Travelling to " ++ show y ++ " with " ++ m
    perform (TimeMachine m) Park = "Parking time machine " ++ m
    testOperation _ = Travel 0
```

不过，类型同义词族和数据族是不可互换的，因为它们具有不同的属性（例如，数据族可以部分应用，而类型同义词族则不能）。

本章中的许多技术应用于 Hackage 库中，以使执行的代码具有更强的保证。你已经在编写 Persistent 的模式描述时使用过关联类型，尽管当时你并未意识到。另一个使用类型级编程的有趣包是`HList`，它允许你创建元素类型不同的列表。

你可以通过运行带有`-ddump-splices`选项的`GHC`来检查由它创建的这些定义。

**数据类型提升与单例**



# 排版后的文本

从版本 7.4.1 开始，`GHC` 包含了一个称为*数据类型提升*的扩展。启用该扩展后，对于项层级上的每个数据类型，类型层级上会创建一组新的类型（即该类型被*提升*）。此外，每个被提升的数据类型都会关联一个新的种类，从而实现更安全的类型层级编程。在本节中，你将了解如何利用这一特性，以及如何使用 `singletons` 包在数据类型之外提升函数。

### 对礼物规则的进一步细化

让我们从头开始实现礼物规则（如果你在阅读时同步编写代码，请新建一个空模块）。但现在，代码不再使用空数据类型来表示 `0` 和后继值，而是采用普通的数据声明，并开启 `DataKinds` 扩展——该扩展启用了数据类型*提升*。代码类似如下：

```
{-# LANGUAGE DataKinds #-}

data Nat = Zero | Succ Nat
```

如果同一文件中包含函数依赖章节中按长度标记的列表声明，代码将顺利编译。提醒一下，以下是 `Vect` 数据类型的定义：

```
{-# LANGUAGE GADTs #-}

data Vect n a where
    VNil :: Vect Zero a
    VCons :: a -> Vect n a -> Vect (Succ n) a
```

似乎你在类型中使用了项层级的数据类型，就像在依赖类型语言中那样！但这会违背 Haskell 语言中类型与项的严格分离。实际上，当 `DataKinds` 扩展启用时，编译器会在类型层级创建数据类型的*副本*。从概念上（并且目前可以这样理解），你可以将包含 `DataKinds` 的源文件视为等同于以下内容：

```
data Nat = Zero | Succ Nat

data Zero
data Succ nat
```

编译器能够区分构造器和类型名称，因为它们存在于不同的世界。在极少数情况下，当编译器无法区分时，你可以使用 `'标识符` 语法显式引用类型层级的 `标识符`。例如，你可以更明确地写出 `Vect` 的定义，说明 `Zero` 和 `Succ` 是提升后的类型：

```
data Vect n a where
    VNil :: Vect 'Zero a
    VCons :: a -> Vect n a -> Vect ('Succ n) a
```

将代码移植到新文件的下一步是声明一个类型族 `Plus`，它将编码加法。你可以从上一节复制代码（包括 `TypeFamilies` 编译指示）。如果你现在查询 `Plus` 的种类，会得到：

```
*> :kind Plus
Plus :: Nat -> Nat -> Nat
```

编译器已推断出正确的种类[¹]。遵循为每个定义添加类型签名以显式化的思路，我们可以为 `Plus` 类型族添加种类注解，以指明参数种类和结果种类：

```
type family Plus (x :: Nat) (y :: Nat) :: Nat where
```

> **注意** 请记住，种类用于对类型进行分类，正如类型对值进行分类一样。在 Haskell 中，如果没有数据类型提升，所有完全应用的数据类型的种类都是 `*`。然而，这个扩展为用户自定义种类打开了大门，如上例所示。

下一步是利用这种新方法。例如，目前我并未明确禁止编写诸如 `Vect Int Char` 这样的类型。但这毫无意义。`Vect` 中第一个变量的可能取值应仅来自 `Nat` 种类（即表示数字的那些值）。你可以在类型声明中显式写出这一点：

```
data Vect (n :: Nat) a where
```

> **注意** 这种情况下，注解并非必需，因为编译器能够推断出 `n` 的种类必须是 `Nat`。但显式说明仍然有意义，至少是为了文档目的，并确保代码的更改不会让编译器推断出不同的类型。

同样的思路应应用于 `Offer`，它的类型参数应仅取类型层级自然数的值。该数据类型的相应细化应声明如下：

```
data Offer a (p :: Nat) where
```

正如你所见，`DataKinds` 扩展为类型层级编程带来了与类型为项层级 Haskell 程序提供的同等安全性。此外，自动提升使得声明用于类型层级编程的类型变得更加容易。然而，种类系统并非与类型系统一样强大（例如，没有类似于*种类类*的东西），但对于大多数类型层级编程来说，这个扩展已经绰绰有余。

### 使用 Singletons 库

`DataKinds` 扩展非常有用，但它并未提供完整的解决方案。你的数据类型可以无缝提升到类型层级，但你仍然需要使用函数依赖或类型族来定义类型层级的函数。如果你正在使用项层级已有的某些功能，这意味着你需要重复代码，并以不同的编程风格实现，这会损害代码的可读性和可维护性。

`singletons` 包为这个问题提供了一个实用的解决方案。利用 Template Haskell 的元编程设施，它可以为你所需的项层级函数创建类型层级的版本。尽管两个世界仍然是分离的，但这个库创造了构造器和函数在两个层级无缝使用的假象。

要开始使用这个包，你必须将其添加为项目的依赖项，并在源文件中导入 `Data.Singletons.TH` 模块。Template Haskell 的展开会阻塞用户类型族和数据类型提升，因此除了元编程扩展外，你还需要在源文件中启用它们，否则代码将拒绝编译。

该模块提供了大量功能，但此处最需要的是 `promote`。使用它，你可以创建数据类型和函数的类型层级版本。函数将使用类型族在类型层级编码，其名称会改为首字母大写。例如，以下是如何提升本章贯穿使用的自然数运算：

```
{-# LANGUAGE GADTs, DataKinds, TypeFamilies, UndecidableInstances #-}
{-# LANGUAGE TemplateHaskell #-}
import Data.Singletons.TH hiding (Min)

$(promote [d|
    data Nat = Zero | Succ Nat
        deriving (Show, Eq)

    plus :: Nat -> Nat -> Nat
    plus Zero y = y
    plus (Succ x) y = Succ (plus x y)

    min :: Nat -> Nat -> Nat
    min Zero _ = Zero
    min _ Zero = Zero
    min (Succ x) (Succ y) = Succ (min x y)
    |])
```

> **注意** 从 `[d|` 开始到 `|]` 结尾的代码块内的内容必须缩进才能正常工作。在使用 `singletons` 时请务必检查这一点。

#### Singletons 前奏

在本节中，我们定义了自己的提升自然数版本以及针对它们的若干运算。然而，这并非必要，因为 `singletons` 包在类型层级包含了 Haskell 前奏的一个相当完整的副本。你可以在 `Data.Singletons.Prelude` 模块中找到它。

### 强制执行持续时间规则

既然你现在能够在类型层级复用大部分常规的 Haskell 知识……

[¹]: 在较旧版本的 GHC 中，种类默认总是 `*`，你必须更显式地指定。



#### 通过提升实现层级

你可能正在考虑编码一个更复杂的不变量：持续时间规则。为此，让我们为时间范围创建一个数据类型。需要处理三种情况：仅在结束端开放的范围（这意味着优惠从某个时间点开始适用，例如，无限范围就是从 0 开始的开放范围）；具有起点和终点的封闭范围；以及空范围——这是需要禁止的范围。作为进一步示例，让我们使用提升机制定义一个类型层面的 `Infinite` 范围。这段代码使用了上一节中提升后的 `Nat` 功能：

```haskell
$(promote [d|
data Range = Empty | Open Nat | Closed Nat Nat
infinite :: Range
infinite = Open Zero
|])
```

现在，让我们创建在应用 `Offer` 数据类型的 `From` 和 `Until` 构造器时将最终调用的类型函数。对于第一种情况，函数将是 `restrictFrom`，它应接受限制前优惠可用的天数范围以及优惠起始日的新时间点作为参数。这段代码有点长，但理解起来应该很直接。

```haskell
$(promote [d|
data Comparison = Less' | Equal' | Greater'
compare' :: Nat -> Nat -> Comparison
compare' Zero Zero = Equal'
compare' Zero (Succ _) = Less'
compare' (Succ _) Zero = Greater'
compare' (Succ x) (Succ y) = compare' x y

restrictFrom :: Nat -> Range -> Range
restrictFrom _ Empty = Empty
restrictFrom n (Open f)
  = restrictFrom1 n f (compare' n f)
restrictFrom n (Closed f t)
  = restrictFrom2 n f t (compare' n f) (compare' n t)

restrictFrom1 :: Nat -> Nat -> Comparison -> Range
restrictFrom1 n _ Greater' = Open n
restrictFrom1 _ f Equal' = Open f
restrictFrom1 _ f Less' = Open f

restrictFrom2 :: Nat -> Nat -> Nat -> Comparison -> Comparison -> Range
restrictFrom2 _ _ _ Greater' Greater' = Empty
restrictFrom2 _ _ _ Greater' Equal' = Empty
restrictFrom2 n _ t Greater' Less' = Closed n t
restrictFrom2 _ f t Equal' _ = Closed f t
restrictFrom2 _ f t Less' _ = Closed f t
|])
```

**注意**：我在某些名称末尾添加了撇号，以将它们与单例序曲中的名称区分开来。

几乎任何对单例的使用都会导致启用 `UndecidableInstances` 扩展。这是因为当你有嵌套的类型函数时，编译器无法证明你创建的类型函数总会终止执行。由于在 `restrictFrom` 内部调用了 `compare`，这种嵌套出现在提升后的类型函数中。然而，如果你知道你编写的函数会终止，那么安全地取消该限制并告诉编译器在不进行进一步终止检查的情况下接受该函数是可以的。

为你的优惠标记持续时间信息的第一步，是用一个之前提升过的 `Range` 种类的新类型变量来扩展初始类型。为了保持示例简洁，我将使用原始的 `Offer` 数据类型，而不是用礼物数量标记的那个。GADT 的声明如下：

```haskell
data Offer a (r :: Range) where
```

优惠的基本组合子（礼物和折扣）默认具有无限持续时间。要编写它们，你可以使用之前提升过程中创建的 `Infinite` 类型函数。

```haskell
Present          :: a -> Offer a Infinite
PercentDiscount  :: Float -> Offer a Infinite
AbsoluteDiscount :: Float -> Offer a Infinite
```

作为初步尝试，你可以如下编写时间限制 `From`：

```haskell
From :: (n :: Nat) -> Offer a d -> Offer a (RestrictFrom n d)
```

然而，这会让编译器非常不满，并显示以下类型错误：

```
src/Chapter13/CheckDurationPromotion.hs:
    Expected a type, but `(n :: Nat)' has kind `Nat'
    In the type `(n :: Nat)'
    In the definition of data constructor `From'
    In the data declaration for `Offer'
```

问题在于你不能在构造器中使用提升后的种类；只允许使用 `*` 类型的类型。特别是，禁止使用 `Nat`。

幸运的是，有一种构造可以帮助你克服这个困难。其思路是创建一个常规数据类型，它携带你需要的类型层面数字作为标签。通过这种方式，你可以在运行时使用一个值，而标签提供类型层面的信息。这种数据类型对于每个可能的标签只有一个可能的值。因此，它们被称为*单例数据类型*。例如，对应于提升后种类 `Nat` 的单例类型 `SNat` 的写法如下：

```haskell
data SNat (n :: Nat) where
  SZero :: SNat Zero
  SSucc :: SNat n -> SNat (Succ n)
```

根据此类型的构造方式，给定一个 `Nat` 种类的类型，只可能有一个 `SNat` 的值。例如，`SNat (Succ (Succ Zero))` 的唯一居民是 `SSucc (SSucc SZero)`。因此，你如愿地将对应 2 的类型反映为运行时值。如果你查看 GHCi 的输出，你可以注意到对提升后构造器的显式引用，它们前面带有 `'` 符号。

```
*Chapter13.CheckDurationPromotion> :t SSucc (SSucc SZero)
SSucc (SSucc SZero)
  :: SNat ('Succ ('Succ 'Zero))
```

下一步是在构造器 `From` 中使用这个单例类型，该构造器只使用 `*` 种类的值作为运行时参数。注意，你是如何从 `SNat` 的参数访问类型层面数字 `n` 的。

```haskell
From :: SNat n -> Offer a d -> Offer a (RestrictFrom n d)
```

另一个简单的构造涉及从 `SNat` 单例数据类型返回到提升前的初始 `Nat` 数据类型。一旦转换完成，你就拥有了一个可以在常规函数中使用的运行时值。以下代码定义了该转换，并用它来打印优惠限制：

```haskell
toNat :: SNat n -> Nat
toNat SZero = Zero
toNat (SSucc n) = Succ (toNat n)

printDateRestriction :: Offer a r -> String
printDateRestriction (From n _) = "From " ++ show (toNat n)
printDateRestriction (Until n _) = "Until" ++ show (toNat n)
printDateRestriction _           = "No date restriction"
```

同样，针对一个被提升的数据类型创建单例类型只是样板代码。`singletons` 库包含了 `singletons` 的另一个函数，它取代了 `promote`，并在提升数据类型和函数的同时生成单例类型。例如，如果你想自动生成 `SNat`，可以在源文件中包含以下内容：

```haskell
{-# LANGUAGE ScopedTypeVariables #-}
{-# LANGUAGE EmptyCase #-}
{-# LANGUAGE InstanceSigs #-}
$(singletons [d|
  data Nat = Zero | Succ Nat
    deriving (Show, Eq)
  |])
```

此外，`singletons` 库包含一个 `SingI` 类型类，只有一个函数 `sing`。此函数的目的是，给定对应的提升后数据类型，创建单例类型的唯一值。通过这种方式，你不必像之前使用 `SNat` 那样编写构造器。例如，类型层面前四个自然数对应的居民可以这样编写：

```haskell
zero  :: SNat Zero
zero  = sing  -- 结果为 SZero

one   :: SNat (Succ Zero)
one   = sing  -- 结果为 SSucc SZero

two   :: SNat (Succ (Succ Zero))
two   = sing  -- 结果为 SSucc (SSucc SZero)

three :: SNat (Succ (Succ (Succ Zero)))
three = sing  -- 结果为 SSucc (SSucc (SSucc SZero))
```

`singletons` 包还提供了一个用于从单例类型转换到常规数据类型的类型类。它叫做 `SingE`，有一个单一函数 `fromSing`。你可以使用该函数将单例 `three` 转换为项层面的 `Nat`，而不是自己编写的 `toNat` 函数。

```
*Chapter13.CheckDurationPromotion> fromSing three
Succ (Succ (Succ Zero))
```

完整的 `Offer` 数据类型还剩一些构造器。练习 13-10 要求你完成这项工作。

##### 练习 13-10：使用单例的优惠



# 排版处理结果

将剩余的构造函数添加到`Offer`数据类型中：`Restrict`应保持其持续时间；`Until`应以类似于`From`的方式更改持续时间；`Both`、`BetterOf`和`If`必须计算包含两个参数的最小持续时间范围（即交集）。此时，您可以使用`Offer`来构建一个完整的要约并计算其范围。

```haskell
*> let one = SSucc SZero -- 构建单例 1
*> let three = SSucc (SSucc (SSucc SZero)) -- 构建单例 3
*> :t let p = Present 'a' in Both (From one p) (BetterOf p (Until three p))
```

```haskell
let p = Present 'a' in Both (From one p) (BetterOf p (Until three p))
:: Offer Char ('Closed ('Succ 'Zero) ('Succ ('Succ ('Succ 'Zero))))
```

**类型级字面量**

`GHC`提供了额外的功能，用于使用自然数或字符串来标记类型。如果启用`TypeOperators`扩展并导入`GHC.TypeLits`模块，您可以在需要`Nat`（自然数）或`Symbol`（字符串）类型的地方使用数字和字符串字面量。

## 第 13 章 用于描述要约的强类型

使用这些字面量，`Vect`数据类型本可以声明如下：

```haskell
data Vect n a where
  VNil :: Vect 0 a
  VCons :: a -> Vect n a -> Vect (n + 1) a
```

注意，该模块只提供了对自然数的一小部分操作，即加法、乘法和幂运算，以及一个用于编码两个类型级数字是否小于等于关系的类型类。

单例类型结束了 Haskell 中类型级编程的鸟瞰视角。项级数据类型与函数、它们对应的提升类型与种类以及单例类型之间的关系很微妙，但每一种都有其用途：

- `data`和`function`声明表达了如何创建 Haskell 可以在运行时用来计算的值。
- 提升的数据类型与种类，以及表示为函数依赖（FD）或类型族（TF）的类型级函数，在编译时求值，并允许您用更强的类型标记值，从而引入额外的不变性。
- 单例类型是连接两个世界的桥梁。当您需要一个应该在运行时也被反映的类型级值时，您应该使用它们。

练习 13-11 提供了一个关于不同领域的练习，以帮助您更好地理解这些关系。

**练习 13-11. 矩形与包围盒**

对于此练习，您将使用以下数据类型，它代表由矩形构建的图像。`Rect`构造函数表示单个矩形，然后您可以组合图像（使用`Union`）、仅取公共部分（使用`Intersection`），或者将多个副本排成一行（使用`Replicate`）。

```haskell
data Rectangle = R { topLeft :: (Nat, Nat), bottomRight :: (Nat, Nat) }
data Image = Rect Rectangle
           | Union Image Image
           | Intersection Image Image
           | Replicate Nat Image
```

您必须用它们的包围盒来标记图像，即包含整个图像的最小矩形。例如，如果您有从`(1,0)`到`(5,4)`的矩形与从`(0,1)`到`(3,2)`的矩形的并集，则包围盒是`(0,0)`到`(5,4)`。您可以在纸上画出来以确信这一点。

类型级计算应使用来自`singletons`包的技术来开发。仔细考虑哪些地方需要单例类型。

### 总结

在本章中，您在设计一个用于表示“时间机器商店”要约的领域特定语言时，探索了 Haskell 类型系统的许多高级特性。

- 本章介绍了*外部/独立*和*内部/嵌入式*领域特定语言的概念，以及*深嵌入*和*浅嵌入*之间的区别。
- *广义代数数据类型*允许数据类型的构造函数构建具有不同类型的值；您利用这一额外功能创建了类型安全的表达式。
- 您了解了用一些额外信息*标记*类型的概念，这使得您可以在编译时检查更强的不变性。
- 您探索了在 Haskell 中进行*类型级编程*的几种可能性，包括*函数依赖*、*类型族*和*数据类型提升*。在这方面，Haskell 的主要特点是项世界与类型世界之间的分离。
- 函数依赖和*关联类型*细化了 Haskell 中的类型类机制，本章对此进行了介绍。
- *数据类型提升*和`singletons`库使得您可以将声明从项级移动到类型级。此外，它扩展了*种类系统*，以在 Haskell 中提供更安全的类型级编程。

---

## 第 14 章 使用属性解释要约

本章继续上一章的工作，创建一个用于表达“时间机器商店”要约的 DSL。您可能记得，深嵌入被选为在 Haskell 中建模要约语言的方式。一种深嵌入语言被分为其*语法*（表示为一组 Haskell 数据类型）和其*解释*（负责为语言中的每个值赋予含义）。在此示例中，要约的解释可以是一个函数，给定产品列表和价格，应用要约和折扣，返回新价格。

原则上，解释可以被定义为对 DSL 值进行操作的普通 Haskell 函数。然而，几乎您能给出的每种解释都遵循一组模式。因此，考虑这些模式并构建一个能更好定义解释的概念模型是很有趣的。这就是*属性文法*为您所做的。然后，您可以使用一个工具来生成与属性文法对应的 Haskell 代码，从而免去编写大量样板代码的工作。特别是，本章大部分时间将用于探讨使用乌得勒支大学属性文法编译器（UUAGC）进行编程。

除了普通编程，本章您还将考虑属性文法与其他 Haskell 概念（例如单子）之间的关系。您将重新回顾第 3 章中*折纸编程*的思想，并将其应用于一般数据类型（而不仅仅是列表）。最后，我将介绍*数据类型泛型编程*的概念，它允许我们创建能够以统一方式在许多不同数据类型上工作的算法。

© Alejandro Serrano Mena 2022  
A. Serrano Mena, *Practical Haskell*, https://doi.org/10.1007/978-1-4842-8581-7_14

### 解释与属性文法

在本节中，您将学习属性文法。为辅助学习，先为一个简单语言用 Haskell 给出解释，然后使用属性重新处理该语言。

#### 一个简单的解释

让我们考虑一个简单的语言，它只包含三个用于构建其表达式的组合子。假设您有一个基本的`AmountOf`，带一个字符参数，然后是两表达式的加法和乘法。让我们用简单的 Haskell 数据类型来表达该语言。

```haskell
data Expr = Plus Expr Expr
          | Times Expr Expr
          | AmountOf Char
```

该数据类型的预期解释由一个字符串参数化，并返回一个数字作为结果。当遇到`AmountOf`时，计算给定类型字符的数量。其他两个组合子仅执行其子表达式中数字的求和或乘法。此解释对应的 Haskell 代码很容易编写。

```haskell
meaning :: Expr -> [Char] -> Int
meaning (Plus l r) p = meaning l p + meaning r p
meaning (Times l r) p = meaning l p * meaning r p
meaning (AmountOf c) p = length $ filter (== c) p
```

#### 介绍属性文法



# 用属性解释 offer（第 14 章）

上一节的解释非常简单，但仍包含大量模板代码。该定义的递归性质通过子表达式上调用 `meaning` 显式体现，且 `p` 列表必须贯穿整个函数。

*属性文法*为编写解释（以及后面将看到的许多其他函数）提供了更高层次的模型，专注于使用和生成的数据，让你不必思考信息流相关的所有细节。因此，你的代码将变得更易维护。

![](img/index-490_1.jpg)

此外，属性文法有助于代码的模块化。你可以将解释分为多个部分（甚至可以放在多个文件中），然后让属性文法系统将它们合并起来，用最少的遍历次数从数据类型计算出所需的所有信息。

属性文法的主要缺点是它拥有与普通 `Haskell` 不同的计算模型（尽管集成很紧密）。如你将在本章所见，用 `Haskell` 术语理解属性文法并不困难，因此这个缺点不应阻止你使用它们。

让我们回到表达式示例。如果你使用的是属性文法而非普通 `Haskell`，你会用不同的方式思考这个解释。

从属性文法的角度看，你的数据类型是一棵*树*，其节点内部保留着某些*属性*。在这个示例中，属性将是你正在探索的字符串和解释的结果。

仔细看，你会发现这些信息是不同的。一方面，要探索的字符串作为参数从每个表达式传递到其子表达式。你说这个属性是从表达式*自上而下*流动的。另一方面，表达式各点的数值结果是通过考虑子表达式的结果并以某种方式组合它们构建的。因此，在这个案例中，信息流是*自下而上*的。图 14-1 展示了信息流。

***图 14-1.** `AmountOf 'a' Plus (AmountOf 'b' Times ÀmountOf 'c')` 的树和属性*

用属性文法的术语来说，数值结果是*综合属性*，而要探索的字符串是*继承属性*。这些名称粗略反映了不同的流向，这也是两者之间的重要区别。要将此解释定义为属性文法，如下例所示，你需要以下三条信息：

1. 树中可能的节点类型。这是通过定义一组数据类型来完成的，其中每个构造器代表一种节点。
2. 要计算的属性及其是继承属性还是综合属性。
3. 对于继承属性，如何将信息从父节点传递到子节点；对于综合属性，如何根据子节点计算其值。

*属性文法系统*的目的是获取所有这些信息，并生成必要的代码来计算每个节点处属性的最终值。

在这里，你可以看到使用属性文法与直接在 `Haskell` 中编写解释相比的主要优势，因为属性文法系统会自动处理以下事项：

- 当属性需要以比简单自上而下或自下而上更复杂的方式传输时（例如在兄弟节点之间），`Haskell` 代码可能变得相当复杂。但用属性文法，这种行为可以声明式地表达，系统会负责跟踪它。
- 有时，一个属性的值依赖于另一个属性。这意味着必须以某种方式对属性进行排序，以便整个计算能够进行（可能需要对树进行多次遍历）。



# 第 14 章：解释带属性的规约

相同的语法树。属性文法系统会自动（且在许多情况下以最优方式）执行此排序，因此您无需考虑顺序。

`Hackage` 在其软件包仓库中包含了几种属性文法的实现。一个选择是使用 `Happy`，它是 Haskell 平台自带的解析器生成器，并且在其文法中支持属性。`Happy` 是一个外部工具，用于预处理文法描述并生成解析所需的 Haskell 代码。

`AspectAG` 是一个将属性文法嵌入 Haskell 内部的库。因此，在编译之前无需额外的构建步骤。它是在 Haskell 内部处理属性文法的一个有趣选择，但缺点是需要大量类型级编程才能使其工作。

本章将要介绍的工具是*乌得勒支大学属性文法编译器*（UUAGC）。与 `Happy` 类似，它是一个从文法描述生成 Haskell 代码的预处理器。但与 `Happy` 不同的是，UUAGC 专门专注于定义属性文法。因此，在这种情况下，属性文法形式体系与 UUAGC 代码之间的关联更加明确，使其成为学习这些文法的更好选择。

### 安装 UUAGC

UUAGC 可在 Hackage 上获取，因此您只需执行常用命令即可将其安装到系统中。

```
$ cabal install uuagc
```

按照这些说明操作，您还会安装与 Cabal 的集成，该集成位于 `uuagc-cabal` 包中。在接下来的章节中，您将使用 `uuagc-cabal` 来构建属性文法。

遗憾的是，在撰写本文时，UUAGC 无法在最新的 GHC 9.x 系列上运行，因此您可能需要在 Cabal 命令中添加 `--with-compiler=ghc-8.10.7` 以使用较早版本。不过，该工具生成的代码可在所有版本上运行。

### 您的第一个属性文法

现在让我们创建与上一节中介绍的简单数值表达式对应的属性文法。源文件需遵循两个约定：UUAGC 源文件以 `.ag` 结尾，并且文件必须位于遵循模块名称的文件夹结构中。这些约定遵循 Haskell 的规则。在本例中，模块将是 `Chapter14.Simple`，因此文件应位于 `src/Chapter14/Simple.ag` 中。

### 综合结果

在上一节中，介绍了定义属性文法所需的三个信息片段。在使用 UUAGC 编程时，每个信息片段都单独声明。第一个是属性所引用的数据类型的声明。其语法与 Haskell 的 `data` 非常相似，但有两个不同之处：

1.  数据类型名称之后不应出现等号。相反，每个构造函数的声明必须以竖线 `|` 开头。
2.  构造函数的参数都必须命名，就像 Haskell 中的记录一样。但是，字段周围不应使用方括号。

此外，当使用类型变量或复合类型时，它们必须放在 `{` 和 `}` 中。这会告诉 UUAGC 将括号中的内容解析为常规 Haskell 代码，而不是属性文法。考虑到所有这些差异，表达式的数据类型如下所示：

```
data Expr
  | Plus  left :: Expr  right :: Expr
  | Times left :: Expr  right :: Expr
  | AmountOf c :: Char
```

**注意**：UUAGC 支持两种语法。本章示例中使用的语法因其与 Haskell 语言的相似性而被称为“Haskell 语法”。“经典语法”与 Haskell 语法截然不同；您可以在 UUAGC 代码中发现它，因为所有关键字都大写。

下一步是声明每个节点将拥有的属性。在 UUAGC 中，所有表示同一数据类型构造函数的节点都包含相同的属性。



指定此操作的语法是使用 `attr` 关键字，后跟您要添加属性的数据类型名称。然后，您必须为每个属性包含一行，该行以 `inh` 或 `syn` 开头，分别取决于您要创建继承属性还是综合属性，接着是属性名称及其类型。

此示例中的属性有一个自上而下流动的 `String` 类型和一个被综合的数值结果：

```
attr Expr
inh string :: String
syn result :: Int
```

最后，您需要根据其他属性以及构造函数内部的参数来指定属性的计算方式。这被称为属性的语义，并通过 UUAGC 源文件中的 `sem` 块来指定。该块以数据类型的名称开头，然后是要描述的每个构造函数对应的块。每个块都包含与该节点每个属性定义相关的代码。

每个构造函数的右侧遵循普通的 Haskell 语法，但有三个语法上的修改：

1.  访问子节点属性的值使用语法 `node.attribute`。特殊名称 `lhs` 被保留用于引用当前节点的*父节点*。父节点的概念在 Haskell 代码中不存在，所以让我们通过一个例子来说明。假设你有一个如下形式的值 `Plus (AmountOf 'a') (AmountOf 'b')`，即一个父节点 `Plus` 带有两个子节点 `AmountOf`。在每个节点上，都会处理 `string` 和 `result` 属性。从 `AmountOf 'a'` 的角度来看，`lhs.string` 引用的是父节点中的属性，即 `Plus` 节点中 `string` 属性的值。
2.  在每个属性声明的右侧，对其他属性或构造函数参数的引用前面必须加上 `@` 符号。
3.  UUAGC 使用缩进来界定代码块。然而，你可以要求预处理器将一段代码保持原样，通过用 `{` 和 `}` 将其包裹起来。

具体来说，这个约定意味着综合属性的声明必须类似于 `lhs.attribute = ...`，因为你是在父节点中定义该属性的值。

在这种情况下，含义函数可以转化为以下的 `sem` 块：

```
sem Expr
  | Plus  lhs.result = @left.result + @right.result
  | Times lhs.result = @left.result * @right.result
  | AmountOf lhs.result = { length $ filter (== @c) @lhs.string }
```

### 在你的包中集成 UUAGC

如前所述，UUAGC 不是一个库，而是一个适用于 Haskell 代码的预处理器。这意味着你编写的属性文法不能直接被 GHC 或任何其他 Haskell 编译器编译；相反，它们需要通过 UUAGC 转换为 Haskell 源代码。你可以在每次属性文法更改时手动进行转换，但更好的做法是告诉 Cabal 你正在使用 UUAGC，让工具来处理有更改的预处理文件，同时由它来负责哪些文件需要重新编译。

首先，创建一个包含可执行模块的新包。按照前面章节的惯例，我将包命名为 `chapter14`，可执行文件将命名为 `uuagc-examples`。对应于该可执行文件的 Cabal 模块内容如下：

```
executable uuagc-examples
  hs-source-dirs: src
  build-depends: base >= 4
  ghc-options: -Wall
  other-modules: Chapter14.Simple
  main-is: Main.hs
  default-language: Haskell2010
```

下一步是告诉 Cabal 在编译前调用预处理器。这可以通过使用 Cabal 使用钩子自定义构建的能力来实现。为此，在你的项目根目录下创建一个名为 `Setup.hs` 的新文件，内容如下：

```
import Distribution.Simple
import Distribution.Simple.UUAGC (uuagcLibUserHook)
import UU.UUAGC (uuagc)

main = defaultMainWithHooks (uuagcLibUserHook uuagc)
```



# 排版后的文本

此外，你还需要告知 Cabal 如何构建这个 `Setup.hs` 文件，特别是构建时依赖项是什么。这可以通过在 `chapter14.cabal` 文件中添加另一个章节来实现：

```
custom-setup

setup-depends:

base, Cabal, uuagc, uuagc-cabal
```

最后一步是告诉 UUAGC 哪些文件需要由其处理，以及它应应用哪些编译选项。为此，请在项目根目录（与 `.cabal` 和 `Setup.hs` 文件同级）中创建一个 `uuagc_options` 文件，内容如下：

```
file : "src/Chapter14/Simple.ag"

options : data, semfuns, catas, pretty, wrappers, rename,

module "Chapter14.Simple", haskellsyntax, signatures
```

请注意，你需要在 `file` 字段中包含属性文法的路径，以及将要创建的模块名称（在本例中为 `Chapter14.Simple`）。

此外，如果你想使用本章示例中展示的“Haskell 语法”，请务必始终包含 `haskellsyntax` 选项。

完成所有这些准备后，你可以运行 Cabal 来构建项目。输出会与平时略有不同，因为你使用了自定义设置脚本，并且 UUAGC 正在预处理你的文件。以下是输出的示例，但在你的系统上可能会因版本不同而略有差异：

```
$ cabal configure

Resolving dependencies...

[1 of 1] Compiling Main ( Setup.hs, dist/setup/Main.o )

Linking ./dist/setup/setup ...

Configuring chapter14-0.1...

$ cabal build

Building chapter14-0.1...

Preprocessing executable 'uuagc-examples' for chapter14-0.1...

Building executable 'uuagc-examples' for chapter14-0.1...

...

Linking dist/build/uuagc-examples/uuagc-examples ...
```

# 第 14 章 使用属性文法解释报价

对于每个需要编译的新属性文法，你必须在 `uuagc_options` 文件中添加一对新行来定义它。这种方法的好处在于，Cabal 会负责仅重新构建已更改的部分，并且在非必要情况下不会调用预处理器。

### UUAGC 代码生成

默认情况下，UUAGC 利用惰性求值来执行属性文法。但你也可以指示它优化代码。在这种情况下，会调度经过树的特定访问序列，从而生成更严格的代码。

本章重点介绍 UUAGC 与 Haskell 的结合使用。但预处理器也可以为其他函数式语言生成代码，包括 OCaml 和 Clean。在这些情况下，右侧应使用相应的后端语言编写，而非 Haskell。

### 执行属性文法

当然，如果你无法在自己的 Haskell 代码中调用属性文法，那么编写和编译它就毫无用处。根据提供给 UUAGC 的选项，预处理器会生成几个函数和数据类型，供你在利用属性文法时使用：

- 文法中的数据声明会转换为 Haskell 中的数据声明，但构造函数会以数据类型名称作为前缀，在本例中为 `Expr`。如果你希望构造函数按文法中编写的方式显示，请不要在 UUAGC 中使用 `rename` 选项。但在这种情况下，你需要注意避免构造函数名称冲突。

- 数据类型 `Inh_Expr` 和 `Syn_Expr` 表示 `Expr` 数据类型每个节点上的继承属性和综合属性。两者都被声明为记录，字段名称也包含属性名称及其所在记录的类型。在此示例中，名称简化为 `string_Inh_Expr` 和 `result_Syn_Expr`。

- 函数 `sem_Expr` 将数据类型的值转换为一个函数，该函数将初始继承属性作为参数，并返回综合属性的元组。然而，你得到的函数可能以任意顺序排列属性，因此通常的做法是使用



`wrap_Expr`函数，该函数将属性记录作为参数。

例如，一个执行属性语法计算操作以获取`Expr`数据类型树根中综合值的函数，其定义如下。请注意，此函数应位于与属性语法定义本身 *不同的文件* 中，因此你需要导入由`UUAGC`生成的模块。

```
import Chapter14.Simple

executeExpr :: Expr -> String -> Int
executeExpr e s =
  let syn = wrap_Expr (sem_Expr e) (Inh_Expr s) -- 返回 Syn_Expr
  in result_Syn_Expr syn
```

现在你可以使用该函数测试你的属性语法。

```
*Chapter14.Simple> :{
*Chapter14.Simple| let e = Expr_Times (Expr_AmountOf 'e')
*Chapter14.Simple|       (Expr_Plus (Expr_AmountOf 'a')
*Chapter14.Simple|          (Expr_AmountOf 'o'))
*Chapter14.Simple| in executeExpr e "hello"
*Chapter14.Simple| :}
```

### 表达式解释

现在让我们转向一个更大的属性语法。此处的重点是报价单中的条件表达式。目标是获得一个函数，该函数接收一个表达式和一个产品列表，返回将该表达式应用于该列表的结果。

**第 14 章 使用属性解释报价单**

#### 使用属性语法

在简单数值表达式的示例中，你已经了解了`UUAGC`如何分离定义完整属性语法所需的三部分信息。第一个块定义了将要计算属性的基础数据类型。以下代码是对前一章中`Expr`数据类型的直接翻译。

请注意，为了保持代码稍短，此处只包含数值之间的一种布尔比较。

```
data Expr a
  | AmountOf product :: {a}
  | PriceOf product :: {a}
  | TotalNumberOfProducts
  | TotalPrice
  | IVal val :: Int
  | FVal val :: Float
  | Plus right :: (Expr {a}) left :: (Expr {a})
  | Times right :: (Expr {a}) left :: (Expr {a})
  | LessThan right :: (Expr {a}) left :: (Expr {a})
  | Or right :: (Expr {a}) left :: (Expr {a})
  | And right :: (Expr {a}) left :: (Expr {a})
  | Not inner :: (Expr {a})
```

**注意**：要编译此属性语法，你需要为`ghc`启用`ScopedTypeVariables`扩展。最简单的方法是在`Cabal`配置段落中添加类似`extensions: ScopedTypeVariables`的行。

在这个案例中，我将回到表达式结果的简单建模。三个不同的属性将分别以整数、浮点数或布尔值的形式保存表达式的结果。在任何时刻，只有一个分量持有`Just`值，而其他分量则为`Nothing`。正如你在前一章所学，你可以使用`GADT`来细化`Expr`的定义，从而避免这种元组结构。然而，本章的重点在于属性语法，因此我们尽量保持类型简单。表达式的结果依赖于子表达式，因此该属性应为综合属性。

**第 14 章 使用属性解释报价单**

除了计算结果，你还需要在产品列表之间进行传递，因为构造器`AmountOf`、`PriceOf`、`TotalAmountOfProduct`和`TotalPrice`需要该信息。在属性语法设置中，该信息将通过一个继承属性来表示。`Expr`的属性集声明如下：

```
attr Expr
  inh products :: {[(a, Float)]}
  syn intValue :: {Maybe Int}
  syn fltValue :: {Maybe Float}
  syn boolValue :: {Maybe Bool}
```

**注意**：请记住，诸如`[(a, Float)]`或`Maybe Bool`之类的复合类型必须写在括号内，以防止`uuagC`将它们解析为特殊的属性语法语法。

遵循本节中的示例，让我们为`Expr`编写`sem`块。此处的初始声明稍显复杂，因为你需要声明表达式中的元素是`Eq`类型类的实例，以便能够定义操作。因此，声明如下：

```
sem Eq {a} => Expr
```



# 一个简单的构造器是`TotalNumberOfProducts`

一个简单的构造器是`TotalNumberOfProducts`。在这种情况下，唯一具有具体值的属性应该是整数属性；其余属性应被赋予`Nothing`值。由于此类节点没有任何子节点，因此无需为继承的`products`属性添加任何代码。完整代码如下所示：

```
| TotalNumberOfProducts lhs.intValue = Just $ length @lhs.products

lhs.fltValue = Nothing

lhs.boolValue = Nothing
```

# 一个更复杂的例子是`Plus`构造器

一个更复杂的例子是`Plus`构造器。在这种情况下，整数和浮点数值应该被更新，但只有当两个子表达式也都取`Just`值时，每个值才应取`Just`值。你可以利用`Maybe`的`Applicative`实例简洁地实现这一点。以下代码定义了`Plus`构造器的综合属性。继承属性的代码也很直观，因为它只将节点的`products`值复制给其子节点。

```
| Plus lhs.intValue = {(+) <$> @right.intValue <*> @left.intValue }

lhs.fltValue = {(+) <$> @right.fltValue <*> @left.fltValue }

lhs.boolValue = Nothing

right.products = @lhs.products

left.products = @lhs.products
```

有了这些示例，其余情况应该很容易编写。练习 14-1 要求你完成此项工作。

**练习 14-1. 完整表达式属性文法**

完成`Expr`的`sem`块中剩余的情况。提示：以前面的示例为模板，要么对`products`列表执行某些计算，要么使用`Applicative`语法组合子表达式的值。

例如，一个执行属性文法计算动作以获取`Expr`数据类型树根节点综合值的函数如下所示：

```
executeExpr :: Ord a => Expr a -> [(a,Float)]
-> (Maybe Int, Maybe Float, Maybe Bool)
executeExpr e products =
    let syn = wrap_Expr (sem_Expr e) (Inh_Expr products) -- 返回 Syn_Expr
    in ( intValue_Syn_Expr syn
       , fltValue_Syn_Expr syn
       , boolValue_Syn_Expr syn )
```

你可以使用该函数测试你的属性文法。

```
*Chapter14.Expr> :{
*Chapter14.Expr| let e = Expr_And
*Chapter14.Expr|   (Expr_AmountOf 'a' Expr_LessThan Expr_IVal 2)
*Chapter14.Expr|   (Expr_FVal 300.0 Expr_LessThan Expr_TotalPrice)
*Chapter14.Expr| p = [('a',15.0), ('b',400.0)]
*Chapter14.Expr| in executeExpr e p
*Chapter14.Expr| :}
(Nothing,Nothing,Just True)
```

# 预计算某些值

`Expr`的属性文法运行良好，但可以在性能方面进行优化。在前面的代码中，每当遇到`TotalNumberOfProducts`或`TotalPrice`构造器时，都必须遍历整个产品列表。由于这些基本组合子在表达式中相当常见，因此缓存结果以便在需要时重用是很有用的。让我们看看如何在属性文法中实现这种缓存。

处理这种情况最常见的方法是添加一个只有一个构造器的数据类型，该构造器包装整个表达式树。这种数据类型通常称为`Root`。以下是其定义，并加上推导`Show`类型类实例的指示，因为检查这些树会很有意义：

```
data Root a
    | Root expr :: (Expr {a})
    deriving Root Expr : Show
```

**注意：** 添加额外的`Root`数据类型仅仅是一种用于初始化继承属性的约定。在许多情况下，并不需要它，而且你当然可以使用不同于`Root`的名称。

预计算的值将存储在`numberOfProducts`和`totalPrice`属性中。这些属性必须从树的根节点自上而下传递。因此，它们必须是`Expr`数据类型的继承属性。此外，如果你想从`Root`中取回计算结果，你必须包含与`Expr`相同的综合属性。文法的`attr`部分应修改如下：

```
attr Root Expr
    inh products :: {[(a, Float)]}
    syn intValue :: {Maybe Int}
    syn fltValue :: {Maybe Float}
    syn boolValue :: {Maybe Bool}

attr Expr
    inh numberOfProducts :: Int
    inh totalPrice :: Float
```

请注意 UUAGC 如何允许你在同一个声明中包含多个共享属性的数据类型。要使用此功能，只需在`attr`关键字后包含所有数据类型。在此示例中，`products`、`intValue`、`fltValue`和`boolValue`属性针对`Root`和`Expr`数据类型都进行了声明。

最后，你需要添加计算规则。根据上一节的文法，从`Root`计算`Expr`新继承属性的规则非常直接。

```
sem Eq {a} => Root
    | Root expr.numberOfProducts = length @lhs.products
           expr.totalPrice = foldr (\(_,p) x -> p + x) 0.0 @lhs.products
```

现在，你可能期望会有额外的声明来在`Expr`内部传递新的继承属性，并将来自`Expr`的综合属性取出保存到`Root`中。好消息是，这些完全不需要。UUAGC 有一些内置规则，在你未指定如何计算某个属性时会自动触发。对于继承属性，计算通过将值从父节点复制到其子节点来进行。对于综合属性，结果取自某个子节点。（如果你需要合并来自多个子节点的信息，还有其他类型的规则；你将在下一节中了解它们。）这些规则统称为*复制规则*，因为它们处理了属性被复制的简单情况。前面文法中继承的`products`属性的流动无需指定；此规则会自动处理。

需要改变的一点是那些需要优化的构造器中综合属性的计算。它们不应每次都计算结果，而应使用来自`Root`的预计算值。例如，`TotalNumberOfProducts`应修改如下：

```
| TotalNumberOfProducts lhs.intValue = Just @lhs.numberOfProducts
           lhs.fltValue = Nothing
           lhs.boolValue = Nothing
```

其核心思想是，每当需要为属性计算的其余部分初始化某些值时，将整个树包装在一个只有一个构造器的数据类型中非常有用，该构造器的`sem`块中包含这些初始化操作。

# 一种不同的（单子）视角

在学习新概念时，将其与你已经熟悉的概念联系起来是很有用的。你已经看到了属性文法是如何在尝试声明式地定义信息流动时产生的。在第一个简单的解释中，函数的参数变成了继承属性，而结果的元组对应着综合属性。在第 [6](https://doi.org/10.1007/978-1-4842-8581-7_6) 和 [7](https://doi.org/10.1007/978-1-4842-8581-7_7) 章中，使用了另一个不同的概念来以这种方式传递信息：`Reader`和`Writer`单子。

事实上，你可以使用单子框架来表达本节开发的属性文法。我将演示如何做到这一点。请注意，本节的代码独立于属性文法，应写在另一个文件中，该文件应包含上一章中`Expr`数据类型的定义。

首先，你需要解决一个小技术问题：`Writer`中使用的类型必须是幺半群。然而，这里我们只关心函数输出的最后一个值，因此你可以通过提供一个实现此行为的`Monoid`实例来“伪造”这种效果，如下所示：

```
import Data.Monoid

newtype Result = Result (Maybe Int, Maybe Float, Maybe Bool) deriving Show

instance Semigroup Result where
    _ <> r2 = r2

instance Monoid Result where
    _ `mappend` r2 = r2
    mempty = Result (Nothing, Nothing, Nothing)
```



# 半群实例要求

`Semigroup` 实例仅在 GHC 8.4 或更高版本中必需。原因在于，从该版本起，`Semigroup` 成为 `Monoid` 的超类，因此任何 `Monoid` 的实例也必须是 `Semigroup` 的实例。事实上，某些 GHC 版本会针对缺少 `Semigroup` 实例的类型发出特定警告。

# 第 14 章：解释带属性的优惠

**注意**：尽管类型正确，但该实例并未表达真正的幺半群。

问题在于 `x `mappend` mempty = mempty`，这并非所需的结果。该问题的正确解法是保存输出结果的列表，并在属性计算结束时获取最后一个结果。

如前所述，继承属性的行为可以被视为封装在 `Reader` 单子中，而综合属性则可以被视为封装在 `Writer` 单子中。因此，待编写函数的类型签名如下：

```
sem :: Eq a => Expr a -> ReaderT [(a,Float)] (Writer Result) ()
```

相应的调用函数并传递初始值的代码如下：

```
import Control.Monad.Reader
import Control.Monad.Writer

executeExpr :: Eq a => Expr a -> [(a, Float)] -> Result
executeExpr e p = execWriter (runReaderT (sem e) p)
```

让我们看看在此设定下，两个构造函数的计算是如何表达的。

首先，你有 `TotalNumberProducts`，它接收继承属性（即现在 `Reader` 单子中的信息）并生成一个包含列表长度的新综合属性。

```
sem TotalNumberProducts = do
  products <- ask
  tell $ Result ( Just (length products), Nothing, Nothing )
```

第二个要考察的组合子是两数相加。在此情况下，你需要局部计算综合属性，并获取这些结果来创建新的综合属性。第一部分可通过使用 `listen` 实现，它对应于 `Reader` 函数 `local` 在 `Writer` 单子中的对应物。

```
sem (e1 :+: e2) = do
  (_, Result (i1, f1, _)) <- listen (sem e1)
  (_, Result (i2, f2, _)) <- listen (sem e2)
  tell $ Result ( (+) <$> i1 <*> i2, (+) <$> f1 <*> f2, Nothing )
```

如你所见，属性文法在一个新的设定中表达了 `Reader` 和 `Writer` 单子背后的概念。主要优势在于你可以按名称引用属性，而无需堆叠多个单子变压器并通过不同数量的 `lift` 来访问每个属性。`Reader` 和 `Writer` 单子可以轻松按任意顺序组合以产生新单子这一直观想法，通过属性文法可以仅通过合并属性来组合这一事实得以明确体现。

# 优惠解释

现在该从条件表达式转向完整的 `Offer` 类型值了，这些值代表时光机商店中可能的折扣。与上一节类似，示例将围绕该数据类型在增加额外类型安全之前的初始定义展开，以保持代码清晰简洁。

### 检查礼物规则

你已经看到了几种检查优惠中礼物规则（记住，优惠中的免费礼物数量可能有限）的方法。通过强类型，你找到了一种计算最大礼物数量的方法，但该实现并未提示礼物具体是什么。本节的任务是创建一个小的属性文法，用于计算单个顾客可以免费获得的最大礼物集合。

与上一节类似，主要数据类型是从 Haskell 到 UUAGC 语法的直接翻译。将使用的数据声明（其中包含每个构造函数字段的名称）如下所示：

```
data Offer a
  | Present present :: {a}
  | PercentDiscount discount :: Float
  | AbsoluteDiscount discount :: Float
  | Restrict products :: {[a]} inner :: (Offer {a})
  | From from :: Int inner :: (Offer {a})
  | Until until :: Int inner :: (Offer {a})
  | Extend times :: Int inner :: (Offer {a})
```



| `Both left :: (Offer {a}) right :: (Offer {a})`

## 第 14 章 解读带属性的优惠

| `BetterOf left :: (Offer {a}) right :: (Offer {a})`
| `If cond :: (Root {a}) then :: (Offer {a}) else :: (Offer {a})`

`deriving Offer : Show`

礼物列表是通过自底向上的方式计算的，因此它应当是一个合成属性。在代码示例中，该属性将被命名为 `presents`。以下是语法的 `attr` 部分：

```
attr Offer
syn presents :: {[a]}
```

下一步是编写 `sem` 代码块，告诉预处理器如何计算该属性的值。在数据类型的多数情况下，`presents` 只是从所有子报价中累积而来。然而，有两个特殊情况需要考虑：

1. 当遇到 `Present` 构造器时，该报价返回的礼物数量是一个单元素列表，其值来自该构造器的参数。
2. 当遇到 `Restrict` 构造器时，必须从礼物列表中删除所有不在限制列表内的产品。

用代码表示，这对应以下 `sem` 代码块。请记住，括号内的任何代码在生成 Haskell 代码时都会原封不动地复制。UUAGC 对导入语句有特殊处理；你应在代码块之前编写导入语句，以确保这些导入按 Haskell 规则处理。在本示例中，我们将 `Data.List` 模块引入作用域。

```
imports
{
import Data.List
}

sem Eq {a} => Offer
| Present lhs.presents = [@present]
| Restrict lhs.presents = { @products `intersect` @inner.presents }
```

现在需要为其余情况编写计算逻辑：对于带有子报价的构造器，将它们的列表拼接起来；对于折扣等其他基本组合子，则返回空列表。幸运的是，UUAGC 认识到这是一种常见模式，并为这种情况提供了特殊语法，扩展了合成属性的内置复制规则机制。使用这种语法时，你需要提供一个用于合并来自子节点属性的函数，以及一个针对无子节点情况的基准值。在本例中，语法的 `attr` 部分可以用 `(++)` 作为合并函数，`[]` 作为初始值进行修饰，如下所示：

```
attr Offer
syn presents use {++} {[]} :: {[a]}
```

如果未指定如何计算 `presents` 属性的值，原先仅复制该属性的规则将不再适用。相反，预处理器会使用 `use` 声明中指定的操作。若进一步观察这些操作，你会发现它们实际上是列表的 `Monoid` 实例。还记得之前关于属性语法与单子之间关系的讨论吗？当使用带有 `use` 的合成属性时，可以将其视为一个 `Writer`，其中属性类型的 `Monoid` 实例恰好由 `use` 中的操作定义（而非仅仅忽略 `mappend` 第一个参数的操作）。

时效规则同样可以通过属性语法来检查。练习 14-2 要求你完成这项工作。

**练习 14-2. 时效规则**

使用属性语法计算一个报价的最大持续时间。相关规则应与第[13](https://doi.org/10.1007/978-1-4842-8581-7_13)章相同。如本节所示，用 `use` 修饰你的属性，以指定组合报价时的通用行为。

### 显示 HTML 描述

属性语法的最后一个示例将展示如何将报价描述以 HTML 形式呈现。这是一个有趣的例子，说明语法不仅可用于消费信息，还能以新方式展示信息。此外，该语法还将展示一些与属性处理相关的微妙之处。

生成的 HTML 应包含三部分：

1.  通过该报价可能获得的所有礼物列表。这通过复用上一节的 `presents` 属性实现。
2.  一个小型目录，展示报价树的第一层和第二层描述的摘要，其中每个条目都应链接到完整的描述。
3.  最后，报价的完整描述，以一系列嵌套列表的形式呈现。

完整描述的标记将存储在 `html` 属性中，并使用第[12](https://doi.org/10.1007/978-1-4842-8581-7_12)章介绍的 `blaze-html` 库进行编码。因此，要学习本节，你需要将 `blaze-html` 添加为依赖项。为了获得包含这三部分的最终标记，代码将使用一个技巧：添加一个额外的根数据类型，名为 `HtmlRoot`。在以下代码块中，与 `blaze-html` 相关的导入语句被集中在这里：

```
imports
{
import Data.List
import Data.String
import qualified Text.Blaze.Html5 as H
import qualified Text.Blaze.Html5.Attributes as A
}

data HtmlRoot a
| HtmlRoot root :: (Offer {a})
```

此外，每个节点将保留其标题及直系子节点的标题列表。这样，最顶层的节点就拥有了构建目录所需的信息。构建目录的主要问题在于生成指向完整描述的链接。为此，需要为每个节点分配一个唯一标识符。然而，这个标识符既是继承属性又是合成属性。这导致该属性不仅会在同一节点的兄弟节点之间*传递*，还会在上下层之间传递。图 14-2 展示了该标识符在一个基本报价中的信息流向。

![](img/index-510_1.jpg)

**图 14-2.** 在 `And` 节点的兄弟节点间传递的属性 `c`

这种既继承又合成的属性在属性语法领域被称为*链式属性*。若要将链式属性的行为与单子关联起来，本例中应属于 `State` 单子。该属性可被视为在整个树遍历过程中不断变化的值。在 UUAGC 源文件中声明此类属性，可以通过同时以 `inh` 和 `syn` 命名同一个属性来实现。但为了强调某个属性是链式的，UUAGC 使用 `chn` 作为其标识符。遵循计算机科学中为唯一编号源命名的通用模式，该属性将被称为 `counter`。所有这些属性的定义如下：

```
attr Offer
chn counter :: Int
syn title :: String
syn subtitles :: {[(String,Int)]}
syn presents use {++} {[]} :: {[a]} -- 来自上一节

attr HtmlRoot Offer
syn html :: {H.Html}
```

显然，现在属性语法应当从 `HtmlRoot` 值开始执行。对应的 `describeOffer` 函数如下：

```
describeOffer :: (Eq a, Show a) => Offer a -> H.Html
describeOffer o
= html_Syn_HtmlRoot $ wrap_HtmlRoot (sem_HtmlRoot $ HtmlRoot_HtmlRoot o)
Inh_HtmlRoot
```

首先来考虑 `counter` 属性的计算。在每个节点处，最终值必须与其所有子节点及父节点的值不同。你可以通过将最后一个子节点的值加 1 来实现这一点。例如，基本组合子的值就是父节点的值加 1，表示如下：

```
sem Eq {a}, Show {a} => Offer
| Present PercentDiscount AbsoluteDiscount -- 适用于所有这些构造器
lhs.counter = @lhs.counter + 1
```

由于 `counter` 同时是继承属性和合成属性，`lhs.counter` 在等号左右两侧指代不同的属性。在右侧，`@lhs.counter` 是来自父节点的值。在左侧，`lhs.counter` 是作为此节点标识符返回的值。


```markdown
不过，这段代码并非完全正确。如果在另一属性中（例如，在为该节点创建 HTML 标记时）引用了 `lhs.counter`，你引用的是来自父节点的值。但这并非你所需。同一父节点的两个子节点会获得相同的计数器值，因为它们共享同一个父节点。解决方案是将新值保存在一个*局部*属性中，该属性在节点内充当局部变量。

这样一来，每个节点都将保留其 `ident` 值，无论其父节点如何变化。你无需声明局部属性；只需在节点内使用它们，并用 `loc` 关键字作为前缀即可。在示例中，我使用了一个名为 `ident` 的局部属性，将计数器的值传递给其他节点，同时为其他属性提供一个唯一的标识符：

`| Present PercentDiscount AbsoluteDiscount`

`**loc.ident** = @lhs.counter + 1`

`lhs.counter = @loc.ident`

对于具有多个子节点的构造器，你应该将属性从一个子节点传递到另一个子节点。在此示例中，`Both` 和 `BetterOf` 构造器通过其左、右子节点来传递属性。

`| Both BetterOf`

`left.counter = @lhs.counter`

`right.counter = @left.counter`

`loc.ident = @right.counter + 1`

`lhs.counter = @loc.ident`

仔细思考练习 14-3 中其余部分的属性传递。

