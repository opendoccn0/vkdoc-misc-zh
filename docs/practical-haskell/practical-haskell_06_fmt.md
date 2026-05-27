# 排版后的内容

例如，考虑将 `head` 应用于字符串 `"Hello"`。该字符串的类型是 `[Char]`。在应用时，你需要为 `head` 类型中的类型参数 `a` 找到一个值。此情况下的解是 `a = Char`。因此，当 `head` 应用于 `"Hello"` 时，其类型变为 `[Char] -> Char`（一旦类型参数被赋值为某个具体类型，它必须在整个类型中被完全替换）。图 3-1 说明了刚才描述的逻辑，其中类型变量和具体类型被统一为同一个。

**图 3-1.** 推断 `head "Hello"` 的类型

像 `head` 这样的函数被认为对类型参数 `a` 的任何值都有效：它们不关心内部元素的形状。这就是参数多态（parametric polymorphism），它允许多个（“poly”）类型（`μορφή` – `morphé` 在古希腊语中意为“形状”）作为参数。实际上，这个概念的词源有点误导人，因为多态函数必须对*所有*类型有效，而不仅仅是对某些类型有效。Haskell 也允许函数仅适用于所有类型的某个子集，这被称为特设多态（ad hoc polymorphism），将在下一章介绍。

**注意** 参数多态在许多编程语言中以不同的名称存在；例如，C++ 中的*模板*（`templates`）和 Java 或 C# 中的*泛型*（`generics`）提供了类似的功能。

请注意，一个函数可能有多个类型参数，每个参数独立地获取其值。这种函数的一个例子是 `fst`，它返回一个二元组的第一个分量。

*Chapter3.ParamPoly> **`:t fst`**

`fst :: (a, b) -> a`

当你向 `fst` 提供一个具体的二元组时，`(a, b)` 的类型将从该二元组中的类型推断出来。例如，你可以提供二元组 `([3,8], "Hello")`，那么类型 `(a, b)` 就变成了 `([Integer], [Char])`。

除了类型参数之外，编写多态函数没有特殊的语法。当你没有以涉及类型角色的方式使用某个值（例如，对其可能的构造器进行模式匹配）时，Haskell 将推断出参数化类型。例如，让我们编写一个函数，根据 `Maybe` 值返回不同的字符串。

```
maybeString (Just _) = "Just"
maybeString Nothing = "Nothing"
```

现在，如果你将此函数加载到解释器中，并询问其类型，你将得到 GHC 推断出的类型：

*Chapter3.ParamPoly> **`:t maybeString`**

`maybeString :: Maybe a -> [Char]`

多态性不仅存在于函数中，也存在于数据类型中。当你编写 `[T]` 来表示任何可能类型 `T` 的列表时，这个假设就已经是隐含的了。如示例所示，多态类型是通过其名称及其所有类型参数的列表来编写的，例如 `Maybe Integer`。多态类型的定义类似于基本类型，但在类型名称后面，你需要编写该声明中所有类型参数的名称。之后，你可以在构造器中使用这些名称，将其置于任何其他类型的位置。例如，你可能决定为程序中的每个客户端分配一个唯一标识符，但使用哪种标识符（整数或字符串是常见选择）并不重要，因为你从不直接操作该标识符。

以下是一个多态性的好例子：

```
data Client i = GovOrg { clientId :: i, clientName :: String }
              | Company { clientId :: i, clientName :: String
                        , person :: Person, duty :: String }
              | Individual { clientId :: i, person :: Person }
              deriving (Show, Eq, Ord)
              -- Eq 和 Ord 将在第 4 章介绍

data Person = Person { firstName :: String, lastName :: String }
            deriving (Show, Eq, Ord)
```

当你创建一个值时，类型参数将被实例化为一个具体的类型，在本例中是 `Char`。

*Chapter3.ParamPoly> **`:t GovOrg 'n' "NTTF"`** -- 国家时间旅行基金

`GovOrg 'n' "NTTF" :: Client Char`

### 不止一种类型变量

数据类型中可以使用不止一种类型变量。元组就是这种情况。例如，具有三个分量的元组类型为 `(a,b,c)`。如果你自己定义三元组，数据声明将是这样的：

```
data Triple a b c = Triple a b c
```

注意，在定义你的 ADT 时，可以多次使用同一个类型变量。但这并不意味着这些字段上的值必须相同，只是它们必须具有相同的类型。这是学习 Haskell 时一个常见的困惑来源，但很容易举出反例：`('a','b')` 的类型是 `(Char,Char)`，两个类型变量都持有相同的类型 `Char`，但值 `'a'` 与值 `'b'` 不同。

另一个要记住的小细节是，即使一个类型参数可能在构造器中多次出现，它也是一个单一的类型变量。例如，让我们声明一个元素对的类型，其中每个元素具有相同的类型。你可以这样做：

```
data SamePair a = SamePair a a
```

像 `SamePair 1 2` 这样的值将具有类型 `SamePair Integer`，而不是 `SamePair Integer Integer`。诚然，通常为类型名称及其构造器重复使用相同的标识符这一事实增加了混淆，但这是你必须习惯的事情。练习 3-1 将帮助你。

#### 练习 3-1. 类型检查器的新生活

尝试理解以下函数的作用以及解释器将推断出的类型。从所有可能的答案中给出最具有多态性的结果。

```
swapTriple (x,y,z) = (y,z,x)

duplicate x = (x,x)

nothing _ = Nothing

index [] = []
index [x] = [(0,x)]
index (x:xs) = let indexed@((n,_):_) = index xs
               in (n+1,x):indexed

maybeA [] = 'a'
```

记住你可以使用 `ghci` 来检查你的答案。如果需要复习如何操作，请参考第 [2 章](https://doi.org/10.1007/978-1-4842-8581-7_2)。

### 函数作为参数

终于到了解释如何将函数视为 Haskell 中任何其他值的时候了。你可能已经熟悉这个想法，因为“函数作为参数”的概念已经渗透到许多其他语言中，不一定是函数式语言。例如，Java 或 C# 将其作为语言特性包含在内。

正如本章开头提到的，大多数例子都与列表有关。列表是函数式编程中基本的数据结构之一，尤其是在学习阶段。许多更复杂的概念，例如函子或折叠，都是处理列表时发现的模式的推广。

### 高阶函数

你将看到的第一个、最基本的函数是 `map`，它将另一个函数应用到整个列表上。考虑函数 `succ`，它将一个数字加 1。

```
*Chapter3.FnsParams> succ 1
```

**注意** 解释器可能会显示关于将以下约束默认为类型 `Integer` 的警告消息。我在前一章提到过，像 `1` 这样的常量在数字类型上是多态的，因此解释器会做出选择以运行代码。该警告告诉你 `Integer` 是其默认选择。你可以安全地忽略这些警告，或者通过使用 `ghci -fno-warn-type-defaults` 运行解释器来禁用它们。在本书的其余部分，我将省略输出中的这类警告。

现在，你可以使用 `map` 结合函数 `succ` 将列表 `[1,2,3]` 的所有成员加 1：

```
*Chapter3.FnsParams> map succ [1,2,3]
[2,3,4]
```

它是如何工作的？首先，让我们看看它的类型。

```
*Chapter3.FnsParams> :t map
map :: (a -> b) -> [a] -> [b]
```

你可以看到函数的表示法 `a -> b`，但现在它位于参数的位置。这个类型签名编码了这样一个事实：`map` 接受一个从 `a` 到 `b` 的函数和一个 `a` 类型的列表，并返回一个 `b` 类型的列表。诸如 `map` 这样将其他函数作为参数的函数被称为*高阶函数*。

在函数声明中，作为参数给出的其他函数遵循与函数任何其他参数相同的命名约定。你不需要任何特殊的标记来区分参数是函数类型。但由于它是一个函数，你可以将该参数应用于任何其他参数或值，就像它在别处定义一样。例如，`map` 的定义如下所示：

```
map _ [] = []
map f (x:xs) = (f x) : (map f xs)
```

# 函数式编程基础

这也是参数多态的一个例子。然而，多态和高阶函数是完全不同的概念。你可以定义一个函数，它对一个整数调用另一个函数，先将该整数增加 2，然后将结果乘以 3，即 `3 * f ( x + 2 )`。在这种情况下，合理的 `f` 应该接受并返回一个数字，因此该函数应该具有 `Integer -> Integer` 类型。

```haskell
apply3f2 :: (Integer -> Integer) -> Integer -> Integer
apply3f2 f x = 3 * f (x + 2)
```

让我们跟踪一下使用 `succ` 作为 `f` 的值调用此函数的步骤。

```
apply3f2 succ 7 => 3 * succ (7 + 2) => 3 * succ 9
=> 3 * (9 + 1) => 3 * 10 => 30
```

既然你已经接触到了高阶函数，现在是时候介绍 Haskell 代码中一个流行的惯用法了。这个惯用法围绕 `($)` 函数展开，它执行函数应用。

```haskell
($) :: (a -> b) -> a -> b
f $ a = f a
```

这个 `($)` 函数到底有什么用处？乍一看，这似乎是一种将函数应用于某些参数的相当繁琐的方式，因为这是函数的主要用途。但除了这个定义之外，Haskell 给予 `($)` 非常低的优先级，因此在将 `f` 应用于 `a` 之前，此运算符的两侧都会被求值。因此，使用 `($)` 时可以省略很多括号。这在 Haskell 中很常见。例如，以下内容：`maximum (map succ [1, 2, 3])` 通常会写成如下形式：

```haskell
maximum $ map succ [1, 2, 3]
```

## 匿名函数

到目前为止，你总是使用在其他地方定义的其他函数作为参数。然而，你可能想要创建一个小的函数，仅仅用于通过 `map` 应用到列表上。为此添加一个全新的声明来污染你的模块是没有意义的。你已经知道一种解决方案，即在 `let` 或 `where` 块中定义该函数。下面的示例通过将列表中的每个数字加 2 来演示此解决方案：

```
*Chapter3.FnsParams> :{
*Chapter3.FnsParams| let f x = x + 2
*Chapter3.FnsParams| in map f [1,2,3]
*Chapter3.FnsParams| :}
[3,4,5]
```

这个解决方案并不完全令人满意：Haskell 鼓励传递和返回函数，因此按照这种设计，代码中会充满 `let` 块。相反，Haskell 包含了*匿名函数*。这些函数体没有名称，可以在代码中任何期望函数的地方编写。函数体语法如下：

```
\参数 1 参数 2 ... -> 函数体
```

然后，之前的 `map` 操作可以写成如下形式：

```haskell
map (\x -> x + 2) [1,2,3]
```

**注意** 符号 `\... -> ...` 源自一种称为*λ演算*的数学计算理论。在该形式体系中，像 `\x -> x + 2` 这样的表达式被称为抽象，并写作 λx. x + 2（Haskell 设计者选择符号 `\` 是因为它类似于 λ 但更容易输入）。由于这些历史根源，匿名函数有时被称为*拉姆达抽象*，或者简称为*抽象*。

在匿名函数中，就像在任何其他函数中一样，你可以直接在参数上进行模式匹配。例如，你可以构建一个检查整数对是否相等的函数。

```haskell
equalTuples :: [(Integer,Integer)] -> [Bool]
equalTuples t = map (\(x,y) -> x == y) t
```

然而，并不是所有形式的常规函数声明在用作
`anonymously`。匿名函数没有名称，因此它们无法调用自身，从而禁止了递归。此外，只能匹配一个模式。因此，如果你想匹配多个模式，必须求助于 `case` 语句。

```haskell
sayHello :: [String] -> [String]

sayHello names = map (\name -> case name of

"Alejandro" -> "Hello, writer"

_ -> "Welcome, " ++ name

) names
```

如果使用 GHC 并启用 `LambdaCase` 扩展，则可以解除最后这个限制。然后，你可以使用特殊语法 `\case` 来创建一个匿名函数，该函数只有一个要匹配的参数。示例如下：

```haskell
{-# LANGUAGE LambdaCase #-}

sayHello names = map (\case "Alejandro" -> "Hello, writer"

name -> "Welcome, " ++ name

) names
```

抽象对于返回函数值也很有用。例如，假设你想定义一个函数，它接受一个数字 `n`，然后返回另一个函数，该函数将输入乘以 `n`。

```haskell
multiplyByN :: Integer -> (Integer -> Integer)
multiplyByN n = \x -> n*x
```

现在，你可以在需要单个参数的函数的地方（例如 `map`）使用返回的函数。

```haskell
*Chapter3.FnsParams> map (multiplyByN 5) [1,2,3]
[5,10,15]
```

正如你所见，函数 `multiplyByN 5`“记住”了应用时赋予 `n` 的值。我们说该函数将来自周围环境的值（在此例中仅为 `n`）与函数体一起封闭起来。因此，在几乎所有支持函数式特性的语言中，这些函数通常被称为**闭包**。

## 第 3 章 增加代码复用

`filter` 是另一个作用于列表的函数。在这种情况下，`filter` 接受一个类型为 `a -> Bool`（即，返回布尔值的函数）的函数，并将其应用于每个元素，仅返回那些满足条件的元素。例如，你可以使用前面提到的函数，并传入标准库中的 `even` 函数作为参数，来过滤一个数字列表，仅保留偶数。

```haskell
*Chapter3.FnsParams> filter even [1,2,3,4,5]
[2,4]
```

### 练习 3-2. 使用 `filter` 进行练习

使用 `filter` 函数作为解决方案的基础，编写以下函数：

- `filterOnes`，仅返回等于常量 `1` 的元素。

- `filterANumber`，仅返回等于通过参数给定的某个数字的元素。

- `filterNot`，执行与 `filter` 相反的功能。它仅返回列表中*不*满足条件的元素。

- `filterGovOrgs`，接受一个 `Clients`（如前文所定义）的列表，并仅返回那些是政府组织的客户。使用辅助函数 `isGovOrg` 和 `\case` 表达式来编写它。

提示：搜索 `not :: Bool -> Bool` 函数的文档 1。

### 函数的部分应用

让我们回到 `map`。你已经知道编写一个使列表中所有元素翻倍的函数的两种方法。

```haskell
double list = map (\x -> x * 2) list
double = \list -> map (\x -> x * 2) list
```

1 最简单的方式是将浏览器指向 [www.haskell.org/ghc/docs/latest/html/libraries/base/Prelude.html#v:not](http://www.haskell.org/ghc/docs/latest/html/libraries/base/Prelude.html#v:not)。

Haskell 允许第三种方法。关键字 `list` 在两个参数列表的末尾，所以你可以直接省略它。

```haskell
double = map (\x -> x * 2)
```

为了更好地理解省略 `list` 的原因，让我们看看编译器推断 `double` 函数类型的过程。首先，从 `map :: (a -> b) -> [a] -> [b]` 开始。函数 `(\x -> x * 2)` 接受并返回一个数字；例如，它可以被类型化为 `Integer -> Integer`。现在，如果你将这个数值函数应用于 `map`，你首先会匹配 `a = b = Integer`，然后因为你已经为其提供了一个值，所以从类型中移除第一个参数。结果如下：

```haskell
map (\x -> x * 2) :: [Integer] -> [Integer]
```

也就是说，如果给定一个整数列表，它将返回一个新的整数列表。

沿着部分应用的这条路，你也可以将其应用于 `\x -> x * 2` 这个匿名函数。这里只有一个语法说明：当函数有一个操作符名称（仅包含符号，如 `*`）时，你不能直接使用其名称和参数；你需要使用一个*节*（section）。节只是对要执行的操作的规格说明，用圆括号括起来。其语法类似于省略了参数的操作符的应用。在这种情况下，`double` 的新定义如下：

# 函数参数与部分应用

```haskell
double = map (*2)
```

**注意** 关于操作可交换性的常规警告在这里同样适用。你必须注意省略参数的位置，因为它可能对结果产生巨大影响。

例如，请仔细观察以下两个示例结果的差异：

```haskell
*Chapter3.FnsParams> map (/2) [1,2,3]
[0.5,1.0,1.5]

*Chapter3.FnsParams> map (2/) [1,2,3]
[2.0,1.0,0.6666666666666666]
```

值得注意的是，类型构造器在行为上也与函数完全一致，除了大小写方面的区别（记住函数名必须以小写字母开头，类型构造器必须以大写字母开头）。你可以像通常一样查询构造器的类型或部分应用它。

```haskell
*Chapter3.FnsParams> :t Just
Just :: a -> Maybe a

*Chapter3.FnsParams> :t ('a' :)
('a' :) :: [Char] -> [Char]
```

一旦你了解了部分应用函数的可能性，就该更深入地审视函数类型的书写含义了。首先，`->` 符号是右结合的。也就是说，类型 `a -> b -> c -> d` 是 `a -> (b -> (c -> d))` 的一个更美观但等价的版本。因此，在其核心，每一个具有多个参数的函数只是一个接受一个参数并返回一个少了一个参数的闭包的函数，这个闭包随后可能会消耗另一个参数，依此类推，直到你到达一个非函数类型。此时，应用函数所需的所有信息都已具备，其函数体可以被求值。所以，现在你至少有四种可互换的方式来声明同一个双参数函数。

```haskell
f x y = ...
f x = \y -> ...
f = \x y -> ...
f = \x -> \y -> ...
```

让我们用这副新眼镜来看看 `map`。之前，我将 `map` 描述为接受一个函数和一个列表，并将该函数应用于列表。但现在，如果其类型被写为 `(a -> b) -> ([a] -> [b])`，就有了一个新的视角：`map` 接受一个函数，并返回该函数的一个适用于列表的版本！

部分应用鼓励一种从不提及参数的函数组合编程风格。这被称为**无点风格**（因为在数学中，函数的参数被称为*点*）。毫无疑问，这些组合子中最重要的就是句点（`.`），它用于组合两个函数。通过组合，我指的是句点将一个函数应用于另一个函数的输出之后。

```haskell
f . g = \x -> f (g x)
```

提醒一下，函数写法与其他符号相比是反向的：你首先写下将被应用于最内层函数结果的最外层函数。这再次源于该语言在 lambda 演算和数学中的根源，其中组合就是这样表示的。

例如，假设你想编写一个函数，将列表中所有奇数元素翻倍。最自然的方式似乎如下：

```haskell
duplicateOdds list = map (*2) $ filter odd list
```

在这里，你希望首先应用 `filter odd`，它过滤掉偶数元素。

然后使用 `map (*2)` 将结果列表中的每个元素加倍。这正是两个函数的组合，因此您可以采用无点风格编写如下代码：

```haskell
duplicateOdds = map (*2) . filter odd
```

在许多情况下，表达式可以以无点风格编写为对某些数据进行的一系列变换，一旦您熟悉了这种表示法，代码就会变得清晰。

在本节的剩余部分，我将介绍一些用于创建无点风格的附加函数。由于这些函数的任务是组合其他函数，因此它们有时被称为*组合子*。接下来的两个组合子用于将多参数函数转换为接受一个元组值的单参数函数。

```haskell
uncurry :: (a -> b -> c) -> (a,b) -> c
uncurry f = \(x,y) -> f x y

curry :: ((a,b) -> c) -> a -> b -> c
curry f = \x y -> f (x,y)
```

接受一系列参数的函数被称为接受元组函数的*柯里化*版本。我将强调其中的细微差别：函数的非柯里化版本只接受*一个*参数，但它是一个元组，因此在一个值中包含了多个信息片段。例如，`max` 函数返回两个数字中的最大值，它接受两个参数。

```haskell
*Chapter3.FnsParams> max 3 2
```

但如果您将其柯里化，则必须只用一个参数（一个元组）来调用它。

```haskell
*Chapter3.FnsParams> (uncurry max) (3,2)
```

通常，您会更喜欢这些柯里化版本，因为您可以对它们进行部分应用。

但有时非柯里化版本也值得考虑。例如，假设您有一个数字对列表，并且希望获得每对数字中最大值的列表。

您不能直接使用 `map max`，因为 `max` 需要两个参数。解决方法是在应用之前对函数进行柯里化。

```haskell
*Chapter3.FnsParams> map (uncurry max) [(1,2),(2,1),(3,4)]
[2,2,4]
```

您可能需要定义一个额外的组合子来反转函数中参数的顺序。这个组合子最常见的名称是 `flip`，其类型如下：`flip :: (a -> b -> c) -> (b -> a -> c)`

```haskell
flip f = \x y -> f y x
```

**注意** Haskell 语言和术语*柯里化函数*均得名于美国逻辑学家 Haskell Brooks Curry（1900–1982），他研究的领域称为*组合逻辑*，这为函数式编程的后续发展奠定了基础。

### 更多关于模块的内容

在上一章中，您学习了如何创建模块来组织函数和数据类型。下一步自然是能够将一个模块中的定义用于另一个模块。这被称为*导入*模块，类似于 Java 中的导入包或 C# 中的导入命名空间。

#### 模块导入

模块导入语句列在模块声明之后，但在任何其他定义之前。

导入模块有多种方式。最基本的方法是将模块中的所有函数引入作用域，并使其可像在导入模块中定义的那样使用。在本章中，您正在学习列表函数，因此可以导入 `Data.List` 并使用 `permutations` 函数，例如 `permutationsStartingWith` 函数，它返回所有以特定字母开头的字符串排列。

```haskell
module Chapter3.MoreModules
import Data.List

permutationsStartingWith :: Char -> String -> [String]
permutationsStartingWith letter
  = filter (\l -> head l == letter) . permutations
```

**注意** 尽管 Haskell 模块具有层次结构，但导入一个模块并不会引入任何子模块的作用域。例如，导入 `Data` 不会提供对 `Data.List.permutations` 的任何访问权限，因为 `permutations` 位于模块 `Data.List` 中，而 `Data.List` 并未被导入。

在某些情况下，不同模块中的名称会发生冲突。也就是说，您从两个模块导入定义，而这两个模块都包含相同的函数或类型，因此编译器不知道使用哪一个。更好的解决方案是精确控制要导入哪些定义。为此，您必须将要导入的元素列表放在括号内。例如，您可以指定只导入 `permutations` 和 `subsequence` 函数，如下所示：

```haskell
import Data.List (permutations, subsequence)
```

有时情况正好相反：您想导入整个模块，但排除某些特定元素（通常是名称冲突的那些）。这通常发生在导入的模块与正在开发的模块之间存在一些名称冲突时。针对这些情况，Haskell 提供了*隐藏导入*。您不想引入作用域的声明再次以列表形式写出，但前面加上关键字 `hiding`。例如，要导入除 `head` 和 `tail` 函数之外的所有内容，您可以使用：

```haskell
import Data.List hiding (head, tail)
```

数据类型需要一些额外的语法才能被选中进行导入或隐藏。这种需求源于一个 ADT 实际上包含两条信息：类型本身及其构造子。Haskell 委员会决定对此使用 `类型(构造子列表)` 语法。以下是几种导入第一节中 `Client` 数据类型的方式：

```haskell
import Chapter3.ParamPoly (Client())          -- 仅类型，无构造子
import Chapter3.ParamPoly (Client(GovOrg,Individual))  -- 部分构造子
import Chapter3.ParamPoly (Client(..))        -- .. 导入所有构造子
```

到目前为止，我一直在讨论如何*不加限定地*导入模块。一旦声明被导入，您不需要任何额外的语法即可使用它们。*限定导入*则是硬币的另一面。限定导入要求您在函数前加上其来源模块的名称。这样，您就可以毫无问题地使用来自不同模块但名称相同的函数或类型。例如，您可以将 `filter` 和 `permutations` 作为限定导入。

```haskell
import qualified Data.List (filter, permutations)

permutationsStartingWith :: Char -> String -> [String]

permutationsStartingWith letter

  = Data.List.filter (\l -> head l == letter) . Data.List.permutations
```

如您所见，您可以将函数子集的选择与模块的限定结合起来。实际上，这些概念是正交的，您可以自由地组合它们。

在某些情况下，模块名称太长，不适合用作前缀。为了省去无休止的输入，您可以使用 `as` 子句来*重命名*模块。之后，您使用新名称作为声明的前缀。

```haskell
import qualified Data.List as L

permutationsStartingWith :: Char -> String -> [String]

permutationsStartingWith letter

  = L.filter (\l -> head l == letter) . L.permutations
```

# 第 3 章 提高代码复用

与之前的情况类似，您可以将限定导入与重命名和显式导入列表混合使用。只包含 `permutations` 和 `subsequences` 的模块导入如下所示：

```haskell
import qualified Data.List as L (permutations, subsequences)
```

## PRELUDE 模块

默认情况下，任何 Haskell 模块都会不加限定地导入名为 `Prelude` 的模块。该模块包含 Haskell 平台中最基本、最常用的函数，例如 `(+)` 或 `head`。这种自动导入对于您能够编写 Haskell 代码而无需担心导入所调用的每个函数至关重要。实际上，到目前为止本书的所有示例中，您一直都在受益于 `Prelude`。

在极少数情况下，您可能需要禁用此自动导入。您可以通过启用语言扩展 `NoImplicitPrelude` 在 GHC 中实现。请记住，在这种情况下，如果您需要使用 `Prelude` 中的任何函数，则需要显式导入它。

## 智能构造子和视图

您不仅可以控制从模块导入的声明，还可以控制您自己模块中的哪些声明要公开以供使用。

```haskell
module M (f) where

f = ...

g = ...
```

当然，您还可以控制哪些数据类型和类型构造器将被导出。与导入列表类似，您在导出数据类型时有几种选择：仅导出类型但不导出其构造器（从而禁止通过直接调用构造器来创建值）、仅导出一部分构造器，或者导出所有构造器。