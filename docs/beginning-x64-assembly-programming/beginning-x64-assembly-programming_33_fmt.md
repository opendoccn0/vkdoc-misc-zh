# 33. 开始混洗！

使用无掩码字符串指令，我们有几个选项。我们可以查找字符的第一次或最后一次出现，但要查找所有出现则更具挑战性。我们可以比较字符串并找出差异，但要找出所有差异则更为复杂。幸运的是，我们还有使用掩码的字符串指令，这使得它们更加强大。但在深入探讨掩码指令之前，我们需要先了解混洗。

## 初识混洗

混洗意味着移动打包的值。这种移动可以在同一个 `xmm` 寄存器内部进行，也可以从一个 `xmm` 寄存器移动到另一个 `xmm` 寄存器，或者从 128 位内存位置移动到 `xmm` 寄存器。

清单 33-1 展示了示例代码。

```assembly
; shuffle.asm
extern printf
section .data
fmt0  db "这些是内存中的数字：",10,0
fmt00 db "这是 xmm0：",10,0
fmt1  db "%d ",0
fmt2  db "混洗-广播双字 %i：",10,0
fmt3  db "%d %d %d %d",10,0
fmt4  db "混洗-反转双字：",10,0
fmt5  db "混洗-反转 xmm0 中的打包字节：",10,0
fmt6  db "混洗-左循环移位：",10,0
fmt7  db "混洗-右循环移位：",10,0
fmt8  db "%c%c%c%c%c%c%c%c%c%c%c%c%c%c%c%c",10,0
fmt9  db "xmm0 中的打包字节：",10,0
NL    db 10,0
number1     dd 1
number2     dd 2
number3     dd 3
number4     dd 4
char  db "abcdefghijklmnop"
bytereverse db 15,14,13,12,11,10,9,8,7,6,5,4,3,2,1,0
section .bss
section .text
global main
main:
push  rbp
mov   rbp,rsp
sub  rsp,32     ;为原始 xmm0 预留栈空间
;以及为修改后的 xmm0 预留空间
; 混洗双字
; 首先逆序打印数字
mov   rdi, fmt0
call  printf
mov   rdi, fmt1
mov   rsi, [number4]
xor   rax,rax
call  printf
mov   rdi, fmt1
mov   rsi, [number3]
xor   rax,rax
call  printf
mov   rdi, fmt1
mov   rsi, [number2]
xor   rax,rax
call  printf
mov   rdi, fmt1
mov   rsi, [number1]
xor   rax,rax
call  printf
mov   rdi, NL
call  printf
; 用这些数字构建 xmm0
pxor      xmm0,xmm0
pinsrd    xmm0, dword[number1],0
pinsrd    xmm0, dword[number2],1
pinsrd    xmm0, dword[number3],2
pinsrd    xmm0, dword[number4],3
movdqu    [rbp-16],xmm0   ;保存 xmm0 供后续使用
mov       rdi, fmt00
call      printf          ;打印标题
movdqu    xmm0,[rbp-16]   ;printf 后恢复 xmm0
call      print_xmm0d     ;打印 xmm0
movdqu    xmm0,[rbp-16]   ;printf 后恢复 xmm0
; 混洗-广播
; 混洗：广播最低有效双字（索引 0）
movdqu    xmm0,[rbp-16]         ;恢复 xmm0
pshufd    xmm0,xmm0,00000000b   ;混洗
mov       rdi,fmt2
mov       rsi, 0                ;打印标题
movdqu    [rbp-32],xmm0         ;printf 会破坏 xmm0
call      printf
movdqu    xmm0,[rbp-32]    ;printf 后恢复 xmm0
call      print_xmm0d      ;打印 xmm0 的内容
; 混洗：广播双字索引 1
movdqu    xmm0,[rbp-16]         ;恢复 xmm0
pshufd    xmm0,xmm0,01010101b   ;混洗
mov       rdi,fmt2
mov       rsi, 1                ;打印标题
movdqu    [rbp-32],xmm0         ;printf 会破坏 xmm0
call      printf
movdqu    xmm0,[rbp-32]    ;printf 后恢复 xmm0
call      print_xmm0d      ;打印 xmm0 的内容
; 混洗：广播双字索引 2
movdqu    xmm0,[rbp-16]         ;恢复 xmm0
pshufd    xmm0,xmm0,10101010b   ;混洗
mov       rdi,fmt2
mov       rsi, 2                ;打印标题
movdqu    [rbp-32],xmm0         ;printf 会破坏 xmm0
call      printf
movdqu    xmm0,[rbp-32]    ;printf 后恢复 xmm0
call      print_xmm0d      ;打印 xmm0 的内容
; 混洗：广播双字索引 3
movdqu    xmm0,[rbp-16]         ;恢复 xmm0
pshufd    xmm0,xmm0,11111111b   ;混洗
mov       rdi,fmt2
mov       rsi, 3                ;打印标题
movdqu    [rbp-32],xmm0         ;printf 会破坏 xmm0
call      printf
movdqu    xmm0,[rbp-32]    ;printf 后恢复 xmm0
call      print_xmm0d      ;打印 xmm0 的内容
; 混洗-反转
; 反转双字
movdqu    xmm0,[rbp-16]         ;恢复 xmm0
pshufd    xmm0,xmm0,00011011b   ;混洗
mov       rdi,fmt4              ;打印标题
movdqu    [rbp-32],xmm0         ;printf 会破坏 xmm0
call      printf
movdqu    xmm0,[rbp-32]    ;printf 后恢复 xmm0
call      print_xmm0d      ;打印 xmm0 的内容
; 混洗-循环移位
; 左循环移位
movdqu    xmm0,[rbp-16]         ;恢复 xmm0
pshufd    xmm0,xmm0,10010011b   ;混洗
mov       rdi,fmt6              ;打印标题
movdqu    [rbp-32],xmm0         ;printf 会破坏 xmm0
call      printf
movdqu    xmm0,[rbp-32]    ;printf 后恢复 xmm0
call      print_xmm0d      ;打印 xmm0 的内容
; 右循环移位
movdqu    xmm0,[rbp-16]         ;恢复 xmm0
pshufd    xmm0,xmm0,00111001b   ;混洗
mov       rdi,fmt7              ;打印标题
movdqu    [rbp-32],xmm0         ;printf 会破坏 xmm0
call      printf
movdqu    xmm0,[rbp-32]    ;printf 后恢复 xmm0
call      print_xmm0d      ;打印 xmm0 的内容
; 混洗字节
mov       rdi, fmt9
call      printf           ;打印标题
movdqu    xmm0,[char]      ;将字符加载到 xmm0
movdqu    [rbp-32],xmm0    ;printf 会破坏 xmm0
call      print_xmm0b      ;打印 xmm0 中的字节
movdqu    xmm0,[rbp-32]    ;printf 后恢复 xmm0
movdqu    xmm1,[bytereverse]    ;加载掩码
pshufb    xmm0,xmm1             ;混洗字节
mov       rdi,fmt5              ;打印标题
movdqu    [rbp-32],xmm0         ;printf 会破坏 xmm0
call      printf
movdqu    xmm0,[rbp-32]    ;printf 后恢复 xmm0
call      print_xmm0b      ;打印 xmm0 的内容
leave
ret
;函数：打印双字--------------------
print_xmm0d:
push  rbp
mov   rbp,rsp
mov       rdi, fmt3
xor       rax,rax
pextrd    esi, xmm0,3    ;提取双字
pextrd    edx, xmm0,2    ;逆序，小端序
pextrd    ecx, xmm0,1
pextrd    r8d, xmm0,0
call      printf
leave
ret
;函数：打印字节---------------------------
print_xmm0b:
push  rbp
mov   rbp,rsp
mov       rdi, fmt8
xor       rax,rax
pextrb    esi, xmm0,0    ;逆序，小端序
pextrb    edx, xmm0,1    ;先使用寄存器
pextrb    ecx, xmm0,2    ;然后使用栈
pextrb    r8d, xmm0,3
pextrb    r9d, xmm0,4
pextrb    eax, xmm0,15
push  rax
pextrb    eax, xmm0,14
push  rax
pextrb    eax, xmm0,13
push  rax
pextrb    eax, xmm0,12
push  rax
pextrb    eax, xmm0,11
push  rax
pextrb    eax, xmm0,10
push  rax
pextrb    eax, xmm0,9
push  rax
pextrb    eax, xmm0,8
push  rax
pextrb    eax, xmm0,7
push  rax
pextrb    eax, xmm0,6
push  rax
pextrb    eax, xmm0,5
push  rax
xor       rax,rax
call  printf
leave
ret
```
列表 33-1 `shuffle.asm`

首先，我们在栈上为 128 字节的变量预留空间。我们需要这个空间来将 `xmm` 寄存器“压入”栈。我们不能对 `xmm` 寄存器使用标准的 `push`/`pop` 指令；必须使用内存寻址来将它们复制到栈上和从栈上恢复。我们将基址指针 `rbp` 作为参考点。

我们打印将用作打包值的数字。然后，使用 `pinsrd` 指令（意为“打包插入双字”）将这些数字作为双字加载到 `xmm0` 中。我们使用 `movdqu [rbp-16],xmm0` 指令将 `xmm0` 保存（压入）为局部栈变量。（我们在程序开始时为此局部变量预留了空间。）每次执行 `printf` 时，`xmm0` 都可能会被有意或无意地修改。因此，如果需要，我们必须保留并恢复 `xmm0` 的原始值。`movdqu` 指令用于移动未对齐的打包整数值。为了帮助直观地理解混洗结果，我们在打印时考虑了小端序格式。这样做将向您展示 `xmm0`，就像在诸如 SASM 之类的调试器中看到的那样。

要执行混洗操作，我们需要一个目标操作数、一个源操作数和一个混洗掩码。该掩码是一个 8 位立即数。我们将在以下部分讨论一些有用的混洗示例及其相应的掩码。

- 混洗广播
- 混洗反转
- 混洗循环移位

## 洗牌广播

一图胜千言。图 33-1 展示了洗牌广播的四个示例。

![../images/483996_1_En_33_Chapter/483996_1_En_33_Fig1_HTML.png](img/483996_1_En_33_Fig1_HTML.png)

图 33-1 洗牌广播

在图中，源操作数和目标操作数都是 `xmm0`。掩码中，最低有效双字 `d0` 被指定为 `00b`；第二低的 `d1` 被指定为 `01b`；第三低的 `d2` 被指定为 `10b`；第四低的 `d3` 被指定为 `11b`。二进制掩码 `10101010b`（十六进制为 `aah`）的工作方式如下：将 `d2`（`10b`）放入目标打包双字的四个位置。类似地，掩码 `11111111b` 会将 `d3`（`11b`）放入目标打包双字的四个位置。

当研究代码时，你会看到以下简单的洗牌指令：

```
pshufd xmm0,xmm0,10101010b
```

我们实现了对 `xmm0` 中第三低元素的广播。由于函数 `printf` 会修改 `xmm0`，我们需要在调用 `printf` 之前将 `xmm0` 的内容保存到内存中。事实上，保护 `xmm0` 内容所需的工作量比洗牌操作本身还要多。

当然，你并不局限于我们这里展示的四种掩码；你可以创建任意 8 位掩码，并按照你喜欢的方式混合和打乱。

## 反向洗牌

图 33-2 展示了反向洗牌的示意图。

![../images/483996_1_En_33_Chapter/483996_1_En_33_Fig2_HTML.png](img/483996_1_En_33_Fig2_HTML.png)

图 33-2 反向洗牌

掩码是 `00011011b` 或 `1bh`，其含义如下：

- `11`（`d3` 中的值）放入位置 0
- `01`（`d2` 中的值）放入位置 1
- `10`（`d1` 中的值）放入位置 2
- `00`（`d0` 中的值）放入位置 3

正如你在示例代码中看到的，用汇编语言实现这一点非常简单，如下所示：

```
pshufd xmm0,xmm0,1bh
```

## 循环洗牌

循环洗牌有两个版本：左循环和右循环。只需在洗牌指令的最后一个参数中提供正确的掩码即可。图 33-3 展示了示意图。

![../images/483996_1_En_33_Chapter/483996_1_En_33_Fig3_HTML.png](img/483996_1_En_33_Fig3_HTML.png)

图 33-3 循环洗牌

以下是用汇编语言实现的代码：

```
pshufd xmm0,xmm0,93h
pshufd xmm0,xmm0,39h
```

## 字节洗牌

你可以使用 `pshufd` 打乱双字，使用 `pshufw` 打乱字。此外，还可以分别使用 `pshufhw` 和 `pshuflw` 打乱高字和低字。你可以在英特尔手册中找到所有详细信息。所有这些指令都使用源操作数、目标操作数以及用立即数指定的掩码。将掩码指定为立即数有其局限性：缺乏灵活性，并且你必须在汇编时提供掩码，而不是在运行时。

但有一种解决方案：字节洗牌。

你可以使用 `pshufb` 进行字节洗牌。该指令只接受两个操作数：一个目标 `xmm` 寄存器操作数和一个存储在 `xmm` 寄存器或 128 位内存位置中的掩码。在之前的代码中，我们使用 `pshufb` 反转了字符串 `'char'`。我们在 `section .data` 中的内存位置 `bytereverse` 处提供了一个掩码；该掩码要求我们将字节 15 放入位置 0，字节 14 放入位置 1，以此类推。我们将待洗牌的字符串复制到 `xmm0` 中，将掩码复制到 `xmm1` 中，因此洗牌指令如下：

```
pshufb xmm0, xmm1
```

然后魔法就发生了。请记住，掩码放在第二个操作数中；源操作数与目标操作数相同，放在第一个操作数中。

这里的好处在于，我们不必在汇编时将掩码作为立即数提供。掩码可以在运行时通过计算构建在 `xmm1` 中。

最后，图 33-4 展示了示例代码的输出。

![../images/483996_1_En_33_Chapter/483996_1_En_33_Fig4_HTML.jpg](img/483996_1_En_33_Fig4_HTML.jpg)

图 33-4 `shuffle.asm` 输出

## 总结

在本章中，你学习了以下内容：

- 洗牌指令
- 洗牌掩码
- 运行时掩码
- 如何将栈与 `xmm` 寄存器一起使用