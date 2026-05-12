# 31. 搜索字符

在本章中，我们将开始使用控制字节来帮助我们查找字符串中的特定字符。



## 确定字符串长度

在第一个示例中，我们将通过查找终止符 0 来确定字符串长度。

清单 31-1 展示了相关代码。

```
; sse_string_length.asm
extern printf
section .data
;template            0123456789abcdef0123456789abcdef0123456789abcd  e
;template            1234567890123456789012345678901234567890123456  7
string1 db    "The quick brown fox jumps over the lazy river.",0
fmt1 db       "This is our string: %s ",10,0
fmt2 db       "Our string is %d characters long.",10,0
section .bss
section .text
global main
main:
push  rbp
mov   rbp,rsp
mov   rdi, fmt1
mov   rsi, string1
xor   rax,rax
call  printf
mov   rdi, string1
call  pstrlen
mov   rdi, fmt2
mov   rsi, rax
xor   rax,rax
call  printf
leave
ret
;函数：计算字符串长度-------------------------
pstrlen:
push  rbp
mov   rbp,rsp
mov   rax,    -16         ; 避免后续修改
pxor  xmm0,  xmm0         ; 0（字符串结尾标志）
.not_found:
add          rax, 16      ; 避免后续修改 ZF 标志
; 执行 pcmpistri 指令后
pcmpistri    xmm0, [rdi + rax], 00001000b     ;'逐个相等'
jnz          .not_found   ; 找到 0 了吗？
add          rax, rcx     ; rcx 包含 0 的索引
inc          rax          ; 修正起始索引 0
leave
ret
清单 31-1
sse_string_length.asm
```

在程序开头，我们添加了两个注释模板，以便于进行字符计数。一个模板使用十进制编号（从 1 开始），另一个模板使用十六进制编号（从索引 0 开始）。

```
;template     1234567890123456789012345678901234567890123456  7
;template     0123456789abcdef0123456789abcdef0123456789abcd  e
string1 db   "The quick brown fox jumps over the lazy river.",0
```

首先，照常打印字符串。然后调用自定义的搜索函数 `pstrlen`。我们的函数 `pstrlen` 扫描第一个出现的零字节。指令 `pcmpistri` 每次分析 16 字节的数据块；我们使用 `rax` 作为块计数器。如果 `pcmpistri` 在当前块中检测到零字节，`ZF` 标志会被置位，并用于决定是否跳转。我们必须确保在评估跳转前递增 `rax` 不会影响 `ZF` 标志，因此需要在 `pcmpistri` 之前递增该标志。这就是为什么我们让 `rax` 从 -16 开始；这样我们就可以在使用 `pcmpistri` 之前增加 `rax`。请注意 `pxor` 指令；它是 xmm 寄存器的逻辑或指令。SIMD 拥有自己的逻辑指令！

控制字节的立即数包含 `00001000`，含义如下：

*   00 打包无符号字节
*   10 逐个相等
*   00 正极性
*   0 最低有效索引
*   0 保留

你可能会认为我们使用“相等任意”来查找任何 0 值。但实际上，我们使用的是“逐个相等”！这是为什么呢？

你需要知道，`pcmpistri` 会将 `rcx` 初始化为 16，即一个块中的字节数。如果找到匹配的字节，`pcmpistri` 会将匹配字节的索引复制到 `rcx` 中。如果没有找到匹配，`rcx` 将包含 16。

请查阅英特尔手册，特别是第 2B 卷。第 4.1.6 节“比较的有效/无效覆盖”解释了当一个块包含“无效”字节或超过字符串末尾的字节时会发生什么。

我们可以用下表来解释当前情况：

| **xmm0** | **内存** | **相等任意** | **逐个相等** |
| --- | --- | --- | --- |
| 无效 | 无效 | 强制为假 | 强制为真 |
| 无效 | 有效 | 强制为假 | 强制为假 |

我们这里的 `xmm0` 是无效的，因为它被初始化为包含 0 字节。当一个包含 0 字节的 16 字节块出现时，对于“相等任意”情况，`pcmpistri` 检测到 16 个字节中的一个包含 0。此时，`xmm0` 无效且内存也无效。然而，`pcmpistri` 被设计为在“相等任意”情况下“强制为假”。因此，`pcmpistri` 认为没有匹配，并在 `rcx` 中返回 16，导致计算出的字符串长度不正确。

但是当我们使用“逐个相等”时，`xmm0` 和之前一样无效，一旦 `pcmpistri` 读取到块中的终止 0 字节，它被设计为“强制为真”。0 字节的索引会记录在 `ecx` 中。而 `ecx` 中的该值可用于正确计算字符串的结尾。

一个注意事项：该程序以 16 字节块为单位读取数据。只要数据所在位置在分配给程序的内存空间内，这就是可行的。如果它试图读取超出允许内存边界的数据，程序将崩溃。你可以通过跟踪当前在内存页中的位置（大多数情况下，页面是 4K 字节的块）来避免这种情况，如果接近页面边界，则开始逐字节读取。这样你就永远不会意外地从允许的内存页跨越到另一个进程的内存页。我们没有实现这个功能，以免使解释和示例程序复杂化。但请注意，这种情况可能会发生。

图 31-1 展示了输出结果。如你所见，字符串长度包含了终止空字符。

![../images/483996_1_En_31_Chapter/483996_1_En_31_Fig1_HTML.jpg](img/483996_1_En_31_Fig1_HTML.jpg)

**图 31-1** `sse_string_length.asm` 的运行输出



## 字符串搜索

现在我们已经知道如何确定字符串长度，接下来让我们在字符串中进行一些搜索操作（参见清单 31-2）。

```
; sse_string_search.asm
extern printf
section .data
;模板          123456789012345678901234567890123456789012345  6
;模板          0123456789abcdef0123456789abcdef0123456789abc  d
string1 db   "the quick brown fox jumps over the lazy river",0
string2      db    "e",0
fmt1         db    "这是我们的字符串：%s ",10,0
fmt2         db    "第一个 '%s' 位于位置 %d。",10,0
fmt3         db    "最后一个 '%s' 位于位置 %d。",10,0
fmt4         db    "字符 '%s' 未出现！。",10,0
section .bss
section .text
global main
main:
push  rbp
mov   rbp,rsp
mov   rdi, fmt1
mov   rsi, string1
xor   rax,rax
call  printf
; 查找首次出现
mov   rdi, string1
mov   rsi, string2
call  pstrscan_f
cmp   rax,0
je    no_show
mov   rdi, fmt2
mov   rsi, string2
mov   rdx, rax
xor   rax,rax
call  printf
; 查找最后一次出现
mov   rdi, string1
mov   rsi, string2
call  pstrscan_l
mov   rdi, fmt3
mov   rsi, string2
mov   rdx, rax
xor   rax,rax
call  printf
jmp   exit
no_show:
mov   rdi, fmt4
mov   rsi, string2
xor   rax, rax
call  printf
exit:
leave
ret
;------ 查找首次出现 ----------------------
pstrscan_f:
push  rbp
mov   rbp,rsp
xor    rax, rax
pxor   xmm0, xmm0
pinsrb xmm0, [rsi],0
.block_loop:
pcmpistri  xmm0, [rdi + rax], 00000000b
jc    .found
jz    .none
add   rax, 16
jmp   .block_loop
.found:
add   rax, rcx            ; rcx 包含字符的位置
inc   rax                 ; 从 1 而不是 0 开始计数
leave
ret
.none:
xor   rax,rax             ; 未找到，返回 0
leave
ret
;------ 查找最后一次出现 ----------------------
pstrscan_l:
push  rbp
mov   rbp,rsp
push  rbx                 ; 被调用者保存
push  r12                 ; 被调用者保存
xor    rax, rax
pxor   xmm0, xmm0
pinsrb xmm0, [rsi],0
xor    r12,r12
.block_loop:
pcmpistri  xmm0, [rdi + rax], 01000000b
setz   bl
jc     .found
jz     .done
add    rax, 16
jmp    .block_loop
.found:
mov    r12, rax
add    r12, rcx    ; rcx 包含字符的位置
inc    r12
cmp    bl,1
je     .done
add    rax,16
jmp    .block_loop
pop r12                  ; 被调用者保存
pop rbx                  ; 被调用者保存
leave
ret
.done:
mov    rax,r12
pop r12                  ; 被调用者保存
pop rbx                  ; 被调用者保存
leave
ret
清单 31-2
sse_string_search.asm
```

在程序开头，我们在注释中添加了两个模板，以便于字符计数。

这里，`string1` 包含主字符串，`string2` 包含搜索参数。我们将搜索该参数的首次和最后一次出现。首先，我们打印字符串；然后调用自定义函数。我们有分别用于查找字符首次出现和最后一次出现的独立函数。函数 `pstrscan_f` 扫描搜索参数的首次出现。指令 `pcmpistri` 一次处理 16 字节的块；我们使用 `rax` 作为块计数器。我们使用 `pxor` 指令清除 `xmm0`。使用 `pinsrb`，我们将搜索参数放入 `xmm0` 的低字节（字节 0）。我们使用“相等任意”模式来查找出现，一旦找到出现，`rcx` 就指示当前 16 字节块中匹配字节的索引。如果在当前块中未找到出现，则值 16 被放入 `rcx`。通过 `jc`，我们检查是否 `CF=1`。如果是，则找到匹配；`rcx` 被加到 `rax` 中，`rax` 包含之前块中已筛选的字节数，然后返回 `rax`，并修正为从 1 而不是 0 开始计数。

如果 `CF=0`，我们通过 `jz` 检查是否已到达最后一个块。当检测到空字节时，`pcmpistri` 将 `ZF` 设置为 1，并且 `rax` 被清零，因为没有找到匹配。函数返回 0。

当然，我们没有进行任何错误检查；如果字符串没有以空字符结尾，可能会得到错误的结果。尝试删除字符串末尾的 0 并观察结果。

函数 `pstrscan_l` 扫描搜索参数的最后一个匹配。这比仅查找第一个匹配并退出要复杂得多。我们必须读取所有 16 字节块，并跟踪块中的最后一次出现位置。因此，即使找到了一个出现，我们也必须继续循环，直到找到终止空字符。为了监控终止空字符，一旦我们检测到空字符，就将寄存器 `bl` 设置为 1。寄存器 `r12` 用于记录最近一次匹配的索引。参见图 31-2。

![../images/483996_1_En_31_Chapter/483996_1_En_31_Fig2_HTML.jpg](img/483996_1_En_31_Fig2_HTML.jpg)

**图 31-2** `sse_string_search.asm` 的输出

## 本章小结

在本章中，你学习了以下内容：

- 使用 `pcmpistri` 扫描字符和字符串长度
- 解释在不同控制字节下 `pcmpistri` 的结果

## 字符串比较

在上一章中，我们使用了隐式长度的字符串，这意味着这些字符串由空字节终止。在本章中，我们将比较隐式长度的字符串和显式长度的字符串。



### 隐式长度

我们将不再匹配字符，而是寻找存在差异的字符。清单 32-1 展示了我们将要讨论的示例代码。

```
; sse_string2_imp.asm
; 比较隐式长度的字符串
extern printf
section .data
string1    db    "the quick brown fox jumps over the lazy"
db    " river",10,0
string2    db    "the quick brown fox jumps over the lazy"
db    " river",10,0
string3    db    "the quick brown fox jumps over the lazy
" dog",10,0
fmt1   db "字符串 1 和 2 相等。",10,0
fmt11  db "字符串 1 和 2 在第%i 个位置不同。",10,0
fmt2   db "字符串 2 和 3 相等。",10,0
fmt22  db "字符串 2 和 3 在第%i 个位置不同。",10,0
section .bss
section .text
global main
main:
push  rbp
mov   rbp,rsp
;首先打印字符串
mov   rdi, string1
xor   rax,rax
call  printf
mov   rdi, string2
xor   rax,rax
call  printf
mov   rdi, string3
xor   rax,rax
call  printf
; 比较字符串 1 和 2
mov   rdi, string1
mov   rsi, string2
call  pstrcmp
mov   rdi,fmt1
cmp   rax,0
je    eql1          ;字符串相等
mov   rdi,fmt11     ;字符串不相等
eql1:
mov   rsi, rax
xor   rax,rax
call  printf
; 比较字符串 2 和 3
mov   rdi, string2
mov   rsi, string3
call  pstrcmp
mov   rdi,fmt2
cmp   rax,0
je    eql2          ;字符串相等
mov   rdi,fmt22     ;字符串不相等
eql2:
mov   rsi, rax
xor   rax,rax
call  printf
; 退出
leave
ret
;字符串比较----------------------------------------------
pstrcmp:
push  rbp
mov   rbp,rsp
xor    rax, rax            ;
xor    rbx, rbx            ;
.loop: movdqu    xmm1, [rdi + rbx]
pcmpistri  xmm1, [rsi + rbx], 0x18 ; 逐个相等 | 负极性
jc         .differ
jz         .equal
add        rbx, 16
jmp        .loop
.differ:
mov rax,rbx
add rax,rcx    ;差异字符的位置
inc rax        ;因为索引从 0 开始
.equal:
leave
ret
清单 32-1
sse_string2_imp.asm
```

和往常一样，我们首先打印字符串；然后调用一个名为 `pstrcmp` 的函数来比较字符串。关键信息就在 `pstrcmp` 函数中。控制字节为 `0x18` 即 `00011000`，从右到左依次为：压缩整数字节、逐个相等、负极性，以及 `ecx`（它包含首次出现的索引）。`pcmpistri` 指令会用到多个标志位；你可以在英特尔手册中找到以下说明：

- `CFlag`：如果 `IntRes2` 等于零则重置；否则置位。
- `ZFlag`：如果 `xmm2`/`mem128` 中有任何字节/字为空则置位；否则重置。
- `SFlag`：如果 `xmm1` 中有任何字节/字为空则置位；否则重置。
- `OFlag`：`IntRes2[0]`。
- `AFlag`：重置。
- `PFlag`：重置。

在本例中，`pcmpistri` 会将每次匹配得到的值 1 放入 `IntRes1` 中的对应位置。当发现一个不同的字节时，`IntRes1` 的对应位置会写入零。随后形成 `IntRes2`，并对 `IntRes1` 应用负极性。`IntRes2` 在差异索引处将包含一个 1（负极性），因此 `IntRes2` 不会为零，且 `CF` 将被置为 1。循环随即中断，`pstrcmp` 将在 `rax` 中返回差异字符的位置。如果 `CF` 未置位，但 `pcmpistri` 检测到了终止零，则函数将在 `rax` 中返回 0。

图 32-1 展示了输出结果。

![../images/483996_1_En_32_Chapter/483996_1_En_32_Fig1_HTML.jpg](img/483996_1_En_32_Fig1_HTML.jpg)

图 32-1
sse_string2_imp.asm 输出结果



### 显式长度

大多数情况下，我们使用隐式长度的字符串，但清单 32-2 展示了一个使用显式长度字符串的示例。

```
; sse_string3_exp.asm
; 比较显式长度的字符串
extern printf
section .data
string1      db      "the quick brown fox jumps over the "
db      "lazy river"
string1Len equ $ - string1
string2      db      "the quick brown fox jumps over the "
db      "lazy river"
string2Len equ $ - string2
dummy  db "confuse the world"
string3      db      "the quick brown fox jumps over the "
db      "lazy dog"
string3Len equ $ - string3
fmt1  db "字符串 1 和 2 相等。",10,0
fmt11 db "字符串 1 和 2 在第%i 个位置不同。",10,0
fmt2  db "字符串 2 和 3 相等。",10,0
fmt22 db "字符串 2 和 3 在第%i 个位置不同。",10,0
section .bss
buffer resb 64
section .text
global main
main:
push  rbp
mov   rbp,rsp
; 比较字符串 1 和 2
mov      rdi, string1
mov      rsi, string2
mov      rdx, string1Len
mov      rcx, string2Len
call     pstrcmp
push     rax    ;将结果压栈以备后用
; 打印字符串 1 和 2 以及比较结果
;-------------------------------------------------------------
; 首先构造包含换行符和终止 0 的字符串
; 字符串 1
mov      rsi,string1
mov      rdi,buffer
mov      rcx,string1Len
rep      movsb
mov      byte[rdi],10 ; 向缓冲区添加换行符
inc      rdi          ; 向缓冲区添加终止 0
mov      byte[rdi],0
;打印
mov      rdi, buffer
xor      rax,rax
call     printf
; 字符串 2
mov      rsi,string2
mov      rdi,buffer
mov      rcx,string2Len
rep      movsb
mov      byte[rdi],10 ; 向缓冲区添加换行符
inc      rdi          ; 向缓冲区添加终止 0
mov      byte[rdi],0
;打印
mov      rdi, buffer
xor      rax,rax
call     printf
;-------------------------------------------------------------
; 现在打印比较结果
pop      rax     ;恢复返回值
mov      rdi,fmt1
cmp      rax,0
je       eql1
mov      rdi,fmt11
eql1:
mov      rsi, rax
xor      rax,rax
call     printf
;-------------------------------------------------------------
;-------------------------------------------------------------
; 比较字符串 2 和 3
mov      rdi, string2
mov      rsi, string3
mov      rdx, string2Len
mov      rcx, string3Len
call     pstrcmp
push     rax
; 打印字符串 3 和比较结果
;-------------------------------------------------------------
; 首先构造包含换行符和终止 0 的字符串
; 字符串 3
mov      rsi,string3
mov      rdi,buffer
mov      rcx,string3Len
rep      movsb
mov      byte[rdi],10 ; 向缓冲区添加换行符
inc      rdi          ; 向缓冲区添加终止 0
mov      byte[rdi],0
;打印
mov      rdi, buffer
xor      rax,rax
call     printf
;-------------------------------------------------------------
; 现在打印比较结果
pop      rax                  ; 恢复返回值
mov      rdi,fmt2
cmp      rax,0
je       eql2
mov      rdi,fmt22
eql2:
mov      rsi, rax
xor      rax,rax
call     printf
; 退出
leave
ret
;-------------------------------------------------------------
pstrcmp:
push   rbp
mov    rbp,rsp
xor     rbx, rbx
mov     rax,rdx         ;rax 包含第一个字符串的长度
mov     rdx,rcx         ;rdx 包含第二个字符串的长度
xor     rcx,rcx         ;rcx 作为索引
.loop:
movdqu      xmm1, [rdi + rbx]
pcmpestri xmm1, [rsi + rbx], 0x18 ; 逐字节相等|负极性
jc     .differ
jz     .equal
add    rbx, 16
sub    rax,16
sub    rdx,16
jmp    .loop
.differ:
mov    rax,rbx
add    rax,rcx     ; rcx 包含不同的位置
inc    rax         ; 因为计数器从 0 开始
jmp    exit
.equal:
xor    rax,rax
exit:
leave
ret
清单 32-2
sse_string3_exp.asm
```

如你所见，使用显式长度有时会使事情变得复杂。那么为什么要使用它呢？许多通信协议使用它，或者你的应用程序可能要求数据中包含 0。无论如何，我们必须提供字符串的长度。在我们的例子中，我们从 `section .data` 中的内存位置计算了字符串的长度。然而，`printf` 期望的是以零结尾的字符串。因此，在演示如何比较显式长度的字符串之后，我们在缓冲区中重建字符串，向缓冲区添加换行符和终止空字符，然后将缓冲区交给 `printf`。

现在来看比较函数 `pstrcmp`。第一个字符串的长度存入 `rax`，第二个字符串的长度存入 `rdx`。然后我们开始一个循环：将 16 字节块的地址加载到 `xmm1` 寄存器中，并调用 `pcmpestri`，控制字节与之前相同，为 `0x18`。接下来，让我们看看标志位；你可以在英特尔手册中找到以下内容：

*   `CFlag`：如果 `IntRes2` 等于零则复位；否则置位。
*   `ZFlag`：如果 `EDX` 的绝对值小于 16（8）则置位；否则复位。
*   `SFlag`：如果 `EAX` 的绝对值小于 16（8）则置位；否则复位。
*   `OFlag`：`IntRes2[0]`。
*   `AFlag`：复位。
*   `PFlag`：复位。

请注意，`pcmpestri` 和 `pcmpistri` 对 `ZF` 和 `SF` 的使用方式不同。`ZF` 不再表示终止空字符，而是在每次循环中递减 `rax` 和 `rdx`，当其中一个值小于 16 时，循环终止。

图 32-2 显示了输出结果。

![../images/483996_1_En_32_Chapter/483996_1_En_32_Fig2_HTML.jpg](img/483996_1_En_32_Fig2_HTML.jpg)

图 32-2
sse_string3_exp.asm 输出结果

## 总结

在本章中，你了解了以下内容：

*   隐式和显式字符串长度
*   负极性
*   使用标志位

