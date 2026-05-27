# 事务性内存案例分析

安全性与编程简易性是事务性内存的两个优势。如果事务使用得当，并行代码中几乎不可能出现问题（例如死锁）。程序员主要需要分配事务（以及可能的一些事务变量）。无需识别锁或其正确顺序来防止死锁或其他问题。如何正确使用事务？所有共享数据通过事务变量传递给线程。事务性数据只能通过事务访问；并且在事务中，不能有可回滚的操作。

本章解释什么是事务性内存，以及它在 Haskell 中如何工作。

## 事务

事务由一组分组活动组成，这些活动对外部观察者而言并非单独可见。外部观察者看到的是组合活动的结果。数据库事务具有多个特性：原子性、一致性、隔离性和持久性——即 ACID 特性。

-   **原子性**意味着构成事务的所有操作必须成功完成；但如果某个操作失败，则事务未成功完成。当事务成功时，则提交；否则，中止。
-   **一致性**取决于应用程序，但通常，它代表数据状态的一种选择。这意味着事务会创建数据的新状态；但如果发生故障，数据将恢复到事务之前的状态。
-   **隔离性**意味着事务独立运行。即使它们并行执行，也不会相互交互。
-   **持久性**意味着一旦事务成功完成并提交，结果就不可逆，并可供后续事务使用。

### 引入事务性内存

事务似乎是编程语言的一种好技术。它确保了其他进程所使用信息的一致性。

基本概念易于理解。在基于并发或并行的系统中，读写操作通过应用事务特性所提供的抽象得到适当协调。如今，程序员使用锁或互斥锁等基本技术来协调读写操作，以避免并发线程之间的交互。

由于其特性，事务可以用于并发编程，使得程序能够将任务封装在一个事务中。原子性确保了成功执行；然后提交结果，或者如果发生故障则中止任务。隔离性确保无论事务是单独执行还是存在并发事务，其结果始终相同。

对于事务内存，原子性变为失败原子性，以确保一致性。例如，如果事务未成功完成，则某些信息片段可能保持不确定状态，并影响其他事务。为了控制并发，需要有一种实现失败原子性的技术，以便在发生故障时可以将数据恢复到之前的状态。

### 软件事务性内存

读取日志和写入日志为软件事务性内存（STM）系统提供了冲突检测和解决所需的信息。读取日志具有版本号，该版本号为线程提供有用信息（因为当对象更新时，其版本号会增加）。线程会检查是否有并发线程更改了它正在用于读取的对象。如果发生冲突，线程将使用撤销日志来取消事务。

有许多特性可以区分不同的 STM 系统。这通常基于系统的用途。以下是几个示例。

-   **低顺序开销。** 在这类系统中，事务指令会尽可能快地运行。
-   **良好的可伸缩性。** 利用事务的并行工作量可以在增加处理器时提升执行效率。这在云计算系统中非常有用。
-   **强进展保证。** 例如，避免了阻塞。另一个准则是 STM 系统提供的编程语义。

对事务性内存系统的评估会受到多处理器系统工作方式的影响。从计算角度来看，选择成本更高的方法会导致较低的同步或缓存移动。硬件差异可能会影响 STM 系统的能力；例如，STM 系统的内存模型与传统内存存取模型之间的差异。

## Haskell 中的软件事务性内存

STM 提供复合原子事务，允许你将读取和写入操作或其他类型的内存操作组合成一个原子操作。如你所见，事务可能会中止或重试。

STM 事务位于 `STM` 单子中。

```
data STM a
instance Monad STM
```

事务通过一个名为 `atomically` 的特殊函数来执行，本章稍后会介绍该函数。

```
atomically :: STM a -> IO a
```

一个非常重要且有用的原语由 `retry` 函数代表，它会取消当前事务，并在此过程中，如果不同线程中的事务修改了任何依赖项，则重新加载该事务。

```
retry :: STM a
```

STM 包提供了基本的事务变量，但其他包也提供了一些更复杂的结构。以下是 `stm:Control.Concurrent.STM` 中的一些结构。

-   `TVar`：一种被共享的内存局部化表示；对应于 `IORef`，但其类型是事务性的。
-   `TMVar`：一种可变的变体，对应于 `IORef`。
-   `TChan`：对应于基础库中 `Chan` 的通道。
-   `TQueue`：高速通道，但不支持通道复制。
-   `TBQueue`：有限且不可复制的通道。
-   `TArray`：来自 `array` 包的相应事务数组。

`stm-containers` 和 `stm-chans` 包也提供了事务结构。

随着技术日益复杂、处理器核心增多、软件产品越来越精细，对事务内存的需求也在增长。软件事务内存主要代表了一种同步共享内存并避免死锁的行为。

GHC 是最优秀的编译器之一。它为 STM 系统提供了非常好的支持。为了使用 STM，Haskell 利用了单子。

以下是一些实现典型并发编程模型的简单示例。

```
module STM where
import Random
import Control.Monad
import Control.Concurrent
import Control.Concurrent.STM
```

第一个示例实现了信号量（也称为锁）。在代码片段中，我们使用传统的 `obtain` 和 `release` 来获取和释放信号量。

```
type Semaphore = TVar Bool
newSem :: Bool -> IO Semaphore
newSem available = newTVarIO available
obtain :: Semaphore -> STM ()
obtain sem = do b <- readTVar sem
                if b then writeTVar sem False
                     else retry
release :: Semaphore -> STM ()
release sem = writeTVar sem True
```

GHC 实现 STM 的强大特性之一是 `retry` 组合子，因为它处理条件同步。当某个状态未满足时，会调用 `retry`。在适当的时刻，运行时系统会唤醒该进程。

接下来是一个无限缓冲区的示例，进程可以向其中添加或检索信息。在下面的代码中，我们不关注效率，而是关注实现的清晰性。

```
type Buffer a = TVar [a]
newBuffer :: IO (Buffer a)
newBuffer = newTVarIO []
put :: Buffer a -> a -> STM ()
put buffer item = do ls <- readTVar buffer
                     writeTVar buffer (ls ++ [item])
get :: Buffer a -> STM a
get buffer = do ls <- readTVar buffer
                case ls of
                  [] -> retry
                  (item:rest) -> do writeTVar buffer rest
                                    return item
```

在前面的示例中，主要操作是写入。当只有一个进程向缓冲区写入时，它可以被任意次数地读取。如果有多个进程，则某一时刻只有一个进程能够访问缓冲区，因为信号量实现提供了互斥。请求的第一个进程将首先得到服务。

一个简单但重要的模式是资源分配。在下面的例子中，我们使用资源分配的一种宽松变体，其中使用一个计数器来跟踪可用资源的数量。当某个进程请求一定数量的资源，而该数量不可用时，该进程将被阻塞。

```
type Resource = TVar Int
acquire :: Resource -> Int -> STM ()
acquire res nr = do n <- readTVar res
                    if n >= nr then writeTVar res (n - nr)
                               else retry
release :: Resource -> Int -> STM ()
release res nr = do n <- readTVar res
                    writeTVar res (n + nr)
```

下一个示例是哲学家就餐问题，它是并发编程中的一个代表性难题，也是使用 STM 的一个好例子。为了检查模拟是否正确运行，我们需要显示哲学家们在做什么。为此，我们需要注意如何在标准输出上打印输出，因为 Haskell 中经典的 I/O 原语是线程不安全的。我们有一个缓冲区供进程写入，还有一个线程从缓冲区读取并打印输出。这很有用，因为只有一个进程输出结果，所以不会出现意外输出。筷子如前所述，被实现为二元信号量。

# 模拟哲学家就餐问题

```
simulation n = do forks <- mapM (\_ -> newSem True) [1..n]
                  outputBuffer <- newBuffer
                  for [0..n-1] (\i -> forkIO (philosopher i outputBuffer
                                       (forks!!i)
                                       (forks!!((i+1) mod n))))
                  output outputBuffer
output buffer =
  do str <- atomically $ get buffer
     putStrLn str
     output buffer
for = flip mapM_
```

在第一行代码中，系统为模拟做好了准备，这样 `simulation` 就是一个只有一个参数的函数，即哲学家的数量。下一步是创建相应数量的筷子和缓冲区，然后生成接收其对应筷子的哲学家进程。最后一步，主线程进入一个循环，从缓冲区读取输出，然后显示读取到的消息。

```
philosopher :: Int -> Buffer String -> Semaphore -> Semaphore -> IO ()
philosopher n out fork1 fork2 =
  do atomically $ put out ("Philosopher " ++ show n ++ " is thinking.")
     randomDelay
     atomically $ do
       p fork1
       p fork2
     atomically $ put out ("Philosopher " ++ show n ++ " is eating.")
     randomDelay
     atomically $ do
       v fork1
       v fork2
     philosopher n out fork1 fork2
randomDelay = do r <- randomRIO (100000,500000)
                 threadDelay r
```

如你所见，上面的代码非常简单，但其优势在于能够顺序创建事务，然后原子地执行它们。让我们观察一下，哲学家进程在 `IO` 单子中运行，并在同步时访问事务内存。这是事务内存使用的一个经典例子。

当一位哲学家挨饿时，会发生 `randomDelay`，它会在特定时间调用 `threadDelay`。

### 银行账户示例

以下是用于转账金额的函数。

```
sendAmount :: Account -> Account -> Int -> IO ()
-- 将 'amount' 从账户 'from' 发送至账户 'to'
sendAmount fromAccount toAccount moneyAmount
= atomically (do deposit toAccount moneyAmount
withdrawAmount fromAccount moneyAmount)
```

内部的 `do` 代码块相当简单：调用 `deposit` 将金额存入存储库，调用 `withdrawAmount` 提取金额。我们将在本章后续部分实现这些函数。首先，让我们观察 `atomically` 函数。其参数是一个原子化执行的动作。因此，事务有两个重要特性需要观察：

*   **原子性（Atomicity）**。原子事务的影响对其他线程是同时可见的。在我们的示例中，这意味着其他线程无法观察到金额已被存入但尚未被提取的状态。

*   **隔离性（Isolation）**。当原子事务执行时，该动作不会受到其他线程的影响。

让我们设想一个原子性的基本运行模型：它只使用一个全局锁。`atomically` 操作获取锁，执行动作，然后释放锁。这种用法保证了两个原子片段不会同时执行，从而确保了原子性。

这个模型听起来很简单，但它仍然有缺点。首先，隔离性无法得到保证，因为没有条件阻止线程直接写入同一个 `IORef`（即，在 `atomically` 外部，未持有全局锁的情况下）；而某个线程正原子片段内（持有全局锁时）访问一个 `IORef`。另一个缺点是性能低下，因为每个原子序列都将被串行化，尽管干扰是不可能的。这个问题稍后会讨论。现在，让我们回顾一下 `atomically` 函数。

```
atomically :: STM a -> IO a
```

正如你所见，`atomically` 函数的参数是一个类型为 `STM a` 的动作。一个 `STM` 动作在副作用方面与 `IO` 动作类似，但 `STM` 动作的副作用要小得多。`STM` 动作中最重要的操作是读写事务变量，其类型为 `TVar a`；类似于 `IORef`，它可以在 `IO` 动作中被读取或写入。

```
readTVar  :: TVar a -> STM a
writeTVar :: TVar a -> a -> STM ()
```

与 `IO` 动作一样，`STM` 动作可以使用相同的 `do` 表示法构成，因为它为每种类型都实现了对应功能。以下代码展示了 `withdraw` 函数。

```
type Account = TVar Int
withdrawAmount :: Account -> Int -> STM ()
withdrawAmount account amount = do
bal <- readTVar account
writeTVar account (bal - amount)
```

`Account` 类型有一个变量，其类型为 `Int`，用于表示存储库余额。`withdrawAmount` 函数从账户总余额中减去所需金额，该操作被实现为一个 `STM` 动作。

以下是完整的 `sendAmount` 函数。

```
depositAccount :: Account -> Int -> STM ()
depositAcoount account amount = withdraw account (- amount)
import System.IO
import Control.Concurrent.STM
type Account = TVar Int
withdrawAmount :: Account -> Int -> STM ()
withdrawAmount account amount = do
bal  Int -> STM ()
depositAccount account amount = withdrawAmount account (- amount)
sendAmount :: Account -> Account -> Int -> IO ()
-- 将 'amount' 从账户 'from' 转账至账户 'to'
sendAmount fromAccount toAccount moneyAmount
= atomically (do depositAccount toAccount moneyAmount
withdrawAmount fromAccount moneyAmount)
displayAccount :: Account -> IO Int
displayAccount account = atomically (readTVar account)
main = do
fromAccount <- atomically (newTVar 200)
toAccount <- atomically (newTVar 100)
sendAmount fromAccount toAccount 50
v1 <- displayAccount fromAccount
v2 <- displayAccount toAccount
putStrLn $ (show v1) ++ ", " ++ (show v2)
```

`newTVar` 代表两个账户：发送方和收款方。

请注意，`sendAmount` 函数执行了四次读写操作：对发送方账户的读写，以及对收款方账户的读写。这些读写操作以原子方式运行，并满足本章开头描述的要求。

在 `TVar` 事务外部的读写操作被类型系统阻止。让我们尝试以下操作。

### 类型错误：在`IO`中执行`STM`操作

```haskell
wrong :: Account -> IO ()
wrong account = do
    hPutStr stdout "Withdrawing..."
    withdrawAmount account 10
```
这个程序无法编译：
```haskell
import System.IO
import Control.Concurrent.STM

type Account = TVar Int

withdrawAmount :: Account -> Int -> STM ()
withdrawAmount account moneyAmount = do
    bal <- readTVar account
    writeTVar account (bal - moneyAmount)

wrong :: Account -> IO ()
wrong account = do
    hPutStr stdout "Withdrawing..."
    withdrawAmount account 10

main :: IO ()
main = do
    account <- atomically (newTVar 200)
    wrong account
    hPutStr stdout "\nDone!\n"
```

程序会被取消，因为 `hPutStr` 和 `withdrawAmount` 动作的类型不同，分别是 `IO` 和 `STM`，因此它们不能放在同一个 `do` 代码块中。

以下是错误信息。

```
Couldn't match type ‘STM’ with ‘IO’
      Expected type: IO ()
        Actual type: STM ()
```

如果我们把 `withdrawAmount` 动作作为 `atomically` 函数的参数，那么它就能正常运行。

```haskell
right :: Account -> IO ()
right account = do
    hPutStr stdout "Withdrawing..."
    atomically (withdrawAmount account 10)
```

该程序可以被编译并按如下方式执行。

```haskell
import System.IO
import Control.Concurrent.STM

type Account = TVar Int

withdrawAmount :: Account -> Int -> STM ()
withdrawAmount account moneyAmount = do
    bal <- readTVar account
    writeTVar account (bal - moneyAmount)

right :: Account -> IO ()
right account = do
    hPutStr stdout "Withdrawing..."
    atomically (withdrawAmount account 10)

main :: IO ()
main = do
    account <- atomically (newTVar 200)
    right account
    hPutStr stdout "\nDone!\n"
```

### [事务性](https://www.schoolofhaskell.com/school/advanced-haskell/beautiful-concurrency/3-software-transactional-memory#3-3-implementing-transactional-memory)内存版本

对于`STM`的使用而言，隔离性和原子性应该已经足够。但保持一个模型的清晰实现以理解每一步也同样重要。`STM`的优势之一在于其拥有清晰且易于使用的接口，并且可以通过不同方式实现。

一种名为乐观执行的实现示例源于数据库领域。每当发生`atomically` `act`操作时，会为许多本地事务分配一个空线程；之后，在`act`操作期间不会获取锁。每当`act`运行时，都会有一个日志，其中`writeTVar`会将`TVar`的地址写入该日志，而不是`TVar`的值。`writeTVar`每次被调用时都会执行写入操作。类似地，当调用`readTVar`时，会在日志中搜索与`TVar`对应的地址（仅当之前调用过`writeTVar`时生效）。如果日志中没有`TVar`地址值，则会读取`TVar`值，并将其保存到日志中。当然，与此同时，可能还有更多线程在读写值和`TVar`地址。

当`act`执行时，会对日志进行验证，如果结果成功，则提交该日志。为了验证日志，需要验证日志中每条`TVar`的记录，确保日志中的值与实际的`TVar`值相匹配。如果匹配成功，则验证通过，然后在提交阶段，将日志中写入的每条记录都写入真实的`TVars`中。

上述步骤相互依赖，因此实现不允许中断，也不会使用锁或指令（例如进行比较然后交换）。所有这些措施都是为了确保验证和提交通程不会被其他线程看到。这些步骤属于实现的一部分；程序员对此并不知情。

前面我们介绍了一个成功的情况。然而，当失败时，事务对内存的视图就是错误的。因此，事务会被中止，日志会重新初始化，`act`会再次执行；这个过程称为重新执行。之所以能做到这一点，是因为写入操作尚未注册到内存中。非常重要的是，`act`应仅包含读写操作，以免影响其他线程。让我们来看下面这段代码。

```haskell
atomically (do x <- readTVar xv
               y <- readTVar yv
               if x > y then launchRockets
                        else return () )
```

`launchRockets :: IO ()` 会对其他线程产生副作用。由于原子块执行时不会获取锁，因此当并发线程改变了`xv`和`yv`的值时，就会产生不一致的内存视图。如果发生这种情况，那么运行`launchMissiles`就有问题；之后会发现在验证阶段失败，事务应该重新运行。但在 Haskell 中，我们拥有类型系统，它阻止在`STM`操作中执行`IO`操作；因此，上述代码会被类型检查器拒绝。这正是`IO`和`STM`操作区分带来的另一个好处。

```haskell
import System.IO
import Control.Concurrent.STM

launchRockets :: IO ()
launchRockets = hPutStr stdout "Zzzing!"

main :: IO ()
main = do
    xv <- atomically $ newTVar 1
    yv <- atomically $ newTVar 2
    atomically (do x <- readTVar xv
                   y <- readTVar yv
                   if x > y then launchRockets
                            else return () )
```

### [阻塞与选择](https://www.schoolofhaskell.com/school/advanced-haskell/beautiful-concurrency/3-software-transactional-memory#3-4-blocking-and-choice)

`atomic`块（或片段）并不适合协调并发程序，因为它们忽略了两个重要特性：`阻塞`与`选择`。在本节中，你将看到如何构建一个基础的 `STM` 接口，从而以模块化的方式将阻塞和选择纳入其中。

试想用户试图提取超过账户余额的金额时会发生什么——此时线程应阻止该操作。这类情况在并发编程中很常见。其他例子包括：线程尝试从空缓冲区读取数据，或等待某个事件发生。在这些情况下，线程应当阻塞。要在 `STM` 中实现这一点，我们只需添加 `retry` 函数，其类型如下：

```haskell
retry :: STM a
```

以下是一个改进版的 `withdraw` 函数，当所需金额超过可用余额时，它会中止操作：

```haskell
limitWithdrawAmount :: Account -> Int -> STM ()
limitWithdrawAmount account moneyAmount = do
    bal <- readTVar account
    if moneyAmount > 0 && moneyAmount > bal
        then retry
        else writeTVar account (bal - moneyAmount)
```

```haskell
import System.IO
import Control.Concurrent.STM
import Control.Concurrent

type Account = TVar Int

limitWithdrawAmount :: Account -> Int -> STM ()
limitWithdrawAmount account moneyAmount = do
    bal <- readTVar account
    if moneyAmount > 0 && moneyAmount > bal
        then retry
        else writeTVar account (bal - moneyAmount)

delayDepo :: Account -> Int -> IO ()
delayDepo account moneyAmount = do
    hPutStr stdout "等待存款...\n"
    threadDelay 3000000
    hPutStr stdout "好的！现在开始存款！\n"
    atomically ( do bal <- readTVar account
                    writeTVar account (bal + moneyAmount) )

main :: IO ()
main = do
    account <- atomically (newTVar 100)
    forkIO (delayDepo account 1)
    hPutStr stdout "正在取款...\n"
    atomically (limitWithdrawAmount account 101)
    hPutStr stdout "成功！\n"
```

上述代码启动了一个调用 `delayDeposit` 的线程；该函数会等待 3 秒后再执行存款。与此同时，`limitWithdrawAmount` 函数因可用余额不足而中止；当另一个线程成功完成存款后，`limitWithdrawAmount` 才能成功执行。

`retry` 函数非常简洁：当执行 `retry` 操作时，当前事务会被放弃，并在未来某个时刻重新载入。从理论上看，正确做法是立即重试该事务，但这并不高效——因为可用余额可能仍是原值，导致事务重复重试。更高效的方式是暂停线程，直到有其他线程向该账户写入数据。这引出一个问题：实现机制能否等待该账户？答案是肯定的。因为事务通过 `retry` 函数读取账户时，该行为会被记录在事务日志中。

`limitWithdrawAmount` 条件遵循一个通用模式：它检查某个布尔表达式是否满足。若不满足，则触发 `retry`。我们将这一逻辑抽象成以下 `check` 函数：

```
checkAcc :: Bool -> STM ()
checkAcc True = return ()
checkAcc False = retry
```

以下是 `limitWithdrawAmount` 的另一个版本：

```
limitWithdrawAmount :: Account -> Int -> STM ()
limitWithdrawAmount account moneyAmount = do
bal <- readTVar account
checkAcc (moneyAmount <= 0 || moneyAmount <= bal)
writeTVar account (bal - moneyAmount)
```

以下是添加了 `check` 函数的完整代码：

```
import System.IO
import Control.Concurrent.STM
import Control.Concurrent
type Account = TVar Int
limitWithdrawAmount :: Account -> Int -> STM ()
limitWithdrawAmount account moneyAmount = do
bal <- readTVar account
checkAcc (moneyAmount <= 0 || moneyAmount <= bal)
writeTVar account (bal - moneyAmount)
delayDepo account moneyAmount = do
threadDelay 3000000
hPutStr stdout "正在存款...\n"
atomically ( do bal <- readTVar account
writeTVar account (bal + moneyAmount) )
main = do
account <- atomically (newTVar 100)
forkIO (delayDepo account 1)
hPutStr stdout "正在取款...\n"
atomically (limitWithdrawAmount account 101)
hPutStr stdout "哦，总算好了！\n"
```

现在，让用户拥有选择权：如果初始账户余额不足，用户可以选择从另一个账户提取相应金额。

为此，我们需要具备在第一个操作重试时选择替代方案的能力。为支持选择，Haskell 的 `STM` 提供了一个名为 `orElse` 的原语，其类型如下：

```
orElse :: STM a -> STM a -> STM a
```

与 `atomically` 类似，`orElse` 将多个操作作为参数，并将它们粘合在一起组成一个更大的操作。其语义如下：操作 `(orElse a1 a2)` 首先执行 `a1`；如果 `a1` 重试（即调用了 `retry`），则转而执行 `a2`；如果 `a2` 也重试，则整个操作重试。通过以下示例可以更直观地理解 `orElse` 的用法：

```
limitWithdrawAmount2 :: Account -> Account -> Int -> STM ()
-- (limitedWithdrawAmount2 acc1 acc2 amt) 从 acc1 中提取 amt，
-- 如果 acc1 有足够的钱，否则从 acc2 中提取。
-- 如果两个账户余额都不足，则重试。
limitWithdrawAmount2 account1 account2 amount
= orElse (limitWithdrawAmount account1 amount) (limitWithdrawAmount account2 amount)
```

```
import System.IO
import Control.Concurrent.STM
import Control.Concurrent
type Account = TVar Int
limitWithdrawAmount :: Account -> Int -> STM ()
limitWithdrawAmount account moneyAmount = do
bal <- readTVar account
checkAcc (moneyAmount <= 0 || moneyAmount <= bal)
writeTVar account (bal - moneyAmount)
limitWithdrawAmount2 :: Account -> Account -> Int -> STM ()
-- (limitedWithdrawAmount2 acc1 acc2 amt) 从 acc1 中提取 amt，
-- 如果 acc1 有足够的钱，否则从 acc2 中提取。
-- 如果两个账户余额都不足，则重试。
limitWithdrawAccount2 account1 account2 amount
= orElse (limitWithdrawAccount account1 amount) (limitWithdrawAccount account2 amount)
delayDepo name account moneyAmount = do
threadDelay 3000000
hPutStr stdout ("正在向 " ++ name ++ " 存入 $" ++ show moneyAmount ++ "\n")
atomically ( do bal <- readTVar account
writeTVar account (bal + moneyAmount) )
main = do
account1 <- atomically (newTVar 100)
account2 <- atomically (newTVar 100)
displayAccount "左口袋" account1
displayAccount "右口袋" account2
forkIO (delayDepo "右口袋" account2 1)
hPutStr stdout "正在从任意口袋提取 $101...\n"
atomically (limitWithdrawAmount2 account1 account2 101)
hPutStr stdout "成功！\n"
displayAccount "左口袋" account1
displayAccount "右口袋" account2
```

我们使用 `showAcc` 辅助函数在取款前后显示账户余额。这里有两个账户 `account1` 和 `account2`，初始余额均不足以让 `limitWithdrawAmount2` 立即成功。但当后台线程向 `account2` 存入 $1 后，该调用便得以成功执行。

由于 `orElse` 的返回结果本身就是一个 `STM` 操作，因此你可以将其传递给另一个 `orElse` 调用，从而在任意数量的备选方案中进行选择。

## 总结

本章讨论了软件事务内存（`STM`）在 Haskell 中的工作原理，并介绍了可用的最重要操作。