# 第 7 章 更多 Monad：现在进行推荐

### Apriori 算法

挖掘关联规则最简单的算法之一是 Apriori 算法，由 Agrawal 和 Srikant 于 1994 年提出。Apriori 算法分两个阶段工作：

- 首先，它生成满足最小支持度条件的项集，称为*频繁项集*。
- 然后，从这些项集中推导出具有最小置信度的关联规则。

最终结果是一组已知满足两个度量最小值的关联规则。通过调整这些值，你可以尝试生成更多或更少的规则。生成过多规则会带来过拟合问题：这些规则在所使用的特定数据集中成立，但无法泛化并应用于新场景。因此，生成较少的规则能增强其对未来应用的置信度。

Apriori 算法的主要流程如图 7-1 所示，图中同时标注了每一步涉及的数据类型。

![图 7-1. Apriori 算法](img/index-253_1.png)

第一阶段的工作方式源于一个观察结论：如果一个项集 *I* 的支持度为 *s*，那么 *I* 的任何子集的支持度将大于或等于 *s*（因为所有覆盖 *I* 的事务都具有该支持度，因此这些事务也必然会被计入其任何子集）。这意味着你可以复用包含 *n* 个项的集合，通过选取那些交集为 *n-1* 个项的集合进行合并，再检查它们是否满足所需支持度，从而生成包含 *n+1* 个项的更大集合。根据刚才的解释，合并支持度低于最小值的项集是没有意义的，因为合并后的结果永远无法满足条件。

> **注意** 实际算法在此处采用了一些巧妙技巧，以便从先前项集中生成更少数量的候选项集，从而减少需要执行的检查次数。

接下来，让我们在这个阶段引入关联规则和项集的数据类型。请记住，它们被称为*频繁项集*。以下是供审视的代码：

```haskell
newtype FrequentSet = FrequentSet (Set PurchaseInfo)
  deriving (Eq, Ord)

data AssocRule = AssocRule (Set PurchaseInfo) (Set PurchaseInfo)
  deriving (Eq, Ord)

instance Show AssocRule where
  show (AssocRule a b) = show a ++ " => " ++ show b
```

除了数据类型定义，你还需要一些辅助函数来计算频繁项集和关联规则各自的置信度与支持度度量。如你所见，这段代码并未针对性能进行优化，因为它对列表重复调用了 `length`。思考如何提高以下代码的运行速度是一个很好的练习：

```haskell
setSupport :: [Transaction] -> FrequentSet -> Double
setSupport trans (FrequentSet sElts) =
  let total = length trans
      f (Transaction tElts) = sElts `S.isSubsetOf` tElts
      supp = length (filter f trans)
  in fromIntegral supp / fromIntegral total

ruleConfidence :: [Transaction] -> AssocRule -> Double
ruleConfidence trans (AssocRule a b) =
  setSupport trans (FrequentSet $ a `S.union` b)
    / setSupport trans (FrequentSet a)
```

首先要做的是生成包含单个元素且频繁的初始项集。在以下代码中，我使用了列表作为 Monad，而不是列表函数或列表推导式。不要被通过 `S.toList` 进行集合到列表转换所迷惑。同样，也不要被将单元素集包装成 `FrequentSet` 的操作所迷惑。这只是样板代码，并非这段代码的要点所在。

```haskell
import Control.Monad

generateL1 :: Double -> [Transaction] -> [FrequentSet]
generateL1 minSupport transactions =
  noDups $ do Transaction t <- transactions
              e <- S.toList t
              let fs = FrequentSet $ S.singleton e
              guard $ setSupport transactions fs > minSupport
              return fs

-- noDups 移除列表中的重复项
noDups :: Ord a => [a] -> [a]
noDups = S.toList . S.fromList
```

相关要点在于代码如何使用 `do` 表示法中的 `<-` 来模拟列表推导式语法（稍后你会看到，这并非偶然），以及前一节介绍的 `guard` 函数。

前面的代码还使用了一个特殊的去重函数，即 `noDups`。在第 4 章中，我讨论过 Prelude 中用于此任务的基本函数 `nub` 运行速度很慢。通过转换为集合再转换回列表，是完成相同任务时更高效的方式。

算法的下一步是如何从第 *k* 级频繁项集生成第 *k+1* 级频繁项集。正如我之前讨论的，这可以通过两步完成。首先，检查每一对第 *k* 级项集是否共享 *k-1* 个元素，然后检查合并后的项集是否满足最小支持度条件。在查看代码之前，让我们简要看看这个函数将要执行的操作。你需要从上一级创建越来越多的级别，直到发现一个空的频繁项集。你已经熟悉这种生成元素直至满足某个条件的模式了；这就是一个"展开"过程。

既然你已经知道要用 `unfoldr` 函数来生成列表，现在是时候引入针对此特定情况的具体信息了。如你所知，`unfoldr` 使用一个种子值，该值在创建新元素的过程中被更改并传递。这个值需要包含哪些信息？你至少需要上一级的频繁项集。但是，为了判断两个频繁项集是否共享 *k-1* 个元素，同时传递当前正在处理的级别信息也很有用（否则，你将不得不根据项集中元素的数量重新计算它）。因此，种子值的类型将为 `(Int, [FrequentSet])`。

在每一级中，算法将生成一个频繁项集列表，因此 `unfoldr` 中的元素类型需要是 `[FrequentSet]`。这带来了一个问题：展开的结果类型将是 `[[FrequentSet]]`，而不是名为 `[FrequentSet]` 的普通列表。解决此问题最简单的方法是包含一个 `concat` 调用来扁平化列表。综上所述，接下来定义了一个新函数 `generateNextLk`。请注意如何使用 `guard` 从频繁项集列表中剔除所有不满足条件的项集。

```haskell
generateNextLk :: Double -> [Transaction] -> (Int, [FrequentSet])
               -> Maybe ([FrequentSet], (Int, [FrequentSet]))
generateNextLk _ _ (_, []) = Nothing
generateNextLk minSupport transactions (k, lk) =
  let lk1 = noDups $ do FrequentSet a <- lk
                         FrequentSet b <- lk
                         guard $ S.size (a `S.intersection` b) == k - 1
                         let fs = FrequentSet $ a `S.union` b
                         guard $ setSupport transactions fs > minSupport
                         return fs
  in Just (lk1, (k+1, lk1))
```

至此，你已经掌握了生成所有级别频繁项集所需的全部要素。



