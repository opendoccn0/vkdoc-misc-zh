# 22. 从 C 语言到汇编语言

在前面的章节中，为了便利，我们偶尔会使用 C 函数，例如标准的 `printf` 函数或者我们开发的 `printb` 版本。在本章中，我们将展示如何在 C 编程语言中使用汇编函数。调用约定的价值将立刻变得显而易见。在本章中，我们使用 System V AMD64 ABI 调用约定，因为我们在 Linux 操作系统上工作。Windows 有不同的调用约定。如果你已经认真学习了前面的章节和示例代码，本章将会很容易理解。

## 编写 C 源文件

大部分汇编代码你应该在前面的章节中已经熟悉了。只有 C 程序是新的。我们计算一个矩形和一个圆形的面积和周长。然后我们取一个字符串并反转它，最后我们计算数组元素的总和，将数组元素翻倍，然后计算翻倍后数组元素的总和。让我们来看看不同的源文件。

我们先从 C 源文件开始；参见清单 22-1。

```c
// fromc.c
#include <stdio.h>
#include <string.h>
extern int rarea(int, int);
extern int rcircum(int, int);
extern double carea(double);
extern double ccircum(double);
extern void sreverse(char *, int);
extern void adouble(double [], int);
extern double asum(double [], int);
int main()
{
    char rstring[64];
    int side1, side2, r_area, r_circum;
    double radius, c_area, c_circum;
    double darray[] = {70.0, 83.2, 91.5, 72.1, 55.5};
    long int len;
    double sum;
    // 调用带有整型参数的汇编函数
    printf("计算矩形的面积和周长\n");
    printf("输入一条边的长度 : \n");
    scanf("%d", &side1);
    printf("输入另一条边的长度 : \n");
    scanf("%d", &side2);
    r_area = rarea(side1, side2);
    r_circum = rcircum(side1, side2);
    printf("矩形的面积 = %d\n", r_area);
    printf("矩形的周长 = %d\n\n", r_circum);
    // 调用带有 double（浮点）参数的汇编函数
    printf("计算圆形的面积和周长\n");
    printf("输入半径 : \n");
    scanf("%lf", &radius);
    c_area = carea(radius);
    c_circum = ccircum(radius);
    printf("圆形的面积 = %lf\n", c_area);
    printf("圆形的周长 = %lf\n\n", c_circum);
    // 调用带有字符串参数的汇编函数
    printf("反转字符串\n");
    printf("输入字符串 : \n");
    scanf("%s", rstring);
    printf("字符串是 = %s\n", rstring);
    sreverse(rstring, strlen(rstring));
    printf("反转后的字符串是 = %s\n\n", rstring);
    // 调用带有数组参数的汇编函数
    printf("一些数组操作\n");
    len = sizeof(darray) / sizeof(double);
    printf("该数组有 %lu 个元素\n", len);
    printf("数组元素是: \n");
    for (int i = 0; i < len; i++) {
        printf("元素 %d = %lf\n", i, darray[i]);
    }
    sum = asum(darray, len);
    printf("该数组元素的总和 = %lf\n", sum);
    adouble(darray, len);
    printf("翻倍后的数组元素是: \n");
    for (int i = 0; i < len; i++) {
        printf("元素 %d = %lf\n", i, darray[i]);
    }
    sum = asum(darray, len);
    printf("翻倍后数组元素的总和 = %lf\n", sum);
    return 0;
}
```
清单 22-1 `fromc.c`

## 编写汇编代码

我们从汇编函数的声明开始。这些是外部函数，我们需要声明返回值类型和参数的数据类型。

程序将提示用户输入大部分数据，但数组除外（为方便起见，我们预先提供了一些值）。

清单 22-2 至清单 22-7 展示了汇编函数。

```makefile
fromc: fromc.c rect.o circle.o sreverse.o adouble.o asum.o
	gcc -o fromc fromc.c rect.o circle.o sreverse.o \
	adouble.o asum.o -no-pie
rect.o: rect.asm
	nasm -f elf64 -g -F dwarf rect.asm -l rect.lst
circle.o: circle.asm
	nasm -f elf64 -g -F dwarf circle.asm -l circle.lst
sreverse.o: sreverse.asm
	nasm -f elf64 -g -F dwarf sreverse.asm -l sreverse.lst
adouble.o: adouble.asm
	nasm -f elf64 -g -F dwarf adouble.asm -l adouble.lst
asum.o: asum.asm
	nasm -f elf64 -g -F dwarf asum.asm -l asum.lst
```
清单 22-7 `makefile`

```assembly
; adouble.asm
section .data
section .bss
section .text
global adouble
adouble:
section .text
;将数组元素加倍
mov   rcx, rsi     ;数组长度
mov   rbx, rdi     ;数组地址
mov   r12, 0
aloop:
movsd xmm0, qword [rbx+r12*8]      ;取出一个元素
addsd xmm0,xmm0                    ;将其加倍
movsd qword [rbx+r12*8], xmm0      ;放回数组
inc r12
loop aloop
ret
```
清单 22-6 `adouble.asm`

```assembly
; asum.asm
section .data
section .bss
section .text
global asum
asum:
section .text
;计算总和
mov   rcx, rsi   ;数组长度
mov   rbx, rdi   ;数组地址
mov   r12, 0
movsd xmm0, qword [rbx+r12*8]
dec rcx    ;少循环一次，第一个
;元素已在 xmm0 中
sloop:
inc r12
addsd xmm0, qword [rbx+r12*8]
loop sloop
ret         ;在 xmm0 中返回总和
```
清单 22-5 `asum.asm`

```assembly
;sreverse.asm
section .data
section .bss
section .text
global sreverse
sreverse:
push  rbp
mov   rbp, rsp
pushing:
mov rcx, rsi
mov rbx, rdi
mov r12, 0
pushLoop:
mov rax, qword [rbx+r12]
push rax
inc r12
loop pushLoop
popping:
mov rcx, rsi
mov rbx, rdi
mov r12, 0
popLoop:
pop rax
mov byte [rbx+r12], al
inc r12
loop popLoop
mov rax, rdi
leave
ret
```
清单 22-4 `sreverse.asm`

```assembly
;circle.asm
section .data
pi   dq    3.141592654
section .bss
section .text
global carea
carea:
section .text
push  rbp
mov   rbp, rsp
movsd xmm1, qword [pi]
mulsd xmm0,xmm0       ;半径在 xmm0 中
mulsd xmm0, xmm1
leave
ret
global ccircum
ccircum:
section .text
push  rbp
mov   rbp, rsp
movsd xmm1, qword [pi]
addsd xmm0,xmm0       ;半径在 xmm0 中
mulsd xmm0, xmm1
leave
ret
```
清单 22-3 `circle.asm`

```assembly
;rect.asm
section .data
section .bss
section .text
global rarea
rarea:
section .text
push  rbp
mov   rbp, rsp
mov   rax, rdi
imul  rsi
leave
ret
global rcircum
rcircum:
section .text
push  rbp
mov   rbp, rsp
mov   rax, rdi
add   rax, rsi
imul  rax, 2
leave
ret
```
清单 22-2 `rect.asm`

在汇编代码中，没有什么特别之处；只需注意从调用方 C 程序接收的变量的数据类型即可。汇编函数从调用程序获取参数，并根据调用约定将其存储在寄存器中。结果通过 `rax`（整数值）或 `xmm0`（浮点值）返回给调用者。现在，你可以开发自己的函数库，以便在汇编或 C 语言中使用。由于调用约定，你无需担心如何传递参数。只需注意使用正确的数据类型即可。

请注意我们在 `makefile` 中使用反斜杠（`\`）来拆分长行，并使用制表符来对齐指令。

图 22-1 展示了输出结果。

![../images/483996_1_En_22_Chapter/483996_1_En_22_Fig1_HTML.jpg](img/483996_1_En_22_Fig1_HTML.jpg)

图 22-1

`fromc.c` 的输出

## 本章小结

在本章中，你学习了以下内容：

-   在高级语言源代码中调用汇编函数，本例中是在 C 语言中调用
-   调用约定的价值