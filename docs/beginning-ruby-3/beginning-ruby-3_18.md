# 11. Ruby 高级特性

在本章中，我们将探讨先前章节未涵盖的一些 Ruby 高级技术。本章是本书第二部分的教学性章节，尽管我们将在第三部分介绍实用的库、框架和 Ruby 相关技术，但本章将补全任何熟练的 Ruby 程序员应掌握的必备知识。这意味着虽然本章会跳跃多个不同主题，但每个主题对于成为专业 Ruby 开发者都至关重要。

本章涵盖的众多主题包括：如何在运行时动态创建 Ruby 代码、确保 Ruby 代码安全的方法、如何向操作系统发出命令、如何与 Microsoft Windows 集成，以及如何使用其他编程语言为 Ruby 创建库。本质上，本章旨在涵盖一系列离散而重要的主题，这些主题可能在实际使用中会遇到，但又超出其他章节的直接讨论范围。

## 动态代码执行

作为一种动态解释型语言，Ruby 能够执行动态创建的代码。实现这一功能的方法是使用 `eval` 方法，例如：

```ruby
eval "puts 2 + 2"
```

请注意，虽然会显示 `4`，但 `4` 并不是整个 `eval` 表达式返回的结果。`puts` 始终返回 `nil`。若要从 `eval` 返回 `4`，可以这样做：

```ruby
puts eval("2 + 2")
```

这是一个使用字符串和插值的更复杂示例：

```ruby
my_number = 15
my_code = %{#{my_number} * 2}
puts eval(my_code)
```

`eval` 方法简单地执行（或求值）传递给它的代码并返回结果。第一个示例让 `eval` 执行了 `puts 2 + 2`，而第二个示例使用字符串插值构建了一个表达式 `15 * 2`，然后对其求值并使用 `puts` 打印到屏幕。

### 绑定（Bindings）

在 Ruby 中，绑定是对上下文、作用域或执行状态的一种引用。绑定包含变量当前值以及执行环境中的其他细节信息。

可以将绑定传递给 `eval`，让 `eval` 在该绑定下而不是当前绑定下执行提供的代码。通过这种方式，你可以将 `eval` 中发生的事情与代码的主执行上下文分离开来。

以下是示例：

```ruby
def binding_elsewhere
  x = 20
  return binding
end
remote_binding = binding_elsewhere
x = 10
eval("puts x")
eval("puts x", remote_binding)
```

这段代码演示了 `eval` 接受一个可选的第二个参数（即绑定），在本例中该绑定是由 `binding_elsewhere` 方法返回的。变量 `remote_binding` 包含对 `binding_elsewhere` 方法内部执行上下文的引用，而不是对主代码上下文的引用。因此，当你打印 `x` 时会显示 `20`，因为在 `binding_elsewhere` 中 `x` 被定义为等于 `20`！

注意：你可以随时使用 `Kernel` 模块的 `binding` 方法获取当前作用域的绑定。

让我们扩展前一个示例：

```ruby
eval("x = 10")
eval("x = 50", remote_binding)
eval("puts x")
eval("puts x", remote_binding)
```

在这个示例中，有两个绑定在起作用：默认绑定和 `remote_binding`（来自 `binding_elsewhere` 方法）。因此，即使你先将 `x` 设为 `10`，然后又设为 `50`，你处理的并不是同一个 `x`。一个 `x` 是当前上下文中的局部变量，另一个 `x` 是 `binding_elsewhere` 上下文中的变量。


### `eval` 的其他形式

虽然 `eval` 在当前上下文中（或通过绑定提供的上下文中）执行代码，但 `class_eval`、`module_eval` 和 `instance_eval` 可以分别在类、模块和对象实例的上下文中评估代码。

`class_eval` 非常适合动态地向类添加方法：

```
class Person
end
def add_accessor_to_person(accessor_name)
Person.class_eval %{
attr_accessor :#{accessor_name}
}
end
person = Person.new
add_accessor_to_person :name
add_accessor_to_person :gender
person.name = "Carleton DiLeo"
person.gender = "male"
puts "#{person.name} is #{person.gender}"
Carleton DiLeo is male
```

在这个例子中，你使用 `add_accessor_to_person` 方法动态地向 `Person` 类添加访问器。在使用 `add_accessor_to_person` 方法之前，`Person` 类中既不存在 `name` 访问器，也不存在 `gender` 访问器。

请注意，代码的关键部分是 `class_eval` 方法，它通过字符串插值为 `Person` 创建所需的代码：

```
Person.class_eval %{
attr_accessor :#{accessor_name}
}
```

字符串插值使 `eval` 方法成为动态生成不同功能的强大工具。这种能力在大多数编程语言中都是见不到的，也是 Ruby on Rails（在第 13 章中介绍）等系统中发挥巨大作用的能力之一。

我们可以将前面的例子进一步扩展，通过将 `class_eval` 的巧妙用法放在 `Class` 类（所有其他类的父类）中定义的一个新方法里，从而为每个类添加一个 `add_accessor` 方法：

```
class Class
def add_accessor(accessor_name)
self.class_eval %{
attr_accessor :#{accessor_name}
}
end
end
class Person
end
person = Person.new
Person.add_accessor :name
Person.add_accessor :gender
person.name = "Carleton DiLeo"
person.gender = "male"
puts "#{person.name} is #{person.gender}"
```

在这个例子中，你将 `add_accessor` 方法添加到了 `Class` 类中，从而将其添加到了程序中定义的每个其他类中。这使得通过调用 `add_accessor` 即可动态地向任何类添加访问器。（如果这个方法的逻辑不够清晰，请务必亲自尝试这段代码，逐步执行每个过程，并确认每一步执行时发生了什么。）

前面例子中使用的技术还允许你这样定义类：

```
class SomethingElse
add_accessor :whatever
end
```

因为 `add_accessor` 是在类内部使用的，所以该方法调用会向上追溯到在 `Class` 类中定义的 `add_accessor` 方法。

回到更简单的技术，使用 `instance_eval` 有点像使用常规的 `eval`，但它是（在对象的上下文中，而非在方法的上下文中）。在这个例子中，你使用 `instance_eval` 在对象的范围内执行代码：

```
class MyClass
def initialize
@my_variable = 'Hello, world!'
end
end
obj = MyClass.new
obj.instance_eval { puts @my_variable }
Hello, world!
```

### 创建你自己的 `attr_accessor` 版本

到目前为止，你已经在类中使用了 `attr_accessor` 方法来快速为实例变量生成访问器函数。例如，手写完整代码可能会是这样的：

```
class Person
def name
@name
end
def name=(name)
@name = name
end
end
```

这允许你执行诸如 `puts person.name` 和 `person.name = 'Fred'` 之类的操作。不过，你也可以使用 `attr_accessor`：

```
class Person
attr_accessor :name
end
```

这个版本的类更加简洁，并且与手写完整版本的功能完全相同。现在，是时候提出一个问题了：`attr_accessor` 是如何工作的？

事实证明，`attr_accessor` 并不像看起来那么神奇，而且使用 `eval` 实现你自己的版本极其容易。考虑以下代码：

```
class Class
def add_accessor(accessor_name)
self.class_eval %{
def #{accessor_name}
@#{accessor_name}
end
def #{accessor_name}=(value)
@#{accessor_name} = value
end
}
end
end
```

初看之下，这段代码很复杂，但它与你在上一节中创建的 `add_accessor` 代码非常相似。你使用 `class_eval` 在当前类中动态地为属性定义 getter 和 setter 方法。

如果 `accessor_name` 等于 `name`，那么 `class_eval` 执行的代码等价于以下代码：

```
def name
@name
end
def name=(value)
@name = value
end
```

因此，你复制了 `attr_accessor` 的功能。

你可以使用这种技术来创建各种各样的“代码生成器”和方法，这些方法可以充当“宏”语言，在 Ruby 中执行那些否则需要冗长输入的操作。

## 从 Ruby 运行其他程序

通常，能够从你自己的程序中运行系统上的其他程序是很有用的。通过这种方式，你可以减少程序需要实现的功能量，因为你可以将工作交给已经编写好的其他程序。将你自己的几个程序连接起来，使功能分布在它们之间，也很有用。与其使用前一章介绍的 RPC 系统，不如直接使用 Ruby 提供的几种不同方法之一，从你自己的程序中运行其他程序。



### 从其他程序获取结果

在 Ruby 中有三种简单的方法可以运行其他程序：`system` 方法（定义在 `Kernel` 模块中）、*反引号*语法（`` `` ``）以及*分隔输入字面量*（`%x{}`）。当你需要运行另一个程序且不关心其输出时，使用 `system` 方法是最理想的；而当你需要获取远程程序的输出时，则应该使用反引号。

以下代码演示了两种运行系统目录**列表**程序的方式：

在 OS X 或 Linux 系统上：

```
x = system("ls")
x = `ls`
```

在 Windows 系统上：

```
x = system("dir")
x = `dir`
```

对于第一行代码，**列表**程序的输出会显示在控制台中，并且 `x` 的值等于 `true`。对于第二行代码，`x` 包含 **列表**命令的输出结果。选择哪种方法取决于你想要实现的目标。如果你不希望其他程序的输出与 Ruby 脚本的输出显示在同一屏幕上，则应使用反引号（或字面量 `%x{}`）。

**注意：** `%x{}` 在功能上等同于使用反引号，例如 `%x{ls}` 或 `%x{dir}`。

### 将执行权转移给另一个程序

有时我们希望能够立即跳转到另一个程序并停止当前程序的执行。如果你有一个多步骤的流程，并为每个步骤编写了单独的应用程序，这种方法会非常有用。要结束当前程序并调用另一个程序，只需使用 `exec` 方法来代替 `system`，例如：

```
exec "ruby another_script.rb"
puts "这行代码永远不会显示"
```

在此示例中，执行权被转移到了另一个程序，当前程序会立即终止——第二行代码永远不会被执行。

### 同时运行两个程序

*分支（Forking）* 是指程序实例（即*进程*）复制自身，从而产生该程序的两个*并发*运行的进程。你可以通过在这个第二进程中使用 `exec` 来运行其他程序，而第一个（父）进程则会继续运行原始程序。

`fork` 是 `Kernel` 模块提供的一个方法，用于创建当前进程的一个分支。它在父进程中返回子进程的*进程 ID*，但在子进程中返回 `nil`——你可以利用这一点来判断脚本当前位于哪个进程中。以下示例将当前进程分支为两个进程，并且只在子进程（由分支产生的进程）中执行 `exec` 命令：

```
if fork.nil?
  exec "ruby some_other_file.rb"
end
puts "此 Ruby 脚本现在与 some_other_file.rb 同时运行"
```

**注意：** 不要在 `irb` 中运行上述代码。如果 `irb` 进行了分支操作，你将同时运行两个 `irb` 副本，结果将不可预测。

如果你希望被 `exec` 运行的其他程序在某个时刻结束，并且在父程序中等待它完成后再执行后续操作，可以使用 `Process.wait` 来等待所有子进程结束。示例如下：

```
child = fork do
  sleep 3
  puts "子进程说'嗨'！"
end
puts "等待子进程..."
Process.wait child
puts "全部完成！"
等待子进程...

子进程说'嗨'！
全部完成！
```

**注意：** 在 Windows 版本的 Ruby 中无法进行分支操作，因为该平台原生不支持 POSIX 风格的分支。你需要改用 `spawn()` 方法。更多信息请访问 [`ruby-doc.org/core/Kernel.html#method-i-spawn`](https://ruby-doc.org/core/Kernel.html%2523method-i-spawn)。

### 与另一个程序交互

之前介绍的方法适用于简单场景：你只想从远程程序获取基本结果，且无需在程序运行期间与之进行任何直接交互。然而，有时你可能需要在两个独立的程序之间来回传递数据。

Ruby 的 `IO` 模块提供了一个 `popen` 方法，允许你运行另一个程序，并在当前程序和该程序之间建立一个 I/O 流。程序之间的 I/O 流的工作方式与我们之前在第 9 章中探讨的其他类型的 I/O 流类似，但不同的是，你不是在读写文件，而是在读写另一个程序。显然，此技术仅适用于那些能在命令提示符级别接受直接输入并产生直接输出的程序（因此不适用于 GUI 应用程序）。

这是一个简单的只读示例：

```
ls = IO.popen("ls", "r")
while line = ls.gets
  puts line
end
ls.close
```

在此示例中，你打开了一个与 `ls` 命令（用于列出当前目录内容的 UNIX 命令——如果你使用 Microsoft Windows，可以尝试使用 `dir`）的 I/O 流。然后像处理其他类型的 I/O 流一样逐行读取内容，最后在完成后关闭流。

类似地，你也可以通过读写 I/O 流来打开一个程序，并实现双向数据交互：

```
handle = IO.popen("other_program", "r+")
handle.puts "向其他程序发送输入"
handle.close_write
while line = handle.gets
  puts line
end
```

**注意：** 调用 `handle.close_write` 是为了关闭 I/O 流的写入通道，从而将等待写入的数据发送到远程程序。如果写入流需要保持打开状态，`IO` 也提供了一个 `flush` 方法可供使用。

## 线程

*线程*是*执行线程*的简称。你可以使用线程将程序的执行拆分成多个并发的部分。例如，一个设计用来一次性向数千人发送邮件的程序，可能会将任务分配给 20 个不同的线程，这些线程同时发送邮件。这种并行处理方式比逐个处理项目要快得多，尤其是在拥有多个 CPU 的系统上，因为不同的执行线程可以在不同的处理器上运行。它之所以更快，还因为你可以继续执行其他操作，而不是浪费时间等待远程机器的响应。

Ruby 1.8 在传统意义上并不支持线程。通常情况下，线程能力由操作系统提供，并且不同系统之间有所差异。然而，Ruby 1.8 直接提供了其自身的线程能力，这意味着它们缺乏传统系统级线程的某些强大功能。从 Ruby 1.9 开始，Ruby 开始使用基于系统的线程，这现在已成为 Ruby 开发者中的默认预期。

尽管 Ruby 1.9 和 2.x 的线程是系统（原生）线程，但为了与 1.8 代码保持兼容，仍然保留了*全局解释器锁（GIL）*，使得线程无法真正同时运行。这意味着本节涵盖的所有内容都适用于 1.8、1.9、2.0 及更高版本。一个仅适用于 Ruby 1.9 及更高版本的替代方案——纤程（fibers），将在本章的下一个主要部分中介绍，该技术现已支持非阻塞并发。

### 基本 Ruby 线程实战

以下是 Ruby 线程工作的基本演示：

```
threads = []
10.times do
  thread = Thread.new do
    10.times { |i| print i; $stdout.flush; sleep rand(2) }
  end
  threads << thread
end
threads.each { |thread| thread.join }
```

你创建了一个数组来存放你的 `Thread` 对象，以便于跟踪它们。然后创建十个线程，将要在每个线程中执行的代码块传递给 `Thread.new`，并将生成的每个线程添加到数组中。

**注意：** 当你创建一个线程时，它可以访问当时作用域内的任何变量。然而，在线程内创建的任何局部变量都完全属于该线程本地。这与其他类型代码块的行为类似。



### Ruby 线程与纤程

创建线程后，你需要等待所有线程完成，程序才能结束。等待的方式是遍历 `threads` 中的所有线程对象，并调用每个线程的 `join` 方法。`join` 方法会让主程序等待，直到某个线程执行完毕后再继续。这样，你就能确保所有线程在退出前都已完成。

上述程序的输出类似于以下内容（由于睡眠的随机性，输出会有差异）：

```

```

该示例创建了十个 Ruby 线程，它们的唯一任务是计数并随机睡眠。这导致了上述伪随机输出。

这些线程不一定要睡眠，它们也可以用于获取网页、执行数学运算或发送电子邮件。事实上，在几乎所有需要单 Ruby 程序内部实现并发的情况下，Ruby 线程都是理想的选择。

**注意：** 在第 15 章中，你将使用线程来创建一个服务器，为每一个连接到它的客户端创建新的执行线程，从而开发一个简单的聊天系统。

## 高级线程操作

如你所见，创建和运行基本线程相当简单，但线程还提供许多高级特性。这些将在以下小节中讨论。

### 等待线程完成（加强版）

当你使用 `join` 方法等待线程结束时，可以指定一个超时时间（以秒为单位）。如果线程在该时间内没有完成，`join` 将返回 `nil`。以下是一个示例，每个线程只被给予一秒的执行时间：

```
threads.each do |thread|
  puts "线程 #{thread.object_id} 未在 1 秒内完成" unless thread.join(1)
end
```

### 获取所有线程列表

你可以使用 `Thread.list` 获取程序中所有正在运行的线程的全局列表。事实上，如果你不想自己维护线程列表，可以将前面“基本 Ruby 线程实战”章节中的示例重写为下面两行：

```
10.times { Thread.new { 10.times { |i| print i; $stdout.flush; sleep rand(2) } } }
Thread.list.each { |thread| thread.join unless thread == Thread.main }
```

然而，如果你的应用程序中可能有多个线程组，并且希望在调用 `join` 或其他功能时将它们彼此分开，那么自己维护线程列表就至关重要。

线程列表还包含代表主程序执行线程的*主*线程，这就是为什么我们在之前的代码中明确不对其执行 `join` 的原因。

### 线程内部操作

线程不仅仅是微小、愚钝的代码片段。它们能够与 Ruby 线程调度器通信，并提供其状态的更新信息。例如，一个线程可以自行停止：

```
Thread.new do
  10.times do |i|
    print i
    $stdout.flush
    Thread.stop
  end
end
```

在此示例中创建的线程每次向屏幕打印一个数字后，都会自行停止。然后，只能由父程序调用线程的 `run` 方法来重新启动或恢复它，如下所示：

```
Thread.list.each { |thread| thread.run }
```

线程还可以告诉 Ruby 线程调度器，它希望将执行权交给另一个线程。这种自愿将控制权让渡给另一个线程的技术通常被称为*协作式多任务处理*，因为线程或进程本身表示可以将执行权传递给另一个线程或进程。如果使用得当，协作式多任务处理可以使线程工作更高效，因为你可以在理想位置编码传递请求。以下示例展示了如何从线程中让出控制权：

```
2.times { Thread.new { 10.times { |i| print i; $stdout.flush; Thread.pass } } }
Thread.list.each { |thread| thread.join unless thread == Thread.main }
```

在此示例中，执行在两个线程之间来回切换，导致结果中显示的模式。

## 纤程

在 Ruby 1.9 及更高版本中，纤程为线程提供了一种替代方案。在 Ruby 3 中，`Fiber` 被重写，因此它不再阻塞 I/O 操作，并支持非阻塞纤程。纤程是轻量级的执行单元，控制自己的调度（通常称为*协作式调度*）。线程通常会持续运行，而纤程在完成特定任务后会交出控制权。然而，与常规方法不同，一旦纤程交出控制权，它会继续存在，并且可以随时*恢复*。

简而言之，纤程在实用上类似于线程，但纤程不会被调度到一起运行。你需要手动控制调度。

### 一个执行中的纤程

没有什么比演示更能简洁地说明纤程了，让我们来看一个非常简单的实现，用于生成一个平方数序列：

```
sg = Fiber.new do
  s = 0
  loop do
    square = s * s
    Fiber.yield square
    s += 1
  end
end

10.times { puts sg.resume }
```

在此示例中，我们使用一个块创建了一个纤程，样式与我们之前创建线程非常相似。不同之处在于，该纤程将独立运行，直到使用 `Fiber.yield` 方法将控制权交还给上次指示纤程运行的对象（在这个例子中，是 `sg.resume` 方法调用）。或者，如果纤程“结束”，则返回最后执行的表达式的值。

在此示例中，值得注意的是，你不必永远使用这个纤程，尽管纤程包含一个无限循环，理论上可以做到。然而，即使纤程包含一个无限循环，它也不会持续运行，因此不会导致性能问题。

如果你确实开发了一个具有自然结束点的纤程，在其结束后调用它的 `resume` 方法将会引发一个异常（当然，你可以捕获它——参考第 8 章的“处理异常”部分），该异常表明你正试图恢复一个已结束的纤程。

### 向纤程传递数据

除了从中接收数据外，你还可以在恢复执行时将数据传回纤程。例如，让我们调整平方数生成器纤程，使其支持接收一个可选的新基数来提供平方数：

```
sg = Fiber.new do
  s = 0
  loop do
    square = s * s
    s += 1
    s = Fiber.yield(square) || s
  end
end

puts sg.resume
puts sg.resume
puts sg.resume
puts sg.resume
puts sg.resume 40
puts sg.resume
puts sg.resume
puts sg.resume 0
puts sg.resume
puts sg.resume
```

在这个例子中，我们开始时像之前一样逐个获取平方数。然而，在第五次尝试时，我们传回了数字 `40`，它被赋值给纤程的 `s` 变量，并用于生成平方数。经过几次迭代后，我们又将计数器重置为 `0`。该数字通过调用 `Fiber.yield` 的结果被纤程接收。

但是，无法以这种方式在*第一次* `resume` 时将数据发送到纤程，因为第一次 `resume` 调用不是基于纤程的 yield 或结束。在这种情况下，你传递的任何数据都会像传递给方法一样，传递到纤程的块中。

### 非阻塞纤程

Ruby 3 引入了创建非阻塞纤程的能力。创建一个非阻塞纤程很简单：在构造函数中指定参数 `blocking: false`。此选项可防止在诸如 I/O、睡眠等阻塞操作上发生阻塞：

```
non_blocking = Fiber.new(blocking: false) do
  puts "阻塞纤程? #{Fiber.current.blocking?}"
end
```



