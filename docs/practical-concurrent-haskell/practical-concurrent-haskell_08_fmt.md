# 3. Haskell 中的并行与并发

Haskell 提供了支持开发并发和并行编程的重要实现。要深入学习，你需要先了解一些术语。

- **并行**是指在多个处理器上运行 Haskell 程序，其目标在于提升性能。最常见的实现方式是对程序语义不做任何改变，保持透明不可见。
- **并发**是指使用多个 I/O 线程来实现 Haskell 程序。使用并发的首要目标并非提升性能，而是创建简单可靠的源代码。从程序语义来看，这绝对是且必然是`非确定性`的。

`Concurrent Haskell` 并不要求程序员使用一组新的语言结构。其核心是并发性，以一个简单的库 `Control.Concurrent` 的形式呈现。该库包含以下函数：
- 派生线程
- 终止线程
- 线程休眠
- 同步可变变量，即 `MVars`
- 绑定线程

GHC Haskell 借助软件事务内存 (STM) 来协调与 `Concurrent Haskell` 线程相关的活动。并发功能必须使用 `STM` 库。该库支持以下主要功能：
- 原子化操作块
- 事务变量
- 用于组合事务的操作：`retry` 和 `orElse`
- 数据不变性

GHC Haskell 提供了在对称共享内存多处理器 (SMP) 上并行运行程序所需的所有支持。在默认模式下，GHC Haskell 在单个处理器上运行程序。若要在多个处理器上并行运行程序，你需要使用 `-threaded` 选项链接你的程序，并使用 `TS -N` 选项运行它。运行时模式会将 Haskell 内的运行线程规划到可用的 OS 线程中；它会尽可能多地并行运行这些线程，具体数量由 `-N RTS` 选项指定。

GHC Haskell 支持在目标为共享内存进程的多处理器上进行并行操作。Glasgow Parallel Haskell (GPH) 支持使用机器集群和单个多处理器来运行并行 Haskell 程序。GPH 是独立开发的，并作为 GHC 的扩展进行分发。

本章提供了来自 Haskell 文档的一些示例（实现聊天服务器、简单服务器以及用于多核的 Haskell），文档地址为 [`wiki.haskell.org`](https://wiki.haskell.org)。

## 为并行化注解代码

首先，你需要明白：用 Haskell 编写的普通单线程程序本身并不能自动从 SMP 并行中获益。必须将并行性暴露给编译器。这可以通过在 `Concurrent Haskell` 中使用派生子线程来实现。有一种简单的方法可以使用 `par` 组合子从纯代码中创建并行性，`par` 与 `seq` 相关。二者均可用，并且可以像下面这样从 `parallel` 库中使用。

```
infixr 0 `par`
infixr 1 `pseq`
par  :: variable_A -> variable_B -> variable_B
pseq :: variable_A -> variable_B -> variable_B
```

表达式 `(x 'par' y)` 会触发对 `x` 的求值（至弱首范式）并返回 `y`。触发任务被放入队列以 FIFO 顺序执行，但不会立即执行。如果在运行时检测到 CPU 处于空闲状态，那么一个触发任务会被转换为一个真正的线程。这个新线程会在空闲的 CPU 核心上运行。这样做可以将可用的并行性分散到各个真实 CPU 核心上。

让我们考虑以下示例，它实际上代表了一个计算斐波那契数列的经典例子的并行版本（要运行这个斐波那契例子，你需要安装 `parallel` 包）。

```
import Control.Parallel
countFibonnaciNumber :: Int -> Int
countFibonnaciNumber number | number <= 1 = 1
                            | otherwise = par number1 (pseq number2 (number1 + number2 + 1))
  where number1 = countFibonnaciNumber (number-1)
        number2 = countFibonnaciNumber (number-2)
```

如果值 `n` 大于 `1`，则使用 `par` 来强制线程求值 `countFibonnaciNumber (number-1)`，使用 `pseq` 来强制父线程在将这两个子表达式相加之前，先求值 `countFibonnaciNumber (number-2)`。借助分治技术，只为其中一个分支触发一个新线程，而父线程则求值另一个分支。使用 `pseq` 函数是为了确保在表达式 `(number1 + number2 + 1)` 中，`number2` 在 `number1` 之前被求值。仅仅将表达式重排为 `(number1 + number2 + 1)` 是不够的，因为编译器可能会生成一种求值顺序并非从左到右的情况。

备注：`pseq` 比 `seq` 更常用。它们非常相似，但区别在于运行时行为。`seq` 函数的参数可以按任意顺序求值，但 `pseq` 函数总是先求值其第一个参数，然后求值第二个参数。这种行为有助于控制求值顺序。

当使用 `par` 时，被触发的计算应该在后续某个时间点被用到，并且计算量不应太小。如果计算量太小，程序效率就会降低。

可以从运行时统计数据中收集信息，来判断 `par` 的工作效果如何。

`parallel` 包中的 `Control.Parallel.Strategies` 模块提供了更复杂的组合子来表达并行性。该模块围绕 `par` 构建功能，以表达复杂的并行计算模式，例如并行映射。

## 数据流并行

`Eval`单子与`Strategies`结合惰性求值，用于表达并行性。`Strategy`利用对数据结构的语言标识，并对其部分内容进行并行求值。这种模型有几个优点：它允许将计算与并行性解耦，并允许以组合方式构建并行求值方法。然而，`Strategies`和`Eval`通常并非表达并行性最有用或最可行的方法。例如，我们可能并不希望构建一个语言标识数据结构。

在本节中，我们将探讨另一种并行编程模型——`Par`单子，它具有一套不同的权衡方案。`Par`单子的目标是更明确地定义粒度与数据依赖关系，并摆脱对惰性求值的依赖。在此编程模型中，开发者需要提供更多关于如何获取控制权的细节。`Par`单子还具有其他一些有趣的优点；例如，它被实现为一个 Haskell 库，并且可以方便地修改其实现以适应不同的调度策略。

该接口基于调用`Par`单子。

```
newtype Par object_A
instance Applicative Par
instance Monad Par
runningPar :: Par object_A -> object_A
```

`Par`计算作为参数传递给`fork`，以派生“子任务”，该子任务与`fork`的调用者（“父任务”）并行执行。如您所见，`fork`不向父任务返回任何内容。此时出现一个问题：当通过`fork`启动并行计算时，结果如何传回？已知的是，我们使用`IVar`类型及其操作在`Par`计算之间传递值。

```
data IVar object_A
new :: Par (IVar object_A)
put :: NFData object_A => IVar object_A -> object_A -> Par ()
get :: IVar object_A -> Par object_A
```

可以将`IVar`想象为最初为空。`put`操作将值存入此容器中，而`get`则取出该值。如果`get`操作发现容器为空，则会等待直到容器被`put`填充。因此，`IVar`允许你在并行`Par`计算之间共享值，因为你可以在一个地方将值放入容器，并在另一个地方获取它。

容器一旦被填充，就会保持满状态。从前面的代码可以看出，`get`操作不会从容器中移除该值。如果对同一个`IVar`多次调用`put`，将会引发错误。

你需要将`IVar`类型视为与`MVar`类型相关，后者将在“线程与 MVar”一节中介绍。`IVar`的主要区别在于它只能被写入一次。你可以将`IVar`看作未来（future）或承诺（promise）——这些是你可能熟悉且与其他并行或并发语言相似的重要概念。

> **注意**

> 虽然没有约束禁止从`runPar`返回`IVar`并将其传递给另一个`runPar`，但你不应这样做。这个警告源于`Par`单子假定`Ivar`值是在同一个`runPar`中创建和使用的。如果违反了这一假设，则可能导致运行时错误、死锁甚至更严重的问题。尽管如此，可以通过使用类似`ST`单子中的限定类型来防止这种情况。

图 3-1 清晰地表明我们正在构建一个数据流图：即一个其中节点（如`fib n`等）包含计算，而信息沿边（`i`和`j`）流动的图。具体来说，系统中的每个`fork`创建一个节点，每个新节点创建一条边，而`get`和`put`则将边连接到节点。

![A431532_1_En_3_Fig1_HTML.gif](img/A431532_1_En_3_Fig1_HTML.gif)

**图 3-1.** 斐波那契数列的流程图

## 图 3-1

显示，包含`fib n`和`fib m`的两个节点彼此独立，这正是它们可以并行处理的原因——而这也是单子标准库将要做的事情。不过，数据流图在运行时并不以任何明确的结构存在；该库通过监视所有可执行的计算（一个工作池），并使用适当的调度策略将这些计算划分给可用的处理器来工作。数据流图只是一种可视化和理解并行结构的方式。遗憾的是，目前还没有办法从`Par`单子代码生成数据流图的图形化表示；但希望有朝一日有人能编写出这样的工具。

利用数据流来表达并行性是一个相当古老的想法；早在 20 世纪 70 年代和 80 年代，就有人探索围绕数据流设计的定制硬件结构。与那些旨在自动利用细粒度并行的方案不同，我们在这里将数据流用作一种显式的并行编程模型。然而，我们在此使用数据流的原因与当年它吸引人的原因相同：与其说明哪些可能并行执行，不如直接描述数据依赖关系，从而揭示所有可被利用的隐式并行性。

`Par`单子非常适合表达数据流系统；它也可以表达其他常见模式。例如，我们可以生成类似`parMap`组合子的东西。为了更轻松地定义`parMap`，让我们首先为返回结果的并行计算构建一个简单的抽象。

```
spawn :: NFData object_A => Par object_A -> Par (IVar object_A)
spawn varP = do
  varI <- new
  fork (do varX <- varP; put varI varX)
  return varI
```

上面的例子中，`spawn`函数将计算分叉为并行执行，并返回一个`IVar`类型的对象，可用于等待结果。`spawn`定义在`Control.Monad.Par`模块中。

并行映射通过调用`spawn`来调用函数并将其应用于队列中的所有元素，然后等待所有结果的响应来实现。

```
parMapM :: NFData object_B => (object_A -> Par object_B) -> [object_A] -> Par [object_B]
parMapM varF as = do
  varIBS <- mapM (spawn . varF) as
  mapM get varIBS
```

（`Control.Monad.Par`也提供了`parMapM`，即使其形式比此处显示的版本更通用。）

请注意，函数`f`将其结果返回到`Par`单子中；这意味着`f`本身可以通过使用`fork`和其他`Par`操作来创建进一步的并行性。当映射的函数参数是单子化的时，惯例是在函数名称后添加`M`后缀——因此命名为`parMapM`。

通过插入一个`return`，可以非常直接地定义并设置一个接受非单子化函数的`parMapM`变体。

```
parMap :: NFData object_B => (object_A -> object_B) -> [object_A] -> Par [object_B]
parMap varF as = do
  varIBS <- mapM (spawn . return . varF) as
  mapM get varIBS
```

还需要注意的一点是，与`parMap`不同，`parMapM`和`parMap`在返回结果之前会等待所有输出。根据上下文，这可能是也可能不是最有用的行为。如果你不想等待结果，那么可以始终使用`mapM (spawn.f)`，它会返回一个`IVar`列表。

到目前为止，我们所讨论的内容代表了程序员为了开始创建可在云计算环境中移植的软件而需要理解和掌握的所有必要元素。

## 网络并发服务器

网络并发服务器与`String IO`同时实现。在主字符串每次确认时，我们创建另一个`Handle`，并通过`forkIO`生成一个轻量级 Haskell 字符串，用于向客户端返回字符串。这依赖于运行时调度器以适当的方式唤醒主字符串（即通过当前的“select”机制）。

```haskell
import Network
import Control.Concurrent
import System.IO
main = withSocketsDo $ do
socket <- listenOn $ PortNumber 5002
loop socket
loop socket = do
(something,_,_) <- accept socket
forkIO $ body something
loop socket
where body something = do
hPutStr something message
hFlush something
hClose something
message = "HTTP/localhost 200 OK\r\nContents-Dimension: 5\r\n\r\nsomething\r\n"
```

接下来，通过使用字节字符串，`IO` 意味着我们在主体中不分配任何内容，并避免多次复制以执行 `IO`。

```haskell
{-# LANGUAGE OverloadedStrings #-}
import Data.ByteString.Char8
import Network hiding (accept)
import Network.Socket
import Network.Socket.ByteString (sendAll)
import Control.Concurrent
main = withSocketsDo $ do
socket <- listenOn $ PortNumber 5002
loop socket
loop socket = do
(connection, _) <- accept socket
forkIO $ body connection
loop socket
where body x = do sendAll x message
Network.Socket.sClose x
message = "HTTP/localhost 200 OK\r\nContents-Dimension: 5\r\n\r\nsomething\r\n"
```

下一步非常关键：我们不使用 RTS select 机制来唤醒线程，而是使用自定义的 epoll 处理器。基于 epoll 事件处理和 `IO` 字节字符串，在我们的案例中，epoll 尽可能快地取代了 GHC 的 select 模型。这里的设计方法表明，并发原语可以用 epoll 来实现（请注意以下代码使用了 Unix——`System.Event`、`System.Posix`——在 Windows 上无法编译）。

```haskell
import Network hiding (accept)
import Network.Socket (fdSocket, accept)
import Network.Socket.ByteString
import Data.ByteString.Char8
import System.Event
import System.Posix
import System.Posix.IO
main = withSocketsDo $ do
sock <- listenOn $ PortNumber 5002
let fd = fromIntegral (fdSocket sock)
mgr <- new
registerFd mgr (client sock) fd evtRead
loop mgr
client sock _ _ = do
(c,_) <- accept sock
sendAll c msg
sClose c
```

这已经好多了。顺便提一下，在相同条件下，[这个 Python epoll 版本](http://www.codexon.com/posts/debunking-the-erlang-and-haskell-hype-for-servers)能达到 10K 请求/秒。

进一步来看，我们可以观察到使用 Haskell 并发 IO 层对 `accept` 和 `sendAll` 的传统调用，这存在一些冗余的线程调用。GHC 的联合开发者 Simon Marlow 对线程提供了额外解释（[`https://wiki.haskell.org/Simple_Servers`](https://wiki.haskell.org/Simple_Servers)）：

# 用于并行编程的线程

> 目前的 Haskell 程序无法在多核上扩展，因为它只有一个单一的 accept 循环，而且子任务规模太小。与完成请求的成本相比，为负载均衡迁移线程的成本过高，因此无法通过这种方式获得加速。如果每个 CPU 创建一个 accept 循环，原则上应该可以扩展，但目前实践中还不行，因为只有一个 IO 管理器线程在调用 `select()`。希望这能通过前面提到的正在进行中的 `epoll()` 工作得到解决。关于你使用 `-threaded` 时看到的性能下降，很可能是因为你在主线程中运行了 accept 循环。主线程是特殊的——它是一个“绑定线程”，意味着它实际上是一个完整的操作系统线程，而不是轻量级线程，因此与主线程的通信代价非常高。为 accept 循环派生一个子线程，你应该会看到 `-threaded` 带来的加速。 ——Simon Marlow

Haskell 开发和调用者拥有一个简单而灵活的线程系统，它将逻辑线程规划在操作系统中空闲且可用的线程上。这些轻量且廉价的线程可以通过 `forkIO` 创建。（我们不会讨论通过 `forkOS` 创建的完整操作系统线程，因为它们的开销显著更高，且仅在少数情况下有用）。

```haskell
forkIO :: IO () -> IO ThreadId
```

让我们考虑以下这个简单的 Haskell 应用示例。它为两个文件创建哈希，并将结果显示在控制台上（要运行以下代码，你需要先安装 `pureMD5` 包）。

```haskell
import Data.Digest.Pure.MD5 (md5)
import qualified Data.ByteString.Lazy as L
import System.Environment (getArgs)
main = do
[fileA, fileB] <- getArgs
hashA <- L.readFile fileA >>= return . md5
hashB <- L.readFile fileB >>= return . md5
putStrLn (fileA ++ ": " ++ show hashA)
putStrLn (fileB ++ ": " ++ show hashB)
```

上述示例是一个简单的解决方案，它一次为两个文件中的一个创建哈希，并将结果显示在控制台上。如果我们想使用多个处理器来并行地为这些文件创建哈希，该如何处理？

一个简单的解决方案是启动一个新线程来并行创建哈希，并在计算完成后显示结果。

```haskell
import Control.Concurrent (forkIO)
import Data.Digest.Pure.MD5 (md5)
import qualified Data.ByteString.Lazy as L
import System.Environment (getArgs)
main = do
[fileA,fileB] <- getArgs
forkIO $ do
hash <- L.readFile fileA >>= return . md5
putStrLn (fileA ++ ": " ++ show hash)
hash <- L.readFile fileB >>= return . md5
putStrLn (fileB ++ ": " ++ show hash)
```

现在，我们有了一个性能大幅提升的粗略程序。

你可能会遇到一些错误。第一个是主线程的结束过程，其目标是在 `fileB` 的哈希处理完成后结束程序。程序在子线程完成处理 `fileA` 之前就退出了。第二个错误是由于两个线程同时写入 `stdout` 可能导致输出混乱。这两个问题都可以通过线程间通信来解决（我们将在 `MVar` 部分继续讨论这个例子）。

使用可锁定的可变变量（`MVar`）对通信数据有巨大影响，例如获取一个字符串供函数打印，但开发者通常也将其特性作为信号机制来使用。

可变变量 `MVar` 被认知并表示为一种多态的可变变量，它在任何给定时间可能包含也可能不包含一个值。最常用的函数包括：

```haskell
newMVar :: a -> IO (MVar a)
newEmptyMVar :: IO (MVar a)
takeMVar :: MVar a -> IO a
putMVar :: MVar a -> a -> IO ()
isEmptyMVar :: MVar a -> IO Bool
```

虽然这些函数通常不言自明，但请注意 `takeMVar` 会阻塞直到 `MVar` 被填充，而 `putMVar` 会阻塞直到当前的 `MVar` 为空。取出一个 `MVar` 会使其变空，同时返回其值。在 `forkIO` 示例中，我们建立了一个系统来并行哈希两个文件，但由于程序过早结束（主线程完成后就退出），最终出现了两个小错误。第二个问题是线程会相互干扰对 `stdout` 的使用。现在让我们总结一下这个案例，使其能处理任意数量的文件，等待哈希完成，并仅从单个线程打印所有结果，以避免 `stdout` 混乱。

```haskell
{-# LANGUAGE BangPatterns #-}
import Data.Digest.Pure.MD5
import qualified Data.ByteString.Lazy as L
import System.Environment
import Control.Concurrent
import Control.Monad (replicateM_)
main = do
files <- getArgs
str <- newEmptyMVar
mapM_ (\f -> forkIO $ hashAndPrint str f) files
replicateM_ (length files) (takeMVar str >>= putStrLn)
hashAndPrint str f = do
bs <- L.readFile f
let !h = show $ md5 bs
putMVar str (f ++ ": " ++ h)
```

我们将另一个变量 `str` 定义为一个空的 `MVar`。哈希计算后，使用 `putMVar` 记录结果。请记住，当 `MVar` 已满时，此操作会阻塞，因此不会因为变量内存而丢失任何哈希值。`printNrResults` 使用 `takeMVar` 操作，该操作会阻塞，直到 `MVar` 被填满，或者在此场景下，直到下一个文件完成哈希计算。请注意，在调用 `putMVar` 之前，值是如何被求值的。如果参数是一个未求值的块（thunk），那么 `printNrResults` 在打印结果之前就需要对这些块进行求值——这样我们的努力就白费了。已知 `str` `MVar` 会被填充“记录数量”次，我们可以让主线程在打印指定数量的结果后退出；这样，系统便终止了。

```bash
$ ghc exMVar.hs -o exMVar-threaded --make -O2 -threaded
$ time ./exMVar-threaded +RTS -N2 -RTS 2GB 2GB 2GB 2GB
2GB: b8f1f1faa6dda5426abffb3a7811c1fb
2GB: b8f1f1faa6dda5426abffb3a7811c1fb
2GB: b8f1f1faa6dda5426abffb3a7811c1fb
2GB: b8f1f1faa6dda5426abffb3a7811c1fb
real    0m40.524s
$ time ./exMVar-threaded +RTS -N1 -RTS 2GB 2GB 2GB 2GB
2GB: b8f1f1faa6dda5426abffb3a7811c1fb
2GB: b8f1f1faa6dda5426abffb3a7811c1fb
2GB: b8f1f1faa6dda5426abffb3a7811c1fb
2GB: b8f1f1faa6dda5426abffb3a7811c1fb
real    1m8.170s
```

## 线程与 MVar

一个 [`MVar`](https://hackage.haskell.org/package/base-4.9.0.0/docs/Control-Concurrent-MVar.html#t:MVar) `t` 代表一个可变位置，它有两种状态：空，或者包含一个类型为 `t` 的值。它被设计为支持两个主要操作。

-   [`putMVar`](https://hackage.haskell.org/package/base-4.9.0.0/docs/Control-Concurrent-MVar.html#v:putMVar) 如果可变变量为空则填充它，如果已有值则会阻塞。
-   [`takeMVar`](https://hackage.haskell.org/package/base-4.9.0.0/docs/Control-Concurrent-MVar.html#v:takeMVar) 如果可变变量已满则将其清空；如果为空则会阻塞。

它们的使用方式不同，如下所述。

-   可变变量可用于同步。

- 在某些通道中，[`takeMVar`](https://hackage.haskell.org/package/base-4.9.0.0/docs/Control-Concurrent-MVar.html#v:takeMVar) 负责接收，[`putMVar`](https://hackage.haskell.org/package/base-4.9.0.0/docs/Control-Concurrent-MVar.html#v:putMVar) 负责发送。
- 可变变量可被视为信号量。[`takeMVar`](https://hackage.haskell.org/package/base-4.9.0.0/docs/Control-Concurrent-MVar.html#v:takeMVar) 负责等待信号状态，[`putMVar`](https://hackage.haskell.org/package/base-4.9.0.0/docs/Control-Concurrent-MVar.html#v:putMVar) 则用于发出信号。

可变变量是由 Simon Peyton Jones、Andrew Gordon 和 Sigbjorn Finne 在论文 [“Concurrent Haskell”](http://research.microsoft.com/%7Esimonpj/papers/concurrent-haskell.ps.gz) ( <https://www.microsoft.com/en-us/research/wp-content/uploads/1996/01/concurrent-haskell.pdf> ) 中引入的。此后，实现过程中的一些细节发生了变化，例如可变变量的 `put` 方法最初用于指示错误，但现在该方法用于标识阻塞。

可变变量（`MVar`）在与 `IORef` 配合使用时提供了很大的灵活性。与 STM 相比，灵活性稍低。它们的主要目标之一是更适合构建同步原语和实现内部线程通信。当我们讨论线程间的竞态过程时，必须指出它们非常容易受到死锁或无法捕获的异常等条件的影响。如果存在复杂的原子操作（例如，读取多个变量），建议避免使用它们，而改用 STM。

该模块中较大的函数由 `takeMVar` 和 `putMVar` 的组合表示，并伴有异常管理。如果所有其他线程都执行 `takeMVar` 和 `putMVar`，这种机制和组合就能保证原子性。如果不是这样，我们就会遇到线程阻塞的过程。

让我们以跳跃通道（skip channel）为例，这是一种源自 Simon Peyton Jones 等人原始文章“Concurrent Haskell”的数据结构。这是一个非常有趣的并发数据结构示例。这种通道可用于无阻塞地写入，并且从通道读取时，要么返回最新的值，要么在没有新值时阻塞。`dupSkipChan` 操作支持多个读取器。

一对可变变量构成了一个跳跃通道。第一个可变变量包含当前值以及一个信号量队列，当值发生变化时会通知这些信号量。第二个可变变量代表特定读取器的信号量，如果通道内有该读取器尚未读取的值，则该信号量处于占用状态；如果没有值，则处于空闲状态。

```haskell
data SkipChan a = SkipChan (MVar (a, [MVar ()])) (MVar ())

newSkipChannel :: IO (SkipChan a)
newSkipChannel = do
    semaphore <- newEmptyMVar
    return (SkipChan undefined [semaphore])

putSkipChan :: SkipChan a -> a -> IO ()
putSkipChan (SkipChan main _) v = do
    (v', semaphores) <- takeMVar main
    mapM_ (\sem -> tryPutMVar sem ()) semaphores
    putMVar main (v, semaphores)

getSkipChan :: SkipChan a -> IO a
getSkipChan (SkipChan main semaphore) = do
    takeMVar semaphore
    (v, semaphores) <- readMVar main
    return v

dupSkipChan :: SkipChan a -> IO (SkipChan a)
dupSkipChan (SkipChan main _) = do
    semaphore <- newEmptyMVar
    (v, semaphores) <- takeMVar main
    putMVar main (v, semaphore:semaphores)
    return (SkipChan main semaphore)
```

### 分布式编程

为了证明传输是如何工作的，以及分布式编程中最重要的概念是什么，我们将在下一节实现一个聊天服务器。

我们将展示如何创建一个简单的聊天服务器示例，该示例可以绑定到 telnet，作为聊天应用的基本操作。服务器应允许多个用户同时连接。当消息到达服务器时，它会被发送给当时所有已连接到该服务器的用户。在我们的模型中，我们将使用 `Network.Socket` 库，它提供了对 C 语言 Socket API 的底层接口。

cabal 文件应包含以下代码。

```
executable chat-server-exe
    hs-source-dirs:       app
    main-is:              Main.hs
    ghc-options:          -threaded -rtsopts -with-rtsopts=-N
    build-depends:        base, network
    default-language:     Haskell2010
```

#### Socket 服务器

我们从实现一个简易的服务器开始。观察可知，服务器的代码以一个 `main` 函数开头，该函数会生成一个可重复使用的 socket。接着，使用端口 4242 打开一个 TCP 连接，该连接最多允许两个排队连接。

```haskell
-- 在 Main.hs 中
module Main where

import Network.Socket

main :: IO ()
main = do
    mySocket <- socket AF_INET Stream 0          -- 创建一个 socket
    setSocketOption mySocket ReuseAddr 1          -- 使 socket 可立即重用 - 便于调试。
    bind mySocket (SockAddrInet 4242 iNADDR_ANY)  -- 监听 TCP 端口 4242。
    listen mySocket 2                             -- 设置最多 2 个排队连接
    mainLoop mySocket                             -- 将在后续实现
```

`mainLoop` 函数构建了一个相当于经典“Hello World!”的 socket 服务器示例。当存在某个 socket 时，执行以下操作：接受连接、接收并传递一个简单的“Hello World!”、关闭打开的连接，然后重复使用原始 socket。

```haskell
-- 在 Main.hs 中
mainLoop :: Socket -> IO ()
mainLoop mySocket = do
    connection <- accept mySocket
    runconnection connection
    mainLoop mySocket

runconnection :: (Socket, SockAddr) -> IO ()
runconnection (mySocket, _) = do
    send mySocket "Hello!\n"
    close mySocket
```

当接受一个 socket 时，它会返回类型为 `(Socket, SockAddr)` 的对，该对表示一个新的 socket 对象，可用于在任意连接上发送和接收信息。当 `runconnection` 函数结束时，该 socket 对象会关闭。在这个简单的示例中，`SockAddr` 是端口 4242 的主 socket 地址。

#### 用于 Socket 的 System.IO

为了避免错误，你不应使用 `send` 和 `recv` 函数，因为 `Network.Socket` 并未在这些函数中正确表示二进制数据。在使用 `Network.Socket` 实现时，建议使用 `ByteString` 模块中的函数。为了不让示例变得复杂，我们将使用 `System.IO` 处理输入和输出。请注意，`System.IO` 不使用 `ByteString`，而是使用普通的 `String`。下面的代码展示了如何导入新模块以及如何将 `Socket` 转换为 `Handle`。

```haskell
-- 在 Main.hs 的导入中添加：
import System.IO

-- 然后我们将 `runConn` 函数修改为：
runconnection :: (Socket, SockAddr) -> IO ()
runconnection (mySocket, _) = do
    myHandle <- socketToHandle mySocket ReadWriteMode
    hSetBuffering myHandle NoBuffering
    hPutStrLn myHandle "Hello!"
    hClose myHandle
```

#### 并发

到目前为止，服务器一次只允许一个连接。如果仅限于读取消息流，那么这已经足够了；但在实践中，情况更为复杂，因为服务器需要处理聊天功能。

# Prelude 与 Haskell 网络编程

## forkIO 与并发

`Prelude` 提供了一个名为 `Control.Concurency` 的库，用于创建线程和切换上下文。此示例中该库的 Hackage 页面非常有用，我们建议您查阅。

`forkIO` 管理聊天的每个客户端，并为每个连接创建线程。以下是 `forkIO` 的签名。

```haskell
forkIO :: IO () -> IO ThreadId
```

输出被忽略，因为我们不需要线程的标识符。

```haskell
-- 添加到导入中：
import Control.Concurrent
-- 然后在我们的 mainLoop 函数中...
mainLoop mySocket = do
connection <- accept mySocket
forkIO (runconnection connection)   -- 将每个连接分离到其自己的线程中
mainLoop mySocket
```

## 线程间通信

我们应该让连接之间能够相互通信。乍一看，这项任务难以完成，因为我们需要管理事件处理程序/发布-订阅实现，这意味着我们需要了解 `MVar`、`TVar`、`TMVar` 以及何时使用它们。我们不涵盖这些主题，但我们鼓励您阅读相关文档。不过，我们仍需要完成所描述的任务，但我们将使用 `Control.Concurrent.Chan`，它保证了无限制的先进先出（FIFO）通道，允许一次写入操作和多次读取操作。这个模块非常简单，而且 `Chan` 数据类型是抽象的，这是一个优势。`Chan` 数据类型包含 `*->*`。为了使其完整，我们应该选择一种可序列化的消息类型。由于我们希望应用程序简单，让我们选择 `String` 并将其别名设为 `Msg`，使其在语义上更易于理解。

```haskell
-- 在 Main.hs 中
type Message = String
```

第一步，导入所需的模块。

```haskell
import Control.Concurrent.Chan   -- 在 Main.hs 顶部与其他导入放在一起
```

`Main` 确保创建 socket 连接并将其传递给 `mainLoop`，这表明这些 socket 连接在同一个通道中工作。`mainLoop` 函数将通道开启给 `runConnection` 中的每个线程。代码如下所示。

```haskell
main = do
-- [...]
channel  Chan Message -> IO ()    -- 注意 Chan 现在使用了 Message。
mainLoop mySocket channel = do
connection <- accept mySocket
forkIO (runconnection connection channel)  -- 将通道传递给 runconnection
mainLoop mySocket channel
```

现在我们需要 `runconnection` 创建一个与之通信的通道副本。为此，需要一些辅助函数——`liftM` 和 `fix`。`liftM` 允许在特定数据结构上提升任意函数，而 `fix` 允许定义单子不动点。

```haskell
-- 在 Main.hs 顶部
import Control.Monad (liftM)
import Control.Monad.Fix (fix)
```

接下来，让我们使用一些属于 `Control.Concurrent.Chan` 的函数：`writeChan`、`readChan` 和 `dupChan`。这些函数名称直观，因此我们不再赘述。`dupChan` 函数通过复制一个 `Chan` 来创建一个新的通道，以便多个线程可以从中读取。该通道在创建时是空的，没有任何已写入的数据。这允许广播。

```haskell
runconnection:: (Socket, SockAddr) -> Chan Msg -> IO ()
runconnection (mySocket, _) channel = do
let broadcast message = writeChan channel message
myHandle  do
line  do
line <- liftM init (hGetLine myHandle)
broadcast line
loop
```

请注意，`runconnection` 在另一个线程上运行，并分裂出另一个工作线程，用于向已建立连接的用户发送消息。

## 最终代码

我们快完成了。需要解决代码中的两个问题。首要问题是原始通道从未被读取，这代表我们代码中有一个重大漏洞。要解决它，我们只需创建一个额外的线程来确保可以访问它。

最后一个问题是连接没有正确关闭。为此，我们需要针对扩展情况以及额外修改进行异常处理。

- 消息应回显给发送者。
- 在连接和名称之间建立关联。
- 消息应修改为别名 (`Int`, `String`)。

要使用异常处理程序，我们需要导入 `Control.Exception`。完整代码如下所示。

```haskell
module Main where
import Network.Socket
import System.IO
import Control.Exception
import Control.Concurrent
import Control.Concurrent.Chan
import Control.Monad (liftM, when)
import Control.Monad.Fix (fix)
main :: IO ()
main = do
mySocket  do
(_, message)  Chan Message -> Int -> IO ()
mainLoop mySocket channel messageNum = do
connection  Chan Message -> Int -> IO ()
runconnection (mySocket, _) channel messageNum = do
let broadcast message = writeChan channel (messageNum, message)
myHandle  " ++ userName ++ " in now online.")
hPutStrLn myHandle ("Hello, " ++ userName ++ "!")
commLine  do
(nextNum, line)  return ()) $ fix $ \loop -> do
line  hPutStrLn myHandle "Bye!"
-- 如果没有异常，则继续循环。
_      -> broadcast (userName ++ ": " ++ line) >> loop
killThread readerFromDuplicateChan                      -- 循环结束后杀死线程
broadcast ("<-- " ++ userName ++ " is now offline.") -- 发送最后一条广播 hClose myHandle
```

## 运行服务器

上述代码提供了一个可正常运行的服务器。当我们构建好可执行文件并启动服务器后，即可使用我们的聊天功能。按以下方式运行服务器，然后使用 `telnet` 建立连接。

```
$ telnet localhost 4242
Trying 127.0.0.1...
Connected to localhost.
Escape character is '^]'.
Welcome to the chat. Please choose a username:
```

# 用于并行的 Eval 单子

Haskell 是一门惰性语言。由于惰性求值的特性，表达式只在需要时才被求值，如果不需要则不会被求值。惰性求值的工作方式本身无需我们担心，但在某些情况下，我们需要告诉编译器程序应该如何运行。这些情况通常涉及并行计算。在了解并行计算的工作原理之前，我们首先需要了解惰性求值是如何工作的。因此，本节将探讨基本概念，并将 `GHCi` 作为实践环境。

让我们从一个非常简单的示例开始。

```
Prelude> let x = 1 + 2 :: Int
```

上述代码创建了一个将变量 `x` 与表达式 `1 + 2` 绑定的绑定。为简单起见，我们假设其类型为 `Int`。我们知道 `1 + 2 = 3`，因此我们也可以直接写 `let x = 3 :: Int`。但在编写并行代码时，这两种方法之间存在巨大差异，因为 `1 + 2` 表示一个尚未被求值的表达式，它可以与其它内容并行计算。当然，这只是一个教学示例，因为像 `1 + 2` 这样简单的计算在实践中并不会被并行执行。

回到这个示例，此时 `x` 尚未被求值。通常，在 Haskell 中，我们无法判断 `x` 是否未被求值，但 `GHCi` 提供了一些命令，允许我们检查表达式的结构，且不会以任何方式影响表达式本身。例如，`:sprint` 命令用于显示表达式的值，而不会对其进行求值。

```
Prelude> :sprint x
x = _
```

特殊符号 `_` 表示未求值。未求值表达式的另一个术语是 thunk，它是内存中表示未求值计算 `1 + 2` 的对象。在本例中，该 thunk 的结构大致如图 3-2 所示。

![A431532_1_En_3_Fig2_HTML.gif](img/A431532_1_En_3_Fig2_HTML.gif)

图 3-2. `1+2` 的表示

这里，`x` 是指向内存中一个对象的指针，该对象表示函数 `+` 应用于整数 1 和 2。

当需要 `x` 的值时，表示 `x` 的 thunk 就会被求值。一个简单的触发求值的情况是打印其值。因此，只需在 `Prelude` 中输入 `x` 即可。

```
Prelude> x
```

现在，如果我们使用 `:sprint` 检查 `x` 的值，会得到 3，这意味着 `x` 已被求值。

```
Prelude> :sprint x
x = 3
```

从内存对象的角度来看，表示 `1 + 2` 的 thunk 实际上被（装箱的）整数 3 所覆盖。因此，任何后续对 `x` 值的请求都能立即得到结果；这就是惰性求值的工作方式。

这是一个简单的示例。下面是一个更复杂的示例。

```
Prelude> let x = 1 + 2 :: Int
Prelude> let y = x + 1
Prelude> :sprint x
x = _
Prelude> :sprint y
y = _
```

再次说明，`x` 绑定到了 `1 + 2`，但现在我们还将 `y` 绑定到了 `x + 1`，而 `:sprint` 显示两者都如预期那样未被求值。

为了在 Haskell 中创建并行性，需要使用 `Control.Parallel.Strategies` 模块。所用元素的通用形式如下：

```
data Eval a
instance Monad Eval
runEval :: Eval a -> a
rpar :: a -> Eval a
rseq :: a -> Eval a
```

主要元素是 `Eval` 单子，它包含以下两个函数：`rpar` 和 `rseq`。`Eval` 代表恒等单子，其中 `rpar` 和 `rseq` 分别等同于 `par` 和 `pseq`，并且它会产生一系列并行计算，用于并行地求值惰性数据结构。结果通过完全纯函数的 `runEval` 函数提取出来。`rpar` 函数用于创建并行性，而 `rseq` 函数用于强制顺序求值。请注意，`rpar` 的参数必须是一个未求值的计算——即一个 thunk；否则不会发生任何事情，因为没有东西需要求值或产生并行性。让我们看一个示例。

```
runEval $ do
  p <- rpar (fct a)
  q <- rpar (fct b)
  return (p,q)
```

在上面的示例中，函数 `fct` 被应用于 `a` 和 `b`，并且结果被并行计算。假设 `fct a` 比 `fct b` 耗时更长。在使用 `rpar` 之后，我们将结果作为一对返回。从执行的角度来看，`fct a` 和 `fct b` 同时开始，并行运行；而 `return` 会立即执行，不会等待这两个函数调用结束。剩余的程序继续执行，而这两个调用则在并行求值中。

下面是另一个示例，这次同时使用了 `rpar` 和 `rseq`。

```
runEval $ do
  p <- rpar (fct a)
  q <- rseq (fct b)
  return (p,q)
```

在上面的示例中，`fct a` 和 `fct b` 也是并行求值的，但得益于 `rseq` 函数，`return` 会一直等到 `fct b` 完成。`rseq` 函数会暂停，直到其参数被求值。如果我们添加 `rseq` 来等待 `fct a`，那么程序会等待 `fct a` 和 `fct b` 都完成。

```
runEval $ do
  p <- rpar (fct a)
  q <- rseq (fct b)
  rseq p
  return (p,q)
```

上面的示例代表了 Haskell 中并行计算的几种模式。我们按如下方式使用它们。

- `rpar – rseq` 的模式不太有用，因为我们通常不知道 `fct` 函数的两次调用中哪个等待时间更长。

- 这取决于具体场景，我们需要决定使用 `rpar – rpar` 还是 `rpar – rseq – rseq` 模式。如果我们想要更多的并行性，并且不关心结果何时返回，我们应该使用 `rpar – rpar`，因为结果可以立即获得。如果我们无法“增加”更多的并行性，或者需要依赖其中一个结果才能继续执行，那么我们应该使用 `rpar – rseq – rseq` 模式。

下面是另一种模式。

```
runEval $ do
  p <- rpar (fct a)
  q <- rpar (fct b)
  rseq p
  rseq q
  return (p,q)
```

它的工作方式与 `rpar – rseq – rseq` 类似。这是最复杂的示例，但由于其对称性，它可能是最常用的模式。

## 总结

本章讨论了 Haskell 中并行与并发最重要的一些特性和元素。涵盖了最关键的问题及其优缺点，为那些希望在分布式环境（例如云环境）中学习如何开发 Haskell 应用程序的人提供了一个工作流程。

作为快速概览，本章涵盖了以下主题。

- 结合示例介绍 Haskell 中的并行性和数据流

- 在网络中运行的并发服务器

- 在并行编程概念中实现线程

- 线程与 `MVar` 的区别，以及各自的优缺点

- 以分布式编程为例，创建一个 Haskell 服务器，指出了开发需要分布式环境的应用程序所需的必要步骤

- 对 `Eval` 单子进行讨论，结合示例和案例研究说明其如何用于并行处理