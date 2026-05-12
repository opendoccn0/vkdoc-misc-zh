# A. Serrano Mena 著，《实战 Haskell》，[`doi.org/10.1007/978-1-4842-8581-7_6`](https://doi.org/10.1007/978-1-4842-8581-7_6#DOI)

## 第 6 章 使用 Monad 了解你的客户

### 数据挖掘

数据挖掘是一个广阔的领域，包含多种使用统计学、机器学习和人工智能的算法；其核心是从数据中发现不同的模式。本章和下一章将讨论以下两项具体任务：

-   基于用户信息与购买历史，识别使用时空机器商店的不同客户类型。*聚类*试图辨别具有共同属性的元素组（在数据挖掘术语中称为*簇*）。希望通过这些信息，市场团队能更有针对性地进行营销活动。
-   检测每种客户类型的购买习惯。这将使你能够定制折扣（本书最后部分将对折扣进行更多讨论）。为此，核心思路是学习*关联规则*，并利用它们推导出结论。

**注意：** 由于商店销售时空机器，你本可以利用机器穿越时空，查看未来的趋势。但这多少有些不道德，因此应尽量使用当前的数据和技术来提升市场表现。

### 实现 K-means

*K-means* 是在数据集上执行聚类的最简单算法之一。此处，信息被表示为 *n* 维空间中的一组点，每个点代表一个不同的观测事实。两个事实之间的相似性对应于它们点之间的距离。该算法的具体任务是将整个点集划分为 *k* 个分区，使得每个分区内点的聚合距离最小化。

![](img/index-199_1.jpg)

**注意：** 要创建的分区数量通常用 *k* 表示，并且必须作为输入显式提供给算法。需要事先指定分区数量是 K-means 的缺点之一。文献中提出了多种方法来确定最佳 *k* 值。[`en.wikipedia.org/wiki/Determining_the_number_of_clusters_in_a_data_set`](http://en.wikipedia.org/wiki/Determining_the_number_of_clusters_in_a_data_set) 上的维基百科文章总结了各种方法。

例如，图 6-1 显示了一组二维点。 在该点集上以 *k=3* 执行了 K-means 算法。算法的输出（即三个点簇）在图中通过绘制它们时使用的共同形状来区分。簇 1 用圆形绘制，簇 2 用三角形绘制，簇 3 用叉号绘制。

***图 6-1.** 一个示例数据集上的聚类结果*

这个例子展示了 K-means 的一个主要特性：它仅适用于可以定义距离和邻近性概念的向量。另一种方法是使用元组来表示信息，但使用元组会带来一个问题：向量的分量数量在算法的所有使用中应保持恒定。这是一个不合理的假设，因为考虑某些新信息（例如，决定也根据年龄进行聚类）将需要更改所有类型定义。另一种可能性是使用列表，但这会失去元组提供的安全性保障（因为列表可以有不同数量的元素）。最好的选择是定义一个新的类型类 `Vector`，所有支持所需距离运算的数据类型都将作为其实例。

```haskell
class Vector v where
  distance :: v -> v -> Double
```

以下是使用欧几里得距离度量对数值对的一种可能实现：

```haskell
{-# LANGUAGE FlexibleInstances #-}
instance Vector (Double, Double) where
  distance (a,b) (c,d) = sqrt $ (c-a)*(c-a) + (d-b)*(d-b)
```

**注意：** Haskell 报告只允许对类型形状为“名称后跟一列不同类型变量”的声明进行实例声明。前面的定义不符合此要求，因此编译器会报错。然而，如果你启用 `FlexibleInstances` 扩展，GHC 支持此类声明。

此外，你还需要指定如何将数据中的一项转换为其对应的向量。同样，使用类型类是最佳方式。但这次你需要指定参与类型类的两种类型：要转换的项的类型以及它们被转换成的向量的类型。你可以通过使用*多参数类型类*（其语法与单参数类型类相同）并启用 `MultiParamTypeClasses` 扩展来实现这一点。然而，具有两个或更多参数的类型类的概念已不仅仅是面向对象语言中的接口，而更像是两种不同类型之间的契约。

使用这些类型类可能会比较棘手；本书将探讨它们的含义。可转换为向量的元素，其名称理所当然地是 `Vectorizables`。以下是其定义以及一个在 `Double` 对之间执行恒等转换的简单实例：

```haskell
{-# LANGUAGE MultiParamTypeClasses #-}
class Vector v => Vectorizable e v where
  toVector :: e -> v

instance Vectorizable (Double,Double) (Double,Double) where
  toVector = id
```

K-means 算法描述一个簇的方式是为每个簇使用一个向量，称为该簇的*质心*。数据集中的每个元素被分配到其质心离数据点最近的簇。了解这一点后，你已经对 K-means 的类型应该是什么样有了初步想法。

```haskell
kMeans :: (Vector v, Vectorizable e v)
       => Int          -- 质心数量
       -> [e]          -- 信息
       -> [v]          -- 收敛后的质心
```

K-means 算法很简单。在第一阶段，它生成 *k* 个向量，这些向量将用作初始质心。然后，每个点被分配到最近质心所在的簇。这样，就创建了数据点的第一个分区。在所有点分配完毕后，算法计算新的质心。每个簇的更新后质心将是该簇中所有点的平均值。这些新质心将作为新一轮簇点分配和质心更新阶段的输入，如此循环。直到某个时刻，簇将变得稳定：分区和簇不再变化。于是，过程停止，并将质心作为最终结果返回。

图 6-2 以图表形式描绘了这一过程。

![](img/index-202_1.png)

***图 6-2.** K-means 算法*

让我们逐步实现每一步，最后将所有部分整合成一个完整的算法。生成初始向量有几种选择。一种可能性是生成随机向量；另一种是从数据集中选择 *k* 个向量（这称为 Forgy 方法）。最佳选择是抽象化此选择过程，并为 `kMeans` 函数添加一个额外的参数，用于传入生成初始值的函数。这种情况下，函数的类型将变为：

```haskell
kMeans :: (Vector v, Vectorizable e v)
       => (Int -> [e] -> [v]) -> [e] -> [v]
```



#### 集群分配阶段

集群分配阶段应接收当前质心和集合中的元素，并决定每个元素对应的质心。这是基于邻近性完成的。由于你有一个键（簇）到值（点）的映射，因此使用`Map`来保存分配是有意义的。这意味着你需要在`Vector`类型类中包含一个额外的`Ord v`约束，因为`Map`键必须满足这一要求。

这个集群分配阶段可以分为两个不同的任务。第一个任务是创建一个`Map`，其中所有键都分配给空列表。此时存在一个隐含的假设：在算法的任何阶段，不会有两个键相同，但在更完整的实现中，这应该被处理。第二个任务应逐个元素处理，找到离它最近的质心，然后将该元素添加到所选质心的列表中。请记住，你必须首先使用`toVector`函数将元素转换为向量。以下代码使用`fold`来创建初始映射以及更新数据集中的每个元素：

```haskell
import Data.List
import qualified Data.Map as M

clusterAssignmentPhase :: (Ord v, Vector v, Vectorizable e v)
                        => [v] -> [e] -> M.Map v [e]
clusterAssignmentPhase centroids points =
    let initialMap = M.fromList $ zip centroids (repeat [])
    in foldr (\p m -> let chosenC = minimumBy (compareDistance p) centroids
                      in M.adjust (p:) chosenC m)
             initialMap points
    where compareDistance p x y = compare (distance x $ toVector p)
                                         (distance y $ toVector p)
```

#### 计算新质心

最后，你必须计算每个簇的新质心。为此，你需要将簇中的元素映射到一个向量。你现在可以看到，`Vector`类型类中遗漏了一个额外的函数：计算一组向量的质心。因此，让我们扩充该类型类，并为`Double`对实现它。我们还添加`Ord v`作为`Vector`的超类，因为`Map`操作需要它。

```haskell
class (Ord v) => Vector v where
    distance :: v -> v -> Double
    centroid :: [v] -> v

instance Vector (Double, Double) where
    distance (a,b) (c,d) = sqrt $ (c-a)*(c-a) + (d-b)*(d-b)
    centroid lst = let (u,v) = foldr (\(a,b) (c,d) -> (a+c,b+d)) (0,0) lst
                       n = fromIntegral $ length lst
                   in (u / n, v / n)
```

有了这个新函数，实现新质心的计算就变得简单了。代码的思路如下：对于每个簇（因此你需要使用`fmap`），将关联元素列表转换为向量（因此在对每个元素应用的函数内部，你需要使用`map toVector`），然后获取这一组的质心。最后，你将`Map`转换成一个由`(old, new)`元素组成的列表。

```haskell
newCentroidPhase :: (Vector v, Vectorizable e v) => M.Map v [e] -> [(v,v)]
newCentroidPhase = M.toList . fmap (centroid . map toVector)
```

#### 停止条件

尽管已知该算法会收敛，但你可能希望当连续质心之间的变化量小于某个阈值时停止迭代。因此，代码中包含一个函数，用于计算总变化量并将其与预定义值进行比较。

```haskell
shouldStop :: (Vector v) => [(v,v)] -> Double -> Bool
shouldStop centroids threshold =
    foldr (\(x,y) s -> s + distance x y) 0.0 centroids < threshold
```

#### K-means 算法整合

有了所有这些部分，你终于可以封装 K-means 的初始代码了。

```haskell
kMeans :: (Vector v, Vectorizable e v)
       => (Int -> [e] -> [v])  -- 初始化函数
       -> Int                    -- 质心数量
       -> [e]                    -- 数据
       -> Double                 -- 阈值
       -> [v]                    -- 最终质心
kMeans i k points = kMeans' (i k points) points

kMeans' :: (Vector v, Vectorizable e v)
        => [v] -> [e] -> Double -> [v]
kMeans' centroids points threshold =
    let assignments = clusterAssignmentPhase centroids points
        oldNewCentroids = newCentroidPhase assignments
        newCentroids = map snd oldNewCentroids
    in if shouldStop oldNewCentroids threshold
       then newCentroids
       else kMeans' newCentroids points threshold
```



#### 测试 kMeans

为了测试 `kMeans`，这里提供一个生成 *k* 个向量 `(i, i)` 的小函数，其中 `i` 从 1 到 `k`：

```
initializeSimple :: Int -> [e] -> [(Double,Double)]

initializeSimple 0 _ = []

initializeSimple n v = (fromIntegral n, fromIntegral n)
                       : initializeSimple (n-1) v
```

使用这段代码，你可以在解释器中运行 K-means 的第一个示例。

```
*Chapter6.KMeans> let info = [(1,1),(1,2),(4,4),(4,5)]::[(Double,Double)]
*Chapter6.KMeans> kMeans initializeSimple 2 info 0.001
[(1.0,1.5),(4.0,4.5)]
```

为了检验你是否理解了这个初始 K-means 实现中所有模块如何结合，请完成**练习 6-1**，其中对代码进行了检测，以生成算法运行过程中的一些统计信息。

### 练习 6-1. 统计步数

在分析迭代算法的性能时，通常会关注达到阈值之前所执行的递归步数。请增强之前的 K-means 实现，使其将这一数值作为 `kMeans` 函数的额外输出。

### Lenses

K-means 算法通常以更命令式的方式表达，其中质心和误差是每次迭代中更新的变量，直到阈值大于误差。更常见的语言与 Haskell 之间的一个巨大差异在于数据结构的查询和访问方式——这通常需要借助模式匹配或记录（使用记录更新语法，或通过编译器自动生成的辅助函数）来完成。

*Lenses* 允许你使用与其他语言中典型的点符号极为相似的语法来查询和更新数据结构。然而，这种符号完全定义在库中，而非语言本身的一部分。这应该让你体验到 Haskell 语言的强大之处：它允许你表达数据访问和更新的框架，并将其嵌入到语言中。

一个 Lens 封装了数据结构中特定字段的 getter 和 setter。从这个角度看，它类似于 JavaBean 或 C# 属性。除此之外，特定的 Lens 库还包含许多组合子，用于将多个 Lens 组合在一起（例如，用于链式访问结构的深层部分），并提供更易识别的语法（例如，使用 `+=` 通过添加某个量来更新数值字段）。

你可能已经注意到，在前一段中，我使用了短语*某个* lens 库，而不是*那个* lens 库。Haskell 社区并没有为这项任务定义首选或明确的库。一些 Lens 包包括 `lens`、`fclabels`、`data-accessor` 和 `data-lens`。最常用的是 Edward A. Kmett 的 `lens` 库。不过，有一个问题：这个库非常庞大。因此，我们将从 `microlens` 库开始，它以便于消化（*digestible*）的方式提供了 `lens` 中最常见的特性。无论如何，所有包的主要思想都是相同的。它们在不同的理论基础上（Lens 如何在内部表示和组合）以及实现本身有所不同，但外部接口差异不大。

尽管我说的是“`microlens` 库”，但实际上它是一组相关的库。`microlens` 库本身只提供核心抽象。相反，我假设你已经将 `microlens-platform` 添加为项目的依赖项，或者在启动 GHCi 会话之前已安装该库。该库将 `microlens` 库中最重要的功能暴露在单个 `Lens.Micro.Platform` 模块中，也就是你需要导入的模块。

经过这番介绍，让我们聚焦于如何在你的代码中使用 Lens。以下是第 3 章中 `Client` 和 `Person` 的定义：

```
data Client i = GovOrg i String
              | Company i String Person String
              | Individual i Person

data Person = Person String String
```

之前，这些定义使用了记录语法，但这里我给出了原始版本，因为一旦为它们创建了 Lens，使用记录访问器的用处就消失了。

为每个字段生成 Lens 有两种方法。第一种方法是手动编写 Lens。虽然听起来很困难，但实际上非常简单；你只需要通过模式匹配定义 getter 和 setter。

让我们为 `Person` 数据类型实现这一点。

```
firstName :: Lens' Person String
firstName = lens (\(Person f _) -> f)
                 (\(Person _ l) newF -> Person newF l)

lastName :: Lens' Person String
lastName = lens (\(Person _ l) -> l)
                (\(Person f _) newL -> Person f newL)
```

这些是简单 Lens 的示例，其中结构体的类型在值变化时不会改变。因此，我们使用 `Lens'` 类型而不是 `Lens`。然而，有些情况下你希望类型发生变化。例如，假设你有一个 `Client Int`，并且想要将标识符更新为 `Double` 值。那么该客户端的类型将变为 `Client Double`。因此，你需要完整的 Lens，它通过额外的类型变量来表示内部值的不同类型。示例如下：

```
{-# LANGUAGE LambdaCase #-}

identifier :: Lens (Client i) (Client j) i j
identifier = lens (\case (GovOrg i _) -> i
                         (Company i _ _ _) -> i
                         (Individual i _) -> i)
                  (\client newId -> case client of
                      GovOrg _ n -> GovOrg newId n
                      Company _ n p r -> Company newId n p r
                      Individual _ p -> Individual newId p)
```

Lens 不必仅反映数据定义中的字段。每当你有一个定义明确的获取和返回值的方法时，都可以生成一个 Lens。例如，假设 `Person` 的名字中不包含空格。那么，你可以为全名创建一个 Lens：获取时会将名字和姓氏用空格连接，而设置时会将名称拆分为两部分，并为每个字段分配一个部分。

```
fullName :: Lens' Person String
fullName = lens (\(Person f l) -> f ++ " " ++ l)
                (\_ newFullName -> case words newFullName of
                    f:l:_ -> Person f l
                    _ -> error "Incorrect name")
```

但大多数情况下，你希望生成基本的 Lens，仅用于获取和设置结构体中的字段，而这项任务会产生大量样板代码。Haskell 的哲学不允许编写如此多的重复代码，因此该库的作者包含了一种自动创建 Lens 的工具。要使用它，你需要使用记录语法编写数据声明，但字段名使用下划线开头。例如：

```
data Client i = GovOrg { _identifier :: i, _name :: String }
              | Company { _identifier :: i, _name :: String
                        , _person :: Person, _duty :: String }
              | Individual { _identifier :: i, _person :: Person }
              deriving Show

data Person = Person { _firstName :: String, _lastName :: String }
              deriving Show
```

现在，你需要请求库为你创建 Lens。首先，你需要启用 `TemplateHaskell` 扩展，它允许自动生成代码。然后，你需要对每个数据类型调用 `makeLenses`。注意在类型名前使用两个单引号。

```
{-# LANGUAGE TemplateHaskell #-}

makeLenses "Client
makeLenses "Person
```

*这就完成了！* 你想要的代码已在后台为你生成。

### TEMPLATE HASKELL

Template Haskell 是 GHC 中包含的一种元编程工具的名称。元编程是指那些允许你修改编译器将要生成的代码的技术，通常会自动生成新代码。在 Lisp 语言中，元编程是一种编译时宏的形式。

你已经见过一个元编程的例子：内置类型类的 `deriving` 机制。



#### 模板 Haskell 与透镜

`Template Haskell` 为 GHC 编译器提供了可扩展接口，允许库作者提供自己的代码修改工具，就像 `microlens` 库所做的那样。Hackage 上还有许多其他库使用了 `Template Haskell`；例如，`derive` 包含了许多其他类型类的自动派生，如 `NFData`。

`Template Haskell` 并非 Haskell 2010 报告的一部分，因此通常情况下，你的代码按原样难以轻松移植到其他 Haskell 编译器。不过，GHC 提供了一个命令行参数 `-ddump-splices`，用于输出 `Template Haskell` 生成的代码。如果你需要完全兼容，可以将其复制回去。

现在你已经知道如何创建透镜，是时候使用它们了。使用透镜可以执行的基本操作之一就是查询值。为此，你可以使用 `view` 函数或 `(^.)` 运算符。

```
*Chapter6.Lenses> let p = Person "John" "Smith"
*Chapter6.Lenses> (view firstName p, p^.lastName)
("John","Smith")
```

透镜最棒的一点是，它们可以通过 `(.)` 运算符（与函数组合使用的运算符相同）进行组合，从而创建新的透镜。这特别让字段访问具有了类似 C 语言的感觉。

```
*Chapter6.Lenses> let client = Individual 3 (Person "John" "Smith")
*Chapter6.Lenses> view (person . lastName) client
"Smith"
*Chapter6.Lenses> client^.person.fullName
"John Smith"
```

更新操作使用 `set` 函数或 `(.~)` 运算符完成。你会注意到，这里的语义与 Haskell 这样的纯函数式语言是兼容的。更新后会返回数据结构的一个新副本，字段值已被更新，原始元素不会被原地修改。

```
*Chapter6.Lenses> set identifier 4 client
Individual { _identifier = 4,
_person = Person {_firstName = "John", _lastName = "Smith"}}
*Chapter6.Lenses> person.lastName .~ "Kox" $ client
Individual {_identifier = 3,
_person = Person {_firstName = "John", _lastName = "Kox" }}
```

## 第 6 章 使用单子了解你的客户

虽然在组合透镜操作方面很有用，但将待更新结构作为函数的最后一个参数有时可能较难阅读。为此，`lens` 包含了 `(&)` 运算符，它会翻转参数顺序，使你能够在开头使用该值。

```
*Chapter6.Lenses> client & person.fullName .~ "Marianne Kox"
Individual {_identifier = 3,
_person = Person { _firstName = "Marianne", _lastName = "Kox" }}
```

透镜的另一个优点是包含了许多组合子，类似于 C 或 Java 中常见的组合更新运算符（即 `+=` 或 `*=`）。它们始终遵循相同的命名模式：将当前值与新值组合的运算符名称，后跟波浪号。

```
*Chapter6.Lenses> client & identifier +~ 2
Individual { _identifier = 5, _person = Person {_firstName = "John", _
lastName = "Smith"}}
```

所有这些运算符都是更通用的函数 `over` 或其运算符形式 `(%~)` 的具体实例，该函数接受一个函数应用于透镜所指向的字段。

```
*Chapter6.Lenses> client & over identifier (+2)
Individual { _identifier = 5,
_person = Person {_firstName = "John", _lastName = "Smith"}}
*Chapter6.Lenses> import Data.Char  -- 用于引入 toUpper
*Chapter6.Lenses> client & person.fullName %~ (map toUpper)
Individual {_identifier = 3,
_person = Person { _firstName = "JOHN", _lastName = "SMITH" }}
```

库中包含了许多针对不同类型设计的透镜。例如，有一组透镜 `_1` 到 `_9`，只要元组长度足够，它们就可以访问元组的每个分量。

```
*Chapter6.Lenses> ("a","b") & set _1 "c"
("c","b")
*Chapter6.Lenses> ("a","b") & set _3 "c"
<interactive>:
No instance for (Field3 ([Char], [Char]) b0 a0 [Char])
arising from a use of `_3'
Possible fix:
add an instance declaration for
(Field3 ([Char], [Char]) b0 a0 [Char])
In the first argument of `set', namely `_3'
```



在`(&)`的第二个参数中，即`set _3 "c"`

表达式：`("a", "b") & set _3 "c"`

有时，所提及字段的值可能无法获取。例如，在用于获取列表头部和尾部的镜头（lens）中就会发生这种情况。此时，你有两种选择：要么使用`(^?)`操作符，它会将返回值包裹在`Maybe`中；要么使用`(^?!)`，它不包裹值，但如果元素不可用则会报错。

更新操作使用与之前相同的操作符：

```
*Chapter6.Lenses> "abc"^?_head
Just 'a'
*Chapter6.Lenses> "abc"^?!_tail
"bc"
*Chapter6.Lenses> "abc" & (_head .~ 'd')
"dbc"
*Chapter6.Lenses> "abc" & (_tail %~ map toUpper)
"aBC"
```

在 Haskell 中，最常用的列表分割方式是将其分为头部和剩余部分（尾部），但你也可以从末尾进行分割。镜头库提供了用于访问列表最后一个元素的镜头，以及访问不含该最后一个元素的列表的镜头，即`_last`和`_init`。

```
*Chapter6.Lenses> "abc"^?_init
Just "ab"
*Chapter6.Lenses> "abc" & (_last %~ toUpper)
"abC"
```

如前所述，镜头库的发行版中还包含了许多用于列表、映射和集合的其他镜头。如果你决定使用`microlens`，请记得检查这些实例。

1. 严格来说，它们不是`Lens`，而是`Traversal`。

## 第 6 章 使用单子（Monad）了解你的客户

最后，我将讨论`traversed`镜头。该镜头允许你进入列表（或通常任何属于`Traversable`类型类的实例，也包括树和映射）内部，并使用进一步的镜头更新其中的每个元素。例如，如果你有一个人员数组，你可以使用该镜头将所有名字改为大写。

```
*Chapter6.Lenses> let people = [Person "Jack" "Smith", Person "Mary" "B."]
*Chapter6.Lenses> people & traversed.firstName %~ map toUpper
[ Person {_firstName = "JACK", _lastName = "Smith"}
, Person {_firstName = "MARY", _lastName = "B."} ]
```

练习 6-2 将有关`microlens`库的信息应用于时间机器。我鼓励你完成该练习，以深入了解镜头。

### 练习 6-2. 时间机器镜头

为你之前章节创建的`TimeMachine`数据类型生成镜头，包括之前提到的所有信息以及价格。使用这里介绍的操作符，创建一个函数，该函数给定一个时间机器列表，将价格提高给定的百分比。

让我们使用镜头来重写 K-means 的实现。不用为需要保存的每条信息设置不同的参数，而是创建一个保存所有信息的数据类型。镜头将使用 Template Haskell 自动派生。

```haskell
data KMeansState e v = KMeansState { _centroids :: [v], _points :: [e]
                                   , _err :: Double, _threshold :: Double
                                   , _steps :: Int }
makeLenses "KMeansState"
```

**注意**：通过 Template Haskell 派生镜头必须出现在其他代码中使用它们*之前*。因此，在定义新的`kMeans`代码之前，你必须注意写好前面的代码。

如你所见，误差将保存在一个字段中，同时你还在保存步数，这是之前练习中要求你包含的内容。新算法`kMeans'`将被视为该状态的一系列变化。它首先创建分配，然后更新质心、误差和步数。这最后三个步骤是使用镜头实现的。最后，算法必须通过将误差与阈值进行比较来检查停止条件，阈值也是状态数据类型中的一个字段。`kMeans`函数也改为仅从完整状态中返回质心。

```haskell
initializeState :: (Int -> [e] -> [v])
                -> Int -> [e] -> Double -> KMeansState e v
initializeState i n pts t = KMeansState (i n pts) pts (1.0/0.0) t 0

clusterAssignmentPhase :: (Vector v, Vectorizable e v)
                       => KMeansState e v -> M.Map v [e]
clusterAssignmentPhase = undefined -- 参见练习 6.3
```


```haskell
kMeans :: (Vector v, Vectorizable e v)
=> (Int -> [e] -> [v]) -> Int -> [e] -> Double -> [v]
kMeans i n pts t = view centroids $ kMeans' (initializeState i n pts t)

kMeans' :: (Vector v, Vectorizable e v)
=> KMeansState e v -> KMeansState e v
kMeans' state =
  let assignments = clusterAssignmentPhase state
      state1 = state & centroids.traversed
        %~ (\c -> centroid
              $ fmap toVector
              $ M.findWithDefault [] c assignments)
      state2 = state1 & err .~ sum (zipWith distance (state^.centroids)
                                 (state1^.centroids))
      state3 = state2 & steps +~ 1
  in if state3^.err < state3^.threshold then state3 else kMeans' state3
```

请注意，错误计算的方式也已更改。更新质心时，不再返回`(旧质心, 新质心)`对，而是获取当前和先前状态中的质心，并使用`sum`和`zipWith`对其距离进行聚合计算。练习 6-3 要求你通过编写聚类分配阶段的代码，利用镜头（lenses）完成此实现。

### 练习 6-3. K-均值镜头

使用镜头实现该算法尚未完成。函数`clusterAssignments`缺失。从上一节展示的版本开始，使用镜头编写这些函数（现在它们操作的是完整状态）。

### 发现单子

Haskell 哲学的核心支柱之一是**可重用性**。因此，在学习该语言及其库时，定期回顾已编写的代码并寻找可抽象化的通用模式是非常有用的。在本节中，你将思考与`Maybe`值及状态处理相关的抽象化。这两种情况都会出现类似的结构，从而引导你进入本节的核心概念——**单子**。

#### 警惕不完整数据

在前一节中，存在一个明确的假设：你已经以整洁的方式拥有 K-均值算法的所有输入信息，唯一需要的转换就是将这些信息转换为向量。然而，现实世界的数据集很少如此理想。通常，你需要一个初始预处理阶段来收集所有信息、进行一些聚合，并可能修复某些不一致性。

通常，原始信息会来自某种数据库系统。稍后你将学习如何使用 Persistent 库与这些系统通信；此处仅需了解其部分使用方式。在许多情况下，表中某列的值可能为`NULL`，这意味着该信息不存在（或未被记录）。Persistent 库表示`T`类型可空列的方式是通过`Maybe T`类型的值。例如，假设你想计算某个客户购买所有商品的平均价值。以下是一种可能的编码方式：

```haskell
meanPurchase :: Integer         -- 客户标识符
             -> Double          -- 平均购买金额
meanPurchase clientId = let p = purchasesByClientId clientId
                        in foldr (+) 0.0 $ catMaybes $ map purchaseValue p

purchaseValue :: Integer -> Maybe Double
purchaseValue purchaseId =
  case numberItemsByPurchaseId purchaseId of
    Nothing -> Nothing
    Just n  -> case productIdByPurchaseId purchaseId of
      Nothing -> Nothing
      Just prId -> case priceByProductId prId of
        Nothing -> Nothing
        Just price -> Just $ (fromInteger n) * price
```

之前的示例使用了`Data.Maybe`模块中的`catMaybes`函数。该函数会过滤掉列表中的每个`Nothing`元素，在处理`Maybe`值列表时非常方便。

**注意**：在本节之前的示例及后续示例中，我已将访问数据库的代码单独提取出来，这部分与当前讨论无关。如果你想尝试运行代码，只需包含一个简单的返回值即可。例如，`purchasesByClientId`可以返回`[1,2,3]`，而`numberItemsByPurchaseId`、`productIdByPurchaseId`和`priceByProductId`可以返回……


