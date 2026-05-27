# 5. 异常

在任何编程语言中，错误处理都是一项重要任务。通常，当我们谈论程序中的意外行为时，会涉及两个术语：错误（error）和异常（exception）。我们需要区分它们，以便为程序做出适当的决策。

异常这个术语在编程中比错误更新。异常表示运行时预期的、但不正常的情况；而错误表示不准确性，只能通过更改程序来解决。

以下是不同类型的错误：

-   **语法错误**。由于编程语言中存在“拼写”错误而发生。
-   **语义错误**。由于语句使用不正确而发生。
-   **逻辑错误**。由于某些规范未被遵守而发生。

以下是不同阶段的错误：

-   **编译时错误**。由编译器识别出的语法错误和静态语义错误。
-   **运行时错误**。编译器未识别出的动态语义错误和逻辑错误。

## 错误

以下是 Haskell 编程中的错误和异常函数：

-   **错误**：`error`、`assert`、`Control.Exception.catch`、`Debug.Trace.trace`
-   **异常**：`Prelude.catch`、`Control.Exception.catch`、`Control.Exception.try`、`IOError`、`Control.Monad.Error`

注意，关键字 `catch` 属于两个类别。但仔细看：它们是不同的，因为 `Prelude.catch` 仅管理异常；而 `Control.Exception.catch` 用于捕获未指定值的类型（例如 `undefined`、`error` 和许多其他东西）。

### 使用 `error` 函数

`error` 函数属于 `Prelude`，它会停止程序的执行并返回带有自定义文本的错误消息。`undefined` 是一种特殊类型的 `error`，带有标准文本。在实践中，Haskell 中的未定义值和无限循环之间没有区别。广义上讲，`error` 和 `undefined` 是相同的。

```
let a = a + 2 in a :: Int
```

抛出、生成或指示错误条件的最简单方法是使用 `error` 函数。以下是一个计算斐波那契数列第 n 个数的函数。

```
fibo 0 = 1
fibo 1 = 1
fibo n = fibo(n-1) + fibo(n-2)
Prelude> fibo 3
```

如果输入小于零会发生什么？

```
Prelude> fibo (-1)
*** Exception: : Non-exhaustive patterns in function fibo
```

为了避免这种情况，我们可以按如下方式完善我们的函数。

```
fibo n | n < 0 = error "参数应该为正数！"
fibo 0 = 1
fibo 1 = 1
fibo n = fibo(n-1) + fibo(n-2)
```

在实践中，`error` 函数不用于错误处理；相反，会使用 `Maybe` 或 `Either`，如接下来两节所示。

### `Maybe`

让我们从一个简单的例子开始。我们有一个整数列表，并希望用某个数去除每一个整数。

```
Prelude> divide x = map (x `div`)
divide :: Integral b => b -> [b] -> [b]
Prelude> divide 100 [2, 10, 20, 50]
[50,10,5,2]
```

前面的函数如我们所愿地工作。我们可以用无限列表来测试它，结果如下。

```
Prelude> take 10 (divide 100 [1..])
[100,50,33,25,20,16,14,12,11,10]
```

但除法有一个特殊情况：除以零。让我们看看会发生什么。

```
Prelude> take 10 (divide 100 [0..])
[*** Exception: divide by zero
Prelude> divide 100 [2, 10, 0, 20, 50]
[50,10,Prelude> *** Exception: divide by zero
```

在第一个例子中，我们得到了 `divide by zero` 错误，因为我们的列表以零开头。在第二个例子中，你可以看到惰性初始化是如何应用的：允许的除法被计算出来，而当 `0` 成为被除数时，我们得到了 `divide by zero` 错误，程序便停止了。

我们该如何避免先前的那种情况呢？

让我们使用 `Maybe`、`Nothing` 或 `Just`。

```
divide :: Integral x => x -> [x] -> Maybe [x]
divide _ [] = Just []
divide _ (0:_) = Nothing
divide a (b:ys) =
case divide a ys of
Nothing -> Nothing
Just res -> Just ((a `div` b) : res)
```

使用 `Maybe` 是表明发生错误的最常见方法。另一种方式是，如果列表中包含零元素，则返回 `Nothing`。如果 `0` 不在列表中，则返回 `Just`。

```
Prelude> divide 100 [2, 10, 0, 20, 50]
Nothing
Prelude> divide 100 [2, 10, 20, 50]
Just [50,10,5,2]
Prelude> divide 100 [1..]
*** Exception: stack overflow
```

前两个例子完美运行，但如果列表是无限的，我们就会得到一个错误。这是由于使用了 `Maybe` 导致的。因为结果是 `Maybe [x]`，所以需要遍历整个列表来判断它是否包含 `0` 元素。而且，在 `divide` 的每个阶段，在计算当前结果之前，需要先知道前一个结果。因此，在错误处理版本的 `divide` 函数中，无限列表不能作为输入被接受。

在大多数程序中，我们知道程序会崩溃的特殊情况。让我们思考列表中的两个简单函数：`head` 和 `tail`。如果输入列表是空列表，那么在这两种情况下我们都会得到错误。

```
Prelude> head []
*** Exception: Prelude.head: empty list
Prelude> tail []
*** Exception: Prelude.tail: empty list
```

让我们编写我们自己的 `head` 和 `tail` 函数，在其中处理空列表的情况。我们从 `tail` 函数开始。

```
tailEmptyHandling :: [x] -> Maybe [x]
tailEmptyHandling [] = Nothing
tailEmptyHandling (_:ys) = Just ys
```

当我们使用这个函数时，得到以下结果。

```
Prelude> tailEmptyHandling []
Nothing
Prelude> tailEmptyHandling [1,2,3]
Just [2,3]
```

如果我们想要一个无限列表的尾部，我们可以这样做，实际上我们只得到了一个无限列表的前 `10` 个元素。

```
Prelude> case tailEmptyHandling [1..] of {Nothing -> Nothing; Just a -> Just (take 10 a)}
Just [2,3,4,5,6,7,8,9,10,11]
```

接下来，让我们看看 `head` 函数是什么样的。

```
headEmptyHandling :: [x] -> Maybe x
headEmptyHandling [] = Nothing
headEmptyHandling (y:_) = Just y
```

这些是结果。

```
Prelude> headEmptyHandling []
Nothing
Prelude> headEmptyHandling [1,2,3]
Just 1
```

所以，你已经看到如何为 `head` 和 `tail` 函数处理空列表或无限列表了。现在，让我们回到之前的例子，并记住：如果列表包含一个 `0` 值，无论索引是多少，结果都将是 `Nothing`。但是我们希望只对 `0` 值返回 `Nothing`，而对其他元素返回除法的结果。我们可以这样做。

```
divide :: Integral x => x -> [x] -> [Maybe x]
divide divident divisor =
map ok divisor
where ok 0 = Nothing
ok x = Just (divident `div` x)
```

以下是结果。

```
Prelude> divide 100 [2, 10, 20, 50]
[Just 50,Just 10,Just 5,Just 2]
Prelude> divide 100 [2, 10, 20, 0, 50]
[Just 50,Just 10,Just 5,Nothing,Just 2]
```

# Haskell 中的错误处理：从 `Either` 到异常

## 概述

我们使用了 `divide :: Integral x => x -> [x] -> [Maybe x]` 而不是 `divide :: Integral x => x -> [x] -> Maybe [x]`，这个事实有助于保持惰性。一个重要的好处是，你可以精确地看到除法的特殊情况发生在哪里。

有一个有用的库叫做 `safe`，可以在这个网页找到。它很有用，因为它作用于 `Data.List` 并在不同情况下抛出异常。对于每一个不安全的函数，都有多个版本。例如，`tail` 有以下版本。

* `tail :: [a] -> [a]`：在 `tail []` 上会发生错误。
* `tailMay :: [a] -> Maybe [a]`：将错误转换为 `Nothing`。
* `tailDef :: [a] -> [a] -> [a]`：错误时返回的默认值。
* `tailNote :: String -> [a] -> [a]`：可用于特定的错误消息。
* `tailSafe :: [a] -> [a]`：如果可能，返回一个合理的默认值；对于 `tail` 的情况返回 `[]`。

## `Either`

`Either` 的使用与 `Maybe` 类似，但有一个重要的区别：`Either` 可以为失败和成功都绑定关联信息。一个返回 `Either` 的函数有两边：正确/正确的值用 `Right` 返回，错误/错误的值用 `Left` 返回。`Right/Left` 与成功/失败的关联并非强制。你可以反过来绑定它们，但约定是 `Right` 边关联成功，`Left` 边关联失败。

下面展示了使用 `Either` 编写的 `divide` 函数。

```haskell
divide :: Integral x => x -> [x] -> Either String [x]
divide _ [] = Right []
divide _ (0:_) = Left "divide: found 0"
divide divident (divisor:ys) =
  case divide divident ys of
    Left y -> Left y
    Right outputs -> Right ((divident `div` divisor) : outputs)
```

这些是结果。

```
Prelude> divide 100 [2, 10, 20, 50]
Right [50,10,5,2]
Prelude> divide 100 [2, 10, 0, 20, 50]
Left "divide: found 0"
```

`Either` 的实现与 `Maybe` 的实现类似。这里，`Right` 对应 `Just`，而 `Left` 对应 `Nothing`。`Either` 的一个重要特性是你可以编写自己的失败消息。下面的例子做了修改，添加了对除以 `2` 的限制。

```haskell
data DivisionError x = DivisionZero
                     | IllegalDivisor x
                     deriving (Eq, Read, Show)

divide :: Integral x => x -> [x] -> Either (DivisionError x) [x]
divide _ [] = Right []
divide _ (0:_) = Left DivisionZero
divide _ (2:_) = Left (IllegalDivisor 2)
divide divident (divisor:ys) =
  case divide divident ys of
    Left y -> Left y
    Right outcomes -> Right ((divident `div` divisor) : outcomes)
```

下面展示了调用我们函数的结果。

```
Prelude> divide 100 [2, 10, 0, 20, 50]
Left (IllegalDivisor 2)
Prelude> divide 100 [12, 10, 0, 20, 50]
Left DivisionZero
Prelude> divide 100 [12, 10, 20, 50]
Right [8,10,5,2]
```

## 异常

与许多编程语言一样，Haskell 允许你处理异常。Haskell 仅在 `IO` 单子中捕获异常，因为计算的求值顺序是不确定的。不需要特殊的语法，因为捕获异常的技术主要是通过函数实现的。

`Control.Exception` 是一个处理异常的重要模块。该模块中包含多个不同的函数，并定义了许多用于处理异常的类型。所有发生的异常都具有 `Exception` 类型，因为它是主要的异常类型。

`try` 是一个常见的异常处理函数。它有两个分支：`Left` – 返回异常信息，以及 `Right` – 如果程序成功运行则返回输出结果。让我们看下面的例子。

```
Prelude> :m Control.Exception
Prelude > let a = 2 `div` 2
Prelude > let b = 2 `div` 0
Prelude > print a

Prelude > print b
*** Exception: divide by zero
Prelude > try (print a) :: IO (Either SomeException ())

Right ()
Prelude > try (print b)
Left divide by zero
```

首先，我们直接调用了 `print` 函数，没有处理可能发生的异常。然后，我们使用 `try` 函数来捕获调用 `print` 时可能出现的异常。异常是在调用 `print` 函数时抛出的，而不是在定义 `b` 时抛出的。当预期的情况发生时（即成功打印一个有效结果），会显示两行输出：第一行由 `print` 产生，输出结果 1；第二行由 GHCI 产生，表明函数已成功调用，未发生异常。

### 惰性求值与异常

让我们运行以下程序。

```
Prelude> let c = undefined
Prelude > try (print c)
Left Prelude.undefined
Prelude > outcome <- try (return c)
Right *** Exception: Prelude.undefined
```

如你所见，将 `undefined` 值赋给 `c` 没有问题，但当你尝试打印它时，就会发生异常。但是，为什么在出现异常时却显示 `Right *** Exception: Prelude.undefined`？这是因为 `Right` 来自于赋值操作，该操作执行成功，但当它尝试打印 `undefined` 时，就遇到了异常。

为避免此类情况，请使用 `evaluate`。

```haskell
Prelude > let c = undefined
Prelude > outcome <- try (evaluate c)
Left Prelude.undefined
```

`evaluate` 类似于 `return`，但它会强制系统分析输入值。

### `handle` 函数

大多数时候，我们希望程序在成功时正常运作。但其他时候，我们希望在失败时也能正常运作；例如，我们希望显示一条消息。为此，可以使用 `handle` 函数，它有两个参数：第二个参数是我们要调用的函数，第一个参数则在失败时被调用。

```
Prelude> :m Control.Exception
Prelude > let a = 2 `div` 2
Prelude > let b = 2 `div` 0
Prelude > handle (\_ -> putStrLn " Divide by zero ") (print a)

Prelude > handle (\_ -> putStrLn "Divide by zero") (print b)
Divide by zero
```

在上面的例子中，我们使用了一种蛮力方式，因为无论发生何种异常，显示的消息都是相同的。你可以改用 `handleJust`，它允许你针对特定类型的异常进行处理，前提是这些元素由单一类型的异常描述。对于其他类型的异常，如算术异常、I/O 异常、自定义异常等，则需要更强大的机制，例如 `Catch`。

```haskell
import Control.Exception

exceptionCatch :: Exception -> Maybe ()
exceptionCatch (ArithException IllegalDivision) = Just ()
exceptionCatch _ = Nothing

handle :: () -> IO ()
handle _ = putStrLn "We have an illegal operation: 0 as divisor."

myPrint :: Integer -> IO ()
myPrint a = handleJust exceptionCatch handle (print a)
```

# 异常处理

`exceptionCatch` 是一个函数，用于判断是否发生了目标异常。如果发生，则返回 `Just()`，并执行 `handle` 函数；否则返回 `Nothing`。

```
Prelude> let a = 2 `div` 2
Prelude > let b = 2 `div` 0
Prelude > myPrint a

Prelude > myPrint b
We have an illegal operation: 0 as divisor.
```

## 输入/输出异常

在大多数情况下，异常是由于输入/输出操作引起的。为此，Haskell 提供了一个名为 `System.IO.Error` 的特殊模块，该模块定义了主要的 `try` 和 `catch` 函数。如果发生的异常不是 `IOError` 类型，则不会被捕获。

**注意**

`System.IO.Error` 和 `Control.Exception` 具有相同的函数，但行为不同。你需要小心地导入这些模块。如果同时导入两者，那么在使用它们的函数时会出现错误，因为调用会产生歧义。因此，你需要限定地导入它们，或者隐藏其中一个模块的符号。另一个需要记住的重要方面是，`Prelude` 使用的默认 `catch` 是 `System.IO.Error` 版本。

## throw 函数

异常处理的另一个方面是 `throw`。在本章前面的例子中，异常是由系统抛出的，但我们也可以自己抛出异常。最常用于此目的的函数有 `throw`、`throwIO` 和 `ioError`：

*   `throw` 属于 `Control.Exception`，它可以生成任何 `Exception` 类型的异常。
*   `throwIO` 属于 `Control.Exception`，但它仅针对 `IO` 单子生成异常（类型为 `Exception`）。
*   `ioError` 属于 `Control.Exception` 和 `System.Error.IO`，用于生成与 `I/O` 相关的异常。

### 动态异常

`Data.Dynamic` 和 `Data.Typeable` 模块用于处理动态异常。它们非常有用，尤其是在处理数据库时，因为它们能返回 SQL 查询产生的错误。通常，SQL 异常包含三个要素：表示错误代码的数字、状态以及消息。在本节中，我们将实现一个模拟 SQL 错误的函数。

```haskell
{-# LANGUAGE DeriveDataTypeable #-}
import Data.Dynamic
import Control.Exception
data SqlException = SqlException {state :: String,
exceptionCode :: Int,
exceptionMessage :: String}
deriving (Eq, Show, Read, Typeable)
```

在最后一行代码中，该数据类型通过派生自 `Typeable` 而变得可用于动态类型。第一行用于生成一个 `Typeable` 类型的对象。

下面定义了实现 `catch` 并处理 SQL 错误的函数。请注意，Haskell 的 `catch` 和 `handle` 无法识别该错误，因为它不属于 `Exception` 类型类。

```haskell
{- | 该函数执行指定的 IO 命令。
当发生 SqlException 时，执行给定的处理程序并返回其结果。
当我们的异常未发生时，则正常运行。-}
catchSqlEception :: IO x -> (SqlException -> IO x) -> IO x
catchSqlEception =  catchDyn
{- | 这与 catchSql 相同，但参数顺序被交换。-}
handleSqlException :: (SqlError -> IO x) -> IO x -> IO x
handleSqlException = flip catchSql
```

`catchDyn` 被限制为仅捕获 `SqlException`。

如果程序抛出一个异常，但未被任何函数捕获，它将显示一条常见的错误信息；但对于系统未知的动态异常，消息将不会清晰。取而代之的是，我们可以在程序中添加一个特性，以便能够捕获所有异常。

```haskell
{- | 捕获 SqlException，然后将其重新抛出，
类似于 IO 错误和失败。 -}
featureHandleSqlException :: IO x -> IO x
featureHandleSqlException activity =
catchSql activity myHandler
where myHandler ex = fail ("Sql exception occured " ++ show ex)
```

下面抛出 `SqlException` 异常。

```haskell
throwSqlException :: String -> Int -> String -> a
throwSqlException state exceptionCode exceptionMessage =
throwDyn(SqlException state exceptionCode exceptionMessage)
throwSqlExceptionIO :: String -> Int -> String -> IO x
throwSqlExceptionIO state exceptionCode exceptionMessage =
evaluate (throwSqlException state exceptionCode exceptionMessage)
```

让我们看看它的运行效果。

```
ghci> throwSqlExceptionIO "state" -100 "exception message"
*** Exception: (unknown)
ghci> featureHandleSqlException $ throwSqlException "state" -100 "exception message"
*** Exception: user error (SQL error: SqlError {state = "state", exceptionCode = -100, exceptionMessage = "exception message"})
ghci> featureHandleSqlException $ fail "non-Sql exception"
*** Exception: user error (non-Sql exception)
```

## 总结

在本章中，你学习了：

*   Haskell 中如何使用错误。
*   使用 `Maybe` 和 `Either` 的区别。
*   Haskell 中的 `异常`。
*   惰性求值处理异常的方式。
*   用于输入和输出的异常。
*   `handle` 和 `throw` 函数的工作方式。
*   关于动态异常。