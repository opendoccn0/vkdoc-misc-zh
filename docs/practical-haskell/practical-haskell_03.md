# 第二章 声明数据模型

所有这些示例中代码的特殊位置并非随机或仅为美观，如果你曾尝试手动将代码复制到编辑器中，便会注意到这一点。关于其原因的初步猜测可能会让你想到像 Python 这样对缩进敏感的语言。然而，Haskell 使用了一种不同的解决方案，称为*布局*。在基于布局的语法中，一行的缩进程度并不如同一代码块中所有元素从同一列开始重要。以下是一个示例：

*   在`if`块中，`then`和`else`的行必须按相同方式缩进。
*   在`let`或`where`块中，所有局部绑定必须从同一位置开始。

**注意** 阅读 Haskell 代码时，你会注意到 Haskell 开发者们也倾向于对齐其他符号，例如局部绑定块中的`=`号。布局规则仅适用于表达式的开始部分，因此对齐并非强制要求。然而，这是一个常见的约定，你应该遵循或至少习惯它。

最后一点，Haskell 也允许使用`{`和`}`来分组代码块，并使用`;`来分隔表达式。例如，你可以将上一个示例中的`where`子句重写如下：

```
where { t = maxmin (tail list) ; t_max = fst t ; t_min = snd t }
```

请注意，在编写新代码时，强烈不鼓励使用这种语法（它通常用于其他程序自动生成 Haskell 代码的情况）。

### 使用数据类型

Haskell 提供了元组来组合固定数量的不同类型组件，以及列表来包含无限数量的同类型元素。这似乎足以开始为 Web 应用的数据建模。例如，一个名为 Paul、年龄 25 岁、购买了两台时间机器的客户可以表示如下：`("Paul", 25, ["Super Time Machine 2013", "Medieval Machine"])`

这种方法存在两个问题。首先，由于嵌套调用`fst`、`snd`和`head`，代码难以阅读。其次，它违背了强类型原则，因为编译器无法区分一个客户和，例如，一条鱼的描述（包含其常用名、长度以及发现它的海域列表）。解决方案是引入一个专门用于表示客户的新数据类型。你可以在 Haskell 中创建的最基本的数据类型称为*代数数据类型*（ADT），这将是本节的重点。一个 ADT 由两部分数据定义：

*   一个类型名称，用于表示其值。
*   一组构造器，用于创建新值。
    这些构造器可能具有参数，用于持有指定类型的值。

在许多语言中，可以为一种数据类型（或类，如果你使用面向对象语言的话）定义不同的构造器。然而，这些构造器之间存在某种联系，并且往往更类似于默认值的快捷方式。在大多数函数式语言（如 Haskell）中，不同的构造器用于表示构建值的完全不同的备选方案。

为了阐明这些想法，让我们开始为客户建模。客户分为三种类型，列举如下：



1. 政府组织，通过其名称知晓。

2. 公司，需要记录其名称、识别号码、联系人以及该联系人在公司层级中的职位。

3. 个人客户，通过其名字、姓氏以及是否希望接收关于优惠和折扣的更多信息来了解。

在 Haskell 中表示这三种客户类型的方式如下：

```haskell
data Client = GovOrg String
            | Company String Integer String String
            | Individual String String Bool
```

**第 2 章 声明数据模型**

如你所见，声明数据类型的语法以`data`关键字开头，后跟类型名称。之后，会列出构造器，用`|`分隔。每个构造器都以构造器名称开头，然后是构造器参数的类型。

**HASKELL 中的大写规则**

Haskell 语法的一个特殊特性是，用户给出的名称必须遵循某些大写规则。以下是约定的简要总结：

*   函数、参数和绑定必须以*小写*字母开头。如果是运算符名称，则不能以`:`开头。
*   类型、构造器、类型类和种类必须以*大写*字母开头。如果使用运算符名称，则必须以`:`符号开头。

这些规则使得更容易确定你所查看的元素种类。

使用构造器，你可以通过仅写出构造器名称以及每个参数的值（按照它们在声明中出现的顺序）来创建`Client`类型的值。

```haskell
*Chapter2.DataTypes> :t GovOrg "Nasa"
GovOrg "Nasa" :: Client
*Chapter2.DataTypes> :t Company "Pear Inc." 342 "Mr. Sparrow" "CEO"
Company "Pear Inc." 342 "Mr. Sparrow" "CEO" :: Client
```

但是当你尝试打印这些值时，会出现问题。

```haskell
*Chapter2.DataTypes> Individual "Jack" "Smith" True
No instance for (Show Client) arising from a use of `print'
Possible fix: add an instance declaration for (Show Client)
In a stmt of an interactive GHCi command: print it
```

为了在屏幕上显示这些值，解释器会在内部调用`print`函数。但是，你还没有为这个数据类型编写相应的代码，因此会出现错误。为了解决这个问题，你可以使用 Haskell 中一个称为*自动派生*（automatic deriving）的功能，它允许你在不编写任何代码的情况下向 ADT 添加一些功能。

在这种情况下，你想要获得值的字符串表示，因此你需要派生`Show`。`Show`是一个类型类：实现它意味着存在一种方法可以从该类型的任何值中获取字符串。你可以自己编写代码，也可以让 Haskell 为你编写。以下示例指定了`deriving Show`，使 Haskell 自动生成它：

```haskell
data Client = GovOrg String
            | Company String Integer String String
            | Individual String String Bool
            deriving Show
```

现在，解释器可以屏幕显示这些值。

```haskell
*Chapter2.DataTypes> Individual "Jack" "Smith" True
Individual "Jack" "Smith" True
```

在你定义的另一个 ADT 内部使用它没有任何障碍。

例如，在前面的代码中，对于将人员表示为公司成员和个人，存在一些不同的选择。你可以采取的一种方法是定义一个全新的数据类型`Person`，并在`Client`中使用它。

```haskell
data Client = GovOrg String
            | Company String Integer Person String
            | Individual Person Bool
            deriving Show

data Person = Person String String
            deriving Show
```

以下是关于此重构的一些关键点：

*   如果你试图创建一个全新的 ADT，例如命名为`Client2`，但使用了相同的构造器名称，则会出现构建错误。这是因为在一个模块内，所有构造器的名称必须不同。仔细想想，这个要求是合理的，否则编译器将无法区分你试图创建的是哪个类型。
*   数据类型和构造器名称存在于不同的世界中。这意味着创建一个与数据类型同名的构造器是可能的。实际上，对于像`Person`这样的单备选类型，使两个名称相同是一种常见的约定。
*   为了能够使用默认的派生功能，另一个数据类型内部使用的所有类型都必须是可显示的。例如，如果你没有在`Person`中包含`deriving Show`，则会报告编译错误。

有时，你只对备选本身感兴趣，而不保存除构造器之外的任何额外信息。例如，你可以为人员添加性别信息。与其使用原始的`Boolean`值（你可能会忘记哪个值对应男性，哪个对应女性），不如创建一个新的`Gender`数据类型。这种带有空备选的数据类型类似于其他语言中的枚举。

```haskell
data Gender = Male | Female | Unknown
```

练习 2-4 提供了一个分步指南，说明如何将这个新的`Gender`数据类型集成到现有代码库中，以及如何修改现有功能以覆盖它。在以下部分中，我假设已经定义了`Gender`类型。

**练习 2-4. 更多类型的值**

你已经定义了一个新的性别数据类型。定义它的原因是为了将此类信息包含在人员记录中，因此你应该在`Person`中添加一个新字段。

*   向`Person`添加一个`Gender`参数，并使其`Showable`。
*   使用你在本节中使用的增强定义，创建新的`Client`数据类型的值。

你已经学会了如何定义新的数据类型，现在是时候看看其他可能对时光机商店有用的类型了。时光机由其制造商、型号（整数）、名称、是否能穿越到过去和未来以及价格（可以用浮点数表示）来定义。定义一个`TimeMachine`数据类型来保存这些信息。尝试使用多个 ADT 来组织这些值。

**第 2 章 声明数据模型**

**模式匹配**

现在是时候为你闪亮的新数据类型定义函数了。坏消息是，我还没有教你如何从构造器中提取信息，因为之前你学的是对列表使用`head`和`tail`，对元组使用`fst`和`snd`。这个任务的通用解决方案是*模式匹配*（pattern matching）。将值与模式进行匹配，可以让你辨别值的结构，包括用于创建该值的构造器，并创建绑定到其内部编码值的绑定。当进入匹配体时，*模式变量*将持有实际的内值，你可以使用它们。

**简单模式**

为了看第一个例子，让我们创建一个给出客户名称的函数。对于公司或政府组织，客户名称将是构造器的第一个组件。对于个人，你将需要查看`Person`内部，并连接名字和姓氏。如你所见，这种情况下的模式看起来与 ADT 构造器完全相同，只是参数被绑定所取代：

```haskell
clientName :: Client -> String
clientName client = case client of
    GovOrg name -> name
    Company name id person resp -> name
    Individual person ads ->
        case person of
            Person fNm lNm gender -> fNm ++ " " ++ lNm
```

让我们看看调用`clientName (Individual (Person "Jack"` 的执行情况如何。



"Smith" Male]) 以及 `False` 开始。首先，系统找到一个 case 表达式。于是，它尝试与第一个和第二个模式进行匹配，但在这两种情况下，构造器都与值不同。在第三种情况下，系统找到了相同的构造器，并绑定了这些值：`person` 现在持有 `Person "Jack" "Smith" Male`，而 `ads` 持有值 `False`。在该 match 的主体中，又有一个 case 表达式，它再次对 `Person` 构造器进行匹配，将 `fNm` 绑定到 `"Jack"`，`lNm` 绑定到 `"Smith"`，`gender` 绑定到 `Male`。最后，系统进入最内层的主体并执行拼接操作，得到结果 “Jack Smith”。

## 第 2 章 声明数据模型

**注意** 当将此定义加载到解释器中时，你会收到一组类似如下的警告：

```
Defined but not used: ìd'
```

这告诉你创建了一个在 match 主体中未使用的绑定。解决此警告的方法是告诉编译器你不会在代码中使用那个绑定，这可以通过将其绑定变量替换为一个下划线 `_` 来实现。例如，`Company name id person resp` 的无警告模式应该是 `Company name _ _ _`，因为你只在后续的匹配代码中使用了第一个模式变量。

对于这个例子，我使用了最简单的一种 match，它只是查看构造器并绑定参数的值。但你可以指定更复杂的模式，其中值的某些内部部分也必须与其他模式进行匹配。使用这种方法，你可以将 `clientName` 中的 match 重写得更加简短，如下所示：

```
clientName :: Client -> String
clientName client = case client of
    GovOrg name -> name
    Company name _ _ _ -> name
    Individual (Person fNm lNm _) _ -> fNm ++ " " ++ lNm
```

这里出现的一个重要问题是，如果没有模式匹配给定的值会发生什么？找出答案的最佳方式是通过一个简单的例子。让我们考虑一个 `companyName` 函数，如下所示：

```
companyName :: Client -> String
companyName client = case client of
    Company name _ _ _ -> name
```

解释器已经警告该模式没有覆盖所有情况，即不是穷尽的。

```
Warning: Pattern match(es) are non-exhaustive
In a case alternative:
    Patterns not matched:
```

## 第 2 章 声明数据模型

```
GovOrg _
Individual _ _
```

将函数应用于一个意外的值会引发异常。这类似于你试图获取一个空列表的头部时所发生的情况。

```
*Chapter2.DataTypes> companyName (GovOrg "NATO")
"*** Exception: Non-exhaustive patterns in case
```

那些在其参数完整定义域上未定义的函数被称为*偏函数*（对应的另一面是*全函数*）。在某些情况下，当没有获得适用的值时，可以返回一个默认值（例如，在 `companyName` 中，如果输入不是 `Company`，则返回 `"unknown"`）。然而，这个问题在实践中非常普遍，以至于 Haskell Platform 已经为此问题打包了一个特殊的数据类型：`Maybe T`。与列表和元组一样，`Maybe` 类型由其持有的值的类型参数化，因此你有 `Maybe Integer`、`Maybe String`、`Maybe [Integer]` 等等。此类型只有两种值：`Nothing`，不带参数，通常表示函数对该特定值没有合理的返回值；以及 `Just v`，它持有一个对应类型的单一值 `v`。让我们重写 `companyName`。

```
companyName :: Client -> Maybe String
companyName client = case client of
    Company name _ _ _ -> Just name
    _ -> Nothing
```

一个有趣的事实是，你可以直接在 `let` 和 `where` 绑定中进行模式匹配。在这种情况下，你只能处理一个模式，但当你知道在特定位置只会出现一种值时，这非常有用。假设你确信在某个时刻你正在处理的客户是一个公司。与其使用下面这个不太清晰的代码：

```
let name = case companyName client of
    Just n -> n
```

你可以写成下面这个简洁得多的版本：

```
let Just name = companyName client
```

常量也是模式，它们匹配精确写入的值。让我们聚焦于一个用于教授编程语言的典型例子：斐波那契数列。第 *n* 个斐波那契数 F(n) 定义为：F(0) = 0，F(1) = 1，对于更大的 *n*，F(n) = F(n-1) + F(n-2)。这很容易用模式和递归来表达。

```
fibonacci :: Integer -> Integer
fibonacci n = case n of
    0 -> 0
    1 -> 1
    _ -> fibonacci (n-1) + fibonacci (n-2)
```

在这个例子中，你隐式地利用了模式按照它们在代码中出现的顺序被检查的事实。这种依赖于顺序的行为可能导致微妙的错误，有时甚至导致程序不终止或耗尽资源。作为练习，重写 `fibonacci` 函数，将最后一个模式放在第一个位置。现在尝试在解释器中测试该函数。你会看到它永远不会终止。

另外，一旦一个模式匹配成功，它就会完全停止尝试其他备选方案，即使进一步的匹配引发了错误。例如，以下两个函数是不等价的：

```
f :: Client -> String
f client = case client of
    Company _ _ (Person name _ _) "Boss" -> name ++ " is the boss"
    _ -> "There is no boss"

g :: Client -> String
g client = case client of
    Company _ _ (Person name _ _) pos ->
        case pos of
            "Boss" -> name ++ " is the boss"
            _ -> "There is no boss"
```

```
*Chapter2.DataTypes> f (Company "A" 5 (Person "John" "Do" Male) "Director")
"There is no boss"

*Chapter2.DataTypes> g (Company "A" 5 (Person "John" "Do" Male) "Director")
"*** Exception: Non-exhaustive patterns in case
```

当值被传递给 `f` 时，第一个模式不匹配，因为 `"Director"` 不等于 `"Boss"`。因此，系统进入第二个黑洞匹配，并认为没有老板。然而，对于 `g`，它首先匹配成一个 `Company`，该值满足这个条件，此时它进入 match 的主体并忘记了其他备选方案。然后，内部的 match 失败，引发了异常。

**注意** 我强烈强调，当 match 主体中发生错误时，模式匹配不会进行回溯。这一点很重要，尤其是如果你来自逻辑编程背景，其中带有回溯的合一更为常见。

你可能已经注意到，大多数 `case` 表达式只是对函数的某个参数进行模式匹配。对于这些情况，Haskell 允许你直接在定义中编码模式。你可以为函数编写多行代码，每一行都针对一个模式进行定义。这种方法创建的代码类似于你编写数学函数的方式。例如，`clientName` 和 `fibonacci` 的新版本如下所示：

```
clientName (GovOrg name) = name
clientName (Company name _ _ _) = name
clientName (Individual (Person fNm lNm _) _) = fNm ++ " " ++ lNm

fibonacci 0 = 0
fibonacci 1 = 1
fibonacci n = fibonacci (n-1) + fibonacci (n-2)
```

在编写练习 2-5 的解决方案时，尝试使用这种新语法。练习 2-5 提供了一组任务，用于练习针对不同类型值（包括客户和时间机器）的模式匹配。

### 练习 2-5. 为你的时间机器寻找完美匹配

这些练习的重点是对你自定义的数据类型进行模式匹配。为了使用列表，请遵循为空情况和一般情况设置不同分支的模式。同时，仔细考虑模式的顺序。之后，在解释器中测试这些函数。

## 第 2 章 声明数据模型

出于统计目的，编写一个函数，返回每种性别的客户数量。你可能需要定义一个辅助数据类型来保存此函数的结果。



每年都有这样一个时候，时间机器会以大幅折扣出售以吸引潜在买家。请编写一个函数，给定一个时间机器列表，将其价格降低一定百分比。使用你在练习 2-4 中定义的 `TimeMachine` 数据类型。

### 列表与元组

在进行前面的练习时，你可能会自然而然地想到一个问题：是否也可以对列表和元组进行模式匹配？因为这样做似乎会让代码更简洁。这确实是可行的，因为列表和元组并不比任何其他用户定义的数据类型更特殊。列表的构造器是 `[]` 和 `(:)`，你可以用它们来进行模式匹配。此外，对列表使用模式匹配可以让你摆脱所有空值检查以及对 `head` 和 `tail` 的调用。

例如，之前定义的 `(+++)` 函数可以重写如下：

```
(+++) :: [a] -> [a] -> [a]
list1 +++ list2 = case list1 of
    [] -> list2
    x:xs -> x:(xs +++ list2)
```

或者直接在函数声明中进行匹配，像这样：

```
[] +++ list2 = list2
(x:xs) +++ list2 = x:(xs +++ list2)
```

注意，在 Haskell 中，对列表进行模式匹配时，习惯使用一个字母或一个小词，后面跟上同一个标识符的复数形式，例如 `x:xs`。

Prelude 中的函数 `null`、`head` 和 `tail` 内部并没有什么特殊魔法；它们可以很容易地通过模式匹配来定义。你能做到吗？

有时，你需要匹配包含多个元素的列表。一个可能需要用到这种匹配的函数是检查整数列表是否已排序。要检查排序数据，需要考虑三种情况。前两种情况是空列表或单元素列表，这些情况总是已排序的。但如果列表中包含多个元素，你需要比较第一个元素和第二个元素，然后检查由第二个及后续元素组成的列表是否已排序。对第二个及后续元素的检查是递归进行的。这样一个 `sorted` 函数的实现如下：

```
sorted :: [Integer] -> Bool
sorted [] = True
sorted [_] = True
sorted (x:y:zs) = x < y && sorted (y:zs)
```

这段代码中仍然存在一些重复：你对 `y:zs` 进行匹配，只是为了之后重新构建它。这种检查某个值是否符合某个模式，但后来又将其作为一个整体使用（而不是使用其组成部分）的情况在 Haskell 代码中十分常见。出于这个原因，Haskell 引入了一种称为 *as 模式* 的语法形式。As 模式允许你在匹配时绑定某个值，同时允许你匹配该值的内部组件。要使用它，你需要将你想要命名的整个模式用括号括起来，并在前面加上用于引用整个模式的变量和 `@` 符号。使用 as 模式针对 `y:zs` 的 `sorted` 新定义如下：

```
sorted [] = True
sorted [_] = True
sorted (x : r@(y:_)) = x < y && sorted r
```

关于列表匹配的最后一点说明：在许多情况下，你有一个乍一看只在非空列表上有意义的函数，例如计算列表中所有元素的和。在大多数情况下，这个函数可以以合理的方式扩展到空列表。例如，你可以将空列表的和赋值为 `0`，因为如果你将这个值加到任何数字上，它都不会改变。像 `0` 这样相对于某个操作（例如求和）可以安全应用的值，被称为该操作的 *中性元素*。我将在[第 3 章](https://doi.org/10.1007/978-1-4842-8581-7_3)讨论折叠时以及[第 4 章](https://doi.org/10.1007/978-1-4842-8581-7_4)讨论幺半群时更详细地介绍这些中性元素。

元组的匹配也很容易。只需使用括号内逗号分隔的组件列表的语法。重写上一节中的 `maxmin` 示例：



