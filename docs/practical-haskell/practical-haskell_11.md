# 第 3 章 提高代码复用性

你已经了解到列表推导源于数学中的集合表示法。但仔细观察，它们也有点像 SQL。表示法 `[ x | x <- list, b x ]` 在 SQL 中可视为 `select x from list where b=x`。然而，若要拥有一个完整的查询语言，还需要分组和排序功能。好消息是 GHC 已经提供了这些操作；你只需启用 `TransformListComp` 扩展即可。

`TransformListComp` 扩展提供的第一个限定符是 `then`。限定符 `then f` 通过对直到该点为止的推导结果应用函数 `f` 来转换输入列表。限制条件是 `f` 的类型应为 `[a] -> [a]`，因此其适用性略显局限。尽管如此，你可以用它来在最后逆转列表。

```
*Chapter3.Compr> **:set -XTransformListComp**
*Chapter3.Compr> **[x*y | x <- [-1,1,-2], y <- [1,2,3], then reverse]**
[-6,-4,-2,3,2,1,-3,-2,-1]
```

一个更强大的增强功能是 `then f by e`，它必须根据某个表达式来转换列表。最常见的用途是对列表进行排序。为此，首先需要导入模块 `GHC.Exts`，其中包含函数 `sortWith`。然后，添加限定符 `then sortWith by v`，以便根据 `v` 的值进行排序。你可以决定返回之前的列表，但现在按 `x` 的值排序。

```
*Chapter3.Compr> **import GHC.Exts**
*Chapter3.Compr GHC.Exts> **:{**
*Chapter3.Compr GHC.Exts| **[x*y | x <- [-1,1,-2], y <- [1,2,3]**
*Chapter3.Compr GHC.Exts| **, then sortWith by x]**
*Chapter3.Compr GHC.Exts| **:}**
[-2,-4,-6,-1,-2,-3,1,2,3]
```

最后一个扩展涉及分组。语法是 `then group by e using f`，其中 `f` 是一个类型为 `(a -> b) -> [a] -> [[a]]` 的函数。在最常见的情况下，你使用同样位于 `GHC.Exts` 中的 `groupWith`，它会为列表中的每个元素计算 `e`，并将那些 `e` 返回相同结果的元素分组在一起。使用分组限定符后，所有之前的绑定都被视为由之前元素组成的列表。这一点很重要，因为对分组元素的所有转换都应该在那个点之前完成。在许多情况下，所有分组后的元素都将是相等的，因此 GHC 提供了 `the` 函数，该函数仅从列表中取出一个元素。

例如，你可以根据数字的正负对前一示例中的数字进行分组。

```
*Chapter3.Compr GHC.Exts> **:{**
*Chapter3.Compr GHC.Exts| **[ (the p, m) | x <- [-1,1,-2]**
*Chapter3.Compr GHC.Exts| **, y <- [1,2,3]**
*Chapter3.Compr GHC.Exts| **, let m = x*y**
*Chapter3.Compr GHC.Exts| **, let p = m > 0**
*Chapter3.Compr GHC.Exts| **, then group by p using groupWith ]**
*Chapter3.Compr GHC.Exts| **:}**
[(False,[-1,-2,-3,-2,-4,-6]),(True,[1,2,3])]
```

请注意，这段代码在分组之前使用 `let m = x*y` 计算了元素的乘积。然后根据 `m > 0` 的值进行分组，此时你得到了列表 `[([False,False,False,False,False,False],[-1,-2,-3,-2,-4,-6]),([True,True,True],[1,2,3])]`。最后，你应用 `the` 将第一个分量合并为一个单一元素。

为了帮助你理解这些关于列表推导的概念，让我们尝试构建一个推导来分析你的企业客户。你可能还记得，数据库中每个公司可以有多个联系人。思路是按职责排序，将属于同一公司的所有记录分组，然后按记录数量对公司进行排序。以下代码实现了这些目标：

```
companyAnalytics :: [Client a] -> [(String, [(Person, String)])]
companyAnalytics clients = [ (the clientName, zip person duty)
| client@(Company { .. }) <- clients
, then sortWith by duty
, then group by clientName using groupWith
, then sortWith by length client
]
```

**注意** 这些推导与 C# 3.0 版本中引入的查询表达式类似。

GHC 还支持另一个扩展，即*并行推导*，它执行 SQL 查询中没有的职责：同时遍历多个列表。该扩展通过 `ParallelListComp` 编译指示启用。使用此功能，可以在推导中声明多个限定符分支，每个分支由 `|` 分隔。不是执行嵌套迭代，而是将所有分支的结果压缩在一起，并可供表达式使用。下面是一个示例，你将执行数对乘法，每个分量来自不同的列表。比较使用传统嵌套和使用压缩时的结果。

```
*Chapter3.Compr> **:set -XParallelListComp**
*Chapter3.Compr> **[ x*y | x <- [1,2,3], y <- [1,2,3] ] -- nesting**
[1,2,3,2,4,6,3,6,9]
*Chapter3.Compr> **[ x*y | x <- [1,2,3] | y <- [1,2,3] ] -- zipping**
[1,4,9]
```

### Haskell 折纸艺术

折纸是一种通过折叠和展开纸张来创造精美艺术品的日本艺术。你已经了解过列表折叠。在本节中，你将进一步探讨它们，并认识它们的同行——展开。目标是更深入地理解列表函数的结构，以及我描述过的庞大函数集如何被归入一小类模式中。由于这些模式基于折叠和展开函数，它们被称为 Haskell *折纸艺术*。本部分包含一些可选且更高级的内容。如果初读时无法理解，不必担心；过段时间再回来尝试一下即可.5

让我们从一个观察开始：折叠比你想象的要强大得多。你可以使用 `foldr` 编写几乎所有的列表函数。例如，你可以通过将值累积到列表中，将 `filter` 写成折叠形式。

```
filterAsFold :: (a -> Bool) -> [a] -> [a]
filterAsFold p = foldr (\x l -> if p x then x : l else l) []
```

但是，如何确保使用常规模式匹配的 `filter` 定义



#### 关于列表递归与折叠的等价性

列表上的递归和使用折叠的定义是否等价？答案在于*归纳法*和*等式推理*——一种用于正式验证操作函数间等式的代码技术。在这个特定案例中，你需要证明以下内容。这些思想大多来自 Graham Hutton 的论文“A tutorial on the universality and expressiveness of fold”和 Jeremy Gibbons 的论文“Origami programming”。

