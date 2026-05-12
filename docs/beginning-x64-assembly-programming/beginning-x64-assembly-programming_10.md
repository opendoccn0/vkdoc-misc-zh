# 7. 跳转与循环

你会同意，像 DDD 这样的可视化调试器非常有用，尤其是在研究大型程序时。在本章中，我们将介绍 SASM（**S**imple **ASM** 的缩写）。它是一个开源、跨平台的集成开发环境（IDE）。它具备语法高亮和图形化调试功能。对于汇编语言程序员来说，这是一个极好的工具！

## 安装 SimpleASM

前往 [`https://dman95.github.io/SASM/english.html`](https://dman95.github.io/SASM/english.html)，选择适合你操作系统的版本并进行安装。对于 Ubuntu 18.04，进入 `xUbuntu_18.04/amd64/` 目录，下载并使用以下命令安装 `sasm_3.10.1_amd64.deb` 软件包：

```
sudo dpkg -i sasm_3.10.1_amd64.deb
```

如果你收到关于依赖问题的错误信息，请安装缺失的软件包并重新尝试安装 SASM。你也可以尝试以下命令：

```
sudo apt --fix-broken install
```

这通常会自动安装所有必需的缺失软件包。

## 使用 SASM

在命令行界面输入 `sasm` 启动 SASM，然后选择你的语言。SASM 启动后，如果你在命令行界面上看到类似 `Failed to load module "canberra-gtk-module"` 的错误，请安装以下软件包：

```
sudo apt install libcanberra-gtk*
```

将会安装一系列文件，之后你就不会再看到这个错误了。

在 SASM 中，进入设置对话框，如图 7-1 所示。在“通用”选项卡上，为“调试时显示所有寄存器”选择“是”。

图 7-1 SASM 设置对话框，通用选项卡

在“构建”选项卡上，按照图 7-2 所示修改设置。

图 7-2 SASM 设置对话框，构建选项卡

这里要非常小心，因为设置必须与图中所示完全一致；多一个空格，即便隐藏在行尾，SASM 也不会按照你的期望运行。准备就绪后，点击“确定”按钮并重启 SASM。

当你用 SASM 开始一个新项目时，你会发现在编辑器窗口中已经有一些默认代码。我们不会使用这些代码，所以你可以将其删除。在命令行界面输入以下内容：

```
sasm jump.asm
```

如果 `jump.asm` 不存在，SASM 会启动一个新的编辑器窗口；只需删除默认代码即可。如果该文件存在，它将会在编辑器窗口中打开。

代码清单 7-1 展示了 `jump.asm` 的代码。

```
; jump.asm
extern printf
section .data
number1    dq    42
number2    dq    41
fmt1  db   "NUMBER1 > = NUMBER2",10,0
fmt2  db   "NUMBER1 < NUMBER2",10,0
section .bss
section .text
global     main
main:
push  rbp
mov   rbp,rsp
mov   rax, [number1]   ; move the numbers into registers
mov   rbx, [number2]
cmp   rax,rbx    ; compare rax and rbx
jge   greater    ; rax greater or equal go to greater:
mov   rdi,fmt2         ; rax is smaller, continue here
mov   rax,0            ; no xmm involved
call  printf     ; display fmt2
jmp   exit       ; jump to label exit:
greater:
mov   rdi,fmt1   ; rax is greater
mov   rax,0      ; no xmm involved
call  printf     ; display fmt1
exit:
mov   rsp,rbp
pop   rbp
ret
代码清单 7-1
jump.asm
```

将代码复制到 SASM 的编辑器窗口中；默认情况下，SASM 会启用语法高亮。输入完成后，点击顶部绿色的三角形图标，该图标表示“运行”。如果一切顺利，你将在输出区域看到你的输出结果，如图 7-3 所示。

图 7-3 SASM 输出

当你在 SASM 中保存文件时，源代码将被保存。如果你想保存可执行文件，需要在“文件”菜单中选择“保存为 .exe”。

要开始调试，请点击 `main:` 标签左侧的编号行边距。这将在 `main:` 标签和它的行号之间放置一个红色圆圈。这是一个断点。然后点击顶部带有虫子图案的绿色三角形。在顶部菜单中，选择“调试”，然后选择“显示寄存器”和“显示内存”。你的屏幕上会出现多个额外的窗口：寄存器、内存以及一个 GDB 命令行小部件。

使用步进图标，你现在可以逐步执行代码，并观察寄存器值的变化。要研究变量如何变化，右键点击 `section .data` 中的变量声明并选择“监视”。该变量将被添加到内存窗口中，并且 SASM 会尝试猜测其类型。如果 SASM 显示的值不符合预期，请手动将类型更改为正确的格式。使用 SASM 进行调试时，会添加下面这行代码以确保正确调试：

```
mov rbp, rsp; for correct debugging
```



这一行可能会混淆其他调试器（如`GDB`），因此请确保在脱离 CLI 单独运行`GDB`之前，将其从代码中移除。

在 SASM 的菜单“设置 ➤ 通用”中，务必为“调试时显示所有寄存器”选择“是”。在 SASM 中进行调试时，请向下滚动寄存器窗口。在底部，您将看到 16 个`ymm`寄存器，每个寄存器都有两个括号内的值。第一个值是对应的`xmm`寄存器。我们将在讨论 SIMD 时更详细地解释这些寄存器。

顺便说一下，图 7-4 展示了像之前一样构建并运行程序后在屏幕上输出的结果。

![../images/483996_1_En_7_Chapter/483996_1_En_7_Fig4_HTML.jpg](img/483996_1_En_7_Fig4_HTML.jpg)

图 7-4 `jump.asm`的输出

在程序中，我们使用了一条比较指令`cmp`和两条跳转指令`jge`、`jmp`。`cmp`指令是一种*条件指令*。这里`cmp`比较两个操作数，本例中为两个寄存器。两个操作数之一也可以是内存操作数，第二个操作数可以是立即数。无论如何，两个操作数的大小必须相同（字节、字等）。`cmp`指令会根据若干条件设置或清除标志寄存器中的标志位。

标志位是位于`rflags`寄存器中的比特位，它们可以根据若干条件被设置为 1 或清除为 0。对我们来说，重要的标志有零标志（`ZF`）、溢出标志（`OF`）和符号标志（`SF`）。您可以使用调试器来查看这些标志及其他标志。使用 SASM，您可以轻松看到所有寄存器（包括 SASM 中称为`eflags`的标志寄存器）的状态。`cmp`操作数的不同值会导致设置或清除不同的标志位。您可以尝试修改这些值，观察标志位的变化。

如果您想使用这些标志，必须在`cmp`指令之后立即对其进行求值。如果在求值`rflags`之前执行了其他指令，标志位的值可能已被改变。在程序中，我们使用`jge`对标志位进行求值，其含义是“如果大于或等于则跳转”。如果条件满足，执行将跳转到`jge`指令后指定的标签处。如果条件不满足，则继续执行`jge`指令之后的指令。表 7-1 列出了一些常见的条件，您可以在英特尔手册中找到更详细的资料。

表 7-1 跳转指令与标志位

| 指令 | 标志位 | 含义 | 用途 |
| --- | --- | --- | --- |
| `je` | `ZF=1` | 若相等则跳转 | 有符号，无符号 |
| `jne` | `ZF=0` | 若不相等则跳转 | 有符号，无符号 |
| `jg` | `((SF XOR OF) OR ZF) = 0` | 若大于则跳转 | 有符号 |
| `jge` | `(SF XOR OF) = 0` | 若大于或等于则跳转 | 有符号 |
| `jl` | `(SF XOR OF) = 1` | 若小于则跳转 | 有符号 |
| `jle` | `((SF XOR OF) OR ZF) = 1` | 若小于或等于则跳转 | 有符号 |
| `ja` | `(CF OR ZF) = 0` | 若高于则跳转 | 无符号 |
| `jae` | `CF=0` | 若高于或等于则跳转 | 无符号 |
| `jb` | `CF=1` | 若低于则跳转 | 无符号 |
| `jbe` | `(CF OR ZF) = 1` | 若低于或等于则跳转 | 无符号 |

在程序中，我们还有一条无条件跳转指令`jmp`。如果程序执行到这条指令，无论标志位或条件如何，程序都会跳转到`jmp`之后指定的标签处。

一种更复杂的跳转形式是*循环*，即重复执行一组指令，直到满足（或不满足）某个条件为止。清单 7-2 展示了一个示例。

```
; jumploop.asm
extern printf
section .data
number      dq    5
fmt         db    "The sum from 0 to %ld is %ld",10,0
section .bss
section .text
global main
main:
push  rbp
mov   rbp, rsp
mov   rbx,0            ; 计数器
mov   rax,0            ; 和将存放在 rax 中
jloop:
add   rax, rbx
inc   rbx
cmp   rbx,[number]     ; 是否已达到 number 的值？
jle   jloop            ; 尚未达到，继续循环
; 已达到，在此继续执行
mov   rdi,fmt          ; 准备显示
mov   rsi, [number]
mov   rdx,rax
mov   rax,0
call  printf
mov   rsp,rbp
pop   rbp
ret
```

清单 7-2 `jumploop.asm`

该程序对从 0 到`number`值的所有数求和。我们使用`rbx`作为计数器，使用`rax`来累加和。我们创建了一个循环，即`jloop:`和`jle jloop`之间的代码。在循环中，我们将`rbx`的值加到`rax`上，将`rbx`增加 1，然后比较是否到达了终点（`number`）。如果`rbx`中的值小于或等于`number`，我们重新开始循环；否则，我们继续执行循环之后的指令，并准备打印结果。我们使用了一条算术指令`inc`来增加`rbx`。我们将在后续章节讨论算术指令。

清单 7-3 展示了编写循环的另一种方式。

```
; betterloop
extern printf
section .data
number      dq    5
fmt         db    "The sum from 0 to %ld is %ld",10,0
section .bss
section .text
global main
main:
push  rbp
mov   rbp,rsp
mov   rcx,[number]    ; 用 number 初始化 rcx
mov   rax, 0
bloop:
add   rax,rcx         ; 将 rcx 加到和中
loop  bloop           ; 循环，每次将 rcx 减 1
; 直到 rcx = 0
mov   rdi,fmt         ; rcx = 0, 在此继续执行
mov   rsi, [number]   ; 要显示的和
mov   rdx, rax
mov   rax,0           ; 无浮点操作
call  printf          ; 显示
mov   rsp,rbp
pop   rbp
ret
```

清单 7-3 `betterloop.asm`

这里您可以看到有一条特殊的`loop`指令，它使用`rcx`作为递减的循环计数器。每经过一次循环，`rcx`自动减 1，只要`rcx`不等于`0`，循环就会再次执行。这样需要输入的代码更少。

一个有趣的实验是将`number`的值设置为`1000000000`（1 后面跟九个零），然后重新构建并运行前两个程序。您可以使用 Linux 的`time`命令来计时，如下所示：

```
time ./jumploop
time ./betterloop
```

请注意，`betterloop`比`jumploop`慢（见图 7-5）！使用`loop`指令虽然方便，但在执行性能方面是有代价的。我们使用了 Linux 的`time`指令来测量性能；稍后我们将介绍更合适的方法来研究和调优程序代码。

![../images/483996_1_En_7_Chapter/483996_1_En_7_Fig5_HTML.png](img/483996_1_En_7_Fig5_HTML.png)

图 7-5 循环与跳转对比

您可能会好奇，既然有 SASM 这样的工具，我们为什么还要费心使用 DDD。这是因为，稍后您会看到，在 SASM 中无法检查堆栈，但使用 DDD 可以。我们稍后会再回到 DDD 的话题。

## 本章小结

在本章中，您学习了以下内容：

- 如何使用 SASM
- 如何使用跳转指令
- 如何使用`cmp`指令
- 如何使用`loop`指令
- 如何求值标志位

