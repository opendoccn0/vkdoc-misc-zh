# Diagnostic # 25: Overlapping regions registered in different transactions

---

`transaction`

`in /data/listing_12-28!main` at `listing_12-28.c:69` - `0xEB6`

`in /lib64/libc.so.6!__libc_start_main` at : - `0x223D3`

`in /data/listing_12-28!_start` at : - `0xB44`

`protects`

`memory region`

`in /data/listing_12-28!main` at `listing_12-28.c:73` - `0xF1F`

`in /lib64/libc.so.6!__libc_start_main` at : - `0x223D3`

`in /data/listing_12-28!_start` at : - `0xB44`

`overlaps with`

`memory region`

`in /data/listing_12-28!func` at `listing_12-28.c:55` - `0xDA8`

`in /lib64/libpthread.so.0!start_thread` at : - `0x7DCD`

`in /lib64/libc.so.6!__clone` at : - `0xFDEAB`

Analysis complete. 25 diagnostic(s) reported.

Listing 12-30

Generating a report with Intel Inspector – Persistence Inspector for code Listing 12-28

```
```

## 内存覆写（Memory Overwrites）

当对同一个持久内存位置的多次修改发生在该位置被持久化（即刷新，`flushed`）之前时，就会发生内存覆写。如果程序崩溃，这将是一个潜在的数据损坏源，因为持久变量的最终值可以是最后一次刷新与崩溃之间写入的任何一个值。重要的是要知道，如果代码设计如此，这可能不是一个问题。我们建议对短生命周期数据使用易失性变量，并且只在希望持久化数据时才写入持久变量。

考虑代码清单 12-31 中的代码，它在调用`flush()`（第 64 行）之前，向`main()`函数内的`data`变量写入了两次（第 62 和 63 行）。

```
33  #include 
34  #include 
35  #include 
36  #include 
37  #include 
38  #include 
40  void flush(const void *addr, size_t len) {
41      uintptr_t flush_align = 64, uptr;
42      for (uptr = (uintptr_t)addr & ~(flush_align - 1);
43              uptr < (uintptr_t)addr + len;
44              uptr += flush_align)
45          _mm_clflush((char *)uptr);
46  }
48  int main(int argc, char *argv[]) {
49      int fd, *data;
51      fd = open("/mnt/pmem/file", O_CREAT|O_RDWR, 0666);
52      posix_fallocate(fd, 0, sizeof(int));
54      data = (int *)mmap(NULL, sizeof(int),
55              PROT_READ | PROT_WRITE,
56              MAP_SHARED_VALIDATE | MAP_SYNC,
57              fd, 0);
58      VALGRIND_PMC_REGISTER_PMEM_MAPPING(data,
59                                         sizeof(int));
61      // writing twice before flushing
62      *data = 1234;
63      *data = 4321;
64      flush((void *)data, sizeof(int));
66      munmap(data, sizeof(int));
67      VALGRIND_PMC_REMOVE_PMEM_MAPPING(data,
68                                       sizeof(int));
69      return 0;
70  }
```

Listing 12-31

Example of persistent memory overwriting – variable `data` – before flushing

代码清单 12-32 展示了使用代码清单 12-31 中的代码通过`pmemcheck`生成的报告。要让`pmemcheck`查找覆写，我们必须使用`--mult-stores=yes`选项。

```
$ valgrind --tool=pmemcheck --mult-stores=yes ./listing_12-31
==25609== pmemcheck-1.0, a simple persistent store checker
==25609== Copyright (c) 2014-2016, Intel Corporation
==25609== Using Valgrind-3.14.0 and LibVEX; rerun with -h for copyright info
==25609== Command: ./listing_12-31
==25609==
==25609==
==25609== Number of stores not made persistent: 0
==25609==
==25609== Number of overwritten stores: 1
==25609== Overwritten stores before they were made persistent:
==25609== [0]    at 0x400962: main (listing_12-31.c:62)
==25609==       Address: 0x4023000      size: 4 state: DIRTY
==25609== ERROR SUMMARY: 1 errors
```

Listing 12-32

Running `pmemcheck` with Listing 12-31

`pmemcheck`报告我们存在覆写存储。我们可以通过以下方式解决此问题：如果忘记了刷新，可在两次写入之间插入一个刷新指令；如果该存储对应的是短生命周期数据，则将其中一个存储移至易失性数据。

在本书出版时，Persistence Inspector 不支持检查覆写存储。如您所见，Persistence Inspector 不会将缺失刷新视为问题，除非存在写入依赖关系。此外，它不认为这是性能问题，因为在短时间内对同一变量进行写入很可能会命中 CPU 缓存，从而使 DRAM 和持久内存之间的延迟差异变得无关紧要。

## 不必要的刷新

刷新操作应当谨慎执行。检测不必要的刷新（例如冗余刷新）有助于提升代码性能。清单 12-33 中的代码在第 64 行展示了对 `flush()` 函数的冗余调用。

```c
33  #include
34  #include
35  #include
36  #include
37  #include
38  #include
40  void flush(const void *addr, size_t len) {
41      uintptr_t flush_align = 64, uptr;
42      for (uptr = (uintptr_t)addr & ~(flush_align - 1);
43              uptr < (uintptr_t)addr + len;
44              uptr += flush_align)
45          _mm_clflush((char *)uptr);
46  }
48  int main(int argc, char *argv[]) {
49      int fd, *data;
51      fd = open("/mnt/pmem/file", O_CREAT|O_RDWR, 0666);
52      posix_fallocate(fd, 0, sizeof(int));
```

## 持久内存编程示例与分析

以下代码展示了对持久内存变量的冗余刷新操作。

```c
54      data = (int *)mmap(NULL, sizeof(int),
55              PROT_READ | PROT_WRITE,
56              MAP_SHARED_VALIDATE | MAP_SYNC,
57              fd, 0);
59      VALGRIND_PMC_REGISTER_PMEM_MAPPING(data,
60                                         sizeof(int));
62      *data = 1234;
63      flush((void *)data, sizeof(int));
64      flush((void *)data, sizeof(int)); // 额外的刷新操作
66      munmap(data, sizeof(int));
67      VALGRIND_PMC_REMOVE_PMEM_MAPPING(data,
68                                       sizeof(int));
69      return 0;
70  }
```
清单 12-33：持久内存变量冗余刷新的示例

我们可以使用 `pmemcheck` 通过 `--flush-check=yes` 选项来检测冗余刷新，如清单 12-34 所示。

```
$ valgrind --tool=pmemcheck --flush-check=yes ./listing_12-33
==104125== pmemcheck-1.0, a simple persistent store checker
==104125== Copyright (c) 2014-2016, Intel Corporation
==104125== Using Valgrind-3.14.0 and LibVEX; rerun with -h for copyright info
==104125== Command: ./listing_12-33
==104125==
==104125==
==104125== Number of stores not made persistent: 0
==104125==
==104125== Number of unnecessary flushes: 1
==104125== [0]    at 0x400868: flush (emmintrin.h:1459)
==104125==    by 0x400989: main (listing_12-33.c:64)
==104125==      Address: 0x4023000      size: 64
==104125== ERROR SUMMARY: 1 errors
```
清单 12-34：使用清单 12-33 运行 `pmemcheck`

为了展示 Persistence Inspector，清单 12-35 中的代码包含了一个写入依赖，这与我们在清单 12-19 中对清单 12-11 所做的处理类似。额外的刷新操作发生在第 65 行。

```c
33  #include
34  #include
35  #include
36  #include
37  #include
38  #include
40  void flush(const void *addr, size_t len) {
41      uintptr_t flush_align = 64, uptr;
42      for (uptr = (uintptr_t)addr & ~(flush_align - 1);
43              uptr < (uintptr_t)addr + len;
44              uptr += flush_align)
45          _mm_clflush((char *)uptr);
46  }
48  int main(int argc, char *argv[]) {
49      int fd, *ptr, *data, *flag;
51      fd = open("/mnt/pmem/file", O_CREAT|O_RDWR, 0666);
52      posix_fallocate(fd, 0, sizeof(int) * 2);
54      ptr = (int *) mmap(NULL, sizeof(int) * 2,
55              PROT_READ | PROT_WRITE,
56              MAP_SHARED_VALIDATE | MAP_SYNC,
57              fd, 0);
58      data = &(ptr[1]);
59      flag = &(ptr[0]);
61      *data = 1234;
62      flush((void *) data, sizeof(int));
63      *flag = 1;
64      flush((void *) flag, sizeof(int));
65      flush((void *) flag, sizeof(int)); // 额外的刷新操作
67      munmap(ptr, 2 * sizeof(int));
68      return 0;
69  }
```
清单 12-35：含有写入依赖的持久内存写入示例。该代码对标志变量执行了一次额外刷新

清单 12-36 使用了清单 12-15 中的同一个 `reader` 程序来展示 Persistence Inspector 的分析结果。和之前一样，我们首先从 `writer` 程序收集数据，然后从 `reader` 程序收集数据，最后运行报告以识别任何问题。

```
$ pmeminsp cb -pmem-file /mnt/pmem/file -- ./listing_12-35
++ Analysis starts
++ Analysis completes
++ Data is stored in folder "/data/.pmeminspdata/data/listing_12-35"
$ pmeminsp ca -pmem-file /mnt/pmem/file -- ./listing_12-15
++ Analysis starts
data = 1234
++ Analysis completes
++ Data is stored in folder "/data/.pmeminspdata/data/listing_12-15"
$ pmeminsp rp -- ./listing_12-35 ./listing_12-15
#=============================================================
```