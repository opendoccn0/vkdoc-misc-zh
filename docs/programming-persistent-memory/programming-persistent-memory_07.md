# Diagnostic # 1: Redundant cache flush
#-------------------
Cache flush
of size 64 at address 0x7F3220C55000 (offset 0x0 in /mnt/pmem/file)
in /data/listing_12-35!flush at listing_12-35.c:45 - 0x674
in /data/listing_12-35!main at listing_12-35.c:64 - 0x73F
in /lib64/libc.so.6!__libc_start_main at : - 0x223D3
in /data/listing_12-35!_start at : - 0x574
is redundant with regard to
cache flush
of size 64 at address 0x7F3220C55000 (offset 0x0 in /mnt/pmem/file)
in /data/listing_12-35!flush at listing_12-35.c:45 - 0x674
in /data/listing_12-35!main at listing_12-35.c:65 - 0x750
in /lib64/libc.so.6!__libc_start_main at : - 0x223D3
in /data/listing_12-35!_start at : - 0x574
of
memory store
of size 4 at address 0x7F3220C55000 (offset 0x0 in /mnt/pmem/file)
in /data/listing_12-35!main at listing_12-35.c:63 - 0x72D
in /lib64/libc.so.6!__libc_start_main at : - 0x223D3
in /data/listing_12-35!_start at : - 0x574
```
清单 12-36：使用清单 12-35（写入程序）和清单 12-15（读取程序）运行 Intel Inspector – Persistence Inspector

Persistence Inspector 报告对程序文件 `listing_12-35.c` 第 65 行 `main()` 函数中的冗余缓存刷新操作发出了警告——“`main at listing_12-35.c:65`”。解决这些问题的方法很简单，只需删除所有不必要的刷新，结果将提升应用程序的性能。



### 乱序写入

在开发持久内存软件时，请记住，即使缓存行未被显式刷新，也并不意味着数据仍停留在 CPU 缓存中。例如，CPU 可能因缓存压力或其他原因将其逐出。此外，与未正确刷新的写入可能因意外应用程序崩溃而产生错误同理，如果自动逐出的脏缓存行违反了应用程序所依赖的某些预期写入顺序，也同样会导致错误。

为了更好地理解这个问题，我们来探究一下 `x86_64` 和 `AMD64` 架构中刷新机制的工作原理。从用户空间，我们可以发出以下任一指令来确保写入到达持久存储介质：

* `CLFLUSH`
* `CLFLUSHOPT`（需要 `SFENCE`）
* `CLWB`（需要 `SFENCE`）
* 非临时存储（需要 `SFENCE`）

唯一能确保每个刷新指令按顺序执行的指令是 `CLFLUSH`，因为每个 `CLFLUSH` 指令都会隐式执行一个栅栏指令（`SFENCE`）。其他指令是异步的，可以并行且以任意顺序发出。只有当显式执行新的 `SFENCE` 指令时，CPU 才能保证自上一个 `SFENCE` 以来发出的所有刷新操作都已完成。可以将 `SFENCE` 指令视为同步点（参见图 12-6）。有关这些指令的更多信息，请参阅 [Intel 软件开发人员手册](https://software.intel.com/en-us/download/intel-64-and-ia-32-architectures-sdm-combined-volumes-1-2a-2b-2c-2d-3a-3b-3c-3d-and-4) 和 [AMD 软件开发人员手册](https://developer.amd.com/resources/developer-guides-manuals/)。

![../images/477774_1_En_12_Chapter/477774_1_En_12_Fig6_HTML.jpg](img/Image00042.jpg)

**图 12-6** 异步刷新工作方式的示例。`SFENCE` 指令确保了写入 `A` 和 `B` 的一侧与写入 `C` 的另一侧之间存在一个同步点

如图 12-6 所示，我们无法保证 `A` 和 `B` 最终写入持久内存的顺序。这是因为对 `A` 和 `B` 的存储和刷新操作是在同步点之间完成的。`C` 的情况则不同。使用 `SFENCE` 指令，我们可以确保 `C` 总是在 `A` 和 `B` 被刷新之后才发生。

了解这一点后，您现在可以想象乱序写入如何在程序崩溃时成为一个问题。如果对同步点之间的写入顺序做出了假设，或者在需要严格顺序的地方（例如，考虑变量写入的“有效标志”，即变量需要在标志被设置为有效之前完成写入）忘记了在写入和刷新之间添加同步点，您就可能会遇到数据一致性问题。请考虑清单 12-37 中的伪代码。

```
1  writer () {
2          pcounter = 0;
3          flush (pcounter);
4          for (i=0; i<max; i++) {
5                  pcounter++;
6                  if (rand () % 2 == 0) {
7                          pcells[i].data = data ();
8                          flush (pcells[i].data);
9                          pcells[i].valid = True;
10                  } else {
11                          pcells[i].valid = False;
12                  }
13                  flush (pcells[i].valid);
14          }
15          flush (pcounter);
16  }

18  reader () {
19          for (i=0; i<pcounter; i++) {
20                  if (pcells[i].valid == True) {
21                          print (pcells[i].data);
22                  }
23          }
24  }
```

**清单 12-37** 展示了乱序问题的伪代码

为简化起见，假设清单 12-37 中的所有刷新操作也都是同步点；也就是说，`flush()` 使用 `CLFLUSH`。程序的逻辑非常简单。有两个持久内存变量：`pcells` 和 `pcounter`。第一个是元组 `{data, valid}` 的数组，其中 `data` 保存数据，`valid` 是一个标志，指示 `data` 是否有效。第二个变量是一个计数器，指示数组中已正确写入持久内存的元素数量。在这种情况下，`valid` 标志并非指示数组位置是否已正确写入持久内存的标志。在这里，该标志的含义仅表示函数 `data()` 是否被调用过，即 `data` 是否包含有意义的数据。

乍一看，这个程序似乎是正确的。在循环的每一次新迭代中，计数器都会递增，然后数组位置被写入并刷新。然而，`pcounter` 是在我们写入数组 *之前* 递增的，从而在 `pcounter` 与实际已提交的数组条目数之间产生了差异。虽然 `pcounter` 确实是在循环结束之后才被刷新，但只有在假设对 `pcounter` 的修改仍留在 CPU 缓存中时（在这种情况下，在循环中途发生程序崩溃只会使计数器归零），程序在崩溃后才是正确的。

正如本节开头所述，我们不能做这样的假设。缓存行随时可能被逐出。在清单 12-37 的伪代码示例中，我们可能会遇到一个错误：`pcounter` 指示数组的长度比实际长度更长，从而导致 `reader()` 读取未初始化的内存。

清单 12-38 和 12-39 中的代码提供了清单 12-37 中伪代码的 C++ 实现。两者都使用了来自 PMDK 的 `libpmemobj-cpp`。清单 12-38 是写入器程序，清单 12-39 是读取器程序。

```
33  #include 
34  #include 
35  #include

37  using namespace std;
38  namespace pobj = pmem::obj;

40  struct header_t {
41      uint32_t counter;
42      uint8_t reserved[60];
43  };
44  struct record_t {
45      char name[63];
46      char valid;
47  };
48  struct root {
49      pobj::persistent_ptr header;
50      pobj::persistent_ptr records;
51  };

53  pobj::pool pop;

55  int main(int argc, char *argv[]) {

57      pop = pobj::pool::open("/mnt/pmem/file",
58                                   "RECORDS");
59      auto proot = pop.root();
60      pobj::persistent_ptr header
61          = proot->header;
62      pobj::persistent_ptr records
63          = proot->records;

65      for (uint8_t i = 0; i counter; i++) {
66          if (records[i].valid == 2) {
67              printf("found valid record\n");
68              printf("  name   = %s\n",
69                            records[i].name);
70          }
71      }

73      pop.close();
74      return 0;
75  }
```

**清单 12-39** 读取由清单 12-38 写入持久内存的数据结构

```
33  #include 
34  #include 
35  #include 
36  #include 
37  #include 
38  #include 
39  #include 
40  #include 
41  #include 
42  #include

44  using namespace std;
45  namespace pobj = pmem::obj;

47  struct header_t {
48      uint32_t counter;
49      uint8_t reserved[60];
50  };
51  struct record_t {
52      char name[63];
53      char valid;
54  };
55  struct root {
56      pobj::persistent_ptr header;
57      pobj::persistent_ptr records;
58  };

60  pobj::pool pop;

62  int main(int argc, char *argv[]) {

64      // everything between BEGIN and END can be
65      // assigned a particular engine in pmreorder
66      VALGRIND_PMC_EMIT_LOG("PMREORDER_TAG.BEGIN");

68      pop = pobj::pool::open("/mnt/pmem/file",
69                                   "RECORDS");
70      auto proot = pop.root();



```c
72      // 内存分配并初始化为零
73      pobj::transaction::run(pop, [&] {
74          proot->header
75              = pobj::make_persistent();
76          proot->header->counter = 0;
77          proot->records
78              = pobj::make_persistent(10);
79          proot->records[0].valid = 0;
80      });

82      pobj::persistent_ptr<persistent_ptr<header_t>> header
83          = proot->header;
84      pobj::persistent_ptr<persistent_ptr<record_t>> records
85          = proot->records;

87      VALGRIND_PMC_EMIT_LOG("PMREORDER_TAG.END");

89      header->counter = 0;
90      for (uint8_t i = 0; i < header->counter; i++) {
91          header->counter++;
92          if (rand() % 2 == 0) {
93              snprintf(records[i].name, 63,
94                       "record #%u", i + 1);
95              pop.persist(records[i].name, 63); // 刷新
96              records[i].valid = 2;
97          } else
98              records[i].valid = 1;
99          pop.persist(&(records[i].valid), 1); // 刷新
100      }
101      pop.persist(&(header->counter), 4); // 刷新

103      pop.close();
104      return 0;
105  }
```

清单 12-38 带有乱序写入 bug 的持久内存写入示例

`清单[12-38]`（写入程序）在代码执行到第 66 行和第 87 行时，使用 `VALGRIND_PMC_EMIT_LOG` 宏来发出一个 `pmreorder` 消息。当我们稍后介绍使用 `pmemcheck` 进行乱序分析时，这便会派上用场。

现在我们先运行 Persistence Inspector。要进行乱序分析，我们必须在报告阶段使用 `-check-out-of-order-store` 选项。`清单[12-40]` 展示了如何收集前后数据，然后运行报告。

```
$ pmempool create obj --size=100M --layout=RECORDS /mnt/pmem/file
$ pmeminsp cb -pmem-file /mnt/pmem/file -- ./listing_12-38
++ 分析开始
++ 分析完成
++ 数据已存储在文件夹 "/data/.pmeminspdata/data/listing_12-38" 中
$ pmeminsp ca -pmem-file /mnt/pmem/file -- ./listing_12-39
++ 分析开始
发现有效记录
name   = record #2
发现有效记录
name   = record #7
发现有效记录
name   = record #8
++ 分析完成
++ 数据已存储在文件夹 "/data/.pmeminspdata/data/listing_12-39" 中
$ pmeminsp rp -check-out-of-order-store -- ./listing_12-38 ./listing_12-39
#=============================================================
### 诊断 #1: 乱序存储 (Out-of-order stores)
#-------------------
内存存储
大小为 4，地址为 0x7FD7BEBC05D0 (在 /mnt/pmem/file 中的偏移量为 0x3C05D0)
位于 /data/listing_12-38!main at listing_12-38.cpp:91 - 0x1D0C
位于 /lib64/libc.so.6!__libc_start_main at : - 0x223D3
位于 /data/listing_12-38!_start at : - 0x1624
相对于以下内存存储处于乱序状态：
内存存储
大小为 1，地址为 0x7FD7BEBC068F (在 /mnt/pmem/file 中的偏移量为 0x3C068F)
位于 /data/listing_12-38!main at listing_12-38.cpp:98 - 0x1DAF
位于 /lib64/libc.so.6!__libc_start_main at : - 0x223D3
位于 /data/listing_12-38!_start at : - 0x1624
```

清单 12-40 使用清单 12-38（写入程序）和清单 12-39（读取程序）运行 Intel Inspector – Persistence Inspector

Persistence Inspector 报告识别出了一个乱序存储问题。该工具指出，在第 91 行（`main at listing_12-38.cpp:91`）递增计数器的操作，相对于在第 98 行（`main at listing_12-38.cpp:98`）写入记录内部的有效标志位的操作，是乱序的。

要使用 `pmemcheck` 进行乱序分析，我们必须引入一个新工具，名为 `pmreorder`。`pmreorder` 工具包含在从版本 1.5 开始的 PMDK 中。这个独立的 Python 工具利用存储重排序机制对持久性程序执行一致性检查。`pmemcheck` 工具无法执行此类分析，尽管它仍然被用于生成应用程序发出的所有存储和刷新操作的详细日志，供 `pmreorder` 解析。例如，请参考 `清单[12-41]`。

```
$ valgrind --tool=pmemcheck -q --log-stores=yes --log-stores-stacktraces=yes
--log-stores-stacktraces-depth=2 --print-summary=yes
--log-file=store_log.log ./listing_12-38
```

清单 12-41 运行 pmemcheck 以生成清单 12-38 发出的所有存储和刷新操作的详细日志

每个参数的含义如下：

*   `-q`：抑制 `pmreorder` 无法解析的那些不必要的 `pmemcheck` 日志。
*   `--log-stores=yes`：指示 `pmemcheck` 记录所有存储操作。
*   `--log-stores-stacktraces=yes`：为每个记录的存储操作转储堆栈跟踪。这有助于定位源代码中的问题。
*   `--log-stores-stacktraces-depth=2`：记录的堆栈跟踪深度。根据您所需的信息级别进行调整。
*   `--print-summary=yes`：在程序退出时打印摘要。何乐而不为呢？
*   `--log-file=store_log.log`：将所有日志记录到 `store_log.log` 文件中。

`pmreorder` 工具基于“引擎”的概念工作。例如，`ReorderFull` 引擎会检查存储和刷新操作所有可能的重排序组合下的一致性。对于某些程序来说，这个引擎可能非常慢，因此您可以使用其他引擎，例如 `ReorderPartial` 或 `NoReorderDoCheck`。更多信息，请参阅 `pmreorder` 页面，该页面包含指向其手册页的链接（https://pmem.io/pmdk/pmreorder/）。

在运行 `pmreorder` 之前，我们需要一个程序，该程序能够遍历内存池中包含的记录列表，并在数据结构一致时返回 `0`，否则返回 `1`。这个程序类似于 `清单[12-42]` 中所示的读取程序。

```
33  #include <iostream>
34  #include <libpmemobj++/pool.hpp>
35  #include <libpmemobj++/persistent_ptr.hpp>

37  using namespace std;
38  namespace pobj = pmem::obj;

40  struct header_t {
41      uint32_t counter;
42      uint8_t reserved[60];
43  };
44  struct record_t {
45      char name[63];
46      char valid;
47  };
48  struct root {
49      pobj::persistent_ptr<header_t> header;
50      pobj::persistent_ptr<record_t> records;
51  };

53  pobj::pool<root> pop;

55  int main(int argc, char *argv[]) {

57      pop = pobj::pool<root>::open("/mnt/pmem/file",
58                                   "RECORDS");
59      auto proot = pop.root();
60      pobj::persistent_ptr<header_t> header
61          = proot->header;
62      pobj::persistent_ptr<record_t> records
63          = proot->records;

65      for (uint8_t i = 0; i < header->counter; i++) {
66          if (records[i].valid < 1 || records[i].valid > 2)
68              return 1; // 数据结构损坏 (data struc. corrupted)
69      }

71      pop.close();
72      return 0; // 一切正常 (everything ok)
73  }
```

清单 12-42 检查清单 12-38 中写入的数据结构的一致性

`清单[12-42]` 中的程序会遍历所有预期应已正确写入持久内存的记录（第 65-69 行）。它检查每条记录的 `valid` 标志位，该标志位应为 `1` 或 `2` 才表示记录正确（第 66 行）。如果检测到问题，检查程序将返回 1，指示数据损坏。

`清单[12-43]` 展示了分析该程序的三步流程：

1.  在 `/mnt/pmem/file` 上创建一个对象类型持久内存池（即内存映射文件），大小为 100MiB，并将内部布局命名为 "RECORDS"。
2.  使用 `pmemcheck` Valgrind 工具在程序运行时记录数据和调用栈。
3.  `pmreorder` 工具使用 `ReorderFull` 引擎处理来自 `pmemcheck` 的输出文件 `store.log`，以生成最终报告。

```
$ pmempool create obj --size=100M --layout=RECORDS /mnt/pmem/file
$ valgrind --tool=pmemcheck -q --log-stores=yes --log-stores-stacktraces=yes --log-stores-stacktraces-depth=2 --print-summary=yes --log-file=store.log ./listing_12-38
$ pmreorder -l store.log -o output_file.log -x PMREORDER_TAG=NoReorderNoCheck -r ReorderFull -c prog -p ./listing_12-38
```

清单 12-43 首先，为清单 12-38 创建一个内存池。然后，运行 pmemcheck 以获取清单 12-38 发出的所有存储和刷新操作的详细日志。最后，使用 ReorderFull 引擎运行 pmreorder


好的，作为一名高级文档工程师和翻译员，我将严格遵循您提供的注意事项和示例格式，将给定的英文文本准确、专业地翻译成中文。


`pmreorder`各选项的含义如下：

-   `-l store_log.log`：由`pmemcheck`生成的输入文件，包含应用程序发出的所有存储（store）和刷新（flush）操作。
-   `-o output_file.log`：输出文件，包含乱序分析结果。
-   `-x PMREORDER_TAG=NoReorderNoCheck`：为被标签`PMREORDER_TAG`（参见清单 12-38 第 66-87 行）包围的代码分配`NoReorderNoCheck`引擎。这样做是为了将分析重点仅集中在循环上（清单 12-38 第 89-105 行）。
-   `-r ReorderFull`：设置初始重排序引擎。在我们的案例中，即`ReorderFull`。
-   `-c prog`：一致性检查器类型。可以是`prog`（程序）或`lib`（库）。
-   `-p ./checker`：一致性检查器。

打开生成的文件`output_file.log`，您应该会看到类似清单 12-44 中的条目，这些条目突出显示了代码中检测到的不一致性和问题。

```
WARNING:pmreorder:File /mnt/pmem/file inconsistent
WARNING:pmreorder:Call trace:
Store [0]:
by  0x401D0C: main (listing_12-38.cpp:91)
Listing 12-44
Content from "output_file.log" generated by pmreorder showing a detected inconsistency during the out-of-order analysis
```

报告指出问题位于`listing_12-38.cpp`写入程序的第 91 行。要修复`listing_12-38.cpp`，请将计数器递增操作移到记录中所有数据已完全刷新到持久化介质之后。清单 12-45 显示了修正后的代码部分。

```
86      for (uint8_t i = 0; i < SOME_MAX; i++) {
87          // PMREORDER_TAG begin
88          popmemcpy(&persistent_arr[i], ...
...
94          // PMREORDER_TAG end
95          counter++;
96      }
Listing 12-45
Fix Listing 12-38 by moving the incrementation of the counter to the end of the loop (line 95)
```

## 总结

本章介绍了每种工具的含义并描述了如何使用它们。在开发周期早期发现错误可以节省后期调试复杂代码的大量时间。本章介绍了三个宝贵的工具——`Persistence Inspector`、`pmemcheck`和`pmreorder`——持久内存程序员会希望将它们集成到开发和测试周期中以检测问题。我们演示了这些工具在检测许多不同类型常见编程错误方面的有效性。

持久内存开发工具包（`PMDK`）使用此处描述的工具来确保每个版本在发布前都经过充分验证。这些工具紧密集成到`PMDK`的持续集成（`CI`）开发周期中，因此您可以快速捕获并修复问题。

![Creative Commons](https://creativecommons.org/licenses/by/4.0)

**开放获取** 本章根据知识共享署名 4.0 国际许可证 (http://creativecommons.org/licenses/by/4.0/) 的条款进行许可，该条款允许在任何媒介或格式中使用、共享、改编、分发和复制，前提是您给予原作者和来源适当的署名，提供指向知识共享许可证的链接，并指明是否进行了修改。

本章中的图像或其他第三方材料包含在本章的知识共享许可证中，除非在材料的署名行中另有说明。如果材料未包含在本章的知识共享许可证中，并且您计划中的使用未被法律法规允许或超出允许范围，您将需要直接从版权所有者处获得许可。

