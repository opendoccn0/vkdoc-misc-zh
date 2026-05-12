# 42. 可变参数函数

*可变参数*函数是指接受可变数量参数的函数。`printf`是一个很好的例子。记住，在 Linux 汇编中，当我们使用带 xmm 寄存器的`printf`时，约定是`rax`包含`printf`必须使用的 xmm 寄存器的数量。这个数量也可以从`printf`的格式指令中获取，因此通常可以不用`rax`。例如，以下格式表示我们要打印四个浮点数值，每个保留九位小数：

```
fmt     db    "%.f",9,"%.f",9, "%.f",9,"%.f",10,0
```

即使我们不遵守在`rax`中指定浮点数值数量的约定，`printf`仍然会打印这四个值。



## Windows 中的可变参数函数

在 Windows 中，流程有所不同。如果前四个参数中包含 `xmm` 寄存器，则必须将它们复制到对应的参数寄存器中。清单 42-1 展示了一个示例。

```asm
; variadic1.asm
extern printf
section .data
one    dq    1.0
two    dq    2.0
three  dq    3.0
fmt    dq    "The values are: %.1f %.1f %.1f",10,0
section .bss
section .text
global main
main:
push  rbp
mov   rbp,rsp
sub   rsp,32                   ;shadow space
mov   rcx, fmt
movq  xmm0, [one]
movq  rdx,xmm0
movq  xmm1, [two]
movq  r8,xmm1
movq  xmm2, [three]
movq  r9,xmm2
call  printf
add   rsp, 32                  ;not needed before leave
leave
ret
清单 42-1
variadic1.asm
```

在调用函数之前创建影子空间时，一个良好的习惯是在函数执行完毕后删除该影子空间。在我们的示例中，`add rsp,32` 并非必要，因为它紧跟在 `leave` 指令之前，而 `leave` 指令本身会恢复栈指针。在这个例子中，我们只调用了一个函数（`printf`），但如果你在程序中调用多个函数，请务必创建所需的影子空间，并且每次在函数执行完毕后不要忘记删除影子空间。

在这里你可以看到，我们将浮点值复制到 `xmm` 寄存器以及一个通用参数寄存器中。这是 Windows 的要求。其解释超出了本书的范围，但在使用无原型或可变参数的 C 函数时，这是一项要求。如果你注释掉对通用寄存器的复制操作，`printf` 将无法打印正确的值。

图 42-1 展示了输出结果。

![../images/483996_1_En_42_Chapter/483996_1_En_42_Fig1_HTML.jpg](img/483996_1_En_42_Fig1_HTML.jpg)

图 42-1

variadic1.asm 输出结果

图 42-2 展示了未使用通用寄存器时的输出结果。

![../images/483996_1_En_42_Chapter/483996_1_En_42_Fig2_HTML.jpg](img/483996_1_En_42_Fig2_HTML.jpg)

图 42-2

variadic1.asm 错误输出结果

## 混合值

清单 42-2 展示了一个混合了浮点值和其他值的示例。

```asm
; variadic2.asm
extern printf
section .data
fmt    db    "%.1f %s %.1f %s %.1f %s %.1f %s %.1f %s",10,0
one    dq    1.0
two    dq    2.0
three  dq    3.0
four   dq    4.0
five   dq    5.0
A      db    "A",0
B      db    "B",0
C      db    "C",0
D      db    "D",0
E      db    "E",0
section .bss
section .text
global main
main:
push rbp
mov rbp,rsp
sub   rsp,8               ;align the stack first
mov   rcx,fmt             ;first argument
movq  xmm0,[one]          ;second argument
movq  rdx,xmm0
mov   r8,A                ;third argument
movq  xmm1,[two]          ;fourth argument
movq  r9,xmm1
; now push to the stack in reverse
push  E                   ;11th argument
push  qword[five]         ;10th argument
push  D                   ;9th argument
push  qword[four]         ;8th argument
push  C                   ;7th argument
push  qword[three]        ;6th argument
push  B                   ;5th argument
; print
sub rsp,32
call printf
add rsp,32
leave
ret
清单 42-2
variadic2.asm
```

如你所见，只需注意参数的顺序，在必要时将 `xmm` 寄存器复制到通用寄存器，并将剩余参数按相反顺序压入栈中即可。

图 42-3 展示了输出结果。

![../images/483996_1_En_42_Chapter/483996_1_En_42_Fig3_HTML.jpg](img/483996_1_En_42_Fig3_HTML.jpg)

图 42-3

variadic2.asm 输出结果

## 总结

在本章中，你学习了以下内容：

- 前四个参数中位于 `xmm` 寄存器的浮点值需要复制到对应的通用寄存器中。
- 如果存在超过四个的浮点参数或其他参数，它们必须按相反顺序存储到栈中。


好的，作为高级文档工程师和翻译员，我将遵循您提供的注意事项和示例，将给定的英文文本翻译成中文。


