# 43. Windows 文件

在 Linux 中，我们使用系统调用（syscalls）来操作文件。在 Windows 中，我们必须遵循其他规则。如之前章节所述，我们使用 Windows API。

清单 43-1 展示了示例代码。

```asm
%include "win32n.inc"
extern printf
extern CreateFileA
extern WriteFile
extern SetFilePointer
extern ReadFile
extern CloseHandle
section .data
msg      db 'Hello, Windows World!',0
nNumberOfBytesToWrite equ $-msg
filename db  'mytext.txt',0
nNumberOfBytesToRead  equ 30
fmt      db "The result of reading the file: %s",10,0
section .bss
fHandle                resq 1
lpNumberOfBytesWritten resq 1
lpNumberOfBytesRead    resq 1
readbuffer             resb 64
section .text
global main
main:
push   rbp
mov    rbp,rsp
;HANDLE CreateFileA(
;  LPCSTR                lpFileName,
;  DWORD                 dwDesiredAccess,
;  DWORD                 dwShareMode,
;  LPSECURITY_ATTRIBUTES lpSecurityAttributes,
;  DWORD                 dwCreationDisposition,
;  DWORD                 dwFlagsAndAttributes,
;  HANDLE                hTemplateFile
;);
sub          rsp,8
lea    rcx,[filename]                   ;filename
mov    rdx, GENERIC_READ|GENERIC_WRITE  ;desired access
mov    r8,0                             ;no sharing
mov    r9,0                             ;default security
; push in reverse order
push   NULL                           ;no template
push   FILE_ATTRIBUTE_NORMAL          ;flags and attributes
push   CREATE_ALWAYS                  ;disposition
sub    rsp,32                    ;shadow
call   CreateFileA
add    rsp,32+8
mov    [fHandle],rax
;BOOL WriteFile(
;  HANDLE       hFile,
;  LPCVOID      lpBuffer,
;  DWORD        nNumberOfBytesToWrite,
;  LPDWORD      lpNumberOfBytesWritten,
;  LPOVERLAPPED lpOverlapped
;);
mov    rcx,[fHandle]                  ;handle
lea    rdx,[msg]                      ;msg to write
mov    r8,nNumberOfBytesToWrite       ;# bytes to write
mov    r9,[lpNumberOfBytesWritten]    ;returns # bytes written
push   NULL
sub    rsp,32                         ;shadow
call   WriteFile
add    rsp,32
;DWORD SetFilePointer(
;  HANDLE hFile,
;  LONG   lDistanceToMove,
;  PLONG  lpDistanceToMoveHigh,
;  DWORD  dwMoveMethod
;);
mov    rcx,[fHandle]              ;handle
mov    rdx, 7                     ;low bits of position
mov    r8,0                       ;no high order bits in position
mov    r9,FILE_BEGIN              ;start from beginning
call   SetFilePointer
;BOOL ReadFile(
;  HANDLE       hFile,
;  LPCVOID      lpBuffer,
;  DWORD        nNumberOfBytesToRead,
;  LPDWORD      lpNumberOfBytesRead,
;  LPOVERLAPPED
;);
sub    rsp,8                      ;align
mov    rcx,[fHandle]              ;handle
lea    rdx,[readbuffer]           ;buffer to read into
mov    r8,nNumberOfBytesToRead    ;# bytes to read
mov    r9,[lpNumberOfBytesRead]   ;# bytes read
push   NULL
sub    rsp,32                     ;shadow
call   ReadFile
add    rsp,32+8
;print result of ReadFile
mov    rcx, fmt
mov    rdx, readbuffer
sub    rsp,32+8
call   printf
add    rsp,32+8
;BOOL WINAPI CloseHandle(
;  _In_ HANDLE hObject
;);
mov    rcx,[fHandle]
sub    rsp,32+8
call   CloseHandle
add    rsp,32+8
leave
ret
清单 43-1
files.asm
```

和之前一样，我们只是使用 Windows API 函数的 C 语言模板来构建我们的汇编调用。要创建文件，我们只是使用了基本的访问和安全设置。当创建成功时，`CreateFileA` 返回一个指向已创建文件的句柄。请注意这些参数。你可以阅读微软文档来了解不同的参数；有很多可能性可以帮助你微调文件管理。

文件句柄将在 `WriteFile` 中使用，以便向文件中写入一些文本。我们已经在第 40 章中使用过 `WriteFile` 在控制台显示一条消息。

我们将文本写入文件后，想要从位置 7 开始将文本读回内存（第一个字节索引为 0）。使用 `SetFilePointer`，我们将指针移动到想要开始读取的位置。如果 `lpDistanceToMoveHigh` 是 `NULL`，那么 `lDistancetomove` 是一个 32 位值，指定了要移动的字节数。否则，`lpDistanceToMoveHigh` 和 `lDistancetomove` 一起组成一个 64 位的值，用于表示要移动的字节数。在 `r9` 中，我们指示应从何处开始移动；可能的选项有 `FILE_BEGIN`、`FILE_CURRENT` 和 `FILE_END`。

当指针被设置到一个有效位置后，将使用 `ReadFile` 从该位置开始读取。读取的字节存储在一个缓冲区中，然后打印出来。最后，我们关闭文件。检查你的工作目录，你会看到文本文件已经被创建。

图 43-1 显示了输出结果。

![../images/483996_1_En_43_Chapter/483996_1_En_43_Fig1_HTML.jpg](img/483996_1_En_43_Fig1_HTML.jpg)

图 43-1
`files.asm` 输出

## 总结

在本章中，你学习了以下内容：

*   Windows 文件操作
*   有大量参数可以帮助微调文件处理

