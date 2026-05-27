# 28. SSE 内存对齐

是时候开始真正的 SSE 工作了！虽然我们之前已经用了好几个章节来讨论 SSE，但仅仅触及了该主题的皮毛。SIMD 指令（`MMX`、`SSE`、`AVX`）有数百条之多，深入研究它们需要另一本书，甚至是一系列书籍。在本章中，我们将提供一些示例，让你知道从何处入手。这些示例的目的是让你能够在英特尔手册中众多的 SIMD 指令中找到方向。本章我们将讨论内存对齐，这在第 26 章中已经简要介绍过。

## 非对齐示例

清单 28-1 展示了如何使用内存中非对齐的数据进行向量加法。

```
; sse_unaligned.asm
extern printf
section .data
;单精度
spvector1  dd   1.1
dd   2.2
dd   3.3
dd   4.4
spvector2  dd   1.1
dd   2.2
dd   3.3
dd   4.4
;双精度
dpvector1  dq   1.1
dq   2.2
dpvector2  dq   3.3
dq   4.4
fmt1 db "单精度向量 1: %f, %f, %f, %f",10,0
fmt2 db "单精度向量 2: %f, %f, %f, %f",10,0
fmt3 db "单精度向量 1 和向量 2 之和:"
db " %f, %f, %f, %f",10,0
fmt4 db "双精度向量 1: %f, %f",10,0
fmt5 db "双精度向量 2: %f, %f",10,0
fmt6 db "双精度向量 1 和向量 2 之和:"
db " %f, %f",10,0
section .bss
spvector_res resd 4
dpvector_res resq 4
section .text
global main
main:
push  rbp
mov   rbp,rsp
; 相加两个单精度浮点向量
mov   rsi,spvector1
mov   rdi,fmt1
call  printspfp
mov   rsi,spvector2
mov   rdi,fmt2
call  printspfp
movups     xmm0, [spvector1]
movups     xmm1, [spvector2]
addps      xmm0,xmm1
movups     [spvector_res], xmm0
mov        rsi,spvector_res
mov        rdi,fmt3
call       printspfp
; 相加两个双精度浮点向量
mov   rsi,dpvector1
mov   rdi,fmt4
call  printdpfp
mov   rsi,dpvector2
mov   rdi,fmt5
call  printdpfp
movupd     xmm0, [dpvector1]
movupd     xmm1, [dpvector2]
addpd      xmm0,xmm1
movupd     [dpvector_res], xmm0
mov        rsi,dpvector_res
mov        rdi,fmt6
call       printdpfp
leave
ret
printspfp:
push  rbp
mov   rbp,rsp
movss      xmm0, [rsi]
cvtss2sd   xmm0,xmm0
movss      xmm1, [rsi+4]
cvtss2sd   xmm1,xmm1
movss      xmm2, [rsi+8]
cvtss2sd   xmm2,xmm2
movss      xmm3, [rsi+12]
cvtss2sd   xmm3,xmm3
mov        rax,4; 四个浮点数
call       printf
leave
ret
printdpfp:
push  rbp
mov   rbp,rsp
movsd      xmm0, [rsi]
movsd      xmm1, [rsi+8]
mov        rax,2; 四个浮点数
call       printf
leave
ret
清单 28-1
sse_unaligned.asm
```

第一条 SSE 指令是 `movups`（意为“move unaligned packed single precision”），它将数据从内存复制到 `xmm0` 和 `xmm1`。结果 `xmm0` 包含一个包含四个单精度值的向量，`xmm1` 包含一个包含四个单精度值的向量。然后我们使用 `addps`（意为“add packed single precision”）来相加这两个向量；结果向量进入 `xmm0`，然后被传输到内存。接着我们使用函数 `printspfp` 打印结果。在 `printspfp` 函数中，我们使用 `movss`（意为“move scalar single precision”）将每个值从内存复制到 `xmm` 寄存器。由于 `printf` 期望双精度浮点参数，我们使用指令 `cvtss2sd`（意为“convert scalar single to scalar double”）将单精度浮点数转换为双精度。

接下来，我们相加两个双精度值。该过程与相加单精度数类似，但对于双精度，我们使用 `movupd` 和 `addpd`。用于打印双精度的 `printdpfp` 函数稍微简单一些。我们只有一个包含两个元素的向量，并且因为我们已经在使用双精度，所以无需转换向量。

图 28-1 显示了输出结果。

![../images/483996_1_En_28_Chapter/483996_1_En_28_Fig1_HTML.jpg](img/483996_1_En_28_Fig1_HTML.jpg)

**图 28-1**

`sse_unaligned.asm` 的输出结果

## 对齐示例

清单 28-2 展示了如何相加两个向量。

```
; sse_aligned.asm
extern printf
section .data
dummy   db      13
align 16
spvector1 dd    1.1
dd    2.2
dd    3.3
dd    4.4
spvector2 dd    1.1
dd    2.2
dd    3.3
dd    4.4
dpvector1 dq    1.1
dq    2.2
dpvector2 dq    3.3
dq    4.4
fmt1 db "单精度向量 1: %f, %f, %f, %f",10,0
fmt2 db "单精度向量 2: %f, %f, %f, %f",10,0
fmt3 db "单精度向量 1 和向量 2 之和:"
db " %f, %f, %f, %f",10,0
fmt4 db "双精度向量 1: %f, %f",10,0
fmt5 db "双精度向量 2: %f, %f",10,0
fmt6 db "双精度向量 1 和向量 2 之和:"
db " %f, %f",10,0
section .bss
alignb 16
spvector_res resd 4
dpvector_res resq 4
section .text
global main
main:
push  rbp
mov   rbp,rsp
; 相加两个单精度浮点向量
mov   rsi,spvector1
mov   rdi,fmt1
call  printspfp
mov   rsi,spvector2
mov   rdi,fmt2
call  printspfp
movaps     xmm0, [spvector1]
addps      xmm0, [spvector2]
movaps     [spvector_res], xmm0
mov        rsi,spvector_res
mov        rdi,fmt3
call       printspfp
; 相加两个双精度浮点向量
mov        rsi,dpvector1
mov        rdi,fmt4
call       printdpfp
mov        rsi,dpvector2
mov        rdi,fmt5
call       printdpfp
movapd     xmm0, [dpvector1]
addpd      xmm0, [dpvector2]
movapd     [dpvector_res], xmm0
mov        rsi,dpvector_res
mov        rdi,fmt6
call       printdpfp
; 退出
mov   rsp,rbp
pop   rbp        ; 撤销开头的 push 操作
ret
printspfp:
push  rbp
mov   rbp,rsp
movss      xmm0, [rsi]
cvtss2sd   xmm0,xmm0  ;printf 期望双精度参数
movss      xmm1, [rsi+4]
cvtss2sd   xmm1,xmm1
movss      xmm2, [rsi+8]
cvtss2sd   xmm2,xmm2
movss      xmm3, [rsi+12]
cvtss2sd   xmm3,xmm3
mov        rax,4; 四个浮点数
call printf
leave
ret
printdpfp:
push  rbp
mov   rbp,rsp
movsd      xmm0, [rsi]
movsd      xmm1, [rsi+8]
mov        rax,2; 两个浮点数
call printf
leave
ret
清单 28-2
sse_aligned.asm
```

这里我们创建了一个 `dummy` 变量，以确保内存不是 16 字节对齐的。然后我们在 `section .data` 中使用 NASM 汇编器指令 `align 16`，在 `section .bss` 中使用指令 `alignb 16`。你需要在每个需要对齐的数据块之前添加这些汇编器指令。

SSE 指令与非对齐版本略有不同。我们使用 `movaps`（意为“move aligned packed single precision”）将数据从内存复制到 `xmm0`。然后我们可以立即将内存中的打包数与 `xmm0` 中的值相加。这与非对齐版本不同，在非对齐版本中，我们必须先将两个值放入 `xmm` 寄存器。如果我们在非对齐示例中添加 `dummy` 变量，并尝试使用 `movaps` 代替 `movups` 并将内存变量作为第二个操作数，我们就有可能遇到运行时段错误。试一试！

寄存器 `xmm0` 包含结果和向量，其中有四个单精度值。然后我们使用函数 `printspfp` 打印结果。在 `printspfp` 函数中，我们调用内存中的每个值并将它们放入 `xmm` 寄存器。由于 `printf` 期望双精度浮点参数，我们使用指令 `cvtss2sd`（“convert scalar single to scalar double”）将单精度浮点数转换为双精度。

接下来，我们使用双精度值。该过程与使用单精度类似，但对于双精度值，我们使用 `movapd` 和 `addpd`。

图 28-2 显示了对齐示例的输出结果。

![../images/483996_1_En_28_Chapter/483996_1_En_28_Fig2_HTML.jpg](img/483996_1_En_28_Fig2_HTML.jpg)

**图 28-2**

`sse_aligned.asm` 的输出结果

图 28-3 展示了非对齐示例，其中添加了 `dummy` 变量作为 `movaps` 的第二个操作数。

## SSE 打包整数

上一章中，我们使用了浮点数值和指令。SSE 还提供了大量用于操作整数的指令，与上一章类似，我们将介绍几条指令，帮助您入门。

### 用于整数的 SSE 指令

清单 29-1 显示了一个示例程序。

```
; sse_integer.asm
extern printf
section .data
dummy   db      13
align 16
pdivector1 dd    1
dd    2
dd    3
dd    4
pdivector2 dd    5
dd    6
dd    7
dd    8
fmt1 db "Packed Integer Vector 1: %d, %d, %d, %d",10,0
fmt2 db "Packed Integer Vector 2: %d, %d, %d, %d",10,0
fmt3 db "Sum Vector: %d, %d, %d, %d",10,0
fmt4 db "Reverse of Sum Vector: %d, %d, %d, %d",10,0
section .bss
alignb 16
pdivector_res   resd 4
pdivector_other resd 4
section .text
global main
main:
push  rbp
mov   rbp,rsp
; print vector 1
mov   rsi,pdivector1
mov   rdi,fmt1
call  printpdi
; print vector 2
mov   rsi,pdivector2
mov   rdi,fmt2
call  printpdi
; add 2 aligned double int vectors
movdqa     xmm0, [pdivector1]
paddd      xmm0, [pdivector2]
; store the result in memory
movdqa     [pdivector_res], xmm0
; print the vector in memory
mov   rsi,pdivector_res
mov   rdi,fmt3
call  printpdi
; copy the memory vector to xmm3
movdqa xmm3,[pdivector_res]
; extract the packed values from xmm3
pextrd eax, xmm3, 0
pextrd ebx, xmm3, 1
pextrd ecx, xmm3, 2
pextrd edx, xmm3, 3
; insert in xmm0 in reverse order
pinsrd xmm0, eax, 3
pinsrd xmm0, ebx, 2
pinsrd xmm0, ecx, 1
pinsrd xmm0, edx, 0
; print the reversed vector
movdqa [pdivector_other], xmm0
mov   rsi,pdivector_other
mov   rdi,fmt4
call  printpdi
; exit
mov   rsp,rbp
pop   rbp
ret
;print function-----------------------------------------
printpdi:
push  rbp
mov   rbp,rsp
movdqa xmm0, [rsi]
; extract the packed values from xmm0
pextrd esi, xmm0,0
pextrd edx, xmm0,1
pextrd ecx, xmm0,2
pextrd r8d, xmm0,3
mov   rax,0; no floats
call  printf
leave
ret
```

清单 29-1 `sse_integer.asm`

### 代码分析

这里我们再次使用了两个向量，不过这次是整数值。我们使用 `movdqa` 指令将值复制到 `xmm` 寄存器中。该指令用于对齐数据。然后 `paddd` 将寄存器中的值相加，并将结果放入 `xmm0` 中。为了使用 `printf`，我们需要从 `xmm` 寄存器中提取整数值，并将它们放入“常规”寄存器中。根据调用约定，`printf` 将 `xmm` 寄存器视为浮点寄存器。如果我们不提取整数值，`printf` 会将 `xmm` 寄存器中的值视为浮点值，并打印出错误的值。对于提取和插入打包整数，我们使用 `pinsrd` 和 `pextrd`。我们还反转了一个向量，以展示如何将值插入到 `xmm` 寄存器的向量中。

`movd`、`padd`、`pinsr` 和 `pextr` 分别有用于字节、字、双字和四字的不同版本。

图 29-1 显示了输出结果。

![../images/483996_1_En_29_Chapter/483996_1_En_29_Fig1_HTML.jpg](img/483996_1_En_29_Fig1_HTML.jpg)

图 29-1 `sse_integer.asm` 输出结果

## 总结

在本章中，您了解了以下内容：

* 整数打包数据
* 用于插入和提取打包整数的指令
* 用于复制和相加打包整数的指令