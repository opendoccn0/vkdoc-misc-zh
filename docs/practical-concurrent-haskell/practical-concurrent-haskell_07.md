# 语言基础  

本节讨论 Haskell 编程的基础知识，但首先你需要理解 Haskell 程序的组成部分。  

- Haskell 程序最重要的层级是一组模块，这些模块允许你控制命名空间并在大型程序中重用软件。  
- 在模块的顶部，是定义不同元素（例如值或数据类型）的声明。  
- 下一层级由表达式表示，它是静态的，代表一个值。这些是 Haskell 编程中最重要的元素。  
- 最后一个层级由词法结构表示，它捕捉文本文件中 Haskell 程序的具体框架。  

值通过表达式求值，表达式具有静态类型。类型系统允许定义新的数据类型以及更多类型的多态（参数多态或特设多态）。  

在 Haskell 中，有几类名称。  

- 值。变量和构造函数的名称  
- 与类型系统关联的元素。类型构造函数、类型变量和类型类的名称  
- 模块。模块的名称  

在命名变量和类型变量时需要注意。这些名称表示标识符，应以小写字母或下划线开头。其他名称应以大写字母开头。  

与所有编程语言一样，允许使用注释。单行注释在注释内容前使用 `--`。多行注释以 `{-` 开头，以 `-}` 结束。以下是示例。  

```
-- 这是单行注释。
{- 这是
多行注释。 -}
```  

建议你已经打开 WinGHCi 窗口。以下示例可以在 WinGHCi 中实现和测试，或者根据你的操作系统（Windows 或 Linux）打开命令提示符或终端进行测试。图 2-1 和图 2-2 展示了启动 GHCi 时窗口的示例。当你打开 GHCi（或 Windows 用户打开 WinGHCi）时，可以看到两行文本，如图 2-1 所示。第一行给出了 GHCi 的模块版本。第二行是 `Prelude>`。这是关于什么的？`Prelude` 代表标准库；它默认被所有模块导入。你可以通过启用 `NoImplicitPrelude` 扩展，或为其编写特定的导入语句来停止导入 `Prelude` 模块。`Prelude` 模块的结构和内部内容可以在 [`https://www.haskell.org/onlinereport/standard-prelude.html`](https://www.haskell.org/onlinereport/standard-prelude.html) 和 [`https://hackage.haskell.org/package/base-4.9.1.0/docs/Prelude.html`](https://hackage.haskell.org/package/base-4.9.1.0/docs/Prelude.html) 找到。  

![A431532_1_En_2_Fig2_HTML.jpg](img/A431532_1_En_2_Fig2_HTML.jpg)  

图 2-2. 从命令提示符启动 GHCi  

![A431532_1_En_2_Fig1_HTML.jpg](img/A431532_1_En_2_Fig1_HTML.jpg)  

图 2-1. WinGHCi 窗口  

## 算术运算  

现在你对 Haskell 语言编程有了一些了解，让我们做一些算术运算。以下是使用算术运算符 `+`、`-`、`*` 和 `/` 的示例。  

```
Prelude> 5 + 3  

Prelude> 175 - 23  

Prelude> 55 * 256  

Prelude> 351 / 3  
117.0  
Prelude> 5 + 3  

Prelude> 175 - 23  

Prelude> 55 * 256  

Prelude> 351 / 3  
117.0  
```  

你可以使用括号组合这些运算符。如果你想使用负数进行运算，应该使用括号——例如 `5 * (-3)`；否则，你会收到一条错误信息。此外，还有一些数学函数，如 `sqrt`、`abs`、`min`、`max` 和 `succ`。  

```
Prelude> 133 * 18 + 5  

Prelude> 133 * (18 + 5)  

Prelude> 374 / (20 - 31)  
-34.0  
Prelude> 3 + sqrt(9)  
6.0  
Prelude> abs(25-100)  

```  

布尔代数也是允许的。`True` 和 `False` 表示两个布尔值。与其他编程语言一样，`&&` 表示布尔与，`||` 表示布尔或，关键字 `not` 表示取反。此外，你可以使用 `==`（等于）或 `/=`（不等于）运算符测试相等性。  

```
Prelude> True && False  
False  
Prelude> False || True  
True  
Prelude> not True  
False  
Prelude> (True || False) && (not True)  
False  
Prelude> 100 == 100  
True  
Prelude> 100 /= 100  
False  
```  

**注意：** `True` 和 `False` 值以大写字母开头。  

当你使用算术运算符或布尔运算符时，运算符的左侧和右侧应具有相同的类型；否则，你会收到一条错误信息。  

```
Prelude> 2 + 2  

Prelude> "xy" == "xy"  
True  
Prelude> 2 + "xyz"  
:26:1: error:  
• No instance for (Num [Char]) arising from a use of '+'  
• In the expression: 2 + "xyz"  
In an equation for ‘it’: it = 2 + "xyz"  
Prelude> True && 5  
:29:9: error:  
• No instance for (Num Bool) arising from the literal '5'  
• In the second argument of '(&&)', namely '5'  
In the expression: True && 5  
In an equation for 'it': it = True && 5  
Prelude> 3 == "xy"  
:30:1: error:  
• No instance for (Num [Char]) arising from the literal '3'  
• In the first argument of '(==)', namely '3'  
In the expression: 3 == "xy"  
In an equation for 'it': it = 3 == "xy"  
```  

在前面的示例中，`+` 运算符也期望右侧是一个数字，而 `&&` 运算符期望右侧是一个布尔值。相等性只能在两个相同类型的项之间进行验证。该示例测试了两个字符串之间的相等性，这是成功的，而测试了一个数字和一个字符串之间的相等性，由于它们类型不同，因此出现了错误信息。不过，当对不同类型的项进行运算时，也有一些例外情况。这就是发生隐式转换的时候。例如，允许使用整数值和浮点数值进行加法运算，因为整数可以转换为浮点数。示例如下。  

```
Prelude> 3 + 2.5  
5.5  
```



#### 对偶、三元组与更多

如果想给变量设置特定的值或表达式，请使用关键字 `let`。设置值之前无需声明变量。在 Haskell 中，一旦为变量赋予了某个值，就不能在同一程序中更改该值。这类似于数学问题中的情况——在同一问题中，变量不能改变其值。Haskell 中的变量是不可变的。以下进阶示例表明，如果给一个变量设置两个值，将会报错。

```
Prelude> let x = 4
Prelude> x
4
Prelude> let y = "abc"
Prelude> y
"abc"
```

当你确定需要组合的值的数量时，元组会非常有用。元组用圆括号表示，其中的元素用逗号分隔；元组中的元素不必是同类型的，可以包含不同类型的数据。

```
Prelude> let pair = (2, "orange")
Prelude> pair
(2,"orange")
```

正如前面示例所示，我们的元组是一个对偶，包含两个不同类型的元素：一个数字和一个字符串。元组缺乏灵活性，因为每个具有特定大小和类型的元组本身就代表了一种类型。因此，无法为元组编写通用的函数。例如，如果你想向元组中添加一个元素，就需要为包含两个元素的元组编写一个函数，再为包含三个元素的元组编写一个函数，以此类推。只有当元组的各个分量可以进行比较时，你才能对元组进行比较。

```
Prelude> let fstTuple = ("apple", 2, True)
Prelude> let sndTuple = ("orange", 3, True)
Prelude> fstTuple == sndTuple
False
Prelude> let trdTuple = ("green", False)
Prelude> fstTuple == trdTuple
<interactive>:53:13: error:
• Couldn't match expected type ‘([Char], Integer, Bool)’
with actual type ‘([Char], Bool)’
• In the second argument of ‘(==)’, namely ‘trdTuple’
In the expression: fstTuple == trdTuple
In an equation for ‘it’: it = fstTuple == trdTuple
```

有两个重要的函数 `fst` 和 `snd`，它们专门应用于特定类型的元组——即对偶。顾名思义，`fst` 返回对偶的第一个元素，`snd` 返回对偶的第二个元素。在 Haskell 中，调用函数的方式是写出函数名，后面跟上用空格分隔的参数。

```
Prelude> fst trdTuple
"green"
Prelude> snd trdTuple
False
Prelude> fst (5, True)
5
```

#### 列表

列表与元组类似。它们的主要区别在于，列表是同质的数据结构，即所有元素都必须属于同一类型。例如，你可以有一个整数列表或一个字符列表，但不能在同一个列表中混合不同类型。列表用方括号表示，元素之间用逗号分隔。字符串实际上就是字符列表，所以字符串 `"Haskell"` 实质上就是列表 `['H', 'a', 's', 'k', 'e', 'l', 'l']`。你可以对列表应用各种函数。由于字符串是字符列表，因此也可以对字符串应用许多函数。

```
Prelude> [1, 2, 3] ++ [4, 5]
[1,2,3,4,5]
Prelude> "functional" ++ " programming"
"functional programming"
```

`++` 表示将左侧列表与右侧列表（两个列表元素类型相同）进行连接。当两个列表被连接时，会完全遍历左侧列表，然后将右侧列表的元素添加到第一个列表的末尾。如果左侧列表有很多元素，这个过程可能会耗费一些时间。显而易见，将一个元素添加到列表开头要快得多。要向列表开头添加元素，可以使用 cons 运算符（`:`）。

```
Prelude> 1:[2,3,4]
[1,2,3,4]
Prelude> 'A':" flower"
"A flower"
```

备注

在第二个例子中，字符放在单引号内，字符串放在双引号内。

如果你想提取特定索引位置的元素，请使用 `!!`。注意所选索引：如果索引大于元素数量，或者是负数，你将收到一条错误消息。列表的第一个索引是 0。一个列表可以包含其他列表，遵循以下规则：这些子列表的长度可以不同，但类型必须相同。

```
Prelude> [2,4,6,8,10] !! 4
10
Prelude> [2,4,6,8,10] !! 6
*** Exception: Prelude.!!: index too large
Prelude> [2,4,6,8,10] !! -5
<interactive>:64:1: error:
Precedence parsing error
cannot mix ‘!!’ [infixl 9] and prefix `-' [infixl 6] in the same infix expression
Prelude> [[1,2], [3], [4,5,6]]
[[1,2],[3],[4,5,6]]
```

如果列表中的元素可以进行比较，那么列表之间也可以进行比较。比较时，先对比左侧列表的第一个元素和右侧列表的第一个元素，如果相等，则继续对比第二个元素，依此类推。

```
Prelude> [1,2,3] > [1,2] 
True
Prelude> [1,2,3] < [-1,6,7]
False
```

Haskell 中有很多实用的列表函数，例如 `length`、`head`、`tail`、`init`、`last`、`maximum`、`minimum`、`sum`、`product`、`reverse`、`take`、`drop`、`elem`、`null` 等等。图 2-3 直观展示了函数 `head`、`tail`、`init` 和 `last` 的结果。

![A431532_1_En_2_Fig3_HTML.gif](img/A431532_1_En_2_Fig3_HTML.gif)

图 2-3. 函数 head、tail、init 和 last 的结果的直观表示

```
Prelude> length [1,2,3,4,5]
5
Prelude> head [1,2,3,4,5]
1
Prelude> tail [1,2,3,4,5]
[2,3,4,5]
Prelude> init [1,2,3,4,5]
[1,2,3,4]
Prelude> last [1,2,3,4,5]
5
Prelude> minimum [1,2,3,4,5]
1
Prelude> maximum [1,2,3,4,5]
5
Prelude> reverse [1,2,3,4,5]
[5,4,3,2,1]
Prelude> sum [1,2,3,4,5]
15
Prelude> drop 3 [1,2,3,4,5]
[4,5]
Prelude> take 2 [1,2,3,4,5]
[1,2]
Prelude> elem 6 [1,2,3,4,5]
False
```

备注

空列表是 `[]`。它在几乎所有处理列表的递归函数中都被广泛使用。注意，`[]` 和 `[[]]` 是不同的东西，因为前者是空列表，而后者是一个非空列表，其元素是一个空列表。



### 源代码文件

在实践中，源代码并非直接在 GHCi 中编写，而是使用源代码文件。Haskell 源代码文件的扩展名为 `.hs`。假设你有一个名为 `Main.hs` 的文件，其中包含如下源代码。

```
main = print (fibo 5)
fibo 0 = 1
fibo 1 = 1
fibo n = fibo (n-1) + fibo (n-2)
```

这段源代码实现了一个计算特定索引处斐波那契数的函数。目前，请暂且接受这个函数本身的样子；我们将在下一小节对其加以解释。让我们回顾一下如何计算斐波那契数：`F(0) = 0`，`F(1) = 1`，`F(n) = F(n-1) + F(n-2)`，其中 `n > 1`。

现在，让我们回到源代码文件。文件可以保存在任何位置，但如果工作目录与当前目录不同，你需要在 GHCi 中使用 `:cd` 命令切换到该目录，操作如下。

```
Prelude> :cd C:\Users
```

要将文件加载到 GHCi 中，请使用 `:load` 命令。

```
Prelude> :load Main
```

加载模块后，你可以观察到提示符已更改为 `*Main>`，这表明当前表达式上下文是 `Main` 模块。现在，你可以编写包含在 `Main.hs` 中定义的函数的表达式。

```
*Main> fibo 17
```

加载模块时，GHC 通过查找文件 `M.hs` 或 `M.lhs` 来发现包含模块 `M` 的文件名。因此，通常模块的名称应与文件名相同；否则，GHCi 将无法找到它。不过，有一个例外：当你使用 `:load` 命令加载文件时，或者在启动 `ghci` 时指定，你可以提供文件名而非模块名。如果指定的文件存在，它将被加载，并且该文件可以包含任意数量的模块。如果你试图在单个文件中使用多个模块，将会遇到错误，并被视为一个问题。这其实是件好事，因为在同一目录下如果有多个同名模块 `M`，你不能将它们都命名为 `M.hs`。

如果你忘记了保存源代码文件的路径，可以按以下方式查找。

```
ghci -idir1:...:dirn
```

如果你对当前的源代码文件进行了修改，则需要重新编译它。重新编译的命令是 `:reload`，后跟文件名。

### 函数

你从本节开始就一直在使用函数；例如，所有算术运算符都是带有两个参数的函数，或者说是应用于列表的函数。现在，是时候定义我们自己的函数了。我们以来自上一小节的函数为例。要运行一个函数，你需要编写函数名，后跟参数，参数之间用空格分隔。参数不需要加括号。

你还没有用过 `return` 关键字。这是因为 Haskell 没有 `return` 关键字；一个函数代表一个单一的表达式，而不是一系列语句。函数的结果就是该表达式的值。不过，Haskell 确实有一个名为 `return` 的函数，但它与其他编程语言中的含义不同。

让我们编写一个简单的计算幂的函数。

```
Prelude> pow a b = a ^ b
Prelude> pow 2 10
```

函数具有类型，可以使用 `:type` 命令查看。

```
Prelude> :type pow
pow :: (Num a, Integral b) => a -> b -> a
```

作为副作用，会引入对全局状态的依赖以及函数的行为。例如，考虑一个使用全局参数但不改变其值并返回它的函数。当某段代码改变了该变量的值时，会以特定方式影响函数，这就产生了副作用；尽管我们的函数不会改变全局变量的值，该变量被视为常量。如果某个变量在作用域之外被引用，那么该变量的值是在函数定义时获取的。

副作用通常是函数的不可见结果。在 Haskell 中，函数没有副作用，因为它们仅依赖于显式参数。这类函数被称为纯函数。具有副作用的函数被称为非纯函数。

```
Prelude> :type writeFile
writeFile :: FilePath -> String -> IO ()
```

Haskell 的类型系统不允许混合纯代码和非纯代码。

#### if-else

与其他编程语言一样，Haskell 也有 `if-else` 语句。它的语法非常简单。让我们编写一个返回两个值中较大值的函数。

```
Prelude> maximum a b = if a > b then a else b
maximum :: Ord t => t -> t -> t
Prelude> maximum 5 6
```

Haskell 的一个重要方面是缩进。你需要留意代码的组织方式。例如，如果你在 `.hs` 文件中编写 `maximum` 函数，它应该像下面这样。

```
maximum a b = if a > b
then a else b
```

现在，让我们回到我们的函数。单词 `maximum` 代表函数名，`a` 和 `b` 是参数。参数后面的 `=` 表示接下来是函数的实现。然后，你比较两个参数并返回其中较大的那个。

`if-else` 语句包含三个要素：

-   一个谓词，它代表跟在 `if` 关键字后面的 `Bool` 表达式
-   `then` 关键字，后面跟一个表达式，当 `if` 后面的表达式为 `True` 时求值
-   `else` 关键字，后面跟另一个表达式，当 `if` 后面的表达式为 `False` 时求值

`then` 和 `else` 后面的两个表达式被称为分支。它们必须是相同的类型；否则，编译器/解释器会报错。下面的示例是错误的，因为 `10` 和 `"abc"` 类型不同。

```
If expression then 10
Else "abc"
```

在 Haskell 中，不允许使用没有 `else` 部分的 `if-else` 语句，因为它是一门基于表达式的编程语言。

### 递归

递归非常重要，因为许多函数都是递归的，它代表了一种函数调用自身的方式。让我们回顾一下前面的例子：计算斐波那契数的函数。例如，如果你调用

```
fibo(4) = fibo(3) + fibo(2) = (fibo(2) + fibo(1)) + (fibo(1) + fibo(0)) = ((fibo(1) + fibo(0)) + 1) + (1 + 0) = ((1 + 0) + 1) + 1 = (1 + 1) + 1 = 2 + 1 = 3
```

如你所见，`fibo(4)` 调用了 `fibo(3)` 和 `fibo(2)`，依此类推。函数中那些未用递归定义的元素被称为边界条件。它们极其重要，因为它们是摆脱递归所需的条件。

递归是 Haskell 的基础元素之一，因为它向我们展示了某物是什么，而不是如何计算。同时，它取代了 `for` 和 `while` 循环。

## 类型

变量是表达式的名称。当一个变量与一个表达式关联时，在当前作用域内该表达式不能被改变，但你允许使用这个变量来代替所关联的表达式。换句话说，变量标识了一个内存位置，该位置在不同时间可以有不同的值。

### 简单类型 vs. 多态类型

简单值是指只有一种类型的值。更多关于类型的讨论将在“数据类型”部分进行。

多态值是指可以有多种类型的值。这是 Haskell 一个非常有用且常用的特性。主要有两种多态类型：参数多态和特设多态。



#### 参数多态

当变量拥有多种类型，且其值可以是这些类型变量被具体类型替换后得到的任意类型时，就产生了参数多态。这意味着对类型变量没有任何约束。最简单、最典型的例子就是恒等函数。

```
Identity :: a -> a
```

这里的 `a` 可以被替换为任意类型，无论是像 `Int`、`Double`、`Char` 这样的简单类型，还是列表类型。因此，对于 `a` 而言，不存在任何类型约束。

参数多态类型的值对无约束的类型变量一无所知，因此无论其具体类型为何，它都应该以相同的方式运行。这一特性被称为参数性（parametricity），尽管它具有局限性，但却非常有用。

#### 特设多态

当一个变量根据其在特定时刻的行为来选择其类型时，就产生了特设多态，因为它是针对每种类型的具体实现。一个简单的例子是 `+` 函数。编译器需要知道它是用于整数相加还是两个浮点数相加。

在 Haskell 中，通过类型类（type classes）或类实例（class instances）系统来避免歧义。例如，要比较两个对象，你需要指定 `==` 运算符的行为。在 Haskell 中，重载扩展到了值；例如，一个 `lowerLimit` 变量可以因其用途而具有不同的值。如果它指向的是 `Int` 类型，其值可能是 `–2147483648`；如果指向 `Char` 类型，其值可能是 `'\NUL'`。

## 类型类

在 Haskell 中，你可以识别出以下类型特征：强类型、静态类型和自动推断。

Haskell 的强类型系统确保了程序不包含因表达式对编译器无意义而产生的错误。

当程序被编译时，编译器在执行代码之前就知道每个值的类型。这是由静态类型系统保证的。同时，当你编写不同类型的表达式时，你会收到错误信息。通过结合强类型和静态类型，类型错误不会在运行时发生。

```
Prelude> 2 + "5"
<interactive>:28:1: error:
• No instance for (Num [Char]) arising from a use of '+'
• In the expression: 2 + "5"
In an equation for 'it': it = 2 + "5"
```

在编译时，每个表达式的类型都是已知的。如果你在数字和布尔值之间编写加法符号，你会收到错误信息。在 Haskell 中，每个事物都有类型。Haskell 的一个优点是它具备类型推断，通过它可以隐式推断出类型。所以，如果你写一个数字，你不需要明确指定它是一个数字。

强类型和静态类型带来了安全性，而类型推断则让 Haskell 变得简洁，因此你拥有一种既安全又富有表现力的编程语言。

## 函数类型

在 Haskell 中，函数是有类型的。当你编写函数时，你可以给它们一个显式声明，这在处理复杂函数时很有帮助。如果你想声明一个函数，可以按如下方式操作。

```
getMax :: [Int] -> Int
```

其含义很直观。在上面的例子中，`getMax` 函数从一个整数列表中返回最大值。`::` 符号后面跟的是函数的定义域（参数类型），而 `->` 表示结果类型。

如果你有一个带多个参数的函数，可以按如下方式操作。

```
addition :: Int -> Int -> Int
```

这里有一个 `addition` 函数，它计算两个整数的和。前两个 `Int` 表示参数的类型，它们用 `->` 符号分隔，最后一个 `Int` 表示结果类型。

建议函数编写时带上显式声明；但如果你不确定，也可以只编写函数，然后使用 `:t` 或 `:type` 命令检查其类型。

## 数据类型

以下是一些基本的数据类型。

*   `Int`：有符号的固定宽度整数。其取值范围并非固定，取决于系统（32/64 位），但 Haskell 保证 `Int` 至少为 28 位。
*   `Integer`：无大小限制的整数。`Integer` 类型比 `Int` 占用更多空间且性能稍低，但它能带来更可靠的正确结果。实践中，它比 `Int` 用得少。
*   `Double`：浮点数。通常，双精度浮点数以 64 位表示，使用系统的原生浮点表示法。
*   `Char`：Unicode 字符。
*   `Bool`：布尔代数中的值。只有两个可能的值：`True` 和 `False`。

与其他编程语言不同，Haskell 没有明确的字符串数据类型。字符串实际上是字符列表。

如果你想检查一个值或表达式的类型，只需使用 `:t` 命令，后面跟上该值或表达式，示例如下。

```
Prelude> :t 5.3
5.3 :: Fractional t => t
Prelude> :t "abcd"
"abcd" :: [Char]
Prelude> :t (5 < 2)
(5 < 2) :: Bool
```



## 输入/输出（IO）机制

GHCi 能做的事情远不止计算简单的表达式。当一个表达式的类型是 `IO a`（其中 `a` 为某种类型）时，GHCi 会将其作为 `IO` 计算来执行。本质上，一个类型为 `IO a` 的值代表一个动作，当它被执行时，其结果类型为 `a`。

```
Prelude> length "Haskell"
Prelude> 100/2
50.0
```

当表达式的类型是泛型时，它会被具体化为 `IO a`。

```
Prelude> return True
True
```

表达式的求值结果会在以下条件满足时被打印：

- 它代表 `Show` 的一个实例
- 它的类型不是 `()`

为了理解下面的例子，有必要了解 `do` 标记法。通过使用 `do`，这种标记法（指令）提供了单子（monad）语法的一种替代方案。

下面的例子涉及 IO，并且你将计算的值视为动作。值得一提的是，`do` 可以成功地应用于任何单子。

`>>` 运算符的工作方式与 `do` 标记法中的相同。我们来考虑下面的例子，它由一系列不同的动作组成。

```
putStr "How" >>
putStr " " >>
putStr "is with programming in Haskell?" >>
putStr "\n"
```

下面的例子可以使用 `do` 标记法重写。

```
do putStr "How"
putStr " "
putStr "is with programming in Haskell?"
putStr "\n"
```

正如你所见，指令序列几乎与任何命令式语言相匹配。在 Haskell 中，如果所有动作都在同一个单子中，你可以将它们连接起来。在 `IO` 单子的上下文中，你正在实现的动作可能包括写入文件、打开网络连接等等。

以下是在 Haskell 代码中逐步转换的过程。

```
do action1
action2
action3
```

变为

```
action1 >>
do action2
action3
```

依此类推，直到 `do` 块为空。

除了表达式，GHCi 也接受语句，但这些语句必须位于 `IO` 单子中。因此，一个名称可以绑定到某个值或函数，以便在不同的表达式或语句中进一步使用。语句的语法与 `do` 表达式的语法相同。

```
Prelude> x <- return "abc"
Prelude> print x
"abc"
```

前面的语句 `x <- return "abc"` 可以被“转换”为：执行 `return "abc"` 并将结果链接到变量 `x`。之后，该变量可以在其他语句中使用；例如，用于打印。

当 `-fprint-bind-result` 开启时，语句的结果会在以下条件满足时被打印：

- 该语句不代表一个绑定，或者它是对单个变量的绑定（`v <- e`）。
- 变量的类型不表示多态性或 `()`，但它表示一个 `Show` 实例。

也可以使用 `let` 语句进行绑定。

```
Prelude> let y = 10
Prelude> y
10
```

单子绑定（monadic bind）的一个特点是它是严格的；也就是说，表达式 `e` 会被求值。当使用 `let` 时，表达式不会立即求值。

```
Prelude> let z = error "这是一条错误信息。"
Prelude> print z
*** Exception: 这是一条错误信息。
CallStack (from HasCallStack):
error, called at :18:9 in interactive:Ghci8
```

另一个重要点是，你可以直接在提示符下编写函数。

```
Prelude> f x a b = a*x + b
Prelude> f 3 5 2
17
```

然而，当处理复杂函数时，这会有点不便，因为函数的实现必须在一行内完成。

```
Prelude> f a | a == 0 = 0 | a < 0 = -a | a > 0 = a
Prelude> f 100
100
Prelude> f (-324)
324
Prelude> f 0
0
```

但 Haskell 提供了一个解决方案。可以使用 `:{` 和 `:}` 命令将实现分成多行。

```
Prelude> :{
Prelude| f a
Prelude| | a == 0 = 0
Prelude| | a < 0 = -a
Prelude| | a > 0 = a
Prelude| :}
```

如果在求值或执行语句时发生异常，这些异常会被捕获，并且它们的消息会被打印出来，正如你在前面的例子中看到的那样。

当您下次加载或重新加载文件时，临时绑定将丢失，因此无法继续使用。但是，当使用 `:module` 命令（将在下一节讨论）切换到其他位置后，这些绑定可以再次使用。如果你需要了解所有绑定，可以使用以下命令。

```
Prelude> :show bindings
x :: [Char] = "abc"
y :: Num t => t = _
it :: Num t => t = _
z :: a = _
```

如果启用了 `+t`，你可以找到每个变量的类型。

```
Prelude> :set +t
Prelude> let (x:xs) = [1..]
x :: Integer
xs :: [Integer]
```

另一种可能性是，当 GHCi 识别出一个语句未终止时，允许在多行上进行编写。这通过 `:set +m` 命令启用。最后一行是空行，用于标记多行语句的结束。

```
Prelude> :set +m
Prelude> let a = 100
Prelude|
```

如果你想在同一个 `let` 命令中将值绑定到多个变量，应该按如下步骤操作：

```
Prelude> :set +m
Prelude> let a = 154887
Prelude|     b = 547
Prelude|
```

对于多行语句，你可以使用 `do`。各个语句之间用分号分隔。右花括号 `}` 标记多行语句的结束。

```
Prelude> do {
Prelude| print b
Prelude| ;print b²
Prelude| }
547
299209
Prelude>
```

多行语句可以按如下方式中断。

```
Prelude> do
Prelude| print a
Prelude| ^C
Prelude>
```

Haskell 有一个特殊的变量，叫做 `it`，它接收在 GHCi 中输入的表达式（当然，该表达式不应是绑定语句）的值。

```
Prelude> 2*3
6
Prelude> it+5
11
```

你需要记住，表达式必须具有从 `Show` 实例化而来的类型；否则，你会收到一条错误信息。

```
Prelude> head
:14:1: 错误:
• 没有 (Show ([a0] -> a0)) 的实例，源于对 'print' 的使用
（也许你还没有给函数提供足够的参数？）
• 在一个交互式 GHCi 命令的语句中: print it
```

请注意，每次发生新的表达式求值时，`it` 变量都会改变其值，之前的值将会丢失。

Haskell 允许通过 `getArgs` 函数使用命令行参数，该函数使用 `:main` 命令传递给主函数。

```
Prelude> main = System.Environment.getArgs >>= print
Prelude> :main abc xyz
["abc","xyz"]
Prelude> :main abc "xyz pq"
["abc","xyz pq"]
Prelude> :main ["abc", " xyz pq "]
["abc","xyz pq"]
```

任何函数都可以使用 `-main-is` 或 `:run` 命令调用。

```
Prelude> abc = putStrLn "abc" >> System.Environment.getArgs >>= print
Prelude> xyz = putStrLn "xyz" >> System.Environment.getArgs >>= print
Prelude> :set -main-is abc
Prelude> :main abc "xyz pq"
abc
["abc","xyz pq"]
Prelude> :run xyz ["abc","xyz pq"]
xyz
["abc","xyz pq"]
```



## 模块

本节介绍理解本书其余部分所需的符号和信息。

重要的是要认识到，Haskell 中的模块服务于两个方向，并具有特定目的：控制命名空间和创建抽象数据类型。这对于理解在云和大数据环境中开发的复杂应用程序非常重要。

如果从技术角度来看模块，模块是一个以 `module` 关键字开头的非常大的声明。考虑以下示例，该示例展示了一个名为 `Tree` 的模块。

```
module Tree (Tree(Leaf, Branch), fringe) where
data Tree a                       = Leaf a | Branch (Tree a) (Tree a)
fringe :: Tree a -> [a]
fringe (Leaf x)    = [x]
fringe (Branch left right) = fringe left ++ fringe right
```

以下示例取自 [`https://www.haskell.org/tutorial/modules.html`](https://www.haskell.org/tutorial/modules.html) 上的官方文档，该文档提供了最佳解释。它可以作为可以在分布式环境中实现的不同任务的原型。前一个例子中的一个重要操作是 `++` 中缀运算符，它连接左右两个列表。为了将 `Tree` 模块导入到另一个模块中，请遵循以下代码片段。

```
module Main (main) where
import Tree (Tree((Leaf, Branch), fringe)
main = print(fringe(Branch(Leaf 1)(Leaf 2)))
```

导入模块和从模块导出的各种项目称为实体。观察导入声明中的显式导入列表。如果省略它，将导致导入从 `Tree` 导出的所有实体。

### `:load/:reload`

如您所知，Haskell 的默认模块是 `Prelude`。您可以通过使用 `:load` 命令导入另一个模块来更改它。追加后，它会自动导入到与最后加载的模块相对应的作用域中。为确保 GHCi 导入模块的解释版本，您可以在加载时添加一个星号，例如 `:load *modulename`。

```
Prelude> :load Main.hs
Compiling Main             ( Main.hs, interpreted )
*Main>
```

现在，您可以使用涉及已加载模块元素的表达式。模块名称旁的星号表示该模块代表了来自提示符的表达式完整的顶层作用域。如果没有星号，则只能观察到模块的导出。

### `:module`

`:module` 命令也允许操作作用域。如果 `module` 关键字后面跟着 `+`，则添加模块；如果后面跟着 `-`，则移除模块。如果没有 `+` 或 `-`，则当前作用域将被 `:module` 命令后面的模块替换。

使用 `module` 比使用 `import` 命令带来更多好处。主要便利之处在于：

- 通过 `*` 运算符打开完整的顶层作用域。
- 可以移除不需要的模块。

### `:import`

`:import` 命令用于添加模块。

```
Prelude> import Data.Char
Prelude> toUpper 'a'
'A'
```

要查看所有导入的模块，请使用 `:show imports` 命令。

```
Prelude> import System.IO
Prelude> :show imports
import Prelude -- implicit
import Data.Char
import System.IO
```

如您所见，`Prelude` 是隐式导入的，但它可以被显式的 `Prelude` 导入所替代。

当作用域中有多个模块时，可能会出现名称冲突。在这种情况下，Haskell 会提醒您。

如您所见，有两种方法可以将模块引入作用域：使用 `:module`/`import` 或使用 `:load`/`:reload`。尽管如此，这两种方法在模块的集合上存在显著差异。

- 加载的模块集合，使用 `:load`/`:reload` 更改，并使用 `:show modules` 查看。
- 提示符下作用域内的模块集合，使用 `:module`/`import` 更改，在 `:load`/`:reload` 后立即生效，并使用 `:show imports` 查看。

在以下情况下，可以将模块添加到作用域中（通过 `:module`/`import`）：

- 该模块已加载。
- 该模块属于 GHCi 已知的包。

在任何其他情况下，都会报错。

### 用作片段和中缀的运算符

在 Haskell 中，有两种用于函数调用的表示法：前缀表示法和中缀表示法。通常使用前缀表示法：函数名称后跟参数。中缀表示法是函数名称位于其参数之间。请注意，中缀表示法可用于具有两个参数的函数。如果函数有两个以上的参数，则中缀表示法会变得不方便且难以理解。

最著名的中缀函数是运算符。众所周知，算术运算符接受两个参数，因此默认情况下它们是中缀的。但是，如果您在一行开头以括号括起算术运算符，后跟两个参数，那么它就变成了前缀函数。

```
Prelude> (+) 4 5

Prelude> (*) 10 10
```

无论如何，有一种方法可以对普通函数使用中缀表示法。这是通过将函数名称放在 `` ` `` 符号之间来完成的，如下所示。

```
Prelude> let concatPrint x y = putStrLn $ (++) x y
Prelude> concatPrint "a" "b"
ab
Prelude> "a" `concatPrint` "b"
ab
```

对于中缀运算符的不完全应用，有一种特定的语言结构。广义上讲，当您使用一个运算符时，它的行为类似于一个接收一个参数的函数，而另一个参数则放在运算符缺失的那一侧。

- (`4^`): 左侧等同于 (`^`) 4，或更正式地说是 `\a -> 4 ^ a`
- (`⁴`): 右侧等同于 `flip` (`^`) 4，或更正式地说是 `\a -> a ^ 4`

函数片段化非常有用，因为它允许您编写一个函数，而无需给该函数起特定的名称；例如：

- (`1+`): 将值递增 1 的函数
- (`2*`): 将值加倍的函数
- (`'\t':`): “制表符”函数

减号运算符不能构成右片段，因为它会在 Haskell 语言中被解读为一元否定。`Prelude` 的 `subtract` 函数就是为了这个原因而提供的。

### 局部声明

在 Haskell 中，可以使用局部声明。这是通过使用 `let` 关键字来完成的，它将特定值绑定到变量；例如：

```
Prelude> let a = -5 + 1 in a + 10
```

这等价于：

```
{
int a = -5 + 1;
... a + 10 ... ;
}
```

在 Haskell 中，变量接收一个无法更改的值。

### 部分应用

当调用一个函数时缺少一些参数，您实际上得到了另一个函数。这可以被看作是某种“欠载”，但具体的术语是部分应用。例如，让我们考虑幂函数。它接受两个参数：底数和指数。如果您有一个程序只使用无理数 `e` 作为底数，您可以定义一个只接受一个参数（即指数）的新函数，如下所示。

```
Prelude> powE x = (exp 1) ^ x
powE :: (Integral b, Floating a) => b -> a
Prelude> powE 5
148.41315910257657
```

当您具有许多参数的复杂函数，但大多数时候并没有使用所有参数时，这非常有用。

您需要注意一个重要方面：函数本身并不是部分的；您只是部分应用了一个函数。



#### 模式匹配

在模式匹配中，你需要指定数据可能符合的模式，然后检查哪些模式匹配，最后按照模式指示对数据进行操作。一个函数可以针对不同模式拥有多种实现，这种方法能带来组织清晰、简洁且易于阅读的代码。模式匹配可用于任何数据类型。以下是一个测试数字是否为零的函数示例（该函数写在一个名为 `Main.hs` 的文件中）。

```
main = testInteger 5
testInteger 0 = print "zero"
testInteger x = print "not zero"
```

在更改工作目录后，进入 `GHCi`。

```
Prelude> :load Main
[1 of 1] Compiling Main             ( Main.hs, interpreted )
Ok, modules loaded: Main.
Prelude> testInteger 0
"zero"
Prelude> testInteger 6
"not zero"
```

当函数包含模式时，会从上到下进行检查。一旦找到匹配项，就会选择对应的实现。参数“-5”符合第二个模式，因此会打印相应的消息。你也可以使用 `if-else` 语句，但不妨想象一下，如果一个函数包含多分支的 `if-else`，代码会是什么样子。假设你编写一个函数，根据作为参数的数字打印颜色的名称，如下所示。如果你不使用模式，那么多分支的 `if-else` 将变得难以理解。

```
color 1 = print "green"
color 2 = print "blue"
color 3 = print "red"
color 4 = print "orange"
color x = print "any color"
```

下面给出一些参数示例。

```
Prelude> color 1
"green"
Prelude> color 5
"any color"
Prelude> color (-100)
"any color"
```

你需要特别注意模式的顺序。如果你将最后一个模式放在第一位，那么始终会输出“any color”，因为任何数字都会匹配 `x`。

如果函数不包含通用模式，而你调用它时传入的参数不符合任何模式，那么你将收到一条错误消息（在删除函数的最后一行后）。

```
Prelude> color (-100)
*** Exception: Main.hs:(3,1)-(6,24): Non-exhaustive patterns in function color
```

你可以在参数为元组的函数中使用模式；例如，在 `xOy` 坐标系中有两个点，你想计算它们之间的距离。首先，回顾一下欧几里得距离的公式：给定两个点 `A(x [1], y [1])` 和 `B(x [2], y [2])`，距离 `AB` 由公式 `![$$ AB=\sqrt{{\left({x}_1-{x}_2\right)}²+{\left({y}_1-{y}_2\right)}²} $$](img/A431532_1_En_2_Chapter_IEq1.gif)` 给出。你可以这样实现：

```
distance x y = sqrt((fst x - fst y)² + (snd x - snd y)²)
```

或者，如果使用模式，则可以写成：

```
distance2 (x1,y1) (x2, y2) = sqrt((x1 - x2)² + (y1 - y2)²)
```

在 Haskell 中，已经有一些预定义的函数可以返回一对中的第一个或第二个分量。但如果你要处理三元组呢？你可以自己编写函数。

```
firstElement :: (a, b, c) -> a
firstElement (x, _, _) = x
secondElement :: (a, b, c) -> b
secondElement (_, y, _) = y
thirdElement :: (a, b, c) -> c
thirdElement (_, _, z) = z
```

下划线（`_`）表示该位置可以放置任何值。

#### 守卫

当你想要测试一个或多个值的某个属性是否为真或假时，可以使用守卫。当然，你也可以使用 `if` 语句，它与守卫类似，但守卫更易于阅读，并且与模式配合良好。以下是一个根据参数数字输出星期几名称的示例。

```
dayOfWeek day
| day == 1 = print "Monday"
| day == 2 = print "Tuesday"
| day == 3 = print "Wednesday"
| day == 4 = print "Thurday"
| day == 5 = print "Friday"
| day == 6 = print "Saturday"
| day == 7 = print "Sunday"
| otherwise = print "The week has only 7 days. Please, choose an integer between [1, 7]."
```

守卫由管道符号（`|`）表示。本质上，它是一个布尔表达式。表达式按出现顺序逐一求值。如果结果为 `True`，则执行相应的指令；否则，继续求值下一个表达式，直到找到结果为 `True` 的表达式。例如，如果你用 3 调用上述函数，首先求值 `day == 1`（结果为 `False`）；然后求值 `day == 2`（同样为 `False`）；接着求值 `day == 3`（结果为 `True`），因此使用对应的指令。

当存在多分支的 `if-else` 语句时，守卫非常有用。想象一下如果使用 `if-else`，代码会是什么样子。通常，最后一个守卫是 `otherwise`，它涵盖了前面守卫中未明确列出的所有可能性。例如，如果你将数字 8 作为参数传递给我们的函数会怎样？当然，一周中没有第八天，因此结果是 `"The week has only 7 days. Please choose an integer between [1, 7]."`。那参数 100 呢？或者 0？或者 –5？当然，它们都包含在最后一个守卫中。如果所有守卫的求值结果都是 `False`（即未包含 `otherwise` 的情况），那么你将收到一条错误消息（在删除最后一行后）。

```
Prelude> dayOfWeek 10
*** Exception: Main.hs:(7,1)-(14,28): Non-exhaustive patterns in function dayOfWeek
```

守卫可以写在同一行，但会难以阅读。此外，使用守卫的函数可以有任意数量的参数。

### 实例声明

实例声明的形式如下。

```
instance (assertion_1, ..., assertion_n) => class type_1 ... type_m where ...
```

实例声明包含两部分。

*   上下文：`=>` 的左侧
*   头部：`=>` 的右侧

当 `GHCi` 解决一个约束时，它会尝试通过实例声明头部的初始化，将每个实例声明与该约束进行匹配。假设你有以下语句：

```
instance ctx1 => C Int a     where ...
instance ctx2 => C a   Bool  where ...
```

隐式地，`GHCi` 知道恰好有一个实例应匹配它试图解决的约束。

#### 头部的规则

实例头部有一些规则。

*   第一条规则。`-XTypeSynonymInstances`，它允许为类型同义词定义类型类的实例。
*   第二条规则。`-XFlexibleInstances`，它允许使用实例头部中的任意封装类型来定义类型类的实例。

这些规则在使用时会变得不那么严格。

使用 [`-XTypeSynonymInstances`](https://downloads.haskell.org/%7Eghc/8.0.1/docs/html/users_guide/glasgow_exts.html#ghc-flag--XTypeSynonymInstances) 时，实例的头部可以使用类型同义词。以下代码是正确的。

```
Type Pt x = (x, x)
Instance C (Pt x) where ...
```

使用 [`-XFlexibleInstances`](https://downloads.haskell.org/%7Eghc/8.0.1/docs/html/users_guide/glasgow_exts.html#ghc-flag--XFlexibleInstances) 时，头部可以提及任意嵌套类型。此标志隐含了前一个标志。

#### 上下文的规则

[`-XFlexibleContexts`](https://downloads.haskell.org/%7Eghc/8.0.1/docs/html/users_guide/glasgow_exts.html#ghc-flag--XFlexibleContexts) 根据实例声明的上下文调整了一个规则，该上下文应具有 `C a` 格式（`a` 是出现在头部中的类型变量）。更具体地说，此标志允许在实例声明的上下文中对格式为 `(C t1 … tn)` 的类施加约束，但不会干扰关于相等性的限制。

实例声明应遵守实例终止规则。



### 实例终止规则

`-XUndecidableInstances` 允许定义可能导致类型检查器无法终止的实例。

以下是具体规则。

- 对于来自类型上下文的每个类约束：
    1.  一个类型变量在约束中出现的次数不应多于在头部中出现的次数。
    2.  约束中的构造器和变量数量更少。
    3.  约束不得提及类型函数。
- 对于类的任何函数依赖，右侧的每个类型变量都应出现在替换映射的左侧。

这些条件确保了类型解析过程的终止。在每一层规约中，问题都会至少减少一个构造器。

### 其他列表

在上一节中，您只使用了有限列表，但在 Haskell 中，由于惰性求值特性，列表可以是无限的。以下列表表示一个从 10 开始的无限整数列表。

```
[10..]
```

注意

可以通过 `CTRL+C` 命令中断求值。

如果您想要一个包含前 50 个整数的列表，您不需要逐个写出它们；只需这样操作：

```
Prelude> [1..50]
```

这种方法称为区间（range），它以简洁的方式枚举列表中的元素（因为它遵循一个枚举规则！）。

```
Prelude> ['a'..'e']
"abcde"
Prelude> [5,10..50]
5,10,15,20,25,30,35,40,45,50
```

不过，枚举规则应该是直观的。您不能通过编写 `[1,3,9,27..50]` 来获取所有小于 50 的 3 的幂。要使元素按降序排列，只写 `[50..1]` 是不够的；您应该写成 `[50,49..1]`。

Haskell 允许在浮点数上使用区间，但这并不精确；结果往往与预期不符。

在下一个示例中，您编写两种方法来获取前五个 2 的倍数。

```
Prelude> [2,4..5*2]
2,4,6,8,10
Prelude> take 5 [2,4..]
[2,4,6,8,10]
```

有三个函数可以创建无限列表：`cycle`、`repeat` 和 `replicate`。

```
Prelude> take 4 (cycle [1, 2])
[1,2,1,2]
Prelude> take 2 (cycle "Haskell")
"HaskellHaskell"
Prelude> take 5 (repeat 2)
[2,2,2,2,2]
Prelude> replicate 5 2
[2,2,2,2,2]
```

您知道在数学中，集合可以使用谓词来定义。一个简单的例子是 `A = {3x | x ∈ N, x < 7}`。对于这个集合，`3x` 称为输出；`x` 代表变量；`N` 代表正整数集；`x < 7` 代表谓词。获取这个集合的一个简单方法是编写 `take 7 [0,3..]`，但您也可以按如下方式进行。

```
Prelude> [3*x | x <- [0..6]]
[0,3,6,9,12,15,18]
```

这种列表表示法被称为列表推导式。

现在，让我们使用更多谓词。如果您想要 100 到 150 范围内 5 的倍数，可以按如下方式进行。

```
Prelude> [x | x <- [100..150], x `mod` 5 == 0]
[100,105,110,115,120,125,130,135,140,145,150]
```

### 数组

Haskell 允许使用数组，它只有一个构造器 `Array`。与任何数据结构一样，它们是不可变的，因此无法改变值。尽管如此，它确实可以“修改”一个数组，但这意味着它创建了一个具有新特性的新数组，而不会改变原始数组。

#### 不可变数组

不可变数组属于 `Data.Array.IArray` 模块。对它们执行的操作与对 `Array` 执行的操作相同。

#### 可变数组

可变数组属于 `Data.Array.IO` 模块。它们允许通过原地更新的元素进行操作。属于 `IO` 单子的数组具有 `create`、`update` 和 `query` 函数。

```
import Data.Array.IO
main = do myArray <- newArray (1,5) 20 :: IO (IOArray Int Int)
a <- readArray myArray 1
writeArray myArray 1 25
b <- readArray myArray 1
print (a,b)
```

上述代码构建了一个包含五个元素的数组，所有元素的初始值都是 20。接着，它读取第一个索引处的元素并更改它，然后再次读取它。最后一步，它打印包含初始值和新值的元组。

另一种可变数组属于 `Data.Array.ST` 模块，它允许从 `ST` 单子中使用可变数组。

```
import Control.Monad.ST
import Data.Array.ST
oldNewValue = do myArray <- newArray (1,5) 20 :: ST s (STArray s Int Int)
a <- readArray myArray 1
writeArray myArray 1 25
b <- readArray myArray 1
return (a,b)
main = print $ runST oldNewValue
```

上述代码本质上与前面的示例做相同的事情，但使用了不同的方法。

除了这两种类型的数组外，还有其他类型属于以下模块：`Data.Array.Diff`、`Data.Array.Unboxed` 和 `Data.Array.Storable`。

### 有限映射

有限映射（或简称为映射）代表了函数式编程中的查找表。在命令式编程中，哈希表等同于 Haskell 中的映射。它有多种形式（键和值）。当使用映射时，您需要导入 `Data.Map` 模块。

```
import Data.Map
daysOfWeek = fromList
[ ("M",  "Monday")
, ("T",  "Tuesday")
, ("W",  "Wednesday")
, ("Th",  "Thursday")
, ("F",  "Friday")
, ("S",  "Saturday")
, ("Su",  "Sunday") ]
```

可以使用 `toList` 将映射转换为列表。

```
Prelude> toList daysOfWeek
[("F","Friday"),("M","Monday"),("S","Saturday")
,("Su","Sunday"),("Th","Thursday"),("T","Tuesday")
,("W","Wednesday")]
```

如您所见，顺序并没有保持。

如果您只需要键，可以使用 `keys` 命令；如果您只需要值，可以使用 `elems` 命令。

```
Prelude> keys daysOfWeek
["F","M","S","Su","Th","T","W"]
Prelude> elems daysOfWeek
["Friday","Monday","Saturday","Sunday","Thursday","Tuesday","Wednesday"]
```

您也可以使用 `lookup` 函数在映射中搜索某个值，如下所示。

```
Prelude> Data.Map.lookup "W" daysOfWeek
"Wednesday"
```

这里使用 `lookup` 函数的长版本是因为在 `Prelude` 中也存在一个 `lookup` 函数，您需要消除歧义，以便 GHCi 知道该使用哪个函数。

### 布局原则与规则

本节简要讨论 xmonad 和 wxHaskell。

#### xmonad

以下内容出现在 Haskell 社区官方网站（[`xmonad.org/about.html`](http://xmonad.org/about.html)）上：

> xmonad 是一个用于 X Window 系统的平铺窗口管理器，使用 Haskell 实现、配置并可动态扩展。本演示旨在证明，通过利用纯函数式数据结构、富有表现力的[类型系统](https://en.wikipedia.org/wiki/Type_system#Type%20system)、扩展的静态检查以及基于属性的测试，那些以副作用为主的软件也可以达到您对 Haskell 所期望的精确性和效率。此外，我们还描述了将 Haskell 用作应用程序配置和扩展语言的方法。

如前所述，xmonad 是一个用于类 Unix 系统的动态窗口管理器。它使用 Haskell 编写，能够自动排列窗口，并允许任意数量的工作区和浮动窗口。此外，它支持多个屏幕，每个屏幕都有自己的工作区。大多数元素都可以自定义。

`xmonad` 可以通过以下包之一进行安装。

- `xmonad`：标准包
- `xmonad-contrib`：使用来自第三方的不同算法、设置等
- `xmonad-git` 或 `xmonad-contrib-git`：面向开发者的包（包含额外的依赖项）

`xmonad` 非常强大。它在云计算中也有应用，因为它可以作为大数据工程的窗口管理器。



### wxHaskell

`wxHaskell` 是一个为 Haskell 语言（使用 C++ 编写）打造的紧凑且原生的图形用户界面（GUI）库，开发者可以借此使用函数式语言创建图形界面。有许多基于 `wxHaskell` 开发的应用，包括 Dazzle、hsReversi、GeBoP、Proxima、Functional Forms、HCPN 以及 HpView。

以下示例代码用于创建一个框架及其中的菜单。

```
fr <- frame [text := "Main Window", clientSize := sz 600 600]
pnl <- panel f []
mainMenu <- menuPane [text := "File"]
openItem <- menuItem timerMenu [text :="Open..."]
saveItem <- menuQuit timerMenu [help := “Save"]
```

### 关于列表的最终说明

模式匹配是列表处理中一个非常重要的方面。

```
Prelude> let xs = [(-1, 0), (54,-23), (2,1), (15,-8), (5,12), (0,1)]
xs :: (Num t1, Num t) => [(t, t1)]
Prelude> [x+y | (x,y) <- xs]
[-1,31,3,7,17,1]
```

如果模式匹配失败，则会转向下一个组件。

列表本身可用于模式匹配。可以将内容与空列表 `[]` 进行匹配，也可以匹配任何包含 `[]` 的模式。实际上，`[1,2,3]` 是 `1:2:3:[]` 的一种表示形式，因为你首先将 3 添加到空列表，然后添加 2，最后添加 1，从而得到 `[1,2,3]`，所以你实际上使用了前一种模式。这代表了 `x:xs` 模式，它将 `x` 元素添加为 `xs` 列表的头部。`x:xs` 模式被广泛使用，尤其是在递归函数中。请注意，当你在模式中使用 `:` 符号时，它应用于至少包含一个元素的列表。

例如，如果你想将前两个组件链接到两个变量，并将剩余元素链接到另一个变量，可以使用 `x:y:ys`。这种匹配仅适用于至少包含两个组件的列表。

我们来实现一个自定义函数，用于获取列表的头部元素。

```
headFunction :: [x] -> x
headFunction [] = error "The list in empty."
headFunction (a:_) = aChecking if it works:
```

以及一些参数示例。

```
Prelude> headFunction [1,2,3,4]
1
Prelude> headFunction ['a', 'b']
'a'
```

让我们看一下这个例子。它使用了 `error` 函数，该函数接受一个参数和一个字符串。当这个错误发生时，程序会崩溃，并输出作为参数给出的字符串信息。

现在，让我们显示一个列表的前两个元素。

```
elements :: (Show a) => [a] -> String
elements [] = "The list has no elements."
elements (a:[]) = "The only element of the list is " ++ show a
elements (a:b:[]) = "The only two elements of the list are " ++ show a ++ " and " ++ show b
elements (a:b:_) = "The list has more than 2 elements, but the first are " ++ show a ++ " and " ++ show b
```

该函数覆盖了所有情况：空列表、只有一个元素的列表以及有多个元素的列表。请记住，`a:[]` 等价于 `[a]`，而 `a:b:[]` 等价于 `[a,b]`，但你**不能**将 `a:b:_` 写为带方括号的形式。

现在，让我们使用模式和递归来编写我们自己的长度函数。

```
lengthFunction [] = 0
lengthFunction (_:xs) = 1 + lengthFunction xs
```

让我们测试一下这个函数。

```
Prelude> lengthFunction []
0
Prelude> lengthFunction [1,2,3]
3
Prelude> lengthFunction "abc"
3
```

一种特殊的模式是 `as` 模式。它代表了一种根据模式拆分元素的方法，并将其链接到名称上，但同时保留对整个元素的引用。这是通过在模式前使用 `@` 来实现的；例如，`ys@(y:z:zs)`。这与 `y:z:zs` 匹配的元素相同，但你可以获取整个列表 `ys`。

## 高级类型

到目前为止，你已经使用了许多数据类型，例如 `Bool`、`Int` 和 `Char`，但 Haskell 允许我们定义自己的数据类型。这是通过使用 `data` 关键字来完成的。

```
Prelude> data BoolValue = False | True
data BoolValue = False | True
```

假设你想通过给出边长来表示一个三角形：`(15, 5.3, 12.7)`，但这个三元组可能代表任何东西。但如果要表示一个正方形呢？它是由边长定义的。因此，你需要一个更通用的类型，例如 `Figure`。

```
data Figure = Triangle Float Float Float | Square Float
```

`Triangle` 的值构造器包含了三个 `Float` 类型的元素。同样，`Figure` 也可以是 `Square`，它仅由一个 `Float` 类型的变量定义。

```
Prelude> data Figure = Triangle Float Float Float | Square Float
data Figure = Triangle Float Float Float | Square Float
Prelude> :t Triangle
Triangle :: Float -> Float -> Float -> Figure
Prelude> :t Square
Square :: Float -> Figure
```

接下来，让我们计算这两种图形的周长。

```
perimeter :: Figure -> Float
perimeter (Triangle a b c) = a + b + c
perimeter (Square a) = 4 * a
```

让我们观察一下，周长函数的类型是 `Figure`。你选择了 `Figure`，因为它是一个类型；而 `Triangle` 或 `Square` 则不是。现在，我们来计算一个三角形和一个正方形的周长。

```
Prelude> perimeter $ Triangle 5 6 7
18.0
Prelude> perimeter $ Square 12.5
50.0
```

你通过使用 `$` 符号告诉 Haskell 要计算哪个图形的周长。如果你希望我们的数据类型派生自 `Show` 类型类，可以这样做：

```
data Figure = Triangle Float Float Float | Square Float deriving (Show)
```

现在，你可以在 `GHCi` 中输入这个。

```
Prelude> Square 5
Square 5.0
```

你可以使用之前定义的数据类型来定义一个新的数据类型。假设你有一个名为 `Data` 的数据类型，它接受三个 `Int` 分别表示年、日、月。现在，你想定义一个新的数据类型 `User`，它包含两个元素：一个 `Int` 类型的 id 和 `Data` 类型的出生日期。

```
Prelude> data Data = Int Int Int deriving (Show)
data Data = Int Int Int
Prelude> data Person = Int Data
data Person = Int Data
```

我们定义的数据类型可以导出到模块中，包括相关的函数。

```
module Figures
( Figure(..)
, perimeter
) where
```

通过 `Figure(..)`，你已经将 `Figure` 的值构造器放入了模块中，因此当这个模块被导入时，它可以对 `Triangle` 和 `Square` 进行任何操作。



### 单子

要给单子下定义有点困难。简而言之，单子提供了一种将操作串联起来的方式。原则上，你所要做的就是编写执行层级，然后使用一个绑定函数（称为 `>>=`）将它们连接起来。这些调用可以写入绑定运算符，或者作为一种语法使用，从而强制编译器调用该函数。绑定函数的目的是将当前步骤的结果传递到下一步。这被称为恒等单子。但其他单子必须在此基础之上有所作为，才算得上是好的单子。事实上，每个单子都以自己的方式实现绑定函数，而你可以编写一个在执*行步骤之间执行特定操作的函数。以下是一些单子的例子。

* 失败单子。如果每一步都被标记为成功或失败，你可以进行绑定，仅在上一步成功时才执行下一步；因此，如果某一步的结果是失败，整个序列将自动取消，无需任何额外检查。
* 错误或异常单子。允许我们实现自定义的异常。
* 列表单子。每一步都有多个结果，绑定函数会应用于这些结果，将每个结果传递到下一步。这就在每个产生多结果的地方实现了循环。

其他有用的单子包括 `Maybe` 单子、`Failure` 单子、`Reader/Writer` 单子以及 `State` 单子。

一个单子有三个重要组成部分：

* 类型构造器 `m`
* 函数 `return`
* 绑定运算符 `>=`

以下展示了如何使用 `Maybe` 单子。

```
return :: x -> Maybe x
return a  = Just a
(>>=)  :: Maybe x -> (x -> Maybe y) -> Maybe y
m >>= g = case m of
Nothing -> Nothing
Just a  -> g a
```

`Maybe` 代表单子。值通过 `return` 经由 `Just` 引入。如果 `m` 存在某个值，则将函数 `g` 应用于该值，然后结果返回给 `Maybe` 单子。

单子与云计算非常契合。

### 其他高级技术

本节讨论高阶函数。在 Haskell 中，一个函数可以将另一个函数作为参数，或者将另一个函数作为结果返回。这类函数被称为高阶函数。它们在解决程序问题或议题时非常强大。

Haskell 中的每个函数都只接受一个参数。这是怎么回事？假设你想通过应用 `min` 函数来获取 2 和 3 之间的最小值。这个函数以 2 作为参数，返回一个值；然后，这个得到的值再（同样应用 `min` 函数）与 3 进行比较。以下是等价的。

```
Prelude> min 2 3

Prelude> (min 2) 3
```

如果一个函数调用时提供的参数太少，它就会变成部分应用。

现在让我们编写一个将另一个函数作为参数的函数。你编写一个返回 10 与另一个值之间最小值的函数。

```
Prelude> minTen x = min 10 x
Prelude> minTen 5
```

中缀函数在使用片段时可以进行部分应用。你可以使用括号来实现这一点。

```
Prelude> multiplyTwo = (*2)
Prelude> multiplyTwo 3
```

如果你调用 `multiplyTwo`，它等同于 `3*2`，或 `(*2) 3`。

在下面的语句中，我们展示了一种将一个函数作为参数并应用两次的方式。

```
fTwo f x = f (f x)
```

前面的例子使用了括号，因为它们是必不可少的。首先，将 `f` 应用于 `x`，然后再应用一次 `f`，但第二次的输入结果是 `f x`。

以下是对 `fTwo` 函数的调用。

```
Prelude> fTwo (*2) 3
```

在前面的例子中，你可以看到高阶函数在复杂应用中非常有用。接下来，让我们编写一个函数，它连接列表，然后将一个函数应用于所有元素。

```
joinAndFunction _ [] _ = []
joinAndFunction  _ _ [] = []
joinAndFunction  f (a:as) (b:bs) = f a b : joinAndFunction  f as bs
Prelude> joinAndFunction (*) [1,2,3] [1,2,3]
[1, 4, 9]
```

通过这种方式，单个高阶函数可以以多种方式使用，带来许多好处。

#### map、filter、takeWhile

`map` 函数以函数和列表作为参数。它将函数应用于列表的每个元素。

```
map _ [] = []
map f (x:xs) = f x : map f xs
Prelude> map snd [('a', 'b'), ('c', 'd')]
"bd"
```

另一个有用的函数是 `filter`。它以返回布尔值（即谓词）的函数以及列表作为参数。它返回满足谓词条件的元素。

```
filter _ [] = []
filter p (x:xs)
| p x       = x : filter p xs
| otherwise = filter p xs
```

`map` 和 `filter` 函数可以用列表解析来替代。

`takeWhile` 函数以谓词和列表作为参数。它在谓词保持为 `True` 时返回元素。它在谓词变为 `False` 的第一个元素处停止。

```
Prelude> sum (takeWhile (<5000) [n³ | n <- [1..], even (n³)])
```

上面的代码计算小于 5000 的偶数立方数之和。

#### Lambda

本质上，lambda 是未命名的函数，创建出来只使用一次。通常，它们在高阶函数中使用，并放在括号内。此外，你可以在它们内部使用模式匹配。区别在于，一个参数不能有多个模式。

以下是一个例子。

```
Prelude> addNo a b c = a + b + c
Prelude> addNo 3 4 5
```

## 总结

本章涵盖了使用者和程序员理解本书其余部分所需的主要基础。内容包括以下主题。

* 快速概述面向对象编程和函数式编程的主要优缺点
* Haskell 和函数式编程中使用的基本元素
* 算术运算
* 对偶、三元组、列表、单子等概念的介绍
* 高阶函数中的高级技术



