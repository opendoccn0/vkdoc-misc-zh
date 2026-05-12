# 35. AVX

高级向量扩展（AVX）是 SSE 的扩展。SSE 提供了 16 个 `xmm` 寄存器，每个宽度为 128 位，而 AVX 提供了 16 个 `ymm` 寄存器，每个宽度为 256 位。每个 `ymm` 寄存器的低半部分实际上就是对应的 `xmm` 寄存器。这些 `xmm` 寄存器是 `ymm` 寄存器的别名。AVX-512 是进一步的扩展，提供了 32 个 `zmm` 寄存器，每个宽度为 512 位。

除了这些寄存器之外，AVX 扩展了 SSE 指令并提供了大量的额外新指令。在您仔细阅读本书中关于 SSE 的章节后，您会发现导航大量的 SSE 和 AVX 指令并不困难。

在本章中，我们将首先解释处理器支持哪个 AVX 版本，然后展示一个示例程序。



## 测试 AVX 支持

清单 35-1 展示了一个用于检测 CPU 是否支持 AVX 的程序。

```asm
; cpu_avx.asm
extern printf
section .data
fmt_noavx    db      "此 CPU 不支持 AVX。",10,0
fmt_avx      db      "此 CPU 支持 AVX。",10,0
fmt_noavx2   db      "此 CPU 不支持 AVX2。",10,0
fmt_avx2     db      "此 CPU 支持 AVX2。",10,0
fmt_noavx512 db      "此 CPU 不支持 AVX-512。",10,0
fmt_avx512   db      "此 CPU 支持 AVX-512。",10,0
section .bss
section .text
global main
main:
push  rbp
mov   rbp,rsp
call   cpu_sse       ; 如果支持 AVX，则在 rax 中返回 1，否则返回 0
leave
ret
cpu_sse:
push  rbp
mov   rbp,rsp
;test for avx
mov    eax,1         ; 请求 CPU 特性标志
cpuid
mov    eax,28        ; 测试 ecx 中的第 28 位
bt     ecx,eax
jnc    no_avx
xor    rax,rax
mov    rdi,fmt_avx
call   printf
;test for avx2
mov    eax,7         ; 请求 CPU 特性标志
mov    ecx,0
cpuid
mov    eax,5         ; 测试 ebx 中的第 5 位
bt     ebx,eax
jnc    the_exit
xor    rax,rax
mov    rdi,fmt_avx2
call   printf
;test for avx512 foundation
mov    eax,7         ; 请求 CPU 特性标志
mov    ecx,0
cpuid
mov    eax,16        ; 测试 ebx 中的第 16 位
bt     ebx,eax
jnc    no_avx512
xor    rax,rax
mov    rdi,fmt_avx512
call   printf
jmp    the_exit
no_avx:
mov    rdi,fmt_noavx
xor    rax,rax
call   printf        ; 如果 AVX 不可用，显示消息
xor    rax,rax       ; 返回 0，无 AVX
jmp    the_exit      ; 然后退出
no_avx2:
mov    rdi,fmt_noavx2
xor    rax,rax
call   printf        ; 如果 AVX2 不可用，显示消息
xor    rax,rax       ; 返回 0，无 AVX2
jmp    the_exit      ; 然后退出
no_avx512:
mov    rdi,fmt_noavx512
xor    rax,rax
call   printf        ; 如果 AVX-512 不可用，显示消息
xor    rax,rax       ; 返回 0，无 AVX-512
jmp    the_exit             ; 然后退出
the_exit:
leave
ret
清单 35-1
cpu_avx.asm
```

该程序与我们用于测试 SSE 支持的程序类似，但现在我们需要查找 AVX 标志。因此，这里没有什么特别之处；有关要使用哪些寄存器以及可以检索哪些信息的更多详细信息，请参阅 Intel 手册第 2 卷中关于`cpuid`的章节。

图 35-1 显示了输出结果。

![../images/483996_1_En_35_Chapter/483996_1_En_35_Fig1_HTML.jpg](img/483996_1_En_35_Fig1_HTML.jpg)

图 35-1

`cpu_avx.asm` 输出

## AVX 程序示例

清单 35-2 改编自第 28 章中的 SSE 非对齐示例。

```asm
; avx_unaligned.asm
extern printf
section .data
spvector1     dd    1.1
dd    2.1
dd    3.1
dd    4.1
dd    5.1
dd    6.1
dd    7.1
dd    8.1
spvector2     dd    1.2
dd    1.2
dd    3.2
dd    4.2
dd    5.2
dd    6.2
dd    7.2
dd    8.2
dpvector1     dq    1.1
dq    2.2
dq    3.3
dq    4.4
dpvector2     dq    5.5
dq    6.6
dq    7.7
dq    8.8
fmt1   db     "单精度向量 1:",10,0
fmt2   db     10,"单精度向量 2:",10,0
fmt3   db     10,"单精度向量 1 与向量 2 之和:",10,0
fmt4   db     10,"双精度向量 1:",10,0
fmt5   db     10,"双精度向量 2:",10,0
fmt6   db     10,"双精度向量 1 与向量 2 之和:",10,0
section .bss
spvector_res  resd   8
dpvector_res  resq   4
section .text
global main
main:
push  rbp
mov   rbp,rsp
;SINGLE PRECISION FLOATING POINT VECTORS
;load vector1 in the register ymm0
vmovups       ymm0, [spvector1]
;extract ymm0
vextractf128  xmm2,ymm0,0    ;first part of ymm0
vextractf128  xmm2,ymm0,1    ;second part of ymm0
;load vector2 in the register ymm1
vmovups       ymm1, [spvector2]
;extract ymm1
vextractf128  xmm2,ymm1,0
vextractf128  xmm2,ymm1,1
;add 2 single precision floating point vectors
vaddps        ymm2,ymm0,ymm1
vmovups [spvector_res],ymm2
;print the vectors
mov    rdi,fmt1
call   printf
mov    rsi,spvector1
call   printspfpv
mov    rdi,fmt2
call   printf
mov    rsi,spvector2
call   printspfpv
mov    rdi,fmt3
call   printf
mov    rsi,spvector_res
call   printspfpv
;DOUBLE PRECISION FLOATING POINT VECTORS
;load vector1 in the register ymm0
vmovups       ymm0, [dpvector1]
;extract ymm0
vextractf128  xmm2,ymm0,0    ;first part of ymm0
vextractf128  xmm2,ymm0,1    ;second part of ymm0
;load vector2 in the register ymm1
vmovups       ymm1, [dpvector2]
;extract ymm1
vextractf128  xmm2,ymm1,0
vextractf128  xmm2,ymm1,1
; add 2 double precision floating point vectors
vaddpd        ymm2,ymm0,ymm1
vmovupd       [dpvector_res],ymm2
;print the vectors
mov    rdi,fmt4
call   printf
mov    rsi,dpvector1
call   printdpfpv
mov    rdi,fmt5
call   printf
mov    rsi,dpvector2
call   printdpfpv
mov    rdi,fmt6
call   printf
mov    rsi,dpvector_res
call   printdpfpv
leave
ret
printspfpv:
section .data
.NL   db    10,0
.fmt1       db    "%.1f,  ",0
section .text
push   rbp
mov    rbp,rsp
push       rcx
push       rbx
mov        rcx,8
mov        rbx,0
mov        rax,1
.loop:
movss      xmm0,[rsi+rbx]
cvtss2sd   xmm0,xmm0
mov        rdi,.fmt1
push       rsi
push       rcx
call       printf
pop        rcx
pop        rsi
add        rbx,4
loop       .loop
xor        rax,rax
mov        rdi,.NL
call       printf
pop        rbx
pop        rcx
leave
ret
printdpfpv:
section .data
.NL  db    10,0
.fmt db    "%.1f,  %.1f,  %.1f,  %.1f",0
section .text
push   rbp
mov    rbp,rsp
mov    rdi,.fmt
mov    rax,4  ; 四个浮点数
call   printf
mov    rdi,.NL
call   printf
leave
ret
清单 35-2
avx_unaligned.asm
```

在这个程序中，我们使用了 256 位的`ymm`寄存器以及一些新的指令。例如，我们使用`vmovups`将非对齐数据放入`ymm`寄存器。我们使用 SASM 来查看寄存器。执行`vmovups`指令后，`ymm0`包含以下内容：

```
{0x4083333340466666400666663f8ccccd,0x4101999a40e3333340c3333340a33333}
```

转换为十进制后如下所示：

```
{4.1  3.1  2.1  1.1  ,   8.1  7.1  6.1  5.1}
```

请注意值的存储位置，这可能会让人感到困惑。

仅出于演示目的，我们从`ymm`寄存器中提取数据，并使用`vextractf128`一次将打包的浮点值从`ymm0`取出 128 位存入`xmm2`。你可以使用`extractps`进一步提取浮点值并将其存储到通用寄存器中。

新指令有三个操作数，如下所示：

```
vaddps ymm2,ymm0,ymm1
```

将`ymm1`加到`ymm0`上，并将结果存储在`ymm2`中。

打印函数的作用是：从内存中将值加载到`xmm`寄存器，在必要时将单精度转换为双精度，然后调用`printf`。

图 35-2 显示了输出结果。

![../images/483996_1_En_35_Chapter/483996_1_En_35_Fig2_HTML.jpg](img/483996_1_En_35_Fig2_HTML.jpg)

图 35-2

`avx_unaligned.asm` 输出

## 总结

在本章中，你学习了以下内容：

- 如何确定 CPU 对 AVX 的支持
- AVX 使用 16 个 256 位的`ymm`寄存器
- 128 位的`xmm`寄存器是`ymm`寄存器的别名
- 如何从`ymm`寄存器中提取值

