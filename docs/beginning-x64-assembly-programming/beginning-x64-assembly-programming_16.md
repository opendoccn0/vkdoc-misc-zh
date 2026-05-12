# 14. 外部函数

我们已经知道如何在源代码中创建和使用函数。但函数并不一定需要与主程序位于同一文件中。我们可以将函数编写并汇编在单独的文件中，然后在构建程序时将它们链接进来。我们已经多次用到的 `printf` 函数就是一个外部函数的例子。在计划使用外部函数的源文件中，使用关键字 `extern` 声明该函数，汇编器就知道无需寻找该函数的源代码。汇编器会假定该函数已经汇编在某个目标文件中。链接器会将外部函数插入进来，前提是它能在目标文件中找到该函数。

类似于使用 `printf` 这样的 C 函数，你可以构建自己的函数集，并在需要时进行链接。

## 构建与链接函数

**[列表 14-1]** 展示了一个示例程序，包含三个源文件，需分别保存为：`function4.asm`、`circle.asm` 和 `rect.asm`。还有一个新的 `makefile`。请仔细研究它。

```asm
; function4.asm
extern printf
extern c_area
extern c_circum
extern r_area
extern r_circum
global pi
section .data
pi         dq    3.141592654
radius     dq    10.0
side1      dq    4
side2      dq    5
fmtf  db   "%s %f",10,0
fmti  db   "%s %d",10,0
ca    db   "圆的面积为 ",0
cc    db   "圆的周长为 ",0
ra    db   "矩形的面积为 ",0
rc    db   "矩形的周长为 ",0
section .bss
section .text
global main
main:
push  rbp
mov   rbp,rsp
; 圆的面积
movsd  xmm0, qword [radius]    ; radius xmm0 参数
call   c_area                  ; 面积返回在 xmm0 中
; 打印圆的面积
mov   rdi, fmtf
mov   rsi, ca
mov   rax, 1
call  printf
; 圆的周长
movsd      xmm0, qword [radius] ; radius xmm0 参数
call  c_circum                  ; 周长在 xmm0 中
; 打印圆的周长
mov   rdi, fmtf
mov   rsi, cc
mov   rax, 1
call  printf
; 矩形的面积
mov   rdi, [side1]
mov   rsi, [side2]
call  r_area               ; 面积返回在 rax 中
; 打印矩形的面积
mov   rdi, fmti
mov   rsi, ra
mov   rdx, rax
mov   rax, 0
call  printf
; 矩形的周长
mov   rdi,  [side1]
mov   rsi,  [side2]
call  r_circum             ; 周长在 rax 中
; 打印矩形的周长
mov   rdi, fmti
mov   rsi, rc
mov   rdx, rax
mov   rax, 0
call  printf
mov rsp,rbp
pop rbp
ret
```

在上述源代码中，我们声明了一些函数为 `external`（外部函数），就像之前多次使用 `printf` 时做的那样。这里没有什么新内容。但我们也声明了变量 `pi` 为 `global`（全局变量）。这意味着该变量也将对外部函数可用。

**[列表 14-2]** 和 **[列表 14-3]** 展示了仅包含函数的单独文件。

```asm
; rect.asm
section .data
section .bss
section .text
;------------------------------------------------
global r_area
r_area:
section .text
push rbp
mov rbp,rsp
mov   rax, rsi
imul  rax, rdi
mov   rsp,rbp
pop rbp
ret
;------------------------------------------------
global r_circum
r_circum:
section .text
push rbp
mov rbp,rsp
mov   rax, rsi
add   rax, rdi
add   rax, rax
mov rsp,rbp
pop rbp
ret
```

```asm
; circle.asm
extern pi
section .data
section .bss
section .text
;------------------------------------------------
global c_area
c_area:
section .text
push rbp
mov rbp,rsp
movsd xmm1, qword [pi]
mulsd xmm0, xmm0       ;半径在 xmm0 中
mulsd xmm0, xmm1
mov rsp,rbp
pop rbp
ret
;------------------------------------------------
global c_circum
c_circum:
section .text
push rbp
mov rbp,rsp
movsd xmm1, qword [pi]
addsd xmm0, xmm0        ;半径在 xmm0 中
mulsd xmm0, xmm1
mov rsp,rbp
pop rbp
ret
```

在 `circle.asm` 中，我们想使用在主源文件中声明为 `global` 的变量 `pi`，顺便提一下，这不是个好主意，但我们在此仅作演示。像 `pi` 这样的全局变量很难跟踪，甚至可能导致同名的变量冲突。最佳实践是使用寄存器向函数传递值。这里，我们必须指定 `pi` 是 `external`（外部的）。`circle.asm` 和 `rect.asm` 各有两个函数，一个用于计算周长，一个用于计算面积。我们必须指明这些函数是 `global`（全局的），类似于主程序。当这些函数被汇编时，会添加必要的“额外开销”，使链接器能够将这些函数添加到其他目标代码中。



## 扩展 makefile

为了让这一切正常运作，我们需要一个扩展的 `makefile`，如清单 14-4 所示。

```
## 用于 function4、circle 和 rect 的 makefile
function4: function4.o circle.o rect.o
gcc -g -o function4 function4.o circle.o rect.o -no-pie
function4.o: function4.asm
nasm -f elf64 -g -F dwarf function4.asm -l function4.lst
circle.o: circle.asm
nasm -f elf64 -g -F dwarf circle.asm -l circle.lst
rect.o: rect.asm
nasm -f elf64 -g -F dwarf rect.asm -l rect.lst
清单 14-4
makefile
```

你需要从下往上阅读这个 `makefile`：首先，不同的汇编源文件被汇编成目标文件，然后这些目标文件在可执行文件 `function4` 中链接在一起。这里你可以看到使用 `make` 的强大之处。当你修改其中一个源文件时，得益于其树形结构，`make` 知道哪些文件需要重新汇编和链接。当然，如果你的函数已经很稳定并且不会再改变，则无需在每个 `makefile` 中都尝试重新汇编它们。只需将目标文件存储在某个方便的目录中，然后在 `makefile` 的 `gcc` 行中通过其完整路径引用该目标文件即可。目标文件是汇编或编译源代码的结果。它包含机器代码以及链接器所需的信息，例如需要哪些全局变量和外部函数才能生成有效的可执行文件。在我们的例子中，所有目标文件都与主源文件位于同一目录中，因此这里没有指定路径。

那么 `printf` 函数呢？为什么在 `makefile` 中没有引用 `printf`？嗯，`gcc` 足够聪明，它还会检查 C 库中源代码引用的函数。这意味着你不应使用 C 函数的名称来命名自己的函数！这会混淆所有人，更不用说你的链接器了。

在代码中，我们使用寄存器在主程序和函数之间传递值，这是最佳实践。例如，在调用 `r_area` 之前，我们将 `side1` 移入 `rdi`，将 `side2` 移入 `rsi`。然后我们在 `rax` 中返回计算出的面积。为了返回结果，我们本可以使用一个全局变量，类似于 `main` 的 `section .data` 部分中的 `pi`。但正如我们之前所说，应该避免这种做法。在下一章关于调用约定的内容中，我们将更详细地讨论这一点。

图 14-1 显示了此程序的输出。

![../images/483996_1_En_14_Chapter/483996_1_En_14_Fig1_HTML.jpg](img/483996_1_En_14_Fig1_HTML.jpg)

图 14-1

function4 的输出

在 SASM 中使用此示例时，你必须先汇编外部函数以获得目标文件。然后在 SASM 设置对话框的“构建”选项卡上，你需要在“链接选项”行中添加这些目标文件的位置。在这种情况下，链接选项行应如下所示（注意不要在该行中引入不必要的空格！）：

```
$PROGRAM.OBJ$ -g -o $PROGRAM$ circle.o rect.o -no-pie
```

## 本章小结

在本章中，你学习了以下内容：

-   如何使用外部函数
-   如何实现全局变量
-   如何使用 `makefile` 和外部函数
-   如何向函数传递值以及从函数返回值

