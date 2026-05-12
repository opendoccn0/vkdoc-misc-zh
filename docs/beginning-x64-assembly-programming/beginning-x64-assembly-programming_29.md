# 27. 留意你的 MXCSR

在深入 SSE 编程之前，你需要了解用于浮点运算的 SSE 控制与状态寄存器，即`mxcsr`。这是一个 32 位寄存器，但仅使用了低 16 位。其布局如下：

| 位 | 助记符 | 含义 |
| --- | --- | --- |
| 0 | IE | 无效操作错误 |
| 1 | DE | 非规格化数错误 |
| 2 | ZE | 除零错误 |
| 3 | OE | 上溢错误 |
| 4 | UE | 下溢错误 |
| 5 | PE | 精度错误 |
| 6 | DAZ | 非规格化数视为零 |
| 7 | IM | 无效操作掩码 |
| 8 | DM | 非规格化操作掩码 |
| 9 | ZM | 除零掩码 |
| 10 | OM | 上溢掩码 |
| 11 | UM | 下溢掩码 |
| 12 | PM | 精度掩码 |
| 13 | RC | 舍入控制 |
| 14 | RC | 舍入控制 |
| 15 | FZ | 刷新为零 |

位 0 至 5 指示是否检测到浮点异常，例如除零，或因浮点运算导致数值损失部分精度。位 7 至 12 是掩码，控制当浮点运算设置位 0 至 5 中的标志时的行为。例如，发生除零时，程序通常会抛出错误并可能崩溃。若将除零掩码标志设置为 1，程序则不会崩溃，你可以执行特定指令来减轻崩溃影响。默认情况下，这些掩码被设置为 1，因此不会引发 SIMD 浮点异常。两位（位 13 和位 14）控制舍入，如下所示：

| 位 | 含义 |
| --- | --- |
| 00 | 舍入到最近值 |
| 01 | 向下舍入 |
| 10 | 向上舍入 |
| 11 | 截断 |

我们不会讨论`mxcsr`寄存器所有状态和掩码的细节，详情请参考 Intel 手册。

## 操作 `mxcsr` 位

`mxcsr`寄存器中的位可以通过`ldmxcsr`和`stmxcsr`指令进行操作。`mxcsr`的默认状态是`00001F80`，即`0001 1111 1000 0000`。所有掩码位均被设置，舍入方式设为最近值。

清单 27-1 至 27-4 展示了一个关于`mxcsr`用法的示例。

```
mxcsr: mxcsr.o print_mxcsr.o print_hex.o
gcc -o mxcsr mxcsr.o print_mxcsr.o print_hex.o -no-pie
mxcsr.o: mxcsr.asm
nasm -f elf64 -g -F dwarf mxcsr.asm -l mxcsr.lst
print_mxcsr: print_mxcsr.c
gcc -c print_mxcsr.c
print_hex: print_hex.c
gcc -c print_hex.c
清单 27-4
makefile
```

```
// print_mxcsr.c
#include
void print_mxcsr(long long n){
long long s,c;
for (c = 15; c >= 0; c--)
{
s = n >> c;
// 每 8 位后加一个空格
if ((c+1) % 4 == 0) printf(" ");
if (s & 1)
printf("1");
else
printf("0");
}
printf("\n");
}
清单 27-3
print_mxcsr.c
```

```
// print_hex.c
#include
void print_hex(unsigned char n){
if (n < 16) printf("0");
printf("%x",n);
}
清单 27-2
print_hex.c
```



```
; mxcsr.asm
extern printf
extern print_mxcsr
extern print_hex
section .data
eleven      dq    11.0
two         dq    2.0
three       dq    3.0
ten         dq    10.0
zero        dq    0.0
hex         db    "0x",0
fmt1        db    10,"除法，默认 mxcsr：",10,0
fmt2        db    10,"除零，默认 mxcsr：",10,0
fmt4        db    10,"除法，向上舍入：",10,0
fmt5        db    10,"除法，向下舍入：",10,0
fmt6        db    10,"除法，截断舍入：",10,0
f_div       db    "%.1f 除以 %.1f 等于 %.16f，十六进制为：",0
f_before    db    10,"mxcsr 之前：",9,0
f_after     db    "mxcsr 之后：",9,0
;mxcsr 值
default_mxcsr     dd 0001111110000000b
round_nearest     dd 0001111110000000b
round_down        dd 0011111110000000b
round_up          dd 0101111110000000b
truncate          dd 0111111110000000b
section .bss
mxcsr_before    resd  1
mxcsr_after     resd  1
xmm             resq  1
section .text
global main
main:
push rbp
mov  rbp,rsp
;除法
;默认 mxcsr
mov   rdi,fmt1
mov   rsi,ten
mov   rdx,two
mov   ecx, [default_mxcsr]
call  apply_mxcsr
;----------------------------------------------
;含精度误差的除法
;默认 mxcsr
mov   rdi,fmt1
mov   rsi,ten
mov   rdx,three
mov   ecx, [default_mxcsr]
call  apply_mxcsr
;除零
;默认 mxcsr
mov   rdi,fmt2
mov   rsi,ten
mov   rdx,zero
mov   ecx, [default_mxcsr]
call  apply_mxcsr
;含精度误差的除法
;向上舍入
mov   rdi,fmt4
mov   rsi,ten
mov   rdx,three
mov   ecx, [round_up]
call  apply_mxcsr
;含精度误差的除法
;向上舍入
mov   rdi,fmt5
mov   rsi,ten
mov   rdx,three
mov   ecx, [round_down]
call  apply_mxcsr
;含精度误差的除法
;截断舍入
mov   rdi,fmt6
mov   rsi,ten
mov   rdx,three
mov   ecx, [truncate]
call  apply_mxcsr
;----------------------------------------------
;含精度误差的除法
;默认 mxcsr
mov   rdi,fmt1
mov   rsi,eleven
mov   rdx,three
mov   ecx, [default_mxcsr]
call  apply_mxcsr
;含精度误差的除法
;向上舍入
mov   rdi,fmt4
mov   rsi,eleven
mov   rdx,three
mov   ecx, [round_up]
call  apply_mxcsr
;含精度误差的除法
;向上舍入
mov   rdi,fmt5
mov   rsi,eleven
mov   rdx,three
mov   ecx, [round_down]
call  apply_mxcsr
;含精度误差的除法
;截断舍入
mov   rdi,fmt6
mov   rsi,eleven
mov   rdx,three
mov   ecx, [truncate]
call  apply_mxcsr
leave
ret
;函数 --------------------------------------------
apply_mxcsr:
push  rbp
mov   rbp,rsp
push rsi
push  rdx
push  rcx
push  rbp            ; 额外入栈一次以对齐栈
call  printf
pop   rbp
pop   rcx
pop   rdx
pop   rsi
mov         [mxcsr_before],ecx
ldmxcsr     [mxcsr_before]
movsd       xmm2, [rsi] ; 将双精度浮点数移入 xmm2
divsd       xmm2, [rdx]     ; xmm2 除以 [rdx]
stmxcsr     [mxcsr_after]   ; 将 mxcsr 保存到内存
movsd       [xmm],xmm2      ; 用于 print_xmm 函数
mov         rdi,f_div
movsd       xmm0, [rsi]
movsd       xmm1, [rdx]
call        printf
call        print_xmm
;打印 mxcsr
mov         rdi,f_before
call        printf
mov         rdi, [mxcsr_before]
call        print_mxcsr
mov         rdi,f_after
call        printf
mov         rdi, [mxcsr_after]
call        print_mxcsr
leave
ret
;函数 --------------------------------------------
print_xmm:
push rbp
mov  rbp,rsp
mov   rdi, hex    ; 打印 0x
call  printf
mov   rcx,8
.loop:
xor   rdi,rdi
mov   dil,[xmm+rcx-1]
push  rcx
call  print_hex
pop   rcx
loop  .loop
leave
ret
```

**清单 27-1** `mxcsr.asm`

在这个程序中，我们展示了不同的舍入模式和一个被掩码的零除操作。默认舍入模式是向最近值舍入。例如，在十进制中，计算一个以 `.5` 或更高结尾的正数时会向上舍入，而以 `.5` 或更高结尾的负数则会向下（更负的方向）舍入。然而，这里我们是在十六进制下进行舍入，而非十进制，因此结果并不总与十进制舍入一致！

图 27-1 展示了输出结果。

![../images/483996_1_En_27_Chapter/483996_1_En_27_Fig1_HTML.jpg](img/483996_1_En_27_Fig1_HTML.jpg)

**图 27-1** `mxcsr.asm` 的输出

## 分析程序

让我们来分析这个程序。我们进行了多次除法运算并应用了不同的舍入模式。这些除法操作都在 `apply_mxcsr` 函数中完成。在调用此函数之前，我们将打印标题的地址放入 `rdi`，将被除数放入 `rsi`，将除数放入 `rdx`。然后我们从内存中将所需的 `mxcsr` 值复制到 `ecx`；对于第一次调用，它是默认的 `mxcsr` 值。接着我们调用 `apply_mxcsr`。在这个函数内部，我们打印标题，同时确保首先保存必要的寄存器并对齐栈。然后我们将 `ecx` 中的值存储到 `mxcsr_before`，并使用指令 `ldmxcsr` 将 `mxcsr_before` 中存储的值加载到 `mxcsr`。指令 `ldmxcsr` 以一个 32 位的内存变量（双字）作为操作数。指令 `divsd` 的第一个操作数是一个 xmm 寄存器，第二个操作数是一个 xmm 寄存器或 64 位变量。除法完成后，`mxcsr` 寄存器的内容通过指令 `stmxcsr` 存储到内存变量 `mxcsr_after` 中。我们将 `xmm2` 中的商复制到内存变量 `xmm` 中，以便打印它。

我们首先以十进制格式打印商，然后希望在同一行内以十六进制格式打印。在汇编中无法直接使用 `printf` 打印十六进制值（至少在此版本中不行）；我们需要为此创建一个函数。因此，我们创建了 `print_xmm` 函数。该函数接收内存变量 `xmm`，并在一个循环中逐字节加载到 `dil` 寄存器。在同一个循环中，每个字节都会调用自定义的 C 函数 `print_hex`。通过在地址中使用递减的循环计数器 `rcx`，我们也处理了小端序问题：浮点值在内存中是以小端序格式存储的！

最后，显示 `mxcsr_before` 和 `mxcsr_after` 以便我们进行比较。函数 `print_mxcsr` 用于打印 `mxcsr` 中的比特位，与之前章节中使用的比特打印函数类似。

有些读者可能觉得这很复杂；只需用调试器单步执行程序，并观察内存和寄存器的变化即可。

我们来分析输出结果：可以看到，当 10 除以 2 时，`mxcsr` 没有变化。当 10 除以 3 时，结果为 3.333。这里 `mxcsr` 在第 5 位标记了精度错误。默认的舍入模式（向最近值舍入）将最后的十六进制数从 `a` 增加到了 `b`。在十进制中，这本来应该是向下舍入；然而在十六进制中，`a` 大于 8，因此会向上舍入为 `b`。

接下来我们进行零除操作：`mxcsr` 在第 2 位标记了零除错误，但程序并未崩溃，因为零除掩码 `ZE` 已被设置。结果是 `inf` 或 `0x7ff0000000000000`。

接下来的除法和向上舍入操作，其结果与向最近值舍入相同。接下来的两次除法（向下舍入和截断舍入）得到的结果，其最后一个十六进制数字为 `a`。

为了展示舍入差异，我们用 11 除以 3 进行同样的操作。这次除法得到的商，其最后的十六进制数字较低。你可以比较舍入行为。

作为练习，请清除零除掩码位，然后重新运行程序。你会发现程序会崩溃。零除掩码以及其他掩码允许你捕获错误并跳转到某个错误处理程序。

## 本章小结

在本章中，你学习了以下内容：

- `mxcsr` 寄存器的布局和用途
- 如何操作 `mxcsr` 寄存器
- 舍入的细微差别



