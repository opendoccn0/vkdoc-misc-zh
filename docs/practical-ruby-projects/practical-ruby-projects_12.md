# ➤ [1, 7, 17]
```

太棒了。有一个明显的快速修复：缓存先前的结果，避免对给定硬币集合进行不必要的昂贵模拟。诚然，第一次结果不能保证具有“代表性”，但在穷举搜索中，您对每种组合只运行一次模拟，因此这并非新的误差。

以下是记忆`fitness`方法的方式。首先在子类化时创建一个名为`CACHE`的类常量，并添加一个辅助方法来访问它。类常量通常很有用，因为每个子类可以拥有自己独立的常量，而类变量（写作`@@cache`）会在继承树中共享。

```ruby
class ChangeGenome
  def self.given(prices, purchases, number_of_coins, bits_per_coin)
    bits = (number_of_coins - 1) * bits_per_coin
    subclass = self.sized(bits)
    subclass.const_set(:PRICES, prices)
    subclass.const_set(:PURCHASES, purchases)
    subclass.const_set(:NUMBER_OF_COINS, number_of_coins - 1)
    subclass.const_set(:BITS_PER_COIN, bits_per_coin)
    subclass.const_set(:CACHE, {})
    return subclass
  end

  def cache
    self.class::CACHE
  end
end
```

然后您可以调整`fitness`方法以使用缓存：

```ruby
class ChangeGenome
  def fitness
    coins = denoms
    if ! cache.key?(coins)
      sim = ChangeSimulator.new(self.class::PRICES, *coins)
      cache[coins] = 1/sim.run(self.class::PURCHASES)
    end
    return cache[coins]
  end
end
```

在大小为 10 的种群、大小为 7 的幸存者种群、每个硬币 6 位、3 个硬币、共 20 次迭代的条件下运行 400 次购买，无缓存时耗时 1 分 41 秒，使用缓存后在我的笔记本电脑上降至 41 秒。不错的性能提升！

## 查看结果

以下所有结果均通过每次模拟 400 次购买、每个硬币 6 位、种群大小为 20、幸存者种群为 15 获得。

在上一章中，您充分探索了最优三硬币问题。由于每次模拟的价格列表是随机的，无法保证找到了“唯一正确答案”。但为了便于比较，我重新对三硬币问题进行了穷举检查。耗时 36 分钟，选出了硬币组合（1, 14, 22），平均口袋重量为 4.98。与此同时，简单的 50 轮遗传算法选出了硬币组合（1, 15, 19），平均口袋重量为 5.06，但仅耗时 17 秒！

此外，五硬币模拟（之前因强度过高无法运行）现在可以在合理时间内探索。在 50 次迭代中，得出了硬币组合（1, 4, 11, 16, 49），平均口袋重量为 3.31，耗时 3 分 15 秒。作为对比，我重写了穷举搜索，仅按需生成排列，让它运行相同时间。这种部分穷举搜索选出了（1, 2, 4, 19, 30），平均重量为 3.50，较大。

请对这些结果持保留态度，因为随机化价格列表有时会导致结果无法直接比较。但这希望解释了遗传算法为何如此有用！

## 进一步改进

您还可以做很多事情来调整算法。以下是一些可以尝试的技巧。

### 处理无效基因组

您确实希望解决无效基因组的问题。令人沮丧的是，只能解决面值高达 65 的硬币问题。如果使用 7 位编码，您会有 128 种可能的编码，但只需要其中的 98 种（2 到 99）。

为了解决这个问题，您需要制定关于生成无效基因组时的策略。例如，可以允许无效基因组存在，但将其适应度设为 0。另一种选择是在生成时丢弃它们，重复繁殖直到生成有效基因组。或者，您可以尝试修正基因组，将其转换为有效编码。

不幸的是，每种策略都可能微妙地扭曲结果。惩罚任何特定基因组（特别是那些本身有效但非常接近无效基因组的基因组）的后代，会风险性地偏离附近空间的探索。这就是之前坚持使用 6 位范围的原因。由于产生的数值范围应该足够，可以避免这些偏差。但如果确实需要解决 2 到 99 之间的硬币面值，就必须处理使用全部 7 位带来的问题，并承担可能的偏差风险。

### 让亲本存活

一个有趣的变体是允许亲本存活到下一代。这保留了一些最佳基因组用于未来的繁殖轮次，从而更彻底地探索其周围空间。在算法中添加这种多代生存很容易。

以下是对`step`方法的直接修改：

```ruby
class GeneticAlgorithm
  def step
    survivors = fittest
    num_old = @population.size / 2
    num_new = @population.size - num_old

    population_old = (0...num_old).map{ survivors.random }
    population_new = (0...num_new).map do |i|
      parent = survivors.random
      parent.reproduce(survivors)
    end

    @population = population_old + population_new
    remember_best
    return @best
  end
end
```

在上述代码中，每个新种群的一半直接来自上一代，另一半属于新一代。

### 尝试格雷码

到目前为止，我理所当然地认为二进制数字系统是正确的。我还没有真正讨论使用标准无符号二进制编码的含义。简单的二进制编码并非唯一选择。还有其它方法可以将数字编码为比特。

其中一种系统名为格雷码，它具有一些非常有趣的特性。格雷码基于这样的理念：将数字加一或减一时，最多只需翻转一个比特。在实践中可以通过多种方式实现，但通常采用规则是：增加数字时，翻转能产生尚未使用表示的最“右”的比特（谈论最高有效位和最低有效位对格雷码具有欺骗性）。



# 格雷码与遗传算法

稍后我将解释为何这种单比特相邻性对遗传算法如此有利。但首先来看一些例子。以下是前七个格雷码数字（按前述方式生成）。在下列格雷码数字中，左侧比特为最低有效位：

| 十进制 | 二进制 | 格雷码 |
|--------|--------|--------|
| 0      | 000    | 000    |
| 1      | 001    | 001    |
| 2      | 010    | 011    |
| 3      | 011    | 010    |
| 4      | 100    | 110    |
| 5      | 101    | 111    |
| 6      | 110    | 101    |

看起来很奇怪，对吧？那么为什么格雷码对遗传算法如此重要？传统二进制编码的一个问题是数值之间存在某些数字壁垒。要在二进制补码表示中将 3 转换为 4，需要翻转三个比特。

由于在格雷码中到达下一个连续整数时永远无需翻转超过一个比特，这使得遗传算法更容易向更优解演进。但同时也会产生副作用——格雷码能使变异操作对数值产生剧烈改变。在二进制补码中，单次翻转能将 000 变为的最大值是 100（即 4）。但在格雷码中，你可以将 000 变为 100，这代表的是 7！

已有大量关于将格雷码与遗传算法结合使用的研究。要尝试使用格雷码需要做些什么？首先从继承久负盛名的`BitInt`类开始：

```ruby
class GrayBitInt < BitInt
  def from_gray
    bits = [0]
    indices = (0...bit_size).to_a.reverse
    indices.each{|i| bits.unshift((self[i] + bits.first) % 2) }
    bits.bits_to_int
  end
end
```

唯一新增的方法是`from_gray`。算法有点巧妙，但基本原理是：每一位（从最左侧（即二进制补码中的最高有效位）开始）等于原始表示中该位与先前转换结果位之和模 2（第一次迭代时先前位视为 0）。

我们来计算 10 的格雷码位。首先取最左侧的比特 1。将其与 0 相加（因是第一次迭代），再模 2（得到结果仅为 1 或 0）。因此第一位是 1。然后取下一个比特 0，与前一个结果位 1 相加。模 2 后得到 1。因此你的二进制补码表示是 11，十进制即为 3。

代码正是执行这一操作，但使用了一些技巧。首先初始化一个包含 0 的最终比特列表。后续将逐步在列表开头插入新比特，因此这个 0 相当于右侧填充的 0，对最终结果没有影响，但能简化对前一个结果位的引用。

接着生成所有位索引的逆序列表。每个索引值与前一个结果相加后模 2（与算法一致），然后使用 Ruby 数组的`unshift`方法将新比特插入列表开头。最后，将比特列表转换回整数并返回。

要使其生效，只需继承`GrayBitInt`类，并在为适应度计算解包每个基因组之前调用`from_gray`方法。繁殖、交叉和变异操作应在原始编码上进行。

```ruby
class ChangeGenome < GrayBitInt
  def unpack(starting, ending)
    value = from_gray
    num = ending - starting
    (0...num).inject(0) do |total, i|
      total + (value[starting + i] * (2**i))
    end
  end
end
```

仅此而已。当然，编码并非唯一需要改进的领域。

## 轮盘赌选择

遗传算法并非模拟生物进化，只是从中汲取灵感。算法对适应度的定义凸显了这一区别。在真实进化中，适应度是系统涌现出的属性。然而，这并不意味着不应向真实进化寻求改进。目前的一个问题是，我们在每轮中确定性地选择最优候选者。而在现实中，选择/生存过程存在显著更多的随机性。每轮淘汰所有适应度最低的基因组，会使算法失去一个重要的多样性来源，而多样性最终可能提供更优解。

轮盘赌选择是一种流行的补救方法。想象一个轮盘，将每个基因组分配到轮盘上与其适应度成比例的一部分。现在转动轮盘，但不用弹珠或指针，而是假设轮盘中心有任意数量的指针。这些指针之间等距分布，像星星或车轮辐条一样向外辐射。每次旋转都会选出一整组均匀分布的基因组。当然，被选中的概率与给定基因组的适应度（由其扇区大小表示）直接相关。

以下是轮盘赌选择的实现。它使用了两个辅助方法。`shuffle`方法随机重排元素列表，有助于避免排序偏差。

```ruby
module Enumerable
  def shuffle
    sort_by { rand }
  end

  def weighted_ranges
    total = 0.0
    ranges = map do |item|
      value = yield(item)
      start = total
      total += value
      [start, value, item]
    end
    return total, ranges
  end
end
```

`weighted_ranges`方法使用提供的代码块计算每个元素的值。然后组装一个三元组列表，每个三元组包含元素在轮盘上的起始位置、其长度以及元素本身。完成后，`total`变量恰好包含轮盘周长的尺寸。

```ruby
module Enumerable
  def roulette(n, &block)
    total, ranges = weighted_ranges(&block)
    pointer = rand * total
    interval = total / n
    selected = []
    while true
      ranges.each do |start, length, item|
        if start <= pointer && pointer < start + length
          selected.push(item)
          pointer = (pointer + interval) % total
        end
        return selected unless selected.size < n
      end
    end
  end
end
```

`roulette`方法使用计算出的范围，在轮盘上选取一个起点（`pointer`）。然后计算该指针与围绕轮盘中心均匀分布的其他虚拟指针之间的间距。最后，它循环遍历范围与值列表，直到找到与指针匹配的正确项。接着按间隔递增指针，寻找下一个选择对象。当构建完整列表后，将其返回。示例如下：

```ruby
[1, 2, 3, 4, 5, 6, 7].roulette(2){|x| x}
```

注意需要提供一个用于计算值的代码块。以下是将其集成到`GeneticAlgorithm`类所需的修改：

```ruby
class ChangeGenome
  def fittest(n=@selection_size)
    @population.roulette(@selection_size){|genome| genome.fitness }
  end
end
```

看出将其集成到系统中的便捷性了吗？遗传算法的有趣之处之一，就在于你可以进行的改进或定制化方案种类极其丰富。

### 总结

本章中，你实现了一个运行遗传算法的框架，还探索了如何使用 Ruby 整数实现基因组类，研究了实现交叉操作的各种方法，以及如何将问题领域编码到基因组中。

最重要的是，你将遗传算法应用于第 4 章中的找零问题，并将求解结果与暴力搜索的结果进行了比较。




然而，你只是触及了遗传算法的皮毛。如果你想了解更多，互联网上有许多优秀的论文可供参考。一个很好的起点是 `Darrell Whitley` 关于遗传算法的综述论文，题为《A Genetic Algorithm Tutorial》。

你可以在他的网站上找到这篇论文：`[www.cs.colostate.edu/~genitor/Pubs.html](http://www.cs.colostate.edu/~genitor/Pubs.html)`。

仍有大量的优化调整空间，包括从追踪和防止近亲繁殖到简单地避免引入重复项。你可以花几个小时摆弄你的算法，但当然，别忘了：核心目标是解决问题！

`911Xch07.qxd` 10/29/07 3:26 PM Page 222

`911Xch08.qxd` 10/29/07 3:41 PM Page 223

## 第 8 章

在 Ruby 中实现 Lisp

如今，似乎所有顶尖黑客都在谈论 `Lisp`。虽然实际使用 `Lisp` 的人并不多，但他们确实在讨论它。为什么？原因有很多。尽管 `Lisp` 历史悠久（它由 `John McCarthy` 于 1958 年发明！），但大多数 `Lisp` 实现具备程序员对现代语言所要求的所有特性，如垃圾回收和闭包。此外，`Lisp` 还拥有强大的同像性语法，这使得宏、代码生成和元编程变得异常简单。当然，它并非银弹，但学习 `Lisp` 可以是一次极佳的教育经历。

> **注意**：同像性（`Homoiconic`）意味着一种语言的语法由其自身的基本数据结构表示。例如，`Lisp` 的语法由符号和列表组成。

实现你自己的 `Lisp` 解释器是一个必经的历程。语言的许多精妙之处只有在深入其内部机制时才会显现。通常这个练习会在 `Lisp` 本身中完成，但除非它是你的主要语言，否则你未必能从中获得全部收益。既然你在读这本书，那么你很可能对 `Ruby` 相当熟悉。因此，我将打破传统，用 `Ruby` 来实现 `Lisp`。

在本章中，你将探索如何实现标准的 `Lisp` 数据类型，管理变量和环境，实现相互交织的 `eval` 和 `apply` 函数，为语言提供特殊形式，学习 `s-表达式`，编写基本的 `Lisp` 原语函数，构建对闭包和宏的支持，甚至让 `Ruby` 和 `Lisp` 能够轻松互操作！

如果听起来任务繁重，别担心！你将一步步地进行。完成后，你将拥有自己的 `Lisp`——更不用说一窥编程语言实现的世界。

---

`911Xch08.qxd` 10/29/07 3:41 PM Page 224

**学习 Lisp**

如果你还没有机会学习 `Lisp`，那么前方会有很多乐趣等着你。学习 `Lisp` 可能不会改变你的生活，但它确实很有趣。如果你需要一个起点，我建议从一种名为 `Scheme` 的方言开始。如今 `Lisp` 有几种变体，最流行的是 `Common Lisp` 和 `Scheme`。相应地，这些语言变体各自有各种实现，你可以下载并在自己的计算机上运行。

关于 `Lisp` 最有趣的书大概是《计算机程序的构造和解释（第二版）》，由 `Harold Abelson` 和 `Gerald Jay Sussman` 编写（MIT，1996），在黑客流行文化中简称 `SICP`。另一本有趣的书是 `Peter Seibel` 的《实用 Common Lisp》（Apress，2005），它以项目为导向的方式（类似于本书）处理 `Common Lisp` 方言。然而，这两本书都很厚，所以我在本章末尾包含了一份 `Lisp` 指南（见名为“Lisp 基础”的侧边栏）。

如果你对 `Lisp` 相当熟悉，请继续阅读。否则，你应该翻到语言概述部分。没有一些基本的 `Lisp` 知识，这一章可能会比较难懂！

**选择你的 Lisp 数据类型**

一个可工作的 `Lisp` 解释器实际上不需要太多数据类型。你最低限度需要符号（`symbols`）、`cons` 对（`constructs`）和函数。你可能还需要数字和字符串。虽然可以仅使用符号和 `cons` 对来实现数字和字符串，但由于你有方便的 `Ruby` 实现可用，直接借用它们即可。你也可以重用 `Ruby` 的符号，但你将需要自己实现 `cons` 对。

> **注意**：快速回顾一下符号。符号是某种文本的原型表示。`Ruby` 符号字面量以冒号为前缀且不可变。例如，虽然字符串 `"foo"` 是一个恰好包含单词 `"foo"` 的字符串，但符号 `:foo` 实际上代表了单词 `"foo"`。

**构建 Cons 对**

一个 *cons 对*（有时简称为 *cons*）只是一个值对，如图 8-1 所示。

你可以使用 `car` 函数获取 `cons` 对的第一个元素。你可以使用 `cdr` 函数获取 `cons` 对的另一个元素。`Cons` 对通过名为 `cons` 的函数创建。

![图 8-1](img/index-247_1.jpg)
![图 8-1](img/index-247_2.jpg)

---

`911Xch08.qxd` 10/29/07 3:41 PM Page 225

> **注意**：这些奇怪的名字是怎么回事？`cons` 只是“construct”（构造）的缩写。但 `car` 和 `cdr` 就有点奇怪了。它们是以 `IBM 704` 上用于检索机器字前半和后半部分的汇编指令命名的，`Lisp` 最初就是为 `IBM 704` 设计的。`car` 代表“Contents of Address of Register”（寄存器地址内容），`cdr` 代表“Contents of Decrement of Register”（寄存器减量内容）。

在 `Ruby` 中构建一个 `Cons` 类非常容易。

```ruby
class Cons
  attr_reader :car, :cdr

  def initialize(car, cdr)
    @car, @cdr = car, cdr
  end
end
```

以下是一些使用示例：

```ruby
c = Cons.new(1, 2)
c.car ➤ 1
c.cdr ➤ 2
```

**图 8-1.** *一个 cons 对指向两个值*

![图](img/index-248_1.jpg)
![图](img/index-248_2.jpg)
![图](img/index-248_3.jpg)
![图](img/index-248_4.jpg)
![图](img/index-248_5.jpg)
![图](img/index-248_6.jpg)

---

`911Xch08.qxd` 10/29/07 3:41 PM Page 226

```ruby
d = Cons.new(1, Cons.new(2, Cons.new(3, :nil)))
d.car ➤ 1
d.cdr ➤ #<Cons:0x32e810 @cdr=#<Cons:0x32e824 @cdr=:nil, @car=3>, @car=2>
d.cdr.car ➤ 2
d.cdr.cdr.cdr ➤ :nil
```

仔细看图 8-2。`Lisp` 中的列表不过是一系列 `cons` 对，每个都被包含在前一个的 `cdr` 中，并以符号 `nil` 结尾，如上例所示。因此，`d` 是一个包含数字 `1`、`2` 和 `3` 的列表。

**图 8-2.** *一个由 cons 对构建并以 nil 值结尾的列表，包含数字 1、2 和 3*

`cons` 结构是任何 `Lisp` 实现的基础，你的解释器也不例外。在完成之前，你需要在你的 `Ruby` `cons` 对象中添加一些额外的方法，但让我们先继续前进。

**在环境中保存值**

大多数编程语言都建立在将符号名称绑定到值的环境概念之上。在 `Lisp` 中，你将使用符号来命名环境中的值。虽然在 `Ruby` 中符号以冒号为前缀，但在 `Lisp` 中，一个普通的裸词就被视为一个符号。

`Lisp` 实现通过获取表达式（或求值表达式的）值来工作。我将在“`eval`”一节中详细讨论这一点。但不同类型的求值规则不同。当对符号进行求值时，将返回该符号名称下存储在环境中的值。如果该名称下没有存储值，则视为错误。

```lisp
(define a 1)
a ➤ 1
```

---

`911Xch08.qxd` 10/29/07 3:41 PM Page 227

为了支持环境和绑定的概念，你需要有一个 `Ruby` 环境类。你需要能够定义绑定、设置绑定和查找绑定。这个结构中的所有键都将是符号。




一开始可能觉得仅用哈希表就能解决问题，但还有一个特性需要支持：你将实现一种称为**词法**作用域的变量作用域形式。词法作用域意味着变量引用会从源代码中离它最近的词法封闭块中获取值，该封闭块是定义该变量的地方。为了正确实现这一特性，你需要能够将环境链接起来。下面这个例子或许能帮助理解：

```lisp
(define var 1)
(define f (lambda (x) var))
(f 2) ➤ 1
```

因此，`f`的环境将链接到根环境（参见图 8-3）。

当在`f`的环境中查找失败时，也会检查根环境。

严格来说，只有定义时根环境中的值才应被访问，但我将在“保存环境”一节中进一步讨论这一点。

**图 8-3.** 环境链示例

■**注意** 与大多数其他现代语言一样，Ruby 使用词法作用域（尽管存在一些奇怪的边界情况）。

但情况并非一直如此。词法作用域直到 Lisp 1.5 版本才出现，并且直到 Scheme 才成为任何 Lisp 版本的默认机制。好的想法有时需要时间来普及。

---

鉴于需要支持环境链，你的环境类的构造函数可能应该如下所示：

```ruby
class Env
  def initialize(parent=nil, defaults={})
    @parent = parent
    @defs = defaults
  end
end
```

每个`Env`都有一个默认为`nil`的父环境。查找和设置操作将链接到父环境。新建的`Env`还可以接收一个哈希表作为其初始定义集。`define`方法是我将要提供的四个方法中最简单的一个，所以我们先实现它：

```ruby
class Env
  def define(symbol, value)
    @defs[symbol] = value
    return value
  end
end
```

调用`define`会为给定的符号设置定义。实际上，`define`可以将值绑定到任何类型的对象，而不仅仅是符号。但我们将坚持使用符号。此时，你基本上只是在封装`@defs`哈希表。

如果你愿意，可以在有人试图在当前作用域中定义已经存在的变量时抛出异常，但我认为没有理由阻止解释器执行以下代码，所以保持现状即可：

```lisp
(define a 1)
(define a 2)
```

接下来我们实现`defined?`方法。该方法将检查某个符号是否在环境中定义。

```ruby
class Env
  def defined?(symbol)
    return true if @defs.has_key?(symbol)
    return false if @parent.nil?
    return @parent.defined?(symbol)
  end
end
```

如果绑定存储在当前环境的`@defs`哈希表中，则该符号已定义。如果未定义且环境没有父环境，则未定义。然而，如果符号不在哈希表中，但环境有父环境，则向父环境询问该符号是否在其表中定义，并返回答案。以下是 Ruby 代码，用于测试到目前为止已编写的内容：

```ruby
e = Env.new
e.defined?(:var) ➤ false
e.define(:var, 1)
e.defined?(:var) ➤ true
```

当然，你不仅要知道符号是否有值，还需要知道它是什么值！

```ruby
class Env
  def lookup(symbol)
    return @defs[symbol] if @defs.has_key?(symbol)
    raise "No value for symbol #{symbol}" if @parent.nil?
    return @parent.lookup(symbol)
  end
end
```

`lookup`函数模仿了`defined?`方法。但它返回的是值或抛出异常，而不是返回`true`或`false`。如果符号存在于`@defs`哈希表中，则返回该值；如果不存在且环境没有父环境，则抛出一个错误。



否则，从父级`Env`中返回查找结果。以下是一个 Ruby 示例：`e = Env.new`

```
e.define(:var, 1)
e.lookup(:var) ➤ 1
e.lookup(:var2) ➤ RuntimeError: No value for symbol var2
```

最后但同样重要的是，你需要能够更改环境中存储的值。

```
class Env
  def set(symbol, value)
    if @defs.has_key?(symbol)
      @defs[symbol] = value
    elsif @parent.nil?
      raise "No definition of #{symbol} to set to #{value}"
    else
      @parent.set(symbol, value)
    end
  end
end
```

这又是相同的基本模式。如果绑定已存在，则更改它；否则，尝试更改父环境中的值。

## 理解 eval 和 apply

Lisp 解释器的原型设计包含两个互补的函数（见图 8-4）。这两个函数分别名为 `eval` 和 `apply`。`eval`（evaluate 的缩写）用于获取表达式的值。`apply` 用于调用函数。说真的，仅此而已。

**图 8-4.** *`eval` 与 `apply` 之间的循环关系*

### eval

我们先来思考 `eval`。我已经讨论过几种基本类型，比如数字和字符串，以及符号（symbol）和点对（cons）。数字和字符串的求值结果就是它们自身。

由于此解释器复用了 Ruby 的数字和字符串，你只需要为它们添加一个 `lispeval` 方法。利用 Ruby 的“猴子补丁（monkeypatching）”能力，可以为现有类轻松添加此方法。

```
class Numeric
  def lispeval(env, forms)
    self
  end
end
```

```
class String
  def lispeval(env, forms)
    self
  end
end
```

但此时，你可能会想：是否会在将来挪用其他 Ruby 类型？与其为每个可能用到的类型添加 `lispeval` 方法，不如直接在 `Object` 上添加一个默认的 `lispeval` 方法，使其返回 `self`。（现在可以删除 `Numeric` 和 `String` 上的 `lispeval` 方法了。）

```
class Object
  def lispeval(env, forms)
    self
  end
end
```

请注意，`lispeval` 方法接收两个参数，我将其命名为 `env` 和 `forms`。在默认的 `lispeval` 方法中使用不到它们。

```
1.lispeval(nil, nil) ➤ 1
"foo".lispeval(nil, nil) ➤ 1
```

`Symbol` 类的求值方法稍微有趣一些。在 Lisp 中，未加引用的符号会求值为环境中以该符号名称为键存储的值。这正是 `lispeval` 方法中 `env` 参数的用武之地。

```
class Symbol
  def lispeval(env, forms)
    env.lookup(self)
  end
end
```

你获取传递给 `lispeval` 方法的环境，并在其中查找当前被求值的符号。如果该值存在，这将返回环境中存储的值；否则，将抛出一个错误。我们可以在 Ruby 中尝试一下。

```
e = Env.new
e.define(:a, 1)
:a.lispeval(e, nil) ➤ 1
:b.lispeval(e, nil) ➤ RuntimeError: No value for symbol b
```

至此，你已经非常接近一个可工作的 Lisp 解释器了。你为解释器提供的四种字面量类型中的三种（数字、字符串和符号）都提供了求值方法。最后一种需要 `lispeval` 方法的类型是点对（cons）。

任意的点对表达式不一定都有有效的求值结果。但是，对于作为有效列表的 cons 结构，存在一个求值规则。例如，以下包含一个 `+` 符号和两个数字的 cons 列表就具有有效的求值结果。

```
(+ 1 2)
```

数字会求值为自身，符号 `+` 会求值为环境中 `+` 槽位所存储的任何内容。最后但同样重要的是，你将触发求值器的另一半，并尝试将求值 `+` 返回的值“应用”到值 `1` 和 `2` 上，而这两个值是对 `1` 和 `2` 求值的结果。当你完成工作时，最终结果有望是 `3`，但你离目标还有一步之遥。

### apply

在经典的“自建”Lisp 解释器中，`eval` 和 `apply` 被编写为使用 Lisp 的 `cond` 来决定执行什么操作的函数。本解释器采用了一种略有不同的方法，利用 Ruby 基于类的分发机制，让 Ruby 为你完成决策的繁重工作。例如，对于 `eval`，你可以简单地调用 `foo.lispeval(env, forms)`，如果 `foo` 是一个数字，你将得到该数字；但如果 `foo` 是一个点对（cons），则该点对将使用适用于点对的规则进行求值。

你将把完全相同的模型用于 `apply`。事实上，Ruby 已经为其自身的可调用值（如 `Proc` 和 `Method` 类的实例）内置了一个 `apply` 方法。Ruby 将此方法命名为 `call` 而非 `apply`，但含义是相同的。该过程被触发，而传递给 `call`/`apply` 的参数将用作其参数。

你可以为解释器中的对象定义一个 `lispapply` 方法，但重用 `call` 这个名称会省去一些麻烦。以下是一个在 Ruby 中如何工作的示例：

```
a = proc{ "hello" }
a.call ➤ "hello"
b = proc{|x| x + 2}
b.call(3) ➤ 5
c = 3.method(:+)
c.call(1) ➤ 4
```

你大概已经看出如何实现解释器中的原始函数了。你只需要将 Ruby 的 `Proc` 对象存储在环境中。实际上，Ruby 的 `Proc` 对象也可以使用 `lambda` 方法（而非 `proc` 方法）来定义，这是从 Lisp 继承而来的约定。

不过，首先你需要回过头来完成 `lispeval` 方法，既然现在已经有了一个 `apply` 方法（名为 `call`）。

## 讨论特殊形式（Special Forms）

为了让你完成 cons 单元格的 `lispeval` 方法，我需要简要讨论一下特殊形式。在 Lisp 中，并非所有 cons 单元格都遵循标准的求值规则。位于列表第一个位置、导致该列表被异常求值的符号被称为*特殊形式*。

你将把特殊形式实现为函数，这些函数的参数会未经求值就被传入，并且可以选择是否对它们进行求值。之前在 `lispeval` 方法中神秘的 `forms` 参数跟踪的就是这些函数。

### 完成 eval

因此，记住特殊形式的存在，以下是 cons 的 `lispeval` 实现。

```
class Cons
  def lispeval(env, forms)
    return forms.lookup(car).call(env, forms, *cdr.arrayify) if forms.defined?(car)
    func = car.lispeval(env, forms)
    return func.call(*cdr.arrayify.map{|x| x.lispeval(env, forms) })
  end
end
```

你现在可以忽略函数的第一行。它处理的是特殊形式。不过，你可以在第二行看到，它求值了当前 cons 单元格的 `car`（列表中的第一项），并假设它是一个函数。然后，该代码使用经过求值后的 cons 列表中的其余元素调用该函数。

现在让我们尝试一下求值函数：

```
env = Env.new(nil, {:+ => lambda{|x, y| x + y }})
Cons.new(:+, Cons.new(1, Cons.new(2, :nil))).lispeval(env, nil) ➤ 3
```

就是这样。货真价实的 Lisp，就在这里，正在运行。但它看起来不太像 Lisp，对吧？这是可以修复的，但是首先，在前面的代码中，我引入了一个需要讨论的新方法。

## 使用辅助函数 Arrayify 和 Consify

Lisp 使用基于 cons 的列表，而 Ruby 使用 `Array` 类。你希望这两种语言能够尽可能无缝地相互操作。因此，我添加了两个方法：`arrayify` 和 `consify`。

添加到 `Object` 上的 `consify` 方法只是返回 `self`。但是，如果你在 `Array` 上调用 `consify`，它会被转换成一个 cons 列表。

```
class Object
  def consify
    self
  end
end

class Array
  def consify
    map{|x| x.consify}.reverse.inject(:nil) {|cdr, car| Cons.new(car, cdr)}
  end
end
```



# 实现 Ruby 中的 Lisp

`Arrayify` 的方向相反。它在 `Object` 上也有一个返回自身的默认方法。`arrayify` 方法依赖于 `conslist?` 方法，后者仅检查目标实体是否是有效的 cons 单元列表，且该列表能够成功转换为数组。在所有其他情况下，它保持对象不变。

```
class Object
  def arrayify
    self
  end

  def conslist?
    false
  end
end
```

```
class Cons
  def arrayify
    return self unless conslist?
    return [car] + cdr.arrayify
  end

  def conslist?
    cdr.conslist?
  end
end
```

然而，这些过程不一定可逆，因为 Lisp 的 `nil` 符号也表示空列表。如果没有这个额外的定义，该方法将无法正常工作。

```
class Symbol
  def arrayify
    self == :nil ? [] : self
  end

  def conslist?
    self == :nil
  end
end
```

这就是 `arrayify` 和 `consify` 方法的作用。我没有使用 Ruby 标准的 `to_a` 和 `to_cons` 约定，因为 Ruby 中的 `to_` 方法预期总是进行转换。它们不具备这种“转换某些对象而保留其他对象不变”的行为。

■ **注意** 为什么我不只将 `arrayify` 方法添加到 `:nil` 符号实例本身？通常，Ruby 允许你将方法添加到特定的对象实例。不幸的是，它不允许你将方法添加到符号实例。这就是为什么你需要将方法添加到 `Symbol` 类，然后检查符号是否为 `:nil`。

## 使其看起来像 Lisp

好的，回到让用户代码看起来更像 Lisp 的问题。幸运的是，有一个 RubyGem 可以让你的工作稍微轻松一些。它的名字是 `sexp`。这是 *s-expression* 的缩写，而 s-expression 又是 *symbolic expression*（符号表达式）的缩写。符号表达式只是对你已经处理过的符号列表的一种花哨称呼。

`sexp` 模块为 s-expression 字符串提供了一个简单的解析器。我还添加了对 `gem` 方法的调用，以强制 `sexp` gem 覆盖其他 gem 提供的文件（`ParseTree` gem 也提供了一个名为 `sexp` 的文件，这可能会引起冲突）。

```
require 'rubygems'
gem 'sexp'
require 'sexp'

"1".parse_sexp        ➤ 1.0
"foo".parse_sexp      ➤ :foo
"\"foo\"".parse_sexp  ➤ "foo"
"(+ 1 2)".parse_sexp  ➤ [:+, 1.0, 2.0]
```

哎呀，有一个问题：`parse_sexp` 返回的是真实的数组。这对于使用该模块的 Ruby 开发者来说没问题，但对我们这些勇敢的 Lisp 实现者来说就不太合适了。幸运的是，你已经定义了 `consify` 兼容方法。你可以在调用 `parse_sexp` 之后，再调用 `consify`。

```
"(+ 1 2)".parse_sexp        ➤ [:+, 1.0, 2.0]
"(+ 1 2)".parse_sexp.consify ➤ #<Cons:0x578aa0 @cdr=#<Cons:0x578b18
@cdr=#<Cons:0x578d0c @cdr=:nil, @car=2.0>, @car=1.0>, @car=:+>
```

前一个结果有点难以阅读，因为 Ruby 默认打印 cons 单元时会将 `cdr` 放在前面，但如果你在脑海中翻转一下顺序，它看起来就是正确的。那么，现在情况如何？

```
env = Env.new(nil, {:+ => lambda{|x, y| x + y }})
"(+ 1 2)".parse_sexp.consify.lispeval(env, nil) ➤ 3.0
```

哦，是的，这样感觉好多了。

■ **注意** `sexp` 库将所有数字作为 `Float` 值返回，因此即使以整数形式输入的数字，也会以 `Float` 形式返回。

## 选择你的原始函数

那么原始函数有哪些呢？好消息是，你实际上只需要支持少数几个操作就能被视为 Lisp。

*一组可能的原始函数可能包括 `CAR`、`CDR` 和 `CONS` 用于操作 S 表达式，`READ` 和 `PRINT` 用于输入输出 S 表达式，以及 `APPLY` 和 `EVAL` 用于解释器的核心。但你可能会想添加 `LAMBDA` 用于函数，`EQ` 用于相等性判断，`COND` 用于条件判断，`SET` 用于赋值，以及 `DEFUN` 用于定义。`QUOTE` 也可能会派上用场。如果你添加了更专门的数据类型，例如整数、浮点数、数组、字符和结构体，你需要添加相应的原始函数来构造和访问它们。*



—Lisp 常见问题解答（[www.cs.cmu.edu/Groups/AI/html/faqs/lang/lisp/part1/faq-doc-6.html](http://www.cs.cmu.edu/Groups/AI/html/faqs/lang/lisp/part1/faq-doc-6.html)）

你将会用到 `cons`、`car`、`cdr`、`atom?`、`eq?`、`eval`、`quote`、`if`、`define`、`set` 和 `lambda`，以及一些数值运算函数。其中，只有 `cons`、`car`、`cdr`、`atom?`、`eq?` 和 `eval` 是原始函数。`quote`、`if`、`define`、`set` 和 `lambda` 都是特殊形式。我将在“但特殊形式呢？”一节中讨论如何添加它们。以下是你的 Lisp 的默认环境。

```
DEFAULTS = {
  :nil => :nil,
  :t => :t,
  :+ => lambda {|x, y| x + y },
  :- => lambda {|x, y| x - y },
  :* => lambda {|x, y| x * y },
  :/ => lambda {|x, y| x / y },
  :car => lambda {|x| x.car },
  :cdr => lambda {|x| x.cdr },
  :cons => lambda {|x, y| Cons.new(x, y) },
  :atom? => lambda {|x| x.kind_of?(Cons) ? :nil : :t},
  :eq? => lambda {|x, y| x.equal?(y) ? :t : :nil},
  :list => lambda {|*args| Cons.from_a(args)},
  :print => lambda {|*args| puts *args; :nil },
}
```

你会注意到前两个定义根本不是函数。当在默认环境中查找符号 `nil` 和 `t` 时，它们的值就是它们本身。这对于列表终止字面量以及真值和假值字面量来说非常重要。

**注意：** 熟悉 Lisp 的读者可能此时会发现，我同时使用了 Scheme 和更传统 Lisp 的符号。Scheme 在谓词函数（返回真或假的函数）后添加问号。Common Lisp 使用后缀字母“p”（例如 `listp` 函数，用于测试某个值是否是列表）。当然，约翰·麦卡锡最初的谓词 `atom` 和 `eq` 中并没有任何区分性的后缀。我将使用 Scheme 的问号，因为我喜欢它们的阅读方式。不过，与 Scheme 不同的是，我不会使用 `#t` 表示真、`#f` 表示假；我会使用经典的 Lisp 值 `t` 和 `nil`。

接下来的四个定义是基本算术运算。这些并不是成为 Lisp 所必需的，但它们对于演示和测试用例非常有用，因为 Lisp 解释器已经能够理解数字。你并没有提供字符串操作，但谁说生活是公平的呢？

**注意：** 原始函数接收一个标准参数列表。如果你没有使用 `arrayify` 方法并将结果展平到参数列表中，那么原始函数将接收一个 cons 列表，并且必须自行提取参数。

还提供了 `car`、`cdr` 和 `cons` 函数。考虑到你使用的是自己的 cons 数据结构，这里应该没有任何意外之处。

如果某个值不是列表，`atom?` 返回真，否则返回假。你不能直接写 `! x.kind_of?(Cons)`，因为你需要返回 `:t` 或 `:nil`，而不是 Ruby 的 `true` 和 `false`。`eq?` 测试地址相等性（两个对象是否是同一个对象），并同样返回 Lisp 的真值。

你也可以顺便加入 `List` 构造函数 `list`，因为简单的解释器在 Lisp 端将无法编写接受可变数量参数的函数，而这正是 `list` 函数所必需的功能。

## 创建解释器对象

`Interpreter` 类实际上并不做太多事情。它将负责跟踪你的根环境，并提供一个 `eval` 方法用于从 Ruby 中评估 Lisp 代码，以及一个 `repl` 方法（代表读取-评估-打印循环），让你能在命令行与你的 Lisp 解释器进行交互。

```
FORMS = {}

class Interpreter
  def initialize(defaults=DEFAULTS, forms=FORMS)
    @env = Env.new(nil, defaults)
    @forms = Env.new(nil, forms)
  end
end
```

我已经按照前面的代码定义了 `DEFAULTS`，目前将 `FORMS` 留作一个空哈希。除非用户指定他们自己的一组默认绑定和特殊形式，否则它们都将被存储在新的解释器中。

```
class Interpreter
  def eval(string)
```


`exps = "(#{string})".parse_sexp`

```
exps.map do |exp|
  exp.consify.lispeval(@env, @forms)
end.last
```

`eval`方法执行了一个小技巧。它首先将代码字符串包裹在一组额外的括号中。这意味着如果用户在字符串中指定了多个裸`s`表达式，解析器将返回这两个表达式，而不仅仅是第一个。这意味着你总是能从`sexp`库得到一个列表。你将计算每个表达式，然后返回最后一个表达式的值。

你还需要一个`repl`方法。经典的`REPL`（读取-求值-打印循环）由三个链式函数定义。`read`函数从输入返回一个`s`表达式。`eval`函数解释该`s`表达式。`print`函数输出结果。整个进程循环进行。

对于更经典的`REPL`，你可以将每个阶段实现为一个原始函数（`eval`已经存在），然后定义`repl`依次调用每个函数。相反，为了利用 Ruby 的特性（如`each_line`和异常处理），你将把它实现为一个单一的、整体的 Ruby 方法。

```
class Interpreter
  def repl
    print "> "
    STDIN.each_line do |line|
      begin
        puts self.eval(line).to_sexp
      rescue StandardError => e
        puts "ERROR: #{e}"
      end
      print "> "
    end
  end
end
```

■**注意** 因为我使用了`STDIN.each_line`，在`REPL`上输入的`s`表达式将需要在一行内完成。

这个`repl`使用`>`提示符，从`STDIN`读取输入，使用`eval`，并捕获任何错误。

它还在打印结果之前调用`to_sexp`方法。`sexp`库为符号、数组、数字和字符串提供了`to_sexp`方法，但你需要为你的`cons`单元格添加一个`to_sexp`表达式。如果该单元格是列表的一部分，你将使用标准列表表示法；否则，你将只打印`cons`单元格。

```
class Cons
  def to_sexp
    return "(cons #{car.to_sexp} #{cdr.to_sexp})" unless conslist?
    return "(#{arrayify.map{|x| x.to_sexp}.join(' ')})"
  end
end
```

你现在应该能够在 Ruby 中执行以下代码：

```
lisp = Lisp.new
lisp.eval("(+ 1 2)")
```

你还应该能够调用`repl`方法并进行以下交互：

```
> (+ 1 2)
3.0
```

## 但是特殊形式呢？

是的，好吧，但你目前还不能做任何激动人心的事情。你无法定义新函数、编写条件代码、在不求值的情况下引用符号，甚至无法创建和设置变量。所有这些都通过特殊形式的魔法来实现。如你所记，你把特殊形式的默认哈希留空了。

### 添加`quote`

让我们从实现`quote`开始，因为它可能是特殊形式中最简单的一个。

你会注意到，特殊形式看起来与原始函数没有太大区别。但一个明显的区别是，特殊形式接收当前环境和特殊形式哈希作为参数。

同样重要的是，特殊形式的参数不会被求值。如果特殊形式希望它们被求值，它需要自己调用`lispeval`。这是`env`和`forms`被传入的原因之一（还有几个其他原因）。

```
FORMS = {
  :quote => lambda {|env, forms, exp| exp },
}
```

这个定义以其简洁性和强大之处令人惊叹。`quote`函数的工作是防止参数被求值。由于特殊形式的参数不被求值，`quote`只需要返回其参数本身。

```
(quote a) ➤ a
(quote (+ 2 3)) ➤ (+ 2 3)
(quote (quote 1)) ➤ (quote 1)
```

### 添加`define`和`set!`

接下来是变量定义及其设置的方式。作为提醒，变量操作如下所示：

```
(define a 1)
a ➤ 1
(set! a (+ 1 2))
a ➤ 2
```



正如你在前一个列表中看到的，存储值的符号名称没有加引号。这意味着它不会被求值。然而，第二个参数会被求值，这让你可以绑定复杂表达式的求值结果。`define` 和 `set!` 几乎直接映射到 `Env` 类所支持的方法上。

```
:define => lambda {|env, forms, sym, value|
  env.define(sym, value.lispeval(env, forms))
},
:set! => lambda {|env, forms, sym, value|
  env.set(sym, value.lispeval(env, forms))
},
```

现在你已经让前面的示例能够工作了，那么我们来聊聊条件表达式。

## 添加条件表达式

麦卡锡最初创造的 Lisp 使用了一种名为 `cond` 的结构。`cond` 形式有时会变得很笨拙，但它非常强大。

```
(cond ((atom? a) (list 1))
      ((eq? a (quote b)) (list 1 2))
      (t (list 1 2 3)))
```

上述代码的值完全取决于 `a` 的值。`cond` 表达式会依次尝试每个子句。如果第一个子句的前半部分为真，并且存储在 `a` 中的值是一个原子，那么 `cond` 的求值结果将是列表 `(1)`。如果第二个子句成立，且 `a` 等于实际的符号 `b`，那么它会求值为 `(1 2)`。如果这两个条件都不成立，由于值 `t` 总是求值为其自身（而不是 nil），所以 `cond` 的值将是 `(1 2 3)`。

尽管有 `cond` 的历史，但我们将实现更简单的 `if` 表达式。`if` 能提供你所需的功能，并且实现起来稍微容易一些。

```
(if (eq? 1 2) (+ 1 2) (- 3 2)) ➤ 1.0
(if (atom? (quote a))
  t
  nil) ➤ t
```

第一个参数（条件）会被求值。如果条件求值为真，那么第二个参数（then 子句）会被求值；否则，第三个参数（else 子句）会被求值。如同在 Ruby 中一样，`if` 会返回一个值，该值可以在其他表达式中使用。

```
(cons (if t 0 1) nil) ➤ (0)
```

实现非常简单。

```
:if => lambda {|env, forms, cond, xthen, xelse|
  if cond.lispeval(env, forms) != :nil
    xthen.lispeval(env, forms)
  else
    xelse.lispeval(env, forms)
  end
},
```

你使用 Ruby 的 `if` 表达式来构建 Lisp 的 `if` 特殊形式。首先，实现部分会对条件参数进行求值，如果它求值为除 `:nil`（你的 Lisp 将其视为假）之外的任何值，则对 then 子句进行求值。但如果条件求值为 `:nil` 符号，则对 else 子句进行求值。为你的解释器添加条件语句只需这些步骤。

## 添加 lambda

在 Lisp 中，使用单词 `"lambda"` 来指代函数是历史原因，可以追溯到阿隆佐·邱奇和斯蒂芬·克利尼的 Lambda 演算。你可以像这样编写 Lisp 的 lambda 表达式：

```
(lambda () 1) ➤ (lambda () 1.0)
(lambda (x) (+ x 1) ➤ (lambda (x) (+ x 1.0))
```

Lambda 表达式以 `lambda` 开头，后跟一个参数列表，再跟一个表达式。当 `lambda` 被调用时，会返回求值后的表达式的值。我们将允许 lambda 的函数体包含多个表达式。这些表达式会按顺序求值，并返回最后一个表达式的求值结果。不过，在大多数情况下，函数体只包含一个表达式（这样更具 Lisp 风格）。

```
(define one (lambda () 1))
(one) ➤ 1.0
```

当 lambda 表达式作为非特殊形式的第一个值时，它们会被调用/应用。它们通常通过名称从环境中被调用，或者偶尔 lambda 表达式的值会被立即调用。

```
(define addone (lambda (x) (+ x 1)))
(addone 3) ➤ 4.0
((lambda () 1)) ➤ 1.0
((lambda (x) (+ x 1)) 3) ➤ 4.0
```

`lambda` 是你将实现的特殊形式中最有趣的一个。它需要记住其参数的名称以及构成其函数体的代码。但由于 lambda 是闭包，它们还需要捕获创建它们时的环境。

```
(define x 1)
```


```lisp
(define increment (lambda () (set! x (+ x 1))))
```

`x` ➤ `1`

`(increment)`

`x` ➤ `2`

那么在 Ruby 中，`Lambda` 类应该是什么样的呢？它需要拥有一个捕获的环境和对特殊形式映射的引用，以便闭包内部的代码可以通过 `lispeval` 求值。它还需要保存一个参数名列表，以及在被调用时将被求值的表达式列表。

```ruby
class Lambda
  def initialize(env, forms, params, *code)
    @env = env
    @forms = forms
    @params = params.arrayify
    @code = code
  end
end
```

参数列表以 cons 列表的形式传入，但为了便于使用，被转换成了数组。不过，代码引用仍然以 cons 的形式保存数据，因为后续需要对它们调用 `lispeval`。

Lambda 支持哪些操作呢？实际上只有一个——`apply`，按照之前的讨论，我们将其重命名为 `call`。

```ruby
class Lambda
  def call(*args)
    raise "Expected #{@params.size} arguments" unless args.size == @params.size
    newenv = Env.new(@env)
    @params.zip(args).each do |sym, value|
      newenv.define(sym, value)
    end
    @code.map{|c| c.lispeval(newenv, @forms) }.last
  end
end
```

它首先确认传入 `call` 的参数数量与 lambda 的参数数量一致。

下一步是为调用创建一个新的环境。并非所有语言都会在调用时创建新环境。在 Squeak Smalltalk 中，块（block）在连续调用时会重用其新上下文。这意味着块可以看到之前调用中变量的值。这样能使代码运行更快，因为每次调用无需创建新环境。

你也可以通过将新环境的创建从 `call` 方法移到 `initializer` 中，使代码实现这种效果。但这并非 Lisp 中函数的传统工作方式，因此无需多此一举。

现在 lambda 有了新环境，接下来它会使用创建 lambda 时指定的参数名，将参数注入到环境中。

```ruby
@params.zip(args).each do |sym, value|
  newenv.define(sym, value)
end
```

有趣的是，Ruby 的块也会获得新的上下文，就像你的 Lisp 一样。但即使在 Ruby 1.8（本书出版时的最新版本）中，块也可能重用外围作用域中定义的变量作为其参数，这可能会造成混淆。Matz（Ruby 的创造者）曾表示希望在未来修复这个问题。以下代码说明了这个问题：

```ruby
a = 1
1.upto(5){|a| }
a ➤ 5
```

如你所见，尽管没有进行任何赋值操作，`a` 的值却因为被重复用作块参数名而被改变了。下面是一个更复杂的例子：

```ruby
def foo
  x = 0
  return proc{ [proc{|x| }, proc{ x }] }.call
end
a, b = foo()
b.call ➤ 0
a.call(1)
b.call ➤ 1
```

尽管没有对 `x` 进行赋值，但当第一个返回的 `Proc` 实例被调用时，`x` 的值却发生了变化。在编程语言的世界中，这是非常不寻常的。你可以用以下代码片段在你的 Lisp 解释器中模仿这种行为，但我不知道你为什么要这么做。

```ruby
@params.zip(args).each do |sym, value|
  if @env.defined?(sym)
    @env.set(sym, value)
  else
    @env.define(sym, value)
  end
end
```

总之，当环境配置完成后，就可以开始实际求值代码了。

```ruby
@code.map{|c| c.lispeval(newenv, @forms) }.last
```

这会对函数体中的每个表达式进行求值，并返回最后一个表达式的结果。现在你的 lambda 已经可以调用了！

```ruby
l = Lambda.new(Env.new, Env.new, :nil, 1.0)
l.call ➤ 1.0
```

你还需要提供一个 `to_sexp` 方法，以便能够在 REPL 中合理地打印 lambda。

```ruby
class Lambda
  def to_sexp
    "(lambda #{@params.to_sexp} #{@code.map{|x| x.to_sexp}.join(' ')})"
  end
end
```


```markdown
