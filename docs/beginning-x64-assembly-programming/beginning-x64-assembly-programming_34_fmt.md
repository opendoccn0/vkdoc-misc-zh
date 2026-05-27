# 34. SSE 字符串掩码

既然我们已经了解了如何洗牌，接下来可以讨论字符串掩码了。

请记住，SSE 提供了两条使用掩码的字符串操作指令：`pcmpistrm` 和 `pcmpestrm`。我们将使用隐式长度指令。起初，使用掩码看起来可能很复杂，但一旦你掌握了窍门，就会明白掩码的强大功能。

## 搜索字符

清单 34-1、清单 34-4 和清单 34-3 展示了示例。

```
sse_string4: sse_string4.o print16b.o
gcc -o sse_string4 sse_string4.o print16b.o -no-pie
sse_string4.o: sse_string4.asm
nasm -f elf64 -g -F dwarf sse_string4.asm -l sse_string4.lst
printb: print16b.c
gcc -c print16b.c
清单 34-3
makefile
```

```
// print16b.c
#include <stdio.h>
#include <stdlib.h>
void print16b(long long n, int length){
long long s,c;
int i=0;
for (c = 15; c >= 16-length; c--)
{
s = n >> c;
if (s & 1)
printf("1");
else
printf("0");
}
}
清单 34-2
print16b.c
```

```assembly
; sse_string4.asm
; 查找字符
extern print16b
extern printf
section .data
string1      db    "qdacdekkfijlmdoza"
db    "becdfgdklkmdddaf"
db    "fffffffdedeee",10,0
string2      db    "e",0
string3      db    "a",0
fmt          db    "查找字符串中所有字符 '%s' "
db    "和 '%s':",10,0
fmt_oc       db    "我找到了 %ld 个字符 '%s'"
db    "和 '%s'",10,0
NL           db    10,0
section .bss
section .text
global main
main:
push  rbp
mov   rbp,rsp
; 打印要查找的字符
mov    rdi, fmt
mov    rsi, string2
mov    rdx, string3
xor    rax,rax
call   printf
; 打印目标字符串
mov    rdi, string1
xor    rax,rax
call   printf
; 搜索字符串并打印掩码
mov    rdi, string1
mov    rsi, string2
mov    rdx, string3
call   pcharsrch
; 打印 string2 出现的次数
mov    rdi, fmt_oc
mov    rsi, rax
mov    rdx, string2
mov    rcx, string3
call   printf
; 退出
leave
ret
;-------------------------------------------------------------
; 搜索并打印掩码的函数
pcharsrch:           ; 压缩字符搜索
push  rbp
mov   rbp,rsp
sub    rsp,16      ; 为压入 xmm1 提供栈空间
xor    r12,r12     ; 用于记录出现次数的累加器
xor    rcx,rcx     ; 用于指示字符串结束
xor    rbx,rbx     ; 用于地址计算
mov    rax,-16     ; 用于计数字节，避免设置标志位
; 构建 xmm1，加载要搜索的字符
pxor   xmm1,xmm1    ; 清空 xmm1
pinsrb       xmm1,byte[rsi],0    ; 第一个字符放在索引 0
pinsrb       xmm1,byte[rdx],1    ; 第二个字符放在索引 1
.loop:
add          rax,16       ; 避免 ZF 标志位被设置
mov          rsi,16       ; 如果未遇到终止符，则打印 16 字节
movdqu       xmm2,[rdi+rbx]      ; 将字符串的 16 个字节加载到 xmm2
pcmpistrm xmm1,xmm2,40h   ; 'equal each' 且 'byte mask in xmm0'
setz   cl                 ; 如果检测到终止符则设置
; 如果发现终止符，确定其位置
cmp    cl,0
je     .gotoprint    ; 未发现终止符
; 发现终止符
; 剩余字节少于 16 个
; rdi 包含字符串地址
; rbx 包含已处理块中的字节数
add    rdi,rbx            ; 字符串剩余部分的地址
push   rcx                ; 调用者保存 (cl 正在使用)
call   pstrlen            ; rax 返回字符串长度
pop    rcx                ; 调用者保存
dec    rax                ; 不包含 0 的长度
mov    rsi,rax            ; 剩余掩码字节的长度
; 打印掩码
.gotoprint:
call print_mask
; 持续累加匹配次数
popcnt        r13d,r13d   ; 统计 1 的位数
add           r12d,r13d   ; 将出现次数保存在 r12d 中
or            cl,cl       ; 是否检测到终止符？
jnz           .exit
add           rbx,16      ; 准备处理下一个 16 字节
jmp           .loop
.exit:
mov    rdi, NL        ; 添加换行符
call   printf
mov    rax,r12        ; 出现次数
leave
ret
;-------------------------------------------------------------
; 查找终止符 0 的函数
pstrlen:
push  rbp
mov   rbp,rsp
sub           rsp,16        ; 用于保存 xmm0
movdqu        [rbp-16],xmm0 ; 压入 xmm0
mov           rax, -16      ; 稍后避免设置标志位
pxor          xmm0, xmm0    ; 搜索 0 (字符串结束符)
.loop:  add  rax, 16              ; 避免设置 ZF
pcmpistri     xmm0, [rdi + rax], 0x08 ; 'equal each'
jnz           .loop         ; 是否找到 0？
add           rax, rcx      ; rax = 已处理的字节数
;rcx = 在终止循环中处理的字节数
movdqu        xmm0,[rbp-16] ; 弹出 xmm0
leave
ret
;-------------------------------------------------------------
; 打印掩码的函数
; xmm0 包含掩码
; rsi 包含要打印的位数 (16 或更少)
print_mask:
push  rbp
mov   rbp,rsp
sub    rsp,16                ; 用于保存 xmm0
call   reverse_xmm0 ; 小端序
pmovmskb      r13d,xmm0     ; 将字节掩码移至 r13d
movdqu        [rbp-16],xmm1 ; 为 printf 压入 xmm1
push   rdi         ; rdi 包含 string1
mov    edi,r13d    ; 包含要打印的掩码
push   rdx         ; 包含掩码
push   rcx         ; 包含字符串结束标志
call   print16b
pop    rcx
pop    rdx
pop    rdi
movdqu xmm1,[rbp-16] ; 弹出 xmm1
leave
ret
;-------------------------------------------------------------
; 反转、重排 xmm0 的函数
reverse_xmm0:
section .data
; 反转用掩码
.bytereverse db 15,14,13,12,11,10,9,8,7,6,5,4,3,2,1,0
section .text
push  rbp
mov   rbp,rsp
sub     rsp,16
movdqu [rbp-16],xmm2
movdqu xmm2,[.bytereverse]        ; 将掩码加载到 xmm2
pshufb xmm0,xmm2                  ; 执行重排
movdqu xmm2,[rbp-16]              ; 弹出 xmm2
leave                             ; 返回重排后的 xmm0
ret
清单 34-1
string4.asm
```

程序的主逻辑部分相当简单，但与前面的示例一样，由于我们需要在屏幕上打印一些结果，程序因此变得复杂。我们其实可以省去打印部分，直接使用调试器研究寄存器和内存中的结果。但应对打印输出带来的挑战，也是件有趣的事，对吧？

图 34-1 展示了输出结果。

![../images/483996_1_En_34_Chapter/483996_1_En_34_Fig1_HTML.jpg](img/483996_1_En_34_Fig1_HTML.jpg)

**图 34-1** `sse_string4.asm` 的输出

在我们的示例程序中，我们将在一个字符串中搜索两个字符。我们准备了一个字符串，恰如其名地命名为 `string1`，并分别查找存储在 `string2` 中的字符 `'e'` 和存储在 `string3` 中的字符 `'a'`。

我们使用了一系列函数。首先来讨论 `reverse_xmm0` 函数。该函数以 `xmm0` 为参数，通过重排操作反转其字节顺序。这样做之后，我们就能从最低有效字节开始打印 `xmm0`，从而以小端格式输出。这就是我们在前一章介绍重排指令的原因。

我们还有一个测量字符串长度的函数：`pstrln`。之所以需要这个函数，是因为我们一次处理 16 字节的数据块。最后一个数据块很可能包含不满 16 个字节，因此对于最后一个数据块，我们需要确定终止符 `0` 的位置。这有助于我们打印出与字符串长度一致的掩码。

所有核心操作都在我们自定义的 `pcharsrch` 函数中完成，该函数接收三个字符串作为参数。在函数中，我们首先进行一些初始化工作，比如初始化寄存器。寄存器 `xmm1` 将被用作掩码；我们使用 `pinsrb`（压缩插入字节）指令将要搜索的字符存入 `xmm1`。然后我们开始循环，每次将 `string1` 中的 16 个字节复制到 `xmm2` 中，查找目标字符或终止符。我们使用了掩码指令 `pcmpistrm`（**p**acked **c**o**mp**are **i**mplicit length **str**ing with a **m**ask，即“带掩码的压缩隐式长度字符串比较”）。`pcmpistrm` 指令的第三个操作数是一个立即控制字节，用于指定操作类型，在本例中为“equal any”和“byte mask in `xmm0`”。因此，我们将查找与搜索字符串“相等”的“任意”字符。对于 `xmm2` 中每个匹配的字符，`xmm0` 中与该字符在 `xmm2` 中位置对应的位将被设置为 `1`。`pcmpistrm` 指令并未将 `xmm0` 显式列为操作数，但会隐式地使用它。返回的掩码始终保存在 `xmm0` 中。

它与 `pcmistri` 的区别在于，`pcmistri` 只返回一个匹配位置（索引为 1，存储在 `ecx` 中）。而 `pcmpistrm` 会针对整个 16 字节数据块，在 `xmm0` 中返回所有匹配的位置。这可以显著减少为查找所有匹配而需要执行的步骤数。

你可以为 `xmm0` 选择使用位掩码或字节掩码（通过设置或清除控制字节的第 6 位）。我们在此使用了字节掩码，这样你可以更方便地使用调试器读取 `xmm0` 寄存器——`xmm0` 中的两个 `ff` 表示一个所有位都设置为 1 的字节。

在完成第一个 16 字节块的检查后，我们验证是否找到了终止的 0，并将验证结果存入 `cl` 供后续使用。我们希望用 `print_mask` 函数打印存储在 `xmm0` 中的掩码。在调试器中，注意由于小端格式，字节掩码在 `xmm0` 中是反转的。因此，在打印之前，我们必须将其反转；这就是我们在 `reverse_xmm0` 函数中所做的。然后我们调用 C 函数 `print16b` 打印反转后的掩码。但是我们不能将 `xmm0` 作为参数传递给 `print16b`，因为在底层 `print16b` 使用的是 `printf`，而 `printf` 会将 `xmm0` 解释为浮点值，而非字节掩码。因此，在调用 `print16b` 之前，我们通过指令 `pmovmksb`（意为“移动字节掩码”）将 `xmm0` 中的位掩码转移到 `r13d` 中。之后将用 `r13d` 进行计数；为了打印，我们将其复制到 `edi`。将 `xmm1` 压入栈中以备后用。

我们调用 C 函数 `print16b` 来打印掩码。该函数接收 `edi`（掩码）和 `rsi`（长度，由调用者传递）作为参数。

返回到 `pcharsrch` 后，我们使用指令 `popcnt` 统计 `r13d` 中 1 的数量，并更新 `r12d` 中的计数器。同时，我们判断是否因为在该字节块中检测到终止空值而需要退出循环。

在调用 `print_mask` 之前，当找到终止的 0 时，通过函数 `pstrlen` 确定最后一个块的相关长度。该块的起始地址通过将 `rbx`（包含之前块中已筛选的字节数）加到 `rdi`（`string1` 的地址）上来确定。字符串长度（返回在 `rax` 中）用于计算 `xmm0` 中剩余的掩码字节数，这些字节通过 `rsi` 传递给打印函数。

打印是不是很有趣？

不要被打印相关的内容吓到。首先专注于理解掩码的工作原理，这正是本章的主要目的。

`pcmpistrm` 返回的掩码能用来做什么？例如，生成的掩码可用于统计搜索参数出现的所有次数，或者查找所有出现的位置并用其他内容替换，从而实现你自己的“查找并替换”功能。

现在让我们看另一个搜索示例。

## 搜索字符范围

范围可以是任意数量的待搜索字符，例如所有大写字符、*a*到*k*之间的所有字符、所有数字字符等等。

清单 34-4 展示了如何在一个字符串中搜索大写字符。

```
; sse_string5.asm
; 查找字符范围
extern print16b
extern printf
section .data
string1      db    "eeAecdkkFijlmeoZa"
db    "bcefgeKlkmeDad"
db    "fdsafadfaseeE",10,0
startrange   db    "A",10,0      ;查找大写字母
stoprange    db    "Z",10,0
NL           db    10,0
fmt          db    "Find the uppercase letters in:",10,0
fmt_oc       db    "I found %ld uppercase letters",10,0
section .bss
section .text
global main
main:
push  rbp
mov   rbp,rsp
;首先打印字符串
mov    rdi, fmt        ;标题
xor    rax,rax
call   printf
mov    rdi, string1    ;字符串
xor    rax,rax
call   printf
; 搜索字符串
mov    rdi, string1
mov    rsi, startrange
mov    rdx, stoprange
call   prangesrch
; 打印出现次数
mov    rdi, fmt_oc
mov    rsi, rax
xor    rax,   rax
call   printf
leave
ret
;-------------------------------------------------------------
;搜索并打印掩码的函数
prangesrch:             ;打包范围搜索
push  rbp
mov   rbp,rsp
sub    rsp,16     ;为压入 xmm1 预留空间
xor    r12,r12    ;用于存储出现次数
xor    rcx,rcx    ;用于标记结束
xor    rbx,rbx    ;用于地址计算
mov    rax,-16    ;避免设置 ZF 标志
;构建 xmm1
pxor         xmm1,xmm1  ;确保所有内容已清零
pinsrb       xmm1,byte[rsi],0 ;起始字符索引 0
pinsrb       xmm1,byte[rdx],1 ;结束字符索引 1
.loop:
add          rax,16
mov          rsi,16 ;如果没有终止 0，则打印 16 字节
movdqu       xmm2,[rdi+rbx]
pcmpistrm    xmm1,xmm2,01000100b ; 等于任意|字节掩码存入 xmm0
setz         cl        ;检测到终止 0
;如果找到终止 0，确定位置
cmp    cl,0
je     .gotoprint    ;未找到终止 0
;找到终止空值
;剩余字符少于 16 字节
;rdi 包含字符串地址
;rbx 包含已处理的块的字节数
add    rdi,rbx            ;仅取字符串的尾部
push   rcx                ;调用者保存（cl 正在使用）
call   pstrlen            ;确定 0 的位置
pop    rcx                ;调用者保存
dec    rax                ;不含 0 的长度
mov    rsi,rax            ;尾部字节数
;打印掩码
.gotoprint:
call print_mask
;保持匹配总数
popcnt r13d, r13d    ;统计 1 的位数
add    r12d, r13d    ;将出现次数保存在 r12 中
or     cl,cl         ;检测到终止 0？
jnz    .exit
add    rbx,16        ;准备处理下一个块
jmp   .loop
.exit:
mov    rdi, NL
call   printf
mov    rax, r12 ;返回出现次数
leave
ret
;-------------------------------------------------------------
pstrlen:
push  rbp
mov   rbp,rsp
sub           rsp,16        ;用于压入 xmm0
movdqu        [rbp-16],xmm0 ;压入 xmm0
mov       rax, -16          ;避免之后设置 ZF 标志
pxor      xmm0, xmm0        ;查找 0（字符串结束符）
.loop:
add    rax, 16      ;避免在 pcmpistri 后 rax=0 时设置 ZF
pcmpistri     xmm0, [rdi + rax], 0x08 ;'等于任意'
jnz           .loop        ;找到 0？
add        rax, rcx        ;rax = 已处理的字节数
;rcx = 终止循环中处理的字节数
movdqu         xmm0,[rbp-16]      ;弹出 xmm0
leave
ret
;-------------------------------------------------------------
;打印掩码的函数
;xmm0 包含掩码
;rsi 包含要打印的位数（16 或更少）
print_mask:
push  rbp
mov   rbp,rsp
sub          rsp,16             ;用于保存 xmm0
call         reverse_xmm0       ;小端反转
pmovmskb     r13d,xmm0          ;将字节掩码移至 r13d
movdqu       [rbp-16],xmm1      ;将 xmm1 压栈（因 printf 需要）
push         rdi                ;rdi 包含 string1
mov          edi, r13d          ;包含要打印的掩码
push         rdx                ;包含掩码
push         rcx                ;包含字符串结束标志
call         print16b
pop          rcx
pop          rdx
pop          rdi
movdqu       xmm1,[rbp-16] ;弹出 xmm1
leave
ret
;-------------------------------------------------------------
;用于反转、混洗 xmm0 的函数
reverse_xmm0:
section .data
;用于反转的掩码
.bytereverse db 15,14,13,12,11,10,9,8,7,6,5,4,3,2,1,0
section .text
push  rbp
mov   rbp,rsp
sub     rsp,16
movdqu [rbp-16],xmm2
movdqu xmm2,[.bytereverse]        ;将掩码加载到 xmm2
pshufb xmm0,xmm2                  ;执行混洗
movdqu xmm2,[rbp-16]              ;弹出 xmm2
leave                              ;返回混洗后的 xmm0
ret
清单 34-4
string5.asm
```

该程序与上一个程序几乎完全相同；我们只是将`string2`和`string3`更名为更有意义的名称。最重要的是，我们将传递给`pcmpistrm`的控制字节改为`01000100b`，这意味着“相等范围”和“字节掩码存入`xmm0`”。

打印处理与上一节相同。

图 34-2 显示了输出结果。

![../images/483996_1_En_34_Chapter/483996_1_En_34_Fig2_HTML.jpg](img/483996_1_En_34_Fig2_HTML.jpg)

图 34-2

`sse_string5.asm` 输出

让我们再看一个例子。

## 查找子字符串

清单 34-5 显示了相关代码。

```
; sse_string6.asm
; 查找子字符串
extern print16b
extern printf
section .data
string1      db    "a quick pink dinosour jumps over the "
db    "lazy river and the lazy dinosour "
db    "doesn't mind",10,0
string2      db    "dinosour",0
NL           db    10,0
fmt          db    "Find the substring '%s' in:",10,0
fmt_oc       db    "I found %ld %ss",10,0
section .bss
section .text
global main
main:
push  rbp
mov   rbp,rsp
;首先打印字符串
mov    rdi, fmt
mov    rsi, string2
xor    rax,rax
call   printf
mov    rdi, string1
xor    rax,rax
call   printf
; 搜索字符串
mov    rdi, string1
mov    rsi, string2
call   psubstringsrch
;打印子字符串出现的次数
mov    rdi, fmt_oc
mov    rsi, rax
mov    rdx, string2
call   printf
leave
ret
;-------------------------------------------------------------
;搜索子字符串并打印掩码的函数
psubstringsrch:         ;压缩子字符串搜索
push  rbp
mov   rbp,rsp
sub    rsp,16     ;为保存 xmm1 预留空间
xor    r12,r12    ;总出现次数
xor    rcx,rcx    ;用于指示字符串结尾
xor    rbx,rbx    ;用于地址计算
mov    rax,-16    ;避免设置 ZF 标志
;构建 xmm1，加载子字符串
pxor   xmm1,xmm1
movdqu xmm1,[rsi]
.loop:
add    rax,16    ; 避免设置 ZF 标志
mov    rsi,16    ;如果没有 0，则打印 16 字节
movdqu xmm2,[rdi+rbx]
pcmpistrm xmm1,xmm2,01001100b ;'相等有序'|'字节掩码在 xmm0 中'
setz   cl   ; 检测到终止符 0
;如果找到终止符 0，则确定位置
cmp    cl,0
je     .gotoprint    ; 未找到终止符 0
;找到了终止符 0
;剩余字节少于 16 字节
;rdi 包含字符串地址
;rbx 包含已处理的块中字节数
add    rdi,rbx            ;仅取字符串的尾部
push   rcx                ;调用者保存 (cl 在使用中)
call   pstrlen            ;rax 返回 0 的位置
push   rcx                ;调用者保存 (cl 在使用中)
dec    rax                ;长度不含 0
mov    rsi,rax            ;剩余字节长度
;打印掩码
.gotoprint:
call print_mask
;保持匹配总次数
popcnt r13d,r13d    ;统计 1 的位数
add    r12d,r13d    ;将出现次数保存在 r12 中
or     cl,cl        ;是否检测到终止符 0？
jnz    .exit
add    rbx,16       ;准备处理下一个块
jmp    .loop
.exit:
mov    rdi, NL
call   printf
mov    rax, r12 ;返回出现次数
leave
ret
;-------------------------------------------------------------
pstrlen:
push  rbp
mov   rbp,rsp
sub    rsp,16        ;用于压入 xmm0
movdqu [rbp-16],xmm0 ;压入 xmm0
mov    rax, -16            ;避免稍后设置 ZF 标志
pxor   xmm0, xmm0    ;搜索 0（字符串结尾）
.loop:
add    rax, 16       ; 当 pcmpistri 后 rax=0 时避免设置 ZF
pcmpistri    xmm0, [rdi + rax], 0x08 ;'相等每个'
jnz    .loop         ;找到 0？
add    rax, rcx      ;rax = 已处理的字节数
;rcx = 在终止循环中处理的字节数
movdqu xmm0,[rbp-16] ;弹出 xmm0
leave
ret
;-------------------------------------------------------------
;用于打印掩码的函数
;xmm0 包含掩码
;rsi 包含要打印的位数（16 或更少）
print_mask:
push  rbp
mov   rbp,rsp
sub          rsp,16        ;用于保存 xmm0
call         reverse_xmm0  ;小端序
pmovmskb     r13d,xmm0     ;将字节掩码移至 edx
movdqu       [rbp-16],xmm1 ;压入 xmm1 因为 printf 会用到
push         rdi           ;rdi 包含 string1
mov          edi,r13d      ;包含要打印的掩码
push         rdx           ;包含掩码
push         rcx           ;包含字符串结束标志
call         print16b
pop          rcx
pop          rdx
pop          rdi
movdqu       xmm1,[rbp-16] ;弹出 xmm1
leave
ret
;-------------------------------------------------------------
;用于反转和混洗 xmm0 的函数
reverse_xmm0:
section .data
;用于反转的掩码
.bytereverse db 15,14,13,12,11,10,9,8,7,6,5,4,3,2,1,0
section .text
push  rbp
mov   rbp,rsp
sub     rsp,16
movdqu [rbp-16],xmm2
movdqu xmm2,[.bytereverse] ;加载掩码到 xmm2
pshufb xmm0,xmm2           ;执行混洗
movdqu xmm2,[rbp-16]       ;弹出 xmm2
leave                            ;返回混洗后的 xmm0
ret
清单 34-5
string6.asm
```

我们使用了几乎与之前相同的代码；只更改了字符串，控制字节包含“相等有序”和“字节掩码在`xmm0`中。”非常简单，不是吗？

图 34-3 显示了输出结果。

![../images/483996_1_En_34_Chapter/483996_1_En_34_Fig3_HTML.jpg](img/483996_1_En_34_Fig3_HTML.jpg)

图 34-3

`sse_string6.asm` 的输出

## 总结

在本章中，您学习了以下内容：

- 使用字符串掩码
- 搜索字符、范围以及子字符串
- 从 `xmm` 寄存器打印掩码