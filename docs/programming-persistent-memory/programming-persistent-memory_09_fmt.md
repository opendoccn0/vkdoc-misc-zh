# 14. 并发与持久内存

本章讨论在为持久内存构建多线程应用时需要了解的内容。我们假设你已具备多线程编程经验，并熟悉互斥锁、临界区、死锁、原子操作等基本概念。

本章第一节重点介绍为持久内存构建多线程应用的常见实用解决方案。我们描述了持久内存开发工具包（PMDK）事务库（如`libpmemobj`和`libpmemobj-cpp`）在并发执行方面的局限性。我们通过简单示例展示了在易失性内存中正确、但在事务中止或进程崩溃时会导致持久内存数据不一致的情况。同时探讨了为何常规互斥锁不能直接置于持久内存中，并引入了持久死锁这一术语。最后，我们描述了为持久内存构建无锁算法所面临的挑战，并延续前几章对可见性与持久性的讨论。

第二节展示了我们为持久内存设计并发数据结构的方法。截至本书出版时，我们已为持久内存开发了两种并发关联式 C++数据结构——一个并发哈希映射和一个并发映射。未来还会陆续添加更多数据结构。本章将对这两种实现进行讨论。

所有代码示例均使用第[8]章(#text00008.html#b978-1-4842-4932-1_8)描述的`libpmemobj-cpp`库以 C++实现。本章通常引用`libpmemobj`，因为它实现了核心功能，而`libpmemobj-cpp`只是其 C++扩展封装。这些概念具有普适性，可适用于任何编程语言。

## 事务与多线程

在计算机科学中，ACID（原子性、一致性、隔离性和持久性）是一组事务属性，旨在保证在错误、电源故障及进程异常终止等情况下数据的有效性与一致性。第[7]章(#text00007.html#b978-1-4842-4932-1_7)介绍了 PMDK 事务及其 ACID 属性。本章重点探讨多线程程序与持久内存的关联性。展望第[16]章(#text00016.html#b978-1-4842-4932-1_16)，我们将深入了解`libpmemobj`事务的内部机制。

如代码清单 14-1 中的小程序所示，存储在`root`对象中的`counter`被多个线程并发递增。程序打开持久内存池并打印`counter`的当前值，随后运行十个线程，每个线程调用`increment()`函数。待所有线程成功完成后，程序打印`counter`的最终值。

代码清单 14-1 演示 PMDK 事务不会自动支持隔离性的示例

```
using namespace std;
namespace pobj = pmem::obj;

struct root {
    pobj::p counter;
};

using pop_type = pobj::pool;

void increment(pop_type &pop) {
    auto proot = pop.root();
    pobj::transaction::run(pop, [&] {
        proot->counter.get_rw() += 1;
    });
}

int main(int argc, char *argv[]) {
    pop_type pop =
        pop_type::open("/pmemfs/file", "COUNTER_INC");

    auto proot = pop.root();

    cout << "counter before: " << proot->counter << endl;

    vector workers;
    workers.reserve(10);
    for (int i = 0; i < 10; ++i) {
        workers.emplace_back(increment, ref(pop));
    }

    for (auto &w : workers) {
        w.join();
    }

    cout << "counter after: " << proot->counter << endl;

    pop.close();
    return 0;
}
```

你可能会认为代码清单 14-1 的程序最终会打印计数器值为 10。然而，PMDK 事务并不会从 ACID 属性集中自动支持隔离性。第 53 行的递增操作结果在当前事务于第 54 行隐式提交更新之前，就已经对其他并发事务可见。也就是说，此示例中发生了简单的数据竞争。当两个或更多线程可以访问共享数据并试图同时修改数据时，就会产生竞态条件。由于操作系统的线程调度算法可以在任何时间点切换线程，应用无法预知线程访问共享数据的顺序。因此，数据修改的结果取决于线程调度算法——即两个线程在"竞相"访问/修改数据。

如果我们多次运行此示例，每次运行结果都会不同。我们可以尝试通过在计数器递增前获取互斥锁来修复竞态条件，如代码清单 14-2 所示。

- 第 47 行：我们在根数据结构中添加了一个`mutex`。

- 第 56 行：我们在事务内、递增`counter`值之前获取了互斥锁，以避免竞态条件。每个线程都在互斥锁保护的临界区内递增计数器。

代码清单 14-2 PMDK 事务内同步不正确的示例

```
struct root {
    pobj::mutex mtx;
    pobj::p counter;
};

using pop_type = pobj::pool;

void increment(pop_type &pop) {
    auto proot = pop.root();
    pobj::transaction::run(pop, [&] {
        std::unique_lock lock(proot->mtx);
        proot->counter.get_rw() += 1;
    });
}
```