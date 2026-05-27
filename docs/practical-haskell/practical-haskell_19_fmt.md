# 第 4 章 使用容器与类型类

## 第 2 步：多态二叉树

二叉树的基本数据结构亟需泛化。除了元素次序之外，你并没有用到 `TravelGuide` 内部的任何信息。这意味着你应该使用 `Ord` 实例。二叉树的参数化版本及其关联的 `treeFind` 函数现在如下所示：

```haskell
data BinaryTree2 a = Node2 a (BinaryTree2 a) (BinaryTree2 a)
                   | Leaf2
  deriving Show

treeFind2 :: Ord a => a -> BinaryTree2 a -> Maybe a
treeFind2 t (Node2 v l r) = case compare t v of
  EQ -> Just v
  LT -> treeFind2 t l
  GT -> treeFind2 t r
treeFind2 _ Leaf2 = Nothing
```

**注意：** 你可能想知道，是否可以直接在 `BinaryTree2` 的声明中编码对二叉树可容纳元素的类约束。这确实可行，但不推荐。最佳方式是在作用于该结构的每个操作中编码约束，正如本示例所示。请注意，为了施加此约束，你必须对公开使用隐藏 `Node2` 和 `Leaf2` 构造器。

`treeFind` 函数已经实现了泛化，但你仍需对 `treeInsert` 函数进行一些修改，使其具备完全的通用性。练习 4-7 将深入探讨这个问题。

### 练习 4-7：泛型树的更多操作

对 `treeInsert` 进行必要的修改，使其能适用于新的 `BinaryTree2`。此外，尝试通过反复将一个二叉树中的所有元素插入到另一棵二叉树中，来实现二叉树的拼接。

## 第 4 章 使用容器与类型类（续）

至此，请注意，自动派生的 `TravelGuide` 的 `Ord` 实例会先比较标题，然后比较作者列表，最后比较价格。但这并非你所需；应用程序需要按价格对旅行指南进行排序。最初的尝试可能是编写一个新的 `Ord` 实例，如下所示：

```haskell
instance Ord TravelGuide where
  (TravelGuide t1 a1 p1) <= (TravelGuide t2 a2 p2) =
    p1 < p2 || (p1 == p2 && (t1 < t2 || (t1 == t2 && a1 <= a2)))
```

当然，你会遇到关于重复实例的错误，如下所示：

```
Duplicate instance declarations:
  instance Ord TravelGuide
    -- Defined at MinimumPrice.hs:4:38
  instance Ord TravelGuide
    -- Defined at MinimumPrice.hs:6:10
```

第一个解决方案是创建一个单字段数据类型来按价格存放旅行指南，然后为其创建实例。

```haskell
data TGByPrice = TGByPrice TravelGuide
instance Ord TGByPrice where ...
```

问题在于你创建了一个新构造器，在运行时必须进行模式匹配和解包，这会耗费时间并影响性能。

你所需要的只是一种用新类型标记值的方式，以便编译器能够区分应该应用哪个实例。但你希望在不重写初始类型或产生性能问题的情况下实现这一点。Haskell 为此提供了一个解决方案：`newtype` 声明为已存在的类型定义另一个名称。

但与 `type` 声明不同，这个新名称并非同义词，而是被视为一个完全无关的类型。好消息是，`newtype` 没有性能开销，因为在编译时，编译器知道该类型的值始终等于原始类型的某个值，因此它可以删除所有构造器包装和模式匹配。以下代码为 `TravelGuide` 声明了一个 `newtype`，并为其关联了 `Ord` 类型类的一个新实例，但这次是优先按价格进行比较：

```haskell
newtype TGByPrice = TGByPrice TravelGuide deriving Eq

instance Ord TGByPrice where
  (TGByPrice (TravelGuide t1 a1 p1)) <= (TGByPrice (TravelGuide t2 a2 p2)) =
    p1 < p2 || (p1 == p2 && (t1 < t2 || (t1 == t2 && a1 <= a2)))
```

现在，让我们假设在后续示例中，将使用按价格排序的方式。

## 第 3 步：带幺半群缓存的二叉树

即便如此，在树中查找最小价格仍需要一些时间，因为你必须进入左子树直到到达叶子节点。然而，在网页中，你需要频繁显示该元素。一个解决方案是在每个节点中包含一个缓存，用于存储树中最小元素的价格。我们创建一个新版本的二叉树，其中缓存类型也参数化以实现更高的通用性。

```haskell
data BinaryTree3 v c = Node3 v c (BinaryTree3 v c) (BinaryTree3 v c)
                     | Leaf3
                     deriving (Show, Eq, Ord)
```

以下是 `treeInsert` 的相应实现，其中缓存会在每一步更新：

```haskell
treeInsert3 :: (Ord v, Ord c)
            => v -> c -> BinaryTree3 v c -> BinaryTree3 v c
treeInsert3 v c (Node3 v2 c2 l r)
  = case compare v v2 of
      EQ -> Node3 v2 c2 l r
      LT -> Node3 v2 (min c c2) (treeInsert3 v c l) r
      GT -> Node3 v2 (min c c2) l (treeInsert3 v c r)
treeInsert3 v c Leaf3 = Node3 v c Leaf3 Leaf3
```

某时你可能会被告知，除了最低价格，营销团队还想了解旅行指南的平均价格信息，以便分析有多少比例的读者购买低于和高于平均价位的书籍。为此，你需要创建一个新的插入函数，该函数不再计算最小值，而是计算所有价格的总和，这样你之后可以用总和除以指南总数。但整体上，函数的结构保持不变。

让我们尝试梳理两种情况下的结构。你所做的是缓存一些信息，这些信息来自子树中的缓存值和节点本身的值。对于最低价格的情况，创建新缓存值的运算是 `min`，而对于总和的情况，则是 `+`。能否使这类函数的确切要求更加明确呢？

-   对于任意两个元素，你需要找到另一个相同类型的元素。也就是说，你需要一个类型为 `c -> c -> c` 的函数 `f`。
-   此外，根据元素在树中的插入方式，结构可能不同。但这不应影响最终的缓存值。因此，你需要确保括号结构无关紧要。换句话说，该操作必须是可结合的。
-   最后一点源于这样的观察：当你连接两个二叉树时，你应该能够从初始根的缓存值中恢复出新的根缓存值。这意味着，一个不包含任何元素的空树，应该被赋予一个值 `e`，使得 `f e x = f x e = x`。

这种结构，即一个带有不影响结果的元素（称为*中性*元素）的可结合二元运算，被称为*幺半群*，并且在 `Data.Monoid` 模块中有其对应的类。

```haskell
class Monoid a where
  mempty :: a           -- 中性元素
  mappend :: a -> a -> a -- 可结合的二元运算
  mconcat :: [a] -> a
```

从 GHC 8.4 版本开始，`Monoid` 成为更通用概念 `Semigroup`（半群）的子类。半群去掉了中性元素的要求，只包含可结合的二元运算。

```haskell
class Semigroup a where
  (<>) :: a -> a -> a

class Semigroup a => Monoid a where ...   -- 自 GHC 8.4 起
```

这意味着你通常不会编写 `mappend`；相反，你可以使用它的同义词 `(<>)`，后者来自 `Semigroup`。

现在你可以编写最通用的 `treeInsert` 版本。请注意，在这个通用版本中，你需要将 `(<>)` 运算符同时应用于子树和每个节点中的信息。在计算最小元素的版本中，你可以利用树中值已排序的事实，但通常无法利用这一点。

# 第 4 章 使用容器与类型类

## 与容器相关的类型类

在开发应用程序时，经常需要更换处理值的容器。因此，退一步思考它们之间的共性可能会很有趣，因为有可能从中进行抽象，并发现一些有用的类型类。

### 函子

让我们试着编写一个函数，对列表中的每本旅行指南应用折扣。

```haskell
modifyTravelGuidePrice
    :: Double -> [TravelGuide] -> [TravelGuide]
modifyTravelGuidePrice m = map (\tg -> tg { price = m * price tg })
```

如果你想在映射或树结构中实现同样的功能，可以这样做：

```haskell
modifyTravelGuidePriceMap
    :: Double -> M.Map a TravelGuide -> M.Map a TravelGuide
modifyTravelGuidePriceMap m = M.map (\tg -> tg { price = m * price tg })

modifyTravelGuidePriceTree
    :: Double -> T.Tree TravelGuide -> T.Tree TravelGuide
modifyTravelGuidePriceTree m = fmap (\tg -> tg { price = m * price tg })
```

你应该开始注意到一种模式：所有这些容器都允许你在数据结构内部应用一个函数。

```
map   :: (a -> b) -> ([a] -> [b])
M.map :: (a -> b) -> (M.Map k a -> M.Map k b)
fmap  :: (a -> b) -> (T.Tree a -> T.Tree b)   -- 树结构的版本
```

支持类似 `map` 函数的数据类型被称为 *函子*。相应的类定义如下：

```haskell
class Functor f where
    fmap :: (a -> b) -> f a -> f b
```

因此，现在你可以编写最通用的函数来修改旅行指南的价格。

```haskell
modifyTravelGuidePrice'
    :: Functor f => Double -> f TravelGuide -> f TravelGuide
modifyTravelGuidePrice' m = fmap (\tg -> tg { price = m * price tg })
```

你可能注意到 `Functor` 类有一个奇特之处：在 `fmap` 的定义中，对应实例的类型变量是应用于另一个类型变量，而不是直接使用原始形式。这意味着那些要成为函子的类型必须接受一个类型参数。例如，不接受参数的 `IntSet` 就无法拥有这样的实例（尽管从概念上讲它是一个函子）。

Haskell 编译器检查类型参数是否正确应用的方式是通过 *kind* 系统。了解它可能有助于你理解某些错误信息。到目前为止，你知道值、函数和构造器都有关联的类型，但类型本身也根据应用层级进行分类。首先，所有基本类型如 `Char` 或 `Integer` 的 kind 为 `*`。需要接受一个参数才能完全应用的类型，如 `Maybe`，其 kind 为 `* -> *`。这种语法刻意模仿了函数的语法。如果你现在有 `Maybe Integer`，那么 `Maybe`（kind 为 `* -> *`）应用到一个 kind 为 `*` 的类型上，因此 `Maybe Integer` 的最终 kind 确实是 `*`。

`Functor` 是 Haskell 中最普遍的 type class 之一。练习 4-8 将引导你为 Haskell 的基本类型之一 `Maybe`（以及上一节中介绍过的二叉树）编写对应的实例。

#### 练习 4-8. Functor 的乐趣

请为上一节中的 `Maybe` 和二叉树编写对应的 `Functor` 实例。`Maybe` 的 functor 实例非常有意思，因为它能让你在值恰好是 `Just` 时简化代码（只需调用 `map`，就能替代模式匹配加新值创建的过程）。为了让编译器满意，你需要为 `Maybe` 值创建一个新的类型。

从目前展示的所有二叉树类型中，选择 `BinaryTree2` 作为实例化 `Functor` 的类型。在最后这一种情况中，请记住你必须保持树的顺序不变，因此编写 `map` 函数的最佳方式可能涉及在空树上反复调用 `treeInsert2`。

尽管 functor 的概念源自容器，但它的含义要广泛得多。

一个不符合这种“盒子”直觉的 functor 实例是 `(->) r`。该类型的元素是所有形如 `r -> a` 的函数，它们接受一个特定类型 `r` 作为输入。Haskell 语法对此帮助不大。在这里请记住，如果 `f` 完全由符号组成（例如 `->`），那么 `a f b` 也可以写作 `(f) a b`。首先，我们来尝试写出对应版本的 `fmap` 的类型：

`fmap :: (a -> b) -> (r -> a) -> (r -> b)`

这种情况下最简单的解法是在第二个函数之后应用第一个函数，以得到所需类型的结果。

```haskell
instance Functor ((->) r) where
  fmap f g = f . g
```

在这个例子中，type class 实现背后的概念是`计算上下文（computational context）`。它为任何表达式添加了一个额外的 `r` 类型值，这个值可以用来控制该表达式的行为。你将在[第 6 章](https://doi.org/10.1007/978-1-4842-8581-7_6)中看到，这模拟了在你的代码中存在一个 `r` 类型的常量。

---

## 通用缓存插入算法

如果你想使用这种通用的缓存插入算法，还需要为数字提供另一种幺半群结构。下面是声明 `newtype` 及其新实例所需的代码。注意代码中如何通过 `1/0` 获取浮点数的无穷大元素。

```haskell
newtype Min = Min Double deriving Show

instance Semigroup Min where
    Min x <> Min y = Min $ min x y

instance Monoid Min where
    mempty = Min infinity where infinity = 1/0
    mappend = (<>) -- 使用来自 Semigroup 的定义
```

`Monoid` 是一种类型类，同一个类型可以有多种实现，这导致为某些常见类型创建了 newtype。其中最重要的有 `All`，它实现了 `Bool` 在 `(&&)` 运算下的幺半群结构，单位元为 `True`；以及 `Any`，它在 `(||)` 运算下实现同样的结构，单位元为 `False`。数字也有两种幺半群结构：`Sum` 使用加法作为运算，`0` 作为单位元；而 `Product` 使用乘法，`1` 作为单位元。

## `BinaryTree3` 的插入与缓存操作

```haskell
treeInsert4 :: (Ord v, Monoid c)
            => v -> c -> BinaryTree3 v c -> BinaryTree3 v c
treeInsert4 v c (Node3 v2 c2 l r)
  = case compare v v2 of
      EQ -> Node3 v2 c2 l r
      LT -> let newLeft = treeInsert4 v c l
                newCache = c2 <> cached newLeft <> cached r
            in Node3 v2 newCache newLeft r
      GT -> let newRight = treeInsert4 v c r
                newCache = c2 <> cached l <> cached newRight
            in Node3 v2 newCache l newRight

treeInsert4 v c Leaf3 = Node3 v c Leaf3 Leaf3
```

```haskell
cached :: Monoid c => BinaryTree3 v c -> c
cached (Node3 _ c _ _) = c
cached Leaf3 = mempty
```


# 第 4 章 使用容器与类型类

**注意** `Set` 不能成为 `Functor` 的实例。原因在于，用于集合的映射函数类型是 `Ord b => (a -> b) -> Set a -> Set b`，这与 `Functor` 的类型（它没有任何限制）不兼容。Haskell 语言如今提供了足够的工具来创建另一种允许包含 `Set` 的 functor type class。然而，这会使 `Functor` type class 的使用变得更加复杂，并会破坏大量已有的代码。因此，库中只包含了更简单的 `Functor` 版本。

## Foldable（可折叠）

你能对容器执行的另一种基本操作是计算所有包含元素的某种汇总信息，即折叠（fold）。这个概念有其对应的 type class，名为 `Foldable`，位于 `Data.Foldable` 模块中。要区分 fold 和 functor，你可以从两种不同的角度来思考 fold：

-   类似于列表的 `foldr`，fold 接收一个初始值和一个组合函数，并从初始值开始，将组合函数应用于当前值和结构中的下一个元素。

-   你可以看到，具有一个二元函数和某个特殊值的类型正好符合 `Monoid` 的定义。此外，你已经看到 `foldr` 中的组合函数应该是可结合的，就像 `Monoid` 中的 `(<>)` 一样。

这两种定义提供了两种不同的实例化 `Foldable` class 的方式。你需要定义 `foldr`（带组合函数的版本）或 `foldMap`（带 Monoid 的版本）其中之一。

```haskell
class Foldable t where
  foldMap :: Monoid m => (a -> m) -> t a -> m
  foldr :: (a -> b -> b) -> b -> t a -> b
  fold :: Monoid m => t m -> m
  foldr' :: (a -> b -> b) -> b -> t a -> b
  foldl :: (a -> b -> a) -> a -> t b -> a
  foldl' :: (a -> b -> a) -> a -> t b -> a
```
