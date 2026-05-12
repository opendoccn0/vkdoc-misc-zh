# 9. 概述

到目前为止，你还没有编写多少代码。最后，本书的这一部分将深入探讨代码。我不会在本章中解释 Erlang 或 Elixir 的语法；附录 D 列出了语言特性并比较了两种语言的语法。

你将几乎逐行分析一个特殊的 “Hello World” 应用程序，了解如何在寥寥几行代码中实现一个包含分布式进程的应用程序。在本章末尾，你将了解标准库以及社区提供的库。

本部分与“第五部分：模式与概念”相互交织，并且有许多链接指向第五部分中解释的概念。我鼓励你根据兴趣在章节之间跳转阅读。


### 深入理解 Erlang 与 Elixir

在开始之前，让我们先初步了解 Erlang 和 Elixir，这是一种与众不同的 Hello World 示例。请参见图 9-1。

![A434453_1_En_9_Fig1_HTML.jpg](img/A434453_1_En_9_Fig1_HTML.jpg)

图 9-1. Say Hello 设计

以下 Erlang 和 Elixir 中的 Hello World 程序具有相同的功能，仅在语法上有所差异。这些模块是以下内容的基本示例：

- 在进程之间发送消息，以及
- 在不同机器上分发进程。

我使用了两台机器：

- 在机器 1 上启动接收方或监听器。
- 在机器 2 上启动一个进程，向另一台机器发送消息。

以下代码示例是上述设计的实现。Erlang 代码见示例 9-1，Elixir 代码见示例 9-2。

```
1   %%%-------------------------------------------------------------------
2   %%%  @doc
3   %%%  本模块是以下内容的基本示例：
4   %%%     (1) 在进程之间发送消息
5   %%%     (2) 在不同节点/机器上分发进程。
6   %%%  使用方法：
7   %%%  机器 1：erl -sname precipient -setcookie scookie
8   %%%          sayhello:start_recipient().
9   %%%  机器 2：erl -sname psayhello -setcookie scookie
10   %%%          sayhello:start_sayhello('precipient@machinename').
11   %%%  @end
12   %%%-------------------------------------------------------------------
13   -module(sayhello).
15   %%  API
16   -export([start/0, recipient/0, say_hello/2, say_hello/3, start_recipient/0, star\
17   t_sayhello/1]).
19   %% 用于多台机器上分布式进程的方法
20   say_hello(_, 0, Node) ->
21     io:format("进程 say_hello 的元数为 3，已结束∼n", []),
22     {precipient, Node} ! finished;
24   say_hello(What, Times, Node) ->
25     io:format("3: ∼p∼n", [What]),
26     {precipient, Node} ! What,
27     say_hello(What, Times - 1, Node).
29   start_recipient()  ->
30     register(precipient, spawn(sayhello, recipient, [])).
32   start_sayhello(InitNode)   ->
33     spawn(sayhello, say_hello, ["Hello", 2, InitNode]),
34     {precipient, InitNode} ! log.
36   %%  单台机器上进程使用的方法
37   say_hello(_, 0) ->
38     io:format("进程 say_hello 的元数为 2，已结束∼n", []),
39     precipient ! finished;
40   say_hello(What, Times) ->
41     io:format("2: ∼p∼n", [What]),
42     precipient ! What,
43     say_hello(What, Times - 1).
45   %%  say_hello 消息的接收方
46   recipient() ->
47     receive
48       finished ->
49         io:format("接收方进程已结束∼n", []);
50       log ->
51         io:format("接收方收到日志消息∼n", []),
52         recipient();
53      What ->
54        io:format("接收方收到 ∼s∼n", [What]),
55        recipient()
56   end.
58   start()  ->
59   register(precipient, spawn(sayhello, recipient, [])),
60   precipient ! nomessagedefined,
61   spawn(sayhello, say_hello, ["Hello", 4]).
示例 9-1.
```

```
1   defmodule SayHello do
2   @doc """
3   本模块是以下内容的基本示例：
4      (1) 在进程之间发送消息
5      (2) 在不同机器上分发进程。
6   使用方法：
7   机器 1：iex --sname precipient --cookie scookie
8                SayHello.start_recipient
9   机器 2：iex --sname pinit --cookie scookie
10                Node.connect :"precipient@machinename"
11                SayHello.start_sayhello
12   """
13   def start_recipient do
14     precipient = spawn(SayHello, :recipient, [])
15     :global.register_name(:precipient, precipient)
16   end
18   def start_sayhello() do
19     spawn(SayHello, :say_hello, ["Hello", 2])
20     send :global.whereis_name(:precipient), :log
21   end
23   def say_hello(_, 0) do
24     IO.puts "进程 'say_hello' 已结束"
25     send :global.whereis_name(:precipient), :finished
26   end
28   def say_hello(what,  times) do
29     IO.puts what
30     send :global.whereis_name(:precipient), what
31     say_hello(what, times - 1)
32    end
34   # say_hello 消息的接收方
35   def recipient do
36      receive do
37        :finished  ->
38          IO.puts "接收方进程已结束"
39        :log ->
40          IO.puts "接收方收到日志消息"
41          recipient
42        what  ->
43          IO.puts "接收方收到 #{what}"
44          recipient
45     end
46   end
48   def start do
49     precipient = spawn(SayHello, :recipient, [])
50     :global.register_name(:precipient, precipient)
51     send precipient, :nomessagedefined
52     spawn(SayHello, :say_hello, ["Hello", 4])
53   end
55   end
示例 9-2.
```

Elixir 的语法看起来很像 Ruby，考虑到其创造者曾是 Ruby 核心团队成员，这并不令人意外。除此之外，两个模块都展示了 Erlang 和 Elixir 实现的简洁性。其魔力在于底层的 Erlang 虚拟机（BEAM）。它负责处理进程间的通信；你只需告诉它你需要什么。

让我们深入代码，不过多纠结于语法差异。

#### 模块定义

在顶部的注释部分之后，两个实现都定义了模块。在 Erlang 中，模块名必须是一个原子，并且必须与文件名完全对应。请参见示例 9-3。

```
%   文件名：sayhello.erl
-module(sayhello).
示例 9-3.
```

相比之下，Elixir 更加灵活；文件只是定义的容器。请参见示例 9-4。

```
##### 文件名：sayhello.ex
defmodule SayHello do
示例 9-4.
```

模块名可以是任何内容，但 Elixir 会将模块名转换为一个原子，如示例 9-5 所示。

```
1   iex(1)> is_atom SayHello
2   true
3   iex(2)> to_string SayHello
4   "Elixir.SayHello"
示例 9-5.
```

在内部，模块名 `SayHello` 被转换为了原子 `Elixir.SayHello`。

![A434453_1_En_9_Figa_HTML.jpg](img/A434453_1_En_9_Figa_HTML.jpg) BIFs（内建函数）

上面示例中使用的 `is_atom` 函数是 Erlang 中的内建函数之一，在 Elixir 中同样可用。部分内建函数出于性能考虑是用 C 语言编写的。另一个 BIF 的例子是 `spawn`。一般来说，BIF 的定义并[不完全明确](http://rvirding.blogspot.co.ke/2009/10/what-are-bifs.html) ¹。

其中一些函数可以在 Erlang 的 [erlang](http://erlang.org/doc/man/erlang.html) ² 模块手册和 Elixir 的 [Kernel](http://elixir-lang.org/docs/stable/elixir/Kernel.html) ³ 模块手册中找到。

#### 函数导出

在 Erlang 中，你需要显式地导出函数，如示例 9-6 所示。

```
-export([start/0,
recipient/0,
say_hello/2,
say_hello/3,
start_recipient/0,
start_sayhello/1]).
示例 9-6.
```

`-export` 行列出了所有你希望从模块外部访问的函数。

Elixir 隐式地导出了所有使用 `def` 定义的函数；而使用 `defp` 定义的函数不会被导出，并会被标记为私有函数。



#### 单机运行

如果你查看 Erlang 源代码，你会在注释中发现有两组函数：一组用于单机，一组用于多机。这与机器（节点）名称的注册方式有关，用于体现不同实现方案中的差异。

![A434453_1_En_9_Figb_HTML.jpg](img/A434453_1_En_9_Figb_HTML.jpg) 节点

安装 Erlang 和 Elixir 应用时，也会同时安装虚拟机运行时环境。虚拟机与构成应用的所有 BEAM 文件统称为*节点*。一台机器上可以有多个节点，但通常它们会分布在多台物理机器上。

`start` 函数是单机模块的入口点；参见示例 9-7。

```
1   start()  ->
2     register(precipient, spawn(sayhello, recipient, [])),
3     precipient ! nomessagedefined,
4     spawn(sayhello, say_hello, ["Hello", 4]).
示例 9-7.
```

库函数 `spawn` 接收模块名（sayhello）和要调用的函数作为参数。额外的列表可以向要调用的函数传递参数，但在本例中你没有参数，列表 `[]` 为空。该调用的输出是一个进程标识符（PID），这也是库函数 `register` 的第二个参数；你直接将其传入，并未先赋值给变量。`register` 的第一个参数是你希望以原子形式注册的名称（`precipient`）。这个名称可以是任何内容，无需与模块名或函数名关联。

![A434453_1_En_9_Figc_HTML.jpg](img/A434453_1_En_9_Figc_HTML.jpg) PID

PID 是 Erlang 中的一种数据类型，用于定义 Erlang 虚拟机中的进程。Erlang 的进程与操作系统中的线程或进程无关。它们是轻量级的，可称为绿色线程（这里不讨论 Erlang 的绿色线程是否与其他语言的可比）。

PID 的结构可以在 [`el_term.h`](https://github.com/erlang/otp/blob/maint/erts/emulator/beam/erl_term.h#L571)⁴ 中查看，其外部表示形式则可在 [Erlang 文档](http://erlang.org/doc/apps/erts/erl_ext_dist.html#id93725)⁵ 中找到。

因此，你希望系统生成一个 `sayhello` 模块的实例，而该模块实际上正是 `start` 函数所在的模块。然后系统应将此实例命名为 `precipient`，并调用不带任何参数的 `recipient` 函数。如上所述，`spawn` 语句的输出是一个由 PID 描述的 Erlang 进程。

在第 3 行，你向 `precipient` 进程发送了一个原子（`nomessagedefined`），这只是一个测试消息，用于稍后在日志中查看消息是否被接收。

在第 4 行，你生成了第二个进程。这次你运行了模块 `sayhello` 中的 `say_hello` 函数，并在列表中定义了两个参数。第一个是字符串，第二个是数字。此示例的目的是向接收者发送四次 "Hello"，然后终止。

`say_hello` 中发生了什么？从概念上讲，该函数的实现是一种结构形式的多态；参见示例 9-8。

```
1   %% 单机进程的方法
2   say_hello(_, 0) ->
3     io:format("进程元数为 2 的 'say_hello' 已完成∼n", []),
4     precipient ! finished;
5   say_hello(What, Times) ->
6     io:format("2: ∼p∼n", [What]),
7     precipient ! What,
8     say_hello(What, Times - 1).
示例 9-8.
```

这段代码运用了模式匹配。第 2 行

```
say_hello(_, 0) ->
```

定义了带有两个参数的函数 `say_hello`。第一个参数无关紧要，因此你只写了一个通配参数（下划线）。第二个参数是计数器，如果该参数为 "0"，则只输出一些文本并向接收进程发送一个 `finished` 原子。之后，`say_hello` 进程将终止。

注意第 4 行末尾的 `;`。这表示函数定义尚未结束。顺便提一下，语句之间用逗号分隔，这一点对于来自其他语言（尤其是命令式语言）的开发者来说需要稍作适应。

`say_hello` 的第二种形式同样接收两个参数；如果参数数量不同，它将无法工作，这与 C、Java 等语言类似，这些语言中函数名加上参数名称和类型构成函数签名。在 `say_hello` 的第二个定义中，你对两个参数都感兴趣：

*   `What` 定义了你想发送给接收者的内容。其首字母大写，因此它是一个变量。
*   `Times` 也是一个变量。它是在为进程 `precipient` 调用 `spawn` 时初始化的计数器。

关键的一行是：

```
say_hello(What, Times - 1).
```

这里你通过递减计数器建立了循环。该函数将循环执行，直到 `Times` 达到 "0"，此时第一个函数定义将匹配，并通过发送原子 `finished` 来通知接收进程终止。之后，`say_hello` 进程将终止。现在你明白为什么之前你对第一个参数不感兴趣了；它确实无关紧要。

当你运行函数 `sayhello:start()` 时，你会得到如示例 9-9 所示的输出。

```
1   1> sayhello:start().
2   接收者收到 nomessagedefined
3   2: "Hello"

5   2: "Hello"
6   接收者收到 Hello
7   2: "Hello"
8   接收者收到 Hello
9   2: "Hello"
10  接收者收到 Hello
11  进程元数为 2 的 'say_hello' 已完成
12  接收者收到 Hello
13  接收者进程已完成
示例 9-9.
```

那么接收者进程中发生了什么？只需要函数 `recipient` 即可；参见示例 9-10。

```
1   %% say_hello 消息的接收者
2   recipient() ->
3     receive
4       finished ->
5         io:format("接收者进程已完成∼n", []);
6       log ->
7         io:format("接收者收到日志消息∼n", []),
8         recipient();
9       What ->
10         io:format("接收者收到 ∼s∼n", [What]),
11         recipient()
12   end.
示例 9-10.
```

该函数定义了一个 `receive` 代码块。这个表达式定义了当通过 "!" 操作符发送消息时执行的代码。此示例未展示 `after` 表达式，该表达式可用于实现超时。

`receive` 代码块使用模式匹配。前两个模式是原子，第三个模式是值 `What`（注意首字母大小写不同）。代码只是输出一些字符串，以显示发生了什么。有趣的一行在示例 9-11 中。

```
recipient();
示例 9-11.
```

它建立了循环，因此当处理原子 `log` 或发送的值 `What` 并打印一些信息后，函数将继续执行。如果接收到原子 `finished`，它将直接终止。此实现是尾递归的，不会增长栈；请参见递归部分。

查看 Elixir 中相同的函数也很有帮助；参见示例 9-12。

```
1   # say_hello 消息的接收者
2   def recipient do
3     receive do
4       :finished  ->
5         IO.puts "接收者进程已完成"
6       :log ->
7         IO.puts "接收者收到日志消息"
8         recipient
9       what  ->
10         IO.puts "接收者收到 #{what}"
11         recipient
12     end
13   end
示例 9-12.
```

除了语法差异，两者是相同的。Elixir 添加了字符串插值，在第 10 行中使用了它：

```
"接收者收到 #{what}"
```



#### 在两台机器上运行

在 `bash` 或命令行中运行 Erlang 版本时，接收方和客户端会得到以下输出。首先，需要启动接收方；参见示例 9-13。

```
1   $ erl -sname precipient -setcookie scookie
2   Erlang/OTP 18 [erts-7.1] [source] [64-bit] [smp:8:8] [async-threads:10] [hipe]
3   [\kernel-poll:false] [dtrace]

5   Eshell V7.1 (abort with ^G)
6   (precipient@Wolfgangs-MacBook-Pro)1> sayhello:start_recipient().
7   true
8   Recipient received log message
9   Recipient received Hello
10   Recipient received Hello
11   Recipient process  finished
示例 9-13.
```

在第 1 行，您启动 Erlang VM 并设置节点名称（`precipient`）和魔法 cookie（`scookie`）。一旦接收方在第 6 行启动（`sayhello:start_recipient()`），它将等待消息并处理它们。魔法 cookie 允许所有拥有相同 cookie 值的节点相互通信。如果 cookie 值不同，调用将被阻止。

客户端以类似的方式启动，使用相同的魔法 cookie 和不同的节点名称（`psayhello`）；参见示例 9-14。

```
1   $ erl -sname psayhello -setcookie scookie
2   Erlang/OTP 18 [erts-7.1] [source] [64-bit] [smp:8:8] [async-threads:10] [hipe]
3   [\kernel-poll:false] [dtrace]

5   Eshell V7.1 (abort with ^G)
6   (psayhello@Wolfgangs-MacBook-Pro)1> sayhello:start_sayhello('precipient@Wolfgang\
7   s-MacBook-Pro').
8   3: "Hello"
9   3: "Hello"
10   Process arity 3 'say_hello' finished
示例 9-14.
```

发送方发送问候语，然后终止。

Elixir 版本的行为相同；参见示例 9-15 和 9-16。

```
1   $ iex --sname precipient --cookie scookie
2   Erlang/OTP 18 [erts-7.1] [source] [64-bit] [smp:8:8] [async-threads:10] [hipe]
3   [\kernel-poll:false] [dtrace]

5   Interactive Elixir (1.1.1) - press Ctrl+C to exit (type h() ENTER  for help)
6   iex(precipient@Wolfgangs-MacBook-Pro)1> SayHello.start_recipient
7   :yes
8   Recipient received log message
9   Recipient received Hello
10   Recipient received Hello
11   Recipient process  finished
示例 9-15.
```

```
1   $ iex --sname pinit --cookie scookie
2   Erlang/OTP 18 [erts-7.1] [source] [64-bit] [smp:8:8] [async-threads:10] [hipe]
3   [\kernel-poll:false] [dtrace]

5   Interactive Elixir (1.1.1) - press Ctrl+C to exit (type h() ENTER  for help)
6   iex(pinit@Wolfgangs-MacBook-Pro)1> Node.connect :"precipient@Wolfgangs-MacBook-P\
7   ro"
8   true
9   iex(pinit@Wolfgangs-MacBook-Pro)2> SayHello.start_sayhello
10   Hello
11   Hello
12   :log
13   Process 'say_hello' finished
示例 9-16.
```

在一台机器上运行两个进程可能足以进行测试，但 Erlang VM 在构建分布式和并发应用程序时展示了其强大之处。“Say Hello”示例虽然功能不多，但它实现了一个分布式进程的基本框架。

后面的章节将更深入地探讨在不同机器上调用进程的选项。在本示例中，您使用了全局命名空间。以下代码行

```
register(precipient, spawn(sayhello, recipient, [])).
```

在 Erlang 中，以及

```
:global.register_name(:precipient, precipient)
```

在 Elixir 中，是在全局注册表中注册一个名称，这本质上是一个复制到系统中所有运行 Erlang VM 的机器上的数据存储。“全局”指的是您的系统；该注册表对您的网络是私有的，可以位于您的本地环境，也可以部分或全部位于云端。注册的名称必须是唯一的，并且为了易于检索，通常使用原子（atom）。

您可以使用以下命令启动 shell：

```
erl -sname precipient -setcookie scookie
```

适用于 Erlang，或

```
iex --sname precipient --cookie scookie
```

适用于 Elixir。

参数 `-sname` 定义了机器的名称，在 Erlang 和 Elixir 中称为节点。在您的例子中，您将接收方节点命名为 `precipient`。您也可以使用参数 `name` 定义完全限定名称，而 `sname` 代表短名称。也可以使用 `-sname precipient@localhost`，这看起来像是定义了完全限定名称，但实际上是一个伪短名称。

![A434453_1_En_9_Figd_HTML.jpg](img/A434453_1_En_9_Figd_HTML.jpg) 终止节点

当您在实验中操作节点时，很可能会遇到某个节点仍在运行而需要终止它的情况。这似乎是一项简单的任务，但您需要知道（操作系统的）进程 ID。

在 Mac 上，可以使用 `epmd`、`lsof` 和 `kill` 来实现这一点。

您可以在本书的配套仓库的 `Scripts/Mac` 文件夹中找到名为 `kill_node_erlang.sh` 的 bash 脚本。该脚本基于 [GitHub 上的另一个脚本](https://gist.github.com/robertoaloi/8884096) ⁶。

所有注册的节点都可以通过执行示例 9-17 中所示的命令，使用 [Erlang 端口映射守护进程](https://erlang.org/doc/man/epmd.html) ⁷ 找到。

```
epmd -names
示例 9-17.
```

在 shell 中，可以使用内置函数 `nodes()` 来发现对进程可见的节点。在运行上述命令打开 shell 后，您会看到 `nodes()` 返回 `[]`，即空列表。发生了什么？首先，参数 `-setcookie` 或 `--cookie` 设置了一个秘密 cookie，在您的例子中是 `scookie`。您将在后面了解更多关于 Erlang/OTP 安全性的内容，但这个 cookie 是节点之间相互可见所必需的。我假设此时没有防火墙或其他端口限制。

其次，即使设置了秘密 cookie，节点之间也尚未通信，因此它们不知道彼此的存在。在 Erlang shell 中，如果您的名称是 `precipient@localhost`，您可以执行示例 9-18 中的代码，并且您将收到 `pong`（连接成功）或 `pang`（连接失败）。

```
net_adm:ping('precipient@localhost').
示例 9-18.
```

如果连接成功，两个节点都会将连接的节点显示为 `nodes()` 的输出。

Elixir 代码在注释中表明，命令

```
Node.connect :"precipient@machinename"
```

用于连接到另一个节点。

一旦节点之间建立了连接，您就可以向这些节点发送消息。在您的示例中，您使用

```
{precipient, Node} ! What
```

在 Erlang 中，或

```
send :global.whereis_name(:precipient), what
```

在 Elixir 中。

Erlang 版本将节点信息作为参数；Elixir 版本使用另一种选项直接查询全局名称数据存储。请记住，此数据存储存在于所有节点上，并会自动复制。

再次重申，两种语言版本仅在语法上有所不同。还有两点说明：

*   当使用多台机器时，必须先启动接收方进程，因为发送进程需要知道将消息发送到哪里。
*   在生产环境中，节点将自动启动。cookie 和名称信息可以在发布文件中配置。

现在进行快速测试。在 Erlang 实现中，`start()` 函数发送了示例 9-19 中所示的消息。

```
precipient ! nomessagedefined
示例 9-19.
```

接收函数中会发生什么，为什么会这样？



### 项目结构

数字资产仓库（`DAR`）项目的结构（关于`DAR`的介绍请参见第 4 章）如图 9-2 所示。

![A434453_1_En_9_Fig2_HTML.jpg](img/A434453_1_En_9_Fig2_HTML.jpg)

图 9-2. `DAR` 组件

各组件具有以下用途：

*   `darapi`：实现公共 API 的 HTTP 服务器进程。
*   `daractors`：类似于业务服务器的进程，负责处理和分发来自 API 的消息。
*   `dar_wflib`：实现为有限状态机的工作流进程。
*   `dar_imagelib`：处理图像（如水印）的库。
*   `dar_dblib`：提供对数据存储（如 MongoDB）访问的库。
*   `dar_gfslib`：提供对 MongoDB 的 GridFS 访问的库。

![A434453_1_En_9_Fige_HTML.jpg](img/A434453_1_En_9_Fige_HTML.jpg) Elixir 伞形项目

如果你使用 `–umbrella` 选项创建新项目，你将得到一个文件结构和配置，使项目能够包含多个应用程序。`Mix.exs` 中的 `project` 函数新增了一个键值对：`apps_path: "apps"`。它提示所有应用程序都位于指定的文件夹中，并且 `Mix` 会将其视为一个伞形项目。

编译和测试既可以在项目的根目录中进行，也可以通过 `iex -S mix` 启动项目中的所有应用程序。

你可以混合使用 Elixir 和 Erlang。选择哪种语言取决于第三方库的可用性。例如，通过 `erl-mongo` 可以轻松访问 GridFS，而 Elixir 库 `ecto-mongo` 则能更便捷地操作 MongoDB 及其他数据存储中的文档。项目最初使用了更多的 Erlang 模块，但随着时间的推移，大多数模块已改用 Elixir 实现。

### 混合使用 Erlang 和 Elixir 模块

混合使用 Erlang 和 Elixir 模块并非难事，因为最终源代码都会被编译成 BEAM 虚拟机能够理解的字节码。本章将参考项目早期的结构，其中包含更多的 Erlang 模块。虽然结构已经改变，但旧代码仍可在随附的 GitHub 仓库中找到。以下解释均基于该代码。

如果你希望让某个库同时被 Elixir 和 Erlang 模块访问，该如何操作？以 `dar_model` 为例。它是用 Erlang 编写的，可以在 `mix.exs` 中将其配置为依赖项；请参见示例 9-20。

```
1   defp deps do
2     [
3       {:mongodb_ecto, "∼>  0.1"},
4       {:dar_model, path: "∼/Projects/creative-common-dar/Erlang/Libs/dar_model"}
5    ]
6   end
示例 9-20.
```

`deps` 函数定义了一个依赖项列表，其中一个是针对包含 Erlang 项目的本地文件夹的路径依赖项。当你运行 `mix compile` 时，Erlang 项目会被自动编译。在内部，`mix` 使用已安装的 Rebar 版本来完成编译，因此 `.beam` 文件会在 Erlang 项目中更新。或者，你也可以将 Erlang 代码放入 Elixir 项目的 `*src` 文件夹中，`mix` 同样会编译这些代码。

反过来，从 Erlang 项目编译 Elixir 模块则不那么容易。对于较旧的 Rebar，存在一个[插件](https://github.com/yrashk/rebar_elixir_plugin) ⁸，但 Rebar3 没有。我尝试了几种方法来实现此目的，但都失败了。

正如你所见，Rebar3 对项目结构的要求非常严格。从 git 仓库或包仓库引入依赖项很简单。本地的 Erlang 仓库则需要通过一种我称之为“技巧”的方式来集成。在项目的 `checkouts` 文件夹中，可以创建一个指向项目源代码文件夹的符号链接（symlink），然后它就会与依赖项目一起被编译。例如，`dar_gfslib` 有一个指向 `dar_model` 的链接，并且 `rebar.config` 将该项目定义为依赖项；请参见示例 9-21。

```
1   {deps, [
2       {erlmongo, {git, "https://github.com/SergejJurecko/erlmongo.git"}},
3       dar_model
4   ]}.
示例 9-21.
```

那么，如何从 Erlang 代码中调用基于 Elixir 的模块呢？你可以使用 RPC 调用。在 `daractors` 中，你可以找到类似示例 9-22 中的代码行。

```
J  = rpc:call(
'dblib@localhost',
'Elixir.DarDblib',
write_meta_to_collection,
[M]).
示例 9-22.
```

这些代码行将参数 `M` 发送给 `Elixir.DarDblib` 模块中的 `write_meta_to_collection` 函数。请注意，模块名称必须以 `Elixir` 为前缀，并用单引号括起来。

从 Elixir 向 Erlang 模块发起 RPC 调用时，需要使用原子（atom）形式传递模块名和函数名；请参见示例 9-23。

```
:rpc.call(
:"dargfslib@Wolfgangs-MacBook-Pro",
:dar_gfslib_process_files,
:read_from_gfs,['filetestwrite','dar'])
示例 9-23.
```

Erlang 中的 RPC 由于其实现方式存在扩展性问题，因此社区开发了 [gen_rpc 服务器](https://github.com/priestjim/gen_rpc) ⁹ 以支持更好的扩展性。该实现可用于 Erlang 和 Elixir，并提供与 Erlang 原生 RPC 模块类似的 API。

### 库

以下库很可能涵盖了构建第一个基于 Erlang 和 Elixir 的应用程序所需的内容。其中穿插了一些不那么常见的库或应用程序，以展示系统的广度。所描述的所有库和应用程序均为开源软件。我还包含了一些与 Rebar3 配合不佳的库。

### 数据库访问：Ecto、Erlmongo 及其他

每个应用程序或服务都需要某种数据存储。Erlang 拥有 [Mnesia](http://erlang.org/doc/man/mnesia.html) ¹⁰ 这一功能强大的数据库，可免费用于商业用途。从 Erlang 或 Elixir 起步的公司通常需要访问来自 Oracle、IBM 或 Microsoft 的遗留系统以及大多数关系型数据库。

Erlang 支持 [ODBC 接口](http://erlang.org/doc/apps/odbc/databases.html) ¹¹，但正如手册所说，“目前仅定期针对 sqlserver 和 postgres 进行测试。”

像你在实现中使用的 [Erlmongo](https://github.com/SergejJurecko/erlmongo) ¹² 这类库，专注于特定的数据库，在本例中即 MongoDB。稍后你将看到更多关于 `Erlmongo` 的内容。

Elixir 的创造者及社区已经着手开发一个名为 `Ecto` 的现代数据库访问层。实际上，它是一个用于与数据库交互的领域特定语言。目前，以下数据库通过适配器得到支持：

*   MongoDB
*   MSSQL
*   MySQL
*   PostgreSQL
*   SQLite3

`Ecto` 现已推出第 2 版，是 Elixir 应用程序访问数据库的标准方式。随着支持集成 Elixir 包的 Rebar3 等工具的进一步发展，Erlang 模块也将能够使用这个数据库访问层。

### Riak KV

[Riak](http://basho.com/products/#riak) ¹³ 是一个键值数据库，提供商业企业许可证选项。它拥有丰富的文档，可以安装在各种 Linux 发行版上。

它不适合小型项目。如果项目需要一个分布式且负载均衡的数据存储，那么部署 Riak 的努力才是值得的。正如其网站上的用例描述所解释的那样，它面向高容量场景。

我将 Riak 纳入此概述，是为了展示一个超越简单库范畴的产品。同时，查阅其源代码以了解此类大型项目是如何组织与实现的，也是一个不错的主意。


```markdown
#### JSON

[Jiffy](https://github.com/davisp/jiffy)¹⁴ 是一个用于 Erlang 的 JSON（JavaScript 对象表示法）库。JSON 是一种轻量级的数据交换格式，易于人类读写，也易于机器解析和生成。Jiffy 的一个有趣之处在于它是一个 NIF（本地实现函数）。这意味着它是用 C 语言实现的，并在运行时从 Erlang 调用。

除了这个有趣的特点外，我使用它时也遇到了一些问题。首先，它需要在 `Rebar3` 中进行额外配置才能编译；参见示例 9-24。

```
1   {overrides,
2     [{override, jiffy, [
3       {plugins, [pc]},
4       {artifacts, ["priv/jiffy.so"]},
5       {provider_hooks, [
6         {post,
7           [
8             {compile, {pc, compile}},
9             {clean, {pc, clean}}
10           ]
11         }]
12       }
13     ]}
14   ]}.
示例 9-24.
```

该库的创建者正在努力使其兼容 `Rebar3`，因此未来可能无需这些变通方法即可正常工作。

那么，我该如何解码一个真实的 JSON 文件呢？结果是，示例 9-25 中显示的文件需要像示例 9-26 那样调用。

```
1   {
2     "Title": "The boy that did not want to speak",
3     "Meta": {
4       "Pages":  "12"
5    }
6   }

8   {"Title": "The boy that did not want to speak","Meta": {"Pages": "12"}}
示例 9-25.
```

```
1   1> jiffy:decode(>).
3   {[{>,>},
4      {>,{[{>,>}]}}]}
示例 9-26.
```

当然，所有的引号都需要转义，并且整个字符串需要包裹在一个二进制列表中。另一个库：[jsone](https://github.com/sile/jsone)¹⁵ 也是如此。这是 Erlang 固有的字符串问题，大多数时候不会出现，但尝试将其用于网页或服务时，问题就会浮出水面。

Erlang Web 服务器 Cowboy 以一种方式解决了这个问题：请求体中的 JSON 字符串是二进制列表，可以直接传入 JSON 库的 `decode` 函数。

[Poison](https://github.com/devinus/poison)¹⁶ 是一个用于 Elixir 的 JSON 库，它没有上述问题。将其添加到 `mix.exs` 的依赖项后，可以像示例 9-27 那样调用 `Poison`。

```
1   iex(1)> Poison.decode!(∼s({"Title": "The boy that did not want to speak","Meta":\
2    {"Pages": "12"}}))
3   %{"Meta" => %{"Pages" => "12"}, "Title" => "The boy that did not want to speak"}
示例 9-27.
```

你可以使用符号 `∼s` 将 JSON 包裹成一个字符串，它会按预期转换成一个包含嵌套结构体的结构体。当你想要将包含引号的字符串表示为字符串而无需转义引号时，这种符号在这种场景下非常有用。

这仅仅是一些例子。Elixir 至少还有 14 个其他的 JSON 库可用。

### 日志记录：Lager

[Lager](https://github.com/basho/lager)¹⁷ 是一个用于 Erlang 的日志记录库，但存在一个 [Elixir 的封装库](https://github.com/khia/exlager)¹⁸。它可以以多种方式进行配置，以便按照项目需求显示或保存日志信息。

一个缺点是 `Lager` 目前与 `Rebar3` 的配合并不好；至少我无法找到让 `Lager` 理解所需配置的方法。由于 API 服务的 Erlang 实现已被 Elixir/Phoenix 版本取代，我没有投入太多时间在这个问题上。尽管如此，无论是否使用 `Rebar3`，其默认配置都能很好地工作。

首先，需要将 `Lager` 依赖项添加到 `rebar.config` 的 `deps` 部分，如示例 9-28 所示。

```
{lager, {git, "git://github.com/basho/lager.git", {tag, "2.2.2"}}}
示例 9-28.
```

如果该模块在 `relx` 定义中，则可以在启动期间自动启动；参见示例 9-29。

```
1   {relx, [{release, { darapi , "0.1.0" },
2            [
3             lager,
4             cowboy,
5             jsone,
6             uuid,
7             darapi ,
8             sasl,
9             daractors]},

11           {sys_config, "./config/sys.config"},
12           {vm_args, "./config/vm.args"},

14           {dev_mode, true},
15           {include_erts, false},

17           {extended_start_script, true}]
18   }.
示例 9-29.
```

它也可以从代码中启动，如示例 9-30 所示。

```
lager:start()
示例 9-30.
```

无论如何，都需要在全局或模块中定义编译器指令。如果没有它，`Lager` 的调用将会失败：参见示例 9-31。

```
-compile([{parse_transform,  lager_transform}]).
示例 9-31.
```

一旦你有了 `Lager`，就可以简单地让它记录一些信息，如示例 9-32 所示。

```
1   lager:info("from_json: Method∼p∼n", [lager:pr(Method, ?MODULE)])
2   lager:error("from_json: Method∼p∼n", [lager:pr(Method, ?MODULE)])
示例 9-32.
```

在默认配置下，消息会连同头部一起被放置到 `log` 文件夹中的文件中，如果该文件夹不存在，`Lager` 会创建它。信息消息进入 `console.txt`，错误消息进入 `error.txt`。

上面示例中的这几行将会导致日志文件中出现示例 9-33 所示的条目。

```
2016-05-26 08:57:10.330 [info] @darapi _handler_assets:from_json:61 from\
_json: Method>
2016-05-26 08:57:10.330 [error] @darapi _handler_assets:from_json:62 fro\
m_json: Method>
示例 9-33.
```

默认情况下，控制台也会输出信息。还有一些方法可以将日志重定向到数据库、使用彩色控制台输出、设置日志记录的严重级别，或者捕获 Erlang 错误并记录它们。

Elixir 应用程序也可以通过封装库来使用 `Lager`，尽管 Elixir 系统中已存在一个日志记录器，其功能与 `Lager` 基本相同。

如果你想使用 `Lager`，你需要在 `mix.exs` 中定义 `lager` 及其封装库的依赖项，并在启动时启动它们；参见示例 9-34。

```
def application do
[
mod: {DarDblib.App, []},
applications: [:logger, :exlager]
]
end
defp deps do
[
{:lager, git: "https://github.com/basho/lager.git"},
{:exlager ,git: "https://github.com/khia/exlager.git"}
]
end
示例 9-34.
```

之后，你可以使用不同严重级别记录消息，如示例 9-35 所示。

```
1   Lager.debug "Debug message"
2   Lager.info "Info message"
3   Lager.notice "Notice message"
4   Lager.warning "Warning  message"
5   Lager.error "Error message"
6   Lager.critical "Critical  message"
7   Lager.alert "Alert  message"
8   Lager.emergency "Emergency message"
示例 9-35.
```

与在 Erlang 中一样，所有消息都将写入控制台以及 `log` 文件夹中的文件，如果该文件夹不存在，`Lager` 会创建它。

一些配置，例如文件的截断大小和严重级别，可以在代码中或作为编译器选项进行设置。
```


### Timex

[Timex](https://github.com/bitwalker/timex) 是一个用于 Elixir 的库，用来处理代码中总是令人望而生畏的本地时间、时间戳和日期。它可以处理时区、自定义格式化和解析，并且文档非常完善。

像往常一样，将依赖项添加到 `mix.exs` 中，然后可选地添加示例 9-36 中所示的行。

```
{:timex, "∼> 2.1.5"}
示例 9-36.
```

这行代码调用了 `Timex` 模块中的 `using` 宏，并为几种类型添加了别名，因此例如 `Timex.DateTime` 可以直接作为 `DateTime` 访问。参见示例 9-37。

```
1   iex(1)> timezone1 = Timex.timezone("Africa/Nairobi", Timex.DateTime.today)
2   #
3   iex(2)> Timex.DateTime.now
4   #
5   iex(3)> tu = Timezone.convert Timex.DateTime.now, timezone1
6   #
7   iex(4)> tu |> Timex.format!("{ISO:Extended}")
8   "2016-05-26T11:54:52.785+03:00"
9   iex(5)> tu |> Timex.format!("{ANSIC}")
10   "Thu May 26 11:54:52 2016"
示例 9-37.
```

在第 1 行，你为内罗毕创建了一个时区。该库使用此[列表](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones)中的名称，因此你将时区名称定义为 `Africa/Nairobi`。

第 3 行是获取当前日期和时间并将其格式化为通用日期时间的命令。你将其转换为内罗毕时区。第 7 行和第 9 行以不同格式格式化日期和时间。有超过 20 种格式可供选择，如果这不能满足你的需求，还可以定义自定义格式。

一个很好的补充是，Timex 还可以与 Ecto 一起工作，在需要的地方提供时间戳。

总的来说，Timex 是一个非常好的库，可以满足在 Elixir 应用程序中处理日期和时间的任何需求。

在 1.3 版本中，Elixir 添加了 `Calendar` 模块。它的目标是提供互操作性，并提供基本功能。它与社区库 [Calendar](https://github.com/lau/calendar) 类似，后者可以使用 Elixir 1.3 中的内置日历类型，但提供了更多功能。与上述类似的示例如示例 9-38 所示。

```
1   iex(1)> nbo = Calendar.DateTime.now! "Africa/Nairobi"
2   %DateTime{calendar: Calendar.ISO, day: 23, hour: 12, microsecond: {149378, 6},
3    minute: 31, month: 7, second: 54, std_offset: 0, time_zone: "Africa/Nairobi",
4   utc_offset: 10800, year: 2016, zone_abbr: "EAT"}
5   iex(2)> nbo |> Calendar.DateTime.shift_zone!("Europe/Vienna")
6               |> Calendar.DateTime.Format.iso8601
7   "2016-07-23T11:31:54.149378+02:00"
示例 9-38.
```

#### UUID

很多时候，可以在将数据写入数据存储之前创建唯一的 ID 值。库 [uuid](https://github.com/okeuday/uuid) 可以处理这一点。

添加依赖项（通过 git 或本地通过 `_checkouts`）后，你可以像示例 9-39 那样使用该库。

```
1   new_uuid(Pid)  ->
2     U = uuid:new(Pid),
3     {UU,_} = uuid:get_v1(U),
4     uuid:uuid_to_string(UU,standard).
示例 9-39.
```

该函数接受一个 PID，因为库 `uuid` 用它来进行随机化。当你调用该函数时，你会获得一个 uuid，如示例 9-40 所示。

```
1   1> darapi _helpers:new_uuid(self()).
2   "f538acae-232a-11e6-93a9-90e6000000ab"
示例 9-40.
```

uuid 可以用不同方式格式化；我在这里展示了默认（标准）格式。

这个简短的概述只是让你对可用的内容有一个初步了解。一些其他库会在你的实现中使用，并将在第 10 章和第 11 章中进一步解释，尤其是 Web 库。对于其他库，你可以在附录 B 中找到信息。

脚注

1: [`http://rvirding.blogspot.co.ke/2009/10/what-are-bifs.html`](http://rvirding.blogspot.co.ke/2009/10/what-are-bifs.html)

2: [`http://erlang.org/doc/man/erlang.html`](http://erlang.org/doc/man/erlang.html)

3: [`http://elixir-lang.org/docs/stable/elixir/Kernel.html`](http://elixir-lang.org/docs/stable/elixir/Kernel.html)

4: [`https://github.com/erlang/otp/blob/maint/erts/emulator/beam/erl_term.h#L571`](https://github.com/erlang/otp/blob/maint/erts/emulator/beam/erl_term.h#L571)

5: [`http://erlang.org/doc/apps/erts/erl_ext_dist.html#id93725`](http://erlang.org/doc/apps/erts/erl_ext_dist.html#id93725)

6: [`https://gist.github.com/robertoaloi/8884096`](https://gist.github.com/robertoaloi/8884096)

7: [`https://erlang.org/doc/man/epmd.html`](https://erlang.org/doc/man/epmd.html)

8: [`https://github.com/yrashk/rebar_elixir_plugin`](https://github.com/yrashk/rebar_elixir_plugin)

9: [`https://github.com/priestjim/gen_rpc`](https://github.com/priestjim/gen_rpc)

10: [`http://erlang.org/doc/man/mnesia.html`](http://erlang.org/doc/man/mnesia.html)

11: [`http://erlang.org/doc/apps/odbc/databases.html`](http://erlang.org/doc/apps/odbc/databases.html)

12: [`https://github.com/SergejJurecko/erlmongo`](https://github.com/SergejJurecko/erlmongo)

13: [`http://basho.com/products/#riak`](http://basho.com/products/#riak)

14: [`https://github.com/davisp/jiffy`](https://github.com/davisp/jiffy)

15: [`https://github.com/sile/jsone`](https://github.com/sile/jsone)

16: [`https://github.com/devinus/poison`](https://github.com/devinus/poison)

17: [`https://github.com/basho/lager`](https://github.com/basho/lager)

18: [`https://github.com/khia/exlager`](https://github.com/khia/exlager)

19: [`https://github.com/bitwalker/timex`](https://github.com/bitwalker/timex)

20: [`https://en.wikipedia.org/wiki/List_of_tz_database_time_zones`](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones)

21: [`https://github.com/lau/calendar`](https://github.com/lau/calendar)

22: [`https://github.com/okeuday/uuid`](https://github.com/okeuday/uuid)



