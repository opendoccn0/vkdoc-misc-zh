# 17. 位操作

你已经知道可以使用 `and`、`xor`、`or` 和 `not` 等位操作来设置或清除位。但是还有其他修改单个位的方法：`bts` 用于将位设置为 1，`btr` 用于将位重置为 0，`bt` 用于测试位是否设置为 1。

## 修改位的其他方法

清单 17-1 显示了示例代码。

```
; bits3.asm
extern printb
extern printf
section .data
msg1  db   "没有位被设置:",10,0
msg2  db   10,"设置第 4 位，即第 5 位:",10,0
msg3  db   10,"设置第 7 位，即第 8 位:",10,0
msg4  db   10,"设置第 8 位，即第 9 位:",10,0
msg5  db   10,"设置第 61 位，即第 62 位:",10,0
msg6  db   10,"清除第 8 位，即第 9 位:",10,0
msg7  db   10,"测试第 61 位并显示 rdi",10,0
bitflags   dq      0
section .bss
section .text
global main
main:
push  rbp
mov   rbp,rsp
;打印标题
mov   rdi, msg1
xor   rax,rax
call  printf
;打印位标志
mov   rdi, [bitflags]
call  printb
;设置第 4 位 (=第 5 位)
;打印标题
mov   rdi, msg2
xor   rax,rax
call  printf
bts   qword [bitflags],4    ; 设置第 4 位
;打印位标志
mov   rdi, [bitflags]
call  printb
;设置第 7 位 (=第 8 位)
;打印标题
mov   rdi, msg3
xor   rax,rax
call  printf
bts   qword [bitflags],7    ; 设置第 7 位
;打印位标志
mov   rdi, [bitflags]
call  printb
;设置第 8 位 (=第 9 位)
;打印标题
mov   rdi, msg4
xor   rax,rax
call  printf
bts   qword [bitflags],8    ; 设置第 8 位
;打印位标志
mov   rdi, [bitflags]
call  printb
;设置第 61 位 (=第 62 位)
;打印标题
mov   rdi, msg5
xor   rax,rax
call  printf
bts   qword [bitflags],61   ; 设置第 61 位
;打印位标志
mov   rdi, [bitflags]
call  printb
;清除第 8 位 (=第 9 位)
;打印标题
mov   rdi, msg6
xor   rax, rax
call  printf
btr   qword [bitflags],8    ; 重置第 8 位
;打印位标志
mov   rdi, [bitflags]
call  printb
; 测试第 61 位 (如果为 1 则将设置进位标志 CF)
;打印标题
mov   rdi, msg7
xor   rax, rax
call  printf
xor   rdi,rdi
mov   rax,61              ; 要测试的第 61 位
xor   rdi,rdi             ; 确保所有位为 0
bt    [bitflags],rax      ; 位测试
setc  dil                 ; 如果设置了 CF，则将 dil（= rdi 低位）设置为 1
call  printb              ; 显示 rdi
leave
ret
清单 17-1
bits3.asm
```

我们这里再次使用了 `printb.c` 程序；请确保相应地调整你的 `makefile` 或 SASM 构建设置。

变量 `bitflags` 是此处的研究对象；我们将对该变量中的位进行操作。



## 变量 `bitflags`

请记住，比特位计数（索引）从 0 开始。这意味着在一个字节中（有 8 个比特位），第一个比特位于位置 0，最后一个比特位于位置 7。使用指令 `bts` 将比特位置为 1，以及使用指令 `btr` 将比特位重置为 0 很简单：只需将要改变的比特位索引指定为第二个操作数即可。

测试一个比特位稍微复杂一些。将要测试的比特位索引放入 `rax` 中，然后使用指令 `bt`。如果该比特位为 1，进位标志 `CF` 将被设置为 1；否则，`CF` 将为 0。根据该标志的值，你可以指示程序是否执行某些指令。在这种情况下，我们使用一条特殊指令 `setc`，这是一个条件设置指令。在这里，如果进位标志为 1，则指令将 `dil` 设置为 1。`dil` 是 `rdi` 的低位部分；在使用 `setc` 设置 `dil` 之前，请务必先将 `rdi` 设置为 0。很可能在执行前一条指令期间，`rdx` 的高位已经被设置了。

`setc` 指令是 `setCC` 的一个例子。如果满足 `CC` 中的条件，`setCC` 会在操作数中设置一个字节，其中 `CC` 是一个标志，例如 `CF`（缩写为 `c`）、`ZF CF`（缩写为 `z`）、`SF CF`（缩写为 `s`）等等。更多详细信息请查阅 Intel 手册。

图 17-1 显示了程序的输出。

![../images/483996_1_En_17_Chapter/483996_1_En_17_Fig1_HTML.jpg](img/483996_1_En_17_Fig1_HTML.jpg)

**图 17-1** — bits3.asm 输出

## 总结

在本章中，你学习了以下内容：

* 使用 `btr`、`bts` 和 `bt` 设置比特位、重置比特位以及检查比特位
* `setCC` 指令

