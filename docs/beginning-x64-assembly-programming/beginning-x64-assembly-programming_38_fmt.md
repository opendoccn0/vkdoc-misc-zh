# 38. 性能优化

想必你也同意，许多 AVX 指令远非直观易懂，尤其是各种不同的掩码布局，使得代码难以阅读和理解。此外，位掩码有时以十六进制表示，因此你需要先将其转换为二进制才能看清其作用。

本章我们将证明，使用 AVX 指令可以显著提升性能，而且在许多情况下，使用 AVX 的投入是值得的。你可以在[`https://www.intel.com/content/dam/www/public/us/en/documents/white-papers/ia-32-ia-64-benchmark-code-execution-paper.pdf`](https://www.intel.com/content/dam/www/public/us/en/documents/white-papers/ia-32-ia-64-benchmark-code-execution-paper.pdf)找到一份关于基准测试代码的有趣白皮书。

在我们的示例中，将采用该白皮书中介绍的测量方法。

## 转置计算性能

在清单 38-1 所示的示例代码中，我们提供了两种计算转置矩阵的方法：一种使用“经典”汇编指令，另一种使用 AVX 指令。我们还添加了用于测量两种算法执行时间的代码。

```assembly
; transpose.asm
extern printf
section .data
fmt0   db    "4x4 双精度浮点矩阵转置",10,0
fmt1   db    10,"这是原始矩阵：",10,0
fmt2   db    10,"这是转置后的矩阵（顺序版本）：",10,0
fmt3   db    10,"这是转置后的矩阵（AVX 版本）：",10,0
fmt4   db    10,"循环次数：%d",10,0
fmt5   db    "顺序版本耗用周期数：%d",10,0
fmt6   db    "AVX 混洗版本耗用周期数：%d",10,0
align  32
matrix       dq     1.,     2.,     3.,     4.
dq     5.,     6.,     7.,     8.
dq     9.,    10.,    11.,    12.
dq    13.,    14.,    15.,    16.
loops  dq    10000
section .bss
alignb       32
transpose    resq        16
bahi_cy      resq   1  ;用于 AVX 版本的计时器
balo_cy      resq   1
eahi_cy      resq   1
ealo_cy      resq   1
bshi_cy      resq   1  ;用于顺序版本的计时器
bslo_cy      resq   1
eshi_cy      resq   1
eslo_cy      resq   1
section .text
global main
main:
push  rbp
mov   rbp,rsp
; 打印标题
mov   rdi, fmt0
call  printf
; 打印矩阵
mov   rdi,fmt1
call  printf
mov   rsi,matrix
call  printm4x4
; 顺序版本
; 计算转置
mov   rdi, matrix
mov   rsi, transpose
mov   rdx, [loops]
;开始测量周期数
cpuid
rdtsc
mov   [bshi_cy],edx
mov   [bslo_cy],eax
call seq_transpose
;停止测量周期数
rdtscp
mov   [eshi_cy],edx
mov   [eslo_cy],eax
cpuid
;打印结果
mov   rdi,fmt2
call  printf
mov   rsi,transpose
call  printm4x4
; AVX 版本
; 计算转置
mov   rdi, matrix
mov   rsi, transpose
mov   rdx, [loops]
;开始测量周期数
cpuid
rdtsc
mov   [bahi_cy],edx
mov   [balo_cy],eax
call AVX_transpose
;停止测量周期数
rdtscp
mov   [eahi_cy],edx
mov   [ealo_cy],eax
cpuid
;打印结果
mov   rdi,fmt3
call  printf
mov   rsi,transpose
call  printm4x4
;打印循环次数
mov   rdi,fmt4
mov   rsi,[loops]
call  printf
;打印周期数
;顺序版本周期数
mov   rdx,[eslo_cy]
mov   rsi,[eshi_cy]
shl   rsi,32
or    rsi,rdx         ;rsi 包含结束时间
mov   r8,[bslo_cy]
mov   r9,[bshi_cy]
shl   r9,32
or    r9,r8           ;r9 包含开始时间
sub   rsi,r9          ;rsi 包含耗时
;打印计时结果
mov   rdi,fmt5
call  printf
;AVX 混合版本周期数
mov   rdx,[ealo_cy]
mov   rsi,[eahi_cy]
shl   rsi,32
or    rsi,rdx          ;rsi 包含结束时间
mov   r8,[balo_cy]
mov   r9,[bahi_cy]
shl   r9,32
or    r9,r8            ;r9 包含开始时间
sub   rsi,r9           ;rsi 包含耗时
;打印计时结果
mov   rdi,fmt6
call  printf
leave
ret
;-----------------------------------------------------
seq_transpose:
push  rbp
mov   rbp,rsp
.loopx:                     ; 循环次数
pxor     xmm0,xmm0
xor      r10,r10
xor      rax,rax
mov      r12,4
.loopo:
push  rcx
mov   r13,4
.loopi:
movsd  xmm0, [rdi+r10]
movsd  [rsi+rax], xmm0
add           r10,8
add           rax,32
dec           r13
jnz    .loopi
add    rax,8
xor    rax,10000000b    ;rax - 128
inc    rbx
dec    r12
jnz    .loopo
dec rdx
jnz .loopx
leave
ret
;---------------------------------------------------------------
AVX_transpose:
push  rbp
mov   rbp,rsp
.loopx:                    ; 循环次数
;加载矩阵到寄存器
vmovapd       ymm0,[rdi]    ;  1   2   3   4
vmovapd       ymm1,[rdi+32] ;  5   6   7   8
vmovapd       ymm2,[rdi+64] ;  9  10  11  12
vmovapd       ymm3,[rdi+96] ; 13  14  15  16
;混洗
vshufpd       ymm12,ymm0,ymm1, 0000b     ;  1   5   3   7
vshufpd       ymm13,ymm0,ymm1, 1111b     ;  2   6   4   8
vshufpd       ymm14,ymm2,ymm3, 0000b     ;  9  13  11  15
vshufpd       ymm15,ymm2,ymm3, 1111b     ; 10  14  12  16
;排列
vperm2f128    ymm0,ymm12,ymm14,     00100000b    ; 1   5   9  13
vperm2f128    ymm1,ymm13,ymm15,     00100000b    ; 2   6  10  14
vperm2f128    ymm2,ymm12,ymm14,     00110001b    ; 3   7  11  15
vperm2f128    ymm3,ymm13,ymm15,     00110001b    ; 4   8  12  16
;写入内存
vmovapd       [rsi],   ymm0
vmovapd       [rsi+32],ymm1
vmovapd       [rsi+64],ymm2
vmovapd       [rsi+96],ymm3
dec rdx
jnz .loopx
leave
ret
;---------------------------------------------------------------
printm4x4:
section .data
.fmt   db     "%f",9,"%f",9, "%f",9,"%f",10,0
section .text
push  rbp
mov   rbp,rsp
push   rbx               ;被调用者保存
push   r15         ;被调用者保存
mov           rdi,.fmt
mov           rcx,4
xor           rbx,rbx     ;行计数器
.loop:
movsd  xmm0, [rsi+rbx]
movsd  xmm1, [rsi+rbx+8]
movsd  xmm2, [rsi+rbx+16]
movsd  xmm3, [rsi+rbx+24]
mov          rax,4        ;四个浮点数
push       rcx    ;调用者保存
push       rsi    ;调用者保存

push       rdi    ;调用者保存
;如果需要，对齐栈
xor  r15,r15
test rsp,0fh       ;最后一位是 8（未对齐）？
setnz      r15b            ;未对齐则设置
shl  r15,3              ;乘以 8
sub  rsp,r15      ;减去 0 或 8
call   printf
add  rsp,r15        ;加上 0 或 8
pop  rdi
pop  rsi
pop  rcx
add  rbx,32      ;下一行
loop .loop
pop r15
pop rbx
leave
ret
```

在调用`transpose`函数之前，我们启动计时过程。现代处理器支持乱序执行代码，这可能导致指令在开始计时之前或停止计时之后被错误地执行。为避免这种情况，我们需要使用“序列化”指令，这些指令可以保证我们的计时指令只测量我们想要测量的内容。详细说明请参见之前的白皮书。可用于序列化的指令之一是`cpuid`。在使用`rdtsc`启动计时器之前，我们先执行`cpuid`。我们使用`rdtsc`将起始时间戳计数器的“低周期”写入寄存器`eax`，“高周期”写入`edx`；这些值存储在内存中。`rdtsc`指令使用这两个寄存器是出于历史原因：在 32 位处理器中，一个寄存器太小而无法容纳定时器计数。一个 32 位寄存器用于存放定时器计数值的低位部分，另一个寄存器用于存放高位部分。记录完起始计时器计数值后，我们执行要测量的代码，并使用`rdtscp`指令停止测量。结束时的“高周期”和“低周期”计数器再次存储到内存中，并再次执行`cpuid`以确保处理器不会推迟任何指令的执行。

我们使用 64 位处理器环境，因此将高时间戳值左移 32 位，然后通过`xor`将高时间戳值与低时间戳值组合，从而在 64 位寄存器中获得完整的时间戳。起始计数值与结束计数值之间的差值即为所使用的周期数。

函数`seq_transpose`使用“经典”指令，而函数`AVX_transpose`是上一章中的`transpose_shuffle4x4`函数。这些函数会按照变量`loops`中指定的次数大量执行。

图 38-1 显示了输出结果。

![../images/483996_1_En_38_Chapter/483996_1_En_38_Fig1_HTML.jpg](img/483996_1_En_38_Fig1_HTML.jpg)

**图 38-1**`transpose.asm`输出

可以看到，使用 AVX 指令极大地加速了处理过程。

英特尔有一卷专门介绍代码优化的手册：[`https://software.intel.com/sites/default/files/managed/9e/bc/64-ia-32-architectures-optimization-manual.pdf`](https://software.intel.com/sites/default/files/managed/9e/bc/64-ia-32-architectures-optimization-manual.pdf)。

这本手册包含大量关于提升汇编代码性能的有趣信息。搜索“处理端口 5 压力”（目前在第 14 章中介绍）。在该部分，您将找到多种针对 8×8 矩阵的转置算法版本以及不同指令的性能影响。在上一章中，我们演示了两种矩阵转置的方法：使用解包和使用混洗。英特尔手册更深入地探讨了该主题的细节；如果性能对您很重要，那里有很多宝藏等待发掘。

## 迹计算性能

下面是一个示例，说明 AVX 指令并不总是比“经典”汇编指令更快。该示例计算一个 8×8 矩阵的迹：

## trace.asm 程序示例分析

函数 `seq_trace` 顺序遍历矩阵，找到迹元素并求和。函数 `blend_trace` 是将第 36 章矩阵求逆代码中使用的迹函数从 4×4 扩展到 8×8 的版本，并使用 AVX 指令。运行此代码时，你会发现 `seq_trace` 比 `blend_trace` 快得多。

图 38-2 显示了输出结果。

![../images/483996_1_En_38_Chapter/483996_1_En_38_Fig2_HTML.jpg](img/483996_1_En_38_Fig2_HTML.jpg)

**图 38-2** `trace.asm` 的输出

如果你想了解更多关于优化的信息，请参考前述英特尔手册。这里还有另一个极好的资源：[`https://www.agner.org`](https://www.agner.org)。

## 本章小结

在本章中，你学习了以下内容：

- 测量和计算消耗的时钟周期
- AVX 可以显著加快处理速度
- AVX 并不适用于所有情况

```assembly
; trace.asm
extern printf
section .data
fmt0   db      "8x8 单精度浮点矩阵的迹",10,0
fmt1   db      10,"这是矩阵：",10,0
fmt2   db      10,"这是迹（顺序版本）：%f",10,0
fmt5   db      "这是迹（AVX blend 版本）：%f",10,0
fmt6   db      10,"这是转置矩阵：",10,0
fmt30  db      "顺序版本消耗的时钟周期数：%u",10,0
fmt31  db      "AVX blend 版本消耗的时钟周期数：%d",10,10,0
fmt4   db      10,"循环次数：%d",10,0
align  32
matrix dd 1.,     2.,     3.,     4.,     5.,     6.,     7.,     8.
dd 9.,     10.,    11.,    12.,    13.,    14.,    15.,    16.
dd 17.,    18.,    19.,    20.,    21.,    22.,    23.,    24.
dd 25.,    26.,    27.,    28.,    29.,    30.,    31.,    32.
dd 33.,    34.,    35.,    36.,    37.,    38.,    39.,    40.
dd 41.,    42.,    43.,    44.,    45.,    46.,    47.,    48.
dd 49.,    50.,    51.,    52.,    53.,    54.,    55.,    56.
dd 57.,    58.,    59.,    60.,    61.,    62.,    63.,    64.
loops  dq    1000
permps dd    0,1,4,5,2,3,6,7  ;用于 ymm 中 sp 值排列的掩码
section .bss
alignb       32
transpose    resq   16
trace        resq   1
bbhi_cy      resq   1
bblo_cy      resq   1
ebhi_cy      resq   1
eblo_cy      resq   1
bshi_cy      resq   1
bslo_cy      resq   1
eshi_cy      resq   1
eslo_cy      resq   1
section .text
global main
main:
push  rbp
mov   rbp,rsp
; 打印标题
mov    rdi, fmt0
call   printf
; 打印矩阵
mov    rdi,fmt1
call   printf
mov    rsi,matrix
call   printm8x8
; 顺序版本
; 计算迹
mov    rdi, matrix
mov    rsi, [loops]
; 开始测量时钟周期
cpuid
rdtsc
mov    [bshi_cy],edx
mov    [bslo_cy],eax
call   seq_trace
; 停止测量时钟周期
rdtscp
mov    [eshi_cy],edx
mov    [eslo_cy],eax
cpuid
;打印结果
mov    rdi, fmt2
mov    rax,1
call   printf
; BLEND 版本
; 计算迹
mov    rdi, matrix
mov    rsi, [loops]
; 开始测量时钟周期
cpuid
rdtsc
mov    [bbhi_cy],edx
mov    [bblo_cy],eax
call   blend_trace
; 停止测量时钟周期
rdtscp
mov    [ebhi_cy],edx
mov    [eblo_cy],eax
cpuid
;打印结果
mov    rdi, fmt5
mov    rax,1
call   printf
;打印循环次数
mov    rdi,fmt4
mov    rsi,[loops]
call   printf
;打印时钟周期数
;顺序版本消耗的时钟周期
mov    rdx,[eslo_cy]
mov    rsi,[eshi_cy]
shl    rsi,32
or     rsi,rdx
mov    r8,[bslo_cy]
mov    r9,[bshi_cy]
shl    r9,32
or     r9,r8
sub    rsi,r9        ;rsi 包含消耗的周期数
;打印
mov    rdi,fmt30
call printf
;AVX blend 版本消耗的时钟周期数
mov   rdx,[eblo_cy]
mov   rsi,[ebhi_cy]
shl   rsi,32
or    rsi,rdx
mov   r8,[bblo_cy]
mov   r9,[bbhi_cy]
shl   r9,32
or    r9,r8
sub   rsi,r9
;打印
mov   rdi,fmt31
call  printf
leave
ret
;--------------------------------------------------------------
seq_trace:
push  rbp
mov   rbp,rsp
.loop0:
pxor  xmm0,xmm0
mov   rcx,8
xor   rax,rax
xor   rbx,rbx
.loop:
addss xmm0, [rdi+rax]
add   rax,36   ;每行 32 字节
loop  .loop
cvtss2sd     xmm0,xmm0
dec          rsi
jnz          .loop0
leave
ret
;--------------------------------------------------------------
blend_trace:
push   rbp
mov     rbp,rsp
.loop:
;在内存中构建矩阵
vmovaps       ymm0, [rdi]
vmovaps       ymm1, [rdi+32]
vmovaps       ymm2, [rdi+64]
vmovaps       ymm3, [rdi+96]
vmovaps       ymm4, [rdi+128]
vmovaps       ymm5, [rdi+160]
vmovaps       ymm6, [rdi+192]
vmovaps       ymm7, [rdi+224]
vblendps      ymm0,ymm0,ymm1,00000010b
vblendps      ymm0,ymm0,ymm2,00000100b
vblendps      ymm0,ymm0,ymm3,00001000b
vblendps      ymm0,ymm0,ymm4,00010000b
vblendps      ymm0,ymm0,ymm5,00100000b
vblendps      ymm0,ymm0,ymm6,01000000b
vblendps      ymm0,ymm0,ymm7,10000000b
vhaddps       ymm0,ymm0,ymm0
vmovdqu       ymm1,[permps]
vpermps       ymm0,ymm1,ymm0
haddps        xmm0,xmm0
vextractps    r8d,xmm0,0
vextractps    r9d,xmm0,1
vmovd         xmm0,r8d
vmovd         xmm1,r9d
vaddss        xmm0,xmm0,xmm1
dec           rsi
jnz           .loop
cvtss2sd xmm0,xmm0
leave
ret
printm8x8:
section .data
.fmt db      "%.f,",9,"%.f,",9,"%.f,",9,"%.f,",9,"%.f,",9,"%.f,",9,"%.f,",9,"%.f",10,0
section .text
push  rbp
mov   rbp,rsp
push   rbx            ;被调用者保存
mov    rdi,.fmt
mov    rcx,8
xor    rbx,rbx    ;行计数器
vzeroall
.loop:
movss         xmm0, dword[rsi+rbx]
cvtss2sd    xmm0,xmm0
movss         xmm1, [rsi+rbx+4]
cvtss2sd    xmm1,xmm1
movss         xmm2, [rsi+rbx+8]
cvtss2sd    xmm2,xmm2

movss         xmm3, [rsi+rbx+12]
cvtss2sd    xmm3,xmm3
movss         xmm4, [rsi+rbx+16]
cvtss2sd    xmm4,xmm4
movss         xmm5, [rsi+rbx+20]
cvtss2sd    xmm5,xmm5
movss         xmm6, [rsi+rbx+24]
cvtss2sd    xmm6,xmm6
movss         xmm7, [rsi+rbx+28]
cvtss2sd    xmm7,xmm7
mov     rax,8 ; 8 个浮点数
push    rcx        ;调用者保存
push    rsi        ;调用者保存
push    rdi        ;调用者保存
;如有必要进行栈对齐
xor     r15,r15
test    rsp,0fh            ;最后一位是 8（未对齐）？
setnz   r15b               ;如果未对齐则设置
shl     r15,3          ;乘以 8
sub     rsp,r15        ;减去 0 或 8
call    printf
add     rsp,r15        ;加上 0 或 8
pop     rdi
pop     rsi
pop     rcx
add     rbx,32     ;下一行
loop    .loop
pop rbx     ;被调用者保存
leave
ret
```