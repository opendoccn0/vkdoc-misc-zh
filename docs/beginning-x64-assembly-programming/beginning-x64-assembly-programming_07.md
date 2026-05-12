# 4. 下一个程序：活力满满！

既然你已经牢固掌握了 `GDB`，并且知道了汇编程序的结构，那么让我们增加一些复杂性。在本章中，我们将展示如何获取字符串变量的长度。我们将展示如何使用 `printf` 打印整数和浮点数值。我们还将扩展你对 `GDB` 命令的了解。

列表 <4-1> 包含了我们将用来演示如何查找字符串长度以及数值如何在内存中存储的示例代码。

```
;alive.asm
section .data
msg1   db    "Hello, World!",10,0       ; string with NL and 0
msg1Len      equ    $-msg1-1     ; measure the length, minus the 0
msg2   db    "Alive and Kicking!",10,0  ; string with NL and 0
msg2Len      equ    $-msg2-1     ; measure the length, minus the 0
radius dq    357                 ; no string, not displayable?
pi     dq    3.14                ; no string, not displayable?
section .bss
section .text
global main
main:
push           rbp            ; function prologue
mov            rbp,rsp        ; function prologue
mov            rax, 1         ; 1 = write
mov            rdi, 1         ; 1 = to stdout
mov            rsi, msg1      ; string to display
mov            rdx, msg1Len   ; length of the string
syscall                       ; display the string
mov            rax, 1         ; 1 = write
mov            rdi, 1         ; 1 = to stdout
mov            rsi, msg2      ; string to display
mov            rdx, msg2Len   ; length of the string
syscall                       ; display the string
mov            rsp,rbp        ; function epilogue
pop            rbp            ; function epilogue
mov            rax, 60        ; 60 = exit
mov            rdi, 0         ; 0 = success exit code
syscall                       ; quit
Listing 4-1
alive.asm
```

在你喜欢的编辑器中输入这个程序，并将其保存为 `alive.asm`。创建包含列表 <4-2> 中内容的 `makefile`。

```
#makefile for alive.asm
alive: alive.o
gcc -o alive alive.o -no-pie
alive.o: alive.asm
nasm -f elf64 -g -F dwarf alive.asm -l alive.lst
Listing 4-2
makefile for alive.asm
```

保存此文件并退出编辑器。

在命令提示符下，输入 `make` 来汇编和构建程序，然后在命令提示符下输入 `./alive` 来运行程序。如果你看到图 <4-1> 中所示的输出显示在提示符下，那么一切按计划进行；否则，你犯了某种打字错误或其他错误。祝你调试愉快！

![../images/483996_1_En_4_Chapter/483996_1_En_4_Fig1_HTML.jpg](img/483996_1_En_4_Fig1_HTML.jpg)

图 4-1  
alive.asm 的输出



## Alive 程序分析

在我们的第一个程序 `hello.asm` 中，为了显示 `msg`，我们将其长度（13 个字符）放入了 `rdx`。在 `alive.asm` 中，我们使用了一个巧妙的功能来计算变量的长度，如下所示：

```
msg1Len equ $-msg1-1
```

`$-msg1-1` 部分的含义是：取当前内存位置（`$`）减去 `msg1` 的内存位置。计算结果就是 `msg1` 的长度。该长度再 `-1`（减去字符串终止的空字符）后，被存储在常量 `msg1Len` 中。

请注意代码中使用了*函数序言*和*函数尾声*。正如上一章所指出的，为了使 `GDB` 能正常运行，这些内容是必需的。序言和尾声的代码将在后面的章节中解释。

现在，让我们用 `GDB` 来深入挖掘一下内存！输入以下命令：

```
gdb alive
```

然后在 (`gdb`) 提示符下，输入：

```
disassemble main
```

图 4-2 显示了输出结果。

![../images/483996_1_En_4_Chapter/483996_1_En_4_Fig2_HTML.jpg](img/483996_1_En_4_Fig2_HTML.jpg)

图 4-2

alive 反汇编结果

因此，在我们的计算机上，变量 `msg1` 似乎位于内存地址 `0x601030`；你可以通过以下命令进行验证：

```
x/s 0x601030
```

图 4-3 显示了输出结果。

![../images/483996_1_En_4_Chapter/483996_1_En_4_Fig3_HTML.jpg](img/483996_1_En_4_Fig3_HTML.jpg)

图 4-3

msg1 的内存地址

`\n` 代表“换行”。另一种在 `GDB` 中验证变量的方法是：

```
x/s &msg1
```

图 4-4 显示了输出结果。

![../images/483996_1_En_4_Chapter/483996_1_En_4_Fig4_HTML.jpg](img/483996_1_En_4_Fig4_HTML.jpg)

图 4-4

msg1 的内存地址

数值呢？

```
x/dw      &radius
x/xw      &radius
```

图 4-5 显示了输出结果。

![../images/483996_1_En_4_Chapter/483996_1_En_4_Fig5_HTML.jpg](img/483996_1_En_4_Fig5_HTML.jpg)

图 4-5

数值

因此，你得到了存储在内存地址 `radius` 处的十进制和十六进制值。

对于浮点变量，使用以下命令：

```
x/fg &pi
x/fx &pi
```

图 4-6 显示了输出结果。

![../images/483996_1_En_4_Chapter/483996_1_En_4_Fig6_HTML.jpg](img/483996_1_En_4_Fig6_HTML.jpg)

图 4-6

浮点数值

（注意到浮点误差了吗？）

这里有一个你应该注意的微妙之处。为了演示，打开生成的 `alive.lst` 文件。参见图 4-7。

![../images/483996_1_En_4_Chapter/483996_1_En_4_Fig7_HTML.jpg](img/483996_1_En_4_Fig7_HTML.jpg)

图 4-7

alive.lst

查看第 10 行和第 11 行，在左侧你可以找到 `radius` 和 `pi` 的十六进制表示。你会发现，本该是 `0165` 的地方显示的是 `6501`，本该是 `40091EB851EB851F` 的地方显示的是 `1F85EB51B81E0940`。所以，**字节**（1 个字节是两个十六进制数）的顺序是颠倒的！

这种特性被称为*字节序*。大端格式按照我们习惯的方式存储数字，即*最*高有效位在左边。小端格式则将*最*低有效位放在左边。Intel 处理器使用小端格式，这在查看十六进制代码时可能会非常令人困惑。

为什么它们有如此奇怪的名字，比如大端和小端呢？

1726 年，乔纳森·斯威夫特写了一部著名的小说《格列佛游记》。小说中出现了两个虚构的岛屿，利立浦特和布莱夫斯库。利立浦特的居民与布莱夫斯库的居民正在为如何敲碎鸡蛋而开战：是从较小的一端敲，还是从较大的一端敲。利立浦特人是小端派，偏爱从鸡蛋较小的一端敲碎。布莱夫斯库人是大端派。现在你明白了，现代计算机技术有着根植于遥远过去的传统！

花些时间单步执行该程序（`break main`, `run`, `next`, `next`, `next`...）。你会看到 `GDB` 会跳过函数序言。编辑源代码，删除函数序言和尾声，然后重新 `make` 程序。再次使用 `GDB` 单步执行。在我们的案例中，`GDB` 拒绝单步执行，而是完整地运行了程序。当使用基于 NASM 的另一个汇编器 YASM 进行汇编时，我们可以安全地省略序言和尾声代码，并用 `GDB` 逐步执行代码。有时，进行实验、摆弄和 Google 搜索是必要的！



### 打印

我们的活动程序输出了这两个字符串：

```
Hello, World!
Alive and Kicking!
```

但是，还有另外两个变量没有被定义为字符串：`radius` 和 `pi`。打印这些变量比打印字符串稍微复杂一些。要像处理 `msg1` 和 `msg2` 那样打印这些变量，我们需要将 `radius` 和 `pi` 的值转换为字符串。虽然完全可以在程序中添加代码进行这种转换，但这样做会使我们目前的小程序变得过于复杂，所以我们要稍微取个巧。我们将借用 C 语言中的常用函数 `printf`，并将其包含到我们的程序中。如果这让您感到不安，请耐心等待。当您成为更高级的汇编程序员时，就可以编写自己的数字转换/打印函数了。或者您可能会认为编写自己的 `printf` 函数太浪费时间了……

为了在汇编中引入 `printf`，我们将从一个简单的程序开始。修改第一个程序 `hello.asm`，如代码清单 4-3 所示。

```
; hello4.asm
extern      printf     ; 声明该函数为外部函数
section .data
msg    db   "Hello, World!",0
fmtstr db   "This is our string: %s",10,0 ; 打印格式
section .bss
section .text
global main
main:
push  rbp
mov   rbp,rsp
mov   rdi, fmtstr      ; printf 的第一个参数
mov   rsi, msg         ; printf 的第二个参数
mov   rax, 0           ; 未涉及 xmm 寄存器
call  printf           ; 调用函数
mov   rsp,rbp
pop   rbp
mov   rax, 60          ; 60 = exit
mov   rdi, 0           ; 0 = 成功退出码
syscall                ; 退出
代码清单 4-3
hello4.asm
```

因此，我们首先告诉汇编器（以及链接器）我们将要使用一个名为 `printf` 的外部函数。我们创建了一个字符串，用于格式化 `printf` 将如何显示 `msg`。格式字符串的语法与 C 语言中的语法类似；如果您有 C 语言经验，您肯定会认识这种格式字符串。`%s` 是待打印字符串的占位符。

不要忘记函数的序言和尾声。将 `msg` 的地址移入 `rsi`，并将 `fmtstr` 的地址移入 `rdi`。清除 `rax`，这在此处意味着 `xmm` 寄存器中没有需要打印的浮点数。浮点数和 `xmm` 寄存器将在后面的第 11 章中解释。

代码清单 4-4 显示了 `makefile`。

```
#hello4.asm 的 makefile
hello4: hello4.o
gcc -o hello4 hello4.o -no-pie
hello4.o: hello4.asm
nasm -f elf64 -g -F dwarf hello4.asm -l hello4.lst
代码清单 4-4
hello4.asm 的 makefile
```

确保在 `makefile` 中添加了 `-no-pie` 标志；否则，使用 `printf` 会导致错误。回想一下第 1 章，当前的 `gcc` 编译器会生成位置无关可执行代码（pie），以使其更安全，免受黑客攻击。其中一个后果就是我们不能简单地再使用外部函数了。为了避免这种复杂性，我们使用了 `-no-pie` 标志。

构建并运行该程序。在谷歌上搜索 C 语言的 `printf` 函数，以了解可能的格式。如您所见，使用 `printf` 我们可以灵活地格式化输出，例如打印整数、浮点值、字符串、十六进制数据等。`printf` 函数要求字符串必须以 `0`（`NULL`）结尾。如果您省略了 `0`，`printf` 将一直显示内容，直到找到 `0` 为止。在汇编中，字符串以 `0` 结尾并非必须，但对于 `printf`、`GDB` 以及某些 SIMD 指令（SIMD 将在第 26 章中介绍）来说是必需的。

图 4-8 显示了输出结果。

![../images/483996_1_En_4_Chapter/483996_1_En_4_Fig8_HTML.jpg](img/483996_1_En_4_Fig8_HTML.jpg)

图 4-8

alive.lst

回到我们的活动程序！现在有了 `printf`，我们可以打印变量 `radius` 和 `pi` 了。代码清单 4-5 显示了源代码。现在您知道该怎么做了：创建源代码，复制或创建/修改一个 `makefile`，然后就可以了。

```
; alive2.asm
section .data
msg1        db    "Hello, World!",0
msg2        db    "Alive and Kicking!",0
radius      dd    357
pi          dq    3.14
fmtstr      db    "%s",10,0 ; 用于打印字符串的格式
fmtflt      db    "%lf",10,0 ; 用于浮点数的格式
fmtint      db    "%d",10,0 ; 用于整数的格式
section .bss
section .text
extern     printf
global main
main:
push   rbp
mov    rbp,rsp
; 打印 msg1
mov    rax, 0            ; 无浮点数
mov    rdi, fmtstr
mov    rsi, msg1
call   printf
; 打印 msg2
mov    rax, 0            ; 无浮点数
mov    rdi, fmtstr
mov    rsi, msg2
call   printf
; 打印 radius
mov    rax, 0            ; 无浮点数
mov    rdi, fmtint
mov    rsi, [radius]
call   printf
; 打印 pi
mov    rax, 1            ; 使用 1 个 xmm 寄存器
movq   xmm0, [pi]
mov    rdi, fmtflt
call   printf
mov    rsp,rbp
pop    rbp
ret
代码清单 4-5
alive2.asm 的 makefile
```

我们添加了三个字符串用于格式化打印输出。将格式字符串放入 `rdi`，将 `rsi` 指向要打印的项目，将 `0` 放入 `rax` 以表示不涉及浮点数，然后调用 `printf`。要打印浮点数，需要使用指令 `movq` 将待显示的浮点值移入 `xmm0`。我们使用了一个 `xmm` 寄存器，因此将 `1` 放入 `rax`。在后面的章节中，我们将更多地讨论用于浮点运算的 `XMM` 寄存器和 SIMD 指令。

注意 `radius` 和 `pi` 周围的方括号 `[ ]`。

```
mov rsi, [radius]
```

这意味着：取 `radius` 地址处的内容并将其放入 `rsi`。`printf` 函数对于字符串需要一个内存地址，但对于数字，它期望的是一个值，而不是内存地址。请记住这一点。

我们程序的退出方式有些新意。我们没有使用下面这段熟悉的代码：

```
mov  rax, 60    ; 60 = exit
mov  rdi, 0     ; 0 = 成功退出码
syscall         ; 退出
```

而是使用了等效的代码：

```
ret
```

关于 `printf` 的一个警告：`printf` 接受一个格式字符串，该格式字符串可以有不同的形式，并且可以转换所打印值的性质（整数、双精度浮点数、单精度浮点数等）。有时这种转换是无意的，并且可能会令人困惑。如果您真的想知道程序中某个`寄存器`或变量（内存位置）的值，请使用调试器并检查该`寄存器`或内存位置。

图 4-9 显示了 `alive2` 程序的输出。

![../images/483996_1_En_4_Chapter/483996_1_En_4_Fig9_HTML.jpg](img/483996_1_En_4_Fig9_HTML.jpg)

图 4-9

alive2 输出

## 总结

在本章中，您了解了以下内容：

*   额外的 `GDB` 功能
*   函数序言和尾声
*   大端序与小端序
*   使用 C 库函数 `printf` 打印字符串、整数和浮点数

