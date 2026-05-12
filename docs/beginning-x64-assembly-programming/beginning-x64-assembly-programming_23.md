# 21. 命令行

有时你想在命令行启动一个程序，并使用该程序将要用到的参数。这在开发你自己的命令行工具时非常有用。系统管理员一直使用 CLI 工具，因为通常来说，对于熟练的用户，CLI 工具工作得更快。

## 访问命令行参数

在清单 21-1 的示例程序中，我们展示了如何在汇编程序中访问命令行参数。我们保持简单；只是找到参数并打印它们。

```
;cmdline.asm
extern printf
section .data
msg   db      "命令及参数：",10,0
fmt   db      "%s",10,0
section .bss
section .text
global main
main:
push rbp
mov  rbp,rsp
mov   r12, rdi     ; 参数个数
mov   r13, rsi     ; 参数数组的地址
;打印标题
mov   rdi, msg
call  printf
mov   r14, 0
;打印命令及参数
.ploop:               ; 遍历数组并打印
mov   rdi, fmt
mov   rsi, qword [r13+r14*8]
call  printf
inc   r14
cmp   r14, r12   ; 是否已达到参数个数？
jl    .ploop
leave
ret
清单 21-1
cmdline.asm
```

执行此程序时，参数的数量（包括程序名本身）存储在 `rdi` 中。寄存器 `rsi` 包含内存中一个数组的***地址***，该数组包含命令行参数的***地址***，其中第一个参数是程序本身。使用 `rdi` 和 `rsi` 符合调用约定。请记住，我们是在 Linux 上工作并使用 System V AMD64 ABI 调用约定；在其他平台上，例如 Windows，会使用其他调用约定。我们复制这些信息，因为 `rdi` 和 `rsi` 稍后会被 `printf` 使用。

代码遍历参数数组，直到达到参数的总数。在循环 `.ploop` 中，`r13` 指向参数数组。寄存器 `r14` 用作参数计数器。在每个循环中，计算下一个参数的地址并存储在 `rsi` 中。`qword [r13+r14*8]` 中的 8 指的是所指向地址的长度：8 字节 × 8 位 = 64 位地址。寄存器 `r14` 在每个循环中与包含参数数量的 `r12` 进行比较。

图 21-1 显示了带有一些随机参数的输出。

![../images/483996_1_En_21_Chapter/483996_1_En_21_Fig1_HTML.jpg](img/483996_1_En_21_Fig1_HTML.jpg)

**图 21-1** cmdln.asm 输出



## 调试命令行参数

目前，`SASM` 无法用于调试带有命令行参数的程序；你必须使用 `GDB`。以下是其中一种方法：

```
gdb --args ./cmdline arg1 arg2 abc 5
break main
run
info registers rdi rsi rsp
```

你可以通过之前的指令验证，`rdi` 包含参数数量（包括命令本身），而 `rsi` 指向一个位于高内存的地址，甚至比栈还要高，正如第 8 章（见图 8-7）所暗示的那样。图 21-2 展示了 `GDB` 的输出。

![../images/483996_1_En_21_Chapter/483996_1_En_21_Fig2_HTML.jpg](img/483996_1_En_21_Fig2_HTML.jpg)

图 21-2

`gdb` 命令行输出

在图 21-2 中，包含参数地址的数组起始于 `0x7fffffffde58`。让我们进一步深入探究实际的参数。可以通过以下命令找到第一个参数的地址：

```
x/1xg 0x7fffffffde58
```

这里我们请求以十六进制格式，显示地址 `0x7fffffffde58` 处的一个巨字（8 字节）。图 21-3 展示了答案。

![../images/483996_1_En_21_Chapter/483996_1_En_21_Fig3_HTML.jpg](img/483996_1_En_21_Fig3_HTML.jpg)

图 21-3

`GDB` 第一个参数的地址

现在让我们看看该地址处存放的是什么（图 21-4）。

![../images/483996_1_En_21_Chapter/483996_1_En_21_Fig4_HTML.jpg](img/483996_1_En_21_Fig4_HTML.jpg)

图 21-4

`GDB`，第一个参数

```
x/s 0x7fffffffe204
```

这确实是我们的第一个参数，即命令本身。要找到第二个参数，将 `0x7fffffffde58` 增加 8 字节变为 `0x7fffffffde60`，找到第二个参数的地址，以此类推。图 21-5 展示了结果。

![../images/483996_1_En_21_Chapter/483996_1_En_21_Fig5_HTML.jpg](img/483996_1_En_21_Fig5_HTML.jpg)

图 21-5

`GDB`，第二个参数

这就是你调试和验证命令行参数的方法。

## 本章小结

在本章中，你学习了以下内容：

*   如何访问命令行参数
*   如何使用寄存器处理命令行参数
*   如何使用命令行参数进行调试

