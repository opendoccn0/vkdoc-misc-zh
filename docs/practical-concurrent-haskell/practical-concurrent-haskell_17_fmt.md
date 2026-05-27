# 11. 并发设计模式

本章我们将重点介绍大数据应用中可能出现的常见问题。解决这些问题的最佳方案之一就是使用设计模式。函数式编程领域在此方向持续有研究成果涌现，包括尝试将面向对象设计模式函数式化的探索。`Haskell` 是一种非常适合处理大数据的编程语言，但某些模式仅在面向对象编程语言中有实现。不过，这并不妨碍同时使用 `Haskell` 和设计模式，因为正如本章你将看到的，它们可以轻松实现互操作。一本优秀的设计模式参考书是《设计模式：可复用面向对象软件的基础》，作者为[埃里希·伽马](https://en.wikipedia.org/wiki/Erich_Gamma#Erich%20Gamma)、理查德·赫尔姆、[拉尔夫·约翰逊](https://en.wikipedia.org/wiki/Ralph_Johnson_%28computer_scientist%29#Ralph%20Johnson%20(computer_scientist)) 和 [约翰·弗利西德斯](https://en.wikipedia.org/wiki/John_Vlissides#John%20Vlissides)（合称“四人帮”）（Addison-Wesley 出版社，1994 年）。

描述模式最简单的方法，是为某个典型问题提供一个经过验证的解决方案，该方案以一致的格式独立归档，并作为更大集合的一部分。如今，模式已被视为日常生活中的基本组成部分。即使没有意识到，我们实际上每天都在运用设计模式来解决基本问题。

设计模式之所以非常有用，是因为它们能够：

-   解决常见的设计问题。
-   基于标准并采用直观格式创建方案。
-   被众多 IT 专业人员用于设计应用程序。
-   确保系统的一致性。
-   作为设计标准的基础。
-   在特定情况下进行调整。
-   在同一应用程序中与其他设计模式协同使用。

此外，由于解决方案经过测试且性能得到验证，其可靠的应用往往会切实提升框架设计的质量。

尽管设计模式提供了经过验证的解决方案，但这并不能保证设计问题总能得到解决。使用设计模式有许多考量因素，包括实现平台施加的限制、专业技术人员的能力、不断变化的业务需求等。这些方面都会影响模式被有效利用的程度。

模式语言是一组相关模式的集合，它们共同构建可在一个或多个示例应用中使用的模块，每个后续模式都在前一个模式的基础上进行扩展。“模式语言”这一概念源于建筑工程领域，最初表述为“模式序列”。

大数据设计模式是一种开放式的、主流的模式语言。不同模式的关联程度可能各有不同，但它们的目标足够通用且共享，并且可以探索无穷无尽的模式序列。本章提供了在 `Haskell`、`Java` 和 `C++` 中实现模式的示例。`Java` 或 `C++` 代码可以轻松集成到 `Haskell` 中。这种将用其他编程语言编写的代码集成到开发应用程序所用的基础编程语言中的机制，称为外部函数接口（FFI）。

`Java` 代码可以通过 `inline-java` 包进行集成。以下是一小段代码，用于在消息对话框控件中显示“Hello World!”信息。如需完整教程，请访问 [`https://github.com/tweag/inline-java/`](https://github.com/tweag/inline-java/)。

```haskell
{-# LANGUAGE DataKinds #-}
{-# LANGUAGE QuasiQuotes #-}
{-# LANGUAGE ScopedTypeVariables #-}
module Main where
import Data.Int
import Language.Java
import Language.Java.Inline
main :: IO Int32
main = withJVM [] $ do
message <- reflect "Hello World!"
[java| { javax.swing.JOptionPane.showMessageDialog(null, $message);
return 0; } |]
```

`CPlusPlus` 库用于在 `Haskell` 中集成 `C++`。如需详细说明，请访问 [`https://wiki.haskell.org/CPlusPlus_from_Haskell`](https://wiki.haskell.org/CPlusPlus_from_Haskell)。

## 主动对象

主动对象设计模式将方法的执行与其在对象上的调用分离开，使得调用和执行各自拥有独立的控制线程。其目的在于实现并发。这是通过使用异步方法调用和一个用于处理请求的程序来实现的。以下列出了该模式的组成部分。

-   代理（资源）：为用户提供带有公共方法的接口。
-   客户端接口：建立对主动对象应用的方法请求。
-   列表（消息队列）：包含来自用户的待处理请求。
-   调度器（程序）：选择下一个应执行的请求。
-   实现（方法表示）：主动对象方法的实现。
-   变量：用于用户获取结果。

现在让我们看看什么是主动对象。我们说对象是主动的，如果其状态依赖于时钟。对象的状态由该对象封装的任务进行更新。为了避免对象状态被破坏，方法应与更新状态的任务同步。

以下是 `Haskell` 中主动对象模式的一种实现。

```haskell
data Set a = Empty | Add a (Set a)
pat Add' x _ =
Add y s => if x==y then Add y s
else let Add' x t = s
in Add x (Add y t)
delete x (Add' x s) = s
delete x s          = s
```

接下来，我们展示一个实现主动积分器对象的示例。它有一个通过 `Input` 方法设置的输入，该输入是时间的函数。输出通过调用 `Output` 方法获得。例如，如果输入是 `K(t)`，输出是 `S`，则对象状态 `S` 按公式 `S + (K(t1) + K(t0)) × (t1 – t0) ÷ 2` 进行修改；即使用梯形法则对 `K` 进行积分。初始状态下，`K` 为常数 `0`，`S` 为 `0`。

我们将按如下方式测试该对象。

1.  输入为 `sin (2π f t)`，频率 `f = 0.5` Hz。相位可以是任意值。
2.  等待两秒。
3.  将输入重置为 `0`。
4.  等待 `0.5` 秒。

现在检查对象的输出是否为 `0`。当然，精度取决于操作系统的调度器时间和时钟精度。以下是实现代码（也可在 [`https://rosettacode.org/wiki/Active_object#Haskell`](https://rosettacode.org/wiki/Active_object#Haskell) 找到）。

### Haskell 并发模块

#### 模块定义与导入

```haskell
module Integrator (newIntegrator, input, output, stop, Time, timeInterval)
```

其中：

```haskell
import Control.Concurrent (forkIO, threadDelay)
import Control.Concurrent.MVar (MVar, newMVar, modifyMVar_, modifyMVar, readMVar)
import Control.Exception (evaluate)
import Data.Time (UTCTime)
import Data.Time.Clock (getCurrentTime, diffUTCTime)
```

#### RC 任务

```haskell
main = do let f = 0.5 {- Hz -}
t0 <- getCurrentTime
threadDelay 0 {- μs -}                                           -- task initialization
forkIO $ intThread stv                                          -- RC task
input i (const 0)                                                -- const zero
a <- output i
print a
timeInterval t0 t1 = realToFrac $ diffUTCTime t1 t0
```

#### 模块接口类型签名

-   `newIntegrator :: Fractional a => IO (Integrator a)` -- 创建一个积分器
-   `input :: Integrator a -> Func a -> IO ()` -- 设置输入函数
-   `output :: Integrator a -> IO a` -- 获取当前值
-   `stop :: Integrator a -> IO ()` -- 停止积分，不浪费 CPU

#### 数据结构与积分器

```
data Integrator a = Integrator (MVar (IntState a))
deriving Eq

data IntState a = IntState { func :: Func a,
                             run :: Bool,
                             value :: a,
                             time :: Time }
```

##### 积分器实现

`newIntegrator` 创建积分器：

```
newIntegrator = do
    now <- getCurrentTime
    stv <- newMVar $ IntState { func = const 0, run = True, value = 0, time = now }
    forkIO $ intThread stv
    return $ Integrator stv
```

`input` 设置输入函数：

```
input (Integrator stv) f = modifyMVar_ stv $ \st -> do
    st' <- evaluate $ st { func = f }
    return st'
```

`output` 获取当前值：

```
output (Integrator stv) = fmap value $ readMVar stv
```

`stop` 停止积分：

```
stop (Integrator stv) = modifyMVar_ stv (\st -> return st { run = False })
```

##### 积分线程

```
intThread :: Fractional a => MVar (IntState a) -> IO ()
intThread stv = whileM $ modifyMVar stv updateAndCheckRun
  where
    updateAndCheckRun st = do
        now <- getCurrentTime
        let dt = timeInterval (time st) now
        let newValue = integrate (func st) (value st) (time st) now
        let st' = st { value = newValue, time = now }
        return (st', run st')
```

##### 积分函数

```
integrate :: Fractional a => Func a -> a -> Time -> Time -> a
integrate f value t0 t1 = value + (f t0 + f t1)/2 * dt
  where dt = timeInterval t0 t1
```

##### 循环执行

```
whileM action = do b <- action; if b then whileM action else return ()
```

---

#### Balking 模式

当需要仅在对象处于特定状态时才调用其方法时，使用 **Balking 模式**。该模式通常用于暂时可能“退缩”的对象，但退缩的时间不可预知。

在大多数应用中，`Balking` 模式与单线程执行模式结合使用。它有助于协调对象在特定状态下的变化。（当多个读取者和多个写入者操作单个资源时，使用单线程执行模式。）

以下是通用实现（参见 [`https://en.wikipedia.org/wiki/Balking_pattern`](https://en.wikipedia.org/wiki/Balking_pattern)）：

```
public class Example {
    private boolean jobInProgress = false;

    public void job() {
        synchronized(this) {
            if (jobInProgress) {
                return;
            }
            jobInProgress = true;
        }
        // Code to execute job goes here
        // ...
    }

    void jobCompleted() {
        synchronized(this) {
            jobInProgress = false;
        }
    }
}
```

如果 `jobInProgress` 变量的值为 `false`，则不会执行任何命令。`job()` 直接返回，因此对象的状态不会改变。另一方面，当 `jobInProgress` 为 `true` 时，`Example` 对象处于正确状态，可以执行 `job()` 中的代码。

该模式在处理大数据（即大量数据时）非常有用，因为它可以告诉我们某个作业在特定时间间隔内是否正确执行。例如，在应用程序中搜索特定数据时，知道作业是否在特定时间间隔内执行是有用的。但是，它应仅在退缩时间未知时使用。在时间已知的情况下，**Guarded Suspension 模式** 会是更好的选择。

---

#### Barrier（屏障）

并发和并行编程在许多应用中非常有用。只需少量线程即可完成很多工作，但如果增加线程数量呢？

这可能导致灾难，因为性能可能会大幅下降。当线程过多时，可能出现以下情况：如果工作负载相对较小，打开和关闭线程的开销可能超过实际收益；或者，当共享固定硬件资源时，可能会产生开销。

另一种开销是虚拟内存。许多系统具有虚拟内存，其中处理器包含比实际可用内存更大的地址空间。它存在于磁盘上，使用方式类似于缓存。线程需要虚拟内存用于堆栈和私有数据结构。当有大量线程时，它们会“争夺”实际内存，从而降低性能。

另一个问题可能是对共享内存的访问未同步，导致线程持续竞争，从而引发死锁。

在某些应用中，某些线程需要比其他线程具有更高的优先级。当内存不足以运行所有线程时，优先级较高的线程获得优先权。设置线程优先级可能很有用，但需要注意一种潜在情况：低优先级线程可能阻塞高优先级线程。

**Barrier（屏障）** 是解决这些问题（部分）的一种方案。屏障是一种同步机制，允许您“围栏”多个协作线程（例如，在矩阵计算中），强制它们在特定点等待。所有线程必须完成，任何线程才能继续执行。

以下是使用屏障实现矩阵乘法的示例，由 Aliaksey Artamonau 实现，也可在 [`https://github.com/aartamonau/haskell-barrier/blob/master/examples/MatrixMultiplication.hs`](https://github.com/aartamonau/haskell-barrier/blob/master/examples/MatrixMultiplication.hs) 获取：

```
{-# LANGUAGE TupleSections #-}
import Control.Concurrent ( forkIO )
import Control.Monad ( mapM, mapM_, forM_ )
import Data.Array.IO ( IOUArray )
import Data.Array.MArray ( MArray (getBounds, newArray_),
                           readArray, writeArray, newListArray )
import Text.Printf ( printf )
--| This is from concurrent-barrier package
import Control.Concurrent.Barrier ( Barrier )
import qualified Control.Concurrent.Barrier as Barrier

-- | Matrix is just an unboxed mutable array of doubles.
type Matrix = IOUArray (Int, Int) Double

-- | Multiplies two matrixes. Spawns bunch of threads. Each thread computes one
-- element of a resulting matrix.
multiply :: Matrix -> Matrix -> IO Matrix
multiply a b = do
    (_, (ah, aw)) <- getBounds a
    (_, (bh, bw)) <- getBounds b
    guard (aw == bh) "Wrong dimensions"
    result <- newArray_ ((1, 1), (ah, bw))
    barrier <- Barrier.new (ah * bw)
    forM_ [1 .. ah] $ \i ->
        forM_ [1 .. bw] $ \j ->
            forkIO $ computeElement barrier a b result i j
    Barrier.wait barrier
    return result

computeElement :: Barrier -> Matrix -> Matrix -> Matrix -> Int -> Int -> IO ()
computeElement barrier a b result i j = do
    (_, (_, aw)) <- getBounds a
    sum <- foldM (\s k -> do
        av <- readArray a (i, k)
        bv <- readArray b (k, j)
        return (s + av * bv)
        ) 0 [1 .. aw]
    writeArray result (i, j) sum
    Barrier.wait barrier

-- | Creates a matrix from a list of lists.
matrix :: [[Double]] -> IO Matrix
matrix a = newListArray ((1, 1), (m, n)) (concat a)
  where m = length a
        n = length $ head a

-- | Dumps matrix to stdout.
dump :: String -> Matrix -> IO ()
dump heading a = do
    (_, (m, n)) <- getBounds a
    putStrLn heading
    forM_ [1 .. m] $ \i -> do
        forM_ [1 .. n] $ \j -> do
            v <- readArray a (i, j)
            printf "%10.2f " v
        printf "\n"

main :: IO ()
main = do
    a <- matrix [[1, 2, 3, 4, 5],
                 [6, 7, 8, 9, 10]]
    b <- matrix [[1, 2],
                 [3, 4],
                 [5, 6],
                 [7, 8],
                 [9, 10]]
    dump "A" a
    dump "B" b
    r <- multiply a b
    dump "Result" r
```

## Disruptor

`Disruptor` 模式由英国多边交易设施 LMAX 开发，充当外汇交易聚合器。LMAX 团队的研究表明，经典的并发和并行编程方法会导致高延迟（参见 Martin Thompson 等人所著《`Disruptor`：作为并发线程间数据交换的有界队列的高性能替代方案》，原文链接：`https://lmax-exchange.github.io/disruptor/files/Disruptor-1.0.pdf`）。这是因为许多软件应用程序需要从队列中获取数据，而这些数据需要在不同处理层级间进行交换。处理过程中的队列越多，整体延迟就会增加数百微秒。测试表明，在使用 `Disruptor` 模式的三级流水线中，延迟比传统方法低三倍。同时，在相同配置下，吞吐量高出八倍。

并发不仅涉及并行运行任务，还意味着任务能够访问相同的资源。如你所见，它的特点包括互斥和修改的可见性，这涉及读/写操作。当然，写操作的开销最大，管理多个线程对同一资源进行写入非常复杂且代价高昂。传统方法在这种情况下会使用锁。

`Disruptor` 模式的设计旨在最大化内存分配性能，并以缓存友好的方式运行。`Disruptor` 的主要组件是一个环形缓冲区，这是一种预分配的数据结构。一个或多个生产者将数据添加到环形缓冲区中，然后由一个或多个消费者处理。`Disruptor` 模式中的并发通过序列号（Sequencing）来管理。

首先，它创建一个依赖关系图。然后，通过 `ProducerBarrier`，生产者按顺序请求条目。接着，将修改写入所请求的条目，并通过 `ProducerBarrier` 保存更改，使其对所有消费者可用。消费者只需实现 `BatchHandler`，当有新条目可用时，会收到回调。`RingBuffer` 是主要组件；它在无争用的情况下提供数据交换所需的资源。`ProducerBarrier` 用于处理当请求环形缓冲区槽位时的并发问题；它能防止环形缓冲区拥塞。属于依赖关系图的消费者，在出现新条目时，会通过 `ConsumerBarrier` 得到通知。其原始实现基于 `Java`。

事实证明，`Disruptor` 模式比传统方法更快。`Disruptor` 模式的原始版本是用 `Java` 编写的。以下是源自原始文章（`https://lmax-exchange.github.io/disruptor/files/Disruptor-1.0.pdf`）的一个实现示例。

```markdown
## RingBuffer 实现示例

以下是 Kim Altintop 用 Haskell 实现的`RingBuffer`（完整项目请访问 `https://github.com/kim/data-ringbuffer`）。

```haskell
{-# LANGUAGE RecordWildCards #-}
module Data.RingBuffer
( newMultiProducerRingBuffer
, newSingleProducerRingBuffer
, consumeWith
, andAlso
, andThen
, start
, stop
, publish
, publishMany
)
where
import           Control.Concurrent
import           Control.Monad                   (forM_, liftM, when)
import           Control.Monad.Catch             (finally)
import           Data.IORef
import           Data.RingBuffer.RingBuffer      (RingBuffer, elemAt,
mkRingBuffer)
import qualified Data.RingBuffer.RingBuffer      as RB
import           Data.RingBuffer.Sequence
import           Data.RingBuffer.SequenceBarrier
import           Data.RingBuffer.Sequencer       (SingleProducer
, MultiProducer
, mkMultiProducerSequencer
, mkSingleProducerSequencer
)
data Consumer m a s
= Consumer (a -> IO ())
-- ^ 事件处理动作
!Sequence
-- ^ 跟踪此 'Consumer' 已消费的事件
!(SequenceBarrier s)
-- ^ 跟踪生产者和/或前置处理器的屏障
data ConsumerGroup m a s = ConsumerGroup
{ rb :: RingBuffer a s
, pr :: Maybe (ConsumerGroup m a s)
, hs :: [Consumer m a s]
}
data Disruptor a s = Disruptor (RingBuffer a s) [ThreadId] (IORef Bool)
newMultiProducerRingBuffer :: Int -> IO a -> IO (RingBuffer a MultiProducer)
newMultiProducerRingBuffer siz fill = do
sqr  IO a -> IO (RingBuffer a SingleProducer)
newSingleProducerRingBuffer siz fill = do
sqr  IO ()) -> RingBuffer a s -> IO (ConsumerGroup m a s)
consumeWith f b = do
h  IO ()) -> ConsumerGroup m a s -> IO (ConsumerGroup m a s)
andAlso f cg@ConsumerGroup{..} = do
h  IO ()) -> ConsumerGroup m a s -> IO (ConsumerGroup m a s)
andThen f cg@ConsumerGroup{..} = do
h  IO (Disruptor a s)
start cg@ConsumerGroup{..} = do
let rb' = RB.addGates rb (map consumerSequence hs)
tids     IO ()
stop (Disruptor _ tids ref) = do
running  (a -> IO ()) -> IO ()
publish (Disruptor rb _ _) = RB.publish rb
publishMany :: Disruptor a s -> Int -> (a -> IO ()) -> IO ()
publishMany (Disruptor rb _ _) = RB.publishMany rb

-- 内部函数

mkConsumer :: RingBuffer a s -> (a -> IO ()) -> [Sequence] -> IO (Consumer m a s)
mkConsumer b f deps = do
sq  Sequence
consumerSequence (Consumer _ s _) = s
run :: RingBuffer a s -> Consumer m a s -> IO ThreadId
run buf (Consumer f sq bar) = forkIO loop
where
loop = do
next  <- (+1) `liftM` readSequence sq
avail <- waitFor bar next
forM_ [next .. avail] (f . (buf `elemAt`))
`finally` writeSequence sq avail
loop
```

在之前的`Java`示例中，我们展示了`RingBuffer`的基本用法。首先，我们定义了一个`BatchHandler`回调处理器，它包含`onAvailable()`、`onEndOfBatch()`和`onCompletion()`三个方法来处理事件。接着，我们使用`RingBuffer`构造函数创建了一个环形缓冲区，指定了`EntryFactory`、大小、`ClaimStrategy`和`WaitStrategy`。通过`createConsumerBarrier()`和`createProducerBarrier()`分别创建了消费者和生产者的屏障。最后，将`BatchConsumer`提交给执行器，并由生产者通过`producerBarrier.nextEntry()`获取条目，复制数据后通过`producerBarrier.commit(entry)`提交。

## 双重检查锁定

在某些情况下，由于基础元素的修改，并发软件应用中使用的模式可能会发生变化。有些情况下，某些任务的优先级高于其他任务，此时普通任务会被阻塞，以便让高优先级任务得以执行。双重检查模式（也称为锁提示模式）有助于解决这一问题。它用于优化（如果某些代码段只需获取一次锁，则可减少不一致和同步成本），但在获取锁时也应当保证线程安全（当多线程同时执行时，线程安全代码能正确运行）。该模式通常与单例模式一同使用。

### 模式要素

以下是双重检查锁定模式的要素：

-   仅有一个临界区。此处的代码只需要执行一次（例如，单例的初始化只发生一次）。

-   `Mutex`（互斥锁）。一种锁，用于对临界代码的访问进行串行化。

-   `Flag`（标志）。指示临界区是否已被执行。

-   应用线程。执行临界区的部分。

### C++ 实现示例

以下是来自 Douglas C. Schmidt 和 Tim Harrison 的原版文章《双重检查锁定》中用 C++ 实现的示例。常规的`Singleton`类如下所示。

```cpp
// 原文此处内容被截断
```
```


使用双重检查锁定模式前，单例类如下所示。

```cpp
class Singleton
{
public:
static Singleton *instance (void)
{
// guard 的构造函数会自动
// 获取 lock_
Guard guard (lock_);
// 一次只有一个线程在
// 临界区内。
if (instance_ == 0)
instance_ = new Singleton;
return instance_;
// guard 的析构函数会自动
// 释放 lock_
}
private:
static Mutex lock_;
static Singleton *instance_;
};
```

使用双重检查锁定模式后，单例类如下所示。

```cpp
class Singleton
{
public:
static Singleton *instance (void)
{
// 第一次检查
if (instance_ == 0)
{
// 确保串行化（guard
// 构造函数获取 lock_）
Guard guard (lock_);
// 双重检查
if (instance_ == 0)
instance_ = new Singleton;
}
return instance_;
// guard 析构函数释放 lock_
}
private:
static Mutex lock_;
static Singleton *instance_;
};
```

## 保护性暂停

保护性暂停模式类似于犹豫模式。它管理那些需要获取锁的操作，但在操作执行之前必须满足某个前置条件。其流程很简单：方法调用和调用线程在前置条件满足之前被暂停。通常，前置条件满足的时间是已知的。

该模式使用 `try/catch` 块，因为调用 `wait()` 时可能会发生 `InterruptedException`。规则是：如果前置条件未满足，则调用 `wait()`。`notify()` 和 `notifyAll()` 分别用于通知一个线程或所有线程对象发生了什么变化。通常，它们会通知对象状态已改变。

请看以下代码，来自 Drew Goldberg 的《执行摘要：犹豫设计模式》。

```java
public void guardedJoy() {
// 简单的循环保护。会浪费
// 处理器时间。不要这么做！
while(!joy) {}
System.out.println("喜悦已经达成！");
}
```

这段代码实际上是错误的！我们来举一个例子：在另一个线程设置公共的 `joy` 变量之前，`guardedJoy()` 方法不应继续执行。像这样的方法会在条件满足前不断循环，这会浪费大量 CPU 周期。

```java
public synchronized guardedJoy() {
while(!joy) {
try {
wait();
} catch (InterruptedException e) {}
}
System.out.println("喜悦与高效已经达成！");
}
public synchronized notifyJoy() {
joy = true;
notifyAll();
}
```

## 监视器对象

某些应用需要一个能被多个线程并发访问的对象。为了让这种应用精确运行，线程需要被同步，并且需要调度它们何时能访问该对象。此外，还应满足以下标准：

-   同步限制需要与对象方法相关联。
-   同步应通过对象来完成。
-   方法的调度应由对象来完成。

解决这些不便的方案就是监视器对象：线程通过同步方法来检查已定义的服务。

以下是该模式的要素：

-   **监视器对象**。它定义了客户端可以使用的方法，防止对象的内部状态被未经授权的访问所更改。这些方法在客户端线程中执行。
-   **同步方法**。用于实现监视器对象导出的线程安全服务。无论有多少线程请求对象的同步方法，在监视器中同一时间只能执行一个同步方法。
-   **监视器锁**。存在于每个监视器对象中，被同步方法用于以每个对象为基础串行化方法调用。规则是：当方法进入或退出时，应分别获取或释放监视器锁。
-   **监视器条件**。在不同线程上运行的同步方法需要协作，以调度它们对监视器的访问。这通过附加在监视器对象上的条件进行通知来实现。

## 反应器模式

反应器模式用于处理从多个客户端线程并发发送给应用程序的服务请求。服务可以有多个方法，并由不同的事件处理器处理，每个事件处理器的任务是分派特定服务的请求。在这种情况下，托管应用程序的服务器应执行多路分解，然后将每个传入的请求发送给相应的服务提供者。一个实现这些机制的高性能服务器应具备以下特征：可用性、高效性、编程简洁性、适应性和可移植性。

以下是反应器模式的组件：

-   `Handles`（句柄）。识别由操作系统管理的资源。这些资源通常包括系统连接、打开的文件、定时器、同步对象等。日志服务器使用 `Handles` 来标识套接字端点，以便同步事件多路分解器能够预期发生的事件。
-   **同步事件多路分解器**。阻塞等待一组句柄的事件。如果某个句柄操作可以在不阻塞的情况下启动，则返回。
-   **初始分发器**。描述一个能够注册、移除和分发事件处理器的接口。
-   **事件处理器**。描述一个包含钩子方法的接口，用于表示特定服务事件的分派操作。
-   **具体事件处理器**。实现事件处理器中的方法。

## 调度器模式

在某些情况下，并行实现的效率并不如预期，但在并行组合下可能变得高效。为此，人们使用工作窃取调度器，它允许许多并行子程序在不过度订阅的情况下运行。尽管如此，由于资源或调度器的复杂性，仍然存在问题。一种解决方案是基于 `Par` 单子的元调度器。它执行以下任务：

-   创建工作线程，并配备工作窃取双端队列。
-   检测嵌套的 `runPar` 调用，防止过度订阅。
-   提供所有 `Par` 元调度器使用的 `Par` 和 `IVar` 类型，并支持重新打包。
-   为 `Par` 单子提供 `GET` 操作。

`Resource` 可以添加用于存储工作的数据结构，以及类似于 `fork` 的操作。

以下是一个组合了两种资源的调度器。它使用了 `meta-par` 包。

```
{-# LANGUAGE GeneralizedNewtypeDeriving #-}
module Control.Monad.Par.Meta.SMPGPU (Par, runPar) where
...
resource = SMP.mkResource 'mappend' GPU.mkResource
newtype Par a = Par (Meta.Par a)
deriving (Monad, ParFuture Meta.IVar, ParIVar Meta.IVar, ParGPU Meta.IVar, ...)
runPar :: Par a -> a
runPar (Par work) = Meta.runMetaPar resource work
```

## 线程池模式

线程池是一组预先实例化、空闲的线程，随时准备接收工作。当有大量短任务而非少量长任务要执行时，线程池优于为每个任务实例化新线程。这可以避免多次创建线程的开销。

在 Haskell 中，有一个名为 `Control.ThreadPool` 的特定库，其函数与 `Control.Concurrent.Chan` 配合使用。该线程池库只有两个函数。

-   `threadPool :: Int -> (a -> b) -> IO (Chan a, Chan b)`：一个用于纯函数（映射）的简单线程池。只需指定所需的线程数和一个转换函数。
-   `threadPoolIO :: Int -> (a -> IO b) -> IO (Chan a, Chan b)`：一个允许 `IO` 转换函数的简单线程池。输出的求值不是严格的——如果需要，请强制执行求值！

一个有趣的例子是 Nicolas Tramgez 使用 STM 实现的工作线程池（[`gist.github.com/NicolasT/4163407`](https://gist.github.com/NicolasT/4163407)）。



# Control.Concurrent.ThreadPool 模块文档

## 模块声明与导入

```haskell
{-# LANGUAGE CPP, FlexibleContexts, BangPatterns #-}
module Control.Concurrent.ThreadPool (
    createPool
  , destroyPool
  , withPool
  , pushWork
  , popResult
  , popResult'
  , hasPendingWork
  ) where

import Control.Applicative
import Control.Exception.Base (SomeException)
import Control.Exception.Lifted (bracket, try)
import Control.Monad (replicateM, replicateM_)
import Control.Monad.IO.Class (MonadIO, liftIO)
import Control.Monad.Trans.Control (MonadBaseControl)
import Control.Concurrent.Lifted
import Control.Concurrent.STM
#ifdef DEBUG
import System.IO (hPutStrLn, stderr)
#endif
```

## 类型定义

```haskell
type ThreadCount = Int
type QueueSize = Maybe Int

data Command c i = Execute !c !i
                 | Stop

type Result c o = (c, Either SomeException o)
type CommandQueue c i = Queue (Command c i)
type ReplyQueue c o = Queue (Result c o)
type Processor i m o = i -> m o

data ThreadPool c i o = ThreadPool { tpPending :: TVar Int
                                   , tpThreads :: [ThreadId]
                                   , tpChanIn :: CommandQueue c i
                                   , tpChanOut :: ReplyQueue c o
                                   }

data Queue a = Bounded (TBQueue a)
             | Unbounded (TQueue a)
```

## 队列操作函数

```haskell
newQueueIO :: QueueSize -> IO (Queue a)
newQueueIO l = case l of
  Nothing -> Unbounded  newTQueueIO
  Just l' -> Bounded  newTBQueueIO l'
{-# INLINE newQueueIO #-}

writeQueue :: Queue a -> a -> STM ()
writeQueue q = case q of
  Bounded q' -> writeTBQueue q'
  Unbounded q' -> writeTQueue q'
{-# INLINE writeQueue #-}

readQueue :: Queue a -> STM a
readQueue q = case q of
  Bounded q' -> readTBQueue q'
  Unbounded q' -> readTQueue q'
{-# INLINE readQueue #-}

tryReadQueue :: Queue a -> STM (Maybe a)
tryReadQueue q = case q of
  Bounded q' -> tryReadTBQueue q'
  Unbounded q' -> tryReadTQueue q'
{-# INLINE tryReadQueue #-}
```

## 线程池创建与销毁

```haskell
createPool :: (MonadIO m, MonadBaseControl IO m) => ThreadCount
           -> QueueSize
           -> QueueSize
           -> Processor i m o
           -> m (ThreadPool c i o)
createPool count commandQueueSize replyQueueSize handler = do
  pending  newTVarIO 0
  chanIn  newQueueIO commandQueueSize
  chanOut  newQueueIO replyQueueSize
  threads  replicateM count
           (fork $ worker handler chanIn chanOut pending)
  return $ ThreadPool pending threads chanIn chanOut
{-# SPECIALIZE createPool :: ThreadCount
                          -> QueueSize
                          -> QueueSize
                          -> Processor i IO o
                          -> IO (ThreadPool c i o) #-}

atomically' :: MonadIO m => STM a -> m a
atomically' = liftIO . atomically
{-# INLINE atomically' #-}

destroyPool :: MonadIO m => ThreadPool c i o -> m ()
destroyPool pool =
  atomically' $ replicateM_ (length $ tpThreads pool) $ writeQueue (tpChanIn pool) Stop
{-# SPECIALIZE destroyPool :: ThreadPool c i o -> IO () #-}
```

## 工作项推送与结果获取

```haskell
pushWork :: MonadIO m => ThreadPool c i o -> c -> i -> m ()
pushWork pool !c !i = atomically' $ do
  writeQueue (tpChanIn pool) (Execute c i)
  modifyTVar' (tpPending pool) succ
{-# SPECIALIZE pushWork :: ThreadPool c i o -> c -> i -> IO () #-}

popResult :: MonadIO m => ThreadPool c i o -> m (Result c o)
popResult pool = atomically' $ readQueue (tpChanOut pool)
{-# SPECIALIZE popResult :: ThreadPool c i o -> IO (Result c o) #-}

popResult' :: MonadIO m => ThreadPool c i o -> m (Maybe (Result c o))
popResult' pool = atomically' $ tryReadQueue (tpChanOut pool)
{-# SPECIALIZE popResult' :: ThreadPool c i o -> IO (Maybe (Result c o)) #-}

-- 这……不太好（目前如此）
hasPendingWork :: MonadIO m => ThreadPool c i o -> m Bool
hasPendingWork pool = atomically' $ (/= 0)  readTVar (tpPending pool)
```

## Worker函数与调试

```haskell
worker :: (MonadIO m, MonadBaseControl IO m) => Processor i m o
       -> CommandQueue c i
       -> ReplyQueue c o
       -> TVar Int
       -> m ()
worker handler chanIn chanOut pending = loop
  where
    loop = do
      debug "等待工作"
      req  atomically' $ readQueue chanIn
      case req of
        Execute c i -> do
          debug "执行命令"
          r  try $ handler i
          atomically' $ do
            writeQueue chanOut (c, r)
            modifyTVar' pending pred
          loop
        Stop -> do
          debug "关闭"
          return ()
{-# SPECIALIZE worker :: Processor i IO o -> CommandQueue c i -> ReplyQueue c o -> TVar Int -> IO () #-}

debug :: MonadIO m => String -> m ()
#ifndef DEBUG
debug _ = return ()
#else
debug s = liftIO $ do
  tid <- myThreadId
  hPutStrLn stderr $ "[" ++ show tid ++ "] " ++ s
#endif
{-# INLINE debug #-}
```

## 使用包装函数

```haskell
withPool :: (MonadIO m, MonadBaseControl IO m) => ThreadCount
         -> QueueSize
         -> QueueSize
         -> Processor i m o
         -> (ThreadPool c i o -> m a)
         -> m a
withPool count commandQueueSize replyQueueSize handler =
  bracket
    (createPool count commandQueueSize replyQueueSize handler)
    destroyPool
{-# SPECIALIZE withPool :: ThreadCount
                        -> QueueSize
                        -> QueueSize
                        -> Processor i IO o
                        -> (ThreadPool c i o -> IO a)
                        -> IO a #-}
```

## 总结

在本章中，你看到了：
一个用于在Haskell中管理并发任务的线程池模块`Control.Concurrent.ThreadPool`的实现。它通过`STM`队列进行通信，支持有界和无界两种模式，并提供了创建、销毁、推送任务和获取结果的核心函数。


- 大数据应用中最常见的问题。
- 可用于大数据的`设计模式`及其示例。