# 41. Windows 中的函数

当非浮点参数不超过四个时，向函数传递参数非常简单。你使用`rcx`、`rdx`、`r8`和`r9`，并在调用函数之前在栈上提供影子空间。调用之后，你重新调整栈以恢复影子空间，一切就都正常了。如果你有超过四个参数，情况会变得更加复杂。

## 使用超过四个参数

我们首先来看看为什么当非浮点参数超过四个时事情会变得复杂，如清单 41-1 所示。

```assembly
; arguments1.asm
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
fmt   db   "The string is: %s%s%s%s%s%s%s%s%s%s",10,0
section .bss
section .text
global main
main:
push  rbp
mov   rbp,rsp
sub   rsp,8
mov   rcx, fmt
mov   rdx, first
mov   r8, second
mov   r9, third
push  tenth         ; now start pushing in
push  ninth         ; reverse order
push  eighth
push  seventh
push  sixth
push  fifth
push  fourth
sub   rsp,32        ; shadow space
call  printf
add   rsp,32+8      ; restore stack
leave
ret
```
清单 41-1 `arguments1.asm`

请看指令`sub rsp,8`；它之所以存在，是因为当我们调用`printf`时，栈需要是 16 字节对齐的。为什么不在调用前直接使用一条像`sub rsp,40`这样的指令呢？好吧，那样栈会是 16 字节对齐的，但`printf`很可能会失败。如果我们在调用前将栈减小 40 而不是 32 字节，那么栈上的参数就不在`printf`期望它们所在的位置——即影子空间上方。所以，我们需要在开始压入参数之前对齐栈。请注意，我们需要以相反的顺序压入参数。调用之后，我们为对齐和影子空间恢复栈。

图 41-1 展示了输出结果。

![../images/483996_1_En_41_Chapter/483996_1_En_41_Fig1_HTML.jpg](img/483996_1_En_41_Fig1_HTML.jpg)
图 41-1 `arguments1.asm` 输出

你也可以用另一种方式构建栈。清单 41-2 展示了它是如何工作的。

```assembly
;arguments2.asm
extern printf
section .data
first         db    "A",0
second        db    "B",0
third         db    "C",0
fourth        db    "D",0
fifth         db    "E",0
sixth         db    "F",0
seventh       db    "G",0
eighth        db    "H",0
ninth         db    "I",0
tenth         db    "J",0
fmt     db    "The string is: %s%s%s%s%s%s%s%s%s%s",10,0
section .bss
section .text
global main
main:
push  rbp
mov   rbp,rsp
sub   rsp,32+56+8    ;shadow space + 7 arguments on stack + alignment
mov   rcx, fmt
mov   rdx, first
mov   r8, second
mov   r9, third
mov   qword[rsp+32],fourth
mov   qword[rsp+40],fifth
mov   qword[rsp+48],sixth
mov   qword[rsp+56],seventh
mov   qword[rsp+64],eighth
mov   qword[rsp+72],ninth
mov   qword[rsp+80],tenth
call  printf
add   rsp, 32+56+8         ;not needed before leave
leave
ret
```
清单 41-2 `arguments2.asm`

首先使用`sub rsp,32+56+8`来调整栈。

*   32 字节用于影子空间
*   7 个要压入的参数乘以 8 字节，总共 56 字节

然后你开始构建栈，当你发现需要对栈进行对齐时，还需要从栈指针中再减去 8 字节。

现在，在栈的底部，有 32 字节的影子空间，在其上方是第四个参数，再上方是第五个参数，以此类推。你在这里构建的栈看起来与上一个程序中的栈相同。选择哪种方式由你决定。

图 41-2 展示了输出结果。

![../images/483996_1_En_41_Chapter/483996_1_En_41_Fig2_HTML.jpg](img/483996_1_En_41_Fig2_HTML.jpg)
图 41-2 `arguments2.asm` 输出

在被调用的函数中这是如何工作的？清单 41-3 展示了一些示例代码，该代码使用函数`lfunc`来构建一个由`printf`打印的字符串缓冲区。

```assembly
; stack.asm
extern printf
section .data
first        db    "A"
second       db    "B"
third        db    "C"
fourth       db    "D"
fifth        db    "E"
sixth        db    "F"
seventh      db    "G"
eighth       db    "H"
ninth        db    "I"
tenth        db    "J"
fmt         db    "The string is: %s",10,0
section .bss
flist  resb  14          ;字符串长度加结尾 0
section .text
global main
main:
push rbp
mov rbp,rsp
sub rsp, 8
mov rcx, flist
mov rdx, first
mov r8, second
mov r9, third
push tenth            ; 现在开始压栈
push ninth            ; 逆序压入
push eighth
push seventh
push sixth
push fifth
push fourth
sub rsp,32      ; 影子空间
call lfunc
add rsp,32+8
; 打印结果
mov rcx, fmt
mov rdx, flist
sub rsp,32+8
call printf
add rsp,32+8
leave
ret
;-------------------------------------------------------------------------
lfunc:
push  rbp
mov   rbp,rsp
xor rax,rax             ;清空 rax（尤其是高位）
;寄存器中的参数
mov al,byte[rdx]           ; 将参数内容移至 al
mov [rcx], al              ; 将 al 存入内存
mov al, byte[r8]
mov [rcx+1], al
mov al, byte[r9]
mov [rcx+2], al
;栈上的参数
xor rbx,rbx
mov rax, qword [rbp+8+8+32] ; rsp + rbp + 返回地址 + 影子空间
mov bl,[rax]
mov [rcx+3], bl
mov rax, qword [rbp+48+8]
mov bl,[rax]
mov [rcx+4], bl
mov rax, qword [rbp+48+16]
mov bl,[rax]
mov [rcx+5], bl
mov rax, qword [rbp+48+24]
mov bl,[rax]
mov [rcx+6], bl
mov rax, qword [rbp+48+32]
mov bl,[rax]
mov [rcx+7], bl
mov rax, qword [rbp+48+40]
mov bl,[rax]
mov [rcx+8], bl
mov rax, qword [rbp+48+48]
mov bl,[rax]
mov [rcx+9], bl
mov bl,0                ; 终止零
mov [rcx+10], bl
leave
ret
```
清单 41-3 `stack.asm`

`main`函数与`arguments1.asm`中的相同；但调用的函数是`lfunc`而非`printf`，`printf`在代码中稍后才会被调用。

在`lfunc`中，观察指令`mov rax, qword [rbp+8+8+32]`，它将栈上的第四个参数加载到`rax`中。寄存器`rbp`包含了栈指针的一份副本。栈上的第一个 8 字节值是我们在`lfunc`序言中压入的`rbp`。再往上的 8 字节值是返回到`main`的返回地址，这是在调用`lfunc`时自动压入栈的。然后是 32 字节的影子空间。最后，我们到达了压入的参数。因此，第四个及其他参数可以在`rbp+48`及更高地址处找到。

当我们返回`main`时，栈重新对齐，然后调用`printf`。

图 41-3 显示了输出结果，当然与之前相同。

![../images/483996_1_En_41_Chapter/483996_1_En_41_Fig3_HTML.jpg](img/483996_1_En_41_Fig3_HTML.jpg)
图 41-3 `stack.asm` 输出

## 处理浮点数

浮点数则是另一回事。清单 41-4 展示了一些示例代码。

```assembly
; stack_float.asm
extern printf
section .data
zero   dq    0.0        ;0x0000000000000000
one    dq    1.0        ;0x3FF0000000000000
two    dq    2.0        ;0x4000000000000000
three  dq    3.0        ;0x4008000000000000
four   dq    4.0        ;0x4010000000000000
five   dq    5.0        ;0x4014000000000000
six    dq    6.0        ;0x4018000000000000
seven  dq    7.0        ;0x401C000000000000
eight  dq    8.0        ;0x4020000000000000
nine   dq    9.0        ;0x4022000000000000
section .bss
section .text
global main
main:
push rbp
mov rbp,rsp
movq  xmm0, [zero]
movq  xmm1, [one]
movq  xmm2, [two]
movq  xmm3, [three]
movq  xmm4, [nine]
sub   rsp, 8
movq  [rsp], xmm4
movq  xmm4, [eight]
sub   rsp, 8
movq  [rsp], xmm4
movq  xmm4, [seven]
sub   rsp, 8
movq  [rsp], xmm4
movq  xmm4, [six]
sub   rsp, 8
movq  [rsp], xmm4
movq  xmm4, [five]
sub   rsp, 8
movq  [rsp], xmm4
movq  xmm4, [four]
sub   rsp, 8
movq  [rsp], xmm4
sub   rsp,32      ; 影子空间
call  lfunc
add   rsp,32
leave
ret
;------------------------------------------------
lfunc:
push  rbp
mov   rbp,rsp
movsd xmm4,[rbp+8+8+32]
movsd xmm5,[rbp+8+8+32+8]
movsd xmm6,[rbp+8+8+32+16]
movsd xmm7,[rbp+8+8+32+24]
movsd xmm8,[rbp+8+8+32+32]
movsd xmm9,[rbp+8+8+32+40]
leave
ret
```
清单 41-4 `stack_float.asm`

这个小程序没有输出，因为存在一个我们将在下一章解释的异常情况。你将需要使用调试器查看`xmm`寄存器。为了方便，我们在注释中提供了十六进制形式的浮点数值。前四个值通过`xmm0`到`xmm3`寄存器传递给函数。其余参数将存储在栈上。请记住，`xmm`寄存器可以包含一个标量双精度值、两个打包双精度值或四个打包单精度值。在这个例子中，我们使用一个标量双精度值，并且为了演示，我们存储了栈上的数值而没有使用`push`指令。这是在栈上存储打包值的一种方式，每次用适当的值调整`rsp`。更高效的方式是直接将标量值从内存压入栈，如下所示：

```assembly
push  qword[nine]
```

在函数中，我们必须将值从栈复制到`xmm`寄存器中，以便进一步处理。

## 总结

在本章中，你学习了以下内容：

* 如何通过寄存器和栈向函数传递参数
* 如何在栈上使用影子空间
* 如何访问栈上的参数
* 如何在栈上存储浮点数值