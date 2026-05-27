# 第 7 章 更多单子：现在是推荐环节

利用单子失败行为的最重要函数是 `guard`。你将在 Apriori 算法的实现中看到它的使用示例。但首先，让我们介绍它的类型和定义，这个定义虽然简短，但对使用方式有重大影响。

```haskell
guard :: MonadPlus m => Bool -> m ()   -- 对于列表而言，等同于 Bool -> [()]
guard True  = return ()               -- 对于列表而言，等同于 [()]
guard False = mzero                   -- 对于列表而言，等同于 []
```

注意，该函数返回某个值，但由于它返回的是空元组，其中并没有存储任何有意义的值。因此，在实践中 `guard` 从不与 `<-` 结合使用来获取其值。为了理解该函数的行为，我们关注以下代码片段：

```haskell
do guard condition
   return 1
```

编译器会将这段代码翻译成不带 `do` 记法的形式，如下一章所示：

```haskell
guard condition >>= (\_ -> return 1)
```

进一步，将单子函数替换为列表的特定定义后，代码如下：

```haskell
concat $ map (\_ -> [1]) (guard condition)
```

第一种可能情况是条件满足。此时 `guard condition` 等价于 `[()]`。该情况下的求值步骤如下：

```haskell
concat $ map (\_ -> [1]) [()] = concat [[1]] = [1]
```

然而，当条件为 `False` 时，`guard condition` 等价于一个空列表。这意味着在执行 `map` 操作时，结果列表也将为空。通过这种方式，`guard` 确保当条件不满足时，不返回任何值。

如果列表是唯一存在实例的类型，那么创建一个新的类型类 `MonadPlus` 并将其包含在基础发行版中就没有意义。但事实并非如此，因为 `Maybe` 也有一个实例，并且使用起来很方便。到目前为止，你了解到一个包含多个 `Maybe` 的 `do` 块只有在所有中间计算都返回 `Just` 值时才会返回 `Just`。这对于编写访问数据库并尝试通过组合不同信息来获得最终结果的代码非常有用；如果其中任何一步失败，整个流程应视为失败。在上一章中，你看到了以下代码：

```haskell
do n <- numberItemsByPurchaseId purchaseId
   productId <- productIdByPurchaseId purchaseId
   price <- priceByProductId productId
   return $ fromInteger n * price
```

有时，你希望获得的行为并非一系列必须全部正确执行的访问。相反，你可能希望有一条主要的信息获取路径，并配有一个备用方案。只有当两者都失败时，整个流程才会失败。再次强调，当某个 `Maybe` 操作失败时能够回退的可能性，正是 `MonadPlus` 类型类所捕获的析取行为。例如，让我们看看将第一个计算建模为失败（使用 `Nothing`）时，解释器会返回什么：

```haskell
*Chapter7.MonadPlus Control.Monad> Nothing `mplus` Just 5
Just 5
```

代码会回退到第二个选项，并返回该结果。在两个计算都正确的情况下，`Maybe` 的 `Monad` 实例会优先选择最左边的结果，如下例所示：

```haskell
*Chapter7.MonadPlus Control.Monad> Just "first" `mplus` Just "second"
Just "first"
```

在阅读上述对 `MonadPlus` 的介绍时，你可能会想到另一个类型类：`Monoid`。从某种意义上说，`mzero` 有点像单子中的 `mempty`，而 `mplus` 有点像 `mappend`。然而，这两个类型类不应混淆。`mplus` 作用于特定数据类型，而 `mzero` 应用于允许类型变量的数据类型。这意味着 `[Integer]`（一个没有类型变量的特定数据类型）可以成为 `Monoid`，但不能成为 `MonadPlus`。另一方面，像 `[a]` 这样的多态类型可以成为 `MonadPlus`，但永远不能成为 `Monoid`。用 kind 的语言来说，`Monoid` 类型类适用于 kind 为 `*` 的类型，而 `MonadPlus` 适用于 kind 为 `* -> *` 的类型。

在这种关系的同一脉络上，`Control.Monad` 提供了几个类似于单子函数的函数。`msum` 就是其中之一，它对应于 `Monoid` 中的 `mconcat`，并使用组合操作（对于单子是 `mappend`，对于 `MonadPlus` 是 `mplus`）对值列表进行折叠。再次强调，这些函数类型中的 kind 差异可以体现出来。`mconcat` 的类型是 `Monoid m => [m] -> m`，而 `msum` 的类型是 `MonadPlus m => [m a] -> m a`。下面给出了两个使用示例。请仔细思考其结果。

```haskell
*Chapter7.MonadPlus Control.Monad> msum [[1],[2,3],[],[1,2]]
[1,2,3,1,2]

*Chapter7.MonadPlus Control.Monad> msum [Nothing, Just 1, Just 2, Nothing]
Just 1
```

`MonadPlus` 的另一个特定函数是 `mfilter`。在这种情况下，被泛化的函数是 `filter`。`mfilter` 返回所有满足条件的值，但通过 `MonadPlus` 的 `mplus` 操作进行合并。练习 7-2 展示了如何使用 `msum` 函数实现一个相关功能：在列表中搜索元素。

**练习 7-2. 使用 MONADPLUS 进行搜索**

编写一个类型为 `(a -> Bool) -> [a] -> Maybe a` 的 `find_` 函数，返回列表中第一个满足给定条件的元素。请使用本节介绍的 `msum` 函数以及 `Maybe` 的 `MonadPlus` 实例的行为来实现。

## 应用实例：关联规则学习

在上一章中，重点在于发现相似类型的客户，以便为这些群体中的一个或多个创建更好的广告活动。现在，目标是对数据集进行数据挖掘，以便在买家浏览网店时向他们推荐新产品。为此，一个简单的选择是使用关联规则。

在关联规则学习中，假设你的数据由一系列交易组成，每笔交易都是一组商品。你可以将每笔交易视为来自常规数据库中的一行或一组关联行。例如，你可以从以下信息开始：

*Wormhole Inc. 公司购买了产品标识符为 3 的旅游指南。*

从这条信息中，可以推导出以下交易：

{ 公司，名称 "Wormhole Inc."，

  购买了旅游指南，

  购买了产品 3 }

这些条目是从一组可能的条目中生成的。由于信息在 Haskell 中通常表示为值的树形结构，你首先需要实现一种方法，将这些值转换为由交易构成的扁平化表示。

从这些交易出发，你的目标是创建关联规则。这些规则由两个条目集合构成：前件 `A` 和后件 `C`，表示为 `A => C`。该规则的含义是：通常情况下，当一笔交易包含 `A` 中的条目时，它也会包含 `C` 中的条目。例如，`{ 个人, 购买了时光机 } => { 购买了旅行指南 }` 表示通常当个人购买了时光机时，他也会购买旅行指南，因此你可以通过推荐可用的旅行指南来获得更好的效果。

为了完成本概述，我需要介绍与条目集和规则相关的两个度量指标。一个条目集的支持度定义为包含该条目集的交易所占的比例。例如，如果你的交易是 `[{a, b}, {a, c}, {b, c}]`，`{b}` 的支持度可通过包含 `b` 的交易数（此处为 2）除以总交易数（此处为 3）来计算。因此，支持度`({b}) = 2/3 = 0.66`。

规则 `A => C` 的置信度定义为 `支持度(A 且 C) / 支持度(A)`。该度量通过考察满足整个规则和仅满足前件的交易数量之比，来量化有多少交易支持该规则。

### 将值扁平化为交易

如前所述，学习关联规则的过程是在扁平的条目集上进行的，而非在复合值上。在本节中，我将介绍那些将复合值转换为扁平条目集的函数。提醒一下，以下是客户描述和产品数据类型：

### 数据模型

```haskell
-- 客户
data Client = GovOrg { clientName :: String }
            | Company { clientName :: String
                      , person :: Person, duty :: String }
            | Individual { person :: Person }
            deriving (Show, Eq, Ord)

data ClientKind = KindGovOrg | KindCompany | KindIndividual
                deriving (Show, Eq, Ord)

data Person = Person { firstName :: String, lastName :: String
                     , gender :: Gender }
            deriving (Show, Eq, Ord)

data Gender = Male | Female | UnknownGender deriving (Show, Eq, Ord)

-- 产品
data Product = Product { productId :: Integer, productType :: ProductType }
             deriving (Show, Eq, Ord)

data ProductType = TimeMachine | TravelGuide | Tool | Trip
                 deriving (Show, Eq, Ord)
```

数据库中的一次购买则是客户与产品集的聚合。

```haskell
data Purchase = Purchase { client :: Client, products :: [Product] }
              deriving (Show, Eq, Ord)
```

### 交易与购买信息

交易中的条目将反映关于购买的有用信息，例如所购产品的种类和标识符，以及客户类型（政府组织、公司或个人）。对于公司，还有兴趣了解负责购买人员的角色；对于个人，如果信息可用，则了解其性别。

```haskell
data PurchaseInfo = InfoClientKind ClientKind
                  | InfoClientDuty String
                  | InfoClientGender Gender
                  | InfoPurchasedProduct Integer
                  | InfoPurchasedProductType ProductType
                  deriving (Show, Eq, Ord)
```

为了使代码更清晰且类型更安全，让我们创建一个 `newtype` 来标记用作交易的集合。

```haskell
import Data.Set (Set)
import qualified Data.Set as S

newtype Transaction = Transaction (Set PurchaseInfo)
                    deriving (Eq, Ord)
```

例如，以下是将产品/购买中的信息转换为实际交易的代码。请注意，大部分工作只是将一些字段转换为 `PurchaseInfo` 类型的值。在练习 7-3 中，你将被要求编写 `purchaseToTransaction` 声明中缺失的 `clientToPurchaseInfo` 函数。

```haskell
productsToPurchaseInfo :: [Product] -> Set PurchaseInfo
productsToPurchaseInfo = foldr
  (\(Product i t) pinfos -> S.insert (InfoPurchasedProduct i) $
    S.insert (InfoPurchasedProductType t) pinfos)
  S.empty

purchaseToTransaction :: Purchase -> Transaction
purchaseToTransaction (Purchase c p) =
  Transaction $ clientToPurchaseInfo c `S.union` productsToPurchaseInfo p
```

### 练习 7-3. 将客户转化为条目

请编写缺失的 `clientToPurchaseInfo` 函数。该函数的类型应为 `Client -> Set PurchaseInfo`，并且需要满足我在定义 `PurchaseInfo` 数据类型时阐述的从客户获取条目的要求。以下是一个演示返回值的测试示例：

```haskell
*> clientToPurchaseInfo (Company "1984 Inc." (Person "George" "Orwell" Male) "Director")
fromList [InfoClientKind KindCompany, InfoClientDuty "Director"]
```

如你所见，从一个简单的 `Client` 即可得到一整个条目集合。