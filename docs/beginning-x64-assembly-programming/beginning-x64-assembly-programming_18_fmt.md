# 16. 位运算

我们在第 9 章关于整数运算的部分已经进行过位运算：算术移位 `sar` 和 `sal` 就是位运算，将位向右或向左移动。此外，上一章中用于栈对齐的 `and` 指令也是一种位运算。

## 基础知识

在以下示例程序中，我们构建了一个名为 `printb` 的自定义 C 函数，用于打印位字符串。为了方便，它将 64 位的字符串分成 8 个字节，每个字节 8 位。作为练习，在完成本章后，请查看 C 代码，你应该能够编写一个汇编程序来构建位字符串。

列表 16-1、列表 16-2 和列表 16-3 分别展示了位操作的汇编示例代码、C 语言 `printb` 程序以及 `makefile`。

```
## bits1 和 printb 的 makefile
bits1: bits1.o printb.o
gcc -g -o bits1 bits1.o printb.o -no-pie
bits1.o: bits1.asm
nasm -f elf64 -g -F dwarf bits1.asm -l bits1.lst
printb: printb.c
gcc -c printb.c
列表 16-3
bits1 和 printb 的 makefile
```

```
// printb.c
#include 
void printb(long long n){
long long s,c;
for (c = 63; c >= 0; c--)
{
s = n >> c;
// 每 8 位后添加一个空格
if ((c+1) % 8 == 0) printf(" ");
if (s & 1)
printf("1");
else
printf("0");
}
printf("\n");
}
列表 16-2
printb.c
```

```
; bits1.asm
extern printb
extern printf
section .data
msgn1 db    "数字 1",10,0
msgn2 db    "数字 2",10,0
msg1  db    "异或",10,0
msg2  db    "或",10,0
msg3  db    "与",10,0
msg4  db    "数字 1 的非",10,0
msg5  db    "数字 1 低字节左移 2 位",10,0
msg6  db    "数字 1 低字节右移 2 位",10,0
msg7  db    "数字 1 低字节算术左移 2 位",10,0
msg8  db    "数字 1 低字节算术右移 2 位",10,0
msg9  db    "数字 1 低字节循环左移 2 位",10,0
msg10 db    "数字 2 低字节循环左移 2 位",10,0
msg11 db    "数字 1 低字节循环右移 2 位",10,0
msg12 db    "数字 2 低字节循环右移 2 位",10,0
number1     dq    -72
number2     dq    1064
section .bss
section .text
global main
main:
push  rbp
mov   rbp,rsp
; 打印 number1
mov   rsi, msgn1
call  printmsg
mov   rdi, [number1]
call  printb
; 打印 number2
mov   rsi, msgn2
call  printmsg
mov   rdi, [number2]
call  printb
; 打印异或（exclusive OR）------------------------
mov   rsi, msg1
call  printmsg
; 异或并打印
mov   rax,[number1]
xor   rax,[number2]
mov   rdi, rax
call  printb
; 打印或 ---------------------------------------
mov   rsi, msg2
call  printmsg
; 或并打印
mov   rax,[number1]
or    rax,[number2]
mov   rdi, rax
call  printb
; 打印与  ---------------------------------------
mov   rsi, msg3
call  printmsg
; 与并打印
mov   rax,[number1]
and   rax,[number2]
mov   rdi, rax
call  printb
; 打印非  ---------------------------------------
mov   rsi, msg4
call  printmsg
; 非并打印
mov   rax,[number1]
not   rax
mov   rdi, rax
call  printb
; 打印 SHL (左移)----------------------------
mov   rsi, msg5
call  printmsg
; shl 并打印
mov   rax,[number1]
shl   al,2
mov   rdi, rax
call  printb
; 打印 SHR (右移)--------------------------
mov   rsi, msg6
call  printmsg
; shr 并打印
mov   rax,[number1]
shr   al,2
mov   rdi, rax
call  printb
; 打印 SAL (算术左移)----------------
mov   rsi, msg7
call  printmsg
; sal 并打印
mov   rax,[number1]
sal   al,2
mov   rdi, rax
call  printb
; 打印 SAR (算术右移)----------------
mov   rsi, msg8
call  printmsg
; sar 并打印
mov   rax,[number1]
sar   al,2
mov   rdi, rax
call  printb
; 打印 ROL (循环左移)---------------------------
mov   rsi, msg9
call  printmsg
; rol 并打印
mov   rax,[number1]
rol   al,2
mov   rdi, rax
call  printb
mov   rsi, msg10
call  printmsg
mov   rax,[number2]
rol   al,2
mov   rdi, rax
call  printb
; 打印 ROR (循环右移)---------------------------
mov   rsi, msg11
call  printmsg
; ror 并打印
mov   rax,[number1]
ror   al,2
mov   rdi, rax
call  printb
mov   rsi, msg12
call  printmsg
mov   rax,[number2]
ror   al,2
mov   rdi, rax
call  printb
leave
ret
;-----------------------------------------------------
printmsg:    ; 打印每个位操作的标题
section .data
.fmtstr            db      "%s",0
section .text
mov   rdi,.fmtstr
mov   rax,0
call  printf
ret
列表 16-1
bits1.asm
```

构建并运行该程序，然后研究输出。如果你使用的是 SASM，别忘了先编译 `printb.c` 文件，然后在链接选项中添加目标文件，正如第 14 章讨论外部函数时提到的那样。

这是一个相当长的程序。幸运的是，代码并不复杂。我们将展示不同位操作指令的工作原理。请使用图 16-1 所示的输出来指导你理解代码。

![../images/483996_1_En_16_Chapter/483996_1_En_16_Fig1_HTML.jpg](img/483996_1_En_16_Fig1_HTML.jpg)

图 16-1

bits1.asm 输出

首先注意 `number1`（-72）的二进制表示；最高有效位中的 1 表示这是一个负数。

指令 `xor`、`or`、`and` 和 `not` 非常简单；它们的工作原理如第 5 章所述。尝试不同的值来观察其工作方式。

对于 `shl`、`shr`、`sal` 和 `sar`，我们使用 `rax` 的低字节来说明发生了什么。使用 `shl` 时，位向左移动，零被添加到 `al` 的**右侧**；位向左移动，移出第 8 位左侧的位被简单丢弃。使用 `shr` 时，位向右移动，零被添加到 `al` 的**左侧**。所有位向右移动，移出最低有效位右侧的位被丢弃。当单步执行程序时，请留意标志寄存器，特别是符号寄存器和溢出寄存器。

算术左移 `sal` 与 `shl` 完全相同；它对值进行乘法运算。算术右移 `sar`（除法）与 `shr` 不同。这里我们使用了所谓的**符号扩展**。如果 `al` 中的最左边位是 1，则 `al` 包含一个负值。为了正确进行算术运算，在右移时，对于负值，会在左侧添加 1 而不是 0。这被称为**符号扩展**。

循环左移 `rol` 移除最左边的位，向左移动，然后将移除的位添加到右侧。循环右移 `ror` 的工作方式类似。

## 算术移位

让我们深入探讨一下算术移位。为什么左移和右移各有两种类型？在对负值进行算术运算时，移位指令可能会产生错误结果，因为需要考虑符号扩展。这就是为什么存在算术移位指令和逻辑移位指令。

研究清单 16-4 中的示例。

```
; bits2.asm
extern printf
section .data
msgn1 db    "数字 1 = %d",0
msgn2 db    "数字 2 = %d",0
msg1  db    "SHL 2 = 正确的乘以 4",0
msg2  db    "SHR 2 = 错误的除以 4",0
msg3  db    "SAL 2 = 正确的乘以 4",0
msg4  db    "SAR 2 = 正确的除以 4",0
msg5  db    "SHR 2 = 正确的除以 4",0
number1     dq    8
number2     dq    -8
result      dq    0
section .bss
section .text
global main
main:
push  rbp
mov   rbp,rsp
;SHL-------------------------------------------------
;正数
mov   rsi, msg1
call  printmsg         ;打印标题
mov   rsi, [number1]
call  printnbr         ;打印数字 1
mov   rax,[number1]
shl   rax,2      ;乘以 4 (逻辑)
mov   rsi, rax
call  printres
;负数
mov   rsi, msg1
call  printmsg         ;打印标题
mov   rsi, [number2]
call  printnbr         ;打印数字 2
mov   rax,[number2]
shl   rax,2      ;乘以 4 (逻辑)
mov   rsi, rax
call  printres
;SAL-------------------------------------------------
;正数
mov   rsi, msg3
call  printmsg         ;打印标题
mov   rsi, [number1]
call  printnbr         ;打印数字 1
mov   rax,[number1]
sal   rax,2      ;乘以 4 (算术)
mov   rsi, rax
call  printres
;负数
mov   rsi, msg3
call  printmsg         ;打印标题
mov   rsi, [number2]
call  printnbr         ;打印数字 2
mov   rax,[number2]
sal   rax,2      ;乘以 4 (算术)
mov   rsi, rax
call  printres
;SHR-------------------------------------------------
;正数
mov   rsi, msg5
call  printmsg         ;打印标题
mov   rsi, [number1]
call  printnbr         ;打印数字 1
mov   rax,[number1]
shr   rax,2      ;除以 4 (逻辑)
mov   rsi, rax
call  printres
;负数
mov   rsi, msg2
call  printmsg         ;打印标题
mov   rsi, [number2]
call  printnbr         ;打印数字 2
mov   rax,[number2]
shr   rax,2      ;除以 4 (逻辑)
mov   [result], rax
mov   rsi, rax
call  printres
;SAR-------------------------------------------------
;正数
mov   rsi, msg4
call  printmsg         ;打印标题
mov   rsi, [number1]
call  printnbr         ;打印数字 1
mov   rax,[number1]
sar   rax,2      ;除以 4 (算术)
mov   rsi, rax
call  printres
;负数
mov   rsi, msg4
call  printmsg         ;打印标题
mov   rsi, [number2]
call  printnbr         ;打印数字 2
mov   rax,[number2]
sar   rax,2      ;除以 4 (算术)
mov   rsi, rax
call  printres
leave
ret
;-----------------------------------
printmsg:              ;打印标题
section .data
.fmtstr db 10,"%s",10,0 ;字符串格式
section .text
mov   rdi,.fmtstr
mov   rax,0
call  printf
ret
;-----------------------------------
printnbr:              ;打印数字
section .data
.fmtstr db "原始数字是 %lld",10,0
section .text
mov   rdi,.fmtstr
mov   rax,0
call  printf
ret
;-----------------------------------
printres:              ;打印结果
section .data
.fmtstr db "结果是 %lld",10,0
section .text
mov   rdi,.fmtstr
mov   rax,0
call  printf
ret
清单 16-4
bits2.asm
```

使用图 16-2 所示的输出来分析代码。

![../images/483996_1_En_16_Chapter/483996_1_En_16_Fig2_HTML.jpg](img/483996_1_En_16_Fig2_HTML.jpg)

图 16-2

`bits2.asm` 输出

注意，`shl` 和 `sal` 对负数也给出了相同的结果。但要小心；如果 `shl` 在最左边位放的是 1 而不是 0，结果就会变成负数并且是错误的。

指令 `shr` 和 `sar` 仅在数字为正数时给出相同的结果。对负数使用 `shr` 的算术结果是完全错误的；这是因为 `shr` 没有进行符号扩展。

结论：当进行算术运算时，请使用 `sal` 和 `sar`。

当已经有乘法和除法这样直截了当的指令时，为什么还需要移位呢？事实证明，移位比乘法或除法指令要快得多。通常，位操作指令非常快；例如，`xor rax, rax` 比 `mov rax,0` 更快。

## 本章小结

在本章中，你学习了以下内容：

*   用于位操作的汇编指令
*   逻辑移位指令与算术移位指令的区别