# 25. 有 ID 吗？

有时，了解处理器支持哪些功能是必要的。例如，在你的程序中，可以查找某个特定版本的 `SSE` 是否存在或缺失。在下一章中，我们将使用带有 `SSE` 指令的程序，因此我们需要首先查明我们的处理器支持哪个版本的 `SSE`。有一条指令可用于检查 CPU 特性：`cpuid`。

## 使用 `cpuid`

首先，需要将一个特定参数放入 `eax`，然后执行 `cpuid` 指令，最后检查 `ecx` 和 `edx` 中的返回值。实际上，`cpuid` 使用的是 32 位寄存器。

通过 `cpuid` 能获取的信息量是惊人的。请查阅英特尔手册（`https://software.intel.com/sites/default/files/managed/39/c5/325462-sdm-vol-1-2abcd-3abcd.pdf`）的第 2A 卷，查找 `cpuid` 指令。你会看到几张表格，它们展示了当你在 `eax` 中设置特定值后启动 `cpuid` 时，`ecx` 中的返回值。这仅仅是你能获取的部分信息；另一张表格则展示了 `edx` 中返回的信息。浏览英特尔手册以探索更多可能性。

下面我们来看一个查找 `SSE` 功能的示例，这在下一章中会用到。在英特尔手册中，你会发现可以通过 `ecx` 的第 0、19 和 20 位以及 `ecx` 的第 25 和 26 位来确定处理器实现了哪个版本的 `SSE`。

代码清单 25-1 展示了示例程序。

```
; cpu.asm
extern printf
section .data
fmt_no_sse db "此 CPU 不支持 SSE",10,0
fmt_sse42 db "此 CPU 支持 SSE 4.2",10,0
fmt_sse41 db "此 CPU 支持 SSE 4.1",10,0
fmt_ssse3 db "此 CPU 支持 SSSE 3",10,0
fmt_sse3 db "此 CPU 支持 SSE 3",10,0
fmt_sse2 db "此 CPU 支持 SSE 2",10,0
fmt_sse db "此 CPU 支持 SSE",10,0
section .bss
section .text
global main
main:
push rbp
mov   rbp,rsp
call cpu_sse    ;如果支持 sse 则 rax 返回 1，否则返回 0
leave
ret
cpu_sse:
push rbp
mov rbp,rsp
xor r12,r12         ;SSE 可用标志
mov eax,1           ;请求 CPU 功能标志
cpuid
;测试 SSE
test edx,2000000h           ;测试第 25 位 (SSE)
jz sse2                     ;SSE 可用
mov r12,1
xor rax,rax
mov rdi,fmt_sse
push rcx                    ;printf 会修改此值
push rdx                    ;保存 cpuid 结果
call printf
pop rdx
pop rcx
sse2:
test edx,4000000h           ;测试第 26 位 (SSE 2)
jz sse3                     ;SSE 2 可用
mov r12,1
xor rax,rax
mov rdi,fmt_sse2
push rcx                    ;printf 会修改此值
push rdx                    ;保存 cpuid 结果
call printf
pop rdx
pop rcx
sse3:
test ecx,1                  ;测试第 0 位 (SSE 3)
jz ssse3                    ;SSE 3 可用
mov r12,1
xor rax,rax
mov rdi,fmt_sse3
push rcx                    ;printf 会修改此值
call printf
pop rcx
ssse3:
test ecx,9h                 ;测试第 0 位 (SSE 3)
jz sse41                    ;SSE 3 可用
mov r12,1
xor rax,rax
mov rdi,fmt_ssse3
push rcx                    ;printf 会修改此值
call printf
pop rcx
sse41:
test ecx,80000h             ;测试第 19 位 (SSE 4.1)
jz sse42                    ;SSE 4.1 可用
mov r12,1
xor rax,rax
mov rdi,fmt_sse41
push rcx                    ;printf 会修改此值
call printf
pop rcx
sse42:
test ecx,100000h             ;测试第 20 位 (SSE 4.2)
jz wrapup                    ;SSE 4.2 可用
mov r12,1
xor rax,rax
mov rdi,fmt_sse42
push rcx                     ;printf 会修改此值
call printf
pop rcx
wrapup:
cmp r12,1
je sse_ok
mov rdi,fmt_no_sse
xor rax,rax
call printf                 ;如果不支持 SSE 则显示消息
jmp the_exit
sse_ok:
mov rax,r12                 ;返回 1，表示支持 sse
the_exit:
leave
ret
代码清单 25-1
cpu.asm
```

`main` 程序只调用了一个函数 `cpu_sse`，如果返回值为 1，则表示处理器支持某个版本的 `SSE`。如果返回值为 0，则表示该计算机上无法使用 `SSE`。在 `cpu_sse` 函数中，我们会查明支持哪些 `SSE` 版本。将 1 放入 `eax` 并执行指令 `cpuid`；如前所述，结果将返回到 `ecx` 和 `edx` 中。

## 使用 `test` 指令

`ecx` 和 `edx` 寄存器将通过 `test` 指令进行求值，该指令对两个操作数执行按位逻辑“与”运算。我们本可以使用 `cmp` 指令，但 `test` 具有性能优势。当然，你也可以使用 `bt` 指令（参见第 17 章）。

`test` 指令会根据测试结果设置 `SF`、`ZF` 和 `PF` 标志位。在英特尔手册中，`test` 指令的操作如下所示：

```
TEMP ← SRC1 AND SRC2;
SF ← MSB(TEMP);
IF TEMP = 0
THEN ZF ← 1;
ELSE ZF ← 0;
FI:
PF ← BitwiseXNOR(TEMP[0:7]);
CF ← 0;
OF ← 0;
(∗ AF 未定义 *)
```

在我们的案例中，重要的标志位是 `ZF`。如果 `ZF=0`，则结果非零；`SSE` 位为 1，CPU 支持该版本的 `SSE`。`jz` 指令用于判断 `ZF=1` 的情况，如果是，则不支持该 `SSE` 版本，执行跳转到下一部分。否则，程序打印一条确认消息。

在我们的示例中，执行 `cpuid` 后，我们测试 `edx`。`edx` 寄存器有 32 位，我们想知道第 25 位是否被置位，这意味着 CPU 支持 `SSE`（版本 1）。因此，`test` 指令的第二个操作数需要在第 25 位上为 1，其他位均为 0。请记住，最低位索引为 0，最高位索引为 31。二进制表示如下：

```
0000 0010 0000 0000 0000 0000 0000 0000
```

十六进制表示如下：

```
2000000h
```

请记住，你可以在互联网上找到大量二进制到十六进制的转换工具。

程序执行会“级联”进行，如果不支持任何 `SSE`，则 `r12` 将保持为 0。我们未使用返回值，但你可以检查返回值 `rax` 来确定是否支持任何 `SSE`。或者，你也可以修改程序以返回最高版本的 `SSE`。

图 25-1 显示了输出结果。

![../images/483996_1_En_25_Chapter/483996_1_En_25_Fig1_HTML.jpg](img/483996_1_En_25_Fig1_HTML.jpg)

图 25-1 `cpu_sse.asm` 的输出

你可以构建类似的函数来获取其他 CPU 信息，并根据返回的结果，选择在当前 CPU 上使用某些功能，而在其他 CPU 上使用另外的功能。

在后面的章节中，当我们讨论 `AVX` 时，我们将再次需要查明 CPU 是否支持 `AVX`。

## 总结

在本章中，你学习了以下内容：

*   如何使用 `cpuid` 查明 CPU 支持哪些功能
*   如何使用 `test` 指令处理位