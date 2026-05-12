# 20. 文件 I/O

在软件开发中，文件操作可能相当复杂。不同的操作系统有不同的文件管理方法，每种方法都有一系列不同的选项。本章将讨论 Linux 系统的文件 I/O；你将在第 43 章看到，Windows 中的文件 I/O 则完全不同。

在 Linux 中，文件管理较为复杂，涉及创建和打开文件（只读或读写）、写入新文件或追加到文件、删除文件……更不用说 `user`、`group` 和 `other` 的安全设置。如有必要，请复习一下 Linux 文件系统的管理技能，并翻开你的 Linux 系统管理手册以唤醒记忆。在代码中，我们仅为当前 `user` 指定了标志，但你也可以为 `group` 和 `other` 添加标志。如果你对我们所说的内容毫无头绪，那么是时候学习一些基本的 Linux 文件管理知识了。

## 使用系统调用

文件的创建、打开、关闭等操作均通过 `syscall` 实现。本章我们将大量使用 `syscall`，因此会对其进行简化。在代码开头，我们将定义一些常量，这些常量比 `syscall` 编号更易于引用。你可以在以下代码中识别出 `syscall` 常量，因为它们以 `NR_` 开头。使用这些 `NR_` 系统调用常量可以使代码更具可读性。你可以在系统中的以下文件中找到 `syscall` 符号名称列表：

```
/usr/include/asm/unistd_64.h
```

我们将在程序中使用相同的名称。请注意，还有一个名为 `unistd_32.h` 的文件，用于 32 位系统上的向后兼容性。

我们还为创建标志、状态标志和访问模式标志创建了符号常量。这些标志指示文件是新建还是追加、只读、只写等。你可以在系统中的以下文件中找到这些标志的列表和说明：

```
/usr/include/asm-generic/fcntl.h
```

这些标志以八进制形式给出（例如，`O_CREAT = 00000100`）。以 `0x` 开头的值是十六进制值，而以 `0` 开头且不含 `x` 的值是八进制值。为了提高可读性，你可以在八进制数后面附加字符 `q`。

创建文件时，必须指定文件权限。请记住，在 Linux 中，用户、组和其他用户分别拥有读、写和执行权限。你可以通过以下 CLI 命令获得概览并了解许多细节：

```
man 2 open
```

文件权限也以八进制形式给出，Linux 系统管理员对此应该很熟悉。为保持一致性，我们将借用这些文件中使用的符号名称。

示例程序相当冗长，但我们将逐一步骤进行分析，这可以通过条件汇编来实现。这将使你有机会逐段分析程序。

## 文件处理

在程序中，我们将执行以下操作：

1. 创建文件并向文件中写入数据。
2. 覆盖文件的部分内容。
3. 向文件追加数据。
4. 在文件中的特定位置写入数据。
5. 从文件中读取数据。
6. 从文件中的特定位置读取数据。
7. 删除文件。

代码如代码清单 20-1 所示。



```assembly
; file.asm
section .data
; 用于条件汇编的表达式
CREATE     equ   1
OVERWRITE  equ   1
APPEND     equ   1
O_WRITE    equ   1
READ       equ   1
O_READ     equ   1
DELETE     equ   1
; 系统调用符号
NR_read    equ   0
NR_write   equ   1
NR_open    equ   2
NR_close   equ   3
NR_lseek   equ   8
NR_create  equ   85
NR_unlink  equ   87
; 创建和状态标志
O_CREAT    equ   00000100q
O_APPEND   equ   00002000q
; 访问模式
O_RDONLY   equ   000000q
O_WRONLY   equ   000001q
O_RDWR     equ   000002q
; 创建模式（权限）
S_IRUSR    equ   00400q      ;用户读取权限
S_IWUSR    equ   00200q      ;用户写入权限
NL         equ   0xa
bufferlen        equ   64
fileName   db    "testfile.txt",0
FD         dq    0    ; 文件描述符
text1 db   "1\. 大家好！",NL,0
len1  dq   $-text1-1       ;移除 0
text2 db   "2\. 我在这里！",NL,0
len2  dq   $-text2-1       ;移除 0
text3 db   "3\. 活力满满！",NL,0
len3  dq   $-text3-1       ;移除 0
text4 db   "再见！！！",NL,0
len4    dq   $-text4-1
error_Create db "创建文件时出错",NL,0
error_Close  db "关闭文件时出错",NL,0
error_Write  db "写入文件时出错",NL,0
error_Open   db "打开文件时出错",NL,0
error_Append db "追加文件时出错",NL,0
error_Delete db "删除文件时出错",NL,0
error_Read   db "读取文件时出错",NL,0
error_Print  db "打印字符串时出错",NL,0
error_Position db "定位文件时出错",NL,0
success_Create    db "文件已创建并打开",NL,0
success_Close     db "文件已关闭",NL,NL,0
success_Write     db "已写入文件",NL,0
success_Open      db "文件已打开（读/写）",NL,0
success_Append    db "文件已打开（追加模式）",NL,0
success_Delete    db "文件已删除",NL,0
success_Read      db "正在读取文件",NL,0
success_Position  db "已在文件中定位",NL,0
section .bss
buffer resb bufferlen
section .text
global main
main:
push rbp
mov  rbp,rsp
%IF CREATE
;创建并打开一个文件，然后关闭 --------------------
; 创建并打开文件
mov   rdi, fileName
call  createFile
mov   qword [FD], rax ; 保存描述符
; 写入文件 #1
mov   rdi, qword [FD]
mov   rsi, text1
mov   rdx, qword [len1]
call  writeFile
; 关闭文件
mov   rdi, qword [FD]
call  closeFile
%ENDIF
%IF OVERWRITE
;打开并覆盖写入文件，然后关闭 -----------------
; 打开文件
mov   rdi, fileName
call  openFile
mov   qword [FD], rax ; 保存文件描述符
; 覆盖写入文件 #2！
mov   rdi, qword [FD]
mov   rsi, text2
mov   rdx, qword [len2]
call  writeFile
; 关闭文件
mov   rdi, qword [FD]
call  closeFile
%ENDIF
%IF APPEND
;打开文件并追加内容，然后关闭 ----------------
; 以追加模式打开文件
mov   rdi, fileName
call  appendFile
mov   qword [FD], rax ; 保存文件描述符
; 追加写入文件 #3！
mov   rdi, qword [FD]
mov   rsi, text3
mov   rdx, qword [len3]
call  writeFile
; 关闭文件
mov   rdi, qword [FD]
call  closeFile
%ENDIF
%IF O_WRITE
;打开文件并在指定偏移处覆盖写入，然后关闭 ----
; 以写入模式打开文件
mov   rdi, fileName
call  openFile
mov   qword [FD], rax ; 保存文件描述符
; 定位文件到偏移量
mov   rdi, qword[FD]
mov   rsi, qword[len2] ;在此位置设置偏移量
mov   rdx, 0
call  positionFile
; 在偏移处写入文件
mov   rdi, qword[FD]
mov   rsi, text4
mov   rdx, qword [len4]
call  writeFile
; 关闭文件
mov   rdi, qword [FD]
call  closeFile
%ENDIF
%IF READ
;打开并读取文件，然后关闭 ----------------
; 以读取模式打开文件
mov   rdi, fileName
call  openFile
mov  qword [FD], rax ; 保存文件描述符
; 读取文件
mov   rdi, qword [FD]
mov   rsi, buffer
mov   rdx, bufferlen
call  readFile
mov   rdi,rax
call  printString
; 关闭文件
mov  rdi, qword [FD]
call  closeFile
%ENDIF
%IF O_READ
;打开文件并从指定偏移处读取，然后关闭 -----
; 以读取模式打开文件
mov   rdi, fileName
call  openFile
mov   qword [FD], rax ; 保存文件描述符
; 定位文件到偏移量
mov   rdi, qword[FD]
mov   rsi, qword[len2]      ;跳过第一行
mov   rdx, 0
call  positionFile
; 读取文件
mov   rdi, qword [FD]
mov   rsi, buffer
mov   rdx, 10    ;要读取的字符数
call  readFile
mov   rdi,rax
call  printString
; 关闭文件
mov   rdi, qword [FD]
call  closeFile
%ENDIF
%IF DELETE
;删除一个文件 ----------------------------------
; 删除文件   取消注释下一行以使用
mov   rdi, fileName
call  deleteFile
%ENDIF
leave
ret
; 文件操作函数--------------------
;------------------------------------------------
global readFile
readFile:
mov   rax, NR_read
syscall      ; rax 包含读取的字符数
cmp   rax, 0
jl    readerror
mov   byte [rsi+rax],0 ; 添加终止零
mov   rax, rsi
mov   rdi, success_Read
push  rax        ; 调用者保存
call  printString
pop   rax        ; 调用者保存
ret
readerror:
mov   rdi, error_Read
call  printString
ret
;--------------------------------------------------
global deleteFile
deleteFile:
mov   rax, NR_unlink
syscall
cmp   rax, 0
jl    deleteerror
mov   rdi, success_Delete
call  printString
ret
deleteerror:
mov   rdi, error_Delete
call  printString
ret
;-------------------------------------------------
global appendFile
appendFile:
mov   rax, NR_open
mov   rsi,  O_RDWR|O_APPEND
syscall
cmp   rax, 0
jl    appenderror
mov   rdi, success_Append
push  rax        ; 调用者保存
call  printString
pop   rax        ; 调用者保存
ret
appenderror:
mov   rdi, error_Append
call  printString
ret
;------------------------------------------------
global openFile
openFile:
mov   rax, NR_open
mov   rsi, O_RDWR
syscall
cmp   rax, 0
jl    openerror
mov   rdi, success_Open
push  rax        ; 调用者保存
call  printString
pop   rax        ; 调用者保存
ret
openerror:
mov   rdi, error_Open
call  printString
ret
;----------------------------------------------
global writeFile
writeFile:
mov   rax, NR_write
syscall
cmp   rax, 0
jl    writeerror
mov   rdi, success_Write
call  printString
ret
writeerror:
mov   rdi, error_Write
call  printString
ret
;---------------------------------------------
global positionFile
positionFile:
mov   rax, NR_lseek
syscall
cmp   rax, 0
jl    positionerror
mov   rdi, success_Position
call  printString
ret
positionerror:
mov   rdi, error_Position
call  printString
ret
;---------------------------------------------
global closeFile
closeFile:
mov   rax, NR_close
syscall
cmp   rax, 0
jl    closeerror
mov   rdi, success_Close
call  printString
ret
closeerror:
mov   rdi, error_Close
call  printString
ret
;------------------------------------------------
global createFile
createFile:
mov   rax, NR_create
mov   rsi, S_IRUSR |S_IWUSR
syscall
cmp   rax, 0                 ; rax 中包含文件描述符
jl    createerror
mov   rdi, success_Create
push  rax        ; 调用者保存
call  printString
pop   rax        ; 调用者保存
ret
createerror:
mov   rdi, error_Create
call  printString
ret
; 打印反馈信息
;-----------------------------------------------
global printString
printString:
; 统计字符数
mov   r12, rdi
mov   rdx, 0
strLoop:
cmp   byte [r12], 0
je    strDone
inc   rdx                    ;长度存储在 rdx
inc   r12
jmp   strLoop
strDone:
cmp   rdx, 0                 ; 没有字符串（长度为 0）
je    prtDone
mov   rsi,rdi
mov   rax, 1
mov   rdi, 1
syscall
prtDone:
ret
```
清单 20-1 `file.asm`



### 条件汇编

由于这是一个相当长的程序，为了便于分析，我们使用了*条件汇编*。我们创建了不同的常量，例如 `CREATE`、`WRITE`、`APPEND` 等等。如果你将这些变量设置为 1，那么由 `%IF 'variable'` 和 `%ENDIF` 包围的特定代码段将被汇编。如果该变量设置为 0，汇编器将忽略这些代码。`%IF` 和 `%ENDIF` 部分被称为*汇编器预处理指令*。从变量 `CREATE equ 1` 开始，将其他变量设置为 0，然后汇编、运行并分析程序。逐步向下推进。在第二次构建时，保持 `CREATE equ 1` 并设置 `OVERWRITE equ 1`，其他变量为 0，以此类推。

NASM 提供了相当多的预处理指令；这里我们使用条件汇编。正如我们之前解释的，为了定义宏，我们也使用了预处理指令。在 NASM 手册的第 4 章，你会找到预处理指令的完整描述。

### 文件处理指令

让我们从创建文件开始。将文件名移入 `rdi`，然后调用 `createFile`。在 `createFile` 中，将符号变量 `NR_create` 放入 `rax`，并在 `rsi` 中指定用于创建文件的标志。在这种情况下，用户获取读写权限，然后执行 `syscall`。

当由于某种原因无法创建文件时，`createFile` 会在 `rax` 中返回一个负值，此时我们希望显示一条错误消息。如果你想了解更详细的信息，`rax` 中的负值指示了发生的错误类型。如果文件创建成功，函数会在 `rax` 中返回一个文件描述符。在调用程序中，我们将文件描述符保存到变量 `FD` 中，以供后续文件操作使用。你可以看到，在调用 `printString` 函数之前，我们必须小心地保存 `rax` 的内容。调用 `printString` 会破坏 `rax` 的内容，因此我们在调用前将 `rax` 压入栈。根据调用约定，`rax` 是一个调用者保存的寄存器。

接下来在代码中，一些文本被写入文件，然后文件被关闭。请注意，当你创建一个文件时，将会生成一个新文件；如果存在同名文件，它将被删除。

使用 `CREATE equ 1`（其他条件汇编变量为 0）构建并运行程序。然后进入命令提示符，验证是否创建了 `testfile.txt` 文件并且其中包含消息。如果你想以十六进制查看文件内容（这有时很有用），可以在 CLI 提示符下使用 `xxd testfile.txt` 命令。

继续，逐步将条件汇编变量一次一个地设置为 1，并在 `testfile.txt` 中检查发生了什么。

请注意，在这种情况下，我们创建并使用了没有函数序言和尾声的函数。图 20-1 显示了将所有条件汇编变量设置为 1 时的输出。

![../images/483996_1_En_20_Chapter/483996_1_En_20_Fig1_HTML.jpg](img/483996_1_En_20_Fig1_HTML.jpg)

**图 20-1** file.asm 输出

## 本章小结

在本章中，你了解了以下内容：

- 文件的创建、打开、关闭、删除
- 写入文件、追加到文件、以及在文件的特定位置写入
- 从文件读取
- 文件处理的不同参数

