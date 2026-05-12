# 第 6 章 使用单子了解你的客户

### 无处不在的单子

如果你查看互联网上关于 Haskell 的可用信息，你会发现有大量教程专门讲解单子。这可能会让人觉得单子很难掌握，但实际上它们并不难。

*使用*单子比*设计*单子要常见得多。你已经接触过`Maybe`和`State`单子，并且在整个书中将继续看到这个类型类的更多实例。如果你理解如何使用它们中的每一个，你就能为真正的 Haskell 编程做好准备，并逐步完全理解单子的概念。

### 不同种类的状态

了解最常见的单子实例很重要。在本节中，你将学习那些与维护或使用内部状态相关的单子。其中两个——`Reader`和`Writer`——可以被视为`State`的受限版本。然而，它们各有其用途，了解在何种场景下应用它们非常有趣。接着讨论将转向`ST`单子，这是一个特殊的单子，它允许你以受控的方式使用可变引用（就像非纯净语言中的变量），从而不破坏语言的纯净性。

### 状态与镜头

在深入探讨其他单子之前，我先强调一下`microlens`库（以及其他镜头库）的一个特殊功能：它在`State`单子内部使用镜头的特殊组合子。使用这些组合子，代码风格更接近顺序编程，但保持了所有的纯净性。

无需先使用`get`再结合`view`应用镜头，你可以直接通过`use`函数访问数据结构的一部分。该函数直接返回`State`单子中的结果，因此你无需调用任何额外的`fmap`或`return`来获取值。

请记住，当你使用镜头的更新函数时，你总是必须通过显式使用`$`或`&`来指定要应用的结构。但在`State`单子内部，总有一个特殊的值可以依赖：内部状态。对于每个以波浪号结尾的更新函数（例如`.~`、`%~`或`+~`），我们都有一个对应的以等号结尾的函数（对应前面情况的`.=`、`%=`或`+=`），用于更改内部状态。

如果你使用一个包含多个字段的数据类型作为你的状态，并为其设置了镜头，你可以使用接近 C 语言的语法来更改状态。例如，在 K-means 算法中，你需要以下状态来跟踪质心、阈值和步数：

```
data KMeansState v = KMeansState { _centroids :: [v]
                                 , _threshold :: Double
                                 , _steps :: Int }
```

`makeLenses "KMeansState"`

以下代码展示了如何通过`use`函数重写`kMeans'`的实现以获取信息或临时保存信息，并展示了如何重写`.=`和`+=`函数以在每次迭代中更新质心和步数。



#### kMeans' 类型签名与实现

`kMeans' :: (Vector v, Vectorizable e v) => [e] -> State (KMeansState v) [v]`

`kMeans' points = do`
    `prevCentrs <-` `use` `centroids`
    `let assignments = clusterAssignments prevCentrs points`
        `newCentrs = newCentroids assignments`
    `centroids` `.=` `newCentrs`
    `steps` `+=` `1`
    `let err = sum $ zipWith distance prevCentrs newCentrs`
    `t <-` `use` `threshold`
    `if err < t then return newCentrs else kMeans' points`

#### 使用透镜进行缩放（Zooming）

现在你已经了解了`State`，可以进一步了解透镜的*缩放*功能。缩放以透镜为输入，并使用该透镜包含的信息作为内部状态进行运算。在某种意义上，这就像暂时将注意力聚焦在结构的某个小部分上。

假设你有一个简单函数，可以将`Client`列表中的所有标识符增加某个数值，并将其名称转换为大写。考虑以下状态声明：

```
data ExampleSt = ExampleSt { _increment :: Int
                           , _clients   :: [Client Int] }
  deriving Show

makeLenses "ExampleSt
```

**第 6 章 使用单子了解你的客户**

以下函数实现了上述功能，它缩放进入每个客户端：

```
zoomCl :: State ExampleSt ()
zoomCl = do n <- use increment
            zoom (clients.traversed) $ do
              identifier += n
              person.fullName %= map toUpper
```

以下是在解释器中对客户端列表使用该函数的示例：

```
*Chapter6.StateLenses> :{
*Chapter6.StateLenses| let client1 = Individual 4 (Person "John" "Smith")
*Chapter6.StateLenses|     client2 = Individual 3 (Person "Albert"
*Chapter6.StateLenses|                                  "Einstein")
*Chapter6.StateLenses| in execState zoomCl (ExampleSt 2 [client1,
*Chapter6.StateLenses|                                          client2])
*Chapter6.StateLenses| :}
ExampleSt { _increment = 2
          , _clients = [
              Individual { _identifier = 6
                         , _person = Person { _firstName = "JOHN"
                                            , _lastName = "SMITH"}}
            , Individual { _identifier = 5
                         , _person = Person { _firstName = "ALBERT"
                                            , _lastName = "EINSTEIN"}}]}
```

### Reader、Writer 和 RWS

在许多情况下，全局状态在代码执行过程中不会改变，但包含一组用作常量的值。例如，在 K-means 算法中，要生成的簇数量、算法执行的信息或误差阈值在具体运行中可以视为常量。因此，将它们与其余状态区别对待是有意义的。你不会更改它们，那么就让 Haskell 编译器为你确保不发生更改。

如果你还记得，第 [4 章](https://doi.org/10.1007/978-1-4842-8581-7_4)将`(->) r`作为函子引入。如果你将上下文视为函数的一个额外、隐藏的参数，你也可以将其视为一个单子，它正好表示那些接受一个不能更改的额外上下文的计算。让我们尝试编写它的 `Monad`实例来获得一些练习，并专注于单子结构。

最简单的函数是`return`，它的类型应为`a -> (r -> a)`。因此，它只有一个实现选项。

```
return x = \r -> x
```

类型也可以帮助你编写该单子的`(>>=)`实现。

```
(>>=) :: (r -> a) -> (a -> r -> b) -> (r -> b)
```

你知道`(>>=)`的结果是一个接受上下文的函数。利用这个上下文，你可以使用第一个函数来获取类型为`a`的值。然后，你可以将这个值连同上下文一起传递给第二个函数，以获得最终的`b`类型结果。

```
f >>= g = \r -> g (f r) r
```

现在你拥有了获得所需`Monad`实例的所有代码，可以将它们组合在一个实例声明中。

```
instance Monad ((->) r) where
  f >>= g = \r -> g (f r) r
  return x = \r -> x
```

与`State`的情况一样，这个单子已经在`mtl`库中打包好了。它被称为`Reader`，因为上下文只能读取，不能写入。但除了单子结构之外，你还需要一种检索上下文的方式。库提供了两个不同的函数：

- `ask` 检索完整的上下文，类似于 `mtl` 的 `State` 中的 `get` 函数。


```markdown

- `asks` 将一个函数应用于上下文并返回结果。这个函数类似于你为手写 `State` 单子开发的 `access` 函数，也类似于 `mtl` 中的 `gets` 函数，它对查询结构中的特定字段非常有用。

`Reader` 的一个典型用法是处理应用程序的设置。通常，这些设置在应用程序启动时从某个配置文件中读取，但在应用程序的生命周期内不会改变。将显式的 `Settings` 参数包含在应用程序的每个函数中会非常麻烦，因此将其包装在 `Reader` 单子中是一个优雅的解决方案。

```haskell
data Settings e v = Settings { i :: Int -> [e] -> [v], k :: Int
                             , th :: Double, user :: Person }

kMeansMain :: (Vector v, Vectorizable e v)
           => [e] -> Reader (Settings e v) [v]
kMeansMain points = do i' <- asks i
                       k' <- asks k
                       t' <- asks th
                       return $ kMeans i' k' points t'
```

与 `State` 一样，你还需要一个函数来执行单子，你需要为其提供上下文。在这里，这个函数被称为 `runReader`，它只接受初始的不可变状态作为参数。

尽管 `Reader` 的主要思想是描述某种不可变的上下文，但 `mtl` 实现也提供了仅针对某个子计算使用特定上下文执行代码的选项。为此，请使用 `local` 函数，为其提供修改当前状态的函数和要执行的计算。在内部块中，对 `ask` 或 `asks` 的调用将引用已修改的上下文，一旦对 `local` 的调用结束，上下文将恢复为原始状态。例如，你可能希望比较将聚类数量增加 1 时 K-means 的运行结果。如果你想使用之前的 `Settings` 上下文，则需要为扩大的聚类集更改它。

```haskell
compareClusters :: (Vector v, Vectorizable e v)
                => [e] -> Reader (Settings e v) ([v], [v])
compareClusters points = do c1 <- kMeansMain points
                            c2 <- local (\s -> s { k = k s + 1 })
                                        (kMeansMain points)
                            return (c1, c2)
```

你刚刚看到了*消耗*状态但不修改它的函数。硬币的另一面则包括那些*生成*某些状态但从不回顾它的函数。

这就是日志库的情况。你总是向日志中添加消息，但从不查看之前的消息；你只对增加日志感兴趣。为此，你应该使用 `Writer` 单子，它通常可以在 `mtl` 中找到。

为这个 `Writer` 单子的特定实现所做的关键设计决策是：每次你想向输出状态添加新值时，它与先前状态的组合方式由 `Monoid` 的实例指定。这里有两个例子可以帮助你更好地理解这个事实：

1.  如果你正在构建一个由字符串组成的日志，其幺半群结构就是列表类型。中性元素是空列表，组合两个字符串的操作是它们的连接。因此，如果你想构建一个日志，你应该使用 `String` 作为 `Writer` 的类型参数。
2.  另一个可以将某些信息视为输出参数的地方是统计 K-means 算法迭代次数的情况。在这种情况下，每次你执行一定数量的迭代时，你都希望将其添加到当前值中。因此，幺半群结构是整数与加法运算。请记住，由于数字通常有两种幺半群结构（一种用于加法，另一种用于乘法），你需要将值包装在 `Sum` newtype 中，以使用加法作为运算。

修改输出状态并添加一个新值（该值将与先前值组合）的方法是使用 `tell` 函数，并将该新值作为参数传递给它。

```haskell
accessDatabase :: Writer String ()
accessDatabase = do tell "Start database access"
                    info <- readInformation
                    computeValue info
                    tell "Finish database access"
```

由于输出信息的初始值必须采用相应幺半群的中性元素，因此你不需要任何额外的参数来使用 `runWriter` 运行 `Writer` 单子值，`runWriter` 返回一个元组，包含计算的返回值以及输出信息。

`Writer` 是一个实例声明在学习时仍然可以理解的单子示例。练习 6-6 要求你这样做，注意一些编写正确类型所需的技巧。

**练习 6-6. WRITER 单子的内部结构**

`Writer` 单子仅仅是对应于类型 `(a, m)`（对于任何 `Monoid` 实例 `m`）的单子。然而，你不能直接编写 `instance Monoid m => Monad (a, m)`，因为类型参数 `a` 不能在声明中编写，否则种类会不匹配。

因此，你需要为声明使用一个 `newtype`。

```haskell
newtype MyWriter m a = MyWriter (a, m)
```

现在你可以从 `instance Monoid m => MyWriter m` 开始编写声明。同时，为 `tell` 函数提供一个定义。请记住首先写下 `return` 和 `(>>=)` 函数的具体类型；这会让事情变得容易得多。

Haskell 试图仔细限定每个函数应被赋予多少能力，使编译器能够检测到比其他语言更多种类的错误。这种哲学可以迁移到特定函数的上下文或状态中。你应该只给予对应被视为常量的信息的读取权限，对不会被查询的输出的只写权限，以及对将被操作的内部状态的读取和写入权限。似乎在许多情况下，你需要的是 `Reader`、`Writer` 和 `State` 单子的组合。

如何组合单子是下一章的主题，但对于这个特定情况，`mtl` 开发者设计了 `RWS` 单子（该缩写来自其包含的每个功能的首字母），你可以在 `Control.Monad.RWS` 模块中找到它。这个单子的特定值接受三个类型参数：一个用于只读上下文，一个用于只写输出，一个用于可变状态。访问每个组件所需的操作符保持不变：`ask` 和 `asks` 获取 `Reader` 值，`tell` 将一个新值包含到 `Writer` 单子中，而 `get`、`put` 和 `modify` 用于查询和更新 `State` 值。

使用 `RWS`，你可以创建 K-means 的最终版本，它将阈值作为上下文，使用 `Writer` 单子记录迭代次数，并使用质心作为要更新的内部状态。请注意，你需要将整数值包装到 `Sum` newtype 中，以告诉编译器你想要使用整数的哪个幺半群结构。

```haskell
import Control.Monad (unless)
import Data.Monoid (Sum(..))

kMeans' :: (Vector v, Vectorizable e v)
        => [e] -> RWS Double (Sum Int) [v] ()
kMeans' points = do prevCentrs <- get
                    let assignments = clusterAssignments prevCentrs points
                        newCentrs = newCentroids assignments
                    put newCentrs
                    tell (Sum 1)
                    t <- ask
                    let err = sum $ zipWith distance prevCentrs newCentrs
                    unless (err < t) $ kMeans' points

kMeans :: (Vector v, Vectorizable e v)
       => (Int -> [e] -> [v]) -> Int -> [e] -> Double -> ([v], Sum Int)
kMeans i n pts t = execRWS (kMeans' pts) t (i n pts)
```

正如你所见，`RWS` 提供了一种优雅的方式来设计你的函数，明确地分离了每条信息的目的。当将之前用命令式语言开发的算法移植过来时，这个单子特别有用，同时在此过程中不会失去任何纯净性。

**使用 ST 的可变引用**

你已经看到如何通过巧妙地组合函数的额外参数和……
```


### 组合子、状态与单子

`combinators`（组合子）能更轻松地描述带有状态的计算。此外，这些抽象可以转化为单子，从而允许你使用 `do` 表示法，使代码更易于阅读。但除此之外，Haskell 还使用 `ST` 单子提供了真正的可变变量，其概念与 C 或 Java 中的可变变量相同。

**注意**：阅读完本节后，你可能会开始在代码中到处使用 `ST` 单子。了解这个单子的工作原理是很有趣的，

- 因为它可以为某些算法带来更高效的实现，
- 也因为它让你一窥 Haskell 平台的全部可能性。

## 第 6 章：使用单子了解你的客户

你可能会想到一个问题：使用 `ST` 是否会破坏语言的纯洁性？答案是不会。原因在于 `ST` 的实现方式限制了可变变量逃逸到外部世界。也就是说，当你在某个特定点使用 `ST` 时，可以创建新的可变变量并随心所欲地更改它们。但在计算结束时，所有可变变量都会被销毁，唯一重要的就是返回值。因此，对于外部世界而言，并不涉及可变性。此外，Haskell 运行时将不同 `ST` 实例的可变变量隔离，从而保证了来自不同领域的可变变量不会相互影响。

让我们来介绍 `ST` 这场戏中的演员。第一个当然是 `Control.Monad.ST` 模块中的 `ST` 单子，它接受两个类型参数，但只有第二个参数对实际使用很重要。它是计算返回值的类型（遵循其他状态单子的相同模式）。第一个参数由编译器内部使用，用于分配一个唯一标识符，以防止不同的 `ST` 计算相互干扰。声明计算后，只需将其作为参数传递给 `runST` 函数即可运行。

在 `ST` 计算内部，你可以创建可变变量，其类型为 `STRef a`，来自 `Data.STRef` 模块，其中 `a` 是存储单元中持有的值的类型。所有与 `STRef` 相关的定义和函数都位于 `base` 包的 `Data.STRef` 模块中。必须通过调用 `newSTRef` 来创建每个新变量，该函数接受变量的初始值（不支持未初始化的变量）。

返回值是该特定可变变量的标识符，稍后将用于访问和修改其内容。

可以使用 `readSTRef` 查询变量的值，该函数只需变量标识符即可执行其任务。至于更新变量，与 `State` 的情况类似，你有两种不同的方式。你可以使用 `writeSTRef` 函数指定新值；或者指定一个函数，该函数会将 `STRef` 单元的当前值转变为新值。为此，你可以使用 `modifySTRef`。但是，由于 `modifySTRef` 在其应用上是惰性的，因此强烈建议不要使用它，因为它可能导致与上一章中展示的类似的内存泄漏。请改用严格版本的 `modifySTRef'`。

例如，以下代码使用 `ST` 计算列表的长度。它首先创建一个初始化为 `0` 的新可变变量。然后，它遍历列表，每次迭代将值增加 `1`。请注意，代码将传递特定标识符给可变变量，以便在你定义的 `traverseList` 函数中可以访问它。

```haskell
listLength :: [a] -> Integer
listLength list = runST $ do
  l <- newSTRef 0
  traverseList list l
  readSTRef l
  where
    traverseList [] _ = return ()
    traverseList (_:xs) l = do
      modifySTRef' l (+1)
      traverseList xs l
```

**注意**：你不能直接对列表使用 `map` 或 `fold`，因为你处于单子上下文中，而这些函数的类型不允许这样做。在下一章中，你将看到这些函数的单子版本，例如 `mapM`、`foldM` 和 `forM`。

K-means 是一种受益于使用可变性的算法。练习 6-7 要求你重新实现该算法。

**练习 6-7. 使用 ST 的 K-MEANS**

使用 `ST` 单子实现 K-means 算法。具体来说，你必须创建一个 `STRef` 来保存将要更新的质心，并创建另一个 `STRef` 来保存迭代次数。

### 总结

在本章中，你终于接触到了 *monad*（单子）的概念。

- 本章介绍了 K-means 聚类算法的几种实现，从手写版本开始，然后使用你自己的组合子进行优化，最后创建了使用 `State` 和 `RWS` 单子的版本。
- 本章定义了用于更轻松地处理 `Maybe` 值的组合子。
- 本章解释了单子，它是一种组合具有某些特殊特征（例如能够失败或拥有内部状态）的计算的方式。
- 单子是 Haskell 中最重要的构造之一，并带有自定义语法，称为 `do` 表示法，你在本章中深入学习了它。这是编写单子代码最常用的风格。
- 你看到了其他几个单子：`Reader`，它持有一个只读上下文；`Writer`，它输出一个只写值，该值使用幺半群结构组合；`RWS`，它结合了 `Reader`、`Writer` 和 `State` 这三个单子；以及 `ST`，它实现了受控的可变变量。
- 除了单子之外，本章还介绍了 *lenses*（透镜），作为以通用且强大的方式查询和更新数据结构的方法。

## 第 7 章：更多单子：现在用于推荐

上一章介绍了单子。特别是，使用 `Maybe` 处理错误、使用 `Reader` 处理常量、使用 `Writer` 进行日志记录以及处理状态这些任务，都通过相同的视角呈现，清楚地展示了单子函数如何构成组合所有这些代码的框架。

列表单子也可以表示函数的多个结果。这对于为时间机器中的年份间路径建模非常有用。但是，你必须确保代码不会进入无限循环。你可以通过使用 `Logic` 单子来避免这个问题。如你所见，列表在 Haskell 编程中很重要；许多想法和算法都依赖于其特殊结构。本章还将阐明列表与其他单子之间的交互。

数据挖掘也将是本章不可或缺的一部分。你将实现 Apriori 算法，该算法从数据集中学习关联规则。简而言之，*关联规则*表达变量之间的关系，例如“大多数购买时间机器的人也会购买旅行指南。”使用 *列表单子* 表达 Apriori 算法将揭示一个新的类型类，称为 `MonadPlus`，它将选择引入组合中。

到目前为止，你一直在看一次只使用一个单子的例子。这通常也是你用 Haskell 编程时会遇到的情况。然而，更复杂的应用程序有时需要多个单子的能力，例如使用 `Maybe` 处理错误和使用 `Writer` 记录关于过程的信息。组合多个单子的最常见方法是使用 *monad transformers*（单子变换器），这将是本章的主题之一。

© Alejandro Serrano Mena 2022  
A. Serrano Mena, *Practical Haskell*, [`doi.org/10.1007/978-1-4842-8581-7_7`](https://doi.org/10.1007/978-1-4842-8581-7_7#DOI)

### 返回多个值

在上一章中，你看到了 `Maybe` 单子如何对可能失败的函数进行建模。



#### 单子与列表

### 列表单子与非确定性

单子函数允许你传递成功值，并在检测到第一个失败时立即停止。如果用同样的思路来看待列表，可以说一个返回列表的函数实际上是针对相同的输入参数返回了多个可能的值；空列表代表失败，单元素列表代表仅返回一个值的确定性计算，而较长的列表则代表多个可能的输出或执行路径，通常用“它模拟了*非确定性*行为”来描述。

**注意** 在 Haskell 中谈论列表时使用的术语*非确定性*，与在计算机科学中谈论其他类型的系统时用法不同。

之所以选择这个术语，是因为在模拟非确定性计算时，可能存在多个输出，这可以用列表来表示。然而，列表单子中的计算完全是确定且纯净的，它在结果的计算或排序方式上不会增加任何不确定性。

### 列表单子

`Maybe` 构成一个单子，因此一个合理的问题是列表是否也构成单子。一种检查方式是在 GHCi 中调用 `return` 函数（你知道任何单子类型都必须实现此函数），并要求它返回一个列表。如果表达式运行成功，则意味着类型 `[]`（记住，这是列表类型的名称）是一个单子。让我们用一个简单的例子来验证。

```
Prelude> return 1 :: [Integer]
[1]
```

从输出可以看出，列表不仅构成单子，而且列表的 `Monad` 实例与之前的讨论一致；只有一个值的确定性计算被建模为单元素列表。在所有单子实例中都能找到的第二个函数是 `(>>=)`，即绑定操作符。让我们先看看绑定操作符在当前情况下的类型。

```
(>>=) :: [a] -> (a -> [b]) -> [b]
```

为了检查绑定操作符的行为，让我们对一个简单的数字列表应用一个函数，该函数接收一个数字，并返回该数字的两倍和三倍组成的一个列表。

```
Prelude> [1,2,3] >>= \x -> [2*x,3*x]
[2,3,4,6,6,9]
```

如你所见，该函数被应用于列表的每个元素，所有结果又被收集到一个新列表中。你已经见过一个具有这种“应用加收集”行为的函数。它是对列表进行映射（会返回一个列表的列表）然后使用 `concat` 展平结果的操作的组合。

```
Prelude> map (\x -> [2*x,3*x]) [1,2,3]
[[2,3],[4,6],[6,9]]
Prelude> concat $ map (\x -> [2*x,3*x]) [1,2,3]
[2,3,4,6,6,9]
```

然而，要理解为什么说列表单子模拟了非确定性，最好使用带 `do` 记法的代码。例如，以下代码从两个列表中取值，然后计算每对值的乘积。请仔细检查结果。

```
Prelude> :{
Prelude| do x <- [1,2,3]
Prelude|    y <- [7,8,9]
Prelude|    return $ x * y
Prelude| :}
[7,8,9,14,16,18,21,24,27]
```

这段代码取了第一个列表中的所有可能值和第二个列表中的所有可能值，并返回将乘积函数应用于每一对值的结果。

这个例子展示了单子记法可能隐藏一些意外之处。你可能不会预料到 `<-` 语法会依次取出列表中的每个值。练习 7-1 将通过解释坏掉的时间机器来帮助你充分理解这种行为。

#### 练习 7-1. 坏掉的时间机器

时间机器坏掉的频率比应有的情况更高。例如，假设你有一台时间机器，它会随机地跳跃到前一年、未来三年或未来五年。考虑一下，要向前移动四年，你需要先向前跳五年，然后再向后跳一年。

假设你拥有这样一台机器。编写一个名为 `brokenThreeJumps` 的函数，该函数从某一年开始，返回使用你那台坏掉的时间机器进行三次时间跳跃后所有可能到达的年份。使用列表单子和 `do` 记法。

之后，设计一个名为 `brokenJumps` 的函数，对前者进行泛化，并返回在指定次数的跳跃后可能到达的年份。

### 关于单子的新视角

从之前的讨论中，你可以很容易地得出列表的单子实例的声明。如果你还记得，一个单子由 `return` 函数（包装单个值）和绑定函数 `(>>=)`（在单子中串接多个计算）组成。列表的相应实例如下所示：

```
instance Monad [] where
    return a = [a]
    x >>= f = concat $ map f x
```

然而，还有另一种定义单子的可能方式，而列表正是这种不同视角的完美例子。不定义 `(>>=)`，而是定义 `fmap` 以及一个额外的 `join` 函数，该函数的类型对于每个单子 `m` 应该是 `m (m a) -> m a`。对于列表的情况，`join` 就变成了类型 `[[a]] -> [a]`。在这里，你再次遇到了老朋友 `concat`，它负责展平列表。

用这些函数来定义单子等价于使用 `return` 和 bind 来声明它。特别地，每个单子都有 `fmap` 和 `join` 的合理定义。你已经知道 `Maybe` 的 `fmap` 定义。下面是实现 `join` 的相应代码：

```
join :: Maybe (Maybe a) -> Maybe a
join Nothing = Nothing
join (Just Nothing) = Nothing
join (Just (Just x)) = Just x
```

既然我在谈论定义的等价性，我应该告诉你如何用 `fmap` 和 `join` 来定义 `(>>=)`，反之亦然。让我们从绑定操作符开始。这是我给出的定义：

```
x >>= f = join $ fmap f x
```

为了通过练习来建立对这个规则有效性的信心，你可以将左侧应用于列表单子，并检查结果是否与 `(>>=)` 的定义相同。对于列表情况，等式推理如下所示：

```
join $ fmap f x = concat $ map f x = x >>= f
```

所以，至少在列表的情况下，这种等价性是成立的。现在，让我们来看看逆向的等价关系。

```
fmap f x = x >>= (\y -> return $ f y)
join x = x >>= id  -- id 是恒等函数，id x = x
```

一个很好的练习来刷新你对等式推理的理解，是检查逆向定义对于列表单子是否成立，就像我刚刚在之前的代码中所做的那样。

**注意** 你刚刚看到了另一种使用单子函数定义 `fmap` 的方法，不同于上一章中解释的使用 `liftM`。每个属于 `Monad` 类型类的类型，也可以以统一的方式成为 `Functor` 类型类的成员。正如我已经解释过的，这反映在 `Monad` 类型类的实际定义中，但就目前而言，我们将这两个类分开来看待。

### 失败与备选方案

一些单子实现了失败的概念，这由 `MonadFail` 类型类中的 `fail` 函数支持。但在某些情况下，除了失败，你还有多成功值的概念，就像 `[]` 那样。对于这些情况，标准库包含了 `MonadPlus` 类型类，它用两个操作扩展了 `Monad`。这个类型类位于 `Control.Monad` 模块中，该模块还包含许多稍后会讨论的实用函数。这里列出该类型类的完整声明以供参考：

```
class Monad m => MonadPlus m where
    mzero :: m a
    mplus :: m a -> m a -> m a
```



#### `mzero` 和 `mplus` 函数

`mzero` 函数是用于支持失败处理的函数。注意，该函数返回的值在单子所包装的每个可能元素上都是参数化的，且不接受任何外部输入。以列表为例，这意味着只能返回一种值，即空列表，因为这是唯一能以这种方式构建的列表。你可以通过如下方式在解释器中验证空列表：

```haskell
*Chapter7.MonadPlus> import Control.Monad
*Chapter7.MonadPlus Control.Monad> mzero :: [Integer]
[]
```

多个执行分支的成功结果可以通过另一种操作 `mplus` 合并。由于列表将多个成功值建模为其元素，合并多个路径就像拼接两个列表一样。例如，我们定义时间机器可能出现的两种故障方式：一种在前后年份之间随机跳跃，另一种在 1024 年和未来两年之间随机跳跃。

```haskell
broken1 :: Integer -> [Integer]
broken1 n = [n-1, n+1]

broken2 :: Integer -> [Integer]
broken2 n = [1024, n+2]
```

你可能拥有一台时间机器，但不知道它具体是哪种故障。因此，将机器可能到达的所有年份合并在一起是合理的，无论它是像 `broken1` *或* `broken2` 那样。这种析取行为正是 `MonadPlus` 中的 `mplus` 函数所捕获的。

```haskell
*Chapter7.MonadPlus Control.Monad> broken1 73 `mplus` broken2 73
[72,74,1024,75]
```

