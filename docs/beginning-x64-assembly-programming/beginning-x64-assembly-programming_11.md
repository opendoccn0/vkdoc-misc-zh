# 8. 内存

处理器将内存用作数据和指令的存储空间。我们之前已经讨论过寄存器，它们是高速访问的存储位置。访问内存比访问寄存器慢得多。但寄存器的数量是有限的。内存大小的理论限制是 2⁶⁴个地址，即 18,446,744,073,709,551,616 个地址，或者说 16 EB。由于实际设计上的问题，您无法使用那么多内存！现在是时候更详细地研究内存了。



## 探索内存

清单 8-1 展示了一个我们将用于讨论内存的示例。

```
; memory.asm
section .data
bNum        db    123
wNum        dw    12345
warray      times        5 dw 0      ; 5 字数组
; 包含 0
dNum        dd    12345
qNum1       dq    12345
text1       db    "abc",0
qNum2       dq    3.141592654
text2       db    "cde",0
section .bss
bvar  resb  1
dvar  resd  1
wvar  resw  10
qvar  resq  3
section .text
global main
main:
push   rbp
mov   rbp, rsp
lea   rax, [bNum]      ;将 bNum 的地址加载到 rax
mov   rax, bNum        ;将 bNum 的地址加载到 rax
mov   rax, [bNum]      ;将 bNum 处的值加载到 rax
mov   [bvar], rax      ;将 rax 的值加载到 bvar 地址处
lea   rax, [bvar]      ;将 bvar 的地址加载到 rax
lea   rax, [wNum]      ;将 wNum 的地址加载到 rax
mov   rax, [wNum]      ;将 wNum 的内容加载到 rax
lea   rax, [text1]     ;将 text1 的地址加载到 rax
mov   rax, text1       ;将 text1 的地址加载到 rax
mov   rax, text1+1     ;将第二个字符加载到 rax
lea   rax, [text1+1]   ;将第二个字符加载到 rax
mov   rax, [text1]     ;从 text1 开始加载到 rax
mov   rax, [text1+1]   ;从 text1+1 开始加载到 rax
mov   rsp,rbp
pop   rbp
ret
清单 8-1
memory.asm
```

创建这个程序。该程序没有输出；请使用调试器逐步执行每条指令。SASM 在此处很有用。

我们定义了一些不同大小的变量，包括一个由五个双字填充零组成的数组。我们还在 `section .bss` 中定义了一些条目。在你的调试器中查找 `rsp`，即堆栈指针；它是一个非常高的值。*堆栈指针* 指的是高内存中的一个地址。*堆栈* 是内存中用于临时存储数据的一个区域。随着更多数据存入，堆栈会增长，并且会向下增长，即从高地址向低地址增长。每次将数据放入堆栈时，堆栈指针 `rsp` 都会减小。我们将在单独的一章中讨论堆栈，但请记住，堆栈是高内存中的某个地方。见图 8-1。

![../images/483996_1_En_8_Chapter/483996_1_En_8_Fig1_HTML.jpg](img/483996_1_En_8_Fig1_HTML.jpg)

图 8-1

`rsp` 包含高内存中的一个地址

我们使用了 `lea` 指令，意思是“加载有效地址”，来将 `bNum` 的内存地址加载到 `rax` 中。我们可以通过 `mov` 指令获得相同的结果，只是 `bNum` 周围不加方括号。如果我们在 `mov` 指令中使用方括号 `[]`，那么我们将加载数值，而不是 `bNum` 处的地址。但我们并没有仅将 `bNum` 加载到 `rax` 中。由于 `rax` 是一个 64 位（或 8 字节）的寄存器，因此会有更多字节被加载到 `rax` 中。我们的 `bNum` 是 `rax` 中最右边的字节（小端序）；这里我们只对寄存器 `al` 感兴趣。当你需要 `rax` 仅包含值 123 时，你首先需要清除 `rax`，如下所示：

```
xor rax, rax
```

然后，不要使用：

```
mov rax, [bNum]
```

而应使用：

```
mov al, [bNum]
```

注意你与内存之间来回移动的数据的大小。例如，请看以下指令：

```
mov [bvar],rax
```

使用这条指令，你将 `rax` 中的 8 个字节移动到了地址 `bvar` 处。如果你只想将 123 写入 `bvar`，那么你可以通过调试器检查你是否覆盖了内存中的另外 7 个字节（在 SASM 内存窗口中为 `bvar` 选择类型 `d`）！这可能会在你的程序中引入难以发现的错误。为避免这种情况，请将指令替换为以下内容：

```
mov [bvar],al
```

当将内存地址 `text1` 的内容加载到 `rax` 时，请注意 `rax` 中的值是如何以小端序表示的。逐步执行程序，研究不同的指令，并更改值和大小，看看会发生什么。

加载内存地址有两种方法：`mov` 和 `lea`。使用 `lea` 可以使代码更易读，因为每个人都能立即看出你在处理地址。你还可以使用 `lea` 来加速计算，但我们在这里不会为此目的使用 `lea`。

启动 `gdb memory`，然后执行 `disass main`，查看左侧带有内存地址的列（图 8-2）。别忘了先按照前一章的说明，删除 SASM 为了正确调试而添加的行。在我们的例子中，第一条指令位于地址 `0x4004a0`。

![../images/483996_1_En_8_Chapter/483996_1_En_8_Fig2_HTML.jpg](img/483996_1_En_8_Fig2_HTML.jpg)

图 8-2

GDB 反汇编 main

现在，我们将在命令行中使用 `readelf`。请记住，我们要求 NASM 使用 ELF 格式进行汇编（参见 `makefile`）。`readelf` 是一个命令行界面工具，用于获取有关可执行文件的更多信息。如果你迫不及待地想了解有关链接器的更多信息，这里有一个有趣的信息来源：

*   *链接器与加载器*，John R. Levine，1999 年，摩根·考夫曼软件工程与编程系列

以下是关于 ELF 格式的简短介绍：

*   [`https://linux-audit.com/elf-binaries-on-linux-understanding-and-analysis/`](https://linux-audit.com/elf-binaries-on-linux-understanding-and-analysis/)

或者

*   [`https://www.cirosantilli.com/elf-hello-world/`](https://www.cirosantilli.com/elf-hello-world/)

正如你可能猜到的，在命令行中你也可以输入以下内容：

```
man elf
```

为了我们的目的，在命令行中输入以下内容：

```
readelf --file-header ./memory
```

你将获得关于我们可执行文件 `memory` 的一些通用信息。查看 `入口点地址：0x4003b0`。这是我们程序开始的内存位置。因此，在程序入口和如 `GDB` 中所示的代码开始地址 (`0x4004a0`) 之间，存在一些开销。文件头为我们提供了关于操作系统和可执行代码的额外信息。见图 8-3。

![../images/483996_1_En_8_Chapter/483996_1_En_8_Fig3_HTML.jpg](img/483996_1_En_8_Fig3_HTML.jpg)

图 8-3

`readelf` 文件头

`readelf` 对于探索二进制可执行文件非常方便。图 8-4 展示了一些更多的示例。

![../images/483996_1_En_8_Chapter/483996_1_En_8_Fig4_HTML.jpg](img/483996_1_En_8_Fig4_HTML.jpg)

图 8-4

`readelf` 符号

通过 `grep`，我们指定查找所有包含单词 `main` 的行。这里你可以看到 main 函数起始于 `0x4004a0`，正如我们在 `GDB` 中看到的那样。在下面的示例中，我们在符号表中查找标签 `start` 的每一次出现。我们看到 `section .data`、`section .bss` 的起始地址，以及程序本身的起始地址。见图 8-5。

![../images/483996_1_En_8_Chapter/483996_1_En_8_Fig5_HTML.jpg](img/483996_1_En_8_Fig5_HTML.jpg)

图 8-5

`readelf` 符号

让我们看看内存中有什么，使用如下所示的指令：

```
readelf --symbols ./memory |tail +10|sort -k 2 -r
```

`tail` 指令会忽略一些当前我们不感兴趣的行。我们按第二列（内存地址）降序排序。如你所见，具备一些 Linux 命令的基础知识会派上用场！

程序的起始地址位于某个低地址处，而 `main` 的起始地址是 `0x004004a0`。查找 `section .data` 的起始地址（`0x00601018`），其中包含其所有变量的地址；以及 `section .bss` 的起始地址（`0x00601051`），其中包含为其变量预留的地址。



让我们总结一下发现：在本章开头，我们发现栈位于高内存区域（参见 `rsp`）。通过 `readelf`，我们发现可执行代码位于内存的低地址端。可执行代码之上是 `section .data`，再往上是 `section .bss`。高内存区域中的栈可以增长；它向下朝 `section .bss` 方向增长。栈与其他段之间的可用空闲内存称为*堆*。

`section .bss` 中的内存在运行时分配；你可以轻松验证这一点。记录下可执行文件的大小，然后修改，例如，将：

```
qvar       resq      3
```

修改为：

```
qvar      resq      30000
```

重新构建程序，再查看可执行文件的大小。大小将保持不变，也就是说在汇编/链接时并未预留额外内存。见图 8-6。

![../images/483996_1_En_8_Chapter/483996_1_En_8_Fig6_HTML.jpg](img/483996_1_En_8_Fig6_HTML.jpg)

图 8-6

`readelf --symbols ./memory |tail +10|sort -k 2 -r` 的输出

总结一下，图 8-7 展示了可执行文件加载时的内存布局。

![../images/483996_1_En_8_Chapter/483996_1_En_8_Fig7_HTML.jpg](img/483996_1_En_8_Fig7_HTML.jpg)

图 8-7

内存映射

了解内存结构为什么重要？重要的是要知道栈是向下增长的。在本章后续内容中利用栈时，你将需要这一知识。此外，如果你从事取证或恶意软件调查工作，能够分析内存也是一项基本技能。我们这里只涉及了一些基础知识；如果想了解更多，请参考之前提到的资料。

## 本章小结

在本章中，你学习了以下内容：

- 进程内存的结构
- 如何避免无意中覆写内存
- 如何使用 `readelf` 分析二进制代码

