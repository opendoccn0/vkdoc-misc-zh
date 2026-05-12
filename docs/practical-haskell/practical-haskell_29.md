# 第 6 章：使用单子了解你的客户

`priceByProductId` 可能返回一个常量值。

显然，这段代码既不优雅也不可维护。你必须显式地编写一连串针对 `Nothing` 或 `Just` 的检查。此外，如果你想在现有查询之间添加新的查询，则必须重新缩进所有已编写的代码。接下来你将开发一个组合子²，它能够让你编写出更优秀、更易于维护的代码。

[²]: 此刻，你可以将*组合子*看作函数的一个花哨名称。

主要思路是，该组合子应接收一个由 `Maybe` 包装的值。仅当该值是通过 `Just` 构造时，它才会被纳入考量；在其他情况下，直接返回 `Nothing`。如果决定继续处理，则应对 `Just` 所包裹的元素应用一个函数，该函数本身会返回另一个 `Maybe` 值。最终，无论如何都应以应用该函数后得到的 `Maybe` 值作为结果。一旦明确了需求，组合子的编写就变得直截了当了。

```haskell
thenDo :: Maybe a -> (a -> Maybe b) -> Maybe b
thenDo Nothing _ = Nothing
thenDo (Just x) f = f x
```

现在我们使用上述组合子（以中缀形式应用以增强清晰度）重写最初的 `purchaseValue`。以下是新的解决方案：

```haskell
purchaseValue :: Integer -> Maybe Double
purchaseValue purchaseId =
  numberItemsByPurchaseId purchaseId `thenDo` (\n ->
    productIdByPurchaseId purchaseId `thenDo` (\productId ->
      priceByProductId productId `thenDo` (\price ->
        Just $ fromInteger n * price )))
```

新代码明显更加清晰，且更具可维护性。此外，你将解包 `Maybe` 的低级操作隐藏到了一个组合子中，从而提升了可复用性。

**注意：** 请花些时间解析上述函数。将函数参数写在函数体不同行的风格称为*悬挂 lambda*。这在诸如 `thenDo` 等函数组合子的使用中很常见。

一个合理的问题是：为什么需要编写一个新的组合子 `thenDo`？乍一看，这个函数的功能似乎与函子中的 `fmap` 类似。让我们写出它针对 `Maybe` 的特化类型。

```haskell
fmap :: (a -> b) -> Maybe a -> Maybe b
```

这里的问题在于，结果为 `Nothing` 或 `Just` 不能取决于待应用的函数；它完全由输入值决定。如果你尝试使用一个输出类型为 `Maybe b` 的函数，你将得到一个特化的类型。

```haskell
fmap :: (a -> Maybe b) -> Maybe a -> Maybe (Maybe b)
```

而一个被 `Maybe` 双重包装的值并非你所期望的结果。不过，反向情况是可行的：你可以用 `thenDo` 组合子来表达 `fmap`。

```haskell
fmap f x = x `thenDo` (\y -> Just $ f y)
```

因此，新定义的组合子严格比 `fmap` 更强大。它可以用来为 `Maybe` 值编写一个 `fmap` 版本，因为 `fmap` 无法表达 `thenDo` 的行为。可选的**练习 6-4** 要求你验证新的 `fmap` 定义是否正确。

### 练习 6-4：证明你的 fmap 是正确的

使用[第 3 章](https://doi.org/10.1007/978-1-4842-8581-7_3)中介绍的等式推理，证明此 `fmap` 实现是正确的。为此，你应该检查本节中定义的 `fmap` 是否与 `Maybe` 值的 `Functor` 实例工作方式相同，后者将 `Just x` 映射为 `Just (f x)`，将 `Nothing` 映射为 `Nothing`。提示：根据 `Maybe` 值的构造器将求解分为几种情况。换句话说，首先使用一个 case 表达式，在其中对 `Maybe` 类型表达式的两个可能值（即 `Nothing` 和 `Just v`）进行模式匹配。

### 用于状态的组合子

基于成功构建用于链式处理可能失败并返回 `Nothing` 函数的组合子的经验，你可以考虑通过类似方式重构 K-means 算法中的部分代码。将上一版本代码中状态的管理隐藏起来将会很有趣。

我们来思考如何表示一个操作状态的函数。每个函数都将成为真正的构建块，后续将通过你开发的组合子进行链式调用。执行函数前的状态可视为该函数的一个额外参数。因此，如果通常有一个类型为 `a -> b` 的函数，那么一个同时也消耗类型为 `s` 的状态的函数应被类型化为 `a -> s -> b`。该函数还必须携带执行结束时的状态，该状态随后可被传递给下一个期望状态的函数。鉴于函数返回一个类型为 `b` 的值，你可以将其与一个类型为 `s` 的值配对。总之，操作状态的函数具有类型 `a -> s -> (b, s)`。利用你之前处理 `Maybe` 值的经验，你会期望你的组合子具有类似这样的类型：

```haskell
thenDo :: (s -> (a, s)) -> (a -> s -> (b, s)) -> (s -> (b, s))
```

这起初看起来有些笨拙，因为更自然的选择似乎是 `(a, s) -> (a -> s -> (b, s)) -> (b, s)`，即直接将初始计算产生的状态传递给第二个函数。然而，生成一个仍需要初始状态的函数的版本更为有用，因为它允许你组合尚未拥有初始状态的有状态计算，并且也能使从这些示例中浮现的模式更加清晰。由于代码中会大量使用 `s -> (a, s)`，因此为其引入一个类型同义词是合理的。

```haskell
type State s a = s -> (a, s)
```

现在，在组合子的类型中，与 `Maybe` 情况的并行性就更加明显了。

```haskell
thenDo :: State s a -> (a -> State s b) -> State s b
```

组合子的实现很简单。你只需将状态应用于第一个函数，以获取一个结果和一个新状态，然后将该新状态传递给第二个函数。我还在 Haskell 代码中包含了不带类型同义词的类型签名。

```haskell
thenDo :: State s a -> (a -> State s b) -> State s b
-- thenDo :: (s -> (a, s)) -> (a -> s -> (b, s)) -> s -> (b, s)
thenDo f g s = let (resultOfF, stateAfterF) = f s
               in g resultOfF stateAfterF
```

在接下来开发的版本中，仅记录关于质心、误差阈值和步数的信息。这样，将有两组独立的信息：状态本身（由 `State` 组合子进行处理）和你运行算法的向量（作为参数显式传递）。此外，为了将讨论重点放在与状态相关的组合子上，此处代码将不包含 lens 组合子。新的 `KMeansState` 定义如下：

```haskell
data KMeansState v = KMeansState { centroids :: [v]
                                   , threshold :: Double
                                   , steps :: Int }
```

如同处理 `Maybe` 值一样，让我们使用 `thenDo` 组合子重写代码。主函数 `kMeans` 将仅调用 `kMeans'`，后者是使用组合子并带有初始状态的函数。计算结果是一对最终质心和最终状态；你需要使用 `fst` 仅返回第一个元素。

```haskell
newCentroids :: (Vector v, Vectorizable e v) => M.Map v [e] -> [v]
newCentroids = M.elems . fmap (centroid . map toVector)

clusterAssignments :: (Vector v, Vectorizable e v)
                   => [v] -> [e] -> M.Map v [e]
clusterAssignments centrs points =
  let initialMap = M.fromList $ zip centrs (repeat [])
  in foldr (\p m -> let chosenC = minimumBy (compareDistance p) centrs
                    in M.adjust (p:) chosenC m)
           initialMap points
  where compareDistance p x y = compare (distance x $ toVector p)
                                        (distance y $ toVector p)

kMeans' :: (Vector v, Vectorizable e v) => [e] -> State (KMeansState v) [v]
kMeans' points =
  (\s -> (centroids s, s)) `thenDo` (\prevCentrs ->
    (\s -> (clusterAssignments prevCentrs points, s)) `thenDo` (\assignments ->
      -- ... (剩余代码已省略)
```


```haskell
(\s -> (newCentroids assignments, s)) `thenDò` (\newCentrs -> (\s -> ((), s { centroids = newCentrs })) `thenDò` (\_ -> (\s -> ((), s { steps = steps s + 1 })) `thenDò` (\_ -> (\s -> (threshold s, s)) `thenDò` (\t -> (\s -> (sum $ zipWith distance prevCentrs newCentrs, s)) `thenDò`

(\err ->

if err < t then (\s -> (newCentrs, s)) else (kMeans' points) )))))))

initialState :: (Vector v, Vectorizable e v)

=> (Int -> [e] -> [v]) -> Int -> [e] -> Double

-> KMeansState v

initialState i k pts t = KMeansState (i k pts) t 0

kMeans :: (Vector v, Vectorizable e v)

=> (Int -> [e] -> [v]) -> Int -> [e] -> Double -> [v]

kMeans i k pts t = fst $ kMeans' pts (initialState i k pts t)
```

## 第 6 章 使用 Monad 了解你的客户

诚然，为了处理状态而做出这一改动，并未像之前那样带来清晰的表达；你需要一直显式地编写 `s` 参数。那么，我们尝试细化你的组合子，使其更适用于这种情况。请注意，你有三类作用于状态的函数：保持状态不变的函数、访问状态特定成员并返回结果的函数，以及更新状态的函数。让我们为每一类编写定义。

```haskell
remain :: a -> (s -> (a,s))
remain x = \s -> (x,s)

access :: (s -> a) -> (s -> (a,s))
access f = \s -> (f s, s)

modify :: (s -> s) -> (s -> ((), s))
modify f = \s -> ((), f s)
```

**注意** 在前面的代码片段中，我使用了单元类型 `()`。它是一种只有一个元素的类型，即空元组 `()`。通常，当你在函数中需要返回某个值，却实际上没有合适的值时，便会用到它。

`kMeans'` 的重写版本如下：

```haskell
kMeans' :: (Vector v, Vectorizable e v)
=> [e] -> State (KMeansState v) [v]
kMeans' points =
 access centroids `thenDò` (\prevCentrs ->
 remain (clusterAssignments prevCentrs points) `thenDò` (\assignments ->
 remain (newCentroids assignments) `thenDò` (\newCentrs ->
 modify (\s -> s { centroids = newCentrs }) `thenDò` (\_ -> modify (\s -> s { steps = steps s + 1 }) `thenDò` (\_ -> access threshold `thenDò` (\t ->
 remain (sum $ zipWith distance prevCentrs newCentrs) `thenDò` (\
 err ->
 if err < t then remain newCentrs else kMeans' points )))))))
```

## 第 6 章 使用 Monad 了解你的客户

### 剖析组合子

在本节开头，我介绍了处理包含 `Maybe` 值的函数链的方法，并且你了解到开发者可以从名为 `thenDo` 的组合子中获益。你还成功地将这个想法应用到了 `State` 值上。遵循与函子相同的思路，你应该思考这种模式是否可以抽象为一个类型类。

答案是肯定的：`thenDo` 组合子正是 `Monad` 类型类中的 `(>>=)`（读作“绑定”）函数。这个类型类涵盖了所有允许你将某种计算相互组合的类型。你已经看到了两个例子：

- `Maybe` monad 组合了可能失败的函数。
- `State s` monad 组合了跟踪类型为 `s` 的内部状态的函数。

然而，`Monad` 类型类包含的功能不仅仅是绑定。

```haskell
class Monad m where
 return :: a -> m a
 (>>=) :: m a -> (a -> m b) -> m b
 (>>) :: m a -> m b -> m b
 f >> g = f >>= (\_ -> g)
```

**注意** `Monad` 中的 `return` 函数与 C 或 Java 中的 `return` 关键字毫无关系。然而，这是该类型类设计者一个不幸的选择，因为它让人联想到命令式编程。在继续之前，请尽量摆脱这种想法。Monad 本质上与命令式编程、状态或可变性无关（尽管特定的 `Monad` 实例涵盖了这些用例）。

`(>>=)` 的作用已经解释过，现在让我们来看 `return`。这个函数描述了如何使用 monad 包装一个纯值。通常，它也为每种计算描述了你能得到的最简单的元素（仅仅返回一个值）。起初，这似乎极其模糊，因此让我们看看你的 `Maybe` 和 `State` monad 的实现。

## 第 6 章 使用 Monad 了解你的客户

`State s` 的 `return` 实现的具体类型是 `a -> State s a`，或者等价地 `a -> s -> (a,s)`。这是我能想到的唯一实现，它返回传入的值，同时内部状态保持不变。这与上一节中 `remain` 组合子的目的相同。它也符合“最简”状态计算的理念——即完全不改变状态。

对于 `Maybe`，`return` 的类型看起来像 `a -> Maybe a`。因此，你有两种选择：要么将值包装在 `Just` 中返回，要么返回 `Nothing`。在 `return` 的定义中，你已经有了一个要包装的值，因此 `return = Just` 更有意义。

此外，如果你查看讨论不完整数据的那一节的最后示例，你会发现最后一步你使用了 `Just`，而现在你可以将其改为 `return`。

类型类中的下一个函数是 `(>>)`。从它的定义可以看出，它组合了两个计算，使得第二个计算不使用第一个计算的返回值。这听起来可能有些奇怪，但你已经遇到过这种情况。当你在 `State s` monad 中修改状态时，你并不使用该操作的返回值（它总是空元组 `()`）。与许多其他默认实现一样，这里定义这个函数是因为预期某些实例可能为 `(>>)` 提供比默认实现快得多的定义。

**注意** 从历史上看，`Monad` 类型类还包含一个 `fail` 方法。顾名思义，它允许你在计算的某些部分失败时定义 monad 的特殊行为。例如，在 `Maybe` monad 中失败直觉上应该返回 `Nothing`。然而，并非所有 monad 都有合理的 `fail` 定义，`State` 就是一个典型的例子。因此，决定将这个函数移到它自己的类型类中，称为 `MonadFail`。

现在，你已经掌握了足够的信息，可以在前面的示例中使用 monad 代替自定义组合子。练习 6-5 展示了如何做到这一点。

**练习 6-5. 处理不完整数据和 K-Means 的 Monad**

构成 `Maybe` 的 `Monad` 实例的所有部分都已经讨论过。请为其编写实例声明。然后，使用 `(>>=)` 和 `return` 重写 `purchaseValue` 函数。

## 第 6 章 使用 Monad 了解你的客户

你在 `Maybe` 的组合子中发现的另一个有趣事实是，通过使用它，你可以编写出 `fmap` 的正确实现。首先，让我们看看专门用于 `State s` 的 `fmap` 类型是什么样子。

```haskell
fmap :: (a -> b) -> State s a -> State s b -- 使用类型同义词
fmap :: (a -> b) -> (s -> (a,s)) -> (s -> (b,s)) -- 不使用类型同义词
```

实现应该很清晰；只需将函数应用于返回值，并保持状态不变。

```haskell
instance Functor (State s) where
 fmap f gWithState = \s -> let (gResult, gState)
 in g s in (f gResult, gState)
```

在前一节中，你看到还可以使用该节中的组合子为 `Maybe` 定义它，而你已经看到这些组合子是 `Monad` 类型类的函数。

```haskell
fmap f g = g >>= (\x -> return $ f x)
```

确实，这个定义与之前手写的定义等价。好消息是，这个实现适用于任何 monad；也就是说，每个 `Monad` 实例都通过如上定义 `fmap` 而引出一个 `Functor` 实例。它被包含在 `base` 包的 `Control.Monad` 模块中，名称为 `liftM`。

**注意** 如果任何 `Monad` 实例同时也是 `Functor` 的实例，为什么这些类的声明中没有体现出这种关系？事实是，在库中


### 理解单子与`do`表示法

这种关系确实存在，但中间还包含了`Applicative`类型类。也就是说，`Applicative`是`Monad`的超类，而`Functor`又是`Applicative`的超类。第[10](https://doi.org/10.1007/978-1-4842-8581-7_10)章详细描述了`Applicative`类型类及其用途。

#### `do`表示法

单子（Monad）这一概念，由 Phil Wadler（等人）从数学分支*范畴论*引入 Haskell，在 Haskell 库中无处不在。许多计算结构都被发现是`Monad`的实例。鉴于其成功，Haskell 设计者决定在语言中为单子引入特殊语法：即所谓的`do`表示法。

一个`do`块以`do`关键字开头，后跟一系列表达式。在编译时，这些表达式会被翻译成使用`(>>=)`、`(>>)`和`fail`的常规代码。因此，理解这种表示法含义的最佳方式，是考察使用单子函数的各种可能方式，并观察`do`表示法是如何实现它们的。

第一种情况涉及两个计算`f`和`g`，其中第二个计算不依赖第一个计算的任何输入。你已经知道，这对应着将这两个计算顺序执行的表达式`f >> g`。在`do`表示法中，写法如下：

```
do
  f
  g
```

然而，还有另一种可能：第二个函数会使用第一个函数的结果值。对此，有`bind`函数：`f >>= g`。通常，使用`bind`的方式并非如此，而是通过匿名函数为`f`的结果命名：
```
f >>= (\x -> g x)
```

`do`表示法也引入了结果值的命名方式，但使用的是`<-`。具体来说，表达式`f >>= (\x -> g x)`的写法如下：

```
do
  x <- f
  g x
```

此外，还支持引入非单子上下文中进行的计算。例如，你可能需要对之前获取的数字调用`(+)`。但如果按以下方式编写，编译器会报错，因为加法运算没有所需的返回类型——该类型应为`m a`，其中`m`是一个单子：

```
do
  number1 <- obtainNumber1   -- 或任何 Maybe 值，如 Just 3
  number2 <- obtainNumber2   -- 或任何 Maybe 值，如 Just 5
  sum <- number1 + number2
  return $ sqrt sum
```

一种解决方案是将倒数第二行改为`sum <- return $ number1 + number2`，但这引入了不必要的负担。最好的做法是使用`let`表达式。

```
do
  number1 <- obtainNumber1
  number2 <- obtainNumber2
  let sum = number1 + number2
  return $ sqrt sum
```

注意，在这种`let`表达式后面无需写`in`。

此前我提到，你可以在`let`和`where`块以及函数声明中直接使用模式匹配。在`do`块中使用`<-`或`let`时，同样可以这样做。如果你还记得，这样做存在返回值与模式不匹配的风险。在这些情况下，编译器会自动添加一个对`error`的调用，并附带适当的信息。而在使用`do`表示法时，行为会稍有不同。编译器不会调用`error`，而是调用该单子的`fail`函数。例如，以下代码：

```
do
  True <- willThatHold   -- 占位符，代表一个返回 Maybe Bool 的函数
  f 5
```

会被编译器转换为一个显式处理非`True`值的分支版本，即使代码中并未出现该部分。

```
willThatHold >>= \x ->
  case x of
    True -> f 5
    _    -> fail "error"
```

反过来，这种对`fail`的调用意味着这段代码的类型不仅要求`Monad`，还要求更严格的`MonadFail`。任何时候，当你检查单子计算返回值的结构时，都应预料到会出现`MonadFail`约束。



#### `do` 块的强大之处

`do` 块的强大之处在于它不局限于仅有两个表达式；其语法也适用于更多表达式的脱糖（desugaring）。例如，如果你有以下代码：

```
do x <- f
   g
   y <- h x
   return y
```

## 第六章 了解你的客户端：使用单子（Monads）

前面的版本比其对应的转换更易读，如下所示：

```
f >>= (\x -> g >> (h x -> (\y -> return y)))
```

使用`do`表示法时，`Maybe`的例子看起来更加优雅。

```
purchaseValueWithDo :: Integer -> Maybe Double
purchaseValueWithDo purchaseId
  = do n <- numberItemsByPurchaseId purchaseId
       productId <- productIdByPurchaseId purchaseId
       price <- priceByProductId productId
       return $ fromInteger n * price
```

### 使用`mtl`包中的`State`实现

对于 K-means 实现，你可以停止使用自己构建的数据类型，转而使用`Control.Monad.State`模块中的`State`实现。`mtl`（来自 Monad Transformers Library）是构成 Haskell 平台的基础库之一（与`base`或`containers`并列）。它包含许多不同单子的实例以及所有单子的实用函数。

特别地，它包含了所编写的`access`和`modify`组合子的等价物。该实现不通过函数获取部分状态，而是通过`get`函数提供对完整状态的访问。利用`State`也是一个函子（functor）的事实，你可以将`access`函数提升到`get`的结果上，从而编写`access`。

```
access :: (s -> a) -> State s a
access f = fmap f get
```

由于这种只获取部分状态的方式经常使用，`mtl`为此任务提供了一个`gets`函数。

该实现还允许你通过`put`函数完全改变内部状态。此外，还可以通过一个同样名为`modify`的函数来更新状态。基于所有这些信息，`kMeans'`的实现如下：

```
kMeans' :: (Vector v, Vectorizable e v)
        => [e] -> State (KMeansState v) [v]
kMeans' points = do prevCentrs <- gets centroids
                    let assignments = clusterAssignments prevCentrs points
                        newCentrs = newCentroids assignments
                    modify (\s -> s { centroids = newCentrs })
                    modify (\s -> s { steps = steps s + 1 })
                    t <- fmap threshold get
                    let err = sum $ zipWith distance prevCentrs newCentrs
                    if err < t then return newCentrs else kMeans' points
```

### 使用`State`数据类型的选项

最后，当使用`mtl`中的`State`数据类型时，你有多种选项来提供初始状态并执行完整计算。这些选项可以通过它们的类型来概括；每个选项返回一组不同的信息。

```
runState  :: State s a -> s -> (a,s)  -- 返回值与最终状态
evalState :: State s a -> s -> a      -- 仅返回值
execState :: State s a -> s -> s      -- 仅返回最终状态
```

对于 K-means，我们只关心返回值，因此需要使用第二个选项。

```
kMeans :: (Vector v, Vectorizable e v) => Int -> [e] -> Double -> [v]
kMeans n pts t = evalState (kMeans' pts) (initializeState n t)
```

### 单子定律（Monad Laws）

请注意，并非所有`(>>=)`和`return`的定义都能构成真正的单子。与函子一样，`Monad`类型类对其实例的行为施加了一些定律。这些定律不会被编译器检查，但如果你不希望用户或编译器在代码中引入细微的错误，则必须满足它们。如果第一次阅读时未能理解所有细节，也无需担心。这些信息仅在设计新的单子时有用，对于使用单子则完全不需要。

前两条定律将绑定操作与`return`关联起来：

- `return a >>= f`必须等价于`f a`，或者用`do`表示法表示：`do { x <- return a; f x }`必须等价于简单的`do { f a }`。也就是说，无论是对通过`return`封装到单子中的值应用计算，还是直接应用该计算，结果都不会改变。
- `x >>= return`必须等价于`x`，或者用`do`表示法表示：`do { y <- m; return y }`必须等价于`do { m }`。这意味着，当从另一个计算中进行绑定时，`return`只是对值进行解包并再次封装。



