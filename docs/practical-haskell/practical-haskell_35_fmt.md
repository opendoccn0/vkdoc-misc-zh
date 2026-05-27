# 第十四章 使用属性解释报价

## 练习 14-3. 计数器传递

完成 `Restrict`、`From`、`Until`、`Extend` 和 `If` 构造器的计数器和 `ident` 属性的计算。

使用局部属性有助于你编写更简洁的代码来计算 HTML 标记。例如，你可以将每个节点的标记分为两部分：对应于构造器描述的 HTML（`htmlText`）和对应于其子节点的 HTML（`htmlChild`）。然后，将这两个属性合并到一个 `Html` 值中，如下所示：

```
| Present PercentDiscount AbsoluteDiscount Restrict
From Until Extend Both BetterOf If
lhs.html = { do H.a H.! A.name
(fromString ("elt" ++ show @loc.ident))
$ H.toHtml @loc.htmlText
@loc.htmlChild }
```

**注意**：你可以将所有规则按原样逐一编写。`uuagC` 会负责合并每个构造器的所有属性计算。

现在，每个构造器都必须给出这些局部属性的值，以构建其 HTML 标记。这段代码相当直接。例如，为 `PercentDiscount` 和 `BetterOf` 构造器执行此操作的代码如下：

```
| PercentDiscount
loc.htmlText = show @discount ++ "% discount"
loc.htmlChild = H.toHtml ""
| BetterOf
loc.htmlText = "Better of"
loc.htmlChild = { H.ul $ do H.li @left.html
                            H.li @right.html }
```

我提到过，每个节点都应保存用于最终目录的 `title` 和 `subtitle` 属性。第一个属性将是一个简单的 `String` 值，而另一个属性则应收集每个直接子节点的标题和标识符。对于正在处理的构造器，其代码如下：

```
| PercentDiscount
lhs.title = { "DISCOUNT: " ++ show @discount ++ "%" }
lhs.subtitles = []
| BetterOf
lhs.title = { "BETTER OF" }
lhs.subtitles = [ (@left.title, @left.counter)
                , (@right.title, @right.counter) ]
```

其余的构造器作为练习留给读者，具体是练习 14-4。

## 练习 14-4. 构建描述

完成 `Present`、`AbsoluteDiscount`、`Restrict`、`From`、`Until`、`Extend`、`Both` 和 `If` 构造器的 `htmlText`、`htmlChild`、`title` 和 `subtitle` 属性的计算。

最后的点睛之笔是获取所有这些信息，并构建代表描述的完整 `Html` 值。以下代码利用了 `blaze-html` 作为单子的编码方式，使用 `mapM_` 生成元素列表。其余部分，代码只是从内部元素生成标记。

```haskell
sem Eq {a}, Show {a} => HtmlRoot
| HtmlRoot root.counter = 1
lhs.html = {
  do H.h1 $ H.toHtml "Description of an offer"
     H.h2 $ H.toHtml "Possible presents:"
     H.ul $ mapM_ (\e -> H.li $ H.toHtml (show e)) @root
                                                            presents
     H.h2 $ H.toHtml "主要报价"
     H.a H.! A.href (fromString ("#elt" ++ show @root.counter))
       $ H.toHtml @root.title
     H.ul $ mapM_ (\(s, e) -> H.li $ H.a H.! A.href
                                     (fromString ("#elt" ++ show e))
                                     $ H.toHtml st)
               @root.subtitles
     H.h2 $ H.toHtml "完整报价"
     @root.html
}
```

![图 index-514_1.jpg](img/index-514_1.jpg)

将标记生成描述为属性语法的一个重要优势是，你无需关心计算的*顺序*。`UUAGC` 能够找到一种属性排序方式，使得每个属性只需要依赖之前计算好的属性。如果无法做到这一点，预处理器会发出警告，提示你的属性语法存在*循环依赖*。

### 使用数据类型编程

属性语法为我们提供了一种通用语言来描述在任何数据类型上执行的操作。任何 Haskell 值都可以被视为一棵树，并可以通过从上到下或从下到上流动的属性进行装饰。但这并不是以统一方式看待数据类型的唯一方法：*折叠*提供了类似的泛化。事实上，Haskell 拥有强大的功能来描述基于数据形状的操作；这就是我们称之为*数据类型泛型编程*。

### 任意数据类型的折纸编程

在第 [3](https://doi.org/10.1007/978-1-4842-8581-7_3) 章中，你看到了折叠如何成为理解列表代码的强大工具。

折叠的基本思想是用某个函数 `f` 替换 `(:)` 构造器，并用某个初始值 `i` 替换 `[]`，如图 14-3 所示。

***图 14-3.** foldr 行为回顾*

有趣的是，折叠的概念可以为每个 Haskell 数据类型定义。对于每个构造器，你提供一个函数来“替换”它，然后评估生成的树。此外，折叠应在数据类型定义中同样为递归的位置递归调用自身。这些泛化的折叠也被称为*catamorphism*。

例如，考虑本章第一节中的简单语言，其中 `AmountOf` 的硬编码 `Char` 参数在 `Expr` 类型中被泛化为类型变量。

```haskell
data Expr a = Plus (Expr a) (Expr a)
             | Times (Expr a) (Expr a)
             | AmountOf a
```

在这种情况下，折叠将包含三个参数：一个用于 `Plus` 的函数，一个用于 `Times`，另一个用于 `AmountOf`。如前所述，实现应根据值的构造器调用这些函数，并在 `Expr` 的定义中再次以 `Expr` 作为参数的位置进行递归调用。基于这些思路，完整代码如下：

```haskell
foldExpr plusFn timesFn amountFn e =
    let f = foldExpr plusFn timesFn amountFn
    in case e of
         Plus e1 e2    -> plusFn (f e1) (f e2)
         Times e1 e2   -> timesFn (f e1) (f e2)
         AmountOf x    -> amountFn x
```

第一节中展示的解释现在可以改写为如下的折叠形式：

```haskell
meaning :: Eq a => [a] -> Expr a -> Int
meaning s = foldExpr (+) (*) (\x -> length $ filter (==x) s)
```

参数的类型可以从数据类型的定义中推导出来。一个特定的折叠会为每个值生成某个类型 `b` 的元素。因此，在每个可能从递归位置获取值的地方，类型中必须出现 `b`。此外，你还需要为每个构造器中编码的信息提供额外的参数。根据这些指导原则，这些类型如下：

```haskell
plusFn   :: b -> b -> b
timesFn  :: b -> b -> b
amountFn :: a -> b
```

在阅读关于折叠或 catamorphism 的内容时，你有时会遇到术语*代数*。数据类型 `D` 的 `D-代数` 就是一个包含在该数据结构上执行折叠所需所有函数的元组。你可以为 `Expr` 创建一个代数的 `newtype`。

```haskell
newtype ExprAlgebra a b = ExprAlgebra (b -> b -> b, b -> b -> b, a -> b)
```

因此，数据类型 `D` 上的折叠可以看作是一个函数，它接受一个 `D-代数` 和一个 `D` 的值，并返回适当的结果。让我们使用代数术语来表达 `Expr` 上的折叠。

```haskell
foldExpr' :: ExprAlgebra a b -> Expr a -> b
```

# 第 14 章 用属性解释 Offer

`foldExpr' a@(ExprAlgebra (plusFn, timesFn, amountFn)) e =`

`    case e of`

`         Plus e1 e2    -> plusFn (foldExpr' a e1) (foldExpr' a e2)`

`         Times e1 e2   -> timesFn (foldExpr' a e1) (foldExpr' a e2)`

`         AmountOf x    -> amountFn x`

```

你可以在练习 14-5 中添加新的构造器来实践这些想法。

## 练习 14-5. 更大的表达式

使用构造器 `Minus` 和 `DividedBy` 扩展 `Expr` 数据类型，并为这些新构造器完成对应的折叠函数。

折叠与属性语法密切相关。使用属性语法所做的工作，实际上是为你的数据类型定义了一个特定的代数——一种计算属性值的代数。如果你查看 UUAGC 生成的 Haskell 代码，你会注意到有些部分被标记为 `cata`。这些就是你之前使用过的以 `sem_` 开头的函数。这个函数所做的是在结构上进行折叠，同时期望你通过以 `wrap_` 开头的函数提供初始的继承属性值。

一旦你熟悉了这些概念，就可以深入探索其他以泛型方式构造和消费数据类型的方法。例如，展开（也称为 `anamorphism`）的概念也可以泛化，而折叠与展开的组合还能衍生出其他有趣的函数。一个值得研究的优秀库是 Edward A. Kmett 的 `recursion-schemes`。了解这些模式将帮助你重用大量已编写好的、在不同数据类型上遵循相同结构的代码。

除了库之外，还有很多关于如何利用这种在任何数据类型上折叠的思想来编写更优雅代码的资料。第 [3](https://doi.org/10.1007/978-1-4842-8581-7_3) 章已经提到了 Jeremy Gibbons 的“折纸编程”。Erik Meijer、Maarten Fokkinga 和 Ross Paterson 的《使用香蕉、透镜、信封和带刺铁丝进行函数式编程》讨论了所有这些折叠与展开的泛化，并展示了如何使用等式推理——正如你在第 [3](https://doi.org/10.1007/978-1-4842-8581-7_3) 章中对列表所做的——但这次是针对任何数据类型。

## 数据类型泛型编程

你已经看到了 Haskell 中的两种多态。参数多态将值视为黑盒，不检查其内容；而特设多态则允许你分别处理每种情况。

但 GHC 中还有第三种多态，即数据类型泛型编程（或简称为泛型）。在此设定下，你的函数必须适用于任何数据类型，但同时可以依赖于数据声明的结构。在 Hackage 上有多个库可以实现这种编程。GHC 在编译器内部通过 `GHC.Generics` 模块集成了自己的实现，这就是我将要讨论的。

数据类型泛型编程在 Haskell 中行之有效，因为数据类型仅由三种不同的构建块组成：

- **字段**：包含某个类型的一个值。
- **积**：将多个字段组合成一个构造器。我们使用符号 `(:*:)` 表示积。
- **构造器选择**：适用于包含多个构造器的数据类型。在这种情况下，我们使用符号 `(:+:)`。

此外，我们还需要一种方法来描述没有关联数据的构造器。空列表 `[]` 就是这种构造器的一个例子。实际上，让我们看一下布尔列表类型的描述：

```haskell

*> import GHC.Generics

*> :kind! Rep [Bool]

Rep [Bool] :: * -> *

= D1 ('MetaData "[]" "GHC.Types" "ghc-prim" 'False)

     (C1 ('MetaCons "[]" 'PrefixI 'False) U1)

```

# C1 (`'MetaCons ":" ('InfixI 'LeftAssociative 9) 'False`)

( S1 (`'MetaSel 'Nothing ...`) (`Rec0 Bool`)

`:*:` S1 (`'MetaSel 'Nothing ...`) (`Rec0 [Bool]`))

除了之前介绍的基本构建块外，这段由 GHC 自动生成的描述还包含了元数据，例如构造函数的名称。这些元数据通过 `D1`、`C1` 和 `S1` 这些名称体现。如果忽略这部分，我们就能得到布尔值列表描述的核心，即：

`U1 :+: (Rec0 Bool) :*: (Rec0 [Bool])`

你应该这样理解：“你有两个构造函数，一个没有字段，另一个有两个字段，第一个字段的类型为 `Bool`，第二个字段的类型为 `[Bool]`。”对于大多数数据类型泛型编程任务而言，数据类型和构造函数的名称根本用不到。

为了处理某个数据类型的泛型版本，你需要将其转换为它的描述，这实际上就是之前讨论过的 `Rep t` 类型族。有一个名为 `Generic` 的类型类负责处理这个转换：

```

instance Generic [a] where

  type Rep [a] = -- 如上所示

  from [] = L1 U1

  from (x:xs) = R1 (K1 x :*: K1 xs)

  to (L1 U1) = []

  to (R1 (K1 x :*: K1 xs)) = x:xs

```

注意，当构造函数出现选择时，会使用 `L1` 和 `R1` 来决定选用哪个构造函数。其余的构建块 `(:*:)`、`U1` 和 `Rec0` 都只有一个构造函数，其名称与该类型名称相同，但 `Rec0` 使用的是 `K1`。

---

# 第 14 章 用属性解释 Offer

问题是：我们如何利用这种统一的数据类型描述来定义泛型操作呢？过程通常都是类似的：我们需要定义两个类型类。第一个类型类代表操作本身，而第二个类型类则用于分解构建块并推导出实现。此外，在第一个类型类中，我们指定如何利用第二个类型类来自动推导函数。

因为代码胜过千言万语，让我们以泛型方式定义一个操作。对给定类型调用 `getall` 应返回该数据结构中所有该类型字段的值。例如：

* `GHC.Generics> getall (Proxy :: Proxy Int) (Maybe 3 :: Maybe Int)`
  `[3]`

**注意**：`Proxy` 是一个虚拟值，其唯一目的是为编译器固定一个类型。它们定义在 `Data.Proxy` 模块中。

正如之前讨论的，第一步是引入一个用于该操作的类型类，以及另一个用于构建块的类型类：

```

{-# LANGUAGE KindSignatures #-}

{-# LANGUAGE MultiParamTypeClasses #-}

class GetAll t a where

  getall :: Proxy t -> a -> [t]

class GGetAll t (f :: * -> *) where

  ggetall :: Proxy t -> f x -> [t]

```

如你所见，它们看起来非常相似，只是第二个参数的*种类*不同。在 `GHC.Generics` 模块中，所有构建块的种类都是 `* -> *`。因此，`ggetall` 的第二个参数必须多传入一个类型参数，所以它写成了 `f x` 而不是简单的 `f`。

下一步是定义 `ggetall` 函数如何针对数据类型的每个构建块实现。在大多数情况下，这些实例会递归地相互调用，直到达到 `U1` 或 `Rec0`，这时我们需要执行实际的工作。在我们的例子中，构造函数的处理仅仅是递归到所选择的分支；积类型则将其各组成部分的值拼接起来；无字段构造函数 `U1` 则不向结果中添加任何值。

---

# 第 14 章 用属性解释 Offer

```

{-# LANGUAGE FlexibleInstances #-}

{-# LANGUAGE TypeOperators #-}

instance (GGetAll t f, GGetAll t g) => GGetAll t (f :+: g) where

  ggetall p (L1 x) = ggetall p x

  ggetall p (R1 y) = ggetall p y

instance (GGetAll t f, GGetAll t g) => GGetAll t (f :*: g) where

  ggetall p (x :*: y) = ggetall p x ++ ggetall p y

instance GGetAll t U1 where

  ggetall p U1 = []
```

字段的处理在所有数据类型泛型构造函数中都遵循类似模式。我们总是在应用于`Rec0`的泛型版本中调用类型类的非泛型版本，在此例中即`GetAll`。但这还不够，因为如果没有进一步的信息，我们将永远无法到达任何实际字段。因此，我们为非泛型类型类添加了两个实例。第一个实例说明，对于每个类型`t`，它恰好包含一个类型为`t`的值。另一个实例说明，如果类型不同，默认情况下不存在所选类型的值。这个实例被标记为`overlappable`，因为它只是一个覆盖所有情况的默认实例；在某些情况下（例如从`[Int]`中获取`Int`值），我们会覆盖这个默认行为。

```haskell
instance (GetAll t s) => GGetAll t (Rec0 s) where
  ggetall p (K1 x) = getall p x

instance {-# OVERLAPS #-} GetAll t t where
  getall p x = [x]

instance {-# OVERLAPPABLE #-} GetAll t s where
  getall p x = []
```

由于表示形式还包含关于数据类型、构造函数和字段名称的元数据，我们需要处理最后一种情况。元数据通过`M1`构建块统一表示；我们不需要三个不同的实例。除了递归调用泛型操作之外，在这些实例中不执行任何有趣的操作是很常见的。

```haskell
instance (GGetAll t f) => GGetAll t (M1 v i f) where
  ggetall p (M1 x) = ggetall p x
```

---

### 第 14 章 用属性解释 Offer

最后一步是声明如何从泛型构建块中获取非泛型类型类的实现。这是通过一个*默认签名*来完成的。它们类似于默认实现，但针对代码可被推导的方式施加了一个约束。这个模式对于每个泛型操作而言再次非常相似：你总是需要一个`Generic`实例以及一个针对该类型描述的泛型类型类的实例。

```haskell
{-# LANGUAGE DefaultSignatures #-}

class GetAll t a where
  getall :: Proxy t -> a -> [t]

  default getall :: (Generic a, GGetAll t (Rep a)) => Proxy t -> a -> [t]
  getall p = ggetall p . from
```

如果你有一个想要为其实现`getall`的类型，你不再需要编写代码。只需让编译器自动推导其`Generic`实例，并请求它实现`GetAll`类型类即可：

```haskell
{-# LANGUAGE DeriveGeneric #-}

data Tree a = Node a | Branch (Tree a) (Tree a)
  deriving (Show, Eq, Generic)

instance GetAll a (Tree a) -- 看，不需要写代码！
```

这是一个关于数据类型泛型编程的快节奏介绍，旨在让你一窥其风味。如果你想深入研究，我建议阅读 Andres Löh 的讲座笔记，名为“在 Haskell 中应用类型级和泛型编程”。

### 总结

本章介绍了属性文法，以此作为为编码为 Haskell 数据类型 DSL 提供解释的一种方式。

-   你深入探讨了为节点是特定 Haskell 数据类型的构造函数的树进行*属性标注*的通用概念。
-   区分了三种*属性*：*综合属性*（自底向上）、*继承属性*（自顶向下）和*链式属性*（在同级节点间传递）。
-   单子与属性文法相关：`Reader`对应继承属性，`Writer`对应综合属性，`State`对应链式属性。
-   你学习了如何配置和使用*乌得勒支大学属性文法编译器*来将你的属性文法预处理成 Haskell 代码。
-   UUAGC 为编写简洁的属性文法提供了许多工具。在本章中，你熟悉了*使用声明*和*局部属性*。
-   将*折叠*（或称*范畴论态射*）的思想从列表推广到了任何可能的 Haskell 数据类型。
-   最后，你了解了如何使用`GHC.Generics`定义依赖于数据类型结构的操作。

---

## 第 15 章 文档、测试与验证

至此，你已经了解 Haskell 语言的许多特性与精巧之处，以及它的众多库。本章不会教授更多语言知识，而是重点介绍一些在编写库和应用程序过程中能助你一臂之力的工具。这些工具支持 Haskell 中的良好工程实践。

编程中一个重要且常被忽视的实践是为源码编写良好的文档。尽管 Haskell 是一种高级语言，但始终有空间来记录模块中每个数据类型和函数的用途。`Haddock`捆绑在 Haskell Platform 中，它能从代码中的特殊注释生成精美的文档页面。

我将涵盖的主要工具集与测试相关。对代码进行自动化测试可确保代码的任何更改都不会影响其应有的行为。如今，程序员将单元测试视为一项必要活动，你将学习如何使用`HUnit`在 Haskell 中创建单元测试。

Haskell 是第一个在单元测试之外支持随机测试的语言，其`QuickCheck`库便是代表。这种测试形式生成对函数的随机调用，并确保输出的某些属性得到满足，从而让测试者免于编写数百个测试用例。另一个名为`SmallCheck`的工具在此基础上发展，但执行的是穷举测试。这意味着不是用随机输入调用某段代码，而是用达到大小限制的所有可能输入来调用。

测试可以证明实现中存在错误，但仅靠测试并不能完全保证它们的缺失。下一步是形式化验证，即实现满足所要求的属性。你将一窥如何使用`LiquidHaskell`（一种带有细化类型的 Haskell 扩展）来实现这一点。

### 使用 Haddock 为二叉树编写文档

二叉树（如第 4 章所述）将是本章贯穿始终的示例。提醒一下，以下是`BinaryTree`数据类型的定义。构造器要么指向叶子节点，要么指向处理其内部信息的节点。

此外，还有几个树函数。

```haskell
data BinaryTree a = Leaf
                   | Node a (BinaryTree a) (BinaryTree a)
                   deriving (Show, Eq)

treeInsert :: Ord a => a -> BinaryTree a -> BinaryTree a
treeInsert x Leaf = Node x Leaf Leaf
treeInsert x (Node y l r) | x <= y = Node y (treeInsert x l) r
                          | otherwise = Node y l (treeInsert x r)

treeMerge :: Ord a => BinaryTree a -> BinaryTree a -> BinaryTree a
treeMerge t Leaf = t
treeMerge t (Node x l r) = treeInsert x $ treeMerge (treeMerge t l) r
```

# 第15章 文档、测试与验证

即使没有任何额外注释，你也可以通过在项目根目录运行`cabal haddock`或`stack haddock`来生成包中模块的摘要。如果使用Cabal，系统会在包的`dist/doc/html`文件夹中创建一组HTML页面；如果使用Stack，则会在`.stack-work/install`中创建。打开它们，你会看到与Hackage上文档相同格式的文档。然而，那里的信息很粗糙：只有模块列表，以及每个模块中所有定义的列表。最好能将注释和示例融入每个函数、数据类型和类型类中。

将额外信息传达至这些HTML页面的方式是通过文档注释。文档注释写在与代码相同的文件中，这有助于你保持代码和文档的同步。它们遵循与常规注释相同的语法，但是以特殊标记开头。这一理念在其他文档系统（如Javadoc和Doxygen）中也有体现。

## 注释中的标记会因你希望包含元素文档的位置（声明前或声明后）而有所不同。

如果你先编写文档再编写元素，则应使用`|`标记文档；反之，若要在元素之后包含文档，则应以`^`开头注释。以`|`开头的注释通常用于记录数据类型，

![](img/index-525_1.jpg)

函数及类型类，而`^`则更常见于讨论构造函数和函数参数时。例如，你可以如下方式为`BinaryTree`类型编写文档：

```
-- | 一棵典型的二叉树

data BinaryTree a = Node a (BinaryTree a) (BinaryTree a) -- ^内部节点
                   | Leaf                                 -- ^叶子节点
                   deriving (Eq, Show)
```

图15-1展示了这些注释在Haddock工具生成的HTML页面中的呈现效果。

***图15-1.** 由Haddock生成的BinaryTree文档*

**注意**：Haskell单行注释以`--`开头，后跟一个空格。在编写文档注释时，应遵循此语法，在`--`与`|`或`^`之间保留一个空格，如示例所示。

Haddock拥有丰富的文档编写语法：

- 如果你将其他声明放在单引号中引用，Haddock会自动生成指向该处的链接。此功能同样适用于链接到模块，此时需将模块名写在双引号中。
- 无序列表通过在每一项前添加`*`来定义。对于有序列表，你可以选择使用`n.`或`(n)`来表示第*n*个元素。请注意，每一项前后应留有空行。
- 你可以通过在每行前添加`>`来引入代码片段。此外，Haddock还支持声明属性（以`prop>`开头）以及解释器示例（输入写在`>>>`之后，输出紧随其后）。

以下是一个`treeInsert`函数的文档示例。请注意，注释采用了多行风格。你可以在图15-1中看到这些注释的效果。

```
{-|  
向'BinaryTree'中插入一个元素
- 如果遇到叶子节点，则在此处插入
- 如果小于节点中的元素，则插入左子树
- 如果大于节点中的元素，则插入右子树
>>> treeInsert 1 Leaf
Node 1 Leaf Leaf
-}

treeInsert :: Ord a => a -> BinaryTree a -> BinaryTree a
treeInsert x Leaf = Node x Leaf Leaf
treeInsert x (Node y l r) | x <= y = Node y (treeInsert x l) r
                          | otherwise = Node y l (treeInsert x r)
```

Haddock的另一项有趣功能是能够组织代码中的声明，并将其文档按章节划分展示。唯一的条件是必须使用显式的导出列表。这本身也是一种良好的编程实践，因此不会给你增加额外负担。

在导出列表中，你可以包含以`*`开头的文档注释来表示新章节的开始，或使用`**`表示子章节。以下是一个完整二叉树实现的可能声明列表：

```
-- | 二叉树的简单实现

module Chapter15.BinaryTree (
    -- * 主要数据类型
    BinaryTree(..),
    -- * 操作
    -- ** 插入
    treeInsert, treeMerge,
    -- ** 查找
    treeFind, treeFindMin,
    -- ** 删除
    treeDelete
) where
```

如果仔细查看图15-1，你会注意到一些标有“Source”的超链接。每个链接的目标是源代码中对应元素定义的高亮版本。你可以通过执行`cabal haddock --hyperlink-source`命令（而非简单的`cabal haddock`）来生成包含这些链接的文档。请注意，系统中需要安装`hscolour`包才能使用此功能。

## HLint

Haskell编译器会检查你的源代码是否符合语言的语法和语义。然而，在某些情况下，你的代码虽然正确，但可读性差，或包含一些通常被认为容易混淆并可能导致未来错误的片段。HLint是一个工具，它会对Haskell源代码提出修改建议，以使代码更加清晰。

你可以通过命令行运行`cabal install hlint`将HLint安装到系统中。之后运行`hlint <源文件>`即可获取建议列表。例如，假设你将`treeInsert`的第三行修改如下：

```
treeInsert x (Node y l r) | (x <= y) = Node y (treeInsert x l) r
```

运行HLint后，会提出以下修改建议：

```
src/Chapter15/BinaryTree.hs:39:29: 警告：冗余括号
发现：
    (x <= y)
建议改为：
    x <= y
```

HLint涵盖了许多代码风格问题。HLint同样具备惰性求值意识，因此在提出修改建议时，它会确保你的代码不会进行更多计算——从而避免对性能产生负面影响。此外，HLint可以直接将建议应用于你的代码。

## 使用HUnit进行单元测试

单元测试是一种验证函数是否按预期执行的方法学。按照这些方法，程序员会编写一组测试用例，每个用例执行一段代码并描述预期结果。这些测试可以由开发者手动运行，也可以用于自动检查原本运行正常的代码在修改后是否仍然正确（这被称为回归测试）。

为了为各种可用的测试方法提供统一接口，Haskell社区创建了多个测试框架。在本节中，我将介绍Tasty库，但还有许多其他选项可用。HTF、test-framework和Hspec也是其他值得关注的选择。好消息是，所有这些测试框架都可以集成到你的Cabal项目中，并通过同一个命令行选项运行。

### 在Cabal中声明测试

原则上，你可以将运行测试的应用程序创建为包中的一个普通可执行文件。然而，Cabal将测试的概念内置于其核心，并提供了特殊支持。在本节中，你将学习如何向Cabal项目添加一个测试可执行文件。

在Cabal文件中，测试在其自己的段（stanza）中定义，就像库和可执行文件部分一样。因此，项目文件中的测试声明以`test-suite`开头，后跟测试套件的名称。该段中需要包含的关键字段是`type`。Cabal支持多种类型的测试提供者，它们可以以不同方式运行项目中的测试。

本节将重点介绍`type`为`exitcode-stdio-1.0`的情况，这是目前支持最好的选项。通过指定该测试提供者，你向Cabal声明测试应被编译为可执行文件。该文件运行测试，并通过退出码告知Cabal测试是否成功。好消息是，Hackage上的所有测试框架都了解这种运行方式，并能轻松地将其集成到Cabal测试中。

当`type`为`exitcode-stdio-1.0`时，`test-suite`段的其余部分与普通可执行文件的定义相同。例如，以下是对应于本章测试的段，它依赖Tasty框架，以及用于在Tasty中运行HUnit、QuickCheck和SmallCheck测试所需的包：

```
test-suite Tasty
    type: exitcode-stdio-1.0
    build-depends: base >= 4, tasty, tasty-hunit,
                   tasty-quickcheck, tasty-smallcheck
    hs-source-dirs: test
    main-is: Tasty.hs
    default-language: Haskell2010
```

# 测试套件的依赖关系

注意我已声明我的测试源文件将位于`test`目录中。将源代码和测试放在不同的文件夹中是一种良好实践，可以更容易地找到添加新功能或新行为检查的位置。

还有一个最后的小问题需要考虑。通常，你需要在测试套件声明中访问库声明中定义的函数。一种可能性是在测试套件声明中也引用源文件夹。然而，这会导致双重编译（同一个文件必须在库声明和测试套件声明中都被编译），并且没有界定该声明的职责。相反，Cabal 支持让 Cabal 项目中的测试套件或可执行文件依赖于其库部分。要声明此依赖关系，只需在对应的`build-depends`列表中添加包名称即可。

例如，在前面的案例中，你将得到以下内容：

```
build-depends: base >= 4, tasty, tasty-hunit,
               tasty-quickcheck, tasty-smallcheck,
               chapter15
```

现在你可以通过`cabal`或`stack`命令行工具来运行将在下一节中声明的测试了。这一功能非常有用，因为它将所有项目信息集中在一个地方。

### 编写单元测试

首先，你需要创建`test/Tasty.hs`文件，该文件在声明中被指定为主文件。该文件应包含一个名为`Main`的模块。一个声明的主可执行文件是命名规则中唯一一个文件名和模块名不必相同的例外，这使得创建包含多个可执行文件或测试的项目更加容易。示例将使用`Tasty`测试框架和`HUnit`工具，因此你应该导入相应的模块。以下骨架将作为本节剩余部分的基础：

```haskell
module Main where

import Test.Tasty
import Test.Tasty.HUnit as HU
```

`Tasty`中的测试套件由基本的测试用例组成，你可以稍后将它们分组以获得层级结构。测试用例根据你使用的测试工具（`HUnit`、`QuickCheck`或`SmallCheck`）而有所不同。在`HUnit`中，测试用例由`testCase`函数定义，该函数接受一个名称和一个断言作为参数，断言编码了要检查的特定功能。例如，以下测试用例使用`HUnit`的组合方法`assertEqual`检查将`1`插入空树后的结果是否与预期相等：

```haskell
import Chapter15.BinaryTree

hunitTestInsertOnLeaf :: TestTree
hunitTestInsertOnLeaf = HU.testCase "Insert 'a' on empty tree" $
                          assertEqual "Insertion is wrong"
                            (treeInsert 'a' Leaf) (Node 'a' Leaf Leaf)
```

`TestTree`是`tasty`框架中使用的类型之一，与你本章中一直作为示例使用的二叉树无关。

如前所述，`Tasty`允许将测试用例按层级组织成测试组。测试组通过`testGroup`函数定义，该函数需要为组指定一个名称和一个元素列表。这些元素可以是嵌套的组或基本的测试用例。以下是测试组织的一个示例：

```haskell
allTests :: TestTree
allTests = testGroup "Tasty Tests" [
             testGroup "HUnit Tests" [ hunitTestInsertOnLeaf ]
           ]
```

在这个例子中，有一个名为“Tasty Tests”的顶级组，它内部包含另一个名为“HUnit Tests”的组。这个嵌套组用于放置先前定义的测试用例。

在能够运行测试之前，还有最后一步。由于你声明了一个可执行文件将负责自动执行这些测试，你需要提供一个`main`入口点。好消息是，`Tasty`包含一个简单的函数来完成此任务，你可以将其包含在所有测试中。你只需将要运行的测试用例或测试组指定给`defaultMain`，如下所示：

```haskell
main :: IO ()
main = defaultMain allTests
```

### 运行测试

现在是执行第一个测试的时候了。操作非常简单，只需根据你选择的构建工具运行 `cabal test` 或 `stack test` 即可。无论使用哪种工具，测试套件都会执行，并且主要结果会显示在屏幕上。

```
$ cabal test
```

运行 1 个测试套件...
测试套件 Tasty: 运行中...
测试套件 Tasty: 通过
测试套件日志写入: `dist/test/chapter15-0.1-Tasty.log`
1 个测试套件中有 1 个（1 个测试用例中有 1 个）通过。

现在，如果你打开信息中提到的日志文件，就可以看到测试套件运行的更详细说明。

```
Tasty 测试
  HUnit 测试
    在空树上插入 1: 通过
```

如你所见，该文件展示了在源文件中声明的层级结构。

### HUnit 断言变体

除了诸如 `assertEqual` 这样的“长”组合子外，HUnit 还包含中缀组合子，可以更简洁地表达预期相等性。这些是 `(@?=)` 和 `(@=?)`。这两个运算符都用于检查两边的元素是否相等。区别在于待检查值和预期正确值的书写位置。经验法则是：前者（待检查值）应写在 `?` 符号旁边，而后者（预期值）应写在 `=` 符号旁边。因此，之前的示例也可以写成以下两种形式。记住，带有 `treeInsert` 的表达式是需要检查的，所以它应该靠近 `?` 符号。

```haskell
hunitTestInsertOnLeaf' = HU.testCase "在空树上插入 'a'" $
  treeInsert 'a' Leaf HU.@?= Node 'a' Leaf Leaf

hunitTestInsertOnLeaf" = HU.testCase "在空树上插入 'a'" $
  Node 'a' Leaf Leaf HU.@=? treeInsert 'a' Leaf
```

相等性检查是单元测试中最常见的操作，但 HUnit 也允许你在结果上检查布尔属性。例如，你可以检查在树中插入一个元素后，该元素是否可以被找到。在这种情况下，我们可以创建一个函数，该函数根据给定的原始树和要插入的元素返回一个测试用例，从而为多个单元测试创建一个模板。

```haskell
import Data.Maybe

hunitTestInsertFind :: Ord a => a -> BinaryTree a -> TestTree
hunitTestInsertFind e t = HU.testCase "插入的元素可以被找到" $
  assertBool "无法找到元素" (isJust $ treeFind e $ treeInsert e t)
```

与之前的情况类似，HUnit 有一个更简洁版本的 `assertBool` 组合子，即 `(@?)`。

```haskell
hunitTestInsertFind' e t = HU.testCase "插入的元素可以被找到" $
  (isJust $ treeFind e $ treeInsert e t) HU.@? "无法找到元素"
```

现在，你可以通过向这个模板提供不同的参数，向测试列表中添加多个单元测试。

```haskell
allTests = testGroup "Tasty 测试" [
  testGroup "HUnit 测试" [
    hunitTestInsertOnLeaf
  , hunitTestInsertFind 'b' Leaf
  , hunitTestInsertFind 'c' (Node 'd' Leaf Leaf)
  ]
]
```

HUnit 是一个小型库，但它体现了单元测试最常见的用法。在练习 15-1 中，你将编写一些额外的测试来检查二叉树的实现。完成练习后，你还会了解一个名为 Hspec 的框架。

#### 练习 15-1. 二叉树单元测试

编写测试用例，检查向二叉树添加一个元素后，其大小（内部节点数量）是否增加了 1。此外，编写测试用例，检查删除一个元素是否确实将其从二叉树中移除。

### HSPEC

在本章中，用于集成所有测试的测试框架是 Tasty。然而，如前所述，Hackage 上还有几个其他的测试框架。Hspec 就是其中之一，它主要面向使用行为驱动开发（BDD）方法的团队。

以下是一个用法示例：

```haskell
import Data.Maybe
import Test.Hspec
import Test.HUnit

main = hspec $ do
  describe "在二叉树中插入" $ do
    it "正确地在空树中插入 1" $
      treeInsert 1 Leaf @?= Node 1 Leaf Leaf
    it "在树中插入 1 后能找到它" $
      isJust (treeFind 1 (treeInsert 1 Leaf)) `shouldBe` True
```

# 第 15 章 文档化、测试与验证

## 使用 `hspec` 进行测试

如你所见，`hspec` 体现了一种更具文本风格的测试描述方式。其目标是更贴近需求规范阶段所使用的语言，从而使得编写用于检查后续实现是否正确的测试变得更加容易。

### 使用 `QuickCheck` 进行随机化测试

单元测试是检查你的实现是否满足需求的最常用方法。然而，单元测试会带来相当大的工作量。对于每个需求，你需要创建多个测试用例，并且必须确保这些用例覆盖足够多的可能场景。通常，你需要包含针对极端值、空集合、无效数据等的测试用例。

与其必须亲自考虑所有这些情况，如果你能在更高层次上表达你的规范，然后测试这些属性是否在你的程序中成立，那将会非常棒。Haskell 对高阶函数的使用使得表达这些属性变得容易。例如，属性“反转列表两次等同于保持原样”可以写作 `reverse . reverse = id`。坏消息是，对于现实中每一个属性，自动完成这项任务是不可能实现的（但你将在下一节看到，在那些能够对整个正确性进行证明的情况下，形式化验证如何帮助你）。

`QuickCheck` 试图将这两个世界结合起来。使用这个库，你可以以高层属性的形式来表达你的程序应该如何运行。然后，该工具会创建大量随机值，并用这些值来测试你的程序。如果你使用了足够多的测试集（数百或数千个），你对属性成立的信心就会增强。此外，`QuickCheck` 包含一个`收缩`组件，当发现一个不满足你规范的值时，该组件就会被使用。它的任务是尝试使该值尽可能小，从而帮助你复现和追踪错误的根源。

### 测试列表属性

让我们从测试列表函数的一些简单属性开始。特别是，让我们关注 `reverse` 函数，它会构建一个顺序相反的列表。初始实现将包含一个小错误，这样你就可以看到 `Tasty` 如何展示一个失败的 `QuickCheck` 测试的问题。

```haskell
reverse' :: [a] -> [a]
reverse' [] = []
reverse' [x] = [x, x]
reverse' (x:xs) = reverse' xs ++ [x]
```

对于第一个属性，你可能想检查反转列表时，其长度是否保持不变（当然，在这个例子中这是错误的）。以下是该 `QuickCheck` 属性的相应定义：

```haskell
{-# LANGUAGE ScopedTypeVariables #-}
import Test.Tasty.QuickCheck as QC

reverseTests :: TestTree
reverseTests = testGroup "Tests over reverse"
  [ QC.testProperty "reverse respects length" $
    \(lst :: [Integer]) -> length (reverse' lst) == length lst ]
```

如你所见，这个定义的开头与一个 `HUnit` 测试类似。你调用 `testProperty` 函数，并为该属性赋予一个名称。然后，你将属性的主体定义为一个函数，该函数应对该函数参数的每一个可能取值都成立。换句话说，你可以认为该属性在主体函数的每个参数之前都隐含了“对于所有”。

**注意**：在某些情况下，你需要将 `QuickCheck` 属性的参数类型加以限制。原因是，并非 Haskell 中的每种类型都能生成随机值。例如，你无法生成一个函数的列表。因此，在示例中，尽管 `reverse'` 函数适用于任何类型的列表，但代码仅适用于整数列表。

如果你将 `reverseTest` 添加到之前被称为 `allTests` 的 `Tasty` 测试列表中，然后构建并运行新的测试集，你应该会看到一个错误消息。

```
Test suite Tasty: RUNNING...
Tasty Tests
Tests over reverse
  reverse respects length: FAIL
    *** Failed! Falsifiable (after 3 tests and 3 shrinks):
    [0]
```

消息告诉你，在尝试三次之后，它能够找到一个属性不成立的例子（尽管由于 QuickCheck 的随机测试方式，反例中的数字在你的情况下可能不同）。然后，它缩小了列表，直到使例子变得很小。实际上，一个单元素列表是`reverse'`函数失败的最小例子。

通过完成练习 15-2 来测试你对 QuickCheck 的理解。

#### 练习 15-2：QuickCheck 反向测试

为本章开头定义的`reverse'`函数添加更多 QuickCheck 属性。例如，应用它两次会返回原始结果（`reverse' . reverse' == id`），或者列表的头部是反转后列表的最后一个元素。

在检查初始实现中这些属性不成立后，修改代码使其正确。新版本是否通过了所有测试？

### 测试二叉树属性

测试列表很有趣，但在大多数情况下，你需要创建自己的数据类型的测试。要在给定类型上创建此类测试，你必须为 QuickCheck 提供一个该类型随机值的*生成器*。通过创建`Gen`类型类的实例来实现，这需要你实现`arbitrary`函数。你可以使用多种工具来生成二叉树的随机值：

- 你可以通过调用其他数据类型的相应`Gen`实例来生成它们的值。对于二叉树，这应对节点中的元素进行。
- 你可以通过`oneof`函数在多个生成器之间进行随机选择，该函数接受一个生成器列表，并在运行时返回其中一个指定的生成器。`oneof`的更精细版本是`frequency`，除了可能的结果外，它还包含每个生成器应出现的相对频率。你将了解如何使用后一个函数在每一点决定是生成树的节点还是叶子。
- 如果你需要你的值满足特定条件，可以添加对`suchThat`的调用。此函数将确保给定谓词对随机值成立。

随机生成器最重要的属性之一是它应该在某个点上*停止*并产生一个值。QuickCheck 完善了这一想法，并要求生成器返回具有一定*最大尺寸*的值。将尺寸视为衡量值“有多大”的内在度量。列表的长度、树中的叶子数以及整数的绝对值都是这些尺寸的例子。如果你的数据类型支持此概念，你可以通过`sized` QuickCheck 函数获取所需尺寸的信息。

对于工作示例，尺寸的概念是有意义的：它是树可能拥有的最大层级数。生成满足此属性的随机树的策略是在创建叶子或创建节点之间进行选择，并且第二种选择的概率逐渐降低。如果生成达到树尺寸必须为 0 的点，它只需返回一个`Leaf`。以下是此想法转化为代码的方式：

```haskell
instance Arbitrary a => Arbitrary (BinaryTree a) where
  arbitrary = sized $ \n ->
    if (n == 0)
      then return Leaf
      else frequency [(1, return Leaf),
                      (n, resize (n-1) arbitrary)]
```

如果你查看`Gen`类型类，你会注意到另一个函数，它负责将值缩小为更小的部分。对于给定的值，`shrink`应返回那些应被检查的更小片段的列表。对于二叉树，自然的选择是给定树的子树，如以下代码所示：

```haskell
shrink Leaf = []
shrink (Node _ l r) = [l, r]
```

有了这个实例，你就可以测试二叉树的属性了。插入一个项目后，让我们检查它可以在树中被找到。该测试的声明如下：

```haskell
qcTestInsert :: TestTree
qcTestInsert = QC.testProperty "insert => you will find it" $
  \(n :: Int) t -> treeFind n (treeInsert n t) == Just n
```

另一个可能的测试是检查如果你从树中插入并删除一个元素，你再也找不到该元素。以下是 QuickCheck 术语中的表述：

```haskell
qcTestDelete = QC.testProperty "delete => not find it" $
  \(n :: Int) t -> (treeFind n $ treeDelete n $ treeInsert n t) == Nothing
```

然而，如果你仔细思考，这不是一个正确的要检查的属性。可能的情况是，树`t`确实有一个元素`n`的副本，因此插入并删除该项目会留下那个初始副本。因此，`treeFind`的结果不会是`Nothing`，而是`Just n`。

解决方案是告诉 QuickCheck，要测试的随机项目需要满足某个前提条件（在这种情况下，即初始不包含数字`n`）。这是通过`(==>)`组合子完成的，它接受一个布尔条件和实际的属性体作为参数。示例如下：

```haskell
qcTestDelete = QC.testProperty "delete => not find it" $
  \(n :: Int) t ->
    (treeFind n t == Nothing) QC.==>
    (treeFind n $ treeDelete n $ treeInsert n t) == Nothing
```

这些示例展示了 QuickCheck 如何让你在测试中获得更高级别的视角。你不是专注于单个测试用例，而是声明属性，这些属性更接近原始规范。

## 小检查（SmallCheck）

QuickCheck 使用随机数据来测试代码的属性。`SmallCheck`遵循类似的精神，但不是创建随机值，而是用集合中的每一个可能值来测试属性。例如，你可以检查每个长度不超过特定值的列表上的`reverse . reverse == id`属性。

`SmallCheck`的公共接口与 QuickCheck 几乎相同。它也被集成到几乎所有 Haskell 测试框架中，包括`tasty`和`hspec`。

## 使用 LiquidHaskell 进行形式验证

测试是非常有用的工具，可以让你对代码的正确执行建立信心。但即使使用了随机化测试，你的代码也只运行在所有可能输入的*子集*上。还有其他技术可以为你的代码提供完全保证；这些技术统称为*形式验证*。尽管这些技术在概念和技术方面存在许多差异，但在所有情况下，工作流程都包括用某种形式语言描述你的代码意图，然后运行某个工具（可能是完全自动的，也可能需要一些人工干预）来验证代码是否符合该规范。

Haskell 中的类型系统可以被视为一种形式验证的形式，其中类型是形式语言，编译器自动检查符合性。更强的类型系统，如依赖类型，允许表达和检查更多的不变性。在本节中，我们将介绍*LiquidHaskell*，它用*精化类型*扩展了常规 Haskell。简而言之，精化类型是类型（通常意义上的）与值的谓词的组合。例如，“大于 0 的整数”结合了“整数”类型与“大于 0”的谓词。

LiquidHaskell 的主要卖点是，你不需要学习其他语言来实现你的代码，只需要学习类型的精化版本来描述你的规范。

### 安装 Z3

为了履行职责，LiquidHaskell 需要`Z3`，一个所谓的 SMT 求解器，它在内部用于验证断言。在撰写本文时，你可以从[`github.com/Z3Prover/z3/releases`](https://github.com/Z3Prover/z3/releases)获取 Z3 的二进制文件。无论操作系统如何，`z3`都需要在你的`PATH`中。

LiquidHaskell 很容易与 GHC 中的插件系统集成，这意味着

### LiquidHaskell 使用指南

你只需要稍微修改想要进行验证的节（stanza）。具体来说，你需要在依赖项中将`base`替换为`liquid-base`，添加`tool`和`Prelude`包，并指明你想要使用`LiquidHaskell`插件。

```
build-depends: liquidhaskell, liquid-base, liquid-prelude
ghc-options: -fplugin=LiquidHaskell
```

#### 基本使用示例

作为`LiquidHaskell`的使用示例，我们将对 Haddock 章节中介绍的`BinaryTree`类型（假设你已经从该章节导入或逐字复制了该类型）验证某些属性。让我们从一个简单的`treeSize`函数开始，它返回树中的节点数。代码本身很直观；有趣的部分是位于`{-@`和`@-}`之间的注解。这些注解，连同你的代码，是`LiquidHaskell`的输入。其中最重要的注解是第二个，它*细化了* `treeSize`的类型签名。特别地，它声明函数的输出不是任意整数，而是大于或等于 0 的整数。细化类型`Nat`定义在`LiquidHaskell`的标准库中。

```
{-@ LIQUID "--no-termination" @-}
import Language.Haskell.Liquid.Prelude

{-@ treeSize :: BinaryTree a -> Nat @-}
treeSize :: BinaryTree a -> Int
treeSize Leaf = 0
treeSize (Node _ l r) = 1 + treeSize l + treeSize r
```

既然你已经配置了插件，构建此项目现在也会调用`LiquidHaskell`。如果一切正常，会报告一条友好的`SAFE`消息。你可以尝试破坏这个不变式，看看`LiquidHaskell`如何不再接受这段代码。

**注意**：另一个注解指示`LiquidHaskell`不要检查你的函数是否对所有输入都能终止。这是`LiquidHaskell`的另一个有趣特性（实际上，你的函数中很少有会无限循环的），但我们不打算重点关注这一点。

#### 定义度量（Measure）

现在`treeSize`已被`LiquidHaskell`接受，我们可以用它来描述二叉树的一个特定属性，即树的大小。为了指示验证器这样做，我们需要将其声明为一个*度量*。并非所有函数都可以用作度量，但当可能时，工作流程会变得更容易。对于其他情况，`LiquidHaskell`支持函数的*反射*。

```
{-@ measure treeSize @-}
```

回到我们在 Haddock 章节中的示例，以下是我们在那里定义的`treeInsert`函数的注解，以及一个有缺陷的实现。该注解声明：如果你将值`x`插入到二叉树`v`中，结果树`w`的大小比`v`的大小大 1。如你所见，细化类型的通用语法是`{name: Type | predicate}`。

```
{-@ treeInsert :: x: a -> v: BinaryTree a
   -> {w: BinaryTree a | treeSize w = treeSize v + 1} @-}
treeInsert :: Ord a => a -> BinaryTree a -> BinaryTree a
treeInsert x Leaf = Node x Leaf Leaf
treeInsert x (Node y l r) | x <= y = Node y l r
                          | otherwise = Node y l (treeInsert y r)
```

如果你在这段代码上运行`LiquidHaskell`，你会得到以下错误消息：

```
error: Liquid Type Mismatch
  The inferred type
    VV : {v : (BinaryTree a) | treeSize v == (1 + treeSize l) + treeSize r
                               && treeSize v >= 0}
  is not a subtype of the required type
    VV : {VV : (BinaryTree a) | treeSize VV == treeSize ?a + 1}
  24 |          | x <= y = Node y l r
                 ^^^^^^^^^^
```

这条错误消息告诉你函数的第二个分支没有遵守其规约。确实，在这种情况下树的大小并没有增加。

**注意**：`LiquidHaskell`的弱点之一是在规约未被遵守时给出的解释不够充分。大多数情况下，你只会得到一对预期的与实际得到的细化类型，但没有任何关于后者为何不够好的说明。

#### 跟踪元素属性

这个错误并不是代码中唯一存在的错误（在我告诉你它在哪里之前，你能找到它吗？）。然而，第二个错误与二叉树的大小无关，而是与存在的元素有关。为了跟踪这个属性，我们定义了一个新函数`treeElements`，并将其声明为一个额外的度量。

```
import Data.Set

{-@ measure treeElements @-}
treeElements :: (Ord a) => Tree a -> Set a
treeElements Empty = empty
treeElements (Node x l r) = singleton x `union`

## 树与细化类型

```
treeElements l `union` treeElements r
```

第二步是细化签名，以引入函数必须遵守的新属性。如果在树 `v` 中插入一个值 `x`，无论发生什么，值 `x` 都应该出现在输出树 `w` 中。

```
{-@ treeInsert :: x: a -> v: BinaryTree a
   -> {w: BinaryTree a | treeSize w = treeSize v + 1
                         && member x (treeElements w) } @-}
```

为简洁起见，这里省略了错误消息，但它直接指向 `treeInsert` 中的第三个分支。实际上，如果你将代码改为 `Node y (treeInsert x l) r`，原始版本中，当值 `x` 大于 `y` 时，该值会丢失。

### 描述二叉搜索树

在前一节中，我们以隐式的方式将二叉树视为二叉搜索树。通过使用 `treeInsert`，你总能得到一棵满足以下条件的树：节点左侧的所有值都小于或等于该节点的值，而右侧子树的所有值都大于该节点的值。这个不变式在 `SearchTree` 的 Haskell 定义（它只是 `BinaryTree` 的重命名副本）中并不存在，但我们可以通过注解让 `LiquidHaskell` 知道它。

```haskell
data SearchTree a = EmptyS | NodeS a (SearchTree a) (SearchTree a)
  deriving (Show, Eq, Ord)

{-@ data SearchTree a = EmptyS
    | NodeS { x:: a
             , left :: SearchTree {v: a | v <= x}
             , right :: SearchTree {v: a | v > x} }
  @-}
```

要理解这个注解，重要的是要认识到，通过编写 `SearchTree {v: a | predicate}`，我们细化了该搜索树的元素，而不是搜索树本身的结构。下面是一个违反不变式的函数示例：我们创建了一个节点，但没有检查 `t1` 中的元素是否小于值 `x`，也没有检查 `t2` 中的元素是否大于 `x`。

```haskell
wrong :: a -> SearchTree a -> SearchTree a -> SearchTree a
wrong x t1 t2 = NodeS x t1 t2
```

```
error: Liquid Type Mismatch
  The inferred type
    VV : a
  is not a subtype of the required type
    VV : {VV : a | VV <= x}
  in the Context
    x : a
  69 | wrong x t1 t2 = NodeS x t1 t2
            ^^^^^^^^^^
```

### 最终示例：树插入的搜索树版本

作为最后一个示例，我们可以复制 `treeInsert` 并使其适用于新的 `SearchTree` 类型。先前基于大小和元素的属性足以检测一些错误，但无法发现这个 `x` 和 `y` 混淆的错误：

```haskell
treeInsertS :: Ord a => a -> SearchTree a -> SearchTree a
treeInsertS x EmptyS = NodeS x EmptyS EmptyS
treeInsertS x (NodeS y l r)
  | x <= y = NodeS x (treeInsertS y l) r
  | otherwise = NodeS y l (treeInsertS x r)
```

为了检查你是否理解 `LiquidHaskell` 的工作原理，练习 15-3 要求你在树上实现更多函数。

### 练习 15-3：验证二叉树

尝试编写一个 `merge` 函数，分别用于二叉树和搜索树。该函数的签名应为：

```haskell
mergeTree :: Tree a -> Tree a -> Tree a
```

# 第 15 章：文档编写、测试与验证

**本章概要**

本章的重点是那些有助于 Haskell 代码库测试与可维护性的工具。

-   `Haddock` 是将文档片段关联到 Haskell 声明并为其创建精美可视化的首选工具。
-   `Cabal` 支持在包中包含测试。你学习了如何声明测试套件节（test-suite stanza），并熟悉了几个 Haskell 测试框架：`Tasty` 和 `Hspec`。
-   介绍了用于单元测试的 `HUnit` 库。
-   你了解了随机化测试的好处，并学习了如何使用 `QuickCheck` 库创建这类测试。
-   作为最后的点缀，你看到了如何通过添加注解并使用 `LiquidHaskell` 运行来正式验证代码的示例。

# 第 16 章：架构你的应用程序

在编程书籍中，你通常通过简短的示例来学习一门新语言。可惜的是，真实的应用程序通常远不止 10 行或 20 行，需要在代码的设计、维护和重构方面做进一步的工作。本章旨在通过提供一套指导原则，来弥合这两个世界之间的鸿沟。当然，这些建议并非一成不变，但可以让你对如何使用函数式编程有一个很好的认识。

在本书中，我介绍了很多不同的 Haskell 编程工具：测试框架、性能分析工具等等。在本章中，你将看到所有这些工具的总结，并得到一些关于其他因篇幅限制而无法深入介绍的优秀程序的建议。

然后，我将比较设计模式在面向对象编程中是如何应用的，以及你如何在函数式领域中使用它们。正如你将看到的，差距并不大，许多概念都转化为函数式的等价物，但实现方式不同。

一个非常具有 Haskell 特色的概念是单子（monad）。尽管你可以在任何语言中定义它们，但 Haskell 提供了库和符号，以便更简洁地使用它们。在本章末尾，我将描述一些与单子相关的设计模式，并回顾最常遇到的几种。

## 工具

在本书的过程中，我介绍了很多工具。在本节中，我将回顾所有这些工具，并介绍一些其他的工具。由于篇幅限制，我无法涵盖所有可能的工具，但所有这些工具在互联网上都有良好且完整的文档。

### 项目与依赖管理

`Cabal` 和 `Stack` 是 Haskell 世界中用于管理项目的工具。正如你在本书中所见，它们共享一种声明式的方式来指定应构建哪种软件制品、所需的依赖项以及编译选项。每个制品都在所谓的节（stanza）中定义。

Haskell 的大部分力量来自于一个名为 `Hackage` 的庞大库仓库。该仓库由 Haskell 社区管理，社区上传其最新成果以供外界使用。使用 `cabal install` 命令，你可以自动获取一个包的副本并编译它。对于那些更看重稳定性而非新颖性的情况，`Stackage` 提供了 `Hackage` 的一个经过筛选的子集，该子集中的包已知可以一起编译。

**注意** 使用来自诸如 `Hackage` 之类仓库的代码时，请注意许可协议。每个 `Cabal` 文件都应列出其许可证，因此很容易检查特定包的许可证是否适合你的用例。

### 代码风格

你需要编写满足编译器约束的代码，以生成某个库或可执行文件。然而，被接受的代码可能不容易维护，或者可能遵循某种模式，其行为往往使后续的阅读者感到困惑。

我强烈建议你遵循的一条建议是：始终启用编译器的 `-Wall` 标志。设置此标志会使编译器不仅查找错误，还会为你的代码发出警告。`HLint` 工具在生成警告方面也很有用，它能帮助你找到那些可能带来麻烦的、编写不佳的代码段。

在许多情况下，你还希望你的代码遵循某些风格指南，即关于缩进、换行符、是使用匿名函数还是在 `let` 块中定义它们等方面的一系列建议。`Stylish Haskell` 是一个可以帮助你遵循指南的工具。它会读取你的代码，并根据一些可配置的选项生成一个新版本。此外，它可以集成到 Visual Studio Code、Emacs、vi 和许多其他编辑器中，因此你可以使其成为日常开发体验的一部分。

### 文档

在上一章中，我讨论了良好且最新文档的重要性。正如你现在所知，`Haddock` 是维护这些文档的推荐工具。使用 `Haddock` 的主要好处是，关于某个元素的信息会出现在该元素附近。`Haddock` 也是用于生成 `Hackage` 中大量帮助文档的工具。最后，`Haddock` 的输出会显示文档覆盖率，因此你可以快速查看是否忘记了记录代码中的任何函数。

在大量的包中搜索函数和数据类型可能是一项耗时的任务。`Hoogle` 在本书前面被引入，作为一种搜索 Haskell 声明的方式，不仅可以通过名称或描述，还可以通过考虑函数签名中涉及的类型来搜索。

### 测试与验证

第 15 章的很大一部分内容专门讨论了使用 `HUnit`、`QuickCheck` 和 `SmallCheck` 进行测试。我无论如何强调测试对于一个成功开发项目的重要性都不为过。基于属性的测试工具（如 `QuickCheck` 或 `SmallCheck`）的巨大好处在于，你可以在更高层次上指示程序应如何运行。然后，它会为各种场景生成小的单元测试。这样，测试覆盖率比使用传统工具要高得多。

Haskell 中的类型级编程为您打开了直接在该语言内部正式验证数据类型和算法某些属性的可能性。如果这还不够，你可以使用 `LiquidHaskell` 所针对的细化类型（refinement types）来补充强类型。虽然形式化验证比基本测试花费更多时间，但它是唯一能保证完全没有错误的技巧。

该函数应将两棵树合并为一棵包含所有元素的树。思考一些属性，比如：元素和大小会是什么样子？

这只是对 `LiquidHaskell` 的简要介绍。我们未涉及的一些细节包括 `LiquidHaskell` 检查函数终止性（你不会陷入无限循环）和总括性（你覆盖了所有可能的情况）的能力。此外，我们在树上检查的属性相当简单，但你能做的事情还有很多。一个重要的子集是依赖属性，其中对参数的细化。

### 基准测试

功能正确性是代码的一个重要考量。然而，在许多情况下，应用程序需要以一定的性能运行。`Criterion` 工具可帮助你定义测试用例并获取关于执行时间的统计数据。该工具会将测试运行足够多次，以使计算出的时间在统计上显著，并完全评估结果（在其他情况下，由于惰性，计算的一部分可能不会被测量）。

### 性能分析

第 5 章介绍了 `GHC profiler`，它允许你收集关于应用程序时间和内存消耗的信息。由于 Haskell 的惰性特性，内存分析变得比其他语言更为重要。明智地使用它，可以缩短性能问题的调查过程，并引导你前往那些应该花费更多时间进行优化的地方。

性能分析器的主要缺点在于它不适用于多线程应用程序，例如你可以使用第 8 章介绍的库编写的那些应用。

对于这些情况，考虑使用 `ThreadScope` 会很有帮助，这是一个用于读取 GHC 事件日志的图形化工具。这些事件日志包含了不同线程何时创建和终止的信息，以及每个线程的活动情况。

### 覆盖率

在设计测试时，确保覆盖所有可能的执行路径非常重要。也就是说，要确保覆盖了所有条件分支、数据类型和模式匹配的所有可能模式，等等。GHC 附带的 `hpc` 工具可以收集有关特定执行过程中所使用代码的重要统计数据。这些信息可用于生成报告，展示不同类型的覆盖率以及已达到的百分比。

### 远程监控

在许多情况下，应用程序并非生命周期有限的进程，而是本质上的服务器类应用。这类应用的一个例子是 Web 应用程序。`ekg` 包使你能够在应用执行期间获取其性能和行为的统计数据。此外，它通过 Web 界面提供这些信息，因此管理起来相当简单。使用 `ekg` 时，你并不局限于它默认提供的信息；你可以包含自己的计数器。例如，对于一个 Web 应用，你可能想知道每分钟提供了多少页面，或者随时间推移有多少数据库连接保持打开状态。

## 设计模式与函数式编程

你可能听说过函数式编程让设计模式变得完全无关紧要。这是一个相当强烈的说法。当然，许多面向对象的设计模式不会直接适用，因为你是在一个不同的编程范式中工作。但这并不意味着使用 Haskell 开发的软件项目在开始编码之前就不需要仔细的分析和设计。此外，常见且可复用的解决问题方法（称为*模式*）也同样出现在函数式代码中。

在许多情况下，关于设计模式无关紧要的说法，指的是那些我称之为*代码模板*的设计模式。想想单例设计模式，它用于在内存中只保留某个特定类的一个实例。当你需要应用它时，你确切地知道该写什么，而且代码看起来总是相同的。这些代码只是样板；这就是为什么像 Scala 这样的语言为此提供了特定语法。在这些场景中，Haskell 的解决方案通常会在一个更高的层次上抽象这种模式，通常是一个类型类或一个高阶函数。

在其他一些情况下，语言特性允许特定模式无缝地集成到语言中。一个例子是策略设计模式。它用于定义一个包含某些可变部分的计算，这些部分取决于后续的考虑，例如根据你使用的货币更改显示总金额的代码。在面向对象的设置中，你会定义一个抽象类或接口，而派生类将包含每种货币的代码。在 Haskell 中，你则会使用一个高阶函数，它将计算中所有可能发生变化的部分作为参数。

从概念角度来看，一些模式仍然存在。在任何软件系统中，无论它是用过程式、面向对象还是函数式风格开发的，你都会遇到组件之间接口不兼容的问题。在面向对象世界中，你会定义一个通用接口并创建包装类来访问每个组件的功能（这被称为适配器模式）。在 Haskell 中，你会转而使用类型类，并使每个组件成为该类的实例。这样，你就拥有一种与所有组件通信的通用方法。在这种情况下，问题（与不兼容的系统通信）和解决方案的思路（定义一个通用协议并使系统适应它）依然存在；变化的只是实现方式。

1. 在接下来的页面中，我将提及《设计模式：可复用面向对象软件的基础》一书中介绍的一些面向对象设计模式。

在基础库中，你可以找到 `Functor`、`Foldable`、`Applicative`、`Monad` 以及许多其他类型类，它们位于一个较高的抽象层次。在这些情况下，应用一种设计模式等同于实例化一个类型类。其中一些类型类实际上使该模式更加通用。面向对象语言中的迭代器只允许从集合的开始到结束对值进行操作。但在 Haskell 中，你拥有一整套对集合的操作：通过 `Functor` 在容器内应用函数，通过 `Foldable` 重复应用函数以获得结果，或者通过 `Traversable` 在保持结构的同时进行迭代。

你已经看到，一些模式被语言特性或更高层次的抽象所包含。当然，许多其他模式仍然保留其原始形态。一个例子是池设计模式，它提供了一种有效管理一组资源的方法。你可以找到许多使用此模式的包。一个例子是 Persistent 数据库访问层如何使用连接池来管理数据库连接。

当然，Haskell 的一些特性，例如值的不可变性、高阶函数和惰性求值，会影响你设计应用程序的方式。想想并发：在命令式设置中，你必须使用锁、信号量或会合机制来控制对共享资源的访问。在许多情况下，你需要这些底层操作的原因是在代码的任何部分都有可能产生副作用。另一方面，Haskell 在纯代码和可能的副作用之间提供了清晰的分离。因此，你可以使用更优雅的解决方案来解决这个问题。在 Haskell 中处理并发时，你会使用软件事务内存，它体现了事务的概念。

最后，我想指出 Haskell 的哲学和特性与迭代式和敏捷开发方法非常契合。能够直接在解释器中测试函数，有助于你在编写代码的同时进行测试。而且有了 `QuickCheck`，你可以生成比手动编写多得多的测试。

除此之外，Haskell 非常易于重构。高阶函数允许你获取算法的骨架，然后通过函数应用获得变体，而强类型保证你的代码不会以意想不到的方式发生变化。

像 Haskell 这样的语言的许多其他好处，例如强类型或纯代码与有副作用的代码之间的严格分离，已经在前文中讨论过。总的来说，Haskell 为你提供了审视软件设计的另一种视角，这将极大地有益于你的日常编程。

## 中等层次指南

在本节中，我不会提及针对 Haskell 代码的微优化或代码模板。相反，我将介绍一些通用的指导方针，这些方针将使你的代码更具可读性和可维护性。

### 使用高阶组合子

使用`map`、`filter`和`fold`等函数可以让代码的意图对未来的读者更加清晰。你在[第 3 章和第 14 章](https://doi.org/10.1007/978-1-4842-8581-7_3) [](https://doi.org/10.1007/978-1-4842-8581-7_14)中已经看到，对数据类型的递归通常可以转化为对这类函数的系列调用，因此应尽量少用递归。

**重构**

在上一节中，我讨论了 Haskell 如何很好地适应敏捷编程方法论。将函数作为参数传递的能力可以帮助你构建封装许多算法公共部分的函数。许多类别的问题可以分解为一个通用骨架，然后通过引入缺失的小部分来实例化每个具体案例。

高阶重构的好处是双重的。首先，你减少了需要维护的代码量，从而降低了引入新错误的风险，因为代码经过了更好的测试。此外，当你抽象出代码中的通用模式时，方法的正确性或边界情况会变得更加明显。

**明智地使用类型类**

类型类是抽象多个数据类型通用习语的强大工具。Haskell 库中充满了类型类，几乎每个重要的编程概念都被实现为类型类。尝试遵循这些库的步骤，将你的概念实现为类型类。

在此，我给出一个警告：有时类型类被过度使用，导致代码难以阅读。类型类实例的解析机制发生在编译器中，具体的实例选择可能不直接可见。因此，像抽象数据类型或高阶函数这样更直接的方法可能更为可取。特别要注意以下两种情况：

1.  如果你所有的类型类都只有一个实例，那么可能你并不真正需要抽象这些特定的概念。
2.  不要直接将面向对象的类或接口映射到类型类。

**通过类型系统强制执行不变量**

[第 13 章](https://doi.org/10.1007/978-1-4842-8581-7_13)讨论了通过强类型在值中强制执行不变量的多种方法。在代码中使用这些技术将为你带来短期益处，因为更多错误会被编译器捕获；同时也有长期益处，因为会破坏不变量的修改将被拒绝。

即使你不遵循所有这些技术，类型系统也能帮助你捕获许多错误。一个很好的例子是`newtype`。即使不同的概念（如金钱、记录标识符或距离）具有相同的计算机表示（例如整数），你也可以将它们区分开来。

**尽可能保持纯粹和多态**

如果你通过将副作用与其余计算分离开来编写函数，那么测试代码会容易得多。一个有用的模式是创建一个纯函数核心，它作用于核心数据类型，然后应用大量 `QuickCheck` 测试甚至形式化验证，并在此基础上构建。

如果需要处理单子上下文，请尽量使用单子类（如`MonadState`、`MonadError`等）来精确指定你需要从单子栈中获得的功能。从一开始就指定完整的单子栈的解决方案是不可维护的，因为你通常需要添加额外的功能层。此外，保持代码的多态性将使你能够以不同的方式使用它。例如，你可能希望针对列表而非数据库测试 Persistent 代码，如果在签名中指定`PersistQuery`（单子类）而不是`SqlPersistT`（实际的变换器），这将变得可行。

这条建议的本质是：多态性为可重用性打开了大门。

如果你编写的函数不再是操作整数列表，而是能处理任何元素类型为`Num`的`Traversable`，那么你将能够在不做任何额外修改的情况下，同时改变容器的表示形式（例如用树代替列表）和数字的类型（例如用`Integer`代替`Int`）。

**提示** 你可以在尼尔·米切尔（Neil Mitchell）撰写的《Hoogle 概述》一文中找到更多指导，该文发表于《The Monad.Reader》（社区管理的 Haskell 杂志）第 12 期；此外，唐·斯图尔特（Don Stewart）的几场演讲和 Stackoverflow 回答也提供了丰富的参考。

## 单子模式

几乎每个听闻过 Haskell 的开发者，也都听说过单子。尽管单子是一个非常通用的概念，它涵盖了其他语言中诸如列表推导式、Promise 或“若非空则继续”运算符等思想背后的理念，但 Haskell 是少数几个将这一概念置于如此核心地位的语言之一。在本书的最后一节中，我们将回顾并介绍许多最常见的单子，并讨论与之相关的两种设计模式。

### 单子总结

表 16-1 展示了最重要的单子类，以及哪些单子（以斜体显示）或单子变换器（以正体显示）是每个类的实例，同时列出了每个类所体现的最重要操作。本表解释的单子比整本书中出现的还要多。特别地，可以发现两种新增情况：

*   在某些情况下，引入了特定的单子，但并未抽象出该模式的单子类。例如`Par`单子（实现了`ParFuture`和`ParIVar`类型类），或`MonadRandom`类。
*   其他单子则是全新的，但我认为它们值得列出。`MonadSupply`（用于获得新值的来源，例如可用作唯一标识符）就属于这种情况。

***表 16-1.** 常见且实用的单子类*

| **类** | **可用的实例** | **包** | **描述** | **操作** |
| --- | --- | --- | --- | --- |
| `IdentityT` | `mtl` | 函数 | 无作用：无额外效果 | |
| `MonadPlus` | `MaybeT` | `mtl` | 选择与失败 | `mzero`: 表示失败<br>`mplus`: 提供两个结果之间的选择<br>`guard`: 检查布尔条件 |
| `MonadLogic` | `LogicT` | `logict` | 回溯与公平交织 | `interleave`: 公平析取<br>`(>>-)`: 公平合取<br>`ifte`: 带剪枝的条件检查<br>`once`: 提交第一个答案并剪枝 |
| `MonadZip` | `ListT` | `mtl` | 并行推导 | `mzip`: 将两个列表转换为成对列表<br>`munzip`: 将成对列表转换为两个列表 |
| `MonadReader` | `ReaderT r` | `mtl` | 添加一个带有只读值的上下文 | `ask`: 从上下文中获取值<br>`local`: 用新上下文执行某些计算 |
| `MonadWriter` | `Monoid w => WriterT w` | `mtl` | 通过追加多个值生成只写输出 | `tell`: 追加一个新值<br>`listen`: 获取子计算的输出 |
| `MonadState` | `StateT s` | `mtl` | 维护可读可写的内部状态 | `get`: 获取状态的当前值<br>`put`: 为状态赋予新值<br>`modify`: 对状态应用一个函数 |
| `ST` | `base` | 受限的 | 创建和修改`IORef`值 | 可变变量 |
| `MonadSupply` | `Monoid s => SupplyT s` | `monad-supply` | 从供给源消耗值 | `supply`: 获取下一个值 |
| `MonadError` | `IO` | `base` | 带额外信息的失败：根据单子的不同，失败可表示为纯错误或可扩展异常 | `throwError`: 发出失败信号<br>`catchError`: 从错误中恢复 |
| `MonadCatch` | `IO` | `base` | 抛出并捕获可扩展的`SomeException`异常 | `throwM`: 抛出一个异常<br>`catch`, `handle`: 从一种异常类型中恢复<br>`catches`, `handles`: 从多种异常类型中恢复<br>`bracket`: 资源获取与释放 |

（续）

*表 16-1.* （续）

| **类** | **可用的实例** |
| --- | --- |

### 表 16-1. 类描述与操作

#### MonadIO

- **可用位置**: `IO`（base 包）
- **描述**: 执行不受限制的副作用，例如读写文件或通过网络通信
- **操作**:
  - `liftIO`: 将 `IO` 单子中的计算提升到当前单子栈中

#### MonadRandom

- **可用位置**: `IO`（base 包）
- **描述**: 生成随机值
- **操作**:
  - `getRandom`、`randomIO`: 通过 `RandT` 获取无界随机值
  - `getRandomR`、`randomRIO`: 获取指定范围内的随机值

#### ParFuture

- **可用位置**: `Par` / `ParIO`（monad-par 包）
- **描述**: 基于 Promise 的并行计算
- **操作**:
  - `spawn`、`spawnP`: 异步执行一个函数，并返回一个包含其结果的 `IVar`
  - `get`: 获取 `IVar` 中的结果，必要时会阻塞

#### ParIVar

- **可用位置**: `Par` / `ParIO`（monad-par 包）
- **描述**: 数据流并行，通过 `IVar` 定义依赖关系
- **操作**:
  - `fork`: 并行启动一个计算
  - `new`: 创建一个新的 `IVar` 用于存放值
  - `put`: 向 `IVar` 中写入一个值

#### Eval

- **可用位置**: `parallel` 包
- **描述**: 基于惰性类型求值策略的确定性并行计算
- **操作**:
  - `rseq`、`rdeepseq`: 顺序求值其参数
  - `rpar`: 并行求值其参数

#### STM

- **可用位置**: `stm` 包
- **描述**: 原子事务
- **操作**:
  - `atomically`: 以原子方式执行一个事务
  - `retry`: 回滚当前事务，并在环境发生变化时尝试重新执行
  - `orElse`: 若一个事务失败，则执行另一个
  - `TVar`、`TQueue` 等的创建与修改

#### MonadResource

- **可用位置**: `ResourceT`（resourcet 包）
- **描述**: 资源的安全分配与释放
- **操作**:
  - `allocate`: 执行资源获取，并注册最终需要释放的操作
  - `release`: 提前释放某个资源

#### ConduitT i o

- **可用位置**: `conduit` 包
- **描述**: 流式数据处理
- **操作**:
  - `await`: 从输入流中消费下一个元素
  - `leftover`: 将一个元素放回输入流
  - `yield`: 在输出流中生成一个元素

#### Parser

- **可用位置**: `attoparsec` 包
- **描述**: 将字符列表与预定义模式进行匹配
- **操作**: `Parser` 通常通过其 `Applicative` 接口使用

#### PersistStore

- **可用位置**: `SqlPersistT`（persistent 包）
- **描述**: 通过键值获取并管理数据库中的记录
- **操作**:
  - `get`: 获取指定键的记录
  - `insert`: 在数据库中创建新记录
  - `repsert`: 用新信息替换已有记录，若键不存在则创建新记录
  - `delete`: 删除指定键的记录

#### PersistUnique

- **可用位置**:（persistent 包）
- **描述**: 通过唯一约束获取并管理数据库中的记录
- **操作**:
  - `getBy`: 通过指定唯一约束获取记录
  - `insertUnique`: 插入时检查唯一性约束
  - `deleteBy`: 删除满足指定约束的记录

#### PersistQuery

- **可用位置**:（persistent 包）
- **描述**: 通过查询获取并管理数据库中的记录
- **操作**:
  - `selectSource`、`selectList`: 获取满足给定条件集的记录
  - `update`: 修改指定记录的信息
  - `updateWhere`: 修改查询结果中的所有记录
  - `deleteWhere`: 删除查询结果中的所有记录

#### MonadCont

- **可用位置**: `ContT`（mtl 包）
- **描述**: 可中断并恢复的计算
- **操作**:
  - `callCC`: 使用当前续延调用一个函数

#### MonadFree

- **可用位置**: `FreeT f`（free 包）
- **描述**: 函子上的自由单子

#### MonadTrans

- **可用位置**: 所有单子变换器（mtl 包）
- **描述**: 所有单子变换器实例化的类型类
- **操作**:
  - `lift`: 将计算向上移动一层单子栈

---

#### 受限单子类

回顾上表，你可能会注意到某些单子提供的操作集合非常有限——例如，`ReaderT` 仅提供获取单个值的能力——而其他单子则打开了通往多种不同效果的大门；试想 `IO` 或 `persistent` 包中的单子。后一种情况与 Haskell 中“类型应描述函数行为”的哲学相悖：如果你的签名中出现了 `IO`，那么其行为实际上无法被明确描述。在此，我将介绍一个小型模式，用于在保持良好性能的同时限制操作。

要理解这一模式，我们需要回顾之前介绍的单子类。

在第七章[7](https://doi.org/10.1007/978-1-4842-8581-7_7)中，情况有所不同：我们刚刚引入了单子变换器，并希望为任何包含给定层的栈提供一个通用接口，无论该层位于何处。也就是说，我们希望在任何包含`ReaderT`变换器的栈中继续使用`ask`函数。

现在设想我们想在一个函数中使用文件操作。如果在签名中加入`IO`单子，我们也能执行网络操作或创建线程。更糟糕的是，如果我们想编写一个组合子——一个将另一个函数作为参数的函数——并且在其中允许`IO`，我们永远无法确定该函数会做什么。这正是将`IO`所允许的操作集限制为文件系统子集的绝佳场景。

解决方案是引入一个新的*单子类*，只包含所需的操作集。在这种情况下，我们将其命名为`MonadFS`，以遵循`mtl`包的命名约定：

```haskell
```

class `Monad m => MonadFS m where`

  `readFile :: FilePath -> m ByteString`

  `writeFile :: FilePath -> ByteString -> m ()`

现在，通过要求一个`MonadFS`约束，你可以保证一个函数只使用这些操作，而不使用`IO`中的任何操作。例如：

```haskell
copyFile :: MonadFS m => FilePath -> FilePath -> m ()
copyFile inFile outFile = do
  contents <- readFile inFile
  writeFile outFile contents
```

能够非常精确地指定`copyFile`的需求固然很好，但如果无法执行代码则毫无用处。诀窍在于为你想要限制的单子创建受限单子类的实例。在这种情况下，这归结为为`IO`创建一个`MonadFS`实例：

```haskell
instance MonadFS IO where ...
```

结果是，现在你可以在任何期望使用`IO`函数的地方使用`copyFile`。此外，这种抽象的代价几乎可以忽略不计，因为当`copyFile`这样的函数与单一类型类一起使用时，GHC 会对其进行特化。

### 打造自己的单子

单子在 Haskell 代码中无处不在。特殊的`do`表示为排序和组合动作提供了方便的语法，并且有许多库和函数在单子代码上操作。因此，编写一个单子似乎是为你的动作开发领域特定语言的明显选择。

在 Hackage 上，有几个包简化了这些单子的创建，例如`operational`或`free`。本节将重点介绍后者。无论如何，所有这些包都涵盖了类似的抽象，也就是"动作序列"：每个单子值都是原始操作的列表。要创建完整的单子，你需要提供两组数据：

1.  你可能采用的原始操作以及单子的构建块
2.  每个操作如何影响相关上下文，以及向列表中下一个计算提供哪个值

作为一个贯穿示例，让我们考虑一个小型 DSL，它允许你管理一个客户端数据库。基本操作包括添加新客户端、通过其标识符查询客户端以及替换客户端的相关信息。所以，在某种意义上，它是`Persistent`的受限版本。用于定义`Clients`的数据类型如下：

```haskell
newtype ClientId = ClientId Integer deriving Show
data Client = Client { clientName :: String } deriving Show
```

当使用`free`包时，每个操作都被编码为常规数据类型中的一个构造子。这被称为单子的*语法*。对于每个操作，你首先需要编写该操作的参数。例如，在数据库中写入一个新客户端需要将该客户端作为参数。然后，你需要定义操作的结果如何传递到计算的下一步。这通过要求一个从结果类型到未知数据类型的函数来实现，该数据类型将引用一个计算列表。在新客户端的例子中，结果是一个`ClientId`，它必须被传递到下一个计算`r`中。所有操作的代码如下：

```haskell
data AdminOp r = GetClient ClientId (Client -> r)
               | SaveClient ClientId Client r
               | NewClient Client (ClientId -> r)
```

注意，`SaveClient`操作不返回任何值，因此下一个操作不接收任何参数。因此，你只需要在数据构造子中指定`r`。

`free`包要求每个操作数据类型都遵循此模式，并且该类型是`Functor`的实例。好消息是，你可以再次使用 GHC 中的`deriving`功能来自动生成这样的实例。现在它如下所示：

```haskell
{-# LANGUAGE DeriveFunctor #-}
data AdminOp r = ...
  deriving Functor
```

你的单子现在将是该`Functor`上的*自由单子*。你可以每次都引用由你的操作参数化的`Free`类型，但通常你可以定义一个类型别名，如下所示：

```haskell
import Control.Monad.Free
type Admin = Free AdminOp
```

尽管如此，你仍然不能直接在`do`块中使用你的数据类型。你首先需要将你的操作提升到自由单子。为此，你应该使用`Control.Monad.Free`中的`liftF`函数。剩下的唯一问题是每个操作中最后一个参数应该提供什么。作为经验法则，如果下一个操作列表需要被提供参数，你应该提供`id`；否则提供`()`。在这种情况下，这意味着：

```haskell
getClient :: ClientId -> Admin Client
getClient i = liftF $ GetClient i id

saveClient :: ClientId -> Client -> Admin ()
saveClient i c = liftF $ SaveClient i c ()

newClient :: Client -> Admin ClientId
newClient c = liftF $ NewClient c id
```

最后，你拥有了一个单子！它甚至可以在`do`表示法中使用。

```haskell
import Data.Char
exampleAdmin :: String -> Admin String
exampleAdmin s = do
  i <- newClient $ Client s
  n <- fmap clientName $ getClient i
  return $ map toUpper n
```

然而，`exampleAdmin`本身不会有任何效果。至此，这仅仅是对应该发生的计算的描述。`free`包使用两个构造子来表示操作列表：一个操作后跟其他操作列表使用`Free`，而计算的结束使用`Pure`标记。这意味着前面的示例等价于编写如下内容：

```haskell
Free (NewClient (Client s) (\i ->
  Free (fmap clientName (GetClient i (\n ->
    Pure $ map toUpper n))))
```

最后一步是为每个操作提供一种*解释*。以下示例将这些操作解释为在标识符和客户端的关联列表上工作。如你所见，该接口类似于其他单子上的`run`函数。

```haskell
import Data.List
runAdmin :: Admin a -> ([(Integer, Client)], a)
runAdmin m = runAdmin' m []
  where
    runAdmin' (Free (GetClient (ClientId i) n)) l =
      let Just c = lookup i l in runAdmin' (n c) l
    runAdmin' (Free (SaveClient (ClientId i) c n)) l =
      let l' = deleteBy (\(j, _) (k, _) -> j == k) (i, c) l
      in runAdmin' n $ (i, c) : l'
    runAdmin' (Free (NewClient c n)) [] =
      runAdmin' (n $ ClientId 1) [(1, c)]
    runAdmin' (Free (NewClient c n)) l =
      let (i', _) = maximumBy (\(j, _) (k, _) -> compare j k) l
      in runAdmin' (n $ ClientId (i' + 1)) $ (i' + 1, c) : l
    runAdmin' (Pure c) l = (l, c)
```

在这种情况下，此解释可用于测试目的，而另一种解释则将提供对数据库的真实访问。你可以检验你的单子确实可以在解释器上工作。

```
*Chapter16.FreeMonads> runAdmin $ exampleAdmin "Alejandro"
([(1,Client {clientName = "Alejandro"})], "ALEJANDRO")
```

# `free` 包与单子

`free` 包为自定义单子提供了更多功能。例如，你可以通过使用 `FreeT` 替代 `Free` 来创建单子转换器，而非普通单子。如果你的应用程序将围绕自定义单子构建，阅读 `Control.Monad.Free.Church` 模块的文档会很有帮助，该模块能长期提升性能。最后，`free` 不仅提供了自由单子，还提供了自由 `Applicatives`、`Alternatives` 和 `MonadPlus`。

## 本章小结

本章中，你鸟瞰了使用 Haskell 和函数式模式进行设计的方法。

- 我向你介绍了 Haskell Platform 和 Hackage 提供的众多文档、测试、性能分析和项目管理工具。
- 我讨论了函数式设计与更传统的面向对象模式之间的关系。有些模式被保留，另一些则改变了实现方式，还有一些已不再需要。
- 我解释了一些与单子相关的特定设计模式。你可以在表 16-1 中找到有用的单子类摘要。此外，你还学习了如何使用类型类来约束单子，以及如何自定义单子。

# 第 17 章：展望未来

祝贺你走到这一步。至此，你已经学习了 Haskell 在语言和库方面提供的众多特性。函子、单子和 GADT 这些概念对你来说应该不再陌生。你还了解了如何在 Haskell 中设计大型应用程序，以及如何管理数据库和 Web 应用程序。

最重要的是，你已经看到强类型系统如何鼓励以更系统化的方式编写软件，并有助于减少编码和维护所花费的时间。

与其他语言一样，一本书不可能涵盖 Haskell 的每一种用法。Hackage 和 Stackage 提供了海量已打包好的功能，应该是你探索广阔 Haskell 库世界的入口。本书仅仅触及了并行和并发代码库或 Web 框架的皮毛，仅举两个你可以深化知识的领域为例。

Haskell 语言在其编译器中还内置了更多令人惊喜的特性。在上一章中，我提到了数据类型泛型编程，它与类型级编程一起，可以进一步减少验证所需的样板代码，同时提高安全性。元编程工具 Template Haskell 在本书中被广泛使用，但如何创建自己的 quasiquoter 已超出本书范围。另一个可能出现新技术的领域是种类级编程。

最后，我希望这本书不会终止你的 Haskell 和函数式编程之旅，而是鼓励你将其用于日常或业余项目，并查阅许多可用的在线资源。感谢阅读！

## 项目

在上一章中，我讨论了 Haskell 中的应用程序和库设计。在本节中，我将描述一些项目，以便将那些建议付诸实践，同时指出你可能需要考虑的设计事项。从这些考虑中，你可以推断出适用于你自己设计的模式。

© Alejandro Serrano Mena 2022  
A. Serrano Mena, *Practical Haskell*, [`doi.org/10.1007/978-1-4842-8581-7_17`](https://doi.org/10.1007/978-1-4842-8581-7_17#DOI)

此外，你可以将这些项目视为额外的、更全面的练习，以练习你的 Haskell 技能。在每一个案例中，解决方案都比本书其他部分建议的任务更具开放性。对所有案例的一个提示是：搜索 Hackage 或 Stackage 中可能有助于解决当前问题的库。

### 数据挖掘库

本书的第 2 部分致力于开发两种数据挖掘算法：用于聚类的 K-means 和用于关联规则学习的 Apriori。这个第一个项目需要将你已经拥有的代码转变为一个功能完备的数据挖掘库，并为每个问题支持不同的算法。

即使你只考虑一个问题，比如聚类，研究解决该任务的每个算法的*共性*也是很有意思的。例如，数据可能来自不同的来源（列表、conduit 源、数据库查询），但你应为所有这些来源提供一个通用接口，以使算法独立于该选择。在 Haskell 中，这种抽象级别是通过*类型类*实现的。在这里，你可以创建一个 `ClusteringDataSource` 类。

一个好的库不仅包括数据类型、函数和类型类，还应探索用户应信赖的法则和属性。对于数据类型，考虑给定类型是否是 Haskell Platform 中常见抽象的一个实例会很有帮助。以下是一些例子：

- 许多数据类型的组合方式允许你从另外两个值生成一个新值。`Monoid` 类型类处理这种情况。让你的类型成为幺半群可以引导你思考一个中性元素在你的情况下是否有用。
- 其他类型更符合容器类的直觉。在这些情况下，尝试实例化 `Functor`、`Foldable` 和 `Traversable` 类型类。
- 那些包含某种计算上下文，或以某种方式描述一组待执行操作的数据类型，非常适合 `Applicative` 和 `Monad` 抽象。此外，如果你的类型允许选择，`Alternative` 和 `MonadPlus` 可能会有所帮助。

图 17-1 展示了这些类型类中的大部分及其父子关系。在名义上，`Alternative` 不是 `MonadPlus` 的超类（它没有出现在 `MonadPlus` 的声明中），但这更多是历史遗留问题，而不是 `base` 库中明确的设计选择。

***图 17-1。** Haskell Platform 中的重要类型类*

在编写这些已知抽象的实例时，即使编译器不会检查这些规则，你也应遵守它们附带的规则。例如，你的库的用户如果发现一个 `Functor` 实例不满足 `fmap id = id` 会感到惊讶。一般准则是*无惊喜规则*，有时也称为*最小惊讶原则*：让你的库做用户期望的事情，否则应突出记录该行为。为了确保规则始终保持正确，你可以使用形式化验证或 QuickCheck。

你还需要考虑的一个额外因素是性能。请注意，你之前关于代码优化的想法在 Haskell 中可能不适用，因为 Haskell 代码是惰性求值的。我已经讨论过 GHC 性能分析器和 `Criterion` 包，它们在发现性能缺陷和查找原因方面非常有价值。如果你对 Haskell 代码的复杂度分析感兴趣，你应该阅读 Chris Okasaki 所著的 *Purely Functional Data Structures*（剑桥大学出版社，1999 年）。

### 将应用程序编写为库

将你的应用程序视作一个核心库，然后由前端应用程序使用，这可以极大地有益于你的软件设计。Cabal 通过允许为库部分设置一个节并在可执行文件中引用它来体现这一策略。

给出这个建议的原因如下：意识到其他开发者可能会使用你的代码，通常会在提炼将要公开的抽象时更加小心。此外，这样做可以更容易地重构和重用项目的核心部分，而不是将它们与特定于交互的代码纠缠在一起。

### 商店网络客户端

在商店内部网络中，你需要创建一个可供工作人员使用的服务器和客户端。这类应用会用到多种功能：保持内部状态一致性、通过网络通信、记录问题场景日志等。正如你在第 7 章所见，这类功能是单子栈的绝佳应用场景，它能将不同组件所需的功能整合在一起。在这种情况下，单子变换器的一个可行选择如下：

- 使用 `IO` 和 `ConduitM` 管理网络连接，或者若你偏好 actor 模型，也可使用 `Process`。
- 通过 Persistent 后端使用 `SqlPersistT` 进行数据库访问。
- `STM` 可用于保持内部状态在并发修改下的一致性。若遵循 actor 模型，则更简单的 `StateT` 变换器即可维持状态。
- `ReaderT` 可追踪不同的配置选项，例如通信端口或数据库连接参数。
- 日志功能可通过 `WriterT` 实现。

不过，你不应该简单地创建一个庞大的单子栈并在各处传递。如前所述，应尽可能保持代码的多态性。如果你针对 `MonadReader` 编程，而非使用 `ReaderT r (SqlPersistT IO)`，那么在应用开发过程中，你就可以随时扩展或缩减单子栈。在应用开发过程中决定添加新层的情况并不少见。一个用于查询数据库并记录信息的函数，其签名应如下所示：

```
getClientInformation :: (PersistQuery m, MonadWriter String m) => ClientId -> m [Client]
```

而非下面这个更具体的版本：

```
getClientInformation :: ClientId -> WriterT String (SqlPersistM [Client])
```

针对单子类进行开发也有助于分离应用中的不同关注点。从这个意义上说，单子类类似于面向切面编程，你可以分别定义处理不同功能的各模块，然后将它们组合在一起。通过实现某个函数所需的单子类列表，签名精确地定义了上下文所需的功能。通过单子栈给出具体实现，则相当于选择了具体的实现方式。

## 管理界面与俄罗斯方块

商店的管理界面是一种管理系统内产品和库存、以及修改或拒绝客户购买请求的方式。而俄罗斯方块则是时间旅行者（Time Travelers）在时间机器施展魔法时用来娱乐的完美游戏。这两个应用的共同点在于，你能执行的操作集是受限的。在管理界面中，你只能根据安全级别访问特定功能；在俄罗斯方块中，你只能向三个方向移动当前方块或旋转它。

在本书的不同章节中，我讨论过领域特定语言（DSL）如何帮助你约束数据类型可表示的值。在那个场景下，目的是限制应用能够表达和处理的数据。但你可以遵循同样的思路，为应用能够执行的操作创建一种领域特定语言。这种模式有几个例子：`Esqueleto` 体现了一种用于表达数据库查询的类 SQL 语言；`attoparsec` 拥有基于 `Applicative` 接口的语言来描述解析器；`Spock` 则使用自己的 DSL 来指定 Web 应用中的路由。DSL 方法有两个主要优势：

1.  它能限制你在特定上下文中的操作。一个使用 `IO` 类型（可能产生不受限制的副作用）的签名，与一个只允许网络和数据库连接的特定应用单子，是完全不同的。类型系统可用于确保更多的不变性。

2. 如果你为你的操作使用深层嵌入，就可以为同一个 DSL 提供多种解释。这在测试中非常有用。例如，如果你的 DSL 用于网络通信，你可以提供一种在两对等体之间模拟网络对话的解释。

# 第 17 章 更远的目光

在 Haskell 库和应用程序中，你可以找到实现领域特定语言操作的两种不同方式。你在本书中已见过这两种方式的例子。

1. 一种可能性是开发一个`组合子库`。在这种情况下，你指定一组基本构造和一系列对这些基本块进行组合的函数。这是 `attoparsec` 库在构建解析器时所采用的方法。

2. 另一种选择是如前一章所述，`自建一个单子（monad）`。围绕一个单子构建应用程序的成功例子是 `XMonad`，一个用 Haskell 编写的窗口管理器；但你也可以在 `Spock` 中找到这种模式，它定义了 `ActionT` 单子变换器，以及在 `Esqueleto` 中，查询被表示为 `SqlQuery` 单子的值。

一个重要考量是，你是否需要在执行计算之前检查其结构。例如，你可能希望对单子代码进行优化。在这种情况下，与组合子库相比，以自由单子或操作单子的形式自建单子，通常能给你更多实现该工作的手段。

## 其他 Haskell 资源

Haskell 在互联网上拥有活跃的社区，庞大的软件包数据库以及论坛和邮件列表中的活跃程度都证明了这一点。你可以寻找更多信息的场所包括：

- Haskell 的主页，位于 [www.haskell.org](http://www.haskell.org)，包含指向许多教程和资源的链接。它是以维基形式构建的，其用户总是会添加对于 Haskell 开发者而言可能有趣的新信息。

- *The Monad.Reader* 曾是一本定期发行的杂志，刊登对开发者实用或富有启发的文章。不幸的是，自 2015 年后已无新刊，但你仍可在 [themonadreader.wordpress.com](http://themonadreader.wordpress.com) 查看所有已出版的期号。

- 如果你想看优雅且富有启发性的函数式代码示例，你应该查看 Haskell 维基上的“*Functional Pearls*”部分，位于 [wiki.haskell.org/Research_papers/Functional_pearls](http://wiki.haskell.org/Research_papers/Functional_pearls)。

- 为了及时了解 Haskell、GHC 和 Hackage 的最新动态，你可以订阅 Planet Haskell 的 RSS 聚合器，位于 [planet.haskell.org](http://planet.haskell.org)。你会看到相当多的博主在谈论 Haskell。

- 另一种保持更新的方式是 Haskell 的 subreddit，位于 [www.reddit.com/r/haskell/](http://www.reddit.com/r/haskell/)。Reddit 允许你对文章进行评论；许多有趣的讨论就这样开始了。

- Haskell 社区维护着一个名为 Café 的邮件列表，位于 [mail.haskell.org/mailman/listinfo/haskell-cafe](http://mail.haskell.org/mailman/listinfo/haskell-cafe)。这是一个许多关于语言和库的讨论发生的地方。如果你查看存档，你会发现该列表欢迎新手和经验丰富的开发者。如果你有问题，尽管问，你会得到温和的回应。

- 还有一个更专注于初学者的邮件列表，位于 [mail.haskell.org/mailman/listinfo/beginners](http://mail.haskell.org/mailman/listinfo/beginners)。

- 如果你更喜欢直接交流，可以使用 IRC。位于 [irc.freenode.net](http://irc.freenode.net) 的 `#haskell` 频道通常挤满了讨论这门语言的人。

## 其他函数式语言

本书中的大部分概念和思想也适用于许多其他编程语言。最接近的语言家族之一是 ML 家族，包括 OCaml 和 F#（该语言集成到微软的 .NET 框架中，便于与用 C# 编写的软件互操作）。与 Haskell 的主要区别在于使用严格性而非惰性。

来自 Lisp 家族的语言，如 Racket 或 Clojure，也体现了函数式概念。一些语言将函数式概念与其他范式混合。一个有趣的例子是 Scala，它在 Java 平台内将函数式和面向对象编程统一在同一框架下。较新的语言，如 Swift（用于 iOS 平台）和 Kotlin（用于 Java 平台），也体现了许多函数式思想。

在本书中，我多次提到 Haskell 的抽象可以直接应用于其他语言。`monad` 概念是 C# 中 `LINQ` 库、Scala 中的 `for` 表达式以及 F# 中的计算表达式的基础。软件事务内存库已经被移植到许多其他语言中。解析器组合子越来越广泛地用于处理文本数据。正如你所见，从 Haskell 工作中获得的直觉可以在许多其他场景中重用。

### 其他语言中的函数式库

没有多少语言像 Haskell 那样专注于函数式编程。因此，它们的基本库可能缺少你在 Haskell 中视为理所当然的一些类型和函数。

幸运的是，有许多开源库填补了这些空白：

- `Scalaz` 和 `Cats`（[typelevel.org](http://typelevel.org)）是 Scala 中面向函数式和范畴论编程的两个生态系统。两者都定义了幺半群、函子、单子以及许多其他类型类（在 Scala 的术语中称为特质）。
- `Arrow`（[arrow-kt.io](https://arrow-kt.io)）自称是“Kotlin 标准库的函数式伴侣”。`Bow`（[bow-swift.io](https://bow-swift.io)）是一个类似的库，但用于 Swift。

# 附录 A 使用 Haskell 进行时间旅行

既然你已经看到了这里，是时候告诉你一个只有 Haskell 程序员才能知道的秘密了：我们的代码可以时间旅行！要做到这一点，你需要友好地向博士¹借用他的 TARDIS 时间机器。幸运的是，这台机器有一个 Haskell 形式：它可以转化为一个单子。

`Tardis` 单子由 Hackage 中的 `tardis` 包提供。其接口类似于 `State` 单子，但你可以同时处理两种状态：一种沿正常方向从当前执行步骤到未来，另一种则逆向工作。对于这两种状态，你各有一对函数：

- 通过使用 `sendFuture` 更新状态使其向前移动，并可以通过 `getPast` 在执行的其它点获取它。
- 向后传播的状态通过 `sendPast` 更新，并通过 `getFuture` 获取。

在这两种情况下，理解你只能获取每个状态的最后一个版本很重要。例如，如果你调用了两次 `sendFuture`，任何对 `getPast` 的调用都将检索到 `sendFuture` 的第二个版本。

是时候展示这个技巧了。让我们编写一个函数，给定一个数字列表，构建一个新的元组列表，每个元组显示从列表开头到该点的当前和，以及从列表结尾开始的当前和。你可以将结果看作两个在时间上沿相反方向传播的状态：从头开始的和向前传播，从结尾开始的和向后传播。图 A-1 展示了这一过程。

---

¹博士是 BBC 系列剧《神秘博士》中主角的名字，他是一位时间领主，驾驶着他的时间与相对维度空间（TARDIS）机器在时空旅行。

© Alejandro Serrano Mena 2022
A. Serrano Mena, *Practical Haskell*, [`doi.org/10.1007/978-1-4842-8581-7`](https://doi.org/10.1007/978-1-4842-8581-7)

![](img/index-575_1.png)

### 图 A-1：`Tardis` 中的前向与后向状态

对应的 Haskell 代码如下：

```haskell
```

# Haskell 中的 Tardis 单子：时间旅行与状态管理

```haskell
{-# LANGUAGE RecursiveDo #-}

import Control.Monad.Tardis

sumListTardis :: [Int] -> [(Int,Int)]

sumListTardis lst = evalTardis (sumListTardis' lst) (0, 0)

sumListTardis' :: [Int] -> Tardis Int Int [(Int,Int)]

sumListTardis' (x:xs) = do

  sumFw <- getPast

  let newFw = sumFw + x

  sendFuture $ newFw

  rec let newBw = sumBw + x

      sendPast $ newBw

  sumBw <- getFuture

  rest <- sumListTardis' xs

  return $ (newFw, newBw):rest

sumListTardis' [] = return []
```

前向状态的处理很直观。在每一步中，你只需从过去获取先前状态，然后向未来发送一个将当前数字累加到前向状态后的新值。

后向状态则要神秘得多。如你所见，信息被发送到过去，然后再从未来取出。之所以需要这样工作，是因为如果你先发送到过去，然后试图从未来取出，你会尝试获取对 `getPast` 最后一次调用的值，而该值代表的是当前时刻。这不可能实现，因为状态会以一种直接的方式依赖于自身。相反，代码要求创建一个 `rec` 的 do 块，它以 `rec` 关键字开头，允许你引用一个稍后才会出现的值。

## 附录 A：使用 Haskell 进行时间旅行

**注意：** 并非所有单子都支持 `rec` 关键字。要使用它，你正在操作的单子必须是 `MonadFix` 类型类的实例。

你可以对某个列表运行 `Tardis`，并检查一切是否正常：

```haskell
*> sumListTardis [1,2,3,4]

[(1,10),(3,9),(6,7),(10,4)]
```

# 目录

- 资源的并发使用
    - 原子事务
    - 事务回滚
- 生产者-消费者队列
    - 单进程队列
    - 使用 AMQP 的消息队列
    - Haskell 中的 AMQP
- 总结
- 第 9 章：文件处理：IO 与 Conduit
    - 基本输入与输出
    - 随机性
    - 文件操作
        - 读写文件
        - 文件处理
    - 错误处理
        - 纯错误
        - 捕获异常
        - 抛出异常
    - 使用 Conduit 进行流式数据处理
        - 惰性输入/输出存在的问题
        - 介绍 Conduit
        - 通过 Conduit 访问文件
    - 超越文本文件
        - 基础网络编程
        - 二进制序列化
        - 逗号分隔值
    - 总结
- 第 10 章：构建与解析文本
    - 五种文本数据类型
    - 风驰电掣地构建
    - 使用 attoparsec 解析
    - 介绍新类型类
        - Applicative
        - Functor、Applicative 与 Monad
        - Alternative
        - Traversable
    - 不要过度设计：直接用 JSON
    - 总结
- 第 11 章：安全的数据库访问
    - 数据库访问概览
        - 抽象多种数据库管理系统
        - 介绍 Persistent 与 Esqueleto
    - 连接
    - 模式与迁移
        - 描述实体
        - 创建数据库
    - 查询
        - 按标识符或唯一性查询
        - 选择多个实体
        - 使用 Esqueleto 进行 SQL 查询
    - 插入、更新与删除
    - 总结
- 第 12 章：Web 应用程序
    - Haskell Web 生态
        - Web 应用程序
        - 编译为 JavaScript
    - RESTful 结构
    - 使用 WAI 构建后端
        - 简单骨架
        - 展示数据库中的产品
        - 使用表单插入新产品
    - 使用 Elm 构建前端
        - 检索产品
    - 总结
- 第 13 章：用强类型描述优惠
    - 领域特定语言
        - 在 Haskell 中嵌入语言
    - 优惠语言
        - 为表达式语言增加安全性
    - 类型级编程
        - 两种编程风格
        - 表示自然数
    - 函数依赖
        - 使用 FD 对产品分类
        - 使用 FD 的向量
        - 使用 FD 强制执行礼物规则
    - 类型族
        - 使用 TF 的向量
        - 使用 TF 强制执行礼物规则
        - 使用 TF 对产品分类
    - 数据类型提升与单例
        - 对礼物规则的进一步精炼
        - 使用单例进行烹饪
        - 强制执行期限规则
    - 总结
- 第 14 章：通过属性解释优惠
    - 解释与属性文法
        - 一个简单的解释
        - 介绍属性文法
    - 你的第一个属性文法
        - 综合结果
        - 在包中集成 UUAGC
        - 执行属性文法
    - 表达式解释
        - 使用属性文法
        - 预计算某些值
        - 另一种（单子）视角
    - 优惠解释
        - 检查礼物规则
        - 展示 HTML 描述
    - 数据类型编程
        - 任意数据类型的折纸编程
        - 数据类型的泛型编程
    - 总结
- 第 15 章：文档、测试与验证
    - 使用 Haddock 为二叉树编写文档
    - 使用 HUnit 进行单元测试
        - 在 Cabal 中声明测试
        - 编写单元测试
    - 使用 QuickCheck 进行随机测试
        - 测试列表属性
        - 测试二叉树属性
    - 使用 LiquidHaskell 进行形式化验证
        - 描述二叉搜索树
    - 总结
- 第 16 章：应用程序架构设计
    - 工具
        - 项目与依赖管理
        - 代码风格
        - 文档
        - 测试与验证
        - 基准测试
        - 性能分析
        - 覆盖范围
        - 远程监控
    - 设计模式与函数式编程
    - 中级指南
        - 使用高阶组合器
        - 重构
        - 明智地使用类型类
        - 通过类型系统强制不变量
        - 保持（尽可能）纯粹与多态
    - 单子模式
        - 单子总结
        - 限制性单子类
        - 自定义单子
    - 总结
- 第 17 章：更进一步
    - 项目
        - 数据挖掘库
        - 门店网络客户端
        - 管理界面与俄罗斯方块
    - 更多 Haskell 资源
        - 其他函数式语言
- 附录 A
- 索引

```

虽然 `Tardis` 看起来非常奇特，似乎没有实际应用，但在现实生活中，确实存在计算接收自身反馈的情况。最典型的例子是电路，其中输出线缆可能再次连接到输入端口。和前面例子一样，在电路中你需要注意不要创建值对自身的依赖；通常要添加一些延迟，使输入依赖于先前某个时刻的输出。另一个例子是保龄球，其中全中或补中之后的得分取决于后续轮次的得分。2

要是你早知道可以穿越到未来就好了！不必一步步地完成示例和练习，你大可以穿越时空，让你未来的自己把所有的 Haskell 知识传授给你。但惰性求值、类型类以及高阶函数就是如此神秘。现在是时候享受乐趣，探索 Haskell 宇宙的其余部分了！

2 你可以在 Dan Burton 的一篇文章中了解更多关于保龄球和 `Tardis` 的内容，文章地址为 [`unknownparallel.wordpress.com/2012/11/05/bowling-on-a-tardis/`](http://unknownparallel.wordpress.com/2012/11/05/bowling-on-a-tardis/)。

---

## 索引

### A

- 面向切面编程（Aspect-oriented programming），569
- 关联值（Associated values），119, 121, 396
- 抽象层（Abstraction layers），380–381
- 关联规则（Association rules），186, 229, 237, 238, 241, 243, 245, 246, 566
- `ActionT` 单子，570
- 实际整数值（Actual integer value），354
- 特设多态（Ad hoc polymorphism）：
  - 内置类型类（built-in type classes），135–140
  - 声明类和实例（declaring classes and instances），130–135
- 管理界面（Administration interface），569–570
- 聚合（Aggregation），83, 86, 185, 201, 202, 239
- 聚合函数（Aggregation function），85
- 聚合运算符（Aggregation operator），86, 404
- 原子事务（Atomic transactions），270, 283–287
- 代数数据类型（Algebraic data types, `ADTs`），15, 39–43, 61, 66, 78, 80, 321, 420, 449
- `Alternative` 类型类，366–367
- `AMQP`，271：
  - 在 Haskell 中（in Haskell），293–297
  - 消息队列（message queues），291–293
- `amqp-worker`，271, 293, 295–297
- 非形态（Anamorphism），512
- 匿名函数（Anonymous functions），70–73, 106, 212, 258, 546
- `app` 函数，416, 418
- `Applicative` 类型类，211, 361–370, 373, 378
- Apriori 算法，229, 235, 241–246, 277–279：
  - 将值展平为事务（flattening values into transactions），238–240
  - 项与规则（items and rules），238
  - 事务（transactions），237
- 结合二元运算（Associative binary operation），146
- `Attoparsec` 库，343, 353–360, 365, 373, 441, 558, 569, 570
- `attr` 关键字，488, 498
- 属性（Attributes）：
  - 链式（chained），505
  - 执行（executing），492–493
  - 表达式（expression），485
  - 语法系统（grammar system），486
  - 高层模型（higher-level model），484
  - `inh` 和 `syn`，505
  - 集成 `UUAGC`（integrating `UUAGC`），490–492
  - 模块化（modularity），485
  - 合成（synthesizing），488–490

### B

- `Bug`, 5, 46, 521, 532, 540, 547
- `Build-depends`, 108, 172, 528
- 回溯法, 51
- `buildG`, 127–130
- `BangPatterns`, 170
- 构建模块, 205, 416, 512–516
- 基础包, 107, 135, 172, 211, 225, 271
- 基础库, 550, 567
- 基本网络, 335–338
- 基准测试, 547
- 最优支持选项, 527
- `BetterOf` 构造器, 507
- 双向模式, 81
- 二元函数, 83, 151
- 二元运算, 83, 84, 146, 332
- 二进制序列化, 301, 334, 337–339
- 二叉树:
  - 数据类型, 522
  - 文档, 523
  - 单子缓存, 145–148
  - 多态, 143–145
  - 属性测试, 534–537
  - 搜索树, 541–542
  - 简单树, 141–142
  - 树函数, 522
- `BinaryTree` 类型, 523, 538
- 绑定, 37, 43, 45, 56, 57, 64, 264
- 黑洞匹配, 47
- `blaze-html` 库, 504
- `blaze-html` 包, 419, 420
- 布尔条件, 50, 51, 536, 554
- 布尔属性, 530
- 布尔值, 22, 23, 317, 446, 513
- 布尔值, 22, 42, 52, 72, 89, 124, 390, 423, 446
- 有界大小, 290
- 广度优先遍历, 125, 126
- `Browser.sandbox`, 430, 434
- 缓冲, 302, 303
- 构建包:
  - 使用 `Cabal`, 111–112
  - 使用 `Stack`, 113–116
- 构建时依赖, 491
- 内置命令, 432
- 内置复制规则, 503
- 内置函数, 64, 159
- 内置类型类, 135–140
- `ByteString`, 333, 338, 344, 346, 350–352, 376, 415

### C

- `Cabal`, 31, 107, 490, 527–528, 546;
  - 构建包, 111–112
  - 项目创建, 25–27
- `Cabal` 构建工具, 8, 173
- `cabal haddock`, 522, 525
- `cabal.project` 文件, 112
- `cabal update` 命令, 111
- `canWeSend`, 393, 394
- 破坏性折叠, 510, 511
- 范畴论, 211
- 质心, 189, 191–193, 201, 206, 218, 223
- 链式插入, 119
- `char` 函数, 357
- 字符, 15–17, 19, 95, 179, 343
- 类声明, 456–458, 460, 468
- `ClientAge`, 398, 402
- `ClientFirstName`, 388
- 客户端标识符, 404
- 客户端值, 372, 391
- `ClientId`, 388, 389, 396, 562
- 客户端信息, 275, 402
- `clientName`, 43, 44, 47
- 类 C 语法, 398
- `Clojure`, 3, 86, 571
- 簇分配阶段, 191, 201
- 聚类, 185, 186, 566
- 代码, 5, 34, 81, 162, 231, 287, 358, 402, 419
- 代码生成, 387
- 代码复用:
  - 函数作为参数, 67–76
  - Haskell 折纸, 101–106
  - 列表, 82–101
  - 模块, 76–82
  - 参数多态, 64–67
- 代码风格, 546
- 代码模板, 549, 551
- 组合子, 76, 119, 185, 198, 204, 323, 343, 355, 477, 530;
  - 剖析组合子, 209–211
  - 库, 570
  - 用于状态, 205–209
- 组合单子:
  - 算法, 259
  - 单子类, 264–267
  - 单子变换器, 260–264
  - 单子下的值, 251–254
- 命令行参数, 296, 315
- 命令行程序, 116
- 逗号分隔列表, 49
- 逗号分隔值 (CSV), 339–340
- 注释, 34, 54, 522
- 共性, 19, 107, 148, 566
- `Common Lisp`, 9, 86
- 常用单子, 263
- 通信, 5, 271, 291–293, 568
- 社区维护的仓库, 31
- `companyName` 函数, 44, 45, 316, 318
- 比较运算符, 109, 130, 447
- 编译, 6, 28, 114, 412–413
- 编译器, 4, 7, 31, 53, 94, 269, 457, 465, 473, 546
- 编译错误, 30–31
- 推导式, 96–101, 243, 255–258, 553
- 计算上下文, 150
- 计算, 252, 269, 271–273, 275, 285, 286, 297, 502, 549, 562
- 拼接函数, 34
- `concatMap`, 125, 277
- 概念工具, 443
- 并发, 269–271, 280, 281, 288, 550
- 并发编程, 269–271, 280–282
- 条件表达式, 444, 493, 501
- `conduitDecode`, 339
- `conduitEncode`, 339, 340
- `Conduits`:
  - 访问文件, 332–334
  - 连接/融合操作符, 329
  - 解释器, 329, 331
  - 惰性输入/输出, 326–328
  - 单子变换器, 331
  - 包, 334
  - 公共接口, 328
  - 流, 330
  - `unfold` 函数, 329
  - 获胜客户端, 328
  - 写入文件, 328
- 连接:
  - 参数, 385
  - `persistent` 包, 382
  - 单连接, 382
  - 执行连接的软件, 382
- `ConnOptions` 值, 80
- 常量, 46, 219
- 约束, 266, 390
- 构造器, 39, 43, 48, 55, 56, 74, 79–82, 170, 248, 371, 389, 439, 453, 461, 462, 480, 492, 495, 497, 498, 501

### D

- 数据库: 产品信息, 417–422
- 数据库访问全景
  - 与视图，79–82
  - 抽象化，380–381
  - 消费者，136, 289, 291, 292
  - 分组，379
  - 类似容器的直觉，566
  - `Database.Esqueleto`，402
- 与容器相关的类型类
  - 数据库管理系统
  - `Foldables`，151–152
  - （DBMS），379
  - `Functors`，148–150
  - 访问，379–382
  - `Containers`，107, 179
  - 数据库访问全景，379–382
  - 图，127–130
  - 映射，117–122
  - 数据库系统，202, 285
  - 集合，122–124
  - 数据库事务，316
  - 专用数据类型，117
- `Data.ByteString.Lazy`，346
  - 树，124–127
- `Data.Conduit.List`，329
- `Continue-if-not-null 运算符`，553
- `Data` 构造器，118
- `Control.Applicative`
  - 模块，355, 357
  - 数据流图，275
- `Control.Concurrent`
  - 数据流并行，275–277
  - 模块，271, 281
  - 数据流编程，275, 279
- `Control.Exception` 模块，320, 321,
  - `Data.Graph` 模块，247
  - 324, 325
  - `DataKinds` 扩展，472, 474
- `Control.Monad` 特性，236
  - `Data.List` 模块，82, 87
- `Control.Monad.Free`，562
  - `Data.Map` 模块，117
  - 转换，345
  - 数据挖掘，229, 390
  - `copyFile`，560
  - 算法，185, 186
  - 复制规则，498, 503
  - 透镜（lenses），193–202
  - 成本中心，172, 174, 175
  - 函式库，566–568
  - 计数函数，399
  - K-means 实现，186
  - 计数器属性，505
  - 数据模型
  - `countGovOrgs`，331
  - 字符，16–17
  - 覆盖率，548
  - 使用 Cabal 创建项目，25–27
  - `createDirectory`，314
  - 使用 Stack 创建项目，27–29
  - Criterion 工具，547
  - 列表，20–25
  - 柯里化版本，75, 76
  - 数字，17–19
  - 循环结构，165
  - 字符串，19
- 索引
  - `Data.Serialize` 模块，337
  - 依赖类型，7, 450, 451
  - `Data.Set`，96, 122, 130
  - 深度优先遍历，125
  - `Data.Text.Encoding`，346
  - `DeriveFunctor`，152
  - `Data.Text.Lazy.Encoding` 模块，346
  - `DeriveGeneric` 扩展，338, 376
  - `Data.Text.Read` 模块，418
  - `derivePersistField`，391
  - 数据类型泛型编程，
  - `describeOffer` 函数，505
  - 483, 512–516
  - 设计模式，80, 549–551, 553
  - 数据类型提升
  - 二分法，317
  - 期限规则，476–483
  - `Digestive-functors`，409, 410, 422, 423,
  - 礼物规则，472–474
  - 427, 441
  - 单例，474–475
  - 维度，290
  - 类型级编程，472
  - 分布式编程，269–271
  - 数据类型，552
  - 发布，4, 269–271
  - ADT，39
  - 文档，547
  - 二叉树，522–526
  - 注释，522
  - 客户端，39
  - 数据类型与函数，521
  - 构造器，40
  - 随机化测试，521
  - 函数式语言，39
  - 领域特定语言（DSL），439,
  - 泛型编程，512–516
  - 561, 569
  - 同构类型，38
  - 优势，440
  - 嵌套调用，39
  - 与约束，446
  - 折纸编程，509–512
  - CSS，440
  - 模式匹配，43–54
  - 在 Haskell 中嵌入语言，
  - 打印函数，40
  - 440–443
  - 重构，41–42
  - SQL，439
  - 文本，343–348
  - `do 表示法`，211–215, 224, 231, 255, 256,
  - `Decimal` 组合子，351
  - 303, 561, 563
  - 深层嵌入，442, 443, 483
  - `Doxygen`，522
  - 默认比较，89, 91, 94, 135
  - `duplicateOdds`，96
  - 默认定义，135, 138, 151, 361
  - 期限规则，446, 476–483, 503
  - 默认等价关系，135
  - 默认值，39, 58–60, 80
  - `delete` 函数，120, 407
  - 实例化便捷性，136
  - `deleteWhere`，407, 559
  - Elm 架构，428, 429, 431, 432
  - 删除操作，404–408
  - Elm 生态系统
  - 依赖项，108–110, 115, 194, 386,
  - 组件，429
  - 411, 454
  - 强大的语言，406
  - 索引
  - 检索产品，432–436
  - Elm 生态系统 (*续*)
  - SQL 查询，400–404
  - 源文件，427
  - 欧氏距离度量，188
  - `src` 文件夹，429
  - 求值，105, 155，*另请参阅* 惰性求值
  - 文本框，431
  - 在 Haskell 中，161–166
  - `update` 函数，430
  - 策略，166
  - 变量，428
  - `exampleAdmin`，563
  - `view` 函数，430
  - 异常过滤器，322
  - `elm reactor`，427, 428
  - 异常机制，319–324
  - 嵌入式 DSL，441, 442
  - 可执行文件，172
  - 在 Haskell 中嵌入语言，440–443
  - 执行，492–493
  - `EmptyDataDecls` 扩展，449
  - 解析器的执行，354
  - 空数据类型，449
  - 导出列表，525
  - 空列表，24
  - 暴露模块，30
  - 编码，314, 460
  - `Expr` 数据类型，444, 446, 448, 496, 498
  - 强制执行礼物规则
  - 表达式语言，446–450
  - 使用类型族，465–466
  - 表达式，5, 75, 96
  - 实体，386–391, 401
  - 外部 DSL，441
  - 正交轴，397
  - 额外依赖项，115
  - 查询，397–400
  - `Entity` 构造器，397
  - `Eq` 类型类，495
  - 等式约束，470
  - 失败，233–237
  - 等式推理，101, 233

### F

- `Fibonacci` 数列, 50, 158–160
- `Equivalence`（等价关系）, 103
- `Fieldless` 构造器, 514
- `Equivalents`（等价物）, 214
- `FilePath`（文件路径）, 311, 315
- 错误处理
  - `Files`（文件）
    - 捕获异常, 319–324
    - 处理方式, 313–315
    - 在 IO 上下文中的处理, 315
    - 读取与写入, 310–313
    - 纯错误处理, 316–319
    - `filter` 函数, 72, 87
    - 抛出异常, 324–326
- `filterM`, 254
- `Error` 映射, 340
- `findTwoFactors`, 274
- `Error` 消息, 456
- `findWithDefault`, 119
- `Errors` 包, 318
- 一阶 Haskell
- `Esqueleto`, 381–382
- `delete` 函数, 407
- `Flattening` 值, 238–240
- `grouping`（分组）, 403
- `Float` 值, 447
- `InnerJoin` 构造器, 403
- `Floating-point` 值, 18, 84, 147
- `Foldables`（可折叠类型）, 151–152, 550
  - 示例, 33–36
  - `foldMap`, 151
  - 高阶函数, 68–70
  - `foldr`, 167
  - 部分应用, 73–77
- `Folds`（折叠操作）, 82–87, 101
  - 返回列表, 230
  - `Force` 求值, 168
  - 返回多个值, 36–38
  - `forkDelay` 函数, 282
  - `Form` 类型, 423
- `Functors`（函子）, 148–150, 356, 363–366, 550, 562
- 形式化验证
  - 注解, 539
  - 二叉搜索树, 541
  - `BinaryTree` 类型, 538
  - 缺陷, 540
  - 错误消息, 540
  - `Gen` 实例, 535
  - 保证, 537
  - `Gender` 数据类型, 42, 391
  - `LiquidHaskell`, 538
  - `treeSize`, 539
  - 类型系统, 537
- `generateNextLk` 函数, 245, 278
- `Forms`（表单）, 422–427
- `Fractional` 类型类, 12
- `Free` 单子, 562
- `Frequent` 集合, 243
- `FromJSON` 类型, 374
- `fromList` 函数, 122
- `Functional` 依赖（FDs）, 439, 451
  - 表示规则, 461–463
  - 产品类别, 454–458
  - `GHC.Generics` 模块, 512, 514
  - 类型类声明, 458
  - `GHCi`, 10–12, 16, 21, 194, 248, 347, 355, 478
  - 向量, 458–461
- `Functional` 语言, 3, 21, 39, 63, 381, 492, 571
- `Functional` Pearls, 571
- `Functional` 编程, 4–6, 95, 545, 549–551
- 函数声明
  - 32, 48, 71, 213
- `Functions`（函数）, 4–6, 64, 170, 243
  - 匿名函数, 70–72
  - 创建, 32–33
- `FVal` 构造器, 444, 446

### G

- `Gen` 实例, 535
- `Gender` 数据类型, 42, 391
- `Generalized` 代数数据类型（GADTs）, 439, 447, 448
- `generateNextLk` 函数, 245, 278
- `Generic` 编程, 512–516
- `GetAll` 类型类, 516
- `getBy` 函数, 396
- `getDirectoryContents`, 314
- `getForm`, 425, 426
- `getLine`, 281
- `GHC` 编译器, 179, 412
- `GHC` 开发者, 347
- `GHC.Generics` 模块, 512, 514
- `GHCi`, 10–12, 16, 21, 194, 248, 347, 355, 478
- `GHCJS`, 412
- `GHCUp`, 3, 9, 10
- `Glasgow` Haskell 编译器（GHC）, 3, 7–12, 14, 15, 17, 21, 27, 53, 54, 57, 65, 71, 79, 88, 99, 100, 108, 113, 114, 146, 152, 155, 156, 170, 172–177, 179, 188, 197, 274, 344, 370, 383, 395, 412, 452, 467, 470, 472, 490, 494, 499, 512, 513, 548, 561, 562, 567
- `Global` 随机数生成器, 309
- `Grammars`（文法）, 属性, 484 (*另见* 属性)
- `Graph`（图）, 7, 117, 127–130, 176, 247, 248, 259, 275
- `graphFromEdges`, 127, 130
- `Graphical` 输出, 175–177
- 列表的`Graphical` 表示, 22
- `Graph` 路径, 247–248
- `groupBy` 函数, 92, 93, 403–404
- 分组与并行推导, 257
- `guard` 函数, 244, 247, 256
- `Guards`（守卫）, 50–53, 61, 98, 235, 256

### H

- `Hackage`, 8, 31, 107, 110, 111, 410, 471, 486, 522, 527, 546
- `Haddock` 工具, 521–526, 547
- `hamlet` 函数, 420
- `Handling` 文件, 313–315
- `Happstack`, 411
- `Haste`, 412
- `Hard-coding`（硬编码）, 312
- `hClose` 函数, 311
- `Haskell`, 564
  - 基础库, 18
  - 生态系统, 7–8
  - 内嵌语言, 440–443
  - 函数式编程, 4–6
  - `GHCi`, 10–12
  - 历史, 8
  - 同构性, 21
  - 学习, 3
  - 静态类型, 6–7
  - 时光机存储, 13–14
  - 类型, 18
  - 网络存储, 13–14
  - 工作环境, 9–10
- `Haskell` 代码, 34, 51, 389, 488, 567
- `Haskell` 社区, 9, 58, 107, 108, 194, 254, 301, 314, 327, 371, 410, 526, 546, 571
- `Haskell` 编译器, 8, 54, 132, 149, 197, 219, 303, 387, 416, 419
- `Haskell` 数据类型, 153, 380–382, 385–387, 442, 453, 483, 484, 510
- `HaskellDB`, 381
- `Haskell` 函数, 442, 483
- `Haskell` 无限列表, 158
- `Haskell` 语言, 106, 150, 194, 326, 451, 472, 521, 565
- `Haskell` 语言服务器（HLS）, 9
- `Haskell` 库, 570
- `Haskell` 折纸, 101–106
- `Haskell` 平台, 85, 345, 566, 567
- `Haskell` 编程, 155
- `Haskell` 资源, 570–571
- `Haskell` 支持映射, 126
- `Haskell` 语法, 491
- `Haskell` Web 生态系统, 409–413
- `Heap` 分析, 175, 176
- `Helper` 函数, 445
- `Hierarchical` 结构, 77, 530
- `Higher-level` 抽象, 550
- `Higher-order` 组合子, 551
- `Higher-order` 函数, 68–70, 549, 550, 552
- `HLint` 工具, 546
- `Home-baked` 数据类型, 214
- `Hoogle`, 116, 547
- `hscolour`, 525
- `hSetEncoding` 函数, 313
- `HTML` 描述, 503–509
- `HtmlRoot` 值, 504, 505
- `HTTP` 调用, 433, 434
- `HTTP` 状态, 414, 416
- `HUnit`, 521, 527, 528, 531, 547

### I

- `insertUnique`, 404
- `Instance declaration`（实例声明），132、138、220、462、466、467
- `Integer`（整数），89、447
- `Internal DSL`（内部领域特定语言），441
- `Identifier`（标识符），50、388、396–397、504
- `Internal functions`（内部函数），175
- `Identity conversion`（恒等转换），189
- `Internet`（互联网），545、570
- `ihamlet` 函数（ihamlet 函数），421
- `Interpretation`（解释），28–29、563
- `Implementation`（实现），5、49、117、127、134、135、147、206、211、214、349
- `offer`（提供），501 （*另请参阅* Offer interpretations）
- `Incomplete data`（不完整数据），202–205
- `products and prices`（产品和价格），483
- `Induction`（归纳法），101
- `simple language`（简单语言），484
- `Inductive step`（归纳步骤），103
- `Interpretation function`（解释函数），448
- `Infinite number`（无穷数），156–161
- `Interpreter`（解释器），10、12、24、46、303、308
- `Infinite rangs`（无限范围），476
- `Interpreter error`（解释器错误），53
- `Infinite structures`（无限结构）（数），156–161
- `Invariants`（不变性），552
- `Irrefutable pattern`（不可反驳模式），170
- `InfNumbers`（无穷数），85
- `IVars`（IVars），275–277
- `Inh_Expr` 数据类型（Inh_Expr 数据类型），492
- `Inner elements`（内部元素），508
- `InnerJoin` 构造器（InnerJoin 构造器），403
- `In-place update`（原地更新），405
- 输入与输出 (IO)（Input and Output (IO)）：
  - algorithm（算法），302
  - code（代码），306
  - error handling（错误处理），315–326
  - execute action（执行动作），307
  - laziness（惰性），327–329
  - main function（主函数），303
  - monad（单子），305
  - no escape hatch（无逃生出口），303
  - randomness（随机性），307–310
  - streaming data with `conduit`（使用 `conduit` 进行流数据处理），326–334
  - text files（文本文件），334–340
  - working with files（文件操作），310–315
- `inputSubmit`（inputSubmit），424
- `insert` 函数（插入函数），118
- `Insertions`（插入操作），404–408
- `K-means`（K 均值聚类），185、409、566
  - algorithm（算法），185、189、190
  - centroid（质心），189、192
  - clusters（簇），187
  - data set（数据集），191
  - data types（数据类型），188
  - function（函数），190
  - operators（运算符），199
  - initial code（初始代码），192
  - *n*-dimensional space（*n* 维空间），186
  - numeric pairs（数值对），188
  - repetitive code（重复代码），196
  - set function（设置函数），197
  - statistics（统计），193
  - `Traversable` 类型类（Traversable type class），200
  - type variables（类型变量），195
  - type class（类型类），188
  - vectors（向量），188
  - view function（视图函数），197

### J

- `Javadoc`（Javadoc 文档），522
- `JavaScript`（JavaScript），412–413
- `JavaScript-based languages`（基于 JavaScript 的语言），427
- `JSON decoding`（JSON 解码），433
- `JSON format`（JSON 格式），28、370–378

### K

- `KeyMap` 函数（KeyMap functions），372
- `Kleene star`（Kleene 星号），358
- `K-means`（K 均值聚类）（续）：
  - `Lens.Micro.Aeson module`（Lens.Micro.Aeson 模块），373
  - `Lexicographic comparison`（字典序比较），92

### L

- `LambdaCase` 扩展（LambdaCase extension），71
- `Layout`（布局），38
- `Laziness`（惰性），550
  - binary trees（二叉树），539
  - evaluation model（求值模型），155
  - code（代码），539
  - in Haskell code（在 Haskell 代码中），155
  - functions（函数），542
  - memory consumption（内存消耗），179
  - plug-in（插件），538
  - problems（问题），166–169
  - specification（规范），542
  - standard library（标准库），538
- `Lazy evaluation`（惰性求值），6、155
  - annotations（注解），177–180
  - GHC profiling（GHC 性能分析），172–178
  - in Haskell（在 Haskell 中），161–166
  - pattern matching（模式匹配），169–171
- `Lazy input/output`（惰性输入/输出），326–328
- `Leaf marker`（叶子标记），141
- `Lenses`（镜头），217–219
  - `(&)` 运算符（`(&)` operator），198
  - centroids（质心），193、201
  - Client and Person（Client 和 Person），194
  - data declarations（数据声明），196
  - data definition（数据定义），195
  - data structures（数据结构），194
  - data type（数据类型），200
  - `(.)` 运算符（`(.)` operator），197
  - error（错误），193
  - `kMeans`（kMeans），201
  - library（库），194、196、198
  - `microlens`（microlens），199
  - `microlens` 库（microlens library），194
- `LimitTo`（LimitTo），400
- `LiquidHaskell`（LiquidHaskell），521、547
- `List` 单子（List Monad），230–232
- `Lists`（列表），20–25、48–50
  - comprehensions（列表推导式），96–101
  - containing tuples（包含元组），94–96
  - folds（折叠），82–87
  - and predicates（与谓词），87–94
  - testing（测试），533–534
- `loc` 关键字（loc keyword），506
- `Local binding`（局部绑定），37
- `Locks`（锁），550
- `Logic` 单子（Logic monad），248–251
- `Long-circuiting (& and |) operators`（短路 `&` 和 `|` 运算符），22

### M

- `Machine learning`（机器学习），186
- `main` 函数（main function），415
- `map` 函数（map function），4
- `Maps`（映射），117–122
- `Mathematical expressions`（数学表达式），5
- `Mathematical functions`（数学函数），47
- `Max` 类型类（Max type class），462
- `Maybe` 操作（Maybe operation），236
- `Maybe` 值（Maybe value），317、369、402
- 中级指南（Medium-level guidelines）：
  - common and useful classes（常见且有用的类型类），554–560
  - comprehensions（推导式），255–258
  - data mining（数据挖掘），186–202、229
  - design patterns（设计模式），553
  - dissecting the combinators（剖析组合子），209–211
  - `do notation`（do 标记法），211–215
  - failure（失败处理），233–237
  - higher-order combinators（高阶组合子），551
  - invariants（不变性），552
  - refactor（重构），551
  - laws（法则），215–217
  - logging information（日志记录），229
  - logic（逻辑），248–251
  - models nondeterminism（非确定性建模），231
  - mutable references with `ST`（使用 `ST` 的可变引用），224–226
  - new view（新视角），232–233
  - Reader, Writer and RWS（Reader、Writer 和 RWS），219–224
  - restrictive classes（限制性类型类），560–561
  - returning more than one value（返回多个值），230–237
  - search problems（搜索问题），246–251
  - state and lenses（状态与镜头），217–219
  - time machines（时间机器），229
  - transformers（变换器），259
- `Memory exhaustion`（内存耗尽），176
- `Memory representation`（内存表示），178
- `Message broker`（消息代理），271、291
- `Message queues`（消息队列），291–293
- `Metadata`（元数据），513、515
- `Migrations`（迁移），382、385、393 （*另请参阅* Schemas）
- `Mismatches`（不匹配），448
- `Model type`（模型类型），430、431
- `model.currentName`（model.currentName），430
- `Modules`（模块），29–31
  - imports（导入），77–79
  - smart constructors and views（智能构造器与视图），79–82
- `Monad abstractions`（单子抽象），566
- `Monad instance`（单子实例），220
- `MonadSupply`（MonadSupply），553、555
- `Monad classes`（单子类型类），264–267、458
- `Monad transformers`（单子变换器），260–264、568
- `MonadFS`（MonadFS），560
- `MongoDB`（MongoDB），380、382、385、389
- `Monadic code`（单子代码），561
- `Monoid`（幺半群），49、145–148、151、221–224、236、237
- `Monadic view`（单子视图），499–501
- `monad-logger package`（monad-logger 包），383
- `Monoidal cache`（幺半群缓存），145–148
- `Monoid instance`（幺半群实例），503
- `monad-par library`（monad-par 库），279
- `MonadPlus`（MonadPlus），235、318、567
- `MonadReader`（MonadReader），568
- `Msg type`（Msg 类型），431
- `mtl package`（mtl 包），317
- `Monads`，第 363–366 页
- `Multiline block`，第 11 页
  - 替代方案，第 233–237 页
- `Multiparameter function`，第 356 页
  - 类的具体化，第 553 页
- `Multiparameter type classes`，第 188 页
  - 状态组合子，第 205–209 页
- `Mutable references`，第 224–226 页
  - 组合 monad，第 259–268 页
- `mysql-simple`，第 380 页
  - 组合值，第 251–254 页
- `mzero function`，第 234 页

### N

- 分组，第 443 页
- 需求，第 446 页
- `Nameable`，第 131、133 页
- 表达式安全性，第 446–450 页
- `Nat data type`，第 479 页
- 语言，第 446–450 页
- `Natural numbers`，第 452–454 页
- `OffsetBy`，第 400 页
- `Networking`，第 335–338 页
- `onBackendError`，第 295 页
- `Network library`，第 58 页
- `onBackendMessage`，第 295 页
- `Neutral elements`，第 49 页
- `oneof function`，第 535 页
- 中性/单位元，第 83 页
- `openFile operation`，第 311 页
- `Open type families`，第 467 页
- `newMVar function`，第 281 页
- `newtype declaration`，第 144 页
- `Operation function`，第 466 页
- `New type classes`，第 360–370 页
- `Optimizations`，第 165 页
- `Nondeterminism`，第 231 页
- `Orchestration`，第 289 页
- 非穷尽列表，第 9 页
- `Ord type class`，第 137 页
- `Nongeneric type class`，第 516 页
- 顺序依赖行为，第 46 页
- `Nongeneric version`，第 515 页
- `orElse`，第 287 页
- `Normalization`，第 388 页
- `Origami programming`，第 101–106、483、509–512 页
- 非柯里化版本，第 75 页
- `Nullable`，第 390 页
- `NULL value`，第 202 页
- `Num instance`，第 140 页
- `Overlappable`，第 515 页
- `numberOfProducts`，第 497 页
- 数字相关类型类，第 139 页
- `Numbers`，第 17–19 页

### O

- 面向对象设计模式，第 549 页
- 面向对象语言，第 3、188 页
- 面向对象编程，第 381、545 页
- 对象关系映射（ORM），第 381 页
- 提供解释，第 503–509 页
- HTML 描述，第 501–503 页
- 规则展示，第 501–503 页
- 提供语言，第 443、444 页
- 组合，第 443、444 页
- 条件表达式，第 444 页
- 领域特定语言，第 443 页
- `Packages`，第 179 页
- 构建，第 111–113 页
- 数据库，第 108 页
- 依赖项，第 108–110 页
- Haskell 社区，第 108 页
- 获取帮助，第 116 页
- 代码单元，第 108 页
- `Par monad`，第 269 页
- Apriori 算法，第 277–279 页
- 数据流并行，第 275–277 页
- 确定性，第 273 页
- 并行，第 273 页
- `Parallel comprehension`，第 100 页
- `Parallel computation`，第 273 页
- `Parallelism`，第 269–271 页
- `Parallel programming`，第 269–271 页
- `Parameters`，第 55、531 页
- `Parametric polymorphism`，第 7、63、69 页
- 数据类型，第 64 页
- `persistent-template`，第 386 页
- 函数，第 64 页
- `PersistQuery`，第 552 页
- 标识符，第 64 页
- `persistUpperCase`，第 388 页
- 多态函数，第 65 页
- `Person and Client data types`，第 304 页
- 类型变量，第 66 页
- `pgsql-simple`，第 380 页
- `Parentheses`，第 49 页
- `Plus type class`，第 461、473、495 页
- `parMap`，第 277 页
- `Point-free style`，第 74 页
- `Polymorphic binary trees`，第 143–145 页
- `Polymorphism`，第 65–68、107、552–553 页
- `POST request method`，第 426 页
- `postForm`，第 426 页
- `powerset function`，第 245 页
- `Parser`，第 353 页
- `Pragma`，第 54、56 页
- `Parser combinators`，第 441、572 页
- `Precomputing`，第 497–499 页
- 解析，第 343–348 页
  - 使用 `attoparsec`，第 353–360 页
  - `Client`，第 349 页
  - 实现，第 349 页
  - `JSON`，第 370–378 页
  - 新类型类，第 360–370 页
  - text 和 bytestring 包，第 350 页
  - 文本数据类型，第 343–348 页
- `Partial application`，第 73–77 页
- 模式匹配，第 43–48 页
- 守卫，第 50–53 页
- 惰性，第 169–171 页
- 列表和元组，第 48–50 页
- 记录，第 54–60 页
- 简单，第 43–48 页
- 值，第 43 页
- 视图，第 53–54 页
- `Patterns`，第 549–551 页
- `Peano addition`，第 460 页
- `PercentDiscount`，第 507 页
- `Performance`，第 136、178、311 页
- `performTestFromOther`，第 469 页
- `persistent package`，第 560 页
- `Persistent`，第 381–382、392、400 页
- `productDecoder`，第 434 页
- `productForm`，第 425 页
- `Product instances`，第 457 页
- 产品/购买，第 240 页
- `Product type class`，第 455、470 页
- 产品值，第 423 页
- `Products`，第 97 页
  - 函数依赖，第 454–458 页
  - 类型族，第 466–471 页
- `Profiling`，第 548 页
- `profiling-example.prof`，第 174 页
- `Profiling mode`，第 174 页
- `Programming languages`，第 311 页
- `Programming style`，第 74 页
- `Promises`，第 553 页
- `Property-based testing tools`，第 547 页
- `Prototype-oriented language`，第 412 页
- `Purchase`，第 395 页
- `purchaseValue`，第 204 页
- 谓词，第 87–93 页
  - 二元，第 89 页
  - 公司职责，第 92 页
  - 内置 `compare` 函数，第 90 页
  - 默认比较，第 89、91 页
  - 相等性检查，第 89 页
  - 高阶函数，第 93 页
  - 运算符，第 92 页
  - 排序，第 90 页
  - 无指针版本，第 93 页
  - 处理系统，第 87 页
  - `takeWhile`，第 88 页
  - 一元，第 88 页
- `Prefixing`，第 524 页
- `Prelude module`，第 135、304、449 页
- 前序遍历，第 126 页
- `Preprocessor`，第 492、503 页
- 生产者-消费者队列，第 289–297 页
  - Haskell 中的 AMQP，第 293–297 页
  - 单进程队列，第 289–290 页
- `Producers`，第 291 页

### Q

- `QuickSort algorithm`，第 270 页
  - 测试用例，第 532 页
  - 测试二叉树，第 534–537 页

### R

- `Racket`，第 86 页
- `Randomized testing`，第 532–537 页
- `Randomness`，第 307–310 页
- `randomRIO function`，第 307 页
- `Random values`，第 534 页
- `RangeObs constructor`，第 81 页
- `Ratios`，第 84 页
- `RBTree`，第 124 页
- `Read instance`，第 134 页
- `Reader`，第 219–224 页
- `Reader monad`，第 499 页
- `ReaderT`，第 560、568 页
- `ReaderT r (SqlPersistT IO)`，第 568 页
- `Read-eval-print loop (REPL)`，第 10 页
- `Reading`，第 310–313 页
- `Records`，第 54–60 页
- `SQL` 查询（SQL queries），400–404
- `SqlPersistT`，552，568
- `Stack`，31，113，546
  - 项目创建，27–29
- `Stackage`，31，107，115，546
- `Stack` 构建（Stack build），173
- `stack haddock`，522
- `stack.yaml` 文件（stack.yaml file），113，114
- 独立式（Standalone），441
- 节（Stanza），546
- 状态组合子（State combinators），206–210
- 已声明状态（Declared state），217–219
- 统计（Statistics），186
- `StdGen` 值（StdGen value），309
- 逐步执行（Step by step），104
- `stm` 包（stm package），285，286，289
- `ST` 单子（ST monad），224–226
- `STM` 队列（STM queue），290
- 存储网络客户端（Storage network client），568–569
- 直接翻译（Direct translation），501
- 严格函数（Strict functions），171
- 严格性注解（Strictness annotations），177–180
- `String` 数据类型（String data type），343
- `String` 值（String value），507
- 字符串（Strings），19，310，354
- “结构性”类型类（Structural type classes），367
- 优雅的 Haskell（Elegant Haskell），546
- 子表达式（Sub-expressions），495
- 子提议（Sub-offer），502
- 订阅（Subscription），435
- `subSelectUnsafe`，406
- 后续元素（Subsequent elements），49
- 子树（Subtrees），125，141
- 后继（Successor），454，459
- `suchThat`，535
- 符号（Symbols），35
- `Syn_Expr` 数据类型（Syn_Expr data type），492
- 语法修改（Grammar modification），489
- 语法（Syntax），38，447
- 综合属性（Synthesized attributes），485
- `System.IO.Error` 模块（System.IO.Error module），321

### T

- 标记（Tags），6，450，477，480，482
- `TemplateHaskell` 扩展（TemplateHaskell extension），196
- 模板系统（Template system），420，424
- 项级数据类型（Term-level data types），481
- `test` 目录（test directory），527
- `testGroup` 函数（testGroup function），529
- 测试工具（Testing tools），528
- `testOperation`，457
- `testProperty` 函数（testProperty function），533
- 测试套件（Test suites），527，528
- `test-suite` 节（test-suite stanza），527
- 俄罗斯方块（Tetris），569–570
- 文本框（Textbox），431
- `TextboxChanged` 消息（TextboxChanged message），431
- `Text.Digestive.Blaze.Html5`，424
- 文本文件（Text files）
  - 基础网络（Basic networking），335–338
  - 二进制序列化（Binary serialization），337–339
  - CSV（CSV），339–340
- 文本数据类型（Text data types），343–348
- 文本表示（Text representation），343
- 线程化运行时（Threaded runtime），274
- 线程化（Threading），504
- *ThreadScope*，548
- 三阶段流程（Three-phase pipeline），324
- 抛出异常（Throwing exceptions），324–326
- 求值块（Thunks），162，163，166，169，175，176，178
- 耗时任务（Time-consuming tasks），547
- `TimeMachineOps`，456
- 时间机器（Time machines），127，129，156–161，455
- 时间机器商店（Time machine shop），280
- 时间机器系统（Time machine system），288
- `ToJSON`，374
- `toList` 函数（toList function），122
- 工具（Tools）
  - 基准测试（Benchmarks），547
  - 代码风格（Code style），546
  - 覆盖率（Coverage），548
  - 文档（Documentation），547
  - 性能分析（Profiling），548
  - 远程监控（Remote monitoring），548
- `totalAmount`，457
- `TotalNumberProducts`，500
- `totalPrice`，497
- 事务变量（Transaction variables），295
- 事务（Transactions），237–240，285，287
- 变换（Transform），99，257，261–265
- 变换器（Transformers），260–264
- `TransformListComp` 扩展（TransformListComp extension），99
- 翻译（Translation），257，535
- `TravelGuides`，144
- `Traversable`，367–370，550，552
- 遍历（Traverse），125
- `treeFind` 函数（treeFind function），143，536
- `treeInsert` 函数（treeInsert function），143，524，530，539，542
- 树（Trees），124–127
- `TreeStructures`，124
- 元组（Tuples），36，48–50，94–96，121，160
- 元组化（Tuplezation），494
- 双参数函数（Two-parameter functions），74
- 两种编程风格（Two programming styles），451–452
- `TypeApplications`，383
- 类型类声明（Type class declarations），460
- 类型类（Type classes），7，130–135，210，265，457，523，550
  - `Alternative`，366–367
  - `Applicatives`，361–366
  - 内置（Built-in），135–140
  - `Functors`，363–366
  - `Monads`，363–366
- 类型错误（Type errors），478
- 类型族（TFs），439，452，468
  - 产品类别（Product categories），466–471
  - 向量（Vectors），464–465
- 类型实例（Type instances），464
- 类型级函数（Type-level functions），465，468
- 类型级机制（Type-level mechanisms），293
- 类型级操作（Type-level operations），460，462
- 类型级编程（Type-level programming），547
  - Haskell 高级特性（Advanced Haskell），451
  - 依赖类型（Dependent types），450
  - GADT，450
  - Haskell，450
  - 自然数（Natural numbers），452–454
  - 两种编程风格（Two programming styles），451–452
  - 类型系统（Type system），450
- 面向类型编程（Type-oriented programming），6
- 类型签名（Type signatures），33，258
- 类型同义词（Type synonyms），124
- 类型系统（Type system），6–7，552

### U

- 一元谓词（Unary predicates），88
- `UndecidableInstances` 扩展（UndecidableInstances extension），477
- `unfoldr` 函数（unfoldr function），244
- 展开（Unfold），63，101，104，105，244，329，332，512
- `Unicode` 字符（Unicode characters），16
- `UniqueClient` 约束（UniqueClient constraint），396
- 唯一性（Uniqueness），389，390，396–397，404
- 唯一性约束（Uniqueness constraint），389，390，396，404
- 单元测试（Unit tests）
  - 代码（Code），526
  - 在 Cabal 中声明测试（Declaring tests in Cabal），527–528
  - 测试框架（Test framework），526
  - 编写（Writing），528–532
- 乌得勒支大学属性文法编译器（UUAGC），443，483，487，488，490–494，501–503，505，511
- 无编号列表（Unnumbered lists），524
- `unzip` 函数（unzip function），53，95
- `update` 函数（update function），429，431，432
- 更新（Updates），404–408
- `updateWhere`，405–407
- “升级版”映射（“Upgrade” mapping），254
- 用户自定义数据类型（User-defined data types），48，52
- 用户输入（User input），281，306，429，432
- URL 模式（URL patterns），413
- 使用类型类（Using type classes），133，551
- 使用 Haskell（Using Haskell），409
- 乌得勒支大学属性文法编译器（UUAGC），483，487，490–492
- `uuagc_options` 文件（uuagc_options file），491，492

### V

- 值（Values），118，159
- 变量（Variables），20，51，57，130，185，225，260，285，295，421
- `Vect Int Char`，473
- 向量（Vectors）
  - FD，458–461
  - TF，464–465
- 验证（Verification），5，537，538，547，567
- 视图模式（View patterns），53–54
- 视觉描述（Visual descriptions），84

### W, X

- `Wai-digestive-functors`，426
- Web 应用接口（WAI），410
  - 使用表单插入新产品（Insert new product with a form），422–427
  - 从数据库显示产品（Show products from database），417–422
  - 简单应用（Simple application），415–418
- Web 应用（Web applications）
  - 使用 WAI 的后端（Backend using WAI），414–427
  - 编译为 JavaScript（Compiled to JavaScript），412–413
  - Elm，427–436
  - 框架（Frameworks），410
  - Happstack，411
  - Haskell Web 生态系统（Haskell Web ecosystem），409–413
  - 请求方法（Request methods），413
  - RESTful 结构（RESTful structure），413–414
  - 时间机器商店（Time machine shop），427
  - URL 模式（URL patterns），413
  - 使用 Haskell（Using Haskell），409
- Web 生态系统（Web ecosystem），409–413
- Web 框架（Web frameworks），410，413，426
- *WebGHC*，412
- 网络商店（Network shop），3，13–14
- 通配符（Wildcards），418
- 赢家客户端（Winning client），323，328，332，333，335，348
- `withDBMSConn`，382，384
- `withDBMSPool` 函数（withDBMSPool function），384
- `withFile`，312
- `withSqliteConn` 函数（withSqliteConn function），383，385
- `withSqlitePool` 函数（withSqlitePool function），385，418
- 处理文件（Working with files），310–315
- `wrap_Expr` 函数（wrap_Expr function），493
- `Writer`，217，221–223，229，259，262，265，369，499，568
- Writer 计算（Writer computation），259
- Writer 单子（Writer monad），221–223，253，259，262，265，266，304，369，499–501
- `WriterT`，265，568
- 写入（Writing），310–313
- 编写单元测试（Writing unit tests），528–532

### Y

- `Yesod`，391，410，411，451

### Z

- 零余数（Zero remainder），272
- 零标记（Zero marker），459
- `Zip`，94，95，157
- `Zipping`，94，101
- 缩放功能（Zooming function），218