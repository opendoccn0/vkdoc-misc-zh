# 20. 标准库集合

在本章中，你将学会：

* 如何测量 Rust 代码不同部分的执行耗时
* 性能因素如何建议使用多种类型的集合
* 针对各种操作哪种集合是最佳选择：顺序遍历、两端插入和删除、移除最大项、搜索、按键搜索、保持元素有序

## 集合

数组、向量、结构体、元组结构体、元组和枚举是数据成员可以包含其他多个对象的数据类型。然而，对于结构体、元组结构体、元组和枚举，在类型声明和对象构造中，都必须为每个包含的对象指定特定的子句，因此它们不适合用来存放数百个对象。相反，数组和向量是可以包含大量对象的数据类型，即使它们通过简单的公式定义和实例化。这类对象被称为“集合”。

在许多情况下，数组和向量是最优的集合：它们内存使用高效、遍历速度快、能有效利用 CPU 缓存，并且允许通过整数偏移量（或索引）进行快速直接访问。然而，对于某些操作，它们效率明显低下，因此在这种情况下，使用其他类型的集合更为合适。Rust 标准库提供了多种集合类型：`VecDeque<T>`、`LinkedList<T>`、`BinaryHeap<T>`、`BTreeSet<T>`、`BTreeMap<K,V>`、`HashSet<T>` 和 `HashMap<K,V>`。

谈到集合，数组是一个特殊情况，因为它们完全在栈上分配，并且在编译时大小就已确定。所有其他集合（包括向量）都包含数量可变的元素，它们在栈上存储一个固定长度的头部，而数据（如果有）则分配在堆上。我们将它们称为“动态大小集合”。

## 测量执行时间

由于集合的选择很大程度上取决于其性能，这里我们稍作偏离，看看如何精确测量 Rust 代码不同部分的耗时。

性能对所有软件开发人员都很重要。然而，使用高级语言编程的人通常考虑一个命令花费多少毫秒或多少秒，而使用像 Rust 这样的低级语言编程的人则经常考虑单个函数花费多少微秒甚至纳秒。

在 Rust 标准库中，有一些函数可以精确测量两个代码点之间经过的时间：

```rust
use std::time::Instant;
fn elapsed_ms(t1: Instant, t2: Instant) -> f64 {
    let t = t2 - t1;
    t.as_secs() as f64 * 1000.
    + t.subsec_nanos() as f64 / 1e6
}
let time0 = Instant::now();
for i in 0..10_000 {
    println!("{}", i);
}
let time1 = Instant::now();
println!("{}", elapsed_ms(time0, time1));
```

这个程序首先会打印从 0 到 9999 的所有整数，然后打印打印这些数字所花费的毫秒数。

当然，这个时间取决于所用计算机的性能、操作系统、终端模拟器程序，以及 Rust 编译器使用的优化级别。

事实上，在本书的开头，我们看到编译 Rust 程序只需编写 `rustc` 命令，后跟源文件名，无需任何其他参数。然而，这样的命令不会激活编译器优化，因此生成的机器码适合调试，但效率并非最优。

如果你关心性能，应该激活编译器优化。这可以通过命令行选项 `-O`（它是字母 O，不是数字 0）来激活。如果省略此选项，所有优化都将被禁用。

因此，在本章中，假设示例是通过以下命令行编译的：

```bash
rustc -O main.rs
```

如果回到前面的例子，你会注意到首先定义了函数 `elapsed_ms`。它接收两个类型为 `Instant` 的参数，表示时间点，并返回从第一个时间点到第二个时间点经过的毫秒数。

在本章的所有内容中，假设每个程序都从这样的函数定义开始，为了简洁，示例中将不再重复。

要测量时间，应调用 `Instant` 类型的 `now` 函数。此类型是 Rust 标准库的一部分。每次调用 `now` 都会返回当前的时间点。然后，如果你调用 `elapsed_ms` 函数并向其传递两个时间点，就能得到它们之间的时间间隔（以毫秒和毫秒小数为单位）。

## 执行任意插入与删除操作

现在让我们回到集合的操作上。

以下程序非常高效：

```rust
const SIZE: usize = 100_000_000;
let t0 = Instant::now();
let mut v = Vec::with_capacity(SIZE);
let t1 = Instant::now();
for i in 0..SIZE {
    v.push(i);
}
let t2 = Instant::now();
for _ in 0..SIZE {
    v.pop();
}
let t3 = Instant::now();
print!("{} {} {}", elapsed_ms(t0, t1),
    elapsed_ms(t1, t2), elapsed_ms(t2, t3));
```

记得添加 `elapsed_ms` 函数的声明，并且编译时指定 `-O` 选项。

该程序将打印三个数字，具体数值取决于计算机、操作系统，甚至可能取决于编译器的版本。

一个可能的结果是：`0.002667 454.516057 87.302678`。

这意味着，创建一个能容纳一亿个 `usize` 对象（在 64 位系统中占用 800 MB 空间）的向量，耗时不到三微秒；在不重新分配内存的情况下，向该空间存入一亿个值，耗时不到半秒；而从一个接一个地移除所有这些数字（从最后一个开始），耗时不到十分之一秒。

相反，以下程序则非常低效：

```rust
const SIZE: usize = 100_000;
let t0 = Instant::now();
let mut v = Vec::with_capacity(SIZE);
let t1 = Instant::now();
for i in 0..SIZE {
    v.insert(0, i);
}
let t2 = Instant::now();
for _ in 0..SIZE {
    v.remove(0);
}
let t3 = Instant::now();
print!("{} {} {}", elapsed_ms(t0, t1),
    elapsed_ms(t1, t2), elapsed_ms(t2, t3));
```

它可能打印出：`0.00178 2038.879344 2029.447851`。

首先请注意，这次只处理了十万个元素，是上一个例子处理量的千分之一。

创建这个 800KB 大小的向量，耗时不到两微秒；但是，从向量开头插入十万个元素，却耗时超过两秒，而从头开始移除这些元素同样也耗时数秒。因此，这种插入操作看起来比上一个例子慢了四千多倍，而这种删除操作则比上一个例子慢了超过两万倍。

产生如此耗时差异的原因很容易解释。

要在容量充足的向量末尾添加一个元素，你只需要检查是否有足够空间，将元素复制到向量缓冲区中，然后增加元素计数即可。对于 `usize` 类型，在用于测量这些时间的计算机上，这一过程耗时不到五纳秒，其中还包括将迭代器移动到下一个元素的时间。

要从非空向量的末尾移除一个元素，你只需要检查向量是否为空，然后递减元素计数即可。这耗时不到一纳秒。

相反，要在向量开头插入一个元素，首先你需要将向量中所有已存在的元素向后移动一个位置，以便为新元素腾出第一个位置。在循环开始时，这种移动很快，但随着元素数量的增长，在向量开头插入一个元素所花费的时间也随之增长。

类似地，要移除第一个元素，你必须移动除第一个元素之外的所有元素，因为第一个元素将被第二个元素覆盖。

使用计算复杂性理论的符号，我们可以说，在向量末尾插入和删除一个元素具有 `O(K)` 复杂度，这是一个常数复杂度；而在一个已包含 `N` 个元素的向量开头插入和删除一个元素，则具有 `O(N)` 复杂度，这是一个线性复杂度。

如果插入和删除操作并非在真正开头，而是在某个中间位置，性能会好一些，但仍远慢于在末尾的插入和删除操作。

### 队列

如果你只需要在向量的开头进行插入和删除操作，那么将向量重新设计为倒序就足够了，这样这些操作将应用于向量的末尾。

相反，如果你需要在开头和末尾都进行插入或删除操作，那么 `Vec` 类型就不是最优的集合了。一个典型的例子是队列，元素从末尾插入并从开头取出（反之亦然）：

```rust
const SIZE: usize = 40_000;
let t0 = Instant::now();
let mut v = Vec::new();
for i in 0..SIZE {
    v.push(i);
    v.push(SIZE + i);
    v.remove(0);
    v.push(SIZE * 2 + i);
    v.remove(0);
}
let t1 = Instant::now();
while v.len() > 0 {
    v.remove(0);
}
let t2 = Instant::now();
print!("{} {}", elapsed_ms(t0, t1), elapsed_ms(t1, t2));
```

这可能打印出：`561.189636 276.056133`。

第一个计时代码段创建了一个空向量，然后，重复四万次，在向量末尾插入三个数字，并从开头取出两个元素。第二个代码段从开头取出所有剩余元素。第一部分耗时约半秒，第二部分耗时约四分之一秒。实际上，几乎所有时间都花在了取出操作上，因为插入操作非常快。

我们可以尝试总是从开头插入，从末尾取出：

```rust
const SIZE: usize = 40_000;
let t0 = Instant::now();
let mut v = Vec::new();
for i in 0..SIZE {
    v.insert(0, i);
    v.insert(0, SIZE + i);
    v.pop();
    v.insert(0, SIZE * 2 + i);
    v.pop();
}
let t1 = Instant::now();
while v.len() > 0 {
    v.pop();
}
let t2 = Instant::now();
print!("{} {}", elapsed_ms(t0, t1), elapsed_ms(t1, t2));
```

这可能打印出：`790.365012 0.000112`。

现在插入操作很慢，而移除操作几乎不花时间。确实，第二个只包含移除操作的代码段花费了几纳秒。

然而，两段时间之和并没有太大改善。

现在，让我们使用 `VecDeque` 类型来代替 `Vec` 类型：

```rust
const SIZE: usize = 40_000;
let t0 = Instant::now();
let mut vd = std::collections::VecDeque::new();
for i in 0..SIZE {
    vd.push_back(i);
    vd.push_back(SIZE + i);
    vd.pop_front();
    vd.push_back(SIZE * 2 + i);
    vd.pop_front();
}
let t1 = Instant::now();
while vd.len() > 0 {
    vd.pop_front();
}
let t2 = Instant::now();
print!("{} {}", elapsed_ms(t0, t1), elapsed_ms(t1, t2));
```

这可能打印出：`0.40793 0.050257`。

与之前的时间相比，差异是巨大的。事实上，整个程序耗时不到半毫秒，而使用向量的版本耗时约 800 毫秒。

请注意，虽然 `Vec` 类型是自动导入到当前命名空间的，但 `VecDeque` 类型，就像其他集合的类型一样，必须显式限定。

`VecDeque` 这个名字是“类向量的双端队列”的缩写。“队列”一词意味着“一种顺序集合，元素从一端插入，从另一端取出”。“双端”的性质意味着元素可以在两端插入和取出，而没有任何性能损失。最后，“类向量”的特性意味着可以通过整数偏移量访问它，类似于数组和向量。

要向向量（vector）的末尾插入或移除元素，可以使用简单的 `push` 和 `pop` 这两个词，无需指定插入或提取的位置，因为默认该位置就是末尾——这也是此类操作最高效的唯一位置。而队列（queue）需要同时处理两端，因此推荐的插入函数分别是用于在开头插入的 `push_front` 和用于在末尾插入的 `push_back`；同理，推荐的移除函数分别是用于从开头移除的 `pop_front` 和用于从末尾移除的 `pop_back`。此外，`VecDeque` 类型也支持 `insert` 和 `remove` 函数，但不推荐使用，因为与向量类似，这些函数可能效率低下。

既然队列如此高效，为什么不总是用它来替代向量呢？

原因在于，对于向量最常用的操作——遍历和直接访问——向量要快出一个常数因子。

```rust
const SIZE: usize = 40_000;
let mut v = Vec::new();
let mut vd = std::collections::VecDeque::new();
let t0 = Instant::now();
for i in 0..SIZE {
    v.push(i);
}
let t1 = Instant::now();
for i in 0..SIZE {
    vd.push_back(i);
}
let mut count = 0;
let t2 = Instant::now();
for i in v.iter() {
    count += i;
}
let t3 = Instant::now();
for i in vd.iter() {
    count += i;
}
let t4 = Instant::now();
print!("{} {} {} {} {}", count,
    elapsed_ms(t0, t1), elapsed_ms(t1, t2),
    elapsed_ms(t2, t3), elapsed_ms(t3, t4));
```

这段代码可能输出：`1599960000 0.230073 0.203979 0.013144 0.035295`。

这意味着，在集合末尾插入每个元素时，`Vec` 和 `VecDeque` 集合类型的性能几乎相同，`VecDeque` 略占优势；但在遍历整个集合时，`Vec` 的速度要快两倍以上。

### 链表

在某些应用中，需要频繁地在中间位置插入和移除元素。在这种情况下，向量和队列执行此类操作的效率都不高。因此，如果你有这样的需求，可以改用另一种集合：`LinkedList`。

不过，如果你需要对集合执行批量操作，例如添加、移除或移动大量元素，那么使用 `Vec` 或 `VecDeque` 并创建一个新的临时集合，然后用该临时集合替换原集合会更高效。

`LinkedList` 的使用应仅限于那些在中间位置进行插入和删除的操作频率与读取访问频率大致相当的特殊情况。

### 二叉堆

还有另一种访问集合的方式，即所谓的“优先队列”。它只使用两种函数：一个用于插入元素，另一个用于提取元素；但每个元素都有一个优先级值，提取元素的函数必须获取集合中值最大的那个元素。使用向量，可以通过以下代码实现这种功能：

```rust
fn add(v: &mut Vec<i32>, a: i32) {
    v.push(a);
    v.sort();
}
let a = [48, 18, 20, 35, 17, 13, 39,
         12, 42, 33, 29, 27, 50, 16];
let mut v = Vec<i32>::new();
for i in 0..a.len() / 2 {
    add(&mut v, a[i * 2]);
    add(&mut v, a[i * 2 + 1]);
    print!("{} ", v.pop().unwrap());
}
while ! v.is_empty() {
    print!("{} ", v.pop().unwrap());
}
```

这将输出：`"48 35 20 39 42 33 50 29 27 18 17 16 13 12"`。

数组 `a` 用作数字提供源。它的 14 个数字在第一个循环的 7 次迭代中每次处理两个。每次迭代，数组中的两个数字被传递给 `add` 函数，该函数将元素插入向量。然后，从向量中提取最后一个元素并打印。程序的最后一条语句反复提取并打印向量的最后一个元素，直到向量为空。

每次向向量添加一个值后，都会对向量重新排序，以确保值始终按升序排列。这保证了提取的值始终是集合中包含的最大值。

使用向量也能获得相同的结果，只需在每次提取前对向量进行排序即可：

```rust
fn extract(v: &mut Vec<i32>) -> Option<i32> {
    v.sort();
    v.pop()
}
let a = [48, 18, 20, 35, 17, 13, 39,
         12, 42, 33, 29, 27, 50, 16];
let mut v = Vec<i32>::new();
for i in 0..a.len() / 2 {
    v.push(a[i * 2]);
    v.push(a[i * 2 + 1]);
    print!("{} ", extract(&mut v).unwrap());
}
while ! v.is_empty() {
    print!("{} ", extract(&mut v).unwrap());
}
```

这两个版本都有频繁调用 `sort` 函数的缺点，成本很高。

以下版本性能相当，但速度快得多：

```rust
let a = [48, 18, 20, 35, 17, 13, 39,
         12, 42, 33, 29, 27, 50, 16];
let mut v = std::collections::BinaryHeap::new();
for i in 0..a.len() / 2 {
    v.push(a[i * 2]);
    v.push(a[i * 2 + 1]);
    print!("{} ", v.pop().unwrap());
}
while ! v.is_empty() {
    print!("{} ", v.pop().unwrap());
}
```

正如你所见，二叉堆的使用方式与向量类似，都通过调用 `push` 和 `pop` 函数；但在向量中，`pop` 函数提取的是集合中最后插入的元素，而在二叉堆中，`pop` 函数提取的是集合中值最大的元素。

关于实现，这里可以说明：无论是添加元素还是移除元素，都会移动一些元素，以确保最后一个元素始终是最大值；而其他元素则不必保持有序。

## 有序集合与无序集合

集合的另一种使用方式是仅在元素尚未包含在集合中时才插入该元素。这实现了数学中集合的概念。实际上，在数学中，说一个元素在集合中出现多次是没有意义的。

使用向量实现这种插入方式的一种方法是：每次插入时扫描整个向量，仅在未找到该元素时才将其插入。当然，这种算法效率低下。

有几种技术可以创建一个仅在元素尚未包含时才高效插入的集合，也就是实现无重复元素的集合概念。

存储任意对象最高效的技术使用一种名为“哈希表”的数据结构，因此这类集合被称为 `HashSet`。

然而，这种集合有一个缺点：其元素未排序。如果需要有序元素，可以使用一种基于名为“B 树”的数据结构的集合，因此它被称为 `BTreeSet`：

```rust
let arr = [6, 8, 2, 8, 4, 9, 6, 1, 8, 0];
let mut v = Vec::new();
let mut hs = std::collections::HashSet::new();
let mut bs = std::collections::BTreeSet::new();
for i in arr.iter() {
    v.push(i);
    hs.insert(i);
    bs.insert(i);
}
print!("Vec:");
for i in v.iter() { print!(" {}", i); }
println!(". {:?}", v);
print!("HashSet :");
for i in hs.iter() { print!(" {}", i); }
println!(". {:?}", hs);
print!("BTreeSet:");
for i in bs.iter() { print!(" {}", i); }
println!(". {:?}", bs);
```

这将输出：

```
Vec: 6 8 2 8 4 9 6 1 8 0. [6, 8, 2, 8, 4, 9, 6, 1, 8, 0]
HashSet : 8 2 9 6 4 0 1. {8, 2, 9, 6, 4, 0, 1}
BTreeSet: 0 1 2 4 6 8 9. {0, 1, 2, 4, 6, 8, 9}
```

如你所见，`Vec` `v` 集合包含所有 10 个插入的元素，并按插入顺序排列；而 `HashSet` `hs` 集合和 `BTreeSet` `bs` 集合仅包含 7 个元素，因为两个 6 中只保留一个，三个 8 中也只保留一个。此外，`bs` 集合是有序的，而 `hs` 集合的顺序是随机的。每次运行都可能产生不同的顺序。

关于性能：

```rust
const SIZE: i32 = 40_000;
fn ns_per_op(t1: Instant, t2: Instant) -> f64 {
    elapsed_ms(t1, t2) / SIZE as f64 * 1_000_000.
}
let mut v = Vec::new();
let mut hs = std::collections::HashSet::new();
let mut bs = std::collections::BTreeSet::new();
let t0 = Instant::now();
for i in 0..SIZE { v.push(i); }
let t1 = Instant::now();
for i in 0..SIZE { hs.insert(i); }
let t2 = Instant::now();
for i in 0..SIZE { bs.insert(i); }
let t3 = Instant::now();
for i in 0..SIZE { if ! v.contains(&i) { return; } }
let t4 = Instant::now();
v.swap(10_000, 20_000);
v.sort();
let t5 = Instant::now();
for i in 0..SIZE {
    if v.binary_search(&i).is_err() { return; }
}
let t6 = Instant::now();
for i in 0..SIZE { if ! hs.contains(&i) { return; } }
let t7 = Instant::now();
for i in 0..SIZE { if ! bs.contains(&i) { return; } }
let t8 = Instant::now();
println!("Pushes in Vec: {}", ns_per_op(t0, t1));
println!("Insertions in HashSet: {}", ns_per_op(t1, t2));
println!("Insertions in BTreeSet: {}", ns_per_op(t2, t3));
println!("Linear search in Vec: {}", ns_per_op(t3, t4));
println!("Sort of Vec: {}", ns_per_op(t4, t5));
println!("Binary search in Vec: {}", ns_per_op(t5, t6));
println!("Search in HashSet: {}", ns_per_op(t6, t7));
println!("Search in BTreeSet: {}", ns_per_op(t7, t8));
```

这将输出：

```
Pushes in Vec: 6.4021
Insertions in HashSet: 139.214
Insertions in BTreeSet: 127.3047
Linear search in Vec: 17389.3111
Sort of Vec: 3.1132
Binary search in Vec: 47.7641
Search in HashSet: 36.5041
Search in BTreeSet: 56.2444
```

在 `Vec` 末尾插入一个数字需要 6 纳秒，而插入到 `HashSet` 或 `BTreeSet` 则需要大约 20 倍的时间。

在包含四万个元素的向量中顺序查找一个存在的数字，需要超过 17000 纳秒。然后对向量进行排序（实际上它已经有序，因此预先交换了两个元素，以使计时更真实）。使用二分查找算法在该有序向量中搜索，平均不到 50 纳秒就能找到一个元素。由此可见，如果插入操作远少于搜索操作，那么每次插入后对数组排序再使用二分查找会更高效。

在 `HashSet` 中查找一个数字大约需要 40 纳秒；而在 `BTreeSet` 中查找则需要大约 60 纳秒。

所有这些都发生在特定的平台上，针对特定类型的元素、特定数量的元素以及特定的操作序列。如果你改变其中任何一项，原本较慢的算法可能会变成最快的。

优化性能关键的数据结构的最佳方法如下：首先声明一个特征，该特征包含你的数据结构将提供给应用程序其余部分的所有操作。然后创建该特征最简单的可能实现，并在程序其余部分使用该特征及其方法。接着测量这些方法的性能是否足够好。如果足够好，则无需优化。否则，持续更改特征的实现，并测量应用程序的性能，直到找到令人满意的实现。

## 有序字典与无序字典

除了包含简单对象、可通过位置访问的集合之外，另一种常用的集合类型是“字典”，它是一种通过搜索键来访问的集合。

字典可以被视为键值对的集合，其特殊之处在于，查找操作并不是使用整个键值对，而仅使用键。因此，字典不能包含两个具有相同键的键值对，即使它们的值不同。

同样，这里也存在几种可能的算法，Rust 标准库提供了其中两种主要的算法，分别命名为 `HashMap` 和 `BTreeMap`。前者（类似于 `HashSet`）速度稍快，但不会对元素进行排序；后者速度较慢，但会按键对元素进行排序。

```rust
let arr = [(640, 'T'), (917, 'C'),
           (412, 'S'), (670, 'T'), (917, 'L')];
let mut v = Vec::new();
let mut hs = std::collections::HashMap::new();
let mut bs = std::collections::BTreeMap::new();
for &(key, value) in arr.iter() {
    v.push((key, value));
    hs.insert(key, value);
    bs.insert(key, value);
}
print!("Vec:");
for &(key, value) in v.iter() {
    print!(" {}: {},", key, value);
}
println!("\n    {:?}", v);
print!("HashMap:");
for (key, value) in hs.iter() {
    print!(" {}: {},", key, value);
}
println!("\n    {:?}", hs);
print!("BTreeMap:");
for (key, value) in bs.iter() {
    print!(" {}: {},", key, value);
}
println!("\n    {:?}", bs);
```

这段代码可能会输出：

```
Vec: 640: T, 917: C, 412: S, 670: T, 917: L,
    [(640, 'T'), (917, 'C'), (412, 'S'), (670, 'T'), (917, 'L')]
HashMap: 917: L, 412: S, 640: T, 670: T,
    {917: 'L', 412: 'S', 640: 'T', 670: 'T'}
BTreeMap: 412: S, 640: T, 670: T, 917: L,
    {412: 'S', 640: 'T', 670: 'T', 917: 'L'}
```

首先，请注意，调试打印这些集合得到的结果，与遍历这些集合并打印每个键值对得到的结果类似。

然后，请注意，在数组包含的元素中，值 `'T'` 出现了两次（在第一和第四对中），键 `917` 也出现了两次（在第二和第五对中）。当这些元素被插入到向量中时，它们显然都会被保留；但当它们被插入到字典中时，虽然允许重复的值，但不允许重复的键。因此，当插入键值对 `(917, 'L')` 时，它会替换字典中已有的键值对 `(917, 'C')`。

最后，请注意，在向量中，元素按插入顺序排列；在 `BTreeMap` 集合中，元素按键的顺序排列；在 `HashMap` 集合中，元素的顺序则是随机的。

它们的性能与对应的 `HashSet` 和 `BTreeSet` 集合相似。

### C++ 与 Rust 中的集合

了解 C++ 标准库的读者会发现，下表有助于将 C++ 集合与 Rust 集合对应起来。

对于某些 C++ 集合，Rust 中没有直接对应的集合。在这种情况下，会指出最相似的集合，并在其前面加上波浪号（`~`），以表示近似对应。这对于需要将一些 C++ 代码转换为 Rust 代码的人尤其有用。

| C++ | Rust |
| --- | --- |
| `array<T>` | `[T]` |
| `vector<T>` | `Vec<T>` |
| `deque<T>` | `VecDeque<T>` |
| `forward_list<T>` | `~ LinkedList<T>` |
| `list<T>` | `LinkedList<T>` |
| `stack<T>` | `~ Vec<T>` |
| `queue<T>` | `~ VecDeque<T>` |
| `priority_queue<T>` | `BinaryHeap<T>` |
| `set<T>` | `BTreeSet<T>` |
| `multiset<T>` | `~ BTreeMap<T,u32>` |
| `map<K,V>` | `BTreeMap<K,V>` |
| `multimap<K,V>` | `~ BTreeMap<K,(V,u32)>` |
| `unordered_set<T>` | `HashSet<T>` |
| `unordered_multiset<T>` | `~ HashMap<T,u32>` |
| `unordered_map<K,V>` | `HashMap<K,V>` |
| `unordered_multimap<K,V>` | `~ HashMap<K,(V,u32)>` |