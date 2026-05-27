# Diagnostic #1: Store without undo log

---

## Memory store

of size 4 at address 0x7FAA84DC0554 (offset 0x3C0554 in `/mnt/pmem/pool`)

in `/data/listing_12-21!main` at `listing_12-21.c:60` - 0xC2D

in `/lib64/libc.so.6!__libc_start_main` at : - 0x223D3

in `/data/listing_12-21!_start` at : - 0x954

is not undo logged in transaction

in `/data/listing_12-21!main` at `listing_12-21.c:52` - 0xB67

in `/lib64/libc.so.6!__libc_start_main` at : - 0x223D3

in `/data/listing_12-21!_start` at : - 0x954

Analysis complete. 1 diagnostic(s) reported.

```
*清单 12-23*
*使用 Intel Inspector – Persistence Inspector 为清单 12-21 的代码生成报告*

我们在此不进行*事后失败*阶段的分析，因为我们只关心事务。

我们可以通过使用 `TX_ADD(root)` 将整个根对象添加到事务中来解决清单 12-23 中报告的问题，如清单 12-24 的第 53 行所示。

```c

32  #include

34  struct my_root {

35      int value;

36      int is_odd;

37  };

39  POBJ_LAYOUT_BEGIN(example);

40  POBJ_LAYOUT_ROOT(example, struct my_root);

41  POBJ_LAYOUT_END(example);

43  int main(int argc, char *argv[]) {

44      PMEMobjpool *pop= pmemobj_create("/mnt/pmem/pool",

45                        POBJ_LAYOUT_NAME(example),

46                        (1024 * 1024 * 100), 0666);

48      TX_BEGIN(pop) {

49          TOID(struct my_root) root

50              = POBJ_ROOT(pop, struct my_root);

52          // adding full root to the transaction

53          TX_ADD(root);

55          D_RW(root)->value = 4;

56          D_RW(root)->is_odd = D_RO(root)->value % 2;

57      } TX_END

59      return 0;

60  }

```
*清单 12-24*
*在事务内添加一个对象并进行写入的示例*

如果我们通过 `pmemcheck` 运行该代码，如清单 12-25 所示，未报告任何问题。

```

$ valgrind --tool=pmemcheck ./listing_12-24

==80721== pmemcheck-1.0, a simple persistent store checker

==80721== Copyright (c) 2014-2016, Intel Corporation

==80721== Using Valgrind-3.14.0 and LibVEX; rerun with -h for copyright info

==80721== Command: ./listing_12-24

==80721==

==80721==

==80721== Number of stores not made persistent: 0

==80721== ERROR SUMMARY: 0 errors

```
*清单 12-25*
*使用清单 12-24 的代码运行 pmemcheck*

类似地，在清单 12-26 中，Persistence Inspector 也未报告任何问题。

```

$ pmeminsp cb -pmem-file /mnt/pmem/pool -- ./listing_12-24

++ Analysis starts

++ Analysis completes

++ Data is stored in folder "/data/.pmeminspdata/data/listing_12-24"

$

$ pmeminsp rp -- ./listing_12-24

Analysis complete. No problems detected.

```
*清单 12-26*
*使用 Intel Inspector – Persistence Inspector 为清单 12-24 的代码生成报告*

在将所有将在事务内修改的内存正确添加到事务后，两个工具均报告未发现任何问题。

## 内存对象被添加到两个不同的事务中

当一个程序可以同时处理多个事务时，将同一个内存对象添加到多个事务中可能会导致数据损坏。这种情况可能发生在 `PMDK` 中，例如，该库为每个线程维护一个不同的事务。如果两个线程在不同的事务中写入同一个对象，在应用程序崩溃后，一个线程可能会覆盖另一个线程在另一个事务中所做的修改。在数据库系统中，此问题被称为*脏读*。脏读违反了 ACID（原子性、一致性、隔离性、持久性）属性的隔离性要求，如图 12-5 所示。

![../images/477774_1_En_12_Chapter/477774_1_En_12_Fig5_HTML.jpg](img/Image00041.jpg)

`图 12-5.` 线程 1 中未完成事务的回滚机制也会覆盖线程 2 所做的更改，即使线程 2 的事务已正确完成

在图 12-5 中，时间显示在 y 轴上，并向下递增。这些操作按以下顺序发生：

*   假设应用程序启动时 `X=0`。
*   `main()` 函数创建了两个线程：线程 1 和线程 2。两个线程都旨在启动自己的事务并获取锁以修改 `X`。
*   由于线程 1 先运行，它首先获取对 `X` 的锁。然后，它在将 `X` 递增 5 之前，将 `X` 变量添加到事务中。对程序透明的是，当 `X` 被添加到事务时，其值（`X=0`）被添加到了撤销日志中。由于事务尚未完成，应用程序尚未显式刷新该值。
*   线程 2 启动，开始自己的事务，获取锁，读取 `X` 的值（现在为 5），将 `X=5` 添加到撤销日志中，并将其递增 5。事务成功完成，线程 2 刷新 CPU 缓存。现在，`x=10`。
*   不幸的是，在线程 2 成功完成其事务之后、但在线程 1 能够完成其事务并刷新其值之前，程序崩溃了。

这种情况使应用程序处于一个无效但一致的状态，即 `x=10`。由于事务是原子的，其中所做的所有更改在成功完成之前都是无效的。

当应用程序启动时，它知道自己必须因之前的崩溃执行恢复操作，并将重放撤销日志以回滚线程 1 所做的部分更新。撤销日志将 `X` 的值恢复为 `X=0`，在线程 1 添加其条目时，这个值是正确的。在这种情况下，`X` 的预期值应该是 `X=5`，但撤销日志将其设置为 `X=0`。您可能能够看出这种情况可能产生的巨大数据损坏风险。

我们在第 14 章描述了多线程应用程序的并发性。使用 `libpmemobj-cpp`（`libpmemobj` 的 C++ 语言绑定库），并发问题非常容易解决，因为 API 允许我们在创建事务时使用 lambda 函数传递锁列表。第 8 章更详细地讨论了 `libpmemobj-cpp` 和 lambda 函数。

清单 12-27 展示了如何使用单个互斥锁来锁定整个事务。如果互斥锁对象位于易失性内存中，则此互斥锁可以是标准互斥锁（`std::mutex`）；如果互斥锁对象位于持久内存中，则可以是 pmem 互斥锁（`pmem::obj::mutex`）。

```
transaction::run (pop, [&] {

...

// all writes here are atomic and thread safe

...

}, mutex);
```

### 清单 12-27.`libpmemobj++` 事务示例，其写入既是原子的（相对于持久内存而言），又是隔离的（在多线程场景中）。互斥锁作为参数传递给事务

考虑清单 12-28 中的代码，该代码将同一内存区域同时添加到两个不同的事务中。

*   第 69 行：主线程启动一个事务，并将根数据结构添加到其中（第 73 行）。
*   第 74 行：我们通过调用`pthread_create()`创建一个新线程，并让它执行`func()`函数。此函数也启动一个事务（第 51 行），并将根数据结构添加到其中（第 55 行）。
*   两个线程将在完成各自的事务之前，同时修改同一数据的全部或部分。我们通过让主线程在`pthread_join()`上等待，强制第二个线程先完成。

```
33  #include 

34  #include

36  struct my_root {

37      int value;

38      int is_odd;

39  };

41  POBJ_LAYOUT_BEGIN(example);

42  POBJ_LAYOUT_ROOT(example, struct my_root);

43  POBJ_LAYOUT_END(example);

45  pthread_mutex_t lock;

47  // function to be run by extra thread

48  void *func(void *args) {

49      PMEMobjpool *pop = (PMEMobjpool *) args;

51      TX_BEGIN(pop) {

52          pthread_mutex_lock(&lock);

53          TOID(struct my_root) root

54              = POBJ_ROOT(pop, struct my_root);

55          TX_ADD(root);

56          D_RW(root)->value = D_RO(root)->value + 3;

57          pthread_mutex_unlock(&lock);

58      } TX_END

59  }

61  int main(int argc, char *argv[]) {

62      PMEMobjpool *pop= pmemobj_create("/mnt/pmem/pool",

63                        POBJ_LAYOUT_NAME(example),

64                        (1024 * 1024 * 10), 0666);

66      pthread_t thread;

67      pthread_mutex_init(&lock, NULL);

69      TX_BEGIN(pop) {

70          pthread_mutex_lock(&lock);

71          TOID(struct my_root) root

72              = POBJ_ROOT(pop, struct my_root);

73          TX_ADD(root);

74          pthread_create(&thread, NULL,

75                         func, (void *) pop);

76          D_RW(root)->value = D_RO(root)->value + 4;

77          D_RW(root)->is_odd = D_RO(root)->value % 2;

78          pthread_mutex_unlock(&lock);

79          // wait to make sure other thread finishes 1st

80          pthread_join(thread, NULL);

81      } TX_END

83      pthread_mutex_destroy(&lock);

84      return 0;

85  }
```

### 清单 12-28.两个线程同时将同一持久内存位置添加到各自事务中的示例

清单 12-29 展示了使用`pmemcheck`执行代码的情况，结果警告我们存在*在不同事务中注册了重叠区域*。

```
$ valgrind --tool=pmemcheck ./listing_12-28

==97301== pmemcheck-1.0, a simple persistent store checker

==97301== Copyright (c) 2014-2016, Intel Corporation

==97301== Using Valgrind-3.14.0 and LibVEX; rerun with -h for copyright info

==97301== Command: ./listing_12-28

==97301==

==97301==

==97301== Number of stores not made persistent: 0

==97301==

==97301== Number of overlapping regions registered in different transactions: 1

==97301== Overlapping regions:

==97301== [0]    at 0x4E6B0BC: pmemobj_tx_add_snapshot (in /usr/lib64/libpmemobj.so.1.0.0)

==97301==    by 0x4E6B5F8: pmemobj_tx_add_common.constprop.18 (in /usr/lib64/libpmemobj.so.1.0.0)

==97301==    by 0x4E6C62F: pmemobj_tx_add_range (in /usr/lib64/libpmemobj.so.1.0.0)

==97301==    by 0x400DAC: func (listing_12-28.c:55)

==97301==    by 0x4C2DDD4: start_thread (in /usr/lib64/libpthread-2.17.so)

==97301==    by 0x5180EAC: clone (in /usr/lib64/libc-2.17.so)

==97301==     Address: 0x7dc0550    size: 8    tx_id: 2

==97301==    First registered here:

==97301== [0]'   at 0x4E6B0BC: pmemobj_tx_add_snapshot (in /usr/lib64/libpmemobj.so.1.0.0)

==97301==    by 0x4E6B5F8: pmemobj_tx_add_common.constprop.18 (in /usr/lib64/libpmemobj.so.1.0.0)

==97301==    by 0x4E6C62F: pmemobj_tx_add_range (in /usr/lib64/libpmemobj.so.1.0.0)

==97301==    by 0x400F23: main (listing_12-28.c:73)

==97301==    Address: 0x7dc0550    size: 8    tx_id: 1

==97301== ERROR SUMMARY: 1 errors
```

### 清单 12-29.对清单 12-28 运行`pmemcheck`

列表 [12-30] 显示了使用 Persistence Inspector 运行相同代码的结果，该工具也在诊断结果 25 中报告了**“Overlapping regions registered in different transactions”**（在不同事务中注册了重叠区域）。前 24 个诊断结果涉及未添加到我们事务中的存储（stores），这些存储与易失性互斥体（volatile mutex）的加锁和解锁相关；这些结果可以忽略。

```
$ pmeminsp rp -- ./listing_12-28

...

#=============================================================
```