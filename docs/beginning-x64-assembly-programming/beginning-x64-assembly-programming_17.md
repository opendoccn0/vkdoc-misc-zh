# 15. 调用约定

调用约定描述了如何向函数传递变量以及从函数返回变量。如果你只使用自己构建的函数，则无需关心调用约定。但是当你使用 C 库中的 C 函数时，你需要知道应该将值放入哪些寄存器供该函数使用。同样，如果你编写汇编函数来构建供其他开发人员使用的库，你最好遵循某种约定，以确定哪个参数使用哪个寄存器。否则，你会在参数上遇到大量冲突。

你已经注意到，在使用 `printf` 函数时，我们将一个参数放入 `rdi`，另一个放入 `rsi`，再将另一个放入 `xmm0`。我们正是遵循了调用约定。

为了避免冲突以及由此产生的崩溃，聪明的开发人员设计了*调用约定*，这是一种标准化的函数调用方式。这是一个好主意，但正如你所料，并非每个人都认同别人的方式，因此存在几种不同的调用约定。到目前为止，本书一直使用的是 System V AMD64 ABI 调用约定，这是 Linux 平台上的标准。但还有另一种值得了解的调用约定：Windows 编程中使用的 Microsoft x64 调用约定。

这些调用约定允许你使用用汇编构建的外部函数，以及用 C 等语言编译的函数，而无需访问这些函数的源代码。只需将正确的参数放入调用约定指定的寄存器中即可。

你可以在此处了解更多关于 System V AMD64 ABI 调用约定的信息：[`https://software.intel.com/sites/default/files/article/402129/mpx-linux64-abi.pdf`](https://software.intel.com/sites/default/files/article/402129/mpx-linux64-abi.pdf)。这份英特尔文档包含了关于 System V 应用二进制接口的大量详细信息。在本章中，我们将展示你需要了解的内容，以便开始以标准方式调用函数。



## 函数参数

回顾之前的源文件：在圆的计算中，我们使用 `xmm0` 将浮点值从 `main` 程序传递到 `circle` 函数，并使用 `xmm0` 将函数的浮点结果返回给主程序。在 `rectangle` 计算中，我们使用 `rdi` 和 `rsi` 将整数值传递给函数，整数结果通过 `rax` 返回。这种传递参数和结果的方式由**调用约定**决定。

非浮点参数（如整数和地址）的传递方式如下：

-   第 1 个参数放入 `rdi`。
-   第 2 个参数放入 `rsi`。
-   第 3 个参数放入 `rdx`。
-   第 4 个参数放入 `rcx`。
-   第 5 个参数放入 `r8`。
-   第 6 个参数放入 `r9`。

额外的参数通过栈传递，并且按**逆序**传递，这样我们才能以正确的顺序弹出。例如，对于 10 个参数，过程如下：

-   第 10 个参数最先压栈。
-   接着压入第 9 个参数。
-   接着压入第 8 个参数。
-   然后压入第 7 个参数。

一旦进入函数，只需从寄存器中获取值即可。从栈中弹出值时必须小心；请记住，调用函数时，返回地址会在参数之后被压入栈中。

-   当你压入第 10 个参数时，栈指针 `rsp` 减少 8 字节。
-   当你压入第 9 个参数时，`rsp` 减少 8 字节。
-   当你压入第 8 个参数时，`rsp` 减少 8 字节。
-   压入第 7 个参数时，`rsp` 减少 8 字节。
-   然后函数被调用；`rip` 被压入栈，`rsp` 减少 8 字节。
-   随后在函数开头压入 `rbp`；作为序言的一部分，`rsp` 减少 8 字节。
-   接着将栈对齐到 16 字节边界，因此可能需要再压入一个值，使 `rsp` 再减少 8 字节。

因此，在我们压入函数的参数之后，至少有两个额外的寄存器被压入栈中，即额外增加 16 字节。所以，当你在函数内部时，为了访问参数，必须跳过栈顶的前 16 字节；如果需要对齐栈，可能需要跳过更多字节。

浮点参数通过 `xmm` 寄存器传递，方式如下：

-   第 1 个参数放入 `xmm0`。
-   第 2 个参数放入 `xmm1`。
-   第 3 个参数放入 `xmm2`。
-   第 4 个参数放入 `xmm3`。
-   第 5 个参数放入 `xmm4`。
-   第 6 个参数放入 `xmm5`。
-   第 7 个参数放入 `xmm6`。
-   第 8 个参数放入 `xmm7`。

额外的参数通过栈传递；但这并不是像你可能预期的那样使用 `push` 指令完成的。我们将在后面更高级的 SIMD 章节中展示具体做法。

函数在 `xmm0` 中返回浮点结果，整数或地址在 `rax` 中返回。

觉得复杂吗？清单 15-1 展示了一个示例，它使用 `printf` 打印多个参数。

```
; function5.asm
extern printf
section .data
first      db    "A",0
second     db    "B",0
third      db    "C",0
fourth     db    "D",0
fifth      db    "E",0
sixth      db    "F",0
seventh    db    "G",0
eighth     db    "H",0
ninth      db    "I",0
tenth      db    "J",0
fmt1  db   "The string is: %s%s%s%s%s%s%s%s%s%s",10,0
fmt2       db    "PI = %f",10,0
pi         dq    3.14
section .bss
section .text
global main
main:
push  rbp
mov   rbp,rsp
mov   rdi,fmt1   ;first use the registers
mov   rsi, first
mov   rdx, second
mov   rcx, third
mov   r8, fourth
mov   r9, fifth
push  tenth      ; now start pushing in
push  ninth      ; reverse order
push  eighth
push  seventh
push  sixth
mov   rax, 0
call  printf
and   rsp, 0xfffffffffffffff0 ; 16-byte align the stack
movsd       xmm0,[pi] ; now print a floating-point
mov   rax, 1           ; 1 float to print
mov   rdi, fmt2
call  printf
leave
ret
Listing 15-1
function5.asm
```

在这个示例中，我们按正确的顺序将所有参数传递给 `printf`。请注意参数压栈的逆序。

使用调试器，在 `call printf` 之前检查 `rsp`。此时栈并未 16 字节对齐！程序没有崩溃，因为我们没有要求 `printf` 打印浮点数。但接下来的 `printf` 正是要打印浮点数。因此，在使用 `printf` 之前，我们必须对齐栈，所以我们使用以下指令：

```
and      rsp, 0xfffffffffffffff0
```

这条指令会保持 `rsp` 中除最后一部分外的所有字节不变：`rsp` 的最后 4 位被改为 0，从而减少 `rsp` 的值，并将 `rsp` 对齐到 16 字节边界。如果栈一开始就已经对齐，那么 `and` 指令将什么也不做。但请注意：如果你想在这条 `and` 指令之后从栈中弹出值，会出现问题：你必须弄清楚 `and` 指令是否改变了 `rsp`，并最终将 `rsp` 重新调整回执行 `and` 指令之前的值。

图 15-1 显示了输出结果。

![../images/483996_1_En_15_Chapter/483996_1_En_15_Fig1_HTML.jpg](img/483996_1_En_15_Fig1_HTML.jpg)

图 15-1

function5 的输出



## 栈布局

让我们来看一个示例，了解在压入函数参数时栈上会发生什么。清单 15-2 展示了一个程序，它使用一个函数来构建字符串，并在函数返回后打印该字符串。

```
; function6.asm
extern printf
section .data
first      db    "A"
second     db    "B"
third      db    "C"
fourth     db    "D"
fifth      db    "E"
sixth      db    "F"
seventh    db    "G"
eighth     db    "H"
ninth      db    "I"
tenth      db    "J"
fmt        db    "The string is: %s",10,0
section .bss
flist      resb 11    ;字符串长度 + 终止符 0
section .text
global main
main:
push  rbp
mov   rbp, rsp
mov   rdi, flist      ; 长度
mov   rsi, first      ; 填充寄存器
mov   rdx, second
mov   rcx, third
mov   r8, fourth
mov   r9, fifth
push  tenth      ; 现在开始以逆序压入
push  ninth
push  eighth
push  seventh
push  sixth
call  lfunc           ;调用函数
; 打印结果
mov   rdi, fmt
mov   rsi, flist
mov   rax, 0
call  printf
leave
ret
;-----------------------------------------------
lfunc:
push  rbp
mov   rbp,rsp
xor   rax,rax    ;清空 rax（尤其是高位）
mov   al,byte[rsi]     ; 将第一个参数的内容移至 al
mov   [rdi], al        ; 将 al 存储到内存
mov   al, byte[rdx]    ; 将第二个参数的内容移至 al
mov   [rdi+1], al      ; 将 al 存储到内存
mov   al, byte[rcx]    ; 其他参数同理
mov   [rdi+2], al
mov   al, byte[r8]
mov   [rdi+3], al
mov   al, byte[r9]
mov   [rdi+4], al
; 现在从栈上获取参数
push  rbx              ; 被调用者保存
xor   rbx,rbx
mov   rax, qword [rbp+16]   ; 第一个值：初始栈
; 加上 rip + rbp
mov   bl, byte[rax]         ; 提取字符
mov   [rdi+5], bl     ; 将字符存储到内存
mov   rax, qword [rbp+24]   ; 继续处理下一个值
mov   bl, byte[rax]
mov   [rdi+6], bl
mov   rax, qword [rbp+32]
mov   bl, byte[rax]
mov   [rdi+7], bl
mov   rax, qword [rbp+40]
mov   bl, byte[rax]
mov   [rdi+8], bl
mov   rax, qword [rbp+48]
mov   bl, byte[rax]
mov   [rdi+9], bl
mov   bl,0
mov   [rdi+10], bl
pop   rbx                   ; 被调用者保存
mov   rsp,rbp
pop   rbp
ret
清单 15-2
function6.asm
```

在这里，我们没有像上一节那样在提供所有参数后立即用 `printf` 打印，而是调用了函数 `lfunc`。该函数接收所有参数，并在内存（`flist`）中构建一个字符串；这个字符串将在返回 `main` 后被打印。

观察 `lfunc` 函数。我们只取参数字节寄存器中的低字节（字符所在的位置），使用如下指令：

```
mov       al,byte[rsi]
```

我们一个一个地将这些字符存储到内存中，从 `rdi` 中的地址（即 `flist` 的地址）开始，使用的指令是：`mov [rdi], al`。使用 `byte` 关键字并非必要，但它提高了代码的可读性。

当我们开始从栈中弹出值时，情况就变得有趣了。在 `lfunc` 开始时，`rsp` 的值（即栈地址）被保存到 `rbp` 中。然而，在此指令与 `main` 中值入栈结束之间，`rsp` 被修改了两次。首先，当 `lfunc` 被调用时，返回地址被压入栈中。然后我们在序言中压入了 `rbp`。总共 `rsp` 减少了 16 字节。要访问我们压入的值，就必须将地址值增加 16 字节。这就是为什么我们使用以下方式访问变量 `sixth`：

```
mov rax, qword [rbp+16]
```

其他变量每个都比前一个高 8 字节。我们使用 `rbx` 作为临时寄存器来构建 `flist` 中的字符串。在使用 `rbx` 之前，我们将 `rbx` 的内容保存到栈上。因为你永远不知道 `rbx` 是否在 `main` 中被用于其他目的，所以我们保留 `rbx` 并在离开函数前恢复它。

图 15-2 显示了输出结果。

![../images/483996_1_En_15_Chapter/483996_1_En_15_Fig2_HTML.jpg](img/483996_1_En_15_Fig2_HTML.jpg)

图 15-2

function6 的输出

## 保存寄存器

现在我们将解释这些指令。

```
push      rbx                  ; 被调用者保存
```

和

```
pop       rbx                  ; 被调用者保存

```

应当清楚，你必须跟踪函数调用期间寄存器发生的变化。某些寄存器会在函数执行期间被修改，而某些则会保持不变。为了避免由于函数修改你在 `main`（调用者）程序中使用的寄存器而导致意外结果，你需要采取预防措施。

表 15-1 概述了调用约定中的规定。

表 15-1

调用约定

| 寄存器 | 用途 | 保存方 |
| --- | --- | --- |
| `rax` | 返回值 | 调用者 |
| `rbx` | 被调用者保存 | 被调用者 |
| `rcx` | 第 4 个参数 | 调用者 |
| `rdx` | 第 3 个参数 | 调用者 |
| `rsi` | 第 2 个参数 | 调用者 |
| `rdi` | 第 1 个参数 | 调用者 |
| `rbp` | 被调用者保存 | 被调用者 |
| `rsp` | 栈指针 | 被调用者 |
| `r8` | 第 5 个参数 | 调用者 |
| `r9` | 第 6 个参数 | 调用者 |
| `r10` | 临时寄存器 | 调用者 |
| `r11` | 临时寄存器 | 调用者 |
| `r12` | 被调用者保存 | 被调用者 |
| `r13` | 被调用者保存 | 被调用者 |
| `r14` | 被调用者保存 | 被调用者 |
| `r15` | 被调用者保存 | 被调用者 |
| `xmm0` | 第一个参数和返回值 | 调用者 |
| `xmm1` | 第二个参数和返回值 | 调用者 |
| `xmm2-7` | 参数 | 调用者 |
| `xmm8-15` | 临时寄存器 | 调用者 |

被调用的函数称为*被调用者*。当一个函数使用*被调用者保存的寄存器*时，该函数需要在使用前将该寄存器压入栈，并在之后按正确顺序弹出。调用者期望在被调用者保存的寄存器在函数调用后保持不变。参数寄存器可以在函数执行期间被修改，因此如果调用者需要保留它们，则由调用者负责压入/弹出。同样，临时寄存器可以在函数中被修改，因此如果调用者需要，则必须由调用者压入/弹出。不用说，返回值 `rax`，需要由调用者压入/弹出！

当你修改一个现有函数并开始使用一个调用者保存的寄存器时，问题可能开始出现。如果你没有在调用者中添加该寄存器的压入/弹出操作，将会出现意外结果。

被调用者保存的寄存器也称为非易失性寄存器。调用者必须保存的寄存器也称为*易失性*寄存器。

所有 xmm 寄存器都可能被函数修改；如有必要，调用者将负责保存它们。

当然，如果你确定不会使用被修改的寄存器，则可以跳过这些寄存器的保存。然而，如果你将来修改代码，并且在不保存这些寄存器的情况下开始使用它们，可能会遇到麻烦。信不信由你，几周或几个月后，汇编代码会变得难以阅读，即使所有代码都是你自己编写的。

最后一点：`syscall` 也是一个函数，会修改寄存器，所以请留意 `syscall` 正在做什么。

## 总结

在本章中，你学习了以下内容：

* 调用约定
* 栈对齐
* 被调用者/调用者保存的寄存器

