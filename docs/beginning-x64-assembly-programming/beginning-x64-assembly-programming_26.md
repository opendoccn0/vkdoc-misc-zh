# 24. 字符串

当我们想到字符串时，人类通常认为字符串是一系列字符，形成我们可以理解的单词或短语。但在汇编语言中，任何连续的存储单元列表或数组都被视为字符串，无论它是否是人类可理解的。汇编为我们提供了许多强大的指令，可以高效地操作这些数据块。在我们的示例中，我们将使用可读的字符，但请记住，实际上汇编并不关心字符是否可读。我们将演示如何移动字符串、扫描字符串以及比较字符串。

尽管这些指令非常强大，但在后续章节讨论 SIMD 指令时，我们将提出更优的功能。不过，让我们先从基本指令开始。


## 移动字符串

代码清单 24-1 展示了示例代码。

```
; move_strings.asm
%macro prnt 2
mov     rax, 1       ; 1 = write
mov     rdi, 1       ; 1 = to stdout
mov     rsi, %1
mov     rdx, %2
syscall
mov rax, 1
mov rdi, 1
mov rsi, NL
mov rdx, 1
syscall
%endmacro
section .data
length       equ 95
NL db 0xa
string1 db "my_string of ASCII:"
string2 db 10,"my_string of zeros:"
string3 db 10,"my_string of ones:"
string4 db 10,"again my_string of ASCII:"
string5 db 10,"copy my_string to other_string:"
string6 db 10,"reverse copy my_string to other_string:"
section .bss
my_string  resb  length
other_string resb length
section .text
global main
main:
push rbp
mov  rbp, rsp
;--------------------------------------------------
;fill the string with printable ascii characters
prnt string1,18
mov rax,32
mov rdi,my_string
mov rcx, length
str_loop1: mov byte[rdi], al          ; the simple method
inc rdi
inc al
loop str_loop1
prnt my_string,length
;--------------------------------------------------
;fill the string with ascii 0's
prnt string2,20
mov rax,48
mov rdi,my_string
mov rcx, length
str_loop2: stosb                  ; no inc rdi needed anymore
loop str_loop2
prnt my_string,length
;--------------------------------------------------
;fill the string with ascii 1's
prnt string3,19
mov rax, 49
mov rdi,my_string
mov rcx, length
rep stosb  ; no inc rdi and no loop needed anymore
prnt my_string,length
;--------------------------------------------------
;fill the string again with printable ascii characters
prnt string4,26
mov rax,32
mov rdi,my_string
mov rcx, length
str_loop3:  mov byte[rdi], al         ; the simple method
inc rdi
inc al
loop str_loop3
prnt my_string,length
;--------------------------------------------------
;copy my_string to other_string
prnt string5,32
mov rsi,my_string         ;rsi source
mov rdi,other_string      ;rdi destination
mov rcx, length
rep movsb
prnt other_string,length
;--------------------------------------------------
;reverse copy my_string to other_string
prnt string6,40
mov rax, 48               ;clear other_string
mov rdi,other_string
mov rcx, length
rep stosb
lea rsi,[my_string+length-4]
lea rdi,[other_string+length]
mov rcx, 27           ;copy only 27-1 characters
std                   ;std sets DF, cld clears DF
rep movsb
prnt other_string,length
leave
ret
代码清单 24-1
move_strings.asm
```

在该程序中，我们使用宏（更多宏的细节请参见第 18 章）来实现打印功能，但我们同样也可以像之前经常做的那样使用 C 语言的 `printf` 函数。

我们首先创建一个包含 ASCII 表中 95 个可打印字符的字符串，第一个字符是 32（空格），最后一个字符是 126（波浪号 ~）。这里没有什么特别之处。我们先打印一个标题，然后将第一个 ASCII 码放入 `rax`，让 `rdi` 指向内存中 `my_string` 的地址。接着，我们将字符串的长度放入 `rcx`，以便在循环中使用。在循环中，我们将一个 ASCII 码从 `al` 复制到 `my_string`，然后取下一个码值并写入 `my_string` 的下一个内存地址，以此类推。最后，我们打印字符串。同样，这里也没有新内容。

在下一部分，我们将 `my_string` 的内容全部修改为 0（ASCII 48）。为此，我们再次将字符串长度放入 `rcx` 以构建循环。然后，我们使用指令 `stosb` 将 1（ASCII 49）存入 `my_string`。指令 `stosb` 只需要 `rdi` 中存放字符串的起始地址，以及 `rax` 中存放要写入的字符，并且 `stosb` 会在循环的每次重复中自动前进到下一个内存地址。我们不再需要关心递增 `rdi`。

在程序的下一部分，我们更进一步，去掉了 `rcx` 循环。我们使用指令 `rep stosb` 来重复执行 `stosb` 指定次数。重复次数存储在 `rcx` 中。这是一种非常高效的初始化内存的方法。

接下来，我们继续操作内存内容的移动。严格来说，我们是在复制内存块，而不是移动复制内容。首先，我们再次用可读的 ASCII 码初始化字符串。我们可以通过使用宏或函数来优化这段代码，而不是简单地重复代码。然后，我们开始复制字符串/内存块：从 `my_string` 复制到 `other_string`。源字符串的地址放入 `rsi`，目标字符串的地址放入 `rdi`。这很容易记住，因为 `rsi` 中的 *s* 代表源（source），而 `rdi` 中的 *d* 代表目标（destination）。然后使用 `rep movsb`，就完成了！当 `rcx` 变为 0 时，`rep` 复制停止。

在程序的最后一部分，我们将*反向移动*内存内容。这个概念可能有点令人困惑；我们在此详细说明。使用 `movsb` 时，`DF`（方向标志）的内容会被考虑在内。当 `DF=0` 时，`rsi` 和 `rdi` 会*递增* 1，指向下一个*更高*的内存地址。当 `DF=1` 时，`rsi` 和 `rdi` 会*递减* 1，指向下一个*更低*的内存地址。这意味着在我们这个 `DF=1` 的例子中，`rsi` 需要指向待复制数据中最高内存地址，并从那里开始递减。此外，`rdi` 需要指向最高的目标地址，并从那里开始递减。这样做的意图是“向后遍历”进行复制，即每次循环都递减 `rsi` 和 `rdi`。请注意：`rsi` 和 `rdi` 都是递减的；你无法利用 `DF` 来递增一个寄存器并同时递减另一个寄存器（以实现字符串反转）。在我们的例子中，我们并没有复制整个字符串，而只复制了小写字母部分，并将它们放置在目标地址中较高的内存位置。指令 `lea rsi,[my_string+length-4]` 将 `my_string` 的有效地址加载到 `rsi` 中，并跳过了不属于字母表的四个字符。`DF` 标志可以通过 `std` 设置为 1，通过 `cld` 设置为 0。然后，我们调用强大的 `rep movsb`，就完成了。

为什么当只有 26 个字符时，我们要在 `rcx` 中放入 `27`？事实证明，`rep` 在循环中首先执行任何其他操作之前，会先将 `rcx` 减 1。你可以使用像 SASM 这样的调试器来验证这一点。注释掉所有对 `prnt` 宏的引用以避免出现问题。你会看到 SASM 允许你单步进入 `rep` 循环并验证内存和寄存器。当然，你也可以查看 Intel 手册以获取关于 `rep` 的信息；你会在“操作”部分找到如下内容：

```
IF AddressSize = 16
THEN
Use CX for CountReg;
Implicit Source/Dest operand for memory use of SI/DI;
ELSE IF AddressSize = 64
THEN Use RCX for CountReg;
Implicit Source/Dest operand for memory use of RSI/RDI;
ELSE
Use ECX for CountReg;
Implicit Source/Dest operand for memory use of ESI/EDI;
FI;
WHILE CountReg =/ 0
DO
Service pending interrupts (if any);
Execute associated string instruction;
CountReg ← (CountReg – 1);
IF CountReg = 0
THEN exit WHILE loop; FI;
IF (Repeat prefix is REPZ or REPE) and (ZF = 0)
or (Repeat prefix is REPNZ or REPNE) and (ZF = 1)
THEN exit WHILE loop; FI;
OD;
```

这里的 `CountReg ← (CountReg – 1);` 告诉我们计数器会先被减 1。研究指令的操作有助于理解指令的行为。最后一点说明：`stosb` 和 `movsb` 是按字节操作的；还有 `stosw`、`movsw`、`stosd` 和 `movsd` 用于操作字和双字，相应地，`rsi` 和 `rdi` 对于字节会递增或递减 1，对于字是 2，对于双字是 4。

图 24-1 显示了示例程序的输出。

![../images/483996_1_En_24_Chapter/483996_1_En_24_Fig1_HTML.jpg](img/483996_1_En_24_Fig1_HTML.jpg)

**图 24-1** `move_strings.asm` 的输出


好的，作为高级文档工程师和翻译员，我将严格按照您提供的注意事项和示例，将给定的英文文本翻译成中文。


## 字符串比较与扫描

移动和复制字符串很重要，但分析字符串的能力也同样重要。在清单 24-2 所示的示例代码中，我们使用 `cmpsb` 指令来比较两个字符串，并使用 `scasb` 在字符串中查找特定字符。

```
; strings.asm
extern printf
section .data
string1    db "This is the 1st string.",10,0
string2    db "This is the 2nd string.",10,0
strlen2    equ $-string2-2
string21   db "Comparing strings: The strings do not differ.",10,0
string22   db "Comparing strings: The strings differ, "
db "starting at position: %d.",10,0
string3    db "The quick brown fox jumps over the lazy dog.",0
strlen3    equ $-string3-2
string33   db "Now look at this string: %s",10,0
string4    db "z",0
string44   db "The character '%s' was found at position: %d.",10,0
string45   db "The character '%s' was not found.",10,0
string46   db "Scanning for the character '%s'.",10,0
section .bss
section .text
global main
main:
push   rbp
mov    rbp,rsp
; print the 2 strings
xor    rax,rax
mov    rdi, string1
call   printf
mov    rdi, string2
call   printf
; compare 2 strings -----------------------------------------------
lea    rdi,[string1]
lea    rsi,[string2]
mov    rdx, strlen2
call   compare1
cmp    rax,0
jnz    not_equal1
;strings are equal, print
mov    rdi, string21
call   printf
jmp    otherversion
;strings are not equal, print
not_equal1:
mov    rdi, string22
mov    rsi, rax
xor    rax,rax
call   printf
; compare 2 strings, other verstion ------------------------------
otherversion:
lea    rdi,[string1]
lea    rsi,[string2]
mov    rdx, strlen2
call   compare2
cmp    rax,0
jnz    not_equal2
;strings are equal, print
mov    rdi, string21
call   printf
jmp    scanning
;strings are not equal, print
not_equal2:
mov    rdi, string22
mov    rsi, rax
xor    rax,rax
call   printf
; scan for a character in a string -------------------------------
; first print the string
mov    rdi,string33
mov    rsi,string3
xor    rax,rax
call   printf
; then print the search argument, can only be 1 character
mov    rdi,string46
mov    rsi,string4
xor    rax,rax
call   printf
scanning:
lea    rdi,[string3]     ;      string
lea    rsi,[string4]     ;      search argument
mov    rdx, strlen3
call   cscan
cmp    rax,0
jz     char_not_found
;character found, print
mov    rdi,string44
mov    rsi,string4
mov    rdx,rax
xor    rax,rax
call   printf
jmp    exit
;character not found, print
char_not_found:
mov    rdi,string45
mov    rsi,string4
xor    rax,rax
call   printf
exit:
leave
ret
; FUNCTIONS ===============================================================
; function compare 2 strings ------------------------------------
compare1:    mov    rcx, rdx
cld
cmpr:        cmpsb
jne    notequal
loop   cmpr
xor    rax,rax
ret
notequal:    mov    rax, strlen2
dec    rcx           ;compute position
sub    rax,rcx       ;compute position
ret
xor    rax,rax
ret
;----------------------------------------------------------------
; function compare 2 strings ------------------------------------
compare2:    mov    rcx, rdx
cld
repe   cmpsb
je     equal2
mov    rax, strlen2
sub    rax,rcx       ;compute position
ret
equal2:      xor    rax,rax
ret
;----------------------------------------------------------------
;function scan a string for a character
cscan:       mov    rcx, rdx
lodsb
cld
repne  scasb
jne    char_notfound
mov    rax, strlen3
sub    rax,rcx       ;compute position
ret
char_notfound:      xor rax,rax
ret
Listing 24-2
strings.asm
```

对于比较操作，我们将讨论两个版本。与之前一样，我们将第一个（源）字符串的地址放入 `rsi`，第二个字符串（目标）的地址放入 `rdi`，并将字符串长度放入 `rcx`。为了确保无误，我们使用 `cld` 清除方向标志位 `DF`。这样，我们将在字符串中向前遍历。

指令 `cmpsb` 会比较两个字节，并根据比较结果设置状态标志位 `ZF`：如果两个字节相等，`ZF` 设为 1；如果不相等，`ZF` 设为 0。

使用 `ZF` 标志位可能会让人困惑。如果 `ZF=1`，表示刚刚执行的指令结果为 0（字节相等）。如果 `ZF=0`，表示刚刚执行的指令结果不为 0（字节不相等）。因此，我们需要弄清楚 `ZF` 是否以及何时变为 0。为了测试 `ZF` 并根据测试结果继续执行，我们有一些跳转指令，如下所示：

-   `jz`: *如果为零则跳转* (`ZF=1`)
    -   等价指令 `je`: *如果相等则跳转* (`ZF=1`) (字节相等)
-   `jnz`: *如果非零则跳转* (`ZF=0`)
    -   等价指令 `jne`: *如果不相等则跳转* (`ZF=0`) (字节不相等)

当 `DF` 未设置时，`cmpsb` 会增加 `rsi` 和 `rdi` 寄存器的值；当 `DF` 设置时，则减少它们的值。我们创建一个循环来执行 `cmpsb`，直到 `ZF` 变为 0。当 `ZF` 变为 0 时，执行流程跳出循环，并开始根据 `rcx` 中的值计算不同字符的位置。但是，`rcx` 是在一个从未完成循环的末尾才进行调整的，因此我们必须调整 `rcx`（将其减 1）。计算出的位置通过 `rax` 返回给主程序。

在第二个比较版本中，我们将使用 `repe`，它是 `rep` 的一个变体，意思是“在相等时重复”。如前所述，`cmpsb` 会根据比较结果设置 `ZF`，`ZF=1` 表示字节相等。一旦 `cmpsb` 将 `ZF` 设置为 0，`repe` 循环就会结束，然后就可以使用 `rcx` 来计算出现不同字符的位置。如果字符串完全相同，那么 `rcx` 将为 0，且 `ZF` 将为 1。在 `repe` 之后，指令 `je` 测试 `ZF` 是否等于 1。如果 `ZF` 为 1，则字符串相等；如果为 0，则字符串不相等。我们使用 `rcx` 来计算不同的位置，因此无需调整 `rcx`，因为 `repe` 会在每次循环开始时先递减 `rcx`。

扫描操作的工作原理类似，但使用的是 `repne`（“在不相等时重复”），而不是 `repe`。我们还使用 `lodsb` 将 `rsi` 地址处的字节加载到 `rax` 中。指令 `scasb` 会比较 `al`（`rax` 的低位字节）中的字节与 `rdi` 指向的字节，并相应地设置（1=相等）或重置（0=不相等）`ZF` 标志位。指令 `repne` 会检查状态标志位，并在 `ZF = 0` 时继续执行；也就是说，两个字节不相等。如果两个字节相等，`scasb` 会将 `ZF` 设置为 1，`repne` 循环停止，然后就可以使用 `rcx` 来计算该字节在字符串中的位置。

扫描操作只适用于一个字符作为搜索参数；如果你想知道如何使用一个字符串作为搜索参数，你将不得不逐个字符地扫描。或者更好的办法是，等到我们讲到关于 SIMD 的章节。

图 24-2 显示了输出结果。

![../images/483996_1_En_24_Chapter/483996_1_En_24_Fig2_HTML.jpg](img/483996_1_En_24_Fig2_HTML.jpg)

**图 24-2** strings.asm 输出结果

## 本章小结

在本章中，你学习了以下内容：

-   以极其高效的方式移动和复制内存块
-   使用 `movsb` 和 `rep`
-   比较和扫描内存块
-   使用 `cmpsb`、`scasb`、`repe` 和 `repne`

