# 格式优化后的文本

此时，`foldr` 会利用初始值，从末尾开始求值已创建的整个调用栈，一直计算到对应组合函数（此处为 `(+)`）的首次应用。如果将列表视为由 `(:)` 和 `[]` 构造子组合而成，则可将该算法重新表述如下：`foldr` 将所有 `(:)` 替换为 `f`，将所有 `[]` 替换为初始值。图 3-2 直观地展示了这一思路。

**图 3-2.** `foldr` 的可视化描述

## 第 3 章 提升代码复用性

`fold` 的另一个例子是 `maximum`，用于从列表中找出最大值。此时，初始值的选择稍显棘手，因为必须考虑空列表的最大值是什么。为了回答这个问题，需要回顾初始值应具备的另一属性：它不应改变二元运算的结果，在此处即 `max`。这意味着必须找到一个值 `z`，使得对于任意值 `x`，都有 `max(z, x) = max(x, z) = x`。可以验证，满足该属性的值是负无穷（`-∞`）。

默认情况下，Haskell 的整数类型不允许表示无穷值，因此需要为此定义一个自定义数据类型。稍加思考，你会发现添加无穷值的概念并非整数独有，同样适用于比率、浮点数等。为了让新类型更具实用性，可以将 `InfNumber` 数据类型定义为多态的。

```
data InfNumber a = MinusInfinity
                 | Number a
                 | PlusInfinity
                 deriving Show
```

通过将类型设为多态，该类型便不仅限于整数。当前问题仅需无穷整数值，但未来问题可能需要无穷浮点数值等。这里的多态设计是一种对未来的投入。

下一步是定义一个新的二元运算 `infMax`，用于组合两个此类数值。

```
infMax MinusInfinity x = x
infMax x MinusInfinity = x
infMax PlusInfinity _ = PlusInfinity
infMax _ PlusInfinity = PlusInfinity
infMax (Number a) (Number b) = Number (max a b)
```

尝试编写折叠。

```
*Chapter3.Lists> foldr infMax MinusInfinity [1,2,3]
No instance for (Ord t0) arising from a use of `infMax'
```

显然，尚未完成。由于所写表达式未通过类型检查，因此出现错误。运算 `infMax` 组合的是 `InfNumber` 类型的元素，但 `[1,2,3]` 是整数列表。一个初步的解决方案是，通过将 `Number` 构造子映射到该列表，将列表转换为 `InfNumber`。

```
*Chapter3.Lists> foldr infMax MinusInfinity $ map Number [1,2,3]
Number 3
```

然而，仔细查看 `foldr` 的类型会发现，组合函数（即 `foldr` 中的参数 `f`）并不要求其参数类型相同，因为它并非 `a -> a -> a` 类型。实际上类型为 `a -> b -> b`，这意味着 `f` 的第一个参数应为列表包含的元素类型，第二个参数应为累计值的类型，该类型与初始值的类型（即 `foldr` 定义中的 `initial`）一致。在本例中，由于初始值为 `MinusInfinity :: InfNumber Integer`，聚合函数的类型应为 `Integer -> InfNumber Integer -> InfNumber Integer`。你已知道如何将现有数值转换为 `InfNumber`，这正是该折叠中所需的特殊环节。

```
*Chapter3.Lists> foldr (\x y -> infMax (Number x) y) MinusInfinity [1,2,3]
Number 3
```

名称 `foldr` 是对该函数所实现算法的提示：这是一个*向右结合*的折叠，即最内层括号位于表达式右侧。类似地，可以构建一个向左结合的折叠，Haskell 平台中将其实现为 `foldl`。

```
foldl :: (a -> b -> a) -> a -> [b] -> a
foldl _ initial [] = initial
```


好的，作为高级文档工程师和翻译员，我将严格遵循您提供的注意事项和示例格式，将给定的英文文本翻译成中文。


`foldl f initial (x:xs) = foldl f (f initial x) xs`

最内层的括号现在位于左侧，如下面的求值轨迹所示：

```
foldl (+) 0 [1,2,3] => foldl (+) (0 + 1) [2,3]
=> foldl (+) ((0 + 1) + 2) [3]
=> foldl (+) (((0 + 1) + 2) + 3) []
=> ((0 + 1) + 2) + 3
=> (1 + 2) + 3
=> 3 + 3 => 6
```

## 第 3 章：提高代码复用性

到目前为止，示例中折叠操作的结果值并不取决于它是从右还是从左执行的。但要使这一点成立，所选择的聚合运算符必须是可交换的。换句话说，必须满足：`f(x, y) = f(y, x)`。只要参数输入的顺序无关紧要，就可以使左折叠和右折叠的结果也无关紧要。

有些操作无法做到可交换。例如，减法就不是可交换的，因此左折叠和右折叠的结果会不同。

```
*Chapter3.Lists> foldr (-) 0 [1,2,3]
*Chapter3.Lists> foldl (-) 0 [1,2,3]
```

折叠的最后一种变体是不需要初始值的那些，即`foldr1`和`foldl1`。在这两种情况下，初始值是列表的最后一个元素（`foldr1`）或第一个元素（`foldl1`）。如果你了解任何源自 Lisp 的语言，例如 Common Lisp、Racket 或 Clojure，你会将这种折叠操作称为`reduce`。在 Haskell 中它用得不多，但在保证不会处理空列表且处理空列表会使代码变得复杂的情况下，它可能会派上用场。

例如，之前定义的`maximum`函数使用`foldr1`会容易得多。

```
maximum' :: [Integer] -> Integer
maximum' = foldr1 max
```

**练习 3-3. 你的第一个折叠**

考虑`product`、`minimumClient`和`all`这三个函数。`product`函数计算整数列表的乘积。`minimumClient`函数计算名字最短的`Client`。最后，`all`函数计算布尔值列表的合取（`&&`）。对于这些函数，请执行以下操作：

*   使用模式匹配编写这些函数，不要使用任何高阶函数。
*   将这些函数编写为折叠。在每种情况下，首先尝试找到聚合操作，并据此推导出合理的初始值。

你能找出所有这些函数在第一种风格下共有的结构吗？在哪些情况下，使用`foldr`和`foldl`会得到相同的结果？

额外任务：尝试编写一个`minimumBy`函数，其排序方式是通过首先对结果应用一个函数`g`来确定的。例如，`minimumBy (\x -> -x) [1,2,3]`应返回`3`。

### 列表和谓词

另一大类列表函数是那些接受布尔谓词的函数，即类型为`a -> Bool`的函数。我之前已经讨论过的`filter`函数就是这类函数的代表。我已经要求你编写`filter`的对偶版本，它只从列表中提取不满足条件的元素。人们通常需要根据元素是否满足条件来对列表成员进行分组。一种朴素的做法如下：

```
bothFilters :: (a -> Bool) -> [a] -> ([a],[a])
bothFilters p list = (filter p list, filter (not . p) list)
```

这个定义是正确的，但有一个问题：它会遍历整个列表两次。直观上看，一次遍历就足够了。Haskell 在`Data.List`模块中为此定义了一个`partition`函数：只需一次遍历即可拆分列表。

```
*Chapter3.Lists> import Data.List
*Chapter3.Lists Data.List> partition (> 0) [1,2,-3,4,-5,-6]
([1,2,4],[-3,-5,-6])
```

如果你只想获取列表中满足条件的第一个元素，应该使用`find`而不是`filter`。有可能列表中不存在这样的元素。因此，`find`返回一个`Maybe`值。

```
*Chapter3.Lists Data.List> find (> 0) [1,2,-3,4,-5,-6]
Just 1
*Chapter3.Lists Data.List> find (> 7) [1,2,-3,4,-5,-6]
Nothing
```

现在让我们进入下一个用例：你有一个商店的处理系统，其中有一个客户队列，这个队列本身被表示为一个列表，列表头部是下一个要服务的客户。在高峰期，你希望实施以下策略：跳过所有不是政府组织的客户。`Data.List`模块提供了一个`dropWhile`函数，该函数从某个谓词变为`False`的点开始返回列表的剩余部分。

```
skipUntilGov :: [Client a] -> [Client a]
skipUntilGov = dropWhile (\case { GovOrg {} -> False ; _ -> True })
```

**注意** 请记住，你需要启用 `LambdaCase` 扩展，上述代码才能被 GHC 接受。

其对应的是`takeWhile`，它获取初始的元素，直到谓词变为`False`。你可以使用`takeWhile`来获取列表中直到遇到`"stop"`为止的所有命令，遇到`"stop"`时停止处理。以下是实现该功能的代码：

```
*Chapter3.Lists Data.List> let lst = ["hello", "send", "stop", "receive"]
*Chapter3.Lists Data.List> takeWhile (/= "stop") lst
["hello","send"]
```

`takeWhile`和`dropWhile`函数是`span`函数的两个组成部分，`span`函数同时返回获取的列表和丢弃的列表：

```
*Chapter3.Lists Data.List> span (/= "stop") lst
(["hello","send"],["stop","receive"])
```

一个相关的函数是`break`，它执行与`span`相同的工作，但预先对谓词取反。实际上，`break`可以定义为`span (not . p)`。

最后两个接受一元谓词的函数是`any`和`all`。顾名思义，它们分别检查列表中是否至少有一个元素或所有元素满足某个条件。它们类似于逻辑量词“存在”（∃）和“对所有”（∀）。例如，在月度分析中，你可能希望确保在网店中有一个个人注册用户，并且系统中至少有一个公司或政府组织，即某个不是`Individual`的`Client`。

你可以从一个`isIndividual`函数开始。

```
isIndividual :: Client a -> Bool
isIndividual (Individual {}) = True
isIndividual _ = False

checkAnalytics :: [Client a] -> (Bool, Bool)
checkAnalytics cs = (any isIndividual cs, not $ all isIndividual cs)
```

现在让我们转向另一种谓词：二元谓词。这些是接受两个参数并通过某种比较方式返回布尔值的函数。

你可以做的第一种比较是两个元素是否等价（或不等）：`(==)`和`(/=)`属于这一族。而`nubBy`函数期望的正是这类谓词：它会移除元素，使得返回的列表中没有两个元素是等价的。在这个例子中，你每条`1 Parity`只得到一个代表。

```
*Chapter3.Lists Data.List> let p x y = (even x && even y)||(odd x && odd y)
*Chapter3.Lists Data.List> nubBy p [1,2,3,4,5]
[1,2]
```

如果你在`nubBy`中使用`(==)`，实际上就是在删除列表中的重复项。

```
*Chapter3.Lists Data.List> nubBy (==) [1,2,1,1,3,2,4,1]
[1,2,3,4]
```

在许多情况下，类型都带有默认的比较方式。你将在下一章讨论类型类时看到如何为你自己的类型添加这种默认比较。如果这些值支持（例如`Integer`类型的值），你可以直接使用`nub`并省略等价函数。

```
*Chapter3.Lists Data.List> nub [1,2,1,1,3,2,4,1]
[1,2,3,4]
```

**注意** `nub`和`nubBy`并不是性能很高的函数，因为它们必须检查所有可能的元素对之间的相等性。这意味着该函数的复杂度是平方级的。在下一章中，你将学习一种从列表中删除重复项的更快方法。



