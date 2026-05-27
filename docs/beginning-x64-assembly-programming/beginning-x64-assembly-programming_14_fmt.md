# 11. 浮点运算

你已经了解了整数运算；现在我们将介绍一些浮点计算。这里没有什么难点；浮点值包含一个小数点和零个或多个小数位。我们有两种浮点数：单精度和双精度。双精度更精确，因为它能处理更多有效数字。有了这些信息，你现在就足以运行和分析本章的示例程序了。

## 单精度与双精度

对于更有好奇心的人，以下是一些背景知识。

单精度数存储在 32 位中：1 个符号位，8 个指数位，23 个小数位。

```
S      EEEEEEEE      FFFFFFFFFFFFFFFFFFFFFFF
0      1      8      9                     31
```

双精度数存储在 64 位中：1 个符号位，11 个指数位，52 个小数位。

```
S      EEEEEEEEEEE      FFFFFFFFFFFFF......FFFFFFFFFF
0         11     12                          63
```

符号位很简单。当数字为正时，其为 0；当数字为负时，符号位为 1。

指数位更复杂一些。让我们看一个十进制示例。

*   200 = 2.0 × 10²
*   5000.30 = 5.0003 × 10³

下面是一个二进制示例：

*   1101010.01011 = 1.0101001011 x 2⁶（我们将小数点向左移动了六位）

然而，指数可以是正数、负数或零。为了明确区分，在单精度情况下，存储前会向正指数加上 127。这意味着零指数将存储为 127。这个 127 被称为*偏移量*。对于双精度值，偏移量为 1023。

*在上述示例中，1.0101001011 被称为有效数或尾数*。有效数的第一位被假定为 1（它是“规格化的”），因此它不被存储。

以下是一个简单的示例来说明其工作原理。例如，使用[`https://babbage.cs.qc.cuny.edu/IEEE-754/`](https://babbage.cs.qc.cuny.edu/IEEE-754/)进行验证和实验：

单精度，十进制数 10：

*   十进制 10 作为二进制整数是 1010。
*   符号位为 0，因为该数为正。
*   将其转换为`b.bbbb`格式的数。1.010 是有效数，并按要求有前导 1。前导 1 将不会被存储。
*   因此，指数为 3，因为我们移动了小数点三位。由于指数为正，我们加上 127，得到 130，其二进制形式为 10000010。
*   因此，十进制单精度数 10 将被存储为：

```
    0 10000010       01000000000000000000000
    S EEEEEEEE       FFFFFFFFFFFFFFFFFFFFFFF
```

或十六进制 41200000。

请注意，相同值的十六进制表示在单精度和双精度中是不同的。为什么不总是使用双精度以享受更高精度呢？双精度计算比单精度计算慢，并且操作数占用更多内存。

如果你认为这很复杂，你是对的。在互联网上找一个合适的工具来进行或至少验证这些转换。

在较旧的程序中，你可能会遇到 80 位浮点数，这些数有自己的一套指令，称为*`FPU 指令`*。这一功能是过去的遗留产物，不应在新开发中使用。但你会不时在互联网上的文章中找到 `FPU 指令`。

让我们来做一些有趣的事情。

### 浮点数编程

示例程序如清单 11-1 所示。

```assembly
; fcalc.asm
extern printf
section .data
number1      dq    9.0
number2      dq    73.0
fmt          db    "The numbers are %f and %f",10,0
fmtfloat     db    "%s %f",10,0
f_sum        db    "The float sum of %f and %f is %f",10,0
f_dif        db    "The float difference of %f and %f is %f",10,0
f_mul        db    "The float product of %f and %f is %f",10,0
f_div        db    "The float division of %f by %f is %f",10,0
f_sqrt       db    "The float squareroot of %f is %f",10,0
section .bss
section .text
global main
main:
push    rbp
mov     rbp,rsp
; print the numbers
movsd       xmm0, [number1]
movsd       xmm1, [number2]
mov   rdi,fmt
mov   rax,2      ; two floats
call  printf
; sum
movsd   xmm2, [number1]   ; double precision float into xmm
addsd   xmm2, [number2]   ; add doube precision to xmm
; print the result
movsd xmm0, [number1]
movsd xmm1, [number2]
mov   rdi,f_sum
mov   rax,3 ; three floats
call  printf
; difference
movsd   xmm2, [number1]      ; double precision float into xmm
subsd   xmm2, [number2]      ; subtract from xmm
; print the result
movsd xmm0, [number1]
movsd xmm1, [number2]
mov   rdi,f_dif
mov   rax,3 ; three floats
call  printf
; multiplication
movsd   xmm2, [number1]      ; double precision float into xmm
mulsd   xmm2, [number2]      ; multiply with xmm
; print the result
mov   rdi,f_mul
movsd xmm0, [number1]
movsd xmm1, [number2]
mov   rax,3 ; three floats
call  printf
; division
movsd   xmm2, [number1]      ; double precision float into xmm
divsd   xmm2, [number2]      ; divide xmm0
; print the result
mov   rdi,f_div
movsd xmm0, [number1]
movsd xmm1, [number2]
mov   rax,1 ; one float
call  printf
; squareroot
sqrtsd  xmm1, [number1]      ; squareroot double precision in xmm
; print the result
mov   rdi,f_sqrt
movsd xmm0, [number1]
mov   rax,2 ; two floats
call  printf
; exit
mov   rsp, rbp
pop   rbp            ; undo the push at the beginning
ret
```
*清单 11-1 `fcalc.asm`*

这是一个简单的程序；实际上，打印操作比浮点计算本身更费功夫。

请使用调试器单步执行程序，并检查寄存器和内存。例如，注意 `9.0` 和 `73.0` 是如何存储在内存地址 `number1` 和 `number2` 中的；这些是双精度浮点数值。

请记住，在 SASM 中调试时，xmm 寄存器位于寄存器窗口的底部，即 ymm 寄存器的最左侧部分。

`movsd` 表示“移动一个双精度浮点值。”此外还有用于单精度的 `movss`。类似地，还有 `addss`、`subss`、`mulss`、`divss` 和 `sqrtss` 指令。

到目前为止，其余部分应该相当清晰了！图 11-1 显示了输出结果。

![../images/483996_1_En_11_Chapter/483996_1_En_11_Fig1_HTML.jpg](img/483996_1_En_11_Fig1_HTML.jpg)

*图 11-1 `fcalc.asm` 输出*

既然你已经了解了栈，可以尝试以下操作：注释掉开头的 `push rbp` 和结尾的 `pop rbp`。编译并运行程序，看看会发生什么：程序崩溃！崩溃的原因将在后面变得清晰，但这与栈对齐有关。

## 本章小结

在本章中，你学习了以下内容：

*   xmm 寄存器在浮点计算中的基本用法
*   单精度与双精度之间的区别
*   指令 `movsd`、`addsd`、`subsd`、`mulsd`、`divsd` 和 `sqrtsd`