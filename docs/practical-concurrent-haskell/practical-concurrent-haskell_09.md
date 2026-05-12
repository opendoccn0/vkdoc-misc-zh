# 求值过程中使用的策略

在编程语言中，求值策略代表了一组规则，用于对表达式进行求值或计算。参数传递给函数的方式就是求值策略的一个特例。

求值策略主要有两种：

- **严格策略**，其中参数在被应用之前就被计算出来。
- **非严格策略**，其中参数仅在需要时才被计算，即按需计算。

第二类也称为惰性求值，主要用于函数式编程，特别是 Haskell 编程语言。

本章的第一节通过一个简单示例展示了惰性求值如何使用可约表达式（redexes）。下一节将讨论在 Haskell 中用于确定性并行的 `Strategies` 库，该库引入了扫描族函数和骨架。

## 可约表达式与惰性求值

用于执行 Haskell 程序代码的最重要技术之一是惰性求值。它有很多优点，但如果使用不当，可能会带来内存方面的问题。

在 Haskell 中，程序通过表达式求值来执行。求值过程中使用了一种称为图归约的技术。它避免了表达式求值过程中的重复步骤。让我们来看一个例子。

```
upSquare c = c*c
```

上述函数可以用诸如 `2+3` 这样的参数来调用。

```
upSquare (2+3)
```

求值过程如下：根据函数定义，`c` 变为 `c = 2+3`：

```
upSquare (2+3)
=> (2+3)*(2+3)
```

然后，对 `+` 和 `*` 运算符进行求值。

```
(2+3)*(2+3)
=>5*(2+3)
=>5*5
=>25
```

在上述示例中，相同的步骤被执行了多次；即 `2+3` 被求值了两次，尽管它们是相同的。为了避免这些无用的求值，你可以应用一种称为图归约的技术。这意味着表达式可以表示为图，如图 4-1 所示。

![A431532_1_En_4_Fig1_HTML.gif](img/A431532_1_En_4_Fig1_HTML.gif)

图 4-1. 以图形表示的表达式

在图 4-1 中，蓝色部分（左侧）代表函数，绿色部分（右侧）代表该函数的参数。类似地，表达式在内存中借助指针来表示。所有已定义的函数都链接到一个归约规则。对于我们的示例，该规则如图 4-2 所示。

![A431532_1_En_4_Fig2_HTML.gif](img/A431532_1_En_4_Fig2_HTML.gif)

图 4-2. 归约规则

带有标签 `x` 的圆圈用于替换子图。对于 `*` 运算符函数，只有一个子图，因为参数的值相同。如果你经常使用这种子图，就可以防止无用的操作。

一个可约表达式代表一个符合某条规则子图。一个可约表达式可以被归约；也就是说，被关注的对（focused pair）会根据规则进行更新。图 4-3 中显示的 `upSquare` 示例中的可约表达式有：`upSquare` 可以被归约，或者 `+` 运算符函数可以被归约。

![A431532_1_En_4_Fig3_HTML.gif](img/A431532_1_En_4_Fig3_HTML.gif)

图 4-3. `upSquare` 的可约表达式

第一步，让我们对 `upSquare` 函数应用归约，然后，我们对 `+` 的可约表达式求值，得到如图 4-4 所示的序列。

![A431532_1_En_4_Fig4_HTML.gif](img/A431532_1_En_4_Fig4_HTML.gif)

图 4-4. `upSquare` 的归约过程

它在每个阶段更新了彩色的可约表达式。在倒数第二个图中，我们引入了一个新的可约表达式，对应于乘法规则。结果是 25。

如果图中没有可以归约的表达式，那么归约过程就结束了，我们就得到了结果。表达式的最后一种形式称为范式，它代表了求值过程的结果。在我们的例子中，图 4-5 显示了结果。

![A431532_1_En_4_Fig5_HTML.gif](img/A431532_1_En_4_Fig5_HTML.gif)

图 4-5. `upSquare(2+3)` 的结果

每个表达式都有一个图。例如，通过操作 `9:10:11:[]` 得到的列表（该列表处于范式，因为没有其他东西可以归约了），其关联的图如图 4-6 所示。

![A431532_1_En_4_Fig6_HTML.gif](img/A431532_1_En_4_Fig6_HTML.gif)

图 4-6. 获取列表 `[9,10,11]` 的步骤

如果一个图是有限的并且没有循环，那么它就处于范式。由于递归，可能会出现循环或无限的情况。



在 Haskell 中，当表达式达到范式时，求值并不总是结束。有一种特殊的范式称为弱头范式（WHNF）。如果图形的最顶层节点是一个构造器，则该图形处于 WHNF。例如，图 4-7 中的表达式 `(2+3) : []` 就处于 WHNF 形式，因为它的根是列表构造器 `(:)` 的一个实例，但由于第一个参数包含一个可化简表达式，因此它不处于范式。

![A431532_1_En_4_Fig7_HTML.gif](img/A431532_1_En_4_Fig7_HTML.gif)

图 4-7. WHNF 形式示例

不处于 WHNF 的图形称为未求值表达式，或称 thunk。即使表达式处于 WHNF，构造器的参数也可能是未求值的表达式。以下代码片段就是一个很好的例子。

```
Prelude> onesList = 1 : onesList
```

`onesList` 是一个通过将数字 1 与自身相加（因此变成无限）而得到的列表。即使关联的图形拥有一个最顶层构造器，其参数也是一个未求值的表达式。

通常，表达式中包含更多的可化简表达式。由此引出一个自然的问题：它们按什么顺序被归约？

许多编程语言采用**及早求值**策略，这意味着函数的参数会先被归约至范式，然后函数本身再被归约。然而，Haskell 并未采用这种技术。在 Haskell 中，求值技术是**惰性求值**，这意味着最顶层的函数会先被求值。如有必要，它会求值函数的某些参数。让我们考虑实现逻辑与功能的 `logicalAnd` 函数。

```
logicalAnd :: Bool -> Bool -> Bool
logicalAnd True x = x
logicalAnd False x = False
```

此函数包含两条归约规则：一条用于第一个参数为 `True` 的情况，另一条用于第一个参数为 `False` 的情况，如图 4-8 所示。

![A431532_1_En_4_Fig8_HTML.gif](img/A431532_1_En_4_Fig8_HTML.gif)

图 4-8. `logicalAnd` 函数的归约规则

`logicalAnd ('x' == 'y') ('a' == 'b')` 表达式如图 4-9 所示。

![A431532_1_En_4_Fig9_HTML.gif](img/A431532_1_En_4_Fig9_HTML.gif)

图 4-9. `logicalAnd ('x' == 'y') ('a' == 'b')` 的求值过程

函数的参数都是可化简表达式。函数的第一个参数验证第一个参数是否能匹配 `True` 构造器。因此，惰性求值的下一步是归约第一个参数，如图 4-10 所示。

![A431532_1_En_4_Fig10_HTML.gif](img/A431532_1_En_4_Fig10_HTML.gif)

图 4-10. 惰性求值与归约规则

最后一个参数不再被验证，因为我们已得到一个可化简表达式。惰性求值总是尝试归约最顶层的节点；因此，使用 `logicalAnd` 的定义，我们得到 `False`，如图 4-11 所示。

![A431532_1_En_4_Fig11_HTML.gif](img/A431532_1_En_4_Fig11_HTML.gif)

图 4-11. `logicalAnd ('x' == 'y') ('a' == 'b')` 的最终结果

此时处于范式，因此归约过程停止，并得到结果。

注意

如果表达式会终止，则应用惰性求值得到的结果与应用及早求值得到的结果绝不相同；否则，及早求值可能会发散，但惰性求值仍可能返回一些局部信息。

在 Haskell 中，求值过程并非在“幕后”绘制图形，而是使用一种称为 STG（无脊柱、无标签、G-机器）的模型来归约图形。

## Haskell 中的并行策略

在 Haskell 中，有许多实现确定性并行的技术。`Strategies` 库提供了通过分块、求值控制以及火花（sparking）来控制粒度的方法。

火花（spark）代表 Haskell 运行时系统中工作的最小单元。它绑定到一个可以被求值的 thunk。当没有可运行的线程时，运行时系统过程会从一个称为火花池的环形缓冲区中选择火花。即使火花未被求值，计算也不会卡住。正常的调度流程不会等待一个尚未求值的火花，因为其求值正在进行中。由于 Haskell 使用惰性求值，对列表的操作并不要求对整个列表进行求值。`Strategies` 库允许你指定期望的输入求值级别。

编译程序时，并非必须使用 `-threaded` 标志。GHC 运行时系统可以提供关于内部事件日志记录细节的数据。这可以与诸如 ThreadedScope 等优秀的性能分析工具结合使用。让我们使用以下选项编译一个程序：

```
ghc --make -threaded -eventlog -rtsopts -O2 myprogram.hs
```

`eventlog` 用于分析事件，`rtsopts` 设置运行时选项。

让我们以斐波那契数列为例，用三种不同的方式编写它。

```
nfibo :: Integer -> Integer
nfibo n | n  Integer
efibo n | n  Integer
sfibo n | n < 2 = 1
sfibo n = withStrategy strat nf1 + nf2
where nf1 = nfibo(n-1)
nf2 = nfibo(n-2)
strat v = do rpar nf1; rse1 nf2; return v
```

`Eval` 单子和 `Strategies` 非常接近。`Strategies` 执行了更强大的抽象，以缓解由调节粒度带来的问题。它强制由用户进行求值。

```
type Strategy a = a -> Eval a
using :: a -> Strategy a -> a
x `using` s = runEval (s x)
withStrategy :: Strategy a -> a -> a -> a
withStrategy s x = runEval (s x)
```

在上面的代码中，`using` 和 `withStrategies` 在逻辑上是等价的。它们提供了语法糖。`Strategies` 库可以被视为 `Eval` 单子的扩展，它拥有语法糖并能控制求值顺序。

在前述斐波那契函数实现中，很难确定 `sfib` 将如何执行，因为 `rpar` 策略不提供对求值过程的任何保证；它用于提醒运行时系统，如果不存在需要调度的可运行线程，则优先处理 thunk。


好的，作为一名高级文档工程师和翻译员，我将严格按照您提供的注意事项和示例，将给定的英文文本翻译成专业、通顺的中文。

---


### 扫描族

有一个名为 `scan` 的重要函数族，它能够实现并行化。让我们来看一个使用 `Strategies` 的实现，该实现来源于 Oscar Andersson 和 Yanling Jin 所著的 *《Haskell 并行策略教程》*。

```
scanP :: (Num a, NFData a) => Int -> (a -> a -> a) -> [a] -> [a]
scanP d f list = concat reducedList
where
scanList = map (scanl1 f) (chunk d list) `using` parList rdeepseq
reducedList = reduce f scanList
strat v = do rpar reducedList; return v
reduce :: (a-> a -> a) -> [[a]] -> [[a]]
reduce f [ ] = [ ]
reduce f x:[ ] = [x]
reduce f x:y:xs= x : reduce f (map (f $ last x) y : xs)
chunk :: Int -> [a] -> [[a]]
chunk _ [ ] = [ ]
chunk n xs = as : chunk n bs where (as, bs) = splitAt n xs
```

以下是 `Strategies` 最核心的构建块，其中 `` `using` `` 函数利用一个策略来评估表达式。

```
x `using` s = runEval ( s x)
parList :: Strategy a -> Strategy [a]
```

`parList` 是该库中最简单的策略之一，因为它并行地评估列表中的每一个元素（作为火花），评估方式由特定策略规定。在我们的例子中，控制权保留在 reduce 阶段，因此没有利用 `Strategies` 中内置的粒度。接下来，我们使用 `Strategies` 内置的分块功能。

```
scanList = map (scanl1 f) (chunk d list) `using` parListChunk 4 rdeepseq
```

另一个重要的策略是 `rdeepseq`。首先，让我们看一下一个特殊的类型类 `NFData`。它增加了一个限制，即类型 `a` 的每个参数都必须被求值为范式，因此它不能应用于表达式上的其他归约。广义上讲，未被求值的 thunk 不会保留，因为当表达式处于范式时，它已被求值。

`rdeepseq` 是一个强制将表达式求值到范式的函数，这使得 Haskell 成为一种更严格的语言。正如你所见，`rpar` 策略将求值留给火花工具，而 `rseq` 仅求值那些处于 WHNF 的表达式。

`rdeepseq` 函数也可以在顺序方法中使用。

```
evalList :: Strategy a -> Strategy [a]
```

`evalList` 代表了顺序方法中 `parList` 的类似物。

如果使用得当，这些技术可以提供强大的算法。

### 骨架

策略的另一个用途是定义骨架，因为它们为分布式计算模式提供了高层次的抽象。以下是来自 Mustafa Kh Aswad 的原创文章 *《在格拉斯哥并行 Haskell 中进行架构感知并行编程》* 中一个典型的分治示例，其中使用策略将算法与并行性分离开来。

```
divConq :: (a -> b)
-> a
-> (a -> Bool)
-> (b -> b -> b)
-> (a -> Maybe (a,a))
-> b
divConq f arg threshold combine divide = go arg
where
go arg =
case (divide arg) of
Nothing -> f arg
Just (l0, r0) -> combine l1 r1 `using` strat
where l1 = go l0
r1 = go r0
strat x = do r l1; r r1; return x
r | threshold arg = rseq
| otherwise = rpar
```

`divConq` 函数将主问题（非平凡问题）拆分为相同类型的子问题，然后将 `f` 模式应用于每个子问题。接下来，合并子问题的结果以获得最终结果。子部分 `l1` 和 `r1` 的火花由 `strat` 编码，`threshold` 管理并行度。并行度根据参数返回。如果不再进行拆分，则返回 `False`。

接下来，`mergesort` 展示了分治骨架是如何工作的。`sort` 函数使用经典的 Haskell 函数合并两个列表，然后进行排序。

```
sort :: Ord a => [a] -> [a] -> [a]
sort [ ] yl = yl
sort xl [ ] = xl
sort xl@(x:xs) yl@(y:ys)
| x  y = y : sort xl ys
mergeSort :: Ord a => [a] -> [a]
mergeSort [ ] = [ ]
mergeSort [x] = [x]
mergeSort xs = sort (mergeSort xs1) (mergeSort xs2)
where (xs1, xs2) = splitAt (length xs `div` 2) xs
```

下面的代码表示了使用前述骨架并行实现的 `mergesort`。

```
mergeSort_dc :: Ord a => Int -> [a] -> [a]
mergeSort_dc thres xs = divConq f xs threshold combine divide
where
f :: Ord a => [a] -> [a]
f x = x
threshold :: [a] -> Bool
threshold x = length x  Maybe ([a], [a])
divide x = case (splitAt (length x `div` 2) x) of
([ ], x2) -> Nothing
(x1, [ ]) -> Nothing
res -> Just res
```

## 总结

本章涵盖了求值过程中使用的主要策略，包括以下主题：

-   可约表达式与惰性求值
-   Haskell 运行时系统中工作的更小单元
-   Scan 函数
-   用于分布式计算模式高抽象级别的骨架

