# 取消操作

在处理交互式应用时，一个线程可能需要在特定情况下中断另一个线程的执行。以下是一些常见的例子。

* 在 Web 应用中，客户端按下了“中止”按钮。在这种情况下，某些活动需要被中止；例如，一个线程正在下载内容，或一个线程正在运行脚本，或一个线程正在渲染页面。
* 某个应用的一个线程运行着界面，另一个线程执行密集计算；如果客户端正在用户界面中更改参数，则需要中止计算线程。
* 通常，在基于服务器的应用中，客户端在关闭连接之前有时间发出请求。这种方法可以防止任何残留的、占用大量资源的挂起连接。

决定目标线程是否具有接受取消的属性，还是在特定情况发生时立即关闭，这一点非常重要。这代表了一种权衡。

* 当线程可以选择时，会带来风险，因为线程可能暂时无响应，甚至更糟，可能永久无响应。当线程不响应时，可能导致挂起或死锁，从客户端的角度来看，这是非常糟糕的。
* 当取消操作是异步的时，程序中改变状态的部分必须免受取消操作的影响；否则，更新可能会在不恰当的时机被中断，并可能使信息片段处于不当状态。

实际上，我们必须在仅实现第一个选项和同时实现两个选项之间做出选择。如果预选了第二个选项，则在关键部分期间，保护关键部分会导致改变选择行为。

## 同步与异步取消

在几乎所有命令式语言中，第二个选项默认行为并未启用，因为程序中存在许多改变状态的部分。Haskell 的一个主要优点是，大多数代码是函数式的，因此一个条件可以中止或安全地挂起一个线程，然后重新加载该线程而不产生副作用。此外，具体到 Haskell，在纯函数式程序中，线程无法询问取消条件（根据函数式程序本身的定义），因此它会隐式地取消。

因此，完全异步取消在 Haskell 中代表了合理的隐式选择。唯一的规划问题是决定程序在 `IO` monad 中控制取消的方式。

在本章中，我们主要讨论线程的异步取消，这是一个敏感的话题，因为它可能发生在程序执行的关键时刻。程序中使用异步取消的方式应在 `IO` monad 的代码中确定。

## 在Haskell中的实现

在异常处理中，一个非常有用的函数是来自 `Control.Exception` 模块的 `bracket`。

```
bracket :: IO a -> (a -> IO b) -> (a -> IO c) -> IO c
```

这个函数允许程序员设置异常处理，以便释放某些资源或执行清理操作。如果调用 `bracket a b c`，那么 `a` 代表分配资源的操作，`b` 代表释放资源的操作，`c` 代表实际执行工作的操作。以下是 `bracket` 的定义。

```
bracket :: IO a -> (a -> IO b) -> (a -> IO c) -> IO c
bracket ahead after current = do
a <- ahead
c <- current a `onException` after a
after a
return c
```

你已经知道异常是 `IO` monad 的一个有用部分，而使用 `IO` monad 编写代码的最佳实践是利用 `bracket`，并以恰当的方式获取和释放资源。一个重要的特性是，即使线程被中止，`bracket` 也应继续其工作。因此，在这种情况下，取消操作应表现为一种异常。异常和取消之间存在巨大区别。例如，一种情况是用户尝试打开一个已不存在的文件时发生异常；另一种情况是用户点击“中止”按钮时发生异常。在第二个例子中，它是一个异步异常，因为中断是意料之外的。使用 `throw` 和 `throwIO` 时发生的异常被称为同步异常。

如果我们想使用异步异常，Haskell 提供了一个强大的原语，称为 `throwTo`，它可以将异常从一个线程抛出到另一个线程。

```
throwTo :: Exception e => ThreadId -> e -> IO ()
```

与同步异常相同，`throwTo` 的参数必须是 `Exception` 类型。`ThreadId` 是先前运行 `forkIO` 的输出。它可以代表一个正在运行、被阻塞或已结束的线程。为了演示如何使用 `throwTo`，我们将创建一个小程序，在其中使用新的 `Async` 类型（如下定义）来处理错误。在这个程序中，用户正在并发下载网页，并且可以通过按 Q 键来退出下载。以下是带有解释的代码。

* 当 `MVar` 包含 `Right a` 时，表示计算已成功完成并返回值 `a`；当它包含 `Left e` 时，表示计算抛出了异常 `e`。
* 该操作被包含在 `try` 中，`try` 输出 `Either SomeException a` —— 这是 `MVar` 所需的类型。
* 等待 `Async` 的结果有两种方式。第一种方式是 `waitCatch`，它返回 `Either SomeException a`，这意味着可以立即处理结果。第二种方式是使用 `wait`，其类型如下。当 `wait` 发现在 `Async` 中发生了异常时，它会再次抛出该异常。

```
data Async a = Async (MVar (Either SomeException a)) -- 1
async :: IO a -> IO (Async a)
async something = do
variable <- (try something)                           -- 2
variable :: IO (Either SomeException a)              -- 3
waitCatch (Async var) = readMVar variable
wait :: Async a -> IO a                              -- 4
wait a = do
x <- waitCatch a
case x of
Left b -> throwIO b
Right a -> return a
```

```
wait :: Async a -> IO a
```

前面的示例被扩展以支持取消。新增了以下 `cancel` 操作。

```
cancel :: Async a -> IO ()
```

此函数中止一个现有的 `Async`。如果操作已经结束，那么 `cancel` 函数不会有任何影响。

`cancel` 的实现需要运行该 `Async` 的线程的 `ThreadId`；因此，它需要将其与保存输出的 `MVar` 一起注册到 `Async` 类型中。所以，`Async` 类型具有以下定义。

```
data Async a = Async ThreadId (MVar (Either SomeException a))
```

如下实现 `cancel`。

```
cancel :: Async a -> IO ()
cancel (Async t var) = throwTo t ThreadKilled
```

`ThreadKilled` 属于 `Control.Exception` 模块。当一个线程被调用时，即使它已经被取消，`cancel` 也会抛出此异常。

我们现在需要实现一个 `async` 操作，该操作将从 `Async` 构造函数中保存 `forkIO` 函数的输出，即 `ThreadID`。

```
async :: IO a -> IO (Async a)
async something = do
mVar <- newEmptyMVar
tVar <- forkIO (do r <- try something; putMVar mVar r)
return (Async tVar mVar)
```

以下是一个示例（来自 Simon Marlow 的讲座《Parallel and Concurrent Haskell》，也可在此处获取 [`https://github.com/simonmar/parconcexamples/blob/master/geturlscancel.hs`](https://github.com/simonmar/parconcexamples/blob/master/geturlscancel.hs)），其中下载网页，但我们希望也能选择取消下载。

# 使用 `mask` 处理异步异常

在前一节的开始部分，我们提到一个破坏性的取消操作可能发生在某个重要动作的中间。例如，当一个更新过程被突然中断时，数据会处于一种不确定的状态，也许是永久性的。这就是为什么你应当监督异步异常在运行关键代码段时发生的方式。一种解决方案可能是延迟异步异常，直到关键代码段执行完毕；但这种方法并非我们实际所需。

让我们设想以下场景：一个线程调用了 `takeMVar`，它使用 `MVar` 的值进行计算，然后将结果通过 `MVar` 存储。实现应当允许异步异常，但同时，它应当是安全的。例如，如果在计算过程中发生了异步异常，那么 `MVar` 的值将会为空。但这并非应有的结果；相反，初始值应当被放回 `MVar` 中。

以下是一段说明该场景的代码。函数 `situation` 有两个参数：一个名为 `m` 的变量，其类型为 `MVar`；以及一个函数 `f`，它对 `m` 的值在 `IO` 单子中进行计算。

```haskell
situation :: MVar a -> (a -> IO a) -> IO ()
situation m f = do
  a  do putMVar mVar a; throw e  -- 2
  putMVar mVar rVar                                     -- 3
```

有两个地方 `MVar` 会失去其值：从 1 到 2，以及从 2 到 3。实际上，我们无法直接干预以确保 `MVar` 的值不为空。但 Haskell 包含一个强大的组合子，名为 `mask`。

```haskell
mask :: ((IO a -> IO a) -> IO b) -> IO b
```

## `mask` 的好处

`mask` 的好处在于它能延迟异步异常，以便其参数有足够的时间成功执行。这有点难以理解，但以下是一个展示该组合子如何运作的示例。

```haskell
situation :: MVar a -> (a -> IO a) -> IO ()
situation mVar f = mask $ \restore -> do
  a  do putMVar mVar a; throw e
  putMVar mVar rVar
```

`mask` 的参数是一个函数，该函数将 `restore` 函数作为参数。在 `mask` 的参数执行期间，`restore` 会将异步异常恢复到其实际状态。

这个描述的方法很有用，因为它为我们的问题带来了解决方案：异常只能在 `(f a)` 运行时被引发，并且有一个处理器来捕获所有发生的异常。

但我们并未解决所有问题，因为存在以下风险：`takeMVar` 被阻塞了太长时间，并且它处于内部的 `mask` 组合子中，因此线程将无法响应。此外，在 `takeMVar` 执行时，没有相关理由去隐藏异常，反而异常几乎可以一直发生到 `takeMVar` 即将返回的阶段。

另一方面，在 Haskell 中，根据定义，`takeMVar` 应当如描述的那样运行。只有少数操作在执行过程中会被中断，其中包括 `takeMVar`，因为 `takeMVar` 可能阻塞一段未知的时间，并且每个可能阻塞一段未知时间的操作都被标记为可中断的。这些特殊类型的操作可能会被异步异常中断，即使它们位于 `mask` 组合子内部。

在 `mask` 内部，异步异常不再是异步的，但它们可以由计算激活。因此，异步异常在 `mask` 组合子内部变成了同步异常。可能被中断的操作是那些可能阻塞一段未定义时间的操作。这在几乎所有情况下都是预期的行为，就像在我们的示例中一样。

## 回到 `situation` 函数

让我们回到 `situation` 函数。`putMVar` 可能被阻塞一段未定义的时间，因此它是可中断的，这使我们得出结论：`problem` 函数仍然不安全，因为异步异常可能通过阻塞 `putMVar` 而发生。

操作可被中断这一特性定义得非常严谨，因此 `situation` 函数是安全的。这是因为一个操作只有在它真正阻塞时才会被中断；但这不适用于 `putMVar`，因为当它被调用时，`MVar` 的值绝对是空的，所以它不会被中断。

我们确定 `MVar` 确实是空的吗？实际上，我们并不完全确定，因为在 `problem` 函数中执行了 `takeMVar` 之后，另一个线程可能调用 `putMVar` 函数作用于同一个 `MVar`。不过，我们知道 `MVar` 是以一种一致的方式执行的，即每次调用 `takeMVar` 之后都会紧跟一个 `putMVar`。这代表了大量 `MVar` 操作的一种常见模式——对 `MVar` 的特定使用带来了一种协议，在该协议中，操作必须成功，否则就有死锁的风险。

## `uninterruptibleMask`

最终，有一个解决方案允许函数不被中断，并且异步异常不发生。这个解决方案是 `uninterruptibleMask`。

```haskell
uninterruptibleMask :: ((IO a -> IO a) -> IO b) -> IO b
```

这与 `mask` 相同，但它不允许异步异常中断那些可中断的函数。你需要小心使用 `uninterruptibleMask`，因为错误使用它可能导致严重的损害，比如应用程序将不再响应。

## `MaskingState`

出于调试目的，`Control.Exception` 库中有一个很棒的函数，允许我们验证当前线程是否处于 `mask` 状态。

```haskell
getMaskingState :: IO MaskingState
data MaskingState
  = Unmasked
  | MaskedInterruptible
  | MaskedUninterruptible
```

如你所见，`getMaskingState` 每次可能返回三个构造函数之一，它们非常直观。

- `Unmasked`：目标线程不在 `mask` 或 `uninterruptibleMask` 内部。
- `MaskedInterruptible`：目标线程在 `mask` 内部。
- `MaskedUninterruptible`：目标线程在 `uninterruptibleMask` 内部。

## 高级组合子 `modifyMVar`

有一些更高级的组合子可以免除程序员使用 `mask` 组合子的必要性。例如，之前的 `problem` 函数由 `Control.Concurrent.MVar` 库提供，其名称为 `modifyMVar`，因为它适用于对 `MVar` 进行操作。

```haskell
modifyMVar_ :: MVar a -> (a -> IO a) -> IO ()
```

`modifyMVar` 的另一个变体允许在 `MVar` 的新内容之外返回不同的结果。

```haskell
modifyMVar :: MVar a -> (a -> IO (a, b)) -> IO b
```

以下是一个简单的示例，实现了著名的比较并交换（CAS）操作。

---
以下是代码段的排版内容：

```
sites = ["http://www.google.com",
"http://www.bing.com",
"http://www.yahoo.com",
"http://www.wikipedia.com/wiki/Spade",
"http://www.wikipedia.com/wiki/Shovel"]
main = do
as <- mapM (async . timeDownload) sites                     -- 1
forkIO $ do                                                 -- 2
hSetBuffering stdin NoBuffering
forever $ do
c <- getChar
when (c == 'q') $ mapM_ cancel as
rs <- mapM waitCatch as                                     -- 3
printf "%d/%d succeeded\n" (length (rights rs)) (length rs) -- 4
```

让我们看一下代码。

1. 像初始示例一样开始下载。
2. 分支一个线程，通过标准输入读取字符，直到遇到 Q 字符时，为各个 `Async` 调用 `cancel` 函数。
3. 等待输出的状态（完成或中止）。
4. 显示一个报告，指出成功操作的数量。如果启动程序并迅速按 Q，输出应类似于以下内容。

```
downloaded: http://www.google.com (14538 bytes, 0.17s)
downloaded: http://www.bing.com (24740 bytes, 0.22s)
q2/5 finished
```

该程序使用了一个庞大且复杂的 HTTP 库，该库不提供对取消和异步 I/O 的支持；Haskell 提供了模块化的取消支持。即使在使用状态时需要考虑一些规范，也无需编写大量的代码来支持它。

# `compareAndSwitchMVar` 函数

```haskell
compareAndSwitchMVar :: Eq a => MVar a -> a -> a -> IO Bool
compareAndSwitchMVar m oldValue newValue =
  modifyMVar m $ \cur ->
    if cur == oldValue
    then return (newValue, True)
    else return (cur, False)
```

`compareAndSwitchMVar` 函数的参数包括一个 `MVar`、一个检查值和一个新值。其工作原理如下：如果 `MVar` 的值与检查值相同，则将其更改为新值并返回 `True`；否则，`MVar` 的值保持不变并返回 `False`。

## 操作多个 MVar

如果我们想操作多个 `MVar`，应该嵌套调用多个 `modifyMVar`。以下代码以安全的方式修改了两个 `MVar` 的值。

```haskell
modifyTwoValues :: MVar a -> MVar b -> (a -> b -> IO (a,b)) -> IO ()
modifyTwoValues maValue mbValue f =
  modifyMVar_ mbValue $ \b ->
    modifyMVar maValue $ \a -> f a b
```

当在 `modifyMVar` 内部被阻塞并且发生异常时，`MVar` 的内容会在外部 `modifyMVar_` 的帮助下恢复到初始值。

注意获取两个或更多值的顺序。这个顺序在所有地方都应保持一致；否则，程序将发生死锁。

## 扩展 `bracket` 函数

让我们编写一个使用 `mask` 的 `bracket` 函数，使得该函数在发生异步异常时是安全的。

```haskell
bracket :: IO a -> (a -> IO b) -> (a -> IO c) -> IO c
bracket ahead after something =
mask $ \restore -> do
a <- ahead
rVar <- restore (something a) `onException` after a
_ <- after a
return rVar
```

`IO` 操作（例如 `ahead` 和 `after`）在 `mask` 内部执行。`bracket` 函数确保当 `ahead` 返回时，`after` 会在之后某个时刻被执行。`ahead` 包含阻塞过程是合法的。例如，如果 `ahead` 阻塞时发生异常，不会造成损害。然而，`ahead` 只能执行单个阻塞过程。如果第二个阻塞过程引发异常，将不会导致 `after` 被执行。如果需要更多的阻塞操作，那么你应该像 `modifyMVar` 示例中那样，嵌套调用 `bracket`。

另一个需要注意的地方是在 `after` 中使用阻塞操作。如果确实有必要，请确保该阻塞操作可以被中断并能接受异步异常。

## 使用异步异常编写安全通道

通道（Channel）表示了进程间通信的模型，以及通过消息传递（一种在计算机上调用行为的方法，其中程序不像经典方法那样通过名称调用，而是使用对象模型来区分一般函数与特定实现）在它们之间进行同步。通道非常有用，因为它们方便了线程访问消息。线程或进程可以访问通过通道发送的消息，只要它持有该通道的引用。

在 Haskell 中，通道属于 `Control.Concurrent.Chan`。第一步是声明一个通道，然后通过管道在线程之间发送数据，最后为不同的读取者提取数据。

以下是一个简单的示例，其中文件名被哈希处理后通过通道打印出来（参见 [wiki.haskell.org/Haskell_for_multicores#Message_passing_channels](https://wiki.haskell.org/Haskell_for_multicores#Message_passing_channels)）。

```haskell
{-# LANGUAGE BangPatterns #-}
import Data.Digest.Pure.MD5
import qualified Data.ByteString.Lazy as L
import System.Environment
import Control.Concurrent
import Control.Concurrent.Chan
import Control.Monad (forever, forM_, replicateM_)
nrWorkers = 2
main = do
files  forkIO $ worker str fileChan)
forM_ files (writeChan fileChan)
printNrResults (length files) str
printNrResults i var = replicateM_ i (readChan var >>= putStrLn)
worker :: Chan String -> Chan String -> IO ()
worker str fileChan = forever (readChan fileChan >>= hashAndPrint str)
hashAndPrint str f = do
bs <- L.readFile f
let !h = show $ md5 bs
writeChan str (f ++ ": " ++ h)
```

在本节的剩余内容中，将提供一些示例，这些示例来自 Simon Marlow 的演讲“并行与并发 Haskell 3：并发 Haskell”，可在 [community.haskell.org/~simonmar/slides/cadarache2012/3%20-%20concurrent%20haskell.pdf](http://community.haskell.org/%7Esimonmar/slides/cadarache2012/3%20-%20concurrent%20haskell.pdf) 找到。在使用 `MVar` 时，如果我们用 `modifyMVar_` 替代 `takeMVar` 和 `putMVar`，可以使代码在面对异步异常时更安全。例如，以下函数从一个缓冲通道读取数据，它在处理异步异常时是不安全的。

```haskell
readChan :: Chan a -> IO a
readChan (Chan readVar _) = do
stream <- takeMVar readVar
Item val new <- readMVar stream
putMVar readVar new
return val
```

当最初的 `takeMVar` 执行引发异步异常时，`readMVar` 保持空闲状态，这会导致后续对 `Chan` 的读取操作陷入死锁。`modifyMVar` 有助于实现更安全的代码。

```haskell
readChan :: Chan a -> IO a
readChan (Chan readVar _) = do
modifyMVar readVar $ \stream -> do
Item val tail <- readMVar stream
return (tail, val)
```

上述修改仍然不够。不要忘记 `readMVar` 有以下定义。

```haskell
readMVar :: MVar a -> IO a
readMVar m = do
a <- takeMVar m
putMVar m a
return a
```

查看 `readMVar` 的定义，注意当异常在 `takeMVar` 执行之后、`readMVar` 执行之前发生时，`MVar` 的内容是空的；因此，这里也需要确保安全性。为此，有多种选项。一种选择是利用 `modifyMVar` 来恢复初始值。另一种选择是利用 `modifyMVar` 的一个变体。

```haskell
withMVar :: MVar a -> (a -> IO b) -> IO b
```

`withMVar` 与 `modifyMVar` 类似，但它不修改 `MVar` 的值；因此，它更适合 `readMVar` 的目标。

最简单的选项是仅通过使用 `mask` 来保持 `readMVar` 的安全。`Control.Concurrent.MVar` 库也采用了这种方法。

```haskell
readMVar :: MVar a -> IO a
readMVar m =
mask_ $ do
a <- takeMVar m
putMVar m a
return a
```

在上述实现中，`mask_` 与 `mask` 类似；但它没有将恢复函数作为参数。这个实现已经足够，因为任何操作中都不存在 `takeMVar` 和 `putMVar`；因此，异常处理程序中不需要它。

`writeChan` 稍微复杂一些。它的初始定义是：

## 异常安全的 `writeChan` 实现

```haskell
writeChan :: Chan a -> a -> IO ()
writeChan (Chan _ writeVar) val = do
newHole <- newEmptyMVar
oldHole <- takeMVar writeVar
putMVar oldHole (Item val newHole)
putMVar writeVar newHole
```

为了保护我们的代码免受异常影响，一种想法是采用以下实现。

```haskell
wrongWriteChan :: Chan a -> a -> IO ()
wrongWriteChan (Chan _ writeVar) val = do
newHole  do
putMVar oldHole (Item val newHole)  -- 1
return newHole                      -- 2
```

然而，这并不安全，因为在第 1 行和第 2 行中，可能发生异步异常，这会使 `oldHole` 被填满，并将 `writeVar` 绑定到 `oldHole`，从而破坏数据结构的不可变性。

为了解决最后一个问题，我们只需在整个序列上应用 `mask_`。

```haskell
writeChan :: Chan a -> a -> IO ()
writeChan (Chan _ writeVar) val = do
newHole <- newEmptyMVar
mask_ $ do
oldHole <- takeMVar writeVar
putMVar oldHole (Item val newHole)
putMVar writeVar newHole
```

请注意，两个 `putMVar` 都确保不会阻塞；因此，它们不会被中断。

## 超时变体

在并发编程中使用异步异常时，限制操作执行时间的函数是一种常见做法。在 Haskell 中，`System.Timeout` 模块包装器提供了 `timeout` 函数来实现此目的。其类型为：

```haskell
timeout :: Int -> IO a -> IO (Maybe a)
```

`timeout t m` 的行为如下：

*   类似于 `fmap Just m`，`m` 在 `t` 微秒内返回结果或引发异常（包括异步异常）。
*   在其他情况下，它会引发格式为 `Timeout u` 的异常。`Timeout` 代表一种新的数据类型，而 `u` 代表一个类型为 `Unique` 的单一值，因此这个特定的超时实例与其他实例区分开来。在这种情况下，调用 `timeout` 会得到 `Nothing`。

实际上，`timeout` 会对所需的 `t` 微秒进行近似。在第一种情况下，`m` 的执行必须在当前线程的条件下完成，因为 `m` 可能需要 `myThreadId`。同时，期望 `m` 能被一个使用 `throwTo` 向当前线程抛出异常的线程中断。有了这种预期的行为，嵌套超时就会有所帮助。

以下 `timeout` 的实现来自 `System.Timeout` 库（稍作修改）。它有点复杂，但我们会进行解释。主要点是分支出一个线程，该线程等待 `t` 微秒，然后调用 `throwTo` 抛出 `Timeout` 异常；因此，`timeout` 必须在返回结果前终止该线程。

```haskell
timeout t m
 | t <= 0                 = fmap Just m
 | otherwise              = do
   pid <- myThreadId
   ex  <- fmap Timeout newUnique
   handleJust
     (\e -> if e == ex then Just () else Nothing) -- 7
     (\_ -> return Nothing)                       -- 8
     (bracket (forkIO $ do threadDelay t          -- 9
                            throwTo pid ex)
              (\tid -> throwTo tid ThreadKilled)  -- 10
              (\_ -> fmap Just m))                -- 11
```

以下是几点说明：

*   第 1 行和第 2 行：处理 `timeout` 小于或等于零的简单情况。
*   第 3 行：获取属于当前线程的 `ThreadId`。
*   第 4 行和第 5 行：`newUnique` 生成一个新的值，它创建了一个新的 `Timeout` 异常。
*   第 6 行：`handleJust` 处理异常，其类型为：

```haskell
handleJust :: Exception e
=> (e -> Maybe b) -> (b -> IO a) -> IO a
-> IO a
```

*   第 7 行：`handleJust` 的第一个参数指定要捕获哪些异常。对于这个例子，我们需要捕获包含所生成唯一值的 `Timeout` 类型的异常。
*   第 8 行：`handleJust` 的第二个参数用于处理异常。在我们的例子中，它返回 `Nothing`，因为发生了 `timeout`。
*   第 9 行：此操作在 `handleJust` 内运行。在这一部分，新线程被分支出来，使用了 `bracket`，这确保了新线程始终在 `timeout` 函数输出结果之前被终止。在新线程中，`threadDelay` 延迟 `t` 微秒，然后 `throwTo` 向初始线程抛出一个类型为 `Timeout` 的异常。
*   第 10 行：每次都会终止最新的线程。
*   第 11 行：计算 `m`（`bracket` 的第二个参数）在 `bracket` 内部运行，这将导致结果为 `Just`。

我们可以通过三种情况来检查程序的正确性：

*   `m` 完成并输出一个值。
*   第二个线程（新线程）抛出一个异常；而此时 `m` 仍在执行其任务。
*   两个线程同时调用 `throwTo`。

前两种情况可以通过使用特定参数运行程序轻松验证。列表中的第三种情况有点困难。在这种情况下会发生什么？这实际上取决于 `throwTo` 的实现。当调用 `bracket` 时，它不应该被允许输出；而 `Timeout` 异常仍可能出现；这对于 `timeout` 正确工作来说是必要的。因此，当 `throwTo` 终止第二个线程时，其调用应该是同步的。如果它输出结果，第二个线程将无法抛出异常。`throwTo` 的实现保证了这种行为，它在目标线程中发生异常后立即返回。因此，当第二个线程使用异步异常运行 `mask` 时，`throwTo` 可能仍在阻塞，这可能会被中断并接收到异步异常。

对于第三种情况，`throwTo` 从两个线程都被调用，这代表了预期且正确的行为。

## 捕获异步异常

异步异常的行为与同步异常相同。它可以使用 `catch` 或 `Control.Exception` 中其他捕获异常的函数来捕获。假设我们捕获了一个异步异常。我们需要进行一些计算，但实际线程中发生了其他异步异常，这会中断最初处理异常的函数。这种非我们所期望的行为，因为它可能造成损害；异常处理程序可能被异步异常中断。

可以使用 `mask` 和 `restore` 来避免上述行为，如下所示：

```haskell
mask $ \restore ->
  restore action `catch` handler
```

我们已经在一些例子中使用了这种方法。预期的行为是来自 `mask` 的异步异常停留在异常处理程序内部。Haskell 通过自动执行此操作带来了巨大优势，因此无需显式使用 `mask`。当从异常处理返回时，它们再次处于 `mask` 之外。

你需要注意不要停留在默认的 `mask` 中。下面是一个展示此情况的示例。程序通过命令行输入文件名，输出是每个文件的行数。如果给定名称的文件不存在，则忽略它。

```haskell
main = do
  fs <- getArgs
  n <- loop 0 fs
  print n

loop n (f:fs) = do
  handle (\e ->
            if isDoesNotExistError e
              then loop n fs
              else throwIO e) $ do
    getMaskingState >>= print
    h <- openFile f ReadMode
    s <- hGetContents h
    loop (n + length (lines s)) fs
loop n [] = return n
```

文件名在递归的`loop`函数中读取，该函数尝试打开并读取每个文件的内容，并将行数保存在变量`n`中。对于每个文件，都会调用`handle`来确保异常处理。如果发生来自`System.IO.Error`的`isDoesNotExistError`，表明指定的文件不存在，则异常处理会调用递归的`loop`函数，对剩余的文件名执行相同的操作。

乍一看，程序可以工作，但当调用`getMaskingState`时可能会出现问题。接下来，程序运行时带有更多的找不到的文件名。

```
$ ./catch-mask xxx yyy
Unmasked
MaskedInterruptible
```

在`loop`函数的第一次迭代中，状态是`Unmasked`，这很好；但在下一次迭代中，报告当前状态是`MaskedInterruptible`，这很糟糕，因为从第二次迭代开始，同步异常不应该被屏蔽。

出现这种情况是因为`loop`函数被异常处理程序递归调用，这意味着调用是在`handle`的默认`mask`中完成的。

以下是改进后的程序：

```
main = do
  fs <- getArgs
  n <- loop 0 fs
  print n

loop n (f:fs) = do
  e <- try (openFile f ReadMode) :: IO (Either IOError Handle)
  case e of
    Left err
      | isDoesNotExistError err -> loop n fs
      | otherwise               -> throwIO err
    Right h -> do
      s <- hGetContents h
      loop (n + length (lines s)) fs
loop n [] = return n
```

`loop`函数不再在`mask`内部被递归调用。此外，我们将异常处理程序的范围限制为仅`openFile`，这比之前的版本更好。

你需要注意这种方法。在需要处理异步异常的情况下，最好在`mask`内进行异常处理，这样当前工作就不会在处理第一个异常结束之前被其他异步异常中断。这就是`catch`或`handle`更合适的原因。

## mask 与 forkIO 操作

现在，让我们回到前面章节中的`async`函数。

```
async :: IO a -> IO (Async a)
async action = do
  m <- newEmptyMVar
  t <- forkIO (do r <- try action; putMVar m r)
  return (Async t m)
```

该实现实际上是有缺陷的。当`Async`被中止时，`try`之后会立即抛出异常；在`putMVar`处，线程终止，但`MVar`的内容保持为空。如果程序正在等待`Async`的结果，就会发生死锁。

可以将代码放入`mask`中，但这并无帮助，因为如果在`try`之前发生异常，行为将类似。由此自然产生一个问题：如何将异步异常放入`mask`中，具体位置是在线程创建与`try`执行之间？在`forkIO`内部调用`mask`函数是不够的，因为在调用`mask`之前，异常可能已被`throw`抛出。

这就是为什么`forkIO`创建的线程会继承父线程的`mask`状态。因此，可以通过将`forkIO`调用封装在`mask`内部来创建一个处于屏蔽状态下的线程。

```
async :: IO a -> IO (Async a)
async action = do
  m
  forkIO (do r <- try (restore action); putMVar m r)
  return (Async t m)
```

接下来展示`forkIO`的另一种变体。它允许在线程完成后执行一些操作。

```
forkFinally :: IO a -> (Either SomeException a -> IO ()) -> IO ThreadId
forkFinally action fun =
  mask $ \restore ->
    forkIO (do r <- try (restore action); fun r)
```

以下是`async`函数的改进版本。

```
async :: IO a -> IO (Async a)
async action = do
  m <- newEmptyMVar
  t <- forkFinally action (putMVar m)
  return (Async t m)
```

最终，程序现在是安全的了。

## 总结

在本章中，你了解了异步取消如何在线程中工作，以及当线程可以接受取消或在特定情况下立即中止时应如何处理。你还学习了诸如`bracket`、`timeout`、`mask`和`forkIO`等实用操作。你接触了通道，并学会了如何使用异步异常使其安全。