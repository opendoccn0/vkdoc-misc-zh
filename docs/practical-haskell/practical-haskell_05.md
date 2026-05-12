# 文档排版

在本书后续内容中，我会通过在你的源文件开头添加相应的 pragma 来指出需要为特定代码片段启用某个扩展。

**注意**：`ghC` 包含大量扩展（撰写本文时已有超过 100 个）。这些扩展涵盖从简单的语法扩展（如之前讨论过的 *view patterns*）到对类型系统的彻底革新。由于功能差异巨大，有些已被社区广泛接受，而另一些则存在争议。本书将要介绍的所有 `ghC` 扩展都属于前者：它们被认为是有益的，因为它们能让代码更优雅、更易理解，且不会引发任何问题。即便对于无争议的扩展而言，其主要的缺点在于它们并非 Haskell 2010 报告的一部分，因此理论上可能会降低代码在不同 Haskell 编译器间的互操作性。不过，这种互操作性问题几乎从未构成实际困扰。

### 记录

在大多数编程语言中，你都能找到“字段”的概念——即大型结构中用于保存值的组成部分。此外，字段可以轻松被访问或修改（例如在 C 或 Java 中使用 `structure.field` 语法）。根据你目前已学到的知识，你会发现对大型结构进行模式匹配很快就会变得笨拙，因为仅仅为了获取某个单一值就需要编写冗长的匹配代码，而仅仅为了修改一个字段就需要重新创建整个数据结构。

## 第 2 章：声明数据模型

#### 创建与使用

在 Haskell 中确实存在一种数据结构的概念，其字段可以通过名称访问。记录使得访问或更新结构中的某一部分比其它方式要简单得多。记录通过 `data` 声明来定义，但与仅对每个参数指定类型不同，你需要写成 `参数名 :: 参数类型` 的形式。这些声明是布局规则唯一的例外。你必须始终将字段集写在一对 `{` 和 `}` 之间，并用逗号分隔它们。

让我们用记录语法来重新编写 `Client` 和 `Person` 的定义。为了保持本章之前的所有函数不变，你将把新的记录编码为新的 `ClientR` 和 `PersonR` 类型。请记住，构造函数的名称不能冲突，因此你需要为记录类型使用新的名称。但字段名称是可以冲突的，因此只要字段具有相同的类型，你就可以在不同备选方案中使用 `clientRName` 作为字段名。以下是新的记录定义：

```
data ClientR = GovOrgR { clientRName :: String }
  | CompanyR { clientRName :: String
             , companyId :: Integer
             , person :: PersonR
             , duty :: String }
  | IndividualR { person :: PersonR }
  deriving Show

data PersonR = PersonR { firstName :: String
                       , lastName :: String
                       } deriving Show
```

你可以使用之前一直在用的构造函数语法来创建这些类型的值。然而，如果数据类型被声明为记录，你也可以使用构造函数的名称，后跟一个字段名列表，每个字段名后接 `=` 符号和对应的值。这样做有两个好处。首先，用这种方式构造新值能提供更好的文档，因为你可以直接看到每个值对应哪个字段。此外，这种语法允许你以任意顺序书写字段名，赋予你更大的自由度。以下是一个展示这种命名表示法的示例：

```
*Chapter2.DataTypes> IndividualR { person = PersonR { lastName = "Smith", firstName = "John" } }
IndividualR {person = PersonR {firstName = "John", lastName = "Smith"}}
```

```
第 2 章：声明数据模型

*Chapter2.DataTypes> GovOrgR "NATO"
GovOrgR {clientRName = "NATO"}
```

字段名还被用来创建能够访问这些特定字段的特殊函数。以下是一个示例：

```
*Chapter2.DataTypes> clientRName (GovOrgR "NATO")
"NATO"

*Chapter2.DataTypes> :t duty
duty :: ClientR -> String
```

由于这些函数会被自动创建，Haskell 对字段名施加了两个额外的限制：



- 它们不能与任何其他字段或函数名冲突。
- 正如我之前提到的，你可以在数据类型的多个备选中使用相同的字段名。然而，如果这样做，所有这些字段必须具有相同的类型。否则，将无法为相应的函数赋予正确的类型。

记录在模式匹配时非常有用。对于传统构造器，你需要为其中的每个字段编写一个绑定或其他模式。因此，在许多情况下，代码最终会包含一堆`_`绑定，这难以维护。使用记录时，你可以使用一种类似于构建模式的新模式：构造器，加上一组用大括号括起来的`字段名 = 模式`元素。你不需要包含所有字段，只需包含那些你想要绑定或匹配的字段。你甚至可以编写一个空字段列表，如以下示例所示：

```haskell
greet :: ClientR -> String

greet IndividualR { person = PersonR { firstName = fn } } = "Hi, " ++ fn
greet CompanyR { clientRName = c } = "Hi, " ++ c

greet GovOrgR { } = "Welcome"
```

GHC 在记录匹配方面有两个有趣的补充，它们编码了非常常见的模式，从而减少了样板代码的数量。第一个补充是*记录双关*，由`NamedFieldPuns`编译指示启用。使用记录双关时，你可以将所有形式的`字段名 = 字段名`的字段模式替换为单个字段名，这会在匹配体内部创建一个与字段同名的绑定。你可以将这种匹配方式与更常见的匹配方式混合使用。以下是一个示例：

```haskell
{-# LANGUAGE NamedFieldPuns #-}

greet IndividualR { person = PersonR { firstName } } = "Hi, " ++ firstName
greet CompanyR { clientRName } = "Hi, " ++ clientRName

greet GovOrgR { } = "Welcome"
```

另一个常见的惯用法是让某些字段符合一种模式，并绑定其余字段，以便在匹配体中使用它们。即使使用记录双关，这样做也可能需要大量代码。但 GHC 可以利用其对字段名的了解，自动为你生成所有代码。特别是，`RecordWildCards`扩展允许使用`..`（两个点）来自动创建绑定，用于那些在模式中尚未被提及的所有变量。之前的例子可以简化为以下最小形式：

```haskell
{-# LANGUAGE RecordWildCards #-}

greet IndividualR { person = PersonR { .. } } = "Hi, " ++ firstName
greet CompanyR { .. } = "Hi, " ++ clientRName
greet GovOrgR { } = "Welcome"
```

**注意**：请记住，要使用这些扩展，你需要在源代码的开头包含`{-# LANGUAGE Extension #-}`声明。

我已经讨论了用于记录构建和匹配的工具。最后一步是使用记录语法来更新记录。如果`r`是一个包含记录类型值的绑定，你可以使用`r { 字段名 = 新值 }`来创建`r`的精确副本，其中相应的字段已被更改。例如，下面是一个确保`PersonR`的名字始终以大写字母开头的函数：

```haskell
import Data.Char (toUpper)

nameInCapitals :: PersonR -> PersonR
nameInCapitals p@(PersonR { firstName = initial:rest }) =
  let newName = (toUpper initial):rest
  in p { firstName = newName }
nameInCapitals p@(PersonR { firstName = "" }) = p
```

花些时间理解最后一个例子，因为它展示了本章的许多特性。记录语法用于对`PersonR`进行模式匹配。在其内部，`x:xs`用于匹配一个列表。因为稍后你想引用整个值来更新它，所以使用了 `as` 模式将其绑定到 `p`。最后，新名称在 `let` 表达式中计算，并使用记录更新语法来更新 `p`。

正如你为客户所做的那样，你同样可以在描述时间机器时受益于记录语法。这就是练习 2-7 的目的。

**练习 2-7. 时间机器记录**



#### 使用记录重写 TimeMachine 数据类型

使用记录重写前面定义的 `TimeMachine` 数据类型。你会发现，现在更新时间机器的价格变得更加简洁了。

### 默认值惯用法

我们将在本章结束时展示一个非常有用的约定，Haskell 社区提出了这个约定来支持一种常见用例。你将看到可以接受一长串参数的函数，但在大多数情况下，这些参数都采用默认值。以网络库为例。要创建连接，你需要以下信息：

- 要连接的 URL
- 连接类型：TCP 或 UDP
- 连接速度
- 是否使用代理
- 是否使用缓存
- 是否使用 keep-alive
- 超时时间

这些元素可以编码如下：

```haskell
data ConnType = TCP | UDP
data UseProxy = NoProxy | Proxy String
data TimeOut = NoTimeOut | TimeOut Integer
data Connection = ... -- Definition omitted
  deriving Show

connect :: String -> ConnType -> Integer -> UseProxy
       -> Bool -> Bool -> TimeOut -> Connection
```

当然，大多数人只是想使用 TCP 以最高速度连接到目标 URL，并对代理、缓存、keep-alive 和超时使用一些合理的默认值。第一个解决方案是为这种情况创建一个专门的函数。

```haskell
connectUrl :: String -> Connection
connectUrl u = connect u TCP 0 NoProxy False False NoTimeOut
```

这个解决方案使简单情况下的连接变得容易，但带来了两个问题：

1. 可维护性受到损害。如果在某个时候你需要添加一个新的连接参数，所有使用该函数的用户都需要修改他们的 `connect` 调用。或者如果默认值发生变化，所有使用都必须重新考虑和重写。
2. 只有在最简单的情况下使用该库才容易。如果你想使用代理连接到 URL，你需要退回去使用完整的 `connect` 函数，传递所有参数。在某些情况下，可能很难知道哪些是合理的默认值。

记录挺身而出。你可以将全部或大部分参数分组到一个记录中，并将该记录作为参数，而不是逐个传递参数。以下是连接示例的实现方式：

```haskell
data ConnOptions = ConnOptions { connType   :: ConnType
                               , connSpeed  :: Integer
                               , connProxy  :: UseProxy
                               , connCaching :: Bool
                               , connKeepAlive :: Bool
                               , connTimeOut :: TimeOut
                               }

connect' :: String -> ConnOptions -> Connection
connect' url options = ...
```

第二步是创建一个常量，它编码了合理的默认值。

```haskell
connDefault :: ConnOptions
connDefault = ConnOptions TCP 0 NoProxy False False NoTimeOut
```

现在，使用默认参数创建连接只需稍多一些代码，但作为回报，你能够只更改一个参数（例如将类型改为 UDP），而无需编写所有默认值。以下示例展示了最简单的情况以及将 UDP 指定为连接类型的情况：

```
*Chapter2.DefaultValues> connect' "https://apress.com" connDefault
*Chapter2.DefaultValues> :{
*Chapter2.DefaultValues> connect' "https://apress.com"
*Chapter2.DefaultValues> connDefault { connType = UDP }
*Chapter2.DefaultValues> :}
```

只有一个问题仍然存在。如果你添加了一个新选项，并且开发人员直接使用了记录类型的构造器，那么该使用必须更改。解决方案是禁止直接调用构造器，迫使以某种方式使用 `connDefault`。这可以通过*不导出*构造器来实现。你将在下一章中看到如何做到这一点，届时你还会学习智能构造器。

### 总结

在本章中，你学习了 Haskell 一阶编程的基础知识。

- 介绍了基本数据类型：字符、布尔值、列表和元组。
- 你学习了如何定义新函数，以及如何使用 `let` 和 `where` 创建临时绑定，这些绑定允许重用表达式，从而编写更好的代码。随后，你学习了如何按情况定义函数。
- 你定义了第一个数据类型，学习了 ADT 和构造器，并在解释器中创建了新值。
- 模式匹配是 Haskell 编程的基本工具，我在本章中对此进行了介绍。你看到了如何匹配基本类型和用户定义类型，以及守卫、`as` 模式和视图模式如何使匹配更加简洁。
- 引入了记录，作为构建、访问和更新 Haskell 值中字段的更好语法。你看到了默认值设计模式，其核心使用了记录。

## 第 3 章 提高代码复用

[第 1 章](https://doi.org/10.1007/978-1-4842-8581-7_1)解释了像 Haskell 这样的函数式语言的特点是将函数大量用作参数或返回值。然而，[第 2 章](https://doi.org/10.1007/978-1-4842-8581-7_2)没有提及这个话题。我将在本章中对此进行纠正。在本章中，你将重点学习 Haskell 允许大量复用的三种方式。

Haskell 在可复用性方面表现出色的方式之一，是通过创建能够对遵循某种形式或设计的任何类型的值进行操作的函数。诸如 `head` 这样的列表函数可以对任何 `[T]` 形式的类型进行操作，无论 `T` 是什么类型。这个概念也适用于可以存储任何可能类型的值的数据类型，这被称为*参数多态性*。

Haskell 允许复用的另一种方式是将函数用作语言中的任何其他值。操作其他函数的函数被称为*高阶*函数。相比之下，前一章中的概念属于*一阶* Haskell。

代码可以复用（和共享）的第三种方式是将一个模块中的函数或数据类型应用到另一个模块中。你将学习如何从两个方面做到这一点：*导出*定义使其可用，以及随后*导入*它们。

本章中的大多数示例都集中在*列表*和 `Data.List` 模块中的函数上。这样做有双重目的：列表说明了要引入的新概念，同时它们也是 Haskell 日常编程中的实用工具。作为其重要性的证明，该语言包含了用于创建和管理列表的特殊语法，即*列表推导式*的语法。在进入列表列车的最后一站（如何正确地*折叠*和*展开*列表）之前，我将解释如何使用该语法。

© Alejandro Serrano Mena 2022
A. Serrano Mena，*Practical Haskell*，[`doi.org/10.1007/978-1-4842-8581-7_3`](https://doi.org/10.1007/978-1-4842-8581-7_3)

### 参数多态性

你可能已经注意到，在前面的章节中，定义的所有函数都在某种特定数据类型上操作。然而，一些内置函数（例如 `head` 或 `empty`）似乎能够对任何类型的列表进行操作：`[Integer]`、`[Client]` 等等。一个合理的问题是，列表函数是否被编译器或解释器以某种方式特殊处理，或者我是否也有能力创建可以在任何类型上操作的函数？正确答案是后者：你可以毫无问题地自己定义列表函数。你确实有这个能力。

让我们看看像 `head` 这样的函数的类型：

```
*Chapter3.ParamPoly> :t head
head :: [a] -> a
```

在上一章中，你学习了类型名必须以大写字母开头。然而，你可以在这个特定的签名中看到一个小写标识符。如果你还记得约定，小写标识符是为函数定义、绑定和参数保留的。实际上，该标识符引用了一个类型变量，该变量可以根据每次使用绑定到不同的类型。



