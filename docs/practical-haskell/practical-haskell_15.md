# 我听到你嘀咕着说这多浪费空间啊。GHC 确实不轻量，如果每个项目都复制一份，就会产生成千上万个重复文件。幸运的是，Stack 会尽可能多地共享编译构件，因此所有使用相同主要 LTS 版本的包都会共用同一个编译器。

构建包的方式与 Cabal 非常相似。只需运行 `stack build` 即可。



`stack build` 与 `cabal build` 的区别在于，`stack` 会在下载任何依赖项之前负责更新其代码仓库的信息。然后，从依赖项开始构建包，最后构建正在开发的包。

```
$ stack build
exceptions-0.10.0: download
exceptions-0.10.0: configure
exceptions-0.10.0: build
exceptions-0.10.0: copy/register
chapter4-0.1.0.0: configure (lib)
Configuring chapter4-0.1.0.0...
chapter4-0.1.0.0: build (lib)
Preprocessing library for chapter4-0.1.0.0..
Building library for chapter4-0.1.0.0..
chapter4-0.1.0.0: copy/register
Installing library in <somewhere>
Registering library for chapter4-0.1.0.0..
```

让我们来看看 `stack.yaml` 文件的内容。在你的系统中，你可能会发现许多额外的注释，这些注释是以 `#` 符号开头的行。

```
resolver: lts-19.6
packages:
- .
# extra-deps: []
```

第一行指定了 `resolver`。`packages` 部分定义了包含哪些包的文件夹。默认情况下，这一部分指向 `stack.yaml` 文件所在的文件夹。你可以使用此选项创建一个包含多个包的项目，其方式与我为 `Cabal` 描述的方式相同。例如，你可以将文件向上移动一级，然后指示你的文件夹同时包含 `chapter4` 和一个 `wonderful` 包，如下所示：

```
packages:
- chapter4
- wonderful
```

最后一部分指定了**额外依赖项**，这些依赖项在 Stackage 中不可用，但在 Hackage 中可用。请记住，Stackage 提供了 Hackage 的一个快照，因此这是一种常见情况。你需要同时声明包的名称和版本。例如：

```
extra-deps:
- wonderful-0.2.1.0
```

对每个包强制要求提供版本的原因是为了保持 Stack 工具的可重现性保证。Stack 的另一个好用的功能是，它不仅可以指向一个包，还可以指向一个 Git 仓库：

```
extra-deps:
- git: my.server/my.repo.git
  commit: a67bc8...
```

有了这些信息，你就准备好为商店创建包了。请按照练习 4-1 进行操作，并仔细查看创建一个新包所需的所有步骤。

**练习 4-1. 时光机商店包**

使用 `Cabal` 或 `Stack` 创建一个将成为“时光机商店”源头的包。由于它将成为一个 Web 应用程序，请将其设定为可执行文件。将 `containers` 和 `persistent` 添加为依赖项（记住要遵守版本规则），然后配置并构建项目。尝试使用不同的元数据字段。

此外，同时创建 `cabal.project` 和 `stack.yaml` 文件。确保你的包可以使用这两种工具构建。

**获取帮助**

我之前提到过，Hackage 和 Stackage 网站包含了其数据库中所有包的文档，包括模块、函数、类型和类的说明。无论你是想查找某个特定函数的信息，还是想获得某个模块的总体概览，这都是一个极好的信息来源。此外，Haskell 平台中的所有包都附带高质量的说明和示例。

在日常 Haskell 编程中，一个非常有用的工具是 Hoogle，网址为 `www.haskell.org/hoogle/`。强大的 Hoogle 搜索引擎允许你按名称搜索，也可以按类型搜索。此外，它理解 Haskell 的惯用法。例如，如果你查找一个具有特定类型的函数，它可能会找到一个更通用的函数，该函数使用了签名中类型所实现的类型类；或者，找到的版本中参数的顺序可能被调换了。这个工具也可以作为命令行程序 `hoogle` 使用，你可以通过在命令行运行 `cabal install hoogle` 来获取它。请注意，这需要一些时间，因为它需要下载并编译所有依赖项以及可执行文件。在能够执行任何查询之前，你必须在控制台运行 `hoogle generate`。



以下是 Hoogle 针对类 map 函数输出的一个示例：

`hoogle '(a -> b) -> ([a] -> [b])'`

```
Prelude map :: (a -> b) -> [a] -> [b]
Data.List map :: (a -> b) -> [a] -> [b]
GHC.Base map :: (a -> b) -> [a] -> [b]
GHC.List map :: (a -> b) -> [a] -> [b]
GHC.OldList map :: (a -> b) -> [a] -> [b]
...
-- 还有更多结果未显示，请传递 --count=20 查看全部结果
```

### 容器：映射、集合、树、图

在本节中，你将了解一些编程中常见的容器类型。

正如我之前介绍的，*容器*是一种数据类型，其主要用途是保存任意数量的同类型元素。具体来说，我们将探讨映射、树、图和集合。所有这些结构都可以通过列表和元组来实现（例如，你已经看到过关联列表如何用于表示映射）。但使用专门的数据类型有两个优点：

- 它们速度更快，因为它们是针对特定模式专门开发的。例如，在列表中查找与键关联的值需要搜索整个列表，而在映射中，所需时间几乎是恒定的。
- 实现这些结构的库提供了针对每种结构特定用例的函数。例如，你有用于访问节点或获取图的强连通分量的函数。这些函数虽然也可以用列表来实现，但在 Haskell Platform 中并未预置。

我将要讨论的所有容器均由 `containers` 包提供，因此要尝试这些示例，你需要像上一节一样，将该包作为依赖项包含进来。

#### 映射

首先从*映射*开始，它可以让你高效地将值与键关联起来。不允许有重复的键，因此如果你想更改特定键的值，新值将覆盖旧值。相比之下，在使用关联列表（将映射实现为元组列表）时，你需要负责维护这种不变量。

你可以在 `Data.Map` 模块中找到映射的实现。然而，该模块中的许多函数会与内置的 `Prelude` 模块中的名称冲突。因此，在导入时你需要对模块进行限定。这里，我们将 `Data.Map` 限定为名称 `M`，这样任何来自该模块的声明都将以 `M` 为前缀，而不是 `Data.Map`。通常的做法是将限定名缩写为一个简短的单字母名称，以减少代码量。在以下示例中，我将假设模块已通过以下代码行导入：

```
import qualified Data.Map as M
`

类型本身是 `Map k a`。它接受类型参数 `k`（作为索引的键）和 `a`（值）。例如，客户与其购买的产品列表之间的映射将为 `Map Client [Product]` 类型。在示例中，你将使用更简洁的从字符串到整数的简单映射。

在前面的章节中，我介绍了创建列表的特殊语法：要么使用构造函数 `[]` 创建空列表，要么将元素列在方括号之间。Haskell 对于映射或导出其任何数据构造函数没有特殊的语法。相反，你必须使用 `empty` 创建没有键值对的映射，或者使用 `singleton`（它接受一个键和一个值）生成包含单个元素的映射。

```
*Chapter4.Containers M> M.empty
fromList []

*Chapter4.Containers M> M.singleton "hello" 3
fromList [("hello",3)]
```

映射默认显示为键值对列表。你可以通过 `fromList` 函数在该风格的列表和真实映射之间进行转换。如果两个键值对具有相同的键，则仅保留最后一个值。

```
*Chapter4.Containers M> M.fromList [("hello",1),("bye",2),("hello",3)]
fromList [("bye",2),("hello",3)]
```

在插入新值时，必须记住每个特定键只能关联一个值。这导致了在键已关联值的情况下，你可以采取两种不同的处理方式：

- 你可以完全忽略旧值，并将其替换为新值。这可以通过 `insert` 函数实现，该函数按顺序接受新键、新值以及需要更改关联关系的映射。
- 你可以将旧值与新值合并。为此，请使用 `insertWith`，其类型如下：
  ```
  (a -> a -> a) -> k -> a -> Map k a -> Map k a
  ```
  第一个参数是合并函数，当相应的键已经存在时，该函数将使用旧值和新值进行调用。在某些情况下，你可能还希望将键作为合并函数的参数；在这种情况下，你应该使用 `insertWithKey`，其第一个参数类型为 `k -> a -> a -> a`。这是 `Data.Map` 模块中一个常见模式——每当一个函数需要使用映射中的值进行调用时，就会有一个以 `WithKey` 结尾的替代函数，该函数也会将键传递给原函数。

以下是一个多次链式插入的示例：

```
*Chapter4.Containers M> :{
*Chapter4.Containers M| let m1 = M.singleton "hello" 3
*Chapter4.Containers M|     m2 = M.insert "bye" 2 m1
*Chapter4.Containers M|     m3 = M.insert "hello" 5 m2
*Chapter4.Containers M|     m4 = M.insertWith (+) "hello" 7 m3
*Chapter4.Containers M| in (m1,m2,m3,m4)
*Chapter4.Containers M| :}
( fromList [("hello",3)]
, fromList [("bye",2),("hello",3)]
, fromList [("bye",2),("hello",5)]
, fromList [("bye",2),("hello",12)] )
```

请注意，在最后一步中，映射中已存在键值对 `("hello",5)`，而 `("hello",7)` 将要被插入。你指定了加法作为合并操作，因此最终映射中得到了 `("hello",12)`。

**注意** 如果你有 C 或 Java 等命令式语言的背景，你会习惯于直接修改容器内容的函数。相比之下，Haskell 是纯函数式的，因此所有这些函数都会返回应用了相应更改后的新映射。然而，由于惰性求值（将在下一章解释），底层实现并不会在每次更改时都创建整个数据结构的全新副本。这样，性能就不会受到影响。

除了保存元素，映射还用于按键查询。`null` 函数允许你检查映射是否为空，而 `member` 则用于判断特定键是否存在于映射中。要获取键的关联值，你可以使用 `lookup`，如果键存在则返回 `Just value`，如果键不存在则返回 `Nothing`。或者，`findWithDefault` 接受一个值，在查询的键不存在时返回该值。在以下解释器会话中，你可以看到这些函数在不同情况下的作用示例：

```
*Chapter4.Containers M> M.null M.empty
True

*Chapter4.Containers M> let m = M.fromList [("hello",3),("bye",4)]

*Chapter4.Containers M> M.null m
False

*Chapter4.Containers M> M.member "hello" m
True

*Chapter4.Containers M> M.lookup "hello" m
Just 3

*Chapter4.Containers M> M.lookup "welcome" m
Nothing

*Chapter4.Containers M> M.findWithDefault 0 "welcome" m
```

你也可以使用 `delete` 函数从映射中删除键值对，如下所示：

```
*Chapter4.Containers M> M.delete "hello" m
fromList [("bye",4)]
```

除了插入和删除，你还可以通过 `adjust` 更改特定键的值。它接受一个函数，该函数将应用于旧值以得到新值。如果键不存在，则映射不会被修改。

```
*Chapter4.Containers M> M.adjust (+7) "hello" m
fromList [("bye",4),("hello",10)]
```

`insert`、`delete` 和 `adjust` 都是一个名为 `alter` 的通用函数的实例。



##### 关于`alter`函数的详细说明

该函数涵盖了所有情况。第一个参数是一个`Maybe a -> Maybe a`类型的函数。如果键尚未存在，输入将是`Nothing`；如果键已存在，输入将是包裹在`Just`中的先前值。该函数的返回值指定了如何处理该键。如果返回值为`Nothing`，则删除该键；如果返回值为`Just v`，则`v`将成为该键的新值。以下代码实现了与先前示例相同的功能：

```
*Chapter4.Containers M> M.alter (\(Just v) -> Just (v+7)) "hello" m
fromList [("bye",4),("hello",10)]
```

练习 4-2 要求你验证`alter`是否是之前介绍的函数的通用形式。

# 第 4 章 使用容器和类型类

#### 练习 4-2：修改你的映射

Haskell 库中通常包含一个完全通用的函数（例如`alter`），该函数后来在其他函数中被具体化。这使得库更易于使用。

请暂时将自己置于库设计者的位置，并使用`alter`编写`insert`、`delete`和`adjust`函数。

你也可以使用`union`、`intersection`和`difference`来合并整个映射，这些操作将根据两个映射（即使键只出现在其中一个映射中）、同时出现在两个映射中，或者仅出现在第一个映射中，分别生成一个新的映射。如果某个键在两个映射中具有不同的关联值，则第一个映射优先，并使用其值。通过使用`unionWith`、`intersectionWith`和`differenceWith`，你可以进行更精细的控制，这些函数接受一个额外的参数，该参数是一个用于合并相同键的元素的函数。

```
*Chapter4.Containers M> :{
*Chapter4.Containers M| let m1 = M.fromList [("hello",3),("bye",4)]
*Chapter4.Containers M|     m2 = M.fromList [("hello",5),("welcome",6)]
*Chapter4.Containers M| in (m1 `M.union` m2, M.intersectionWith (-) m1 m2)
*Chapter4.Containers M| :}
( fromList [("bye",4),("hello",3),("welcome",6)]
, fromList [("hello",-2)] )
```

一旦你学会了如何操作列表，通常可以将这些知识迁移到其他数据结构。对于映射，有`map`、`foldr`、`foldl`、`filter`和`partition`等函数，它们的行为与列表中的对应函数相同，但返回的是映射。同样，对于每个函数，都有一个以`WithKey`为后缀的对应函数，其参数函数也会接受你正在修改、折叠或过滤的键。让我们复制映射中的所有值，然后返回它们的和。

```
*Chapter4.Containers M> (M.map (*2) m, M.foldr (+) 0 m)
( fromList [("bye",8),("hello",6)], 7 )
```

我已经讨论过如何使用`fromList`将元组列表转换为映射。你可以使用`assocs`进行逆向转换。你可能已经注意到，映射总是以其键的排序顺序显示。映射本身维护着这个不变量，因此它可以轻松访问映射中的最大和最小元素。确实，`findMin`/`findMax`、`deleteMin`/`deleteMax`和`updateMin`/`updateMax`等函数利用了这一事实，并允许快速检索、删除或更新与这些键关联的值。

#### 集合

*集合*位于`Data.Set`模块中。它们的行为本质上与列表类似，但不允许重复。此数据类型的函数集与映射的函数集几乎相同，但只将值作为参数（集合中的元素没有键）。在以下示例中，模块`Data.Set`将被限定导入为`S`：

```
Prelude> import qualified Data.Set as S
```

你可以使用`empty`和`singleton`创建集合，这与映射的对应函数类似。`empty`创建一个空集合，`singleton`创建一个包含单个元素的集合。之后，你可以通过`insert`函数添加新元素。以下示例演示了一种创建包含元素`"welcome"`和`"hello"`的集合的方法：

```
Prelude S> S.insert "welcome" $ S.singleton "hello"
fromList ["hello","welcome"]
```

或者，你可以使用`fromList`函数直接从元素列表创建集合。列表中的重复元素将被合并为一个，因为集合中每个元素只能出现一次。

```
Prelude S> S.fromList ["hello","bye","hello"]
fromList ["bye","hello"]
```

同样，有一个`toList`函数用于将集合转换为其元素列表。这两个函数的行为提供了一种从列表中删除重复项（并且还可以按升序排序）的方法，这实际上比`nub`函数性能更高。

```
Prelude S> S.toList $ S.fromList ["duplicate","boom","duplicate"]
["boom","duplicate"]
```

如前所述，`Data.Set`的接口与`Data.Map`相似。以下代码展示了使用集合操作（在本例中是`intersection`，但`union`和`difference`也可用）的示例。你可以看到如何使用`member`函数检查成员资格。最后，与列表和映射一样，你可以使用`map`将函数应用于集合中的每个元素（但请注意，重复的结果将被压缩为一个元素，并且顺序可能不会被保留）。

```
Prelude S> :{
Prelude S| let set1 = S.insert "welcome" $ S.singleton "hello"
Prelude S|     set2 = S.fromList ["hello","bye"]
Prelude S| in ( set1 `S.intersection` set2
Prelude S|    , "welcome" `S.member` set1
Prelude S|    , S.map length set2 )
Prelude S| :}
(fromList ["hello"], True, fromList [3,5])
```

#### IntMap、IntSet、HashMap 和 HashSet

如果仅使用整数作为键，映射的效率可以大大提高。对于仅包含整数值的集合也是如此。因此，`containers`库为此提供了特定的数据类型，即`IntMap`和`IntSet`。

或者，映射上的键或集合中的值可能不是整数，但可以被几乎唯一地映射到一个整数。这种映射称为原始值的*哈希值*。`unordered-containers`包中的`HashMap`和`HashSet`类型提供了映射和集合的实现，其键和元素分别可以被哈希处理；如果类型可以被哈希处理，那么这比本节讨论的`Map`和`Set`类型要高效得多。

与任何其他值一样，以下容器可以相互嵌套：列表的集合、具有字符串键和列表数值的映射等。在练习 4-3 中，你将使用一个以集合为值的映射来对商店中的客户列表进行分类。

#### 练习 4-3：对客户进行分类

出于分析目的，根据客户类型（如政府组织、公司或个人）对其进行分类是很有意义的。首先，创建一个新的数据类型来表示这些客户类型：

```haskell
data ClientKind = GovOrgKind | CompanyKind | IndividualKind
```

现在，创建一个名为`classifyClients`的函数，该函数遍历一个客户列表（类型为`[Client Integer]`，其中`Client`的定义与上一章相同）并生成一个类型为`Map ClientKind (Set (Client Integer))`的值。你应该创建两个不同的实现：

- 第一个实现应逐个元素遍历列表，对每个元素执行分类，决定要修改哪个映射项，然后将其自身添加到集合中。
- 第二个实现应首先创建对应于三种不同种类的列表，最后将这些列表转换为集合，并从它们生成上述映射。

你可以创建一个大的客户列表并运行这两个实现，以比较哪个在速度上表现更好。

#### 树



# 使用容器与类型类

树由节点组成，每个节点持有一个值，并且可能包含其他树作为子节点。在 `Data.Tree` 模块中，这些子节点被表示为一个裸的树列表，有时被称为森林（forest）。请注意，这种表示并非针对任何特定用途。对于某些算法，您可能希望使用其他类型的树，例如 AVL 树或红黑树。针对这些情况，我们有专门的包支持这些数据类型，例如 `TreeStructures`、`AvlTree` 和 `RBTree`。以下是定义 `Data.Tree.Tree` 的代码：

```
data Tree a = Node { rootLabel :: a, subForest :: Forest a }

type Forest a = [Tree a]
```

`type` 关键字（我尚未介绍）用于创建*类型别名*，即为一个类型提供替代名称。通常，它用于用一个更短或更具表现力的名称来称呼一个较大的类型。例如，您可以引入以下为那些返回布尔值的函数提供的别名：

```
type Predicate a = a -> Bool
```

![](img/index-141_1.jpg)

## 第 4 章 使用容器与类型类

类型别名及其扩展在所有情况下都是可互换的。也就是说，您也可以将 `filter` 的类型写为 `Predicate a -> [a] -> [a]`，编译器对此不会有问题。相比之下，使用 `newtype` 定义替代名称的另一种方式不会使类型等效。何时使用第二种方案将在本章后面介绍。

您可能已经知道，有几种遍历树的方式（例如遍历其所有元素），这些方式大致分为两类：深度优先遍历和广度优先遍历。在深度优先遍历中，树中的每个节点递归地访问其子树。对于何时访问节点本身的值，仍然存在选择：在任何子树之前（前序遍历）或所有子树都访问完之后（后序遍历）。图 4-1 展示了这两种遍历树元素的方式。

***Figure 4-1.** 以前序、后序和广度优先方式遍历*

让我们尝试实现一个以前序方式遍历树的函数，将一个函数应用于每个值，并将结果列表返回。

```
import Data.Tree

preOrder :: (a -> b) -> Tree a -> [b]
preOrder f (Node v subtrees)
    = let subtreesTraversed = concat $ map (preOrder f) subtrees
      in f v : subtreesTraversed
```

请注意代码如何使用 `map` 函数将部分求值的 `preOrder f` 应用于每个子树。这样，您将为每个子树获得一个元素列表，而 `map` 将返回一个列表的列表。因此，您需要将其展平以获得单个列表，这通过使用 `concat` 实现。实际上，这种将 `map` 应用于列表然后展平结果列表的模式非常常见，以至于 `Prelude` 包含一个函数 `concatMap f`，它正是定义为 `concat . map f`。您可以检查该函数在图 4-1 所示的树上是否工作。

```
pictureTree :: Tree Int
pictureTree = Node 1 [ Node 2 [ Node 3 []
                              , Node 4 []
                              , Node 5 [] ]
                     , Node 6 [] ]

-- In GHCi
*Chapter4.Containers> preOrder show pictureTree
["1","2","3","4","5","6"]
```

这种前序遍历可以通过使用 `Data.Tree` 模块中定义的 `flatten` 函数来实现。然而，它不对节点值应用任何操作；它只是按原样返回它们。广度优先遍历可以通过 `levels` 函数获得，其中每个层级也作为一个列表返回。

```
*Chapter4.Containers> flatten pictureTree
[1,2,3,4,5,6]
*Chapter4.Containers> levels pictureTree
[[1],[2,6],[3,4,5]]
```

像任何其他容器一样，Haskell 中的树支持在其上映射和折叠。然而，这些操作并非通过同一模块中的函数，而是通过 `Prelude` 中的 `fmap` 函数和 `Data.Foldable` 中的 `foldr` 函数提供。在本章的剩余部分，我将讨论为什么会这样。

```
*Chapter4.Containers> fmap (*2) pictureTree
Node { rootLabel = 2
     , subForest = [ Node { rootLabel = 4
                          , subForest = [ Node { rootLabel = 6
                                               , subForest = [] }
                                       , Node { rootLabel = 8
                                               , subForest = [] }
                                       , Node { rootLabel = 10
                                               , subForest = [] } ] }
                  , Node { rootLabel = 12, subForest = [] } ] }
*Chapter4.Containers> Data.Foldable.foldr (+) 0 pictureTree
```

#### 图

树只是一种更通用数据结构（称为*图*）的实例。图由一组顶点组成，通过一组边连接。在 `Data.Graph` 的实现中，节点始终由整数标识，边是有向的（从 `a` 到 `b` 的边并不意味着从 `b` 到 `a` 的边）且没有权重。

有两种创建图的方式：

* 当您有一个节点列表时，使用 `graphFromEdges`；每个节点由一个键标识并持有一个值，并且对于每个节点，您还有其邻居列表——即，任何其他从该节点接收边的节点列表。在这种情况下，您调用 `graphFromEdges`，它接受一个三元组列表 `(value, key, [key])`，最后一个组件是前述的邻居列表。作为返回，您会得到一个图，还有两个函数。第一个函数类型为 `Vertex -> (node, key, [key])`，将图中的顶点标识符映射到相应节点的信息；第二个函数类型为 `key -> Maybe Vertex`，实现反向映射：从键到顶点标识符。
* 如果您已经拥有整数标识符形式的图，您可以改用 `buildG`。此函数接受两个参数：一个包含最小和最大标识符的元组（其边界），以及一个对应于图中每条有向边的二元组列表。

有大量用于检查图本身的函数，例如 `vertices` 和 `edges`，它们返回与其名称对应的集合。然而，此模块的强大之处在于，它提供了完整的用于遍历图中元素并对其进行操作的函数集，这些函数通常手工实现相当棘手。例如，假设您有一个建造时间机器的待办事项列表。然而，这些任务有某种相对顺序。要建造时间机器的门，您首先需要购买制造门所需的铝材。这种顺序可以用图来表示，其中如果 `a` 必须在 `b` 之前完成，则存在一条从 `a` 到 `b` 的边。以下代码生成图 4-2 中的第一个图：

```
import Data.Graph

timeMachineGraph :: [(String, String, [String])]
timeMachineGraph =
    [("wood","wood",["walls"]), ("plastic","plastic",["walls","wheels"])
    ,("aluminum","aluminum",["wheels","door"]),("walls","walls",["done"])
    ,("wheels","wheels",["done"]),("door","door",["done"]),("done","done",[])]

timeMachinePrecedence
    :: (Graph, Vertex -> (String,String,[String]), String -> Maybe Vertex)
timeMachinePrecedence = graphFromEdges timeMachineGraph
```

您可以通过请求元素的*拓扑排序*来制定建造时间机器的计划。在这种排序方案中，每个节点 `n` 始终位于任何从 `n` 接收边的节点之前。请注意，在示例中，已经使用顶点与键之间的映射来使用字符串表示（而非内部整数标识符）编写结果。

```
*Chapter4.Containers> :{
*Chapter4.Containers> let (g,v,_) = timeMachinePrecedence
*Chapter4.Containers> in map (\x -> let (k,_,_) = v x in k) $ topSort g
*Chapter4.Containers> :}
["wood","plastic","walls","aluminum","door","wheels","done"]
```

大多数人都不知道关于时间机器的一个细节是，你不能用一台机器旅行到任何时间点。相反，每台机器都有一些



```
你可以旅行的点，但可能只能单向到达某个点。因此，进行时间旅行时，必须确保能到达想去的时间点，或者能返回初始点。你可以将这些约束建模为一张图。从每个年份出发，你会有一条边连接到每个可到达的年份。以下代码将这一思想应用到了图 4-2 的第二个图中：

`timeMachineTravel :: Graph`

`timeMachineTravel = buildG (103,2013)`

![](img/index-145_1.jpg)

```
[(1302,1614),(1614,1302),(1302,2013),(2013,1302),(1614,2013)
,(2013,1408),(1408,1993),(1408,917),(1993,917),(917,103),(103,917)]
```

***图 4-2.** 关于时间机器的图*

你可能会问能否从 1302 年旅行到 917 年；`path` 函数会给出答案。实际上，如果你想知道从该年份出发能到达的所有顶点，可以使用 `reachable` 来查找。让我们看一些从 1302 年开始的例子：

```
*Chapter4.Containers> path timeMachineTravel 1302 917
True
*Chapter4.Containers> reachable timeMachineTravel 1302
[1302,2013,1408,917,103,1993,1614]
```

如何划分顶点集，使得同一集合内的年份之间始终可以互相旅行？这种划分中的每个组成部分称为一个*强连通分量*。

你可以使用 `scc` 来获取它，该函数会返回一组树，每棵树指定一个这样的分量。但如果直接运行这个函数，你会得到一些非常庞大的输出。这是因为使用 `buildG` 创建图时，库会为介于中间的所有标识符创建顶点。因此，你将过滤掉那些只有单个节点的树。这种过滤会剔除初始列表中没有的顶点，以及只有一个元素的连通分量。以下是过滤代码：

```
*Chapter4.Containers> filter (\(Node { subForest = s }) -> s /= []) $ scc timeMachineTravel
[Node { rootLabel = 103
, subForest = [
Node { rootLabel = 917, subForest = []}]}
, Node { rootLabel = 2013
, subForest = [
Node { rootLabel = 1302
, subForest = [
Node { rootLabel = 1614
, subForest = [] } ] } ] } ]
```

之前的输出显然不太容易处理。如果不用 `buildG`，而是用 `graphFromEdges` 来表示图，输出会好得多。你只需要使用 `stronglyConnComp`。一种特殊类型 `SCC` 用于表示每个分量。你需要运行 `flattenSCC` 来获取可打印的版本，如下例所示：

```
*Chapter4.Containers> map flattenSCC $ stronglyConnComp timeMachineGraph
[["done"],["door"],["walls"],["wood"],["wheels"],["plastic"],["aluminum"]]
```

### 特设多态：类型类

到本书目前这个阶段，你已经见过 Haskell 平台中多个函数的类型。但是，如果你查看 `Data.Map` 或 `Data.Set` 模块中的某些函数，你会发现一些尚未解释的东西。

```
*Chapter4.Containers> :t M.insert
M.insert :: Ord k => k -> a -> M.Map k a -> M.Map k a
```

注意 `Ord k` 是如何通过 `=>` 与类型的其余部分分隔开的（不要与函数类型中使用的箭头 `->` 混淆）。`Ord k` 的目的是约束类型变量 `k` 可以取的可能类型集合。这与之前章节中列表函数的参数多态不同。在这里，你要求该类型附带一些函数。这种多态被称为*特设多态*。在这种情况下，`Ord` 类型类表示该类型必须提供比较运算符（如 `<` 或 `==`）的实现。因此，它形式化了我之前谈到的默认顺序的概念。

#### 声明类和实例

*类型类*（通常简称为*类*）是一组函数及其类型的声明，它有一个名称（在前面的例子中是 `Ord`）。类型类的声明语法如下：

```
class ClassName variable where
    oneFunction :: oneType
    ...
    otherFunction :: otherType
```

声明中引入的变量可以在函数中用于引用支持该类型类的类型。例如，客户和时间机器都有一个名称，因此你可以引入一个类型类来表达“这种类型的值有一个名称”这个概念，并称之为 `Nameable`。注意类型变量 `n` 如何在函数 `name` 的类型中使用，如下所示：

```
class Nameable n where
    name :: n -> String
```

现在查看 `name` 的类型，它声明了作为 `Nameable` 的约束。

```
*Chapter4.TypeClasses> :t name
name :: Nameable n => n -> String
```

从现在开始，使用 `name` 函数也会带来相关的限制，必须在相应的类型声明中指定这些限制。一个使用 `Nameable` 的例子可能涉及一个在类型类外部声明的函数，该函数返回名称的首字母。

```
initial :: Nameable n => n -> Char
initial n = head (name n)
```

当然，拥有类型类的主要目的是声明某些特定类型支持该类引入的操作。这样的类型被称为类型类的*实例*。这种事实的声明必须包含类中声明的函数的实现。

```
instance ClassName Type where
    oneFunction = ... -- 实现
    ...
    otherFunction = ... -- 实现
```

沿用前面的例子，以下是 `Client` 对 `Nameable` 类型类的实例化。提醒一下，这个类型在第 [3](https://doi.org/10.1007/978-1-4842-8581-7_3) 章中是这样定义的：

```
data Person = Person { firstName :: String, lastName :: String }
    deriving (Show, Eq, Ord)

data Client i = GovOrg { clientId :: i, clientName :: String }
             | Company { clientId :: i, clientName :: String
                       , person :: Person, duty :: String }
             | Individual { clientId :: i, person :: Person }
             deriving (Show, Eq, Ord)
```

在实例声明中，你需要包含整个类型。这意味着你必须同时写入声明中应应用的类型参数（在本例中是 `i` 参数）。

```
instance Nameable (Client i) where
    name Individual { person = Person { firstName = f, lastName = n } }
        = f ++ " " ++ n
    name c = clientName c
```

**注意** 不应将 Haskell 中的类型类与面向对象（OO）编程中的类混淆。实际上，如果非要建立联系，你可以将类型类视为这些语言中的接口，但它们有更多应用，例如在契约中将多个类型关联在一起（例如，指定一个 `IntSet` 包含 `Int` 类型的元素）。*实例*一词在两种语言中也被使用，但含义截然不同。在 OO 语言中，它指的是类的具体值，而在 Haskell 中，它指的是类型对类的实现。这指向了第三个区别：在 OO 中，类的声明包含它实现的所有接口的列表，而在 Haskell 中，类型的声明与其类型类的实现是分离的。事实上，在某些情况下，它们甚至位于不同的模块中（这些实例被称为*孤儿*实例）。

当你使用一个实现了某个类的类型时，Haskell 编译器必须查找相应的实例声明。它通过查找所有导入的模块来进行，无论这些模块是如何导入的。目前，无法阻止导入实例声明。这意味着，如果你看到类似下面的源代码，它可能不是错误（如果不导入任何东西，这样的声明有什么意义？），而是导入了在 `Module` 中找到的实例声明：

```
import Module ()
```



