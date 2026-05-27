# 40. 使用 Windows API

Windows 应用程序编程接口 (API) 是一组函数，供开发人员与操作系统交互。如前一章所述，系统调用不是与操作系统通信的可靠方式，但微软提供了大量 API 来完成你几乎能想到的所有任务。Windows API 是使用 C 编程语言编写的，但如果我们遵守调用约定，就可以轻松地在我们的汇编程序中使用 Windows API。Windows API 的描述可以在这里找到（在撰写本文时）：[`https://docs.microsoft.com/en-us/windows/win32/api/`](https://docs.microsoft.com/en-us/windows/win32/api/)。

## 控制台输出

代码清单 40-1 展示了一个“Hello, World”程序的版本，它使用 Windows API 在屏幕上显示一条消息。

```
; helloc.asm
%include "win32n.inc"
extern WriteFile
extern WriteConsoleA
extern GetStdHandle
section .data
msg            db       'Hello, World!!',10,0
msglen  EQU    $-msg-1            ; 忽略 NULL
section .bss
hFile                   resq      1      ; 文件句柄
lpNumberOfBytesWritten  resq      1
section .text
global main
main:
push  rbp
mov   rbp,rsp
; 获取标准输出句柄
;HANDLE WINAPI GetStdHandle(
;  _In_ DWORD nStdHandle
;);
mov   rcx, STD_OUTPUT_HANDLE
sub   rsp,32               ;shadowspace
call  GetStdHandle         ;如果不成功，返回 INVALID_HANDLE_VALUE
add   rsp,32
mov   qword[hFile],rax     ;将接收到的句柄保存到内存
;BOOL WINAPI WriteConsole(
;  _In_                    HANDLE      hConsoleOutput,
;  _In_      const VOID    *lpBuffer,
;  _In_            DWORD   nNumberOfCharsToWrite,
;  _Out_           LPDWORD        lpNumberOfCharsWritten,
;  _Reserved_      LPVOID         lpReserved
;);
sub   rsp, 8                ;对齐堆栈
mov   rcx, qword[hFile]
lea   rdx, [msg]            ;lpBuffer
mov   r8, msglen            ;nNumberOfBytesToWrite
lea   r9, [lpNumberOfBytesWritten]
push  NULL                  ;lpReserved
sub   rsp, 32
call  WriteConsoleA         ;如果成功，返回非零值
add   rsp,32+8
; BOOL WriteFile(
;            HANDLE       hFile,
;            LPCVOID      lpBuffer,
;            DWORD        nNumberOfBytesToWrite,
;      LPDWORD     lpNumberOfBytesWritten,
;      LPOVERLAPPED    lpOverlapped
;);
mov   rcx, qword[hFile]    ; 文件句柄
lea   rdx, [msg]           ;lpBuffer
mov   r8, msglen           ;nNumberOfBytesToWrite
lea   r9, [lpNumberOfBytesWritten]
push  NULL                 ;lpOverlapped
sub   rsp,32
call  WriteFile            ;如果成功，返回非零值
leave
ret
```

代码清单 40-1 `helloc.asm`

Windows API 文档使用了成千上万个符号常量。这使代码更具可读性，并使使用 Windows API 更加容易，因此我们在程序开头包含了 `win32n.inc` 文件。这是一个包含所有符号常量及其值的列表。`win32n.inc` 文件可以在这里找到：[`http://rs1.szif.hu/~tomcat/win32/`](http://rs1.szif.hu/%257Etomcat/win32/)。但是，请注意，在源代码中包含此文件会使可执行文件比所需的大得多。如果空间很重要，只需在程序中包含你需要的常量即可。如果你使用的是 `SASM`，请找到安装 `SASM` 的文件夹，并手动将该文件复制到系统上的 `SASM` `include` 目录中。

在代码中，我们在注释中复制了 Windows 函数调用的结构，以便于理解正在发生的事情。我们根据调用约定将参数放入寄存器，在堆栈上提供影子空间，调用该函数，然后恢复堆栈指针。

如果一切顺利，`GetStdHandle` 函数会返回一个句柄；否则，它会返回 `INVALID_HANDLE_VALUE`。为简单起见，我们没有进行错误检查，但在实际的生产程序中，建议你实现全面的错误检查。否则可能会导致程序崩溃，更糟糕的是，可能成为安全漏洞的根源。

当我们有了句柄后，我们继续调用 `WriteConsoleA`，传递句柄、要写入的字符串、字符串长度、用于存放已写入字节数的占位符，以及为保留参数传递的 `NULL`。前四个参数通过寄存器传递，第五个参数被压入堆栈。这个压栈操作会导致堆栈未对齐；我们必须在将参数压入堆栈之前预见到这一点。如果我们在压栈后再对齐，被调用的函数将无法在堆栈上找到参数。就在我们进行调用之前，我们在堆栈上创建了影子空间。

我们的程序使用两种方法写入控制台；一种使用 `WriteConsoleA`，另一种使用 `WriteFile`。`WriteFile` 使用相同的句柄，并将控制台视为另一个要写入的文件。在 `WriteConsoleA` 之后，我们为影子空间和对齐恢复堆栈。在 `WriteFile` 之后，我们不恢复堆栈，因为这将由 `leave` 指令完成。

如果你在 Windows API 文档中找不到 `WriteConsoleA`，请查找 `WriteConsole`。文档说明有两个版本，`WriteConsoleA` 用于写入 ANSI 字符，`WriteConsoleW` 用于写入 Unicode 字符。

当你在 `SASM` 中运行此代码时，你会看到第一种使用 `WriteConsoleA` 的方法不起作用。该函数在 `rax` 中返回 `0`，暗示出现问题。这是因为我们干扰了 `SASM` 控制台本身。使用 `WriteFile` 的方法可以正常工作。

图 40-1 显示了输出结果。

![../images/483996_1_En_40_Chapter/483996_1_En_40_Fig1_HTML.jpg](img/483996_1_En_40_Fig1_HTML.jpg)

图 40-1 `helloc.asm` 输出

## 构建窗口

现在我们不使用控制台，而是改用 Windows 图形用户界面（GUI）。我们不会提供一个功能完整的 Windows 程序，而是想向你展示如何显示一个窗口。如果你想做更多事，就需要深入研究 Windows API 文档。一旦你了解了它的工作原理，剩下的就只是在 Windows API 文档中找到正确的函数，并通过寄存器和栈传递参数。

40-2 展示了示例代码。

```
; hellow.asm
%include "win32n.inc"
extern ExitProcess
extern MessageBoxA
section .data
msg    db 'Welcome to Windows World!',0
cap    db "Windows 10 says:",0
section .text
global main
main:
push    rbp
mov     rbp,rsp
;int MessageBoxA(
;        HWND hWnd,             owner window
;        LPCSTR lpText,         text to display
;        LPCSTR lpCaption,      window caption
;        UINT    uType          window behaviour
;       )
mov     rcx,0              ; no window owner
lea     rdx,[msg]          ; lpText
lea     r8,[cap]           ; lpCaption
mov     r9d,MB_OK          ; window with OK button
sub     rsp,32             ; shadowspace
call    MessageBoxA        ; returns IDOK=1 if OK button selected
add     rsp,32
leave
ret
```

清单 40-2 `hellow.asm`

图 40-2 展示了输出结果。

![../images/483996_1_En_40_Chapter/483996_1_En_40_Fig2_HTML.jpg](img/483996_1_En_40_Fig2_HTML.jpg)

图 40-2 `hellow.asm` 输出

当然，你可能会质疑，使用汇编语言是否为 Windows 程序构建 GUI 的正确选择。为此目的，使用 C 或 C++ 要容易得多，并且在计算密集的部分再调用汇编语言。

无论如何，你可以选择任何一本优秀的关于使用 C 或 C++ 进行 Windows 编程的书籍（其中会讲解 Windows API），然后通过提供正确的寄存器，像我们演示的那样调用函数，将所有函数调用转换为汇编语言。当然，像错误检查这样的复杂功能是必需的，而在高级语言中开发这些功能要容易得多。

## 总结

在本章中，你学习了以下内容：

*   如何使用 Windows API
*   如何向 Windows 命令行界面（PowerShell）写入消息
*   如何使用指令 `GetStdHandle`、`WriteConsole` 和 `WriteFile`
*   如何创建一个带按钮的窗口