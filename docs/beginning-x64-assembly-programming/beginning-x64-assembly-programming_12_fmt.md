# 9. 整数算术运算

在本章中，你将看到许多针对整数的算术指令。浮点算术运算将在后面的章节中介绍。现在是个好时机，可以快速回顾一下第 2 章关于二进制数的内容。

## 从整数算术运算开始

清单 9-1 展示了我们将要分析的示例代码。

```assembly
; icalc.asm
extern printf
section .data
number1    dq    128   ; 用于展示算术运算的数字
number2    dq    19    
neg_num    dq    -12   ; 用于展示符号扩展
fmt        db    "The numbers are %ld and %ld",10,0
fmtint     db    "%s %ld",10,0
sumi  db   "The sum is",0
difi  db   "The difference is",0
inci  db   "Number 1 Incremented:",0
deci  db   "Number 1 Decremented:",0
sali  db   "Number 1 Shift left 2 (x4):",0
sari  db   "Number 1 Shift right 2 (/4):",0
sariex db  "Number 1 Shift right 2 (/4) with "
db   "sign extension:",0
multi db   "The product is",0
divi  db   "The integer quotient is",0
remi  db   "The modulo is",0
section .bss
resulti  resq  1
modulo   resq  1
section .text
global main
main:
push  rbp
mov   rbp,rsp
; 显示数字
mov   rdi, fmt
mov   rsi, [number1]
mov   rdx, [number2]
mov   rax, 0
call printf
; 加法------------------------------------------------------------
mov   rax, [number1]
add   rax, [number2]            ; 将 number2 加到 rax
mov   [resulti], rax            ; 将和移入 result
; 显示结果
mov   rdi, fmtint
mov   rsi, sumi
mov   rdx, [resulti]
mov   rax, 0
call printf
; 减法------------------------------------------------------
mov   rax, [number1]
sub   rax, [number2]            ; 从 rax 中减去 number2
mov   [resulti], rax
; 显示结果
mov   rdi, fmtint
mov   rsi, difi
mov   rdx, [resulti]
mov   rax, 0
call printf
; 自增------------------------------------------------------
mov   rax, [number1]
inc   rax               ; rax 自增 1
mov   [resulti], rax
; 显示结果
mov   rdi, fmtint
mov   rsi, inci
mov   rdx, [resulti]
mov   rax, 0
call printf
; 自减------------------------------------------------------
mov   rax, [number1]
dec   rax               ; rax 自减 1
mov [resulti], rax
; 显示结果
mov   rdi, fmtint
mov   rsi, deci
mov   rdx, [resulti]
mov   rax, 0
call printf
; 算术左移---------------------------------------------
mov   rax, [number1]
sal   rax, 2                  ; rax 乘以 4
mov   [resulti], rax
; 显示结果
mov   rdi, fmtint
mov   rsi, sali
mov   rdx, [resulti]
mov   rax, 0
call printf
; 算术右移--------------------------------------------
mov   rax, [number1]
sar   rax, 2                  ; rax 除以 4
mov   [resulti], rax
; 显示结果
mov   rdi, fmtint
mov   rsi, sari
mov   rdx, [resulti]
mov   rax, 0
call  printf
; 带符号扩展的算术右移 -----------------------
mov   rax, [neg_num]
sar   rax, 2                  ; rax 除以 4
mov   [resulti], rax
; 显示结果
mov   rdi, fmtint
mov   rsi, sariex
mov   rdx, [resulti]
mov   rax, 0
call  printf
; 乘法----------------------------------------------------------
mov         rax, [number1]
imul  qword [number2]         ; rax 乘以 number2
mov         [resulti], rax
; 显示结果
mov   rdi, fmtint
mov   rsi, multi
mov   rdx, [resulti]
mov   rax, 0
call  printf
; 除法------------------------------------------------------------
mov         rax, [number1]
mov     rdx, 0                ; idiv 前 rdx 必须置为 0
idiv  qword [number2]         ; rax 除以 number2，余数在 rdx 中
mov         [resulti], rax
mov     [modulo], rdx   ; rdx 存入 modulo
; 显示结果
mov rdi, fmtint
mov   rsi, divi
mov   rdx, [resulti]
mov   rax, 0
call  printf
mov   rdi, fmtint
mov   rsi, remi
mov   rdx, [modulo]
mov   rax, 0
call  printf
mov rsp,rbp
pop rbp
ret
清单 9-1
icalc.asm
```

图 9-1 展示了输出结果。

![../images/483996_1_En_9_Chapter/483996_1_En_9_Fig1_HTML.jpg](img/483996_1_En_9_Fig1_HTML.jpg)

图 9-1

整数算术运算

## 算术指令详解

可用的算术指令有很多；这里将展示其中一部分，其余指令与你即将学到的内容类似。在探讨算术指令前，请注意：当我们使用包含两个以上参数的 `printf` 时，需要额外一个寄存器：第一个参数放入 `rdi`，第二个放入 `rsi`，第三个放入 `rdx`。这就是 Linux 系统中 `printf` 要求我们传递参数的方式。关于这一点，在后续讲解调用约定时你会了解更多。

以下是一些算术指令：

* 第一条指令是 `add`，可用于有符号或无符号整数的加法运算。第二个操作数（源操作数）与第一个操作数（目标操作数）相加，结果存入第一个操作数（目标操作数）。目标操作数可以是寄存器或内存地址。源操作数可以是立即数、寄存器或内存地址。同一条指令中，源操作数和目标操作数不能同时为内存地址。当结果之和超出目标操作数所能容纳的范围时，对于有符号整数，`CF` 标志位会被置位；对于无符号整数，则 `OF` 标志位会被置位。当结果为 0 时，`ZF` 标志位置 1；结果为负数时，`SF` 标志位被置位。

* 使用 `sub` 进行减法运算，其操作方式与 `add` 指令类似。

* 如需将寄存器或内存位置中的值加 1，可使用 `inc` 指令。同理，`dec` 指令可将寄存器或内存位置中的值减 1。

* 算术移位指令是一类特殊指令。左移指令 `sal` 实际上是乘法操作：若左移一位，相当于乘以 2。每位数向左移动一位，右侧补 0。以二进制数 1 为例，左移一位得到二进制数 10，即十进制中的 2；再左移一位，得到二进制数 100，即十进制中的 4。若左移两位，则相当于乘以 4。那么如果希望乘以 6 呢？你需要先左移两位，然后加上原数的两倍（按此顺序执行）。

* 右移指令 `sar` 与左移类似，但表示除以 2。每位数向右移动一位，左侧补一位。这里存在一个复杂情况：如果原值为负数，最左侧位应为 1；若移位指令在左侧补 0，则数值会变为正数，导致结果错误。因此，对于负值，`sar` 会在左侧补 1；对于正值，则在左侧补 0。这被称为`符号扩展`。顺便提一句，快速判断十六进制数是否为负数的方法是查看第 7 字节（最左侧字节，从字节 0 开始计数，字节 0 为最右侧字节）。如果第 7 字节以 8、9、A、B、C、D、E 或 F 开头，则该数为负数。但需要考虑到全部 8 个字节。例如，`0xd12` 仍然是正数，因为最左侧（未显示）的字节是 0。

* 还有非算术移位指令；这些将在第 16 章中讨论。

* 接下来我们讨论整数乘法。对于无符号整数乘法，可使用 `mul`；有符号乘法则使用 `imul`。我们将使用 `imul`（有符号乘法），它提供了更大的灵活性：`imul` 可以接受一个、两个或三个操作数。在我们的示例中，我们使用一个操作数；`imul` 指令后的操作数与 `rax` 中的值相乘。你可能会认为乘积结果存储在 `rax` 中，但这并不完全正确。举例说明：当您将一个两位数与一个三位数相乘时，乘积可能有四或五位数字。当将一个 48 位数字与一个 30 位数字相乘时，将得到一个 77 位或 78 位的乘积，而该值无法放入一个 64 位寄存器中。为解决这个问题，`imul` 指令会将乘积的低 64 位存储在 `rax` 中，高 64 位存储在 `rdx` 中。这非常具有欺骗性！

让我们稍作实验：回到 SASM 中的源代码。将 `number1` 修改为 `12345678901234567`，将 `number2` 修改为 `100`。乘积恰好能放入 `rax`；您可以在 SASM 调试模式下验证这一点。在 `imul` 指令前设置一个断点。重新启动调试模式并单步执行程序。执行 `imul` 指令后，您可以在 `rax` 中看到乘积为 `1234567890123456700`。现在将 `number2` 修改为 `10000`。重新启动调试。查看执行 `imul` 后的 `rax`。您会发现乘积是一个很大的负数！这是因为 `rax` 中的最高有效位为 1，SASM 据此判断该数为负数。同时，`printf` 也认为 `rax` 包含一个负数，因为 `rax` 的最左侧位置包含一个 1 位，因此被假定为负数。所以，使用 `printf` 时务必小心！

我们将进一步深入探讨：一旦执行 `imul` 指令，`rax` 中的内容为 `0xb14e9f812f364970`。其二进制表示为 `101100010100111010011111100000010010111100110110010010010`，最高位为 1，因此为负数。

而 `rdx` 中的内容为 `0x6`。其二进制表示为 `000000000000000000000000000000000000000000000000000000110`，最高位为 0，因此为正数。

实际乘积为 `0x6b14e9f812f364970`，可以通过按顺序组合 `rdx` 和 `rax`（即 `rdx:rax`）得到。若将此十六进制数转换为十进制，您将得到预期的乘积：`123456789012345670000`。见图 9-2。

在互联网上可以找到十六进制转十进制的转换工具；参见 [`https://www.rapidtables.com/convert/number/hex-to-decimal.html`](https://www.rapidtables.com/convert/number/hex-to-decimal.html)

![../images/483996_1_En_9_Chapter/483996_1_En_9_Fig2_HTML.jpg](img/483996_1_En_9_Fig2_HTML.jpg)

图 9-2 `rax` 和 `rdx` 的内容

* 接下来我们看整数除法指令 `idiv`。这实际上是乘法的逆运算（嗯，你预期会这样吧？）。将被除数（位于 `rdx:rax` 中）除以源操作数中的除数，并将整数结果存储在 `rax` 中。余数可在 `rdx` 中找到。这一点非常重要且容易被遗忘：每次使用 `idiv` 前，务必确保将 `rdx` 清零，否则得到的商可能会出错。

64 位整数乘法和除法存在一些细微之处，更多细节可参考 Intel 手册。此处仅提供整数算术的概述作为入门介绍。在 Intel 手册中，您不仅能找到关于这些指令的更多细节，还能发现大量其他可在特定场景下使用的算术指令。

## 本章小结

在本章中，您学习了以下内容：

* 如何进行整数算术运算。
* 如何进行算术左移和右移。
* 乘法运算使用 `rax` 和 `rdx` 存储乘积。
* 除法运算使用 `rax` 和 `rdx` 存储被除数。
* 使用 `printf` 打印值时需格外小心。