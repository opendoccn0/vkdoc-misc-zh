# 3. 使用调试器进行程序分析：GDB

在本章中，我们将向您介绍如何调试汇编程序。调试是一项重要的技能，因为借助调试器，您可以以十六进制、二进制或十进制表示形式检查寄存器和内存的内容。从前一章您已经知道，CPU 会大量使用寄存器和内存，而调试器允许您逐步执行指令，同时观察寄存器、内存和标志位的内容如何变化。也许您已经经历过第一个汇编程序在执行时崩溃，并显示“内存段错误”这样不友好的消息。有了调试器，您可以单步执行程序，并准确找到问题所在的位置和原因。

## 开始调试

一旦您成功汇编并链接了您的 `hello, world` 程序且没有错误，就会得到一个可执行文件。使用调试器工具，您可以将可执行程序加载到计算机内存中，并在检查各个寄存器和内存位置的同时逐行执行它。有几种免费和商业调试器可用。在 Linux 中，所有调试器的鼻祖是 `GDB`；它是一个命令行程序，命令非常晦涩难懂。真是乐趣无穷！在后续章节中，我们将使用 `SASM`，这是一个基于 `GDB` 的图形用户界面工具。但是，掌握一些 `GDB` 本身的基础知识可能很有用，因为并非所有 `GDB` 的功能都在 `SASM` 中可用。

在您作为汇编程序员的未来职业生涯中，您肯定会接触到各种具有友好用户界面的调试器，每个都针对特定平台，例如 Windows、Mac 或 Linux。与 CLI 调试器相比，这些 GUI 调试器将帮助您更轻松地调试冗长而复杂的程序。但 `GDB` 是一种全面的、用来在 Linux 上进行调试的“快速而简陋”的方法。`GDB` 安装在大多数 Linux 开发系统上，如果没有，也很容易安装以进行故障排除，而不会给系统带来太多开销。我们现在将使用 `GDB` 向您介绍一些基础知识，并在后续章节中转向其他工具。需要说明一点，`GDB` 似乎是为调试高级语言而开发的；某些功能在调试汇编时不会有任何帮助。

第一次使用 CLI 调试器调试程序可能会令人不知所措。阅读本章时请不要气馁；您会发现随着学习的深入，事情会变得越来越容易。

要开始调试 `hello` 程序，请在 CLI 中导航到您保存 `hello` 程序的目录。在命令提示符下，键入以下内容：

```
gdb hello
```

`GDB` 会将可执行文件 `hello` 加载到内存中，并用自己的提示符 `(gdb)` 进行响应，等待您的指令。如果您键入以下内容：

```
list
```

`GDB` 将显示您代码的若干行。再次键入 `list`，`GDB` 将显示接下来的行，依此类推。要列出一行特定行，例如代码的开始，请键入 `list 1`。图 3-1 显示了一个示例。

![../images/483996_1_En_3_Chapter/483996_1_En_3_Fig1_HTML.jpg](img/483996_1_En_3_Fig1_HTML.jpg)
图 3-1 `GDB` `list` 命令的输出

如果您屏幕上的输出与我们的屏幕不同，包含许多 `%` 符号，那么您的 `GDB` 配置为使用 AT&T 语法风格。我们将使用 Intel 语法风格，它（对我们来说）更直观。稍后我们将展示如何更改风格。

如果您键入以下内容：

```
run
```

`GDB` 将运行您的 `hello` 程序，打印 `hello, world`，然后返回到其提示符 `(gdb)`。图 3-2 显示了在我们屏幕上的结果。

![../images/483996_1_En_3_Chapter/483996_1_En_3_Fig2_HTML.jpg](img/483996_1_En_3_Fig2_HTML.jpg)
图 3-2 `GDB` `run` 命令的输出

要退出 `GDB`，请键入 `quit`。

让我们用 `GDB` 做一些有趣的事情吧！

但首先，我们将更改反汇编风格；仅当您在上一个练习中看到 `%` 符号时才执行此操作。如果尚未加载，请将可执行文件 `hello` 加载到 `GDB` 中。键入以下内容：

```
set disassembly-flavor intel
```

这将把反汇编代码设置为您已经熟悉的格式。您可以通过在 Linux shell 配置文件中进行适当设置，使 Intel 成为 `GDB` 的默认风格。请参阅您的 Linux 发行版的文档。在 Ubuntu 18.04 中，在您的主目录中创建一个 `.gdbinit` 文件，其中包含上面的 `set` 指令。注销并重新登录，此后您就应该可以使用 Intel 风格的 `GDB` 了。

使用 `hello` 启动 `GDB` 以开始您的分析。正如您之前所学，`hello, world` 程序首先在 `section.data` 和 `section.bss` 中初始化一些数据，然后进入 `main` 标签。那里是动作开始的地方，所以让我们从那里开始检查。

在 `(gdb)` 提示符下，输入以下命令：

```
disassemble main
```

`GDB` 返回你的源代码，大致如此。返回的源代码与你最初编写的源代码不完全相同。很奇怪，不是吗？这是怎么回事？需要做一些分析。图 3-3 显示了在我们的计算机上 `GDB` 返回的内容。

![../images/483996_1_En_3_Chapter/483996_1_En_3_Fig3_HTML.jpg](img/483996_1_En_3_Fig3_HTML.jpg)
图 3-3 `GDB` 反汇编输出

左侧以 `0x00...` 开头的那串长数字是内存地址，它们是程序机器指令的存储位置。正如你所见，从地址和第二行的 `<+5>` 来看，第一条指令 `mov eax,0x1` 需要 5 个字节的内存。但等一下，在我们的源代码中我们写的是 `mov rax,1`，这里出现 `eax` 是怎么回事？

如果你查看第 2 章的寄存器表，你会发现 `eax` 是 `rax` 寄存器的低 32 位部分。汇编器足够聪明，它意识到对于存储数字 1 来说，使用 64 位寄存器太浪费资源了，因此它使用了 32 位寄存器。使用 `edi` 和 `edx` 代替 `rdi` 和 `rdx` 也是同样的道理。64 位汇编器是 32 位汇编器的扩展，你会看到只要可能，汇编器就会使用 32 位指令。

`0x1` 是十进制数字 `1` 的十六进制表示，`0xd` 是十进制数 `13`，`0x3c` 是十进制数 `60`。

`nop` 指令表示“无操作”，由汇编器出于内存管理的原因插入在那里。

我们的 `msg` 发生了什么？指令 `mov rsi, msg` 被替换成了 `movabs rsi,0x601030`。现在不用担心 `movabs`，它之所以存在是因为 64 位寻址，用于将一个立即数（值）放入寄存器。`0x601030` 是 `msg` 在我们计算机上存储的内存地址。在你的情况下，这个地址可能不同。

在 `(gdb)` 提示符下，输入以下命令：

```
x/s 0x601030
```

或

```
x/s 'your_memory_address'
```

`GDB` 会回复输出，如图 3-4 所示。

![../images/483996_1_En_3_Chapter/483996_1_En_3_Fig4_HTML.jpg](img/483996_1_En_3_Fig4_HTML.jpg)
图 3-4 `GDB` 输出

`x` 代表“检查”（examine），`s` 代表“字符串”（string）。`GDB` 回复说 `0x601030` 是字符串 `msg` 的起始位置，并尝试显示整个字符串直到字符串终止字符 `0`。现在你知道为什么我们在 `hello, world` 后面放一个终止字符 `0` 的原因之一了。

你也可以输入以下命令：

```
x/c 0x601030
```

来获得如图 3-5 所示的输出。

![../images/483996_1_En_3_Chapter/483996_1_En_3_Fig5_HTML.jpg](img/483996_1_En_3_Fig5_HTML.jpg)
图 3-5 `GDB` 输出

使用 `c` 你可以请求一个字符。这里 `GDB` 返回了 `msg` 的第一个字符，并附带了该字符的十进制 ASCII 码。上网搜索一下 ASCII 码表来验证，并将该表放在手边以备将来使用；没有必要记忆它。或者打开另一个终端窗口，在 CLI 下输入 `man ascii`。

让我们看一些其他例子。

使用以下命令显示从某个内存地址开始的 13 个字符（见图 3-6）：

```
x/13c 0x601030
```

![../images/483996_1_En_3_Chapter/483996_1_En_3_Fig6_HTML.jpg](img/483996_1_En_3_Fig6_HTML.jpg)
图 3-6 `GDB` 输出

使用以下命令以十进制表示法显示从某个内存地址开始的 13 个字符（见图 3-7）：

```
x/13d 0x601030
```

![../images/483996_1_En_3_Chapter/483996_1_En_3_Fig7_HTML.jpg](img/483996_1_En_3_Fig7_HTML.jpg)
图 3-7 `GDB` 输出

使用以下命令以十六进制表示法显示从某个内存地址开始的 13 个字符（见图 3-8）：

```
x/13x 0x601030
```

![../images/483996_1_En_3_Chapter/483996_1_En_3_Fig8_HTML.jpg](img/483996_1_En_3_Fig8_HTML.jpg)
图 3-8 `GDB` 输出

使用以下命令显示 `msg`（见图 3-9）：

```
x/s &msg
```

![../images/483996_1_En_3_Chapter/483996_1_En_3_Fig9_HTML.jpg](img/483996_1_En_3_Fig9_HTML.jpg)
图 3-9 `GDB` 输出

让我们回到反汇编列表。输入以下命令：

```
x/2x 0x004004e0
```

这会以十六进制显示从 `0x004004e0` 开始的两个内存地址的内容（见图 3-10）。

![../images/483996_1_En_3_Chapter/483996_1_En_3_Fig10_HTML.jpg](img/483996_1_En_3_Fig10_HTML.jpg)
图 3-10 `GDB` 输出

这是我们的第一条指令 `mov eax,0x1` 的机器语言形式。我们在检查 `hello.lst` 文件时已经看到了同样的指令。

## 逐步执行！

让我们用调试器逐步执行程序。如果程序还没加载，请重新在 `GDB` 中加载它。

首先，我们在程序中设置一个断点，暂停执行并允许我们检查一些东西。输入以下命令：

```
break main
```

在我们的例子中，`GDB` 回复的输出如图 3-11 所示。

![../images/483996_1_En_3_Chapter/483996_1_En_3_Fig11_HTML.jpg](img/483996_1_En_3_Fig11_HTML.jpg)
图 3-11 `GDB` 输出

然后输入以下命令：

```
run
```

图 3-12 显示了输出。

![../images/483996_1_En_3_Chapter/483996_1_En_3_Fig12_HTML.jpg](img/483996_1_En_3_Fig12_HTML.jpg)
图 3-12 `GDB` 输出

调试器在断点处停止，并显示将要执行的下一条指令。也就是说，`mov rax,1` **尚未执行**。

输入以下命令：

```
info registers
```

`GDB` 返回输出，如图 3-13 所示。

![../images/483996_1_En_3_Chapter/483996_1_En_3_Fig13_HTML.jpg](img/483996_1_En_3_Fig13_HTML.jpg)
图 3-13 `GDB` 寄存器输出

寄存器的内容现在不重要，除了 `rip`，即指令指针。寄存器 `rip` 的值为 `0x4004e0`，这是下一条要执行指令的内存地址。检查你的反汇编列表；`0x4004e0`（在我们的例子中）指向第一条指令 `mov rax,1`。`GDB` 就在这条指令之前停止，并等待你的命令。**记住一条很重要：`rip` 指向的指令尚未执行**。

在你的情况下，`GDB` 可能显示不同于 `0x4004e0` 的值。这没关系；它是内存中那一特定行的地址，根据你的计算机配置可能不同。

输入以下命令以单步执行：

```
step
```

然后输入以下命令，它是 `info registers` 的缩写：

```
i r
```

图 3-14 显示了输出。

![../images/483996_1_En_3_Chapter/483996_1_En_3_Fig14_HTML.jpg](img/483996_1_En_3_Fig14_HTML.jpg)
图 3-14 `GDB` 寄存器输出

确实，`rax` 现在包含了 `0x1`，而 `rip` 包含了下一要执行指令的地址。

继续逐步执行程序，注意 `rsi` 如何接收 `msg` 的地址，打印出 `hello, world` 到屏幕上，然后退出。同时注意 `rip` 如何每次都指向下一条要执行的指令。

## 一些额外的 GDB 命令

`break` 或 `b`: 像之前一样设置断点。

```
disable breakpoint number
enable breakpoint number
delete breakpoint number
```

`continue` 或 `c`: 继续执行直到下一个断点。

`step` 或 `s`: 步入当前行，最终跳入被调用的函数。

`next` 或 `n`: 单步跳过当前行，并停在下一行。

`help` 或 `h`: 显示帮助信息。

`tui enable`: 启用一个简单的文本用户界面；要禁用，请使用 `tui disable`。

`print` 或 `p`: 打印变量、寄存器等的值。

以下是一些示例：

- 打印 `rax`: `p $rax`
- 以二进制打印 `rax`: `p/t $rax`
- 以十六进制打印 `rax`: `p/x $rax`

关于 `GDB` 有一个重要的说明：要正确使用它，你必须在代码中插入一个函数序言和一个函数尾声。我们将在下一章展示如何做到这一点，并在之后的章节中，当我们讨论栈帧时，再详细讨论函数序言和函数尾声。对于像 `hello, world` 这样的短程序，没有问题。但是对于较长的程序，如果没有序言或尾声，`GDB` 会表现出意外行为。

多练习使用 `GDB`，参考在线手册（在 CLI 输入 `man gdb`），并熟悉 `GDB`，因为即使你使用的是图形界面调试器，某些功能也可能不可用。或者你可能根本不想在你的系统上安装图形界面调试器。

## hello, world 的一个略微改进的版本

你注意到了吗，在打印 `hello, world` 之后，命令提示符出现在了同一行。我们希望 `hello, world` 能单独打印在一行，而命令提示符则换到新的一行。

列表 <3-1> 展示了实现此功能的代码。

```
;hello2.asm
section .data
msg    db    "hello, world",0
NL     db    0xa  ; ascii code for new line
section .bss
section .text
global main
main:
mov     rax, 1        ; 1 = write
mov     rdi, 1        ; 1 = to stdout
mov     rsi, msg      ; string to display
mov     rdx, 12       ; length of string, without 0
syscall               ; display the string
mov     rax, 1        ; 1 = write
mov     rdi, 1        ; 1 = to stdout
mov     rsi, NL       ; display new line
mov     rdx, 1        ; length of the string
syscall               ; display the string
mov     rax, 60       ; 60 = exit
mov     rdi, 0        ; 0 = success exit code
syscall               ; quit
Listing 3-1
A Better Version of hello,world
```

在你喜欢的编辑器中输入这段代码，并将其保存到一个新目录中，文件名为 `hello2.asm`。将之前的 `makefile` 复制到这个新目录；在该 `makefile` 中，将所有的 `hello` 替换为 `hello2`，然后保存文件。

我们添加了一个变量 `NL`，其中包含十六进制 `0xa`，这是换行符的 ASCII 码，并在打印 `msg` 之后立即打印这个 `NL` 变量。就是这样！继续——汇编并运行它（见图 <3-15>）。

![../images/483996_1_En_3_Chapter/483996_1_En_3_Fig15_HTML.jpg](img/483996_1_En_3_Fig15_HTML.jpg)

图 3-15
一个更好的 hello, world 版本

另一种实现方法是修改我们的 `msg`，如下所示：

```
msg   db      "hello, world",10,0
```

这里的 `10` 是换行符的十进制表示（十六进制为 `0xa`）。试试看！不要忘记将 `rdx` 增加到 `13`，以容纳新增的 `10` 字符。

列表 <3-2> 展示了代码。将其保存到另一个目录中，文件名为 `hello3.asm`，相应地复制并修改 `makefile`，然后构建并运行。

```
;hello3.asm
section .data
msg      db      "hello, world",10,0
section .bss
section .text
global main
main:
mov     rax, 1            ; 1 = write
mov     rdi, 1            ; 1 = to stdout
mov     rsi, msg          ; string to display
mov     rdx, 13           ; length of string, without 0
syscall                   ; display the string
mov     rax, 60           ; 60 = exit
mov     rdi, 0            ; 0 = success exit code
syscall                   ; quit
Listing 3-2
Another Version of hello,world
```

然而，使用这个版本意味着换行符成为了字符串的一部分，这并非总是我们想要的，因为换行符是一个格式化指令，你可能只打算在显示字符串时使用，而不是在执行其他字符串处理函数时使用。另一方面，它让你的代码更简单、更简短。这由你来决定！

## 本章小结

在本章中，你学到了以下内容：

- 如何使用 `GDB`，一个命令行调试器
- 如何打印一个新行