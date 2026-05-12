# 36. AVX 矩阵运算

与其汇总大量可能有趣的 AVX 指令，不如让我们看看一些使用 AVX 的矩阵运算。本章篇幅较长，包含几页代码；很多内容会看起来很熟悉，但我们将在此介绍几条新指令。

我们将展示矩阵乘法和矩阵求逆。在下一章中，我们将展示如何对矩阵进行转置。

## 矩阵代码示例

清单 36-1 展示了示例代码。


```asm
; matrix4x4.asm
extern printf
section .data
fmt0   db    10,"4x4 双精度浮点矩阵",10,0
fmt1   db    10,"这是矩阵 A：",10,0
fmt2   db    10,"这是矩阵 B：",10,0
fmt3   db    10,"这是矩阵 A x 矩阵 B：",10,0
fmt4   db    10,"这是矩阵 C：",10,0
fmt5   db    10,"这是矩阵 C 的逆矩阵：",10,0
fmt6   db    10,"证明：矩阵 C x 逆矩阵 =",10,0
fmt7   db    10,"这是矩阵 S：",10,0
fmt8   db    10,"这是矩阵 S 的逆矩阵：",10,0
fmt9   db    10,"证明：矩阵 S x 逆矩阵 =",10,0
fmt10  db    10,"该矩阵是奇异的！",10,10,0
align 32
matrixA     dq     1.,  3.,  5.,  7.
dq     9., 11., 13., 15.
dq    17., 19., 21., 23.
dq    25., 27., 29., 31.
matrixB     dq     2.,  4.,  6.,  8.
dq    10., 12., 14., 16.
dq    18., 20., 22., 24.
dq    26., 28., 30., 32.
matrixC     dq     2.,          11.,        21.,      37.
dq     3.,          13.,        23.,      41.
dq     5.,          17.,        29.,      43.
dq     7.,          19.,        31.,      47.
matrixS     dq      1.,      2.,      3.,         4.
dq      5.,      6.,      7.,         8.
dq      9.,     10.,     11.,        12.
dq     13.,     14.,     15.,        16.
section .bss
alignb 32
product resq 16
inverse resq 16
section .text
global main
main:
push  rbp
mov   rbp,rsp
; 打印标题
mov    rdi, fmt0
call   printf
; 打印矩阵 A
mov    rdi,fmt1
call   printf
mov    rsi,matrixA
call   printm4x4
; 打印矩阵 B
mov    rdi,fmt2
call   printf
mov    rsi,matrixB
call   printm4x4
; 计算矩阵 A x 矩阵 B 的乘积
mov    rdi,matrixA
mov    rsi,matrixB
mov    rdx,product
call   multi4x4
; 打印乘积
mov    rdi,fmt3
call   printf
mov    rsi,product
call   printm4x4
; 打印矩阵 C
mov    rdi,fmt4
call   printf
mov    rsi,matrixC
call   printm4x4
; 计算矩阵 C 的逆矩阵
mov    rdi,matrixC
mov    rsi,inverse
call   inverse4x4
cmp    rax,1
je     singular
; 打印逆矩阵
mov    rdi,fmt5
call   printf
mov    rsi,inverse
call   printm4x4
; 证明：矩阵 C 与逆矩阵相乘
mov    rsi,matrixC
mov    rdi,inverse
mov    rdx,product
call   multi4x4
; 打印证明结果
mov    rdi,fmt6
call   printf
mov    rsi,product
call   printm4x4
; 奇异矩阵
; 打印矩阵 S
mov    rdi,fmt7
call   printf
mov    rsi,matrixS
call   printm4x4
; 计算矩阵 S 的逆矩阵
mov    rdi,matrixS
mov    rsi,inverse
call   inverse4x4
cmp    rax,1
je     singular
; 打印逆矩阵
mov    rdi,fmt8
call   printf
mov    rsi,inverse
call   printm4x4
; 证明：矩阵 S 与逆矩阵相乘
mov    rsi,matrixS
mov    rdi,inverse
mov    rdx,product
call   multi4x4
; 打印证明结果
mov    rdi,fmt9
call   printf
mov    rsi,product
call   printm4x4
jmp    exit
singular:
; 打印错误信息
mov    rdi,fmt10
call printf
exit:
leave
ret
inverse4x4:
section .data
align 32
.identity    dq       1., 0., 0., 0.
dq       0., 1., 0., 0.
dq       0., 0., 1., 0.
dq       0., 0., 0., 1.
.minus_mask  dq      8000000000000000h
.size        dq      4                 ;4 x 4 矩阵
.one         dq      1.0
.two         dq      2.0
.three       dq      3.0
.four        dq      4.0
section .bss
alignb 32
.matrix1 resq 16          ;中间矩阵
.matrix2 resq 16          ;中间矩阵
.matrix3 resq 16          ;中间矩阵
.matrix4 resq 16          ;中间矩阵
.matrixI resq 16
.mxcsr resd 1      ;用于检查除零
section .text
push  rbp
mov   rbp,rsp
push   rsi         ;保存逆矩阵地址
vzeroall           ;清除所有 ymm 寄存器
; 计算中间矩阵
; 计算中间矩阵 2
; rdi 包含原始矩阵地址
mov    rsi,rdi
mov    rdx,.matrix2
push   rdi
call   multi4x4
pop    rdi
; 计算中间矩阵 3
mov    rsi,.matrix2
mov    rdx,.matrix3
push   rdi
call   multi4x4
pop    rdi
; 计算中间矩阵 4
mov    rsi,.matrix3
mov    rdx,.matrix4
push   rdi
call   multi4x4
pop    rdi
;计算迹
;计算迹 1
mov    rsi,[.size]
call   vtrace
movsd  xmm8,xmm0    ;迹 1 存于 xmm8
;计算迹 2
push   rdi            ; 保存原始矩阵地址
mov    rdi,.matrix2
mov    rsi,[.size]
call   vtrace
movsd xmm9,xmm0   ;迹 2 存于 xmm9
;计算迹 3
mov    rdi,.matrix3
mov    rsi,[.size]
call   vtrace
movsd  xmm10,xmm0   ;迹 3 存于 xmm10
;计算迹 4
mov    rdi,.matrix4
mov    rsi,[.size]
call   vtrace
movsd  xmm11,xmm0   ;迹 4 存于 xmm11
; 计算系数
; 计算系数 p1
; p1 = -s1
vxorpd        xmm12,xmm8,[.minus_mask] ;p1 存于 xmm12
; 计算系数 p2
; p2 = -1/2 * (p1 * s1 + s2)
movsd         xmm13,xmm12   ;将 p1 复制到 xmm13
vfmadd213sd   xmm13,xmm8,xmm9 ;xmm13=xmm13*xmm8+xmm9
vxorpd        xmm13,xmm13,[.minus_mask]
divsd         xmm13,[.two] ;除以 2，p2 存于 xmm13
; 计算系数 p3
; p3 = -1/3 * (p2 * s1 + p1 * s2 + s3)
movsd         xmm14,xmm12               ;将 p1 复制到 xmm14
vfmadd213sd   xmm14,xmm9,xmm10 ;p1*s2+s3;xmm14=xmm14*xmm9+xmm10
vfmadd231sd   xmm14,xmm13,xmm8 ;xmm14+p2*s1;xmm14=xmm14+xmm13*xmm8
vxorpd        xmm14,xmm14,[.minus_mask]
divsd         xmm14,[.three]             ;p3 存于 xmm14
; 计算系数 p4
; p4 = -1/4 * (p3 * s1 + p2 * s2 + p1 * s3 + s4)
movsd         xmm15,xmm12   ;将 p1 复制到 xmm15
vfmadd213sd   xmm15,xmm10,xmm11 ;p1*s3+s4;xmm15=xmm15*xmm10+xmm11
vfmadd231sd   xmm15,xmm13,xmm9 ;xmm15+p2*s2;xmm15=xmm15+xmm13*xmm9
vfmadd231sd   xmm15,xmm14,xmm8 ;xmm15+p3*s1;xmm15=xmm15+xmm14*xmm8
vxorpd        xmm15,xmm15,[.minus_mask]
divsd         xmm15,[.four]    ;p4 存于 xmm15
;用相应系数乘以矩阵
mov          rcx,[.size]
xor          rax,rax
vbroadcastsd       ymm1,xmm12 ; p1
vbroadcastsd       ymm2,xmm13 ; p2
vbroadcastsd       ymm3,xmm14 ; p3
pop rdi     ; 恢复原始矩阵地址
.loop1:
vmovapd            ymm0,[rdi+rax]
vmulpd             ymm0,ymm0,ymm2
vmovapd            [.matrix1+rax],ymm0
vmovapd            ymm0,[.matrix2+rax]
vmulpd             ymm0,ymm0,ymm1
vmovapd            [.matrix2+rax],ymm0
vmovapd            ymm0,[.identity+rax]
vmulpd             ymm0,ymm0,ymm3
vmovapd            [.matrixI+rax],ymm0
add                rax,32
loop               .loop1
;将四个矩阵相加，再乘以-1/p4
mov           rcx,[.size]
xor           rax,rax
;计算-1/p4
movsd         xmm0, [.one]
vdivsd        xmm0,xmm0,xmm15    ;1/p4
;检查除零
stmxcsr       [.mxcsr]
and          dword[.mxcsr],4
jnz           .singular
; 未发生除零
pop          rsi         ;重新调用逆矩阵地址
vxorpd       xmm0,xmm0,[.minus_mask]  ;-1/p4
vbroadcastsd ymm2,xmm0
;遍历行
.loop2:
;按行相加
vmovapd      ymm0,[.matrix1+rax]
vaddpd       ymm0, ymm0, [.matrix2+rax]
vaddpd       ymm0, ymm0, [.matrix3+rax]
vaddpd       ymm0, ymm0, [.matrixI+rax]
vmulpd       ymm0,ymm0,ymm2            ;该行乘以-1/p4
vmovapd      [rsi+rax],ymm0
add          rax,32
loop         .loop2
xor          rax,rax     ;返回 0，无错误
leave
ret
.singular:
mov          rax,1       ;返回 1，奇异矩阵
leave
ret
;------------------------------------------------------
; 迹计算
vtrace:
push  rbp
mov   rbp,rsp
;在内存中构建矩阵
vmovapd      ymm0, [rdi]
vmovapd      ymm1, [rdi+32]
vmovapd      ymm2, [rdi+64]
vmovapd      ymm3, [rdi+96]
vblendpd     ymm0,ymm0,ymm1,0010b
vblendpd     ymm0,ymm0,ymm2,0100b
vblendpd     ymm0,ymm0,ymm3,1000b
vhaddpd      ymm0,ymm0,ymm0
vpermpd      ymm0,ymm0,00100111b
haddpd       xmm0,xmm0
leave
ret
;------------------------------------------------------
printm4x4:
section .data
.fmt db      "%f",9,"%f",9, "%f",9,"%f",10,0
section .text
push  rbp
mov   rbp,rsp
push rbx           ;被调用者保存
push r15           ;被调用者保存
mov rdi,.fmt
mov rcx,4
xor rbx,rbx         ;行计数器
.loop:
movsd  xmm0, [rsi+rbx]
movsd  xmm1, [rsi+rbx+8]
movsd  xmm2, [rsi+rbx+16]
movsd  xmm3, [rsi+rbx+24]
mov    rax,4        ;四个浮点数
push   rcx                 ;调用者保存
push   rsi                 ;调用者保存
push   rdi                 ;调用者保存
;必要时对齐栈
xor r15,r15
test rsp,0xf        ;最低字节是 8（未对齐）？
setnz r15b          ;如果未对齐则设置
shl r15,3           ;乘以 8
sub rsp,r15         ;减 0 或 8
call   printf
add rsp,r15         ;加 0 或 8 以恢复 rsp
pop    rdi
pop    rsi
pop    rcx
add    rbx,32      ;下一行
loop   .loop
pop r15
pop rbx
leave
ret
;------------------------------------------------------
multi4x4:
push  rbp
mov   rbp,rsp
xor rax,rax
mov rcx,4
vzeroall            ;清零所有 ymm
.loop:
vmovapd      ymm0, [rsi]
vbroadcastsd ymm1,[rdi+rax]
vfmadd231pd  ymm12,ymm1,ymm0
vbroadcastsd ymm1,[rdi+32+rax]
vfmadd231pd  ymm13,ymm1,ymm0
vbroadcastsd ymm1,[rdi+64+rax]
vfmadd231pd  ymm14,ymm1,ymm0
vbroadcastsdymm1,[rdi+96+rax]
vfmadd231pd  ymm15,ymm1,ymm0
add rax,8    ;一个元素占 8 字节，64 位
add rsi,32   ;每行占 32 字节，256 位
loop .loop
;将结果移入内存，逐行存储
vmovapd      [rdx], ymm12
vmovapd      [rdx+32], ymm13
vmovapd      [rdx+64], ymm14
vmovapd      [rdx+96], ymm15
xor          rax,rax   ;返回值
leave
ret
列表 36-1
matrix4x4.asm
```

好的，作为高级文档工程师和翻译员，我将严格遵循您给出的注意事项和示例格式，将以下英文文本翻译成中文。


这段代码的精彩部分在于各个函数。`main` 函数负责初始化程序、调用函数以及打印输出。本例中使用的矩阵是 4×4 的双精度浮点矩阵。请注意矩阵需要 32 字节对齐；在 AVX 中，我们使用大小为 32 字节的 `ymm` 寄存器。我们将逐个函数分析这个程序。

## 矩阵打印：`printm4x4`

我们每次将矩阵的一行读入四个 `xmm` 寄存器，然后将多个寄存器压入栈中。这些寄存器将被 `printf` 修改，因此我们必须保存它们。接着，我们将栈对齐到 16 字节边界。在常规操作下，`rsp` 会以 8 字节边界对齐。为了将栈对齐到 16 字节边界，我们不能使用第 16 章中提到的 `and` 指令技巧。这是因为使用 `and` 指令时，我们无法确定 `rsp` 是否会被改变。而我们需要正确的栈指针，因为在 `printf` 之后需要弹出之前压入的寄存器。如果 `rsp` 被改变了，我们必须在弹出前将其恢复为先前的值；否则，将从栈中弹出错误的值。如果 `rsp` 没有被改变，则无需调整。

我们将使用 `test` 指令和 `0xf` 来验证栈的对齐情况。如果 `rsp` 的最后一个十六进制数字是 `0`，那么 `rsp` 就是 16 字节对齐的。如果最后一个数字包含除 0 以外的任何值，那么最后的半个字节中至少会有一个比特位被设置为 1。`test` 指令类似于 `and` 指令。如果 `rsp` 的最后半个字节中有一个或多个比特位被置 1，则比较结果非零，零标志 `ZF` 将被清除。`setnz`（非零则设置）指令读取零标志 (`ZF`)，如果 `ZF` 未被设置，`setnz` 会将 `0000 0001` 放入 `r15b` 中。如果发生这种情况，意味着 `rsp` 没有 16 字节对齐，我们将减去 8 使其对齐到 16 字节边界。我们将 `r15b` 左移三次得到十进制值 8 并执行减法。在 `printf` 执行完毕后，我们通过将 `r15` 加回到 `rsp` 来恢复正确的栈地址，即，如果之前需要对齐则加 8，如果无需对齐则加 0。此时栈恢复到对齐操作之前的位置，我们就可以弹出寄存器了。

## 矩阵乘法：`multi4x4`

在示例代码以及随后的解释中，我们将使用以下两个矩阵：

![$$ A=\left[\begin{array}{cccc}1&amp; 3&amp; 5&amp; 7\\ {}9&amp; 11&amp; 13&amp; 15\\ {}17&amp; 19&amp; 21&amp; 23\\ {}25&amp; 27&amp; 29&amp; 31\end{array}\right] $$](images/483996_1_En_36_Chapter/483996_1_En_36_Chapter_TeX_IEq1.png)     ![$$ B=\left[\begin{array}{cccc}2&amp; 4&amp; 6&amp; 8\\ {}10&amp; 12&amp; 14&amp; 16\\ {}18&amp; 20&amp; 22&amp; 24\\ {}26&amp; 28&amp; 30&amp; 32\end{array}\right] $$](images/483996_1_En_36_Chapter/483996_1_En_36_Chapter_TeX_IEq2.png)

如果你学过一些线性代数，你可能会学以下乘法方法：要得到矩阵 `C = AB` 的元素 `c[11]`，你需要计算：

![$$ {a}_{11}{b}_{11}+{a}_{12}{b}_{21}+{a}_{13}{b}_{31}+{a}_{14}{b}_{41} $$](img/483996_1_En_36_Chapter_TeX_Equa.png)

在我们的例子中，计算如下：

```
1x2 + 3x10 + 5x18 + 7x26 = 304
```

再举一个例子，元素 `c[32]` 的计算方式如下：

![$$ {a}_{31}{b}_{12}+{a}_{32}{b}_{22}+{a}_{33}{b}_{32}+{a}_{34}{b}_{42} $$](img/483996_1_En_36_Chapter_TeX_Equb.png)

在我们的例子中，计算如下：

```
17x4 + 19x12 + 21x20 + 23x28 = 1360
```

这种方法适用于手动计算；然而，我们将使用一种更适合计算机的方法。我们将使用 `ymm` 寄存器来保存累加值，并在后续循环中更新这些累加值。这里我们利用了 AVX 指令的强大功能。

首先，我们使用 `vzeroall` 将所有 `ymm` 寄存器清零。然后进入一个循环四次，每次处理 `matrixB` 中的一行。从 `matrixB` 加载一行四个双精度值到 `ymm0`。然后，从 `matrixA` 中顺序选取的列的一个值被广播到 `ymm1` 中。寄存器 `rax` 作为列计数器，列值的偏移量分别为 0、32、64 和 96。广播意味着所有四个四字（每个 8 字节）都将包含该值。然后，`ymm1` 中的值与 `ymm0` 中的值相乘，并累加到 `ymm12` 中。乘法和加法通过一条名为 `vfmadd231pd` 的指令完成，该指令代表“向量融合乘加打包双精度”。其中的 `231` 表示寄存器的使用方式。`vfmadd` 有多种变体（132、213、231），也有双精度和单精度的变体。我们使用了 231，这意味着将第二个操作数与第三个操作数相乘，然后与第一个操作数相加，并将结果放入第一个操作数中。对 `matrixA` 列的每一个列值都执行此操作，然后迭代继续；加载 `matrixB` 的下一行，然后重新开始计算。

用你喜欢的调试器一步步执行这个程序。观察寄存器 `ymm12`、`ymm13`、`ymm14` 和 `ymm15` 如何保存累加值，并最终得到乘积。你的调试器可能会以十六进制和小端格式显示 `ymm` 寄存器中的值。为了方便起见，以下是每一步发生的详细信息：

| `rdi` | `rsi` |
| --- | --- |
| 32 字节 | 32 字节 |
| --- | --- |
|   | 8 字节 | 8 字节 | 8 字节 | 8 字节 |   | 8 字节 | 8 字节 | 8 字节 | 8 字节 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| *0–31* | 1 | 3 | 5 | 7 | *0–31* | 2 | 4 | 6 | 8 |
| *32–63* | 9 | 11 | 13 | 15 | *32–63* | 10 | 12 | 14 | 16 |
| *64–95* | 17 | 19 | 21 | 23 | *64–95* | 18 | 20 | 22 | 24 |
| *96–127* | 25 | 27 | 29 | 31 | *96–127* | 26 | 28 | 30 | 32 |

以下是第一个循环：


这是根据指定格式规则处理后的 Markdown 内容。

| `*vmovapd ymm0, [rsi]*` | `ymm0` | 2 | 4 | 6 | 8 |
| `*vbroadcastsd ymm1,[rdi+0]*` | `ymm1` | 1 | 1 | 1 | 1 |
| `*vfmadd231pd ymm12,ymm1,ymm0*` | `ymm12` | 2 | 4 | 6 | 8 |
| `*vbroadcastsd ymm1,[rdi+32+0]*` | `ymm1` | 9 | 9 | 9 | 9 |
| `*vfmadd231pd ymm13,ymm1,ymm0*` | `ymm13` | 18 | 36 | 54 | 72 |
| `*vbroadcastsd ymm1,[rdi+64+0]*` | `ymm1` | 17 | 17 | 17 | 17 |
| `*vfmadd231pd ymm14,ymm1,ymm0*` | `ymm14` | 34 | 68 | 102 | 136 |
| `*vbroadcastsd ymm1,[rdi+96+0]*` | `ymm1` | 25 | 25 | 25 | 25 |
| `*vfmadd231pd ymm15,ymm1,ymm0*` | `ymm15` | 50 | 100 | 150 | 200 |

这里是第二个循环：

| `*vmovapd ymm0, [rsi+32]*` | `ymm0` | 10 | 12 | 14 | 16 |
| `*vbroadcastsd ymm1,[rdi+8]*` | `ymm1` | 3 | 3 | 3 | 3 |
| `*vfmadd231pd ymm12,ymm1,ymm0*` | `ymm12` | 32 | 40 | 48 | 56 |
| `*vbroadcastsd ymm1,[rdi+32+8]*` | `ymm1` | 11 | 11 | 11 | 11 |
| `*vfmadd231pd ymm13,ymm1,ymm0*` | `ymm13` | 128 | 168 | 208 | 248 |
| `*vbroadcastsd ymm1,[rdi+64+8]*` | `ymm1` | 19 | 19 | 19 | 19 |
| `*vfmadd231pd ymm14,ymm1,ymm0*` | `ymm14` | 224 | 296 | 368 | 440 |
| `*vbroadcastsd ymm1,[rdi+96+8]*` | `ymm1` | 27 | 27 | 27 | 27 |
| `*vfmadd231pd ymm15,ymm1,ymm0*` | `ymm15` | 320 | 424 | 528 | 632 |

这里是第三个循环：

| `*vmovapd ymm0, [rsi+32+32]*` | `ymm0` | 18 | 20 | 22 | 24 |
| `*vbroadcastsd ymm1,[rdi+8+8]*` | `ymm1` | 5 | 5 | 5 | 5 |
| `*vfmadd231pd ymm12,ymm1,ymm0*` | `ymm12` | 122 | 140 | 158 | 176 |
| `*vbroadcastsd ymm1,[rdi+32+8+8]*` | `ymm1` | 13 | 13 | 13 | 13 |
| `*vfmadd231pd ymm13,ymm1,ymm0*` | `ymm13` | 362 | 428 | 494 | 560 |
| `*vbroadcastsd ymm1,[rdi+64+8+8]*` | `ymm1` | 21 | 21 | 21 | 21 |
| `*vfmadd231pd ymm14,ymm1,ymm0*` | `ymm14` | 602 | 716 | 830 | 944 |
| `*vbroadcastsd ymm1,[rdi+96+8+8]*` | `ymm1` | 29 | 29 | 29 | 29 |
| `*vfmadd231pd ymm15,ymm1,ymm0*` | `ymm15` | 842 | 1004 | 1166 | 1328 |

这里是第四个也是最后一个循环：

| `*vmovapd ymm0, [rsi+32+32+32]*` | `ymm0` | 26 | 28 | 30 | 32 |
| `*vbroadcastsd ymm1,[rdi+8+8+8]*` | `ymm1` | 7 | 7 | 7 | 7 |
| `*vfmadd231pd ymm12,ymm1,ymm0*` | `ymm12` | 304 | 336 | 368 | 400 |
| `*vbroadcastsd ymm1,[rdi+32+8+8+8]*` | `ymm1` | 15 | 15 | 15 | 15 |
| `*vfmadd231pd ymm13,ymm1,ymm0*` | `ymm13` | 752 | 848 | 944 | 1040 |
| `*vbroadcastsd ymm1,[rdi+64+8+8+8]*` | `ymm1` | 23 | 23 | 23 | 23 |
| `*vfmadd231pd ymm14,ymm1,ymm0*` | `ymm14` | 1200 | 1360 | 1520 | 1680 |
| `*vbroadcastsd ymm1,[rdi+96+8+8+8]*` | `ymm1` | 31 | 31 | 31 | 31 |
| `*vfmadd231pd ymm15,ymm1,ymm0*` | `ymm15` | 1648 | 1872 | 2096 | 2320 |

## 矩阵求逆：Inverse4x4

数学家们已经开发出一系列算法来高效地计算矩阵的逆。我们的目的并非提供一个功能完备的求逆程序；我们只想演示如何使用 AVX。

我们将使用一种基于凯莱-哈密顿定理（关于特征多项式）的方法。这里有一个有趣的网站，提供了关于特征多项式的更多信息：[`http://www.mcs.csueastbay.edu/~malek/Class/Characteristic.pdf`](http://www.mcs.csueastbay.edu/%257Emalek/Class/Characteristic.pdf)。

### 凯莱-哈密顿定理

根据凯莱-哈密顿定理，对于矩阵 *A*，我们有以下公式：

![$$ {A}^n+{p}_1{A}^{n-1}+\cdots +{p}_{n-1}A+{p}_nI= 0 $$](img/483996_1_En_36_Chapter_TeX_Equc.png)

其中 *A*^(*n*) 是 *A* 的 n 次方。例如，*A*³ 是 *AAA*，即矩阵 *A* 与其自身相乘三次。*p* 是需要确定的系数，*I* 是单位矩阵，*0* 是零矩阵。

将前面的方程乘以 *A*^(−1)，除以 -*p*[*n*]，重新整理各项，即可得到逆矩阵的公式，如下所示：

![$$ \frac{1}{-{p}_n}\left[{A}^{n-1}+{p}_1{A}^{n-2}+\cdots +{p}_{n-2}A+{p}_{n-1}I\ \right]={A}^{-1} $$](images/483996_1_En_36_Chapter/483996_1_En_36_Chapter_TeX_Equd.png)

因此，为了求出矩阵 *A* 的逆，我们需要进行若干次矩阵乘法，并且需要一种方法来计算 *p* 的值。

对于一个 4×4 矩阵 *A*，我们有如下公式：

![$$ \frac{1}{-{p}_4}\left[{A}³+{p}_1{A}²+{p}_2A+{p}_3I\ \right]={A}^{-1} $$](images/483996_1_En_36_Chapter/483996_1_En_36_Chapter_TeX_Eque.png)

### Leverrier 算法

为了计算 *p* 系数，我们使用 Leverrier 算法，该算法也在 [`http://www.mcs.csueastbay.edu/~malek/Class/Characteristic.pdf`](http://www.mcs.csueastbay.edu/%257Emalek/Class/Characteristic.pdf) 中有介绍。首先，我们找出矩阵的迹，即从左上角到右下角的对角线元素之和。我们将矩阵 `A`^(`n`) 的迹记为 `s`[`n`]。

对于一个 4×4 矩阵 *A*，我们计算 *A* 的幂矩阵的迹，如下所示：

*   *A* 的 `s`[`1`]
*   *AA* 的 `s`[`2`]
*   *AAA* 的 `s`[`3`]
*   *AAAA* 的 `s`[`4`]

然后 Leverrier 算法给出了以下公式：

![$$ {p}_1=-{s}_1 $$](img/483996_1_En_36_Chapter_TeX_Equf.png)

![$$ {p}_2=-\frac{1}{2}\left({p}_1{s}_1+{s}_2\right) $$](img/483996_1_En_36_Chapter_TeX_Equg.png)

![$$ {p}_3=-\frac{1}{3}\left({p}_2{s}_1+{p}_1\ {s}_2+{s}_3\right) $$](img/483996_1_En_36_Chapter_TeX_Equh.png)

![$$ {p}_4=-\frac{1}{4}\left({p}_3{s}_1+{p}_2\ {s}_2+{p}_1{s}_3+{s}_4\right) $$](img/483996_1_En_36_Chapter_TeX_Equi.png)

很简单，对吧？当然，前提是要经过一些复杂的矩阵乘法来求得这些迹。

好的，作为高级文档工程师和翻译员，我理解您的要求。我将严格遵循注意事项，翻译给定的英文文本，保留所有 Markdown 格式、代码、链接和数学符号，并确保不遗漏任何内容。

以下是翻译结果：


### 代码

在我们的函数 `inverse4x4` 中，有一个独立的 `section .data`，我们在此存放单位矩阵和一些稍后会使用的变量。首先，我们计算幂等矩阵，并将它们存储在 `matrix2`、`matrix3` 和 `matrix4` 中。我们暂时还不会用到 `matrix1`。然后，我们对每个矩阵调用 `vtrace` 函数来计算迹。在 `vtrace` 函数中，我们首先在 ymm 寄存器（`ymm0`、`ymm1`、`ymm2`、`ymm3`）中构建矩阵，每个寄存器包含一行。接着，我们使用指令 `vblendpd`，该指令有四个操作数：两个源操作数、一个目标操作数和一个控制掩码。我们要提取第 2、3、4 行中的对角线元素，并将它们作为压缩值放入 `ymm0` 的索引 1、2、3 位置。在索引 0 的位置，我们保留 `ymm0` 的迹元素。

掩码决定了从源操作数中选择哪些压缩值。掩码中的 1 表示在该位置，从第二个源操作数中选择值。掩码中的 0 表示在该位置，从第一个源操作数中选择值。示意图概览见图 36-1，但请注意，在图中，我们以与位掩码索引相对应的方式显示寄存器中的值。在您的调试器中，您会看到 `ymm0` 中的位置是 a1、a0、a3、a2。

![../images/483996_1_En_36_Chapter/483996_1_En_36_Fig1_HTML.png](img/483996_1_En_36_Fig1_HTML.png)

图 36-1

混合掩码

在第一次迹运算中，混合后，`ymm0` 寄存器包含迹元素 2、13、29、47。您可以在 SASM 中验证这一点。不要被 `ymm0` 显示的值顺序（13、2、47、29）所迷惑。我们现在需要将这些值相加。这可以通过提取并简单相加轻松完成，但为了演示，我们将使用 AVX 指令。我们应用水平相加指令 `vhaddpd`。`ymm0` 随后包含 15、15、76、76，这是两个较低值的和与两个较高值的和。然后，我们使用掩码 00100111 执行置换指令 `vpermpd`。每两位的值从源操作数中选择一个值；有关说明，请参见图 36-2。现在，`ymm0` 的下半部分（即 `xmm0`）包含两个值，因此我们必须将它们相加才能得到迹。我们在 `xmm0` 上使用 `haddpd` 执行水平相加。我们将迹存储在 `xmm8`、`xmm9`、`xmm10` 和 `xmm11` 中供以后使用。

您不觉得这样求迹有点杀鸡用牛刀吗？我们之所以这样做，只是为了展示几个 AVX 指令以及如何使用掩码。

![../images/483996_1_En_36_Chapter/483996_1_En_36_Fig2_HTML.png](img/483996_1_En_36_Fig2_HTML.png)

图 36-2

置换掩码

当我们得到所有迹后，就可以计算 p 系数了。注意我们如何通过使用负数掩码和指令 `vxorpd` 来改变一个值的符号。我们使用 `vfmadd213sd` 和 `vfmadd231sd` 在一条指令中完成加法和乘法。指令 `vfmadd213sd` 表示将第一个和第二个操作数相乘，加上第三个操作数，并将结果放入第一个操作数。指令 `vfmadd231sd` 表示将第二个和第三个操作数相乘，加上第一个操作数，并将结果放入第一个操作数。Intel 手册中有一个类似的指令列表。请仔细研究它们。

当我们得到所有系数后，根据之前的公式，将 `matrix`、`matrix2`、`matrix3` 和 `matrixI` 与系数进行标量乘法。与 `matrix` 相乘的结果放入 `matrix1`。我们不再需要 `matrix4`，因此为节省内存，我们本可以使用 `inverse` 的空间作为临时内存，而不是 `matrix4`。

我们必须除以系数 *p*[4]，因此需要检查 *p*[4] 是否非零。在本例中，我们本可以在更早计算完 *p*[4] 后执行这个简单操作，但我们想展示如何使用 `mxcsr` 寄存器。我们在 `mxcsr` 中设置零除掩码位，并使用指令 `vdivsd` 执行除法。如果除法后 `mxcsr` 寄存器中的第三位（索引 2）被置位，那么我们就遇到了零除，矩阵是奇异的，无法求逆。在 `and` 指令中，我们使用了十进制数 `4`，即二进制的 `0000 0100`，因此我们确实是在检查第三位。如果遇到零除，我们退出程序，并在 `rax` 中返回 1 以向调用者发出错误信号。

当矩阵为奇异矩阵时，程序不会崩溃，因为在 `mxcsr` 寄存器中，零除默认是被屏蔽的。在您完成此代码的分析后，请注释掉检查零除的部分，看看会发生什么。

如果 *p*[4] 非零，我们将四个矩阵相加，并将结果与 `-1/`*p*[4] 进行标量乘法。我们在同一个循环中完成加法和乘法。一切顺利的话，我们就得到了逆矩阵，并在 `rax` 中返回 0 给调用者。

图 36-3 显示了输出。

![../images/483996_1_En_36_Chapter/483996_1_En_36_Fig3_HTML.jpg](img/483996_1_En_36_Fig3_HTML.jpg)

图 36-3

`matrix4x4.asm` 的输出

## 总结

在本章中，您学习了以下内容：

-   AVX 矩阵运算
-   带三个操作数的 AVX 指令
-   AVX 融合乘法-加法运算
-   用于混合和置换的掩码的使用

