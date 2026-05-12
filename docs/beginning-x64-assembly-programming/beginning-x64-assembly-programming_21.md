# 19. 控制台 I/O

我们已经知道如何使用系统调用或 `printf` 进行控制台输出。在本章中，我们将再次使用系统调用，不仅用于屏幕显示，还用于接受键盘输入。

## 使用 I/O

我们可以轻松地从 C 库中借用函数，但这会破坏汇编的乐趣！因此，代码清单 19-1 展示了示例源代码。

```
; console1.asm
section .data
msg1       db    "Hello, World!",10,0
msg1len    equ   $-msg1
msg2       db    "Your turn: ",0
msg2len    equ   $-msg2
msg3       db    "You answered: ",0
msg3len    equ   $-msg3
inputlen equ     10   ;length of inputbuffer
section .bss
input resb inputlen+1 ;provide space for ending 0
section .text
global main
main:
push  rbp
mov   rbp,rsp
mov   rsi, msg1       ; print first string
mov   rdx, msg1len
call  prints
mov   rsi, msg2       ; print second string, no NL
mov   rdx, msg2len
call  prints
mov   rsi, input      ; address of inputbuffer
mov   rdx, inputlen   ; length of inputbuffer
call  reads           ; wait for input
mov   rsi, msg3       ; print third string
mov   rdx, msg3len
call  prints
mov   rsi, input      ; print the inputbuffer
mov   rdx, inputlen   ; length of inputbuffer
call  prints
leave
ret
;----------------------------------------------------
prints:
push  rbp
mov   rbp, rsp
; rsi contains address of string
; rdx contains length of string
mov   rax, 1          ; 1 = write
mov   rdi, 1          ; 1 = stdout
syscall
leave
ret
;----------------------------------------------------
reads:
push  rbp
mov   rbp, rsp
; rsi contains address of the inputbuffer
; rdi contains length of the inputbuffer
mov   rax, 0         ; 0 = read
mov   rdi, 1         ; 1 = stdin
syscall
leave
ret
Listing 19-1
console1.asm
```

这并不复杂；我们提供了一个名为 `input` 的输入缓冲区来存储输入的字符。同时，我们在 `inputlen` 中指定了缓冲区的长度。显示一些欢迎信息后，我们调用 `reads` 函数，该函数接受键盘输入的所有字符，并在按下回车键时将结果返回给调用者。然后，调用程序使用 `prints` 函数来显示输入的字符。图 19-1 显示了输出结果。

![../images/483996_1_En_19_Chapter/483996_1_En_19_Fig1_HTML.jpg](img/483996_1_En_19_Fig1_HTML.jpg)

图 19-1
console1.asm 的输出

然而，这里存在一些问题！我们为输入缓冲区保留了 10 个字节。如果输入超过 10 个字符会怎样？图 19-2 展示了结果。

![../images/483996_1_En_19_Chapter/483996_1_En_19_Fig2_HTML.jpg](img/483996_1_En_19_Fig2_HTML.jpg)

图 19-2
输入过多字符时的 console1.asm

程序只接受了十个字符，并且不知道如何处理多余的字符，因此将其抛回给操作系统。操作系统试图将这些字符解释为 CLI 命令，但找不到对应的命令。于是出现了错误！

这并不好，而且问题比表面上看到的更严重。这种输入处理方式可能导致安全漏洞，黑客可以借此突破程序并访问操作系统！

## 处理溢出

代码清单 19-2 展示了另一个版本，我们在其中计算字符数并忽略多余的字符。作为额外的调整，我们只允许小写字母字符 *a* 到 *z*。

```
; console2.asm
section .data
msg1  db    "Hello, World!",10,0
msg2  db    "Your turn (only a-z): ",0
msg3  db    "You answered: ",0
inputlen    equ   10   ;length of inputbuffer
NL    db    0xa
section .bss
input resb inputlen+1     ;provide space for ending 0
section .text
global main
main:
push  rbp
mov   rbp,rsp
mov   rdi, msg1   ; print first string
call  prints
mov   rdi, msg2   ; print second string, no NL
call  prints
mov   rdi, input       ; address of inputbuffer
mov   rsi, inputlen    ; length of inputbuffer
call  reads            ; wait for input
mov   rdi, msg3        ; print third string and add the input string
call  prints
mov   rdi, input       ; print the inputbuffer
call  prints
mov   rdi,NL           ; print NL
call  prints
leave
ret
;----------------------------------------------------------
prints:
push  rbp
mov   rbp, rsp
push  r12      ; callee saved
; Count characters
xor   rdx, rdx    ; length in rdx
mov   r12, rdi
.lengthloop:
cmp   byte [r12], 0
je    .lengthfound
inc   rdx
inc   r12
jmp   .lengthloop
.lengthfound:           ; print the string, length in rdx
cmp   rdx, 0      ; no string (0 length)
je    .done
mov   rsi,rdi     ; rdi contains address of string
mov   rax, 1      ; 1 = write
mov   rdi, 1      ; 1 = stdout
syscall
.done:
pop r12
leave
ret
;----------------------------------------------------------
reads:
section .data
section .bss
.inputchar       resb       1
section .text
push  rbp
mov   rbp, rsp
push  r12              ; callee saved
push  r13              ; callee saved
push  r14              ; callee saved
mov   r12, rdi    ; address of inputbuffer
mov   r13, rsi    ; max length in r13
xor   r14, r14    ; character counter
.readc:
mov   rax, 0           ; read
mov   rdi, 1           ; stdin
lea   rsi, [.inputchar]     ; address of input
mov   rdx, 1           ; # of characters to read
syscall
mov   al, [.inputchar]      ; char is NL?
cmp   al, byte[NL]
je    .done            ; NL end
cmp   al, 97           ; lower than a?
jl    .readc           ; ignore it
cmp   al, 122          ; higher than z?
jg    .readc           ; ignore it
inc   r14                    ; inc counter
cmp   r14, r13
ja    .readc           ; buffer max reached, ignore
mov   byte [r12], al   ; safe the char in the buffer
inc   r12              ; point to next char in buffer
jmp   .readc
.done:
inc   r12
mov   byte [r12],0     ; add end 0 to inputbuffer
pop   r14              ; callee saved
pop   r13              ; callee saved
pop   r12              ; callee saved
leave
ret
Listing 19-2
console2.asm
```

我们修改了 `prints` 函数，使其首先计算要显示的字符数；即一直计数，直到找到 0 字节。确定长度后，`prints` 通过 `syscall` 显示该字符串。

`reads` 函数等待一个输入字符，并检查它是否为换行符。如果是换行符，则停止从键盘读取字符。寄存器 `r14` 保存输入字符的计数。该函数检查字符数是否大于 `inputlen`；如果否，则将字符添加到缓冲区 `input` 中。如果超过 `inputlen`，则忽略该字符，但继续从键盘读取。我们要求字符的 ASCII 码在 97 到 122 之间（含）。这将保证只接受小写字母字符。请注意，我们保存并恢复了被调用者保存的寄存器；我们在 `prints` 和 `reads` 两个函数中都使用了 `r12`。在这种情况下，不保存被调用者保存的寄存器可能不是问题，但你可以想象，如果一个函数调用另一个函数，而后者又调用另一个函数，问题就可能出现。

图 19-3 显示了输出结果。

![../images/483996_1_En_19_Chapter/483996_1_En_19_Fig3_HTML.jpg](img/483996_1_En_19_Fig3_HTML.jpg)

图 19-3
console2.asm 的输出

使用 SASM 调试控制台输入很复杂，因为我们是通过 `syscall` 提供输入。SASM 提供了自己的 I/O 功能，但我们不想使用它，因为我们想展示汇编和机器语言的工作原理，而不隐藏任何细节。如果在 SASM 中调试遇到困难，请回到我们忠实的老朋友 `GDB` 那里。



## 总结

在本章中，你学习了以下内容：

- 使用 `syscall` 进行键盘输入
- 验证键盘输入
- 使用键盘输入进行调试（这可能较为复杂）

