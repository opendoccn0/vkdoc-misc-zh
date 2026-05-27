# Haskell 中的大规模设计

有一些方法可以管理计算的复杂性。我们在前面章节中讨论过其中一些方法；这里我们将解释它们为何在大规模设计中被使用。我们还将讨论新的方法并提供一些示例。

## 类型系统

类型系统用于强制实施抽象，并简化程序员与环境之间的交互。它通过类型强制关键不变量，并通过检查异常（使用`Maybe`/`Either`单子）确保安全性。数据类型或数据结构不会被组合（`Word`、`Int`、`Address`）。存在许多有用的数据结构（例如`zippers`）。

### 纯度

如果移除了状态，程序的复杂度就会降低。纯函数式代码的一个优势是可扩展性，这源于其可组合性。弗雷格原理指出，复杂表达式的结果由其构成表达式的结果以及将它们组合起来的规则决定。弗朗西斯·杰弗里·佩尔蒂埃在《语义组合性原则》（见：[`https://link.springer.com/article/10.1007/BF00763644`](https://link.springer.com/article/10.1007/BF00763644)）中给出了复杂性的另一个定义：“一个（语法上复杂的）整体的意义，仅是其（语法）组成部分的意义与这些部分组合方式的函数。”一个好的实践是模型-视图-控制器编程风格，它在函数式编程中的工作方式如下：数据在外部以纯函数式数据结构进行解析，然后对函数式数据结构进行操作，最后一步将数据渲染、刷新或序列化。这样，代码就能尽可能保持纯正。我们在第 2 章中讨论了纯函数。

### 用于结构化的单子

关键的架构设计由单子（`Monad`）捕获并转化为类型，例如，一部分代码用于访问硬件，另一部分代码用于处理单个用户的会话，以此类推。我们在第 2 章中讨论了单子。

### 类型类与存在类型

类型类用于抽象。它们将实现隐藏在多态接口之后。我们在第 2 章中讨论了类型。

### 并发与并行

并发与并行非常有用，因为它们允许更多任务同时运行，从而缩短获得结果的时间。我们也在其他章节中讨论了并发与并行。

### 外部函数接口的使用

外部函数接口（`FFI`）用于处理来自其他编程语言的代码。对外部代码返回的数据必须非常小心。我们在第 11 章中讨论了`FFI`。

### 性能分析器

性能分析是一种分析其他元素的技术：空间复杂度和时间复杂度、特定指令的使用、以及函数调用的频率和持续时间。程序堆和时间轮廓可以通过性能分析器进行跟踪。对堆进行性能分析是一个好习惯，以确保内存按需使用。GHC 有自己用于性能分析的工具。我们可以设置选项，使程序在默认情况下启用性能分析进行编译。性能分析分为三个阶段：编译待分析的程序，在启用特定分析模式的情况下运行程序，并检查生成的统计信息。

#### 时间性能分析

首先，我们来讨论时间性能分析。考虑一个计算列表中数值平均值的例子。要使用性能分析编译程序，我们添加`-prof`标志。此外，性能分析代码需要知道我们要分析哪个函数。这通过添加成本中心（cost centers）来实现，这些成本中心代表我们程序中希望获取统计信息的代码。GHC 会生成一些代码来评估各处的表达式求值成本。要添加成本中心，请使用`SCC`编译指示。

```
mean :: [Double] -> Double
mean xs = {-# SCC "mean" #-} sum xs / fromIntegral (length xs)
```

成本中心的另一种选择是让编译器在顶层所有函数上自动添加它们。这可以通过使用`-auto-all`选项进行编译来实现。

在惰性语言中，性能分析的一个重要方面是关注无参数的值，这些值应该只计算一次，之后其结果被重复使用。实际上，这些值的求值并非在每次调用时都进行，但我们仍需要知道它们的开销有多大。它们被称为常量应用形式（`CAF`s），可以通过`-caf-all`选项将其包含在性能分析中。

因此，该示例的编译方式如下（使用`-fforce-recomp`选项强制完全重新编译）。

```
$ ghc -O2 --make mean.hs -prof -auto-all -caf-all -fforce-recomp
[1 of 1] Compiling Main             ( mean.hs, mean.o )
Linking A ...
```

#### 空间性能分析

接下来，我们将从空间性能分析的角度审视这个例子，GHC 会生成程序生命周期内内存使用情况的图表。这对于发现导致垃圾回收器负担过重的内存错误使用位置非常有用。这类似于时间分析（即编译时，我们添加`-prof -auto-all -caf-all`），但在执行时，运行时系统需要收集关于堆使用的详细统计信息。这些信息可以通过多种方式进行细分：按成本中心、按模块、按构造器或按数据类型。Haskell 的`.hs`文件被分析后生成`.hp`文件，其中包含由`hp2ps`工具检查的原始数据，该工具最终生成堆随时间变化的图形可视化。为了获取堆轮廓，我们添加`-hc`选项。

```
$ time ./mean 1e6 +RTS -hc -p -K100M
```

程序运行时，会按固定时间间隔采集不同的样本。如果我们想减少两次采样之间的时间间隔，可以使用`-iN`，其中`N`代表秒数。采样越频繁，结果越准确，但程序会变慢。现在让我们看一下图表，如图 12-1 所示。

![A431532_1_En_12_Fig1_HTML.gif](img/A431532_1_En_12_Fig1_HTML.gif)

图 12-1. 空间性能分析测试结果

```
$ hp2ps -e8in -c mean.hp
```

我们可以从图中了解一些信息。程序的执行分为两个阶段：第一阶段，用于计算数值总和的内存越来越多；第二阶段，这些值被清理。

### QuickCheck

`QuickCheck`（[`https://hackage.haskell.org/package/QuickCheck`](https://hackage.haskell.org/package/QuickCheck)）是一个可以轻松测试我们程序的库。在单元测试中，会测试特定用例；而在属性测试（即`QuickCheck`提供的测试类型）中，则测试属性。我们只需为代码编写描述不变属性的规范即可。`QuickCheck`会生成随机数据样本，并用它们来测试我们定义的属性是否满足。

对于接下来的示例（来自 jasani.org 的《Testing Haskell with QuickCheck》），我们需要导入一些库。

```
> import Control.Monad ( liftM )
> import Data.List ( intersperse )
> import Test.QuickCheck.Gen
> import Test.QuickCheck.Arbitrary
> import Test.QuickCheck.Property
> import Test.QuickCheck.Test
```

接下来，我们编写两个处理文件名的简单函数。第一个是`splitFN`，它将文件名分离成名称和扩展名；第二个是`joinFN`，它将名称和扩展名拼接起来得到文件名。

```
> splitFN_0 :: String -> (String, String)
> splitFN_0 fn =
>   let fn' = span (/= '.') . reverse $ fn
>   in case (length (fst fn') == length fn) of
>        True  -> (fn, "")
>        False -> (reverse . drop 1 $ snd fn', ('.':) . reverse . fst $ fn')
>
> joinFN_0 :: (String, String) -> String
> joinFN_0 (name, ext) = name ++ ext
```

这两个函数的一个属性是往返性（我们将其命名为`prop_filenames_are_roundtrippable`），因为`filename = joinFN(splitFN(filename))`。接下来，我们想要生成文件名，因此创建了一个新类型和一个`Arbitrary`实例。

```
> newtype Filename = FN { unFN :: String } deriving Show
>
> instance Arbitrary Filename where
>   arbitrary = do name <- identifier
>                  ext  <- opt identifier
>                  return (FN (name ++ "." ++ ext))
>
> prop_filenames_are_roundtrippable_0 :: Filename -> Property
> prop_filenames_are_roundtrippable_0 fnStr =
>   property $ joinFN_0 (splitFN_0 fn) == fn
>   where fn = unFN fnStr
```

如果我们执行代码，会得到：

```haskell
*Main> quickCheck prop_filenames_are_roundtrippable_0
+++ OK, passed 100 tests.
```

测试通过了，文件名也成功创建，但我们不知道它们长什么样。如果我们想查看一些示例，可以这样做：

```haskell
*Main> sample' arbitrary :: IO [Filename]
[ FN {unFN = "baz.x"}, FN {unFN = "bar.v"}, FN {unFN = "foo.k"}, FN {unFN = "foo.s"}, FN {unFN = "baz.esra"}, FN {unFN = "baz.vkgg"}, FN {unFN = "bar.uln"}, FN {unFN = "bar.k"}, FN {unFN = "baz.crynhi"}, FN {unFN = "baz.ys"} ]
```

### 使用`collect`收集数据

我们可以将定义的属性与`collect`结合使用，以显示所使用的数据。

```haskell
> prop_filenames_are_roundtrippable_1 :: Filename -> Property
> prop_filenames_are_roundtrippable_1 fnStr =
>   collect fn $
>   joinFN_0 (splitFN_0 fn) == fn
>   where fn = unFN fnStr
```

以下是部分结果：

```haskell
*Main> quickCheck prop_filenames_are_roundtrippable_1
1% "bar.tbgufhjxeqtfpn"
1% "bar.rymnlegngyuzvl"
1% "bar.ryddfkncgxdopxihkmb"
1% "bar.rafel"
1% "bar.qbrftss"
1% "bar.pxwpbfovejqwiqslnrdboaluihlkjifawfiyerwwtdyuepynoejx"
1% "bar.p"
1% "bar.nyciiyidegiwpsxta"
1% "bar.mtidqpnitvrseakbkppkjmqtlutkqtfuirlsmkrnsmxsvwhzhwfut"
1% "bar.mogmmzl"
```

### 使用`classify`对数据分类

`collect`函数的一个替代方案是对数据进行分类。

```haskell
> prop_filenames_are_roundtrippable_2 :: Filename -> Property
> prop_filenames_are_roundtrippable_2 fnStr =
>   classify (length ext == 0) "no ext" $
>   classify (length ext > 0 && length ext < 5) "normal ext" $
>   classify (length ext >= 5) "long ext" $
>   joinFN_0 (splitFN_0 fn) == fn
>   where fn = unFN fnStr
>         (name,ext) = splitFN_0 fn
```

运行结果如下：

```haskell
*Main> quickCheck prop_filenames_are_roundtrippable_2
+++ OK, passed 100 tests:
72% long ext
21% normal ext
7% no ext
```

### 改进测试生成器

我们已经看到了生成的数据，但没有考虑到像`README`、`foo.txt.old`或`.emacs`这样的名称。因此，我们将稍微改变一下方法，为我们定义的属性编写一个测试生成器。

```haskell
> filenames :: Gen String
> filenames = do
>   name  <- identifier
>   dot   <- opt (elements ["."])
>   ext   <- opt identifier
>   exts  <- listOf identifier
>   oneof [ return $ name ++ dot ++ ext
>         , return $ name ++ "." ++ (concat . intersperse "." $ exts)]
> prop_filenames_are_roundtrippable_3 :: Property
> prop_filenames_are_roundtrippable_3 =
>   forAll filenames $ \fn ->
>   joinFN_0 (splitFN_0 fn) == fn
```

如果我们请求一些样本数据，会发现它们多种多样。

```haskell
*Main> sample' filenames
[ ".K3", ".O.Va1", "1LAi.k", "rz.t", "41R8x.", ".wu.mi1kqh8.Y7PKH6.p86.O", "", ".", "P214MM71fu.k4Ayqns0f", ".k.k9.0o2e81n.d71ijpm7gh.XMNt" ]
*Main> quickCheck prop_filenames_are_roundtrippable_3
+++ OK, passed 100 tests.
```

嗯，结果看起来更好了。但我们还没有完成，因为对于像`README`和`.emacs`这样没有扩展名的文件名，我们还有一个小问题。我们将通过添加一个名为`prop_names_equal_filenames`的新属性来考虑针对这类文件的特定生成器。

```haskell
> noExtFilenames :: Gen String
> noExtFilenames = do
>   name <- opt identifier
>   dot  <- elements ["."]
>   return ( dot ++ name )
> prop_names_equal_filenames_0 :: Property
> prop_names_equal_filenames_0 =
>   forAll noExtFilenames $ \fn ->
>   let (name,ext) = splitFN_0 fn
>   in name == fn
```

现在，如果我们对新属性运行测试，会得到以下结果：

```haskell
*Main> quickCheck prop_names_equal_filenames_0
*** Failed! Falsifiable (after 3 tests):
".i1"
*Main> splitFN_0 ".i1"
("",".i1")
```

我们需要重新考虑`split`函数。那么，让我们将它们放入一个库中。



## QuickCheck测试示例

```
> splitFN_1 :: String -> (String, String)
> splitFN_1 fn =
>   let fn' = span (/= '.') . reverse $ fn
>   in case (length (fst fn') == length fn) of
>        True  -> (fn, "")
>        False | length (fst fn') == length fn - 1 -> (fn, "")
>              | otherwise -> (reverse . drop 1 $ snd fn'
>                             , ('.':) . reverse . fst $ fn')
> prop_names_equal_filenames_1 :: Property
> prop_names_equal_filenames_1 =
>   forAll noExtFilenames $ \fn ->
>   let (name,ext) = splitFN_1 fn
>   in name == fn
> prop_filenames_are_roundtrippable_4 :: Property
> prop_filenames_are_roundtrippable_4 =
>   forAll filenames $ \fn ->
>   joinFN_0 (splitFN_1 fn) == fn
> ----------------------------
> -- library functions
> iden0 :: Gen Char
> iden0 = oneof [ elements ['a'..'z'], elements ['A'..'Z']
>               , elements ['0'..'9'] ]
> idenN :: Gen String
> idenN = listOf iden0
> opt :: Gen String -> Gen String
> opt g = oneof [ g, return "" ]
> identifier :: Gen String
> identifier = iden0 >>= \i0 -> idenN >>= return . (i0:)
```

最后，我们看到了 QuickCheck 的工作原理。它还有助于我们保持模块的 API 整洁。一个直观的结论是，如果代码的属性难以陈述，那么解决方案就是重构代码，直到获得简洁的代码。

## 重构（Refactoring）

在 Haskell 中，`Refactor` 可以被多次使用，确保在类型合适的情况下，大规模修改能够安全进行。这非常适用于代码库级别的调整。你需要关注类型错误：在重构完成之前，这些错误不应出现。

以下是一个来自 `www.schoolofhaskell.com` 的小教程，其中我们计算列表中偶数的和。这是第一个版本的解决方案。

```
evenSum :: [Integer] -> Integer
evenSum l = accumSum 0 l
accumSum n l = if l == []
then n
else let x = head l
xs = tail l
in if even x
then accumSum (n+x) xs
else accumSum n xs
-- 执行跟踪
*Main> evenSum [1..5]
accumSum 0 [1,2,3,4,5]
1 is odd
accumSum 0 [2,3,4,5]
2 is even
accumSum (0+2) [3,4,5]
3 is odd
accumSum (0+2) [4,5]
2 is even
accumSum (0+2+4) [5]
5 is odd
accumSum (0+2+4) []
l == []
0+2+4
0+6
```

这段代码可以改进。我们可以将类型泛化如下。

```
evenSum :: Integral a => [a] -> a
```

接下来，我们可以使用 `where` 和 `let` 这样的函数。

```
-- 版本 2
evenSum :: Integral a => [a] -> a
evenSum l = accumSum 0 l
where accumSum n l =
if l == []
then n
else let x = head l
xs = tail l
in if even x
then accumSum (n+x) xs
else accumSum n xs
```

另一个改进使用模式匹配和守卫（guard）。

```
-- 版本 3
evenSum l = accumSum 0 l
where
accumSum n [] = n
accumSum n (x:xs) =
| even x = accumSum(n+x)xs
| otherwise = accumSum n xs
```

如你所知，在 Haskell 中，函数的定义可以通过丢弃两边末尾出现的参数来进行 eta 归约。因此，以下可以作为一个最终改进。

```
-- 版本 4
evenSum :: Integral a => [a] -> a
evenSum = accumSum 0
where
accumSum n [] = n
accumSum n (x:xs) =
if even x
then accumSum (n+x) xs
else accumSum n xs
```

`Haskell-tools` 是一个用于 Haskell 重构的自动化工具（`www.haskelltools.org`）。它支持 `rename`、`generate type signature`、`generate exports`、`organize exports`、`extract binding` 和 `inline binding`。官网提供了一个简单的演示。

## 总结

在本章中，你看到了

*   Haskell 中的大规模设计技术。

*   如何在 Haskell 中分析时间和空间性能。

*   一个 `QuickCheck` 测试示例。

*   一个 Haskell 重构的简单示例。

