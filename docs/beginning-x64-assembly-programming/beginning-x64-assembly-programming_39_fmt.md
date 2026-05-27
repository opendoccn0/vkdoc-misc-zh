# 39. 你好，Windows 世界

在本章及下一章中，我们将开始在 Windows 上进行汇编编码。与 Linux 类似，最好安装一个 Windows 虚拟机。你可以通过以下链接下载 90 天 Windows 10 试用版的许可证：[`https://www.microsoft.com/en-us/evalcenter/evaluate-windows-10-enterprise`](https://www.microsoft.com/en-us/evalcenter/evaluate-windows-10-enterprise)。安装 Windows 10 试用版并进行更新（更新可能需要一段时间）。

## 开始使用

微软开发了自己的汇编器，名为 `MASM`，它包含在 Visual Studio 中。能够使用 Visual Studio 无疑是一个优势，因为它是一个全面的开发工具。`MASM` 中使用的汇编指令与 `NASM` 相同，但汇编伪指令却大相径庭。配置和学习 Visual Studio 有一定的学习曲线，这取决于你之前作为 Windows 开发者的经验。

为了缓解这种文化冲击，本书将在 Windows 上使用 `NASM`，并使用命令行界面。我们在之前的章节中已经了解了 Linux 上的 `NASM`，这为我们提供了先发优势。不过，自行切换到 `MASM` 应该也不会太困难。

如果你想为 Windows 开发，学习使用 Visual Studio 是值得的。你甚至可以在互联网上找到如何将 `NASM` 与 Visual Studio 结合使用的方法。

请在互联网上找到适用于 Windows 的 `NASM` 并安装它（当前地址：[`https://www.nasm.us/pub/nasm/releasebuilds/2.14.03rc2/win64/`](https://www.nasm.us/pub/nasm/releasebuilds/2.14.03rc2/win64/)）。确保你的 Windows 环境路径变量中有一个条目指向你安装 `NASM` 的文件夹。参见图 39-1。你可以在命令行界面中使用 `nasm -v` 验证 `NASM` 的安装。

![../images/483996_1_En_39_Chapter/483996_1_En_39_Fig1_HTML.jpg](img/483996_1_En_39_Fig1_HTML.jpg)

图 39-1 Windows 10 环境路径变量

我们还将使用一个版本的 `MinGW`（Minimalist GNU for Windows），这是一套移植到 Windows 的 Linux 开发工具。`MinGW` 将允许我们使用 `make` 和 `GCC` 工具，这些工具在本书的前面章节中我们已经经常使用。你需要安装的版本是 `MinGW-w64`。在开始下载和安装之前，如果你计划在 Windows 上使用 `SASM`，请注意 `SASM` 会在其自己的子目录中安装 `NASM` 和一些 `MinGW-w64` 工具（`make` 除外）。如果你手动安装 `SASM` 和 `MingGW-w64`，最终会得到重复的安装。在 `SASM` 设置中，你可以配置 `SASM` 使用你自己安装的 `NASM` 和 `GCC` 版本，而不是 `SASM` 自带的旧版本。

目前你可以在这里找到 `MinGW-w64` 的下载文件：[`http://mingw-w64.org/doku.php/download`](http://mingw-w64.org/doku.php/download)。选择 `MingW-W64-builds`，下载并安装它，然后在安装窗口中选择 `x86_64`。

前往 Windows 环境变量，将 `MinGW-W64` 的 `bin` 文件夹路径添加到环境变量 `path` 中，如图 39-1 所示。`bin` 文件夹包含 `GCC`。更新路径变量后，前往 PowerShell 命令行界面并输入 `gcc -v` 来验证安装。

下载 win64 版本的 `SASM`（[`https://dman95.github.io/SASM/english.html`](https://dman95.github.io/SASM/english.html)），如果你想让 `SASM` 使用新版本的 `NASM` 和 `GCC`，请修改构建设置，指向你新安装的 `NASM` 和 `GCC`。不要忘记在 Windows 环境路径变量中添加 `SASM` 的条目。

如果你在 Windows 上没有偏好的文本编辑器，请安装 Notepad++。它很简单，并且为大量编程语言提供语法高亮，包括汇编语言。而且你可以轻松地将编码设置为 UTF-8、UTF-16 等。你可以在菜单栏的“语言”下找到汇编语言设置。

令人烦恼的是 `MinGW-w64` 没有 `make` 命令，只提供了 `ming32-make.exe`，这是一个很长的命令，使用起来不方便。为了解决这个问题，用 Notepad++（以管理员身份运行）创建一个 `make.bat` 文件，包含下面这一行：

```bat
mingw32-make.exe
```

将该文件以 UTF-8 格式保存在 `MinGW-W64` 的 `bin` 文件夹中。

如果你在 Windows 上遇到困难，这里有一些提示：

- 要以管理员身份打开应用程序，请右键单击应用程序图标，然后选择*以管理员身份运行*选项。

- 能够方便地访问 PowerShell（Windows 命令行界面）总是很方便的。要打开它，请在底部任务栏的搜索框中输入 `PowerShell`，然后点击*打开*。任务栏上会出现一个 PowerShell 图标；右键单击此图标并选择*固定到任务栏*。

- 在显示文件或目录图标的窗口中，同时按下 Shift 键并右键单击，在弹出的菜单中，你可以选择*在此处打开 PowerShell 窗口*。

- 要显示隐藏的文件和目录，请单击任务栏上的文件资源管理器图标。打开*查看*菜单项并选择*隐藏的项目*。

- 要查找环境变量，请在任务栏的搜索框中输入 `environment variables`。

## 编写一些代码

现在你已经准备好开始编码了。清单 39-1 和清单 39-2 展示了我们的第一个程序。

```makefile
hello.exe: hello.obj
	gcc -o hello.exe hello.obj
hello.obj: hello.asm
	nasm -f win64  -g -F cv8 hello.asm -l hello.lst
```

清单 39-2 `makefile`

```asm
; hello.asm
extern printf
section .data
msg   db 'Hello, Windows World!',0
fmt   db "Windows 10 says: %s",10,0
section .text
global main
main:
push rbp
mov rbp,rsp
mov   rcx, fmt
mov   rdx, msg
sub   rsp,32
call  printf
add   rsp,32
leave
ret
```

清单 39-1 `hello.asm`

这里没什么特别的，对吧？或者有呢？

嗯，首先是 `sub rsp,32`，在 Linux 中我们用它来创建栈变量。通过这条指令，我们在调用函数之前在栈上创建了*影子空间*。稍后会详细介绍。`printf` 函数执行完毕后，我们用 `add rsp,32` 恢复栈，在这个例子中这不是严格必需的，因为栈会被 `leave` 指令恢复。我们用来向 `printf` 传递参数的寄存器与 Linux 中使用的不同。这是因为 Windows 中的调用约定与 Linux 中的调用约定不同。Windows 要求你使用 Microsoft x64 调用约定，而 Linux 要求你使用 System V 应用程序二进制接口，也称为 System V ABI。

你可以在这里找到 Microsoft 调用约定的概述：[`https://docs.microsoft.com/en-us/cpp/build/x64-calling-convention?view=vs-2019`](https://docs.microsoft.com/en-us/cpp/build/x64-calling-convention%253Fview%253Dvs-2019)。这个页面有时会移动；如果你找不到它，请在 Microsoft 网站上搜索 x64 调用约定。以下是简要说明：

- 整数参数按顺序在 `rcx`、`rdx`、`r8` 和 `r9` 中传递。

- 如果你想传递更多参数，可以将它们压入栈中。

- 浮点参数在 `xmm0-xmm3` 寄存器中传递；更多参数使用栈传递。

- 寄存器 `rcx`、`rdx`、`r8`、`r9`，以及另外的 `rax`、`r10`、`r11`、`xmm4` 和 `xmm5` 是易失性的，这意味着如果需要，调用方必须保存它们。其他寄存器由被调用方保存。

- 调用方需要在栈上提供一个 32 字节的空间（*影子空间*），用于向被调用方传递四个函数参数，即使被调用方不需要这么多参数。

- 与 Linux 一样，栈必须 16 字节对齐。

图 39-2 显示了我们的第一个程序的输出。

![../images/483996_1_En_39_Chapter/483996_1_En_39_Fig2_HTML.jpg](img/483996_1_En_39_Fig2_HTML.jpg)

图 39-2 `hello.asm` 输出

## 调试

如果你启动 `GDB` 来调试我们的第一个程序，你会大吃一惊。你可以执行许多命令，但逐步执行代码将无法工作。你将看到以下信息：

```
Single stepping until exit from function main,
which has no line number information.
0x0000000000402a60 in printf ()
```

这意味着 `GDB` 在这里用途有限！不过，`SASM` 可以解决这个问题。`SASM` 似乎没有这个问题。在我们的 `makefile` 中，我们仍然包含了调试标志；也许在未来的 `GDB` 版本中，这个问题会得到解决。在 `makefile` 中，我们指定 `cv8`（Microsoft CodeView 8）作为调试格式。

## 系统调用

在我们的示例代码中，我们使用了 `printf`，而不是像第一个 Linux 汇编程序那样使用 `syscall`。这是有原因的：在 Windows 中你不使用系统调用。Windows 有系统调用，但它们仅供“内部”使用。当你想要访问系统资源时，需要使用 Windows API。当然，你可以在 Windows 代码中或互联网上挖掘，找出 Windows 的系统调用是什么，但要知道，较新版本的 Windows 可能会更改系统调用的用途，如果你使用它们，可能会破坏你的代码。

## 总结

在本章中，你了解了以下内容：

- 如何在 Windows 中安装和使用 `NASM`、`SASM` 以及 Linux 开发工具
- Windows 中的调用约定与 Linux 中的不同
- 最好不要使用系统调用