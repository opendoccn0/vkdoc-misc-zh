# 9. Haskell 在云端

本章讨论 Cloud Haskell 的编程方法，这是一种领域特定语言，用于在 Haskell 中开发分布式计算环境的程序。本章重点介绍进程、进程间消息、如何使用通道和端口以及闭包。

Cloud Haskell 编程模型的主要特性如下：

*   显式并发

*   轻量级进程

*   进程不共享状态

*   消息传递以异步方式实现，这也被称为 Actor 模型，并被其他语言（如 Erlang）所使用

属于 Cloud Haskell 的包包括：

*   `distributed-process`：Cloud Haskell 核心包

*   `distributed-process-simplelocalnet`：用于本地网络的简易后端

*   `network-transport`：传输层实现

*   `network-transport-tcp`：`Network.Transport` 的一个实例

*   `distributed-process-azure`：Azure 后端

本章的所有示例均来自 Cloud Haskell 的创建者，网址为 [`http://haskell-distributed.github.io/`](http://haskell-distributed.github.io/)。

## 进程与消息

在并行编程中，进程和消息扮演着至关重要的角色。在本节中，你将看到进程和消息在 Cloud Haskell 中是如何使用的。

在开始之前，我们先了解一些关于 Cloud Haskell 的入门信息。它提供了一个通用的 `network-transport` API（[`http://hackage.haskell.org/package/network-transport`](http://hackage.haskell.org/package/network-transport)），并使用来自 `distributed-process` 包（[`https://github.com/haskell-distributed/distributed-process`](https://github.com/haskell-distributed/distributed-process)）的原语，该包提供了诸如节点和进程等原语。

`Network.Transport` 提供了以下概念：

*   网络中的 `EndPoints` 实际上是代表有意义元素的节点。

*   每个 `EndPoint` 都由 `EndPointAddress` 唯一标识。

*   `EndPointAddress` 用于创建 `EndPoint` 之间的连接。

*   `EndPointAddress` 可以被序列化，但 `EndPoints` 之间的连接不能被序列化。

*   两个 `EndPoints` 之间的连接是单向且基础的。

*   `Connection` 对象用于发送传出消息。它是连接的发送端。

*   传入消息从 `EndPoint` 的所有传入连接中被收集到一个特殊的接收消息队列中，该队列在所有传入连接之间共享。

*   `EndPoint` 会接收可能发生的其他事件的通知，例如新连接或连接断开。

### 进程

除 Haskell 之外，本章还要求安装 stack（[`https://github.com/commercialhaskell/stack/wiki/Downloads`](https://github.com/commercialhaskell/stack/wiki/Downloads)）。本章同时使用 `distributed-process` 和 `network-transport-tcp` 库。要在 stack 中创建一个新项目，你只需在一个新目录中键入以下行：

```
$ stack new
```

将会创建一个文件夹用于存放一些文件。此外，你需要在 `build-depends` 部分添加 `distributed-process` 和 `network-transport-tcp`。

#### 创建第一个节点

你已经知道 Cloud Haskell 包含由节点承载的轻量级进程。节点的初始状态应包含网络传输实现以及一个远程表，该表用于存储系统组件，以便物理上不相关的节点知道它们是从哪个（些）节点接收消息的。现在，我们先创建一个表。在 `app/Main.hs` 文件中，添加以下导入：

```
import Network.Transport.TCP (createTransport, defaultTCPParameters)
import Control.Distributed.Process
import Control.Distributed.Process.Node
```

此外，TCP 网络传输需要一个套接字，因此我们使用以下 IP 和端口：

```
main :: IO ()
main = do
Right t <- createTransport "127.0.0.1" "10501" defaultTCPParameters
node <- newLocalNode t initRemoteTable
....
```

通过这段代码，我们创建了一个正在运行的节点。

#### 拓扑结构

拓扑结构由用户从 Cloud Haskell 后端中选择。`simplelocalnet` 后端是 Cloud Haskell 自带的默认拓扑结构。它包含一个全连接节点网格，并支持可选配置的主从拓扑。节点通过用户数据报协议（UDP）多播相互发现。

其他后端可能具有不同类型的节点或以不同方式发现节点。

### `simplelocalnet` 拓扑结构

下面展示了一个使用 `simplelocalnet` 的程序，该程序会查找一组对等节点，并向一个已注册（命名）的进程发送消息，该进程是在本地注册表中注册的进程。

```haskell
import System.Environment (getArgs)
import Control.Distributed.Process
import Control.Distributed.Process.Node (initRemoteTable, runProcess)
import Control.Distributed.Process.Backend.SimpleLocalnet
import Control.Monad (forever, forM_)
main = do
[host, port]  nsendRemote peer "echo-server" "hello!"
```

上述程序并不实用，但我们想强调两个重要的函数：

- `initializeBackend` 用于连接到现有的通信基础设施。

- `findPeers` 可以在我们需要获取通过广播标记自身存在的现有节点列表时进行评估。

### 主从配置

我们在前面的示例基础上进行改进，添加一个非运行状态的从进程和一个主进程，该主进程会列出其从进程并为每个从进程显示一条消息。首先需要启动的是主进程。

```haskell
main :: IO ()
main = do
args  do
backend  do
backend <- initializeBackend host port initRemoteTable
startSlave backend
```

以下是主节点的代码。

```haskell
master :: Backend -> [NodeId] -> Process ()
master backend slaves = do
-- 对从进程做一些有趣的事情
liftIO . putStrLn $ "Slaves: " ++ show slaves
-- 当主进程终止时，终止所有从进程（此为可选操作）
terminateAllSlaves backend
```

## 获取进程信息

如果我们想获取正在运行的某个 Cloud Haskell 进程的信息，可以使用 `getProcessInfo` 函数，其 `ProcessInfo` 类型包含本地进程的 ID，以及一个包含已注册名称、监视器和进程绑定的完整列表。如果目标进程未运行，则结果将为 `Nothing`。

## 向进程发送消息

接下来，我们使用 `runProcess`，其参数是一个节点和一个 `Process` 动作，结果将是一个 `Process` 单子。需要说明的是，每个进程都有自己唯一的标识符，用于向正在运行的进程发送消息。另一个重要的组成部分是邮箱，来自其他进程的消息会存储在其中，并按到达顺序组织成队列。

```haskell
-- 在 main 函数中
_ <- runProcess node $ do
-- 获取我们自己的进程 ID
self <- getSelfPid
send self "hello"
hello <- expect :: Process String
liftIO $ putStrLn hello
return ()
```

### 序列化

进程可以在实现 `Serializable` 类型类时传输数据，该类型类的定义如下：

```haskell
class (Binary a, Typeable a) => Serializable a
instance (Binary a, Typeable a) => Serializable a
```

此定义说明可以使用 `Binary` 和 `Typeable`，因为几乎所有的主要（原始）数据类型都已包含在内。对于自定义数据类型，可以使用 `Typeable`，而 `Binary` 可以自动生成。

```haskell
{-# LANGUAGE DeriveDataTypeable #-}
{-# LANGUAGE DeriveGeneric #-}
data T = T Int Char deriving (Generic, Typeable)
instance Binary T
```

### 启动与定位进程

要发送动作，这些动作必须是静态的，并在远程表中进行配置。

`Process` 单子中的动作决定了进程的行为。不幸的是，`Process` 和 `IO` 单子的动作无法被序列化。那么，进程是如何在远程节点上生成（spawn）的呢？

答案在于静态动作及其组合。一个封闭表达式（即在编译时就能求值的表达式，因为它不依赖于运行时参数）被用于定义类型为 `Closure (Process a)` 的静态动作。闭包值是指针符号与可序列化值的组合，因此它是可以被序列化的。例如，类型为 `Process ()` 的动作无法被直接发送，但我们可以发送一个值，该值包含该动作的符号名称，且其类型为 `Closure (Process ())`。重要的是，远程节点必须理解该符号名称的相同含义。因此，远程生成需要将一个静态动作通过网络发送到远程节点。

传统上，创建静态动作很困难，但 Cloud Haskell 通过 Template Haskell 改进了这一问题，例如，当我们有一个单态函数 `f :: T1 -> T2` 时，`$(mkClosure 'f) :: T1 -> Closure T2`，前提是 `T2` 是可序列化的。

`mkClosure` 是一个实用的函数，它可以将任何顶层的、单参数（一元）函数转换为 `Closure`。对于柯里化的函数，我们需要先将其解柯里化（将参数转换为元组形式）。我们之前提到了远程表（remote table），它存储了值与生成该值的函数符号名称之间的关联。这用于确保所有远程部分都能理解所获得的 `Closure`。我们知道，当所有远程节点与本地节点拥有相同的远程表时，生成操作才会成功。

远程表应由库本身来配置，库会生成一些代码。

```
sampleTask :: (TimeInterval, String) -> Process ()
sampleTask (t, s) = sleep t >> say s
remotable ['sampleTask]
```

最后一行代表一个顶层的 Template Haskell 调用。在调用生成（spawn）的地方，可以创建一个与 `sampleTask` 实现相关联的 `Closure`。

```
($(mkClosure 'sampleTask) (seconds 2, "foobar"))
```

调用 `remoteTable` 会自动基于在模块中插入的顶层定义生成一个远程表。

```
__remoteTable :: RemoteTable -> RemoteTable
```

这个函数会与其他远程表结合使用，为程序的所有模块生成最终的远程表。

```
{-# LANGUAGE TemplateHaskell #-}
import Control.Concurrent (threadDelay)
import Control.Monad (forever)
import Control.Distributed.Process
import Control.Distributed.Process.Closure
import Control.Distributed.Process.Node
import Network.Transport.TCP (createTransport, defaultTCPParameters)
sampleTask :: (Int, String) -> Process ()
sampleTask (t, s) = liftIO (threadDelay (t * 1000000)) >> say s
remotable ['sampleTask]
myRemoteTable :: RemoteTable
myRemoteTable = Main.__remoteTable initRemoteTable
main :: IO ()
main = do
Right transport <- createTransport "127.0.0.1" "10501" defaultTCPParameters
node <- newLocalNode transport myRemoteTable
runProcess node $ do
us <- getSelfNode
_ <- spawnLocal $ sampleTask (1 :: Int, "using spawnLocal")
pid <- spawn us $ $(mkClosure 'sampleTask) (1 :: Int, "using spawn")
liftIO $ threadDelay 2000000
```

在上例中，`sampleTask` 在 `us` 节点上通过两种不同方式被生成。

- `spawn` 需要一个节点标识符，用于生成一个包含 `Closure` 的进程。

- `spawnLocal` 是一种特殊的生成方式，当节点标识符指向当前节点（即 `us`）时使用。

### 容错

进程之间可以相互链接，也可以与节点或通道链接。链接进程的概念源于 `Actor` 模型，在该模型中，链接的进程会互相监控。

链接是单向的。当一个进程想要链接到另一个进程时，它必须确保另一端存在。一个便捷的方法是向目标端发送一个子进程，建立链接，然后终止。在下面的示例中，两个子进程被链接。它们在接收到关键消息后终止。如果子进程正常终止，则父进程也会终止。

```
demo = do
pid >= return
link pid
send pid ()
() <- receive
```

上述示例也涉及到异步异常。请注意，我们不应将基础架构建立在这两个事实上：执行的类型不会进一步发送。我们不能直接捕获由链接产生的退出信号，但如果想要这么做，则应使用监控器（monitor）。

无论退出原因如何，`link` 函数都会终止链接，但 `linkOnFailure`（由 `distributed-process-extras` 提供）会在链接的远端意外终止时（由于 `DiedReason` 或 `DiedNormal`）抛出 `ProcessLinkException`。

通常，监控器不会确定哪些进程在监听退出事件，只会确定进程的邮箱是否接收到 `ProcessMonitorNotification`。需要分析信号及其组成部分，来决定接收者作为对监控进程终止的响应而应采取的行动。下面，我们使用监控器配合 `linkOnFailure`（来自 `distributed-process-extras`）来发现进程何时及如何终止。

```
linkOnFailure them = do
us 
mRef == callerRef) -- 无需再处理
(\_ -> return DiedNormal)
, matchIf (\(ProcessMonitorNotification mRef' _ _) ->
mRef' == calleeRef)
(\(ProcessMonitorNotification _ _ r') -> return r')
]
case reason of
DiedNormal -> return ()
_ -> liftIO $ throwTo tid (ProcessLinkException us reason)
```

在该示例中，使用监控器来观察链接的两端（进程），因为监控器会使用第三个派生的进程。这种方法用于覆盖处理代码来自节点控制器（Node Controller）的情况。两条匹配分支的路径如下：进入 `receiveWait`，处理 `ProcessMonitorNotification`，并将结果发送给 `matchIf`。所有这些操作都是为了判断接收到的通知是应发送给发起调用的进程，还是发送给链接的另一端。当发起调用的进程过期时，就无需再做任何操作，因为链接是单向的。当链接的另一端死亡时，我们应该检查 `DiedReason` 和 `ProcessMonitorNotification`，以了解进程是否在正常参数下过期（结果为 `DiedNormal`）。如果结果不是 `DiedNormal`，则向真正的调用者抛出 `ProcessLinkException`。

链接和监控器是在处理包含多个子进程的进程时进行监督的方式。

正如你所见，Cloud Haskell 的退出信号与 Haskell 在其他情况下使用的异步异常是不同的。由于 `Process` 单子是 `MonadIO` 的一个特例，进程也可以使用异步异常。链接和退出可以与异步异常结合使用（如上述示例），但在此情况下，当一条消息后紧跟着退出信号时，我们可以确保消息会先到达。作为良好实践，我们应避免使用自定义异常的情况，但可以通过 `exit`、`kill` 或 `die` 来终止进程。

### 进程生命周期

一个进程在执行期间（评估某些内容）时运行，或者被中止、发生崩溃（未处理的异常），或者收到终止指令。当进程被编程为停止时，它会使用 `ProcessExitException` 或 `ProcessKillEception`，这些异常通常以异步方式发送。此外，可以使用来自 `distributed-process` 的 `exit` 和 `kill` 函数来确保远程进程易于操控。另外，当一条消息后跟一个转义标签发送时，该消息会一直提供给接收者，直到异常被抛出。这种行为并不能保证接收者能在进程终止前对消息做出处理。

`ProcessExitException` 会传播到所有进程，告知目标进程是否应终止。进程可以自行决定是否退出。为此会使用 `die` 函数，它与 `exit` 略有不同，因为 `exit` 需要将一个内部信号发送到本地节点控制器中。然而，我们需要注意，节点控制器会处理其他一些事件，因此 `exit` 函数的退出信号可能会稍有延迟。不过，在调用 `die` 的线程中，是由 `die` 自身抛出 `ProcessExitException`，所以实际上没有延迟。

实际上，这两个函数在运行时的行为略有不同。

```
-- 这段代码不会打印任何内容...
demo1 = die "Boom" >> expect >>= say
-- 这段代码/可能/在退出前打印一些内容
demo2 = do
self >= say
```

在 `ProcessExitException` 中，有一个名为 `reason` 的字段，但它是以原始 `Message` 的形式序列化的。由于此异常类型是可导出的，因此可以捕获退出信号并对其进行处理。`distributed-process` 中的一些原语会捕获退出信号。

`ProcessKillException` 是一种通常不会被捕获的信号；因此，该类型不会被进一步传递，所以只能在整个异常被捕获时才能处理它；但这是一个坏习惯。

此外，`kill` 用于终止那些在被要求终止时仍未终止的受监控进程，或者关闭那些在退出时不需要运行特定清理代码的进程。注意，当涉及到节点控制器时，`kill` 的行为有点像 `exit`。

### 接收与匹配

前面的示例使用了 `send` 函数，该函数用于在进程间发送消息。让我们总结一下 `send` 的用法。

*   它是异步的（即调用者不会被阻塞）。

*   它永远不会失败。

*   当消息发送时，其接收时间未知。

*   不能保证消息一定会被接收。

异步方式带来了一些优势，因为进程被阻塞或等待数据，或者在每次发送消息时都要进行错误处理，这并非好事。举个例子，假设一对进程正在通信，消息流为 `a, b, c,`，我们可以读到 `c`，那么我们就能确定 `a` 和 `b` 已经被处理过了。

在 Cloud Haskell 中，保证两个并发进程之间的消息是按先进先出（FIFO）顺序发送的，但在任意数量的进程之间，这个保证并不总是成立。

当使用 `expect` 来接收消息时，我们实际上忽略了消息的顺序，因为我们需要一条内容可以被解码成特定类型的消息。如果我们希望消息按照到达顺序进行处理，我们应该推迟会导致遍历邮箱的类型检查，并且需要自己获取原始消息。为此，可以使用的函数是 `receive` 和 `matchAny`，我们稍后会讨论。

接下来，我们来谈谈 `expect` 和 `receive` 系列函数。进程使用它们从自己的邮箱中取出消息。在可选的超时时间后，如果没有匹配的输入，它们允许表达式计算为 `Nothing`。

进程会被 `expect` 阻塞，直到在邮箱中发现与所等待类型表达式匹配的消息。当扫描邮箱并找到匹配项时，该消息会从队列中移除并返回。如果没有匹配项，调用该函数的进程/线程会被锁定，直到具有预期类型的消息到达。示例如下。

```
demo :: Process ()
demo = do
listener >= send listener
() <- expect
where
listen = do
third <- expect :: Process ProcessId
first <- expect :: Process String
second <- expectTimeout 100000 :: Process String
mapM_ (say . show) [first, second, third]
send third ()
```

运行程序后，它会显示 `hello`、`Nothing` 和 `pid://...`。按出现顺序来看，第一个 `expect`（标签为 `third`，因为它在邮箱中排第三）成功了，因为父进程发送了字符串 "hello" 和它的 `ProcessId`，所以监听器在将 `ProcessId` 从队列中（字符串之前）移除之前被锁定。接着，下一个 `expect`（标签为 `first`）也会成功，这表明消息的类型对于移除操作来说比它们的到达顺序更重要。最后一个 `expect` 的计算结果是 `Nothing`，因为只有一个字符串被发送给了监听器，并且最后一个 `expect` 计算所需的消息已经被从邮箱中移除了。如果前面的程序没有移除这些消息，它将会被阻塞或永远无法完成。

`receive` 原语接收一个包含 `Match` 对象的列表作为输入，这些对象是通过评估匹配风格的原语获得的。匹配消息很有用，因为可以处理的消息类型与接收表达式的评估类型是分离的。让我们看一下下面的代码片段。

### 使用与接收消息

```haskell
usingReceive = do
  () <- receive [ match (\(s :: String) -> say s)
                , match (\(i :: Int)    -> say $ show i)
                ]
```

`receiveWait :: [Match b] -> Process b` 的类型签名表明，列表中的所有匹配项都应该计算出相同的类型。

还有另一个版本叫做 `receiveTimeout`，它会锁定一段特定的时间，如果在此期间没有匹配项，则返回 `Nothing`。

有些情况下，我们需要接收消息而不显式指定其类型。这是一种有用的特性，尤其是因为这是按消息到达顺序处理消息的唯一方法。接下来，我们将使用 `relay` 函数来演示其工作原理。该原语会启动一个进程，从队列中移除到达的每一条消息，并将其发送到另一个进程。为了移除队列中的消息而无论其类型，我们使用 `matchAny` 函数。

```haskell
matchAny :: forall b. (Message -> Process b) -> Match b
```

Cloud Haskell 的主要方法是发送原始形式的消息（即，它们在之前未被解码）。为此，还有另一个有用的函数。

```haskell
forward :: Message -> ProcessId -> Process ()
```

如果我们想结合 `matchAny` 和 `forward`，我们应该翻转 `forward` 并应用 `ProcessId`，或者像下面这样使用一个 lambda 函数。

```haskell
relay :: ProcessId -> Process ()
relay !pid = forever' $ receiveWait [ matchAny (\m -> forward m pid) ]
```

这种方法很有用，但操作对接收到的消息所能做的事情仍然有限，因为 `matchAny` 作用于未经处理的 `Message` 类型。如果我们想检查消息的内部，我们需要知道消息类型。

当一个表达式作用于某种特定类型时，我们可以尝试解码该类型的消息，并检查结果以查看解码是否成功。要做到这一点，我们可以使用其中一个原语，`unwrapMessage` 或 `handleMessage`，它们的类型如下。

```haskell
unwrapMessage :: forall m a. (Monad m, Serializable a) => Message -> m (Maybe a)
handleMessage :: forall m a b. (Monad m, Serializable a) => Message -> (a -> m b) -> m (Maybe b)
```

`unwrapMessage` 原语更简单，它的输入是一条未经处理的 `Message`。它会计算 `Maybe a`，直到将结果返回给 `m` 单子。如果它获得预期的类型，那么结果将是 `Just a`，否则，结果将是 `Nothing`。

另一个原语 `handleMessage` 限制较少，它接受一个像 `a -> m b` 这样的函数。如果目标消息的类型是 `a`，则结果是 `Just b`；如果消息的类型与处理器不兼容，则结果是 `Nothing`。

下面的示例展示了 `handleMessage` 的工作原理。在前面的例子中，我们使用了 `relay` 函数，但现在我们将使用一个名为 `proxy` 的类似函数。如果它有一个谓词作为参数，那么它正在计算一个类型为 `a` 的输入，并且结果是 `Process Bool`。这允许运行任意的 `Process` 代码来决定 `a` 是否适合发送给具有 `ProcessId` 的进程。`proxy` 具有以下类型。

```haskell
proxy :: Serializable a => ProcessId -> (a -> Process Bool) -> Process ()
```

`matchAny` 和 `handleMessage` 可以结合起来构建一个代理服务器，因为 `matchAny` 作用于 `(Message -> Process b)`，而 `handleMessage` 作用于 `a -> Process b`。那些谓词返回 `Just False` 或因类型问题无法计算的消息不应被发送。因此，`proxy` 的定义如下。

```haskell
proxy pid proc = do
  receiveWait [
    matchAny (\m -> do
      next <- handleMessage m proc
      case next of
        Just True  -> forward m pid
        Just False -> return ()  -- 显式忽略
        Nothing    -> return ()) -- 不可路由 / 无法解码
    ]
  proxy pid proc
```

### 单子变换器栈

有时，应用程序可能需要一个以 `Process` 单子为基础的自定义单子变换器栈。例如，应用程序可能需要对网络数据库进行请求。对此的解决方案可能是创建一个带有某些用于连接数据库服务器配置的数据访问层。自动配置的工具可以是 `ReaderT`。

以下使用在 `AppProcess` 单子中运行的 `fetchUser` 函数来配置数据库连接。

```haskell
import Data.ByteString (ByteString)
import Control.Monad.Reader
-- 假设我们有一些数据库库
import Database.Imaginary as DB

data AppConfig = AppConfig {dbHost :: String, dbUser :: String}
type AppProcess = ReaderT AppConfig Process

data User = User {userEmail :: String}

-- 使用我们的自定义应用上下文执行用户查找
fetchUser :: String -> AppProcess (Maybe User)
fetchUser email = do
  db <- asks openDB
  user <- liftIO $ DB.findUser db email
  closeDB db
  return user

openDB :: AppConfig -> DB.Handle
openDB cfg = DB.open (dbHost cfg) (dbUser cfg)

closeDB :: DB.Handle -> AppProcess ()
closeDB db = liftIO (DB.close db)
```

主要是这些我们需要做的事情，但这有点不完整。当由于查询函数发生异常时，数据库句柄可能会保持打开状态。为此，我们使用来自 `Control.Exception` 的 `bracket` 函数，其定义如下。

```haskell
bracket :: IO a        --^ 首先运行的计算（“获取资源”）
        -> (a -> IO b) --^ 最后运行的计算（“释放资源”）
        -> (a -> IO c) --^ 中间运行的计算
        -> IO c
```

通过 `IO` 动作，获取一个资源，该资源通过一个 `bracket` 被进一步传递给一个函数，该函数获取资源然后运行另一个动作。此外，它还提供了一个释放函数，确保即使初始动作中发生了异常，`bracket` 也能运行。

尽管如此，`bracket` 函数不能在 `fetchUser` 中使用，因为 `openDB` 是在 `AppProcess` 单子中运行的。幸运的是，`distributed-process` 为 `bracket` 提供了另一种实现。

```haskell
-- | 提升 'Control.Exception.bracket'
bracket :: Process a -> (a -> Process b) -> (a -> Process c) -> Process c
bracket before after thing =
  mask $ \restore -> do
    a <- restore before
    b <- after a `onException` thing a
    _ <- thing a
    return b

-- | 当基础单子是 'Process' 时，在运行前为计算安装异常处理程序。
mask :: (Process a -> Process a) -> Process a
mask p = do
  lproc <- ask
  restore <- liftIO $ maskIO $ return (id :: forall a. a -> a)
  runLocalProcess lproc (p (liftRestore restore))
  where
    liftRestore :: (forall a. IO a -> IO a)
                -> (forall a. Process a -> Process a)
    liftRestore restoreIO = \p2 -> do
      ourLocalProc <- ask
      liftIO $ restoreIO $ runLocalProcess ourLocalProc p2

-- | 在 'Process' 单子中运行计算，并在计算因异常失败时运行另一个计算。
onException :: Process a -> Process b -> Process a
onException p what = p `catch` \e -> do _ <- what
                                        liftIO $ throwIO (e :: SomeException)
```

这是由 `distributed-process` 完成的，以避免过多的依赖，但每次在应用程序中使用变换器栈时都编写上述所有代码有点困难。不过 `monad-control` 和 `lifted-base` 使我们免于这种不便。

`monad-control` 提供了一些类型类和辅助函数，有助于概括在基础单子中运行某些动作时，保持变换器效果隐藏所必需的（解）封装。`MonadBase` 和 `MonadBaseControl` 是终端用户关心的问题。如果您不熟悉 `monad-control` 包，请访问 [`https://hackage.haskell.org/package/monad-control`](https://hackage.haskell.org/package/monad-control)。

# lifted-base 库的使用与分布式进程

`lifted-base` 使用这些类型类提供了来自 Haskell 基础库的函数的改进版本。以下是来自 `Control.Exception.Lifted` 的 `bracket` 的定义。

```
bracket :: MonadBaseControl IO m
=> m a         --^ 首先运行的计算（“获取资源”）
-> (a -> m b)  --^ 最后运行的计算（“释放资源”）
-> (a -> m c)  --^ 中间运行的计算
-> m c
```

主要来说，它与经典的 `bracket` 函数相同，但增加了与 `MonadBaseControl IO` 配合使用的动作进行操作的能力。即使 `monad-control` 为经典变换器创建了实例，这些实例仍然需要原始单子拥有该类的一个实例。

`distributed-process-monad-control` 为 `Process` 提供了无需任何依赖的 `MonadBaseIO` 和 `MonadBaseControlIO` 实例。我们将通过导入这些库并使用（源自 `lifted-base` 的）`bracket` 来替代 `fetchUser`，从而改进前面的代码。

```
-- ...
import Control.Distributed.Process.MonadBaseControl ()
import Control.Exception.Lifted as Lifted
-- ...
fetchUser :: String -> AppProcess (Maybe User)
fetchUser email =
Lifted.bracket openDB
closeDB
$ \db -> liftIO $ DB.query db email
```

`lifted-base` 还带来了其他好处，例如 `MVar`，或与 `MonadBaseIO` 配合使用的其他并发函数。一个优势是代码中不包含 `liftIO`；然而，`MonadBaseControlIO` 会处理诸如 `lift withMVar` 这类操作。

请注意，这些实例可能允许使用 `forkIO` 之类的函数，这可能危及 `Process` 单子的不变性，从而引发混乱或问题。在 Cloud Haskell 中，建议使用 `spawnLocal` 这类函数。

## 通用进程

有时，当直接对发送和接收求值时，会出现错误。例如，当目标未被监控时，当它期望回复时，在二进制文件创建不正确的情况下，或由于其他原因崩溃时。

`/托管进程/` API 处理从服务器进程发送和接收的消息，代码展示了服务器进程在收到程序员编写的消息时如何工作。该 API 中包含一些具有良好语义和错误处理方式的预定义操作。

托管进程使用记录语法定义，提供一个 `Dispatcher` 对象列表，描述服务器如何处理特定输入类型的特定客户端交互。`ProcessDefinition` 记录还提供了错误处理（针对服务器代码崩溃或从其他地方发送到服务器进程的退出信号）的钩子，以及在终止/关闭时运行的清理代码。

```
myServer :: ProcessDefinition MyStateType
myServer =
ProcessDefinition {
-- 处理通过 call/cast API 函数发送给我们的消息
apiHandlers = [
-- 通过调用某个 handle 函数并传入合适的 thunk 派生的 Dispatchers 列表，例如：
handleCast myFunctionThatDoesNotReply
, handleCall myFunctionThatDoesReply
, handleRpcChan myFunctionThatRepliesViaTypedChannels
]
-- 处理只能直接发送到我们邮箱的消息（即不通过 call/casts API），例如
-- `ProcessMonitorNotification`
, infoHandlers = [
-- 从调用 handleInfo 或 handleRaw 并传入合适函数派生的 DeferredDispatcher 列表，例如：
handleInfo myFunctionThatHandlesOneSpecificNonCastNonCallMessageType
, handleRaw  myFunctionThatHandlesRawMessages
]
-- 应如何处理退出信号？
, exitHandlers = [
-- 从调用 handleExit 并传入合适函数派生的 ExitSignalDispatcher 列表，例如：
handleExit myExitHandlingFunction
]
-- 在停止之前应该做什么？
, shutdownHandler = myShutdownFunction
-- 应如何处理无法处理的消息？
, unhandledMessagePolicy = Drop -- Terminate | (DeadLetter ProcessId)
}
```

当它被定义为一个客户端-服务器协议时，通常指定某些类型由服务器处理，并且这些类型可能对应那些将被发送给接收者的类型。以下展示了这样一个例子。这是一个关于数学服务器应用程序的例子，其中客户端发送一个三元组（`ProcessId`, `Double`, `Double`），服务器返回两个双精度数的和。当客户端等待结果时，如果进程服务器被杀死，则客户端会发生死锁。为了避免这个问题，客户端应该有一个监控器，等待回复或监控信号。然而，仍然可能出现其他问题。例如，程序期望了错误的类型。为此应该使用类型化通道，但通道是单向的，因此客户端会收到消息，而服务器不会。为每个期望的消息类型创建更多的类型化通道并分发给客户端，这有点不便。我们将使用 `call` 和 `cast`，它们帮助我们解决了这个问题——对于客户端和服务器双方，都提供一个统一的 API。

```haskell
module MathServer
( -- client facing API 客户端面向的 API
add
-- starting/spawning the server process 启动/生成服务器进程
, launchMathServer
) where
import .... -- 已省略 已省略
-- We keep this data-type hidden from the outside world, and we ignore
-- messages sent to us that we do not recognise, so misbehaving clients
-- (who do not use our API) are basically ignored.
-- 我们将此数据类型对外部世界隐藏，并忽略发送给我们但我们无法识别的消息，因此行为异常（未使用我们 API）的客户端基本上会被忽略。
data Add = Add Double Double
deriving (Typeable, Generic)
instance Binary Add where
-- client facing API 客户端面向的 API
-- This is the only way clients can get a message through to us that
-- we will respond to, and since we control the type(s), there is no
-- risk of decoding errors on the server. The /call/ API ensures that
-- if the server does fail for some other reason however (such as being
-- killed by another process), the client will get an exit signal also.
-- 这是客户端能够向我们发送消息并获得响应的唯一方式，并且由于我们控制这些类型，服务器端不存在解码错误的风险。/call/ API 保证，如果服务器因其他原因（例如被另一个进程杀死）确实失败，客户端也会收到一个退出信号。
--
add :: ProcessId -> Double -> Double -> Process Double
add sid = call sid . Add
-- server side code 服务器端代码
launchMathServer :: Process ProcessId
launchMathServer =
let server = statelessProcess {
apiHandlers = [ handleCall_ (\(Add x y) -> return (x + y)) ]
, unhandledMessagePolicy = Drop
}
in spawnLocal $ start () (statelessInit Infinity) server >> return ()
```

## 客户端-服务器示例

如果你在之前的应用中使用 `send` 进行客户端通信，使用 `receive[match…]` 进行服务器通信，那么这种方法很容易实现。我们在这里有一个很好的设施，因为我们可以在一个新类型下实现数学服务器，并避免消息完全发送到 `ProcessId`。

即便如此，数据类型不匹配仍然可能发生，因为 `call` 和 `send` 在处理非法序列和构建文本编码时，拥有通用的可序列化数据（例如 `ErrorOnCodingFailure`、`IgnoreCodingFailure`）。当出现非法序列时，会引发第一个错误；当我们想忽略非法序列出现时，会使用第二个函数。如果我们发送一个类型化的通道并直接回复到服务器代码，这个问题就可以解决。代码看起来可能不太好，但至少解决了一些运行时错误。

```haskell
-- This is the only way clients can get a message through to us that
-- we will respond to, and since we control the type(s), there is no
-- risk of decoding errors on the server. The /call/ API ensures that
-- if the server does fail for some other reason however (such as being
-- killed by another process ), the client will get an exit signal also.
-- 这是客户端能够向我们发送消息并获得响应的唯一方式，并且由于我们控制这些类型，服务器端不存在解码错误的风险。/call/ API 保证，如果服务器因其他原因（例如被另一个进程杀死）确实失败，客户端也会收到一个退出信号。
--
add :: ProcessId -> Double -> Double -> Process Double
add sid = syncCallChan sid . Add
launchMathServer :: Process ProcessId
launchMathServer =
let server = statelessProcess {
apiHandlers = [ handleRpcChan_ (\chan (Add x y) -> sendChan chan (x + y)) ]
, unhandledMessagePolicy = Drop
}
in spawnLocal $ start () (statelessInit Infinity) server >> return ()
```

要确保服务器只接收允许的类型并不困难，因为客户端的 `call` 没有被直接使用，而且包装函数是由我们编写的。

与同步版本的 `cast` 相反，来自客户端-服务器协议的 `cast` 函数不期望响应。它更类似于 `send`，但拥有与 `call` 一样的补充类型信息，并且有一条通往由进程定义中 `apiHandlers` 字段中的 `Dispatcher` 的路由。

在示例中，`cast` 与类型 `Add` 一起使用，用于实现一个需要加法/请求并显示输出（而非返回）的函数。我们使用这种方法而不是 `call` 函数，因为在 `call` 函数中，没有任何东西可以区分两个 `Add` 实例，因此服务器会选择第一个作为有效实例。此外，如果在测试应用程序中调用该函数，主线程需要阻塞一段时间等待服务器获取消息并显示结果，因为客户端不等待响应。

```haskell
printSum :: ProcessId -> Double -> Double -> Process ()
printSum sid = cast sid . Add
launchMathServer :: Process ProcessId
launchMathServer =
let server = statelessProcess {
apiHandlers = [ handleRpcChan_ (\chan (Add x y) -> sendChan chan (x + y) >> continue_)
, handleCast_ (\(Add x y) -> liftIO $ putStrLn $ show (x + y) >> continue_) ]
, unhandledMessagePolicy = Drop
}
in spawnLocal $ start () (statelessInit Infinity) server >> return ()
```

本节使用了来自 `distributed-process-task` 库中名为 `BlockingQueue` 的类型。

任务在通用节点上执行，当远程作业执行时，调用者被阻塞。此外，我们需要服务器能够接受的最大并发任务数。

如前所述，`ManagedProcess` 用于实现一个任意的任务服务器。当达到最大任务数时，其他任务会被组织到一个队列中等待执行。同样，异步的 `cast` API 是一个不错的选择，因为当服务器执行任务时客户端会被阻塞，或者我们也可以对类型化通道使用 `callChan`。

首先，我们需要了解客户端-服务器应用程序中的类型（即将要执行的任务）。当给定一个任务时，它会向流程单子提交一个操作，该操作封装在一个 `Closure` 中。将使用 `Addressable` 类型类，它允许客户端定义服务器位置。因此，任务的类型为 `Closure (Process a)`，并且服务器有两种返回方式：`Left String`（失败时）和 `Right`（成功时）。

```
-- 将任务加入池中并阻塞
-- 调用者直到任务完成
executeTask :: forall s a . (Addressable s, Serializable a)
=> s
-> Closure (Process a)
-> Process (Either String a)
executeTask sid t = call sid t
```

不要忘记，在 Cloud Haskell 中，与进程的通信是通过其邮箱和类型化通道完成的，它有两个方面：接收端的同步和服务端的异步。

在服务器端，每个请求都会收到一个响应，但当处理 `call` 时，回复可能与上一阶段的不同。当服务器工作时，客户端被阻塞，等待响应。使用 `call`，其他进程不会干扰服务器发送的消息，因为 `call` 会为消息附加一个标签，并期望从服务器收到具有相同标签的特定响应。这一点很有用，因为在客户端接收时，类型为 `Either String` 的消息可能会进入邮箱。`call` 使用的标签对于节点来说是唯一的，因为 `MonitorRef` 的标签是一个 `Identifier ProcessId`，而本地节点的标签是该节点的监视器引用计数器。

在客户端，邮箱中不会出现具有任意类型签名的消息。如果 `call` 函数崩溃，则会引发 `ProcessExitException`。

在服务器端，需要处理一些内部状态。由于已知最大任务数，因此需要跟踪正在运行的任务。正如我们所说，每个任务都将注册为 `Closure (Process a)`，并异步产生。将处理输出，并将响应发送回初始发送者。我们需要指定闭包接受哪些类型的结果，因此状态类型为：

```
data BlockingQueue a = BlockingQueue
```

每个任务将使用 `Control.Distributed.Process.Async` 异步执行，这也有助于赋予结果意义。如果我们要使用 `Async`，则需要使用一个引用。我们需要一种将提交者与句柄关联起来的方法，因此我们有两个字段：一个用于活动任务，另一个用于等待在队列中解决的未活动任务。正在运行的任务将存储在 `MonitorRef` 中，这是一个发送者引用和异步句柄本身的引用。这些状态将使用关联列表。

如果任务无法立即执行，则保留客户端的引用和闭包，但不保留监视器引用。示例中使用的数据结构遵循 FIFO 原则。

```
data BlockingQueue a = BlockingQueue {
poolSize :: SizeLimit
, active   :: [(MonitorRef, CallRef (Either ExitReason a), Async a)]
, accepted :: Seq (CallRef (Either ExitReason a), Closure (Process a))
}
```

我们使用 `Data.Sequence` 使其表现得像队列。

```
enqueue :: Seq a -> a -> Seq a
enqueue s a = a <| s

dequeue :: Seq a -> Maybe (a, Seq a)
dequeue s = maybe Nothing (\(s' :> a) -> Just (a, s')) $ getR s

getR :: Seq a -> Maybe (ViewR a)
getR s =
case (viewr s) of
EmptyR -> Nothing
a      -> Just a
```

`Closure` 通过 `unClosure` 函数转换为可计算的 thunk。接下来，thunk 被发送到 `async`，然后发送到句柄，其结果在监视器上显示。

```
proc <- unClosure task'
asyncHandle <- async proc
ref <- monitorAsync asyncHandle
```

可以实现 `acceptTask` 函数，服务器将使用它来处理已注册的任务。该函数的头部应与处理来自 `ManagedProcess` 的消息的 API（即 `handleCallFrom`）匹配。当服务器更有可能延迟响应而非立即响应时，使用此特定版本的 `handleCall`。此函数的参数包括一个处理服务器状态的表达式、一个检测发送者并用于响应的 `CallRef`，以及一个 `Closure (Process a)`。

```
storeTask :: Serializable a
=> BlockingQueue a
-> CallRef (Either ExitReason a)
-> Closure (Process a)
-> Process (ProcessReply (Either ExitReason a) (BlockingQueue a))
storeTask s r c = acceptTask s r c >>= noReply_

acceptTask :: Serializable a
=> BlockingQueue a
-> CallRef (Either ExitReason a)
-> Closure (Process a)
-> Process (BlockingQueue a)
acceptTask s@(BlockingQueue sz' runQueue taskQueue) from task' =
let currentSz = length runQueue
in case currentSz >= sz' of
True  -> do
return $ s { accepted = enqueue taskQueue (from, task') }
False -> do
proc <- unClosure task'
asyncHandle <- async proc
ref <- monitorAsync asyncHandle
let taskEntry = (ref, from, asyncHandle)
return s { active = (taskEntry:runQueue) }
```

在该函数中，当达到最大运行任务数时，任务会被添加到已接受队列中，否则任务会启动并使用 `async` 监视。监视器引用、调用者引用和异步句柄位于活动组件中。

需要一个处理闭包响应的函数。因此，我们必须执行以下操作：

1.  为监视器引用找到异步句柄。

2.  利用该句柄获取结果。

3.  将结果传输给客户端。

4.  从队列中取出下一个任务。

5.  继续前面的步骤。

上述机制可以概括为 `wait >>= respond >> bump-next-task >>= continue`。

为了将结果传输给客户端，我们需要使用 `ManagedProcess` 中的一个特殊 API，名为 `replyTo`，因为它会向客户端发送一条特定消息，并响应一个特定的 `call` 函数。

该函数的头部类似于前面的 `storeTask`，但返回类型是 `ProcessAction`。它不绑定到 `call` 或 `cast`，因为监视器信号是由节点控制器直接发送到目标邮箱的。在托管进程 API 中，这种方法被称为 info call，并且由于不期望响应，它作为 `ProcessAction` 返回，告诉服务器接下来要执行的步骤（即继续从邮箱读取）。

```
taskComplete :: forall a . Serializable a
             => BlockingQueue a
             -> ProcessMonitorNotification
             -> Process (ProcessAction (BlockingQueue a))
taskComplete s@(BlockingQueue _ runQ _)
             (ProcessMonitorNotification ref _ _) =
    let worker = findWorker ref runQ in
    case worker of
        Just t@(_, c, h) -> wait h >>= respond c >> bump s t >>= continue
        Nothing          -> continue s
  where
    respond :: CallRef (Either ExitReason a)
            -> AsyncResult a
            -> Process ()
    respond c (AsyncDone       r) = replyTo c ((Right r) :: (Either ExitReason a))
    respond c (AsyncFailed     d) = replyTo c ((Left (ExitOther $ show d))  :: (Either ExitReason a))
    respond c (AsyncLinkFailed d) = replyTo c ((Left (ExitOther $ show d))  :: (Either ExitReason a))
    respond _ _                   = die $ ExitOther "IllegalState"

    bump :: BlockingQueue a
         -> (MonitorRef, CallRef (Either ExitReason a), Async a)
         -> Process (BlockingQueue a)
    bump st@(BlockingQueue _ runQueue acc) worker =
        let runQ2 = deleteFromRunQueue worker runQueue
            accQ  = dequeue acc in
        case accQ of
            Nothing            -> return st { active = runQ2 }
            Just ((tr,tc), ts) -> acceptTask (st { accepted = ts, active = runQ2 }) tr tc

    findWorker :: MonitorRef
               -> [(MonitorRef, CallRef (Either ExitReason a), Async a)]
               -> Maybe (MonitorRef, CallRef (Either ExitReason a), Async a)
    findWorker key = find (\(ref,_,_) -> ref == key)

    deleteFromRunQueue :: (MonitorRef, CallRef (Either ExitReason a), Async a)
                       -> [(MonitorRef, CallRef (Either ExitReason a), Async a)]
                       -> [(MonitorRef, CallRef (Either ExitReason a), Async a)]
    deleteFromRunQueue c@(p, _, _) runQ = deleteBy (\_ (b, _, _) -> b == p) c runQ
```

`apiHandler`（源自 `ProcessDefinition`）包含调用和转换处理程序，其类型为 `Dispatcher s`，其中 `s` 是进程状态的类型。我们无法手动创建 `Dispatcher`，但在 `ManagedProcess.Server` 中存在一些函数，可以将与我们编写的函数类似的函数转换为正确的类型。

为了让编译器识别，需要在调用 `storeTask` 的位置添加类型签名。

```
handleCallFrom (\s f (p :: Closure (Process a)) -> storeTask s f p)
```

在此情况下，我们无需为 `taskComplete` 做此操作，因为不存在歧义类型。进程的定义变为：

```
defaultProcess {
apiHandlers = [
handleCallFrom (\s f (p :: Closure (Process a)) -> storeTask s f p)
, handleCall poolStatsRequest
]
, infoHandlers = [ handleInfo taskComplete ]
}
```

启动服务器需要一些工作。`ManagedProcess`提供了一些函数来辅助生成和运行中的进程。`serve`函数的参数是一个初始化 thunk，其类型是`InitHandler`，任务是生成初始状态并设置服务器的接收超时，然后调用之前的进程定义。

```
run :: forall a . (Serializable a)
=> Process (InitResult (BlockingQueue a))
-> Process ()
run init' = ManagedProcess.serve () (\() -> init') poolServer
where poolServer =
defaultProcess {
apiHandlers = [
handleCallFrom (\s f (p :: Closure (Process a)) -> storeTask s f p)
, handleCall poolStatsRequest
]
, infoHandlers = [ handleInfo taskComplete ]
} :: ProcessDefinition (BlockingQueue a)
pool :: forall a . Serializable a
=> SizeLimit
-> Process (InitResult (BlockingQueue a))
pool sz' = return $ InitOk (BlockingQueue sz' [] Seq.empty) Infinity
```

为了使任务支持远程调用，我们按如下步骤进行。

```
sampleTask :: (TimeInterval, String) -> Process String
sampleTask (t, s) = sleep t >> return s
$(remotable ['sampleTask])
```

要执行任务，我们这样做：

```
tsk <- return $ ($(mkClosure 'sampleTask) (seconds 2, "foobar"))
executeTask taskQueuePid tsk
```

当服务器在本地启动，或者启动本地/远程节点时，我们需要将`spawn`或`spawnLocal`与`start`结合起来。如果我们想增加一些安全性，可以使用非透明句柄与服务器通信。这样做的后果是，客户端可能会发送一个返回类型与服务器期望类型不同的`Closure`。在这种情况下，服务器将响应`unhandeldMessagePolicy`并崩溃。

当返回一个参数化类型的服务器句柄时，只有类型匹配的闭包才会被传递。因此，我们使用一个幻影类型将实际的`ProcessId`隐藏到新类型中。此外，还定义了`Resolvable`的实例，以便将句柄发送到托管进程调用。`Resolvable`会创建`Routable`的实例，而`Routable`正是调用所需的一切。

```
newtype TaskQueue a = TaskQueue { unQueue :: ProcessId }
instance Resolvable (TaskQueue a) where
resolve = return . unQueue
```

最后一步是编写一个`start`函数，该函数返回句柄并修改`executeTask`的头部，以使它们匹配。

```
start :: forall a . (Serializable a)
=> SizeLimit
-> Process (TaskQueue a)
start lim = spawnLocal (start $ pool lim) >>= return . TaskQueue
-- .......
executeTask :: (Serializable a)
=> TaskQueue a
-> Closure (Process a)
-> Process (Either ExitReason a)
executeTask sid t = call sid t
```

## 无阻塞匹配

在实践中，有时函数会一直运行，直到特定进程收到期望的消息。本节将展示如何避免这种情况。

### 意外消息

使用`UnhandledMessagePolicy`，进程可以处理意外消息，这是一个重要特性，因为在许多情况下，进程的邮箱可能会收到意外消息、与服务器期望类型不匹配的消息，或者不满足消息体某些条件的消息。

有一些方法可以确保某些类型的消息能到达进程，但只能通过使用监视器或其他管理系统，并且仅当节点控制器将消息投递到邮箱时。这些方法配合属于 Cloud Haskell 路由的会话类型使用，但在托管进程中会断开连接。

`Log`会在`SystemLog`中写入一条关于意外消息的信息性消息。在生产环境中，我们可以在`Drop`或`Terminate`策略之间进行选择。由于 Cloud Haskell 的特性，意外消息可能会到达，因此服务器必须要有处理它们的方法。收到意外消息时要小心，尤其是使用`Drop`策略时，因为除非通知客户端，否则服务器可能会拒绝消息，从而导致死锁。

### 隐藏实现细节

在现实生活中，客户端可以向托管进程发送消息，但如果进程的 ID 被隐藏，则可以避免这种情况。服务器应确保使用合适的客户端-服务器协议。因此，主要地，我们需要编译以确保客户端与服务器之间的通信是经典形式。让我们看看一个先前的服务器示例。

```
module MathServer
( -- 面向客户端的 API
MathServer()
, add
-- 启动/生成服务器进程
, launchMathServer
) where
import .... -- 省略
newtype MathServer = MathServer { mathServerPid :: ProcessId }
deriving (Typeable)
-- 其他类型/细节省略
add :: MathServer -> Double -> Double -> Process Double
add MathServer{..} = call mathServerPid . Add
launchMathServer :: Process MathServer
launchMathServer = launch >>= return . MathServer
where launch =
let server = statelessProcess {
apiHandlers = [ handleCall_ (\(Add x y) -> return (x + y)) ]
, unhandledMessagePolicy = Drop
}
in spawnLocal $ start () (statelessInit Infinity) server >> return ()
```

从前面的示例中，`ProcessId`通过使用另一种类型并使客户端代码利用`MathServer`处理程序来调用 API 函数而被隐藏。新的类型`MathServer`，围绕`ProcessId`构建，可以在需要时序列化并交付给远程客户端。即使我们改变了方法，也不能完全确定信息性消息不会到达邮箱，因为由于`distributed-process`中用于管理或追踪的 API，`ProcessId`并非 100% 被隐藏。同时，服务器应配置为接受作为信息性消息发送的监控信号。

上述方法（服务器作为原生`ProcessId`的替代方案）也很有用，因为它确保了客户端-服务器的兼容性。接下来，我们将使用`Registry`模块，它作为通用的键/值存储非常有用。每个`Registry`服务器都有特定类型的键和值。当我们不确定服务器要处理的类型是什么时，必须避免让客户端提供或获取注册表服务器的指令。如果我们使用幻象类型参数并存储用于与服务器通信的正确`ProcessId`，则可以避免此问题。

```
data Registry k v = Registry { registryPid :: ProcessId }
deriving (Typeable, Generic, Show, Eq)
instance (Keyable k, Serializable v) => Binary (Registry k v) where
```

要启动注册表，我们需要知道`k`和`v`的类型，但不一定需要它们的值。

# 进程间通信与类型安全

`Registry` 类型确保了类型安全，其核心函数定义如下：

```haskell
start :: forall k v. (Keyable k, Serializable v) => Process (Registry k v)
start = return . Registry

run :: Registry k v -> Process ()
run _ = MP.pserve () (const $ return $ InitOk initState Infinity) serverDefinition
-- 等等...
```

由于 `ProcessId` 被新类型封装，确保了服务器启动时使用的类型会被客户端考虑。在这些示例中，客户端被迫与服务器一起工作（不仅仅是使用协议），并且需要发送正确的类型，例如一个有效的句柄形式。

```haskell
addProperty :: (Keyable k, Serializable v)
            => Registry k v -> k -> v -> Process RegisterKeyReply
addProperty reg k v = ....
```

当我们强制用户通过非透明句柄与进程通信时，这是一件好事，因为只要可能，`ProcessId` 就会被隐藏，这样就不会向服务器发送意外消息。但有时需要 `ProcessId`，特别是用于监控、名称注册或其他直接使用 `ProcessId` 的方法，或者当发送信息性消息时。

在这种情况下，`Resolvable` 或 `Routable` 会有所帮助。使用 `Resolvable`，`ProcessId` 仅对需要它的组件可见，这由客户端代码处理。

```haskell
instance Resolvable (Registry k v) where
    resolve = return . Just . registryPid
```

此外，`Routable` 提供了一种在不了解实现细节的情况下发送消息的方法。默认情况下，每个 `Resolvable` 实例都包含一个 `Routable` 的实例，它运行得非常好。以下是 `Registry` 的显式实现。

```haskell
instance Routable (Registry k v) where
    sendTo       reg msg = send (registryPid reg) msg
    unsafeSendTo reg msg = unsafeSend (registryPid reg) msg
```

我们可以在没有 `ProcessId` 的情况下创建类型类，例如用于 `kill` 或 `link`。

```haskell
class Linkable a where
    -- | 与提供的对象创建链接。
    linkTo :: a -> Process ()

class Killable a where
    killProc :: a -> String -> Process ()
    exitProc :: (Serializable m) => a -> m -> Process ()
```

## 通道内的消息

使用 `Serializable` 是一个非常有用的特性，但在运行时正确解释类型是程序员的任务。同时，我们需要注意运行时开销。幸运的是，有发送和接收的替代变体，称为类型化通道。我们可以通过由 `SendPort a`（`Serializable`）和 `ReceivePort a`（不可 `Serializable`）在不同端抽象化提供的类型安全接口，与从邮箱分离的进程进行交互。

我们使用 `newChan :: Process (SendPort a, ReceivePort a)` 来创建通道，并使用 `sendChan :: SendPort a -> a -> Process()` 来发送消息。`ReceivePort` 在 `receiveChan` 中或与 `receive (Wait, Timeout)`（它调用 `matchChan` 函数并结合邮箱扫描和通道读取）一起使用。

类型化通道有两种不同的使用方式：作为服务器的输入，或作为 RPC 类型交互的回复通道。

## 回复通道

当在应用中使用 `call` 时，服务器有可能返回类型不符合预期的数据，从而导致死锁或超时。这种情况本可由程序员避免，因为他们同时编写服务器端和客户端代码，理应谨慎确保类型匹配。

回复通道的工作原理很简单：为回复创建一个新通道，并将包含输入消息的 `SendPort` 发送到服务器。随后，服务器应向该 `SendPort` 发送其对应的 `ReceivePort`。若没有这种对应关系，则不会产生回复，并且可能导致服务器崩溃。

相比进程间消息传递，类型化通道更适合客户端-服务器 RPC 调用。`call` API 基于 `Async` 实现。当因某种 `ExitReason` 导致 `AsyncFailed` 发生时，调用将失败。另一方面，如果使用 `callTimeout` 导致消息超时，且监听接收消息的机制失效，则客户端应通过 `flushPendingCalls` 处理意外的回复。当使用类型化通道进行回复时，上述问题可在 RPC 启动后得以避免。

当需要在阻塞后等待回复时，会使用两个阻塞操作；其中一个在失败时会返回 `ExitReason`。这是在 `call` 阻塞运行时正确的做法，即监测服务器是否出现退出信号，这可通过 `Primitive` 模块中的 `awaitResponse` 实现。

```haskell
syncSafeCallChan server msg = do
    rp <- callChan server msg
    awaitResponse server [ matchChan rp (return . Right) ]
```

这是对 `call`/`handleCall` 方案的显著改进，因为程序员能够确保始终存在匹配的类型。使用 `handleRcpChan` 函数比 `handleCall` 更具约束性。接下来，我们将展示回复通道的工作原理。

```haskell
-- 同一处理器的两个版本：一个用于调用，一个用于类型化（回复）通道
data State
data Input
data Output
-- 为简洁起见，省略 Typeable 和 Binary 实例

-- 客户端代码
callDemo :: ProcessId -> Process Output
callDemo server = call server Input

chanDemo :: ProcessId -> Process Output
chanDemo server = syncCallChan server Input

-- 服务器端代码（为简洁起见，省略进程定义）
callHandler :: Dispatcher State
callHandler = handleCall $ \state Input -> reply Output state

chanHandler :: Dispatcher State
chanHandler = handleRpcChan $ \state port Input -> replyChan port Output >> continue state
```

## 输入（控制）通道

对于管理进程服务器，控制通道是一个很好的选择，对 `call`、`cast` 和 `reply` 通道有积极的影响。它基于效率和安全性设计，服务器可以决定接收数据的优先级。

使用类型化通道是实现客户端-服务器通信的最佳方式，因为它们在内部使用 STM，从而提供另一种方式来定义具有高优先级的进程处理器，优先级由 `apiHandlers` 列表在其他发送者之前确定。通过该通道发送的消息将比其他消息具有更高的优先级。这种方法效率最高，当控制消息需要比普通数据更高的优先级时非常有用。

当类型化通道代表输入层面时，它需要以某种方式将 `SendPort` 传递给客户端。一种方法涉及 `send` 函数，该函数在收到请求时发送数据。更简单的做法是初始化一个处理器，包含所有必要的发送端口，并通过特定通道（`MVar` 或 `STM`）将这些数据返回给生成进程。由于 `SendPort` 是可序列化（`Serializable`）的，因此很容易转发它们。

由于类型化通道是单向的，当它们用于向服务器发送数据时，没有直接的 API 支持来处理 RPC 调用。我们只需这样做：在请求/数据中对回复通道进行编码，这样服务器就能知道回复到哪里以及回复什么类型。

接下来，我们通过一个使用 `chanServe` API 的单一控制通道示例进行说明。这种方法避免了将控制通道发送回初始进程的繁琐细节。我们将使用 `Mailbox` 模块，因为它提供了一个“发后即忘”的控制通道，以及一个不透明的服务器句柄。

# 邮箱与控制通道示例

## 基础邮箱结构

```haskell
-- 我们的句柄相当简单
data Mailbox = Mailbox { pid   :: !ProcessId
                       , cchan :: !(ControlPort ControlMessage)
                       } deriving (Typeable, Generic, Eq)
instance Binary Mailbox where
instance Linkable Mailbox where
linkTo = link . pid
instance Resolvable Mailbox where
resolve = return . Just . pid
-- 省略大量细节....
```

## 启动邮箱函数

启动邮箱涉及生成和传回进程 ID，此外，我们还需要获取控制通道的控制端口！

```haskell
-- 启动邮箱涉及生成和传回进程 ID，
-- 此外，我们还需要获取控制通道的控制端口！
doStartMailbox :: Maybe SupervisorPid
               -> ProcessId
               -> BufferType
               -> Limit
               -> Process Mailbox
doStartMailbox mSp p b l = do
  bchan <- newBroadcastTChanIO
  controlChan <- newControlChannel
  liftIO $ atomically $ writeTChan bchan controlChan
  pid <- spawn p $ runMailbox bchan p b l
  cc <- newControlPort controlChan
  return $ Mailbox pid cc
```

## 邮箱运行函数

```haskell
runMailbox :: TChan (ControlPort ControlMessage)
           -> ProcessId
           -> BufferType
           -> Limit
           -> Process ()
runMailbox tc pid buffT maxSz = do
  link pid
  tc' <- atomically $ dupTChan tc
  init <- mboxInit tc' (pid, buffT, maxSz)
  processDefinition pid tc cc = do
    liftIO $ atomically $ writeTChan tc $ channelControlPort cc
    return $ defaultProcess { apiHandlers = [
                              handleControlChan     cc handleControlMessages
                             , Restricted.handleCall handleGetStats
                             ]
                           , infoHandlers = [ handleInfo handlePost
                                            , handleRaw  handleRawInputs ]
                           , unhandledMessagePolicy = DeadLetter pid
                           } :: Process (ProcessDefinition State)
```

目前我们不会讨论邮箱的初始化，因为它有些复杂。上述代码中重要的是 `chanServe` 的使用方式以及 `ProcessDefinition` 初始化中的 thunk 需求。在代码中，控制端口通过 thunk 传递给 `chanServe`、生成进程以及 `init` 函数，由此我们可以看到在初始化时，广播 `TChan` 是如何被用来共享某些结构的。

## 多类型控制通道示例

接下来，我们展示另一个包含多个类型化控制通道的示例。它演示了如何显式创建控制通道，如何为每个通道获取 `ControlPort`（一种将其发送回生成服务器进程的方法），以及如何在客户端代码中将它们与类型化回复通道一起使用。由于 `chanServe` 仅适用于单个控制通道，此处未使用它，而是采用了 `recvLoop`。代码的主要部分已高亮显示。

```haskell
type NumRequests = Int
data EchoServer = EchoServer { echoRequests :: ControlPort String
                             , statRequests :: ControlPort NumRequests
                             , serverPid    :: ProcessId
                             }
deriving (Typeable, Generic)
instance Binary EchoServer where
instance NFData EchoServer where
instance Resolvable EchoServer where
resolve = return . Just . serverPid
instance Linkable EchoServer where
linkTo = link . serverPid
-- 服务器接收一个字符串并原样返回
data EchoRequest = EchoReq !String !(SendPort String)
deriving (Typeable, Generic)
instance Binary EchoRequest where
instance NFData EchoRequest where
data StatsRequest = StatsReq !(SendPort Int)
deriving (Typeable, Generic)
instance Binary StatsRequest where
instance NFData StatsRequest where
-- 客户端代码
echo :: EchoServer -> String -> Process String
echo h s = do
  (sp, rp) <- newChan
  send (echoRequests h) (EchoReq s sp)
  receiveChan rp
stats :: EchoServer -> Process NumRequests
stats h = do
  (sp, rp) <- newChan
  send (statRequests h) (StatsReq sp)
  receiveChan rp
runEchoServer :: ControlChannel EchoRequest
              -> ProcessDefinition EchoRequest
runEchoServer portsChan = do
  echoChan  <- newControlChannel
  statChan <- newControlChannel
  pid <- spawnLocal $ echoServerDefinition echoChan statChan
  return $ EchoServer {
             echoRequests = channelControlPort echoChan
           , statRequests = channelControlPort statChan
           , serverPid    = pid
           }
echoServerDefinition :: ControlChannel EchoRequest
                     -> ControlChannel StatsRequest
                     -> Process ()
echoServerDefinition echoChan statChan =
  defaultProcess {
    apiHandlers = [ handleControlChan echoChan handleEcho
                  , handleControlChan statChan handleStats
                  ]
  }
handleEcho :: NumRequests -> EchoRequest -> Process (ProcessAction State)
handleEcho count (EchoReq req replyTo) = do
  replyChan replyTo req  -- 原样返回该字符串
  continue $ count + 1
handleStats :: NumRequests -> StatsRequest -> Process (ProcessAction State)
handleStats count (StatsReq replyTo) = do
  replyChan replyTo count
  continue count
```

上述代码是一个教学示例。客户端使用 `ControlPort`，而不是 `ControlChannel`；服务器则通过请求数据中提供的发送端口来回复客户端。

## 总结

在本章中，你看到了消息匹配的多种方式。

- `match :: forall a b. Serializable a => (a -> Process b) -> Match b`：与任何符合右侧类型的消息进行匹配。
- `matchIf :: forall a b. Serializable a => (a -> Bool) -> (a -> Process b) -> Match b`：与任何符合右侧类型且满足谓词条件的消息进行匹配。
- `matchUnknown :: Process b -> Match b`：从队列中移除所有消息。
- `matchAny :: forall b. (Message -> Process b) -> Match b`：与任意消息进行匹配。它会消除进程邮箱中第一个可用的消息。
- `matchAnyIf :: forall a b. Serializable a => (a -> Bool) -> (Message -> Process b) -> Match b`：与任意消息进行匹配。如果消息满足给定条件，则将其从邮箱中移除。

此外，你还了解了 Cloud Haskell 中进程和消息的工作方式、如何处理意外消息，以及通道如何进行通信。