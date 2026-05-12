# 惰性求值与无限结构

在前几章中，我介绍了 Haskell 编程的几个支柱：纯函数式范式以及该语言强类型特性，尽管它仍允许强大的类型构造，如参数多态和类型类。本章将致力于理解 Haskell 独特的求值模型，该模型基于*惰性求值*，以及这种选择带来的影响。

简而言之，*惰性求值*意味着表达式中只有必要的部分会被计算，并且会在最晚的时机进行。例如，如果你有一个像 `head [2+3, 5*7]` 这样的表达式，乘法运算在运行时永远不会执行，因为该值对表达式的结果无关紧要。`head` 只使用列表中的第一个元素。你可能知道，这种求值方式与其他编程语言截然不同。这为一些有趣的新编程习惯用法打开了大门，例如处理无限和循环结构，而无需担心它们的特殊性质。

然而，作为开发者，你也需要意识到这种模型所涉及的权衡，尤其是在内存使用和性能方面。你将看到因 Haskell 代码中的惰性求值而产生的最典型问题，并了解 Haskell 的*严格性*来克服这些问题。严格性注解可用于模式匹配和数据类型声明中。GHC 附带的时空分析器将是发现这些问题的绝佳工具；在本章中，你将学习它的基本用法。

© Alejandro Serrano Mena 2022
A. Serrano Mena，*Practical Haskell*，[`doi.org/10.1007/978-1-4842-8581-7_5`](https://doi.org/10.1007/978-1-4842-8581-7_5#DOI)

### 无限数量的时间机器

首先，你将看到 Haskell 如何在不给开发者增加任何负担的情况下处理无限和循环结构。在本节中，你将直观地了解这类值的声明和用法。下一节将讨论 Haskell 如何能够表示这些信息，从而使代码正常工作。

正如我所提到的，有些类型的时间机器只允许前往历史上的特定年份。但这家商店以始终备有时间机器前往任何时间点而闻名。这里的问题是，世界可能永远不会终结，所以所有时间机器的集合是无限的！让我们声明一个用于存放时间机器的小型数据类型，包含制造商和允许前往的年份。

```haskell
data TimeMachine = TM { manufacturer :: String, year :: Integer }
  deriving (Eq, Show)
```

你可以编写一个函数来返回从年份 `n` 开始的所有时间机器。请注意，这里没有守卫或基本情况来停止更多时间机器的生产。

```haskell
timeMachinesFrom :: String -> Integer -> [TimeMachine]
timeMachinesFrom mf y = TM mf y : timeMachinesFrom mf (y+1)
```

由此，这里是 Timely Inc. 从公元 100 年起制造的所有时间机器：

```haskell
timelyIncMachines :: [TimeMachine]
timelyIncMachines = timeMachinesFrom "Timely Inc." 100
```

现在，如果你在 GHC 解释器中加载该文件，就可以使用内置函数 `take` 获取列表的前几个元素。系统在求值 Timely Inc. 机器时不会陷入任何无限循环。

```haskell
*Chapter5.Infinite> take 3 timelyIncMachines
[TM {manufacturer = "Timely Inc.", year = 100}
,TM {manufacturer = "Timely Inc.", year = 101}
,TM {manufacturer = "Timely Inc.", year = 102}]
```

你也可以尝试查找这些机器中第一台能够在 2021 年之后进行时间旅行的机器。

```haskell
*Chapter5.Infinite> import Data.List
*Chapter5.Infinite Data.List> find (\(TM { year = y }) -> y > 2021) timelyIncMachines
Just (TM {manufacturer = "Timely Inc.", year = 2022})
```

但是，如果你尝试计算列表的长度，或查找一个不存在的元素（在此例中，是一台前往公元 10 年的时间机器），解释器将陷入无限计算，永远不会返回。要终止控制台中的执行，你应该按下 `Ctrl+C`。

```haskell
*Chapter5.Infinite> length timelyIncMachines
-- 永不停止
*Chapter5.Infinite> find (\(TM { year = y }) -> y == 10) timelyIncMachines
-- 永不停止
```

不知何故，Haskell 知道如何处理无限列表，前提是你在运行时只观察它的有限部分。另一方面，对诸如 `length timelyIncMachines` 这样的表达式进行求值会涉及遍历整个列表，因此它不会结束。

无限列表在其他一些情况下也很有用。例如，在之前的章节中，你编写了一个函数，该函数给定一个输入列表，返回一个新的元组列表，其中每个元素都通过其在列表中的位置进行了标记。为此，你使用了 `zip` 函数。

```haskell
*Chapter5.Infinite> (\list -> zip [1 .. length list] list) "abcd"
[(1,'a'),(2,'b'),(3,'c'),(4,'d')]
```

但是要这样做，你必须遍历列表两次，一次是获取其长度，另一次是将两者压缩。更好的做法是记住 `zip` 会在其中一个列表结束时停止。这样，你就可以使用一个无限的数字列表作为 `zip` 的第一个参数。让我们编写一个函数，用于保存从 1 开始的所有数字的列表。

```haskell
allNumbers :: [Integer]
allNumbers = allNumbersFrom 1

allNumbersFrom :: Integer -> [Integer]
allNumbersFrom n = n : allNumbersFrom (n+1)
```

现在你可以轻松地编写相同的函数了。

```haskell
*Chapter5.Infinite> zip allNumbers "abcd"
[(1,'a'),(2,'b'),(3,'c'),(4,'d')]
```

或者更好的是，你可以使用 Haskell 的无限列表区间。符号 `[1 .. ]` 描述了一个从 1 开始直到整数元素末尾的列表（在此例中末尾不存在，因为整数是无限的）。

```haskell
*Chapter5.Infinite> zip [1 .. ] "abcd"
[(1,'a'),(2,'b'),(3,'c'),(4,'d')]
```

**注意**，符号 `[e ..]` 并不一定意味着创建了一个无限列表，而是指该列表将包含所有大于 `e` 的元素。例如，`[False ..]` 等价于编写 `[False, True]`，因为在 `Bool` 类型中顺序是 `False < True`，并且该类型中没有更多元素了。

关于无限列表还有更多技巧。现在让我们看一种定义斐波那契数有趣的方式。如果你还记得前几章的内容，第 *n* 个斐波那契数被定义为第 *n-1* 步和第 *n-2* 步的斐波那契数之和。让我们换个角度来看。假设你已经有了所有斐波那契数的列表。该列表中的第 *n* 个位置保存着第 *n* 个斐波那契数。如果你取该列表的尾部，列表就会向前移动一位；第 *n* 个位置保存着第 *n+1* 个斐波那契数。最后，神奇之处来了：如果你将元素逐个相加，你会得到斐波那契数，但位置移动了两步。这在图 5-1 中进行了描绘。

***图 5-1.** 斐波那契数列表属性的图形化表示*

你可以利用这一点来定义所有斐波那契数的列表。前两个元素将是 0 和 1（这是由定义固定的）。然后，通过将列表与其向前移动一位后的列表逐个元素相加，得到列表的其余部分。这种逐个元素相加的操作正是使用 `zipWith (+)` 所获得的效果。

```haskell
fibonacci :: [Integer]
fibonacci = 0 : 1 : zipWith (+) fibonacci (tail fibonacci)
```

现在，获取第 *n* 个斐波那契数就等同于获取列表中第 n-1 个位置上的元素（与 C 或 Java 一样，列表的索引从 0 开始）。`Data.List` 中的 `(!!)` 函数正是你所需要的函数。

```haskell
*Chapter5.Infinite> import Data.List
*Chapter5.Infinite Data.List> fibonacci !! 20
```



