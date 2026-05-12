# 12. 函数

汇编语言不是一种“结构化语言”。看看那些众多的 `jmp` 指令和标签，它们使得程序执行可以前后跳跃和来回跳转。现代高级编程语言拥有诸如 `do...while`、`while...do`、`case` 等结构。而汇编语言并非如此。

但是，与现代编程语言类似，汇编语言也拥有函数和过程，以帮助你赋予代码更多的结构。稍微较真一下：函数执行指令并返回一个值。过程执行指令但不返回值。

在本书中，我们已经使用过函数；也就是说，我们使用过一个名为 `printf` 的外部函数，它是一个 C 语言库函数。在本章中，我们将介绍简单的函数；在后续章节中，我们将介绍函数的重要方面，例如栈对齐、外部函数以及调用约定。

## 编写一个简单的函数

清单 12-1 展示了一个汇编程序的示例，其中包含一个用于计算圆面积的简单函数。

```
; function.asm
extern printf
section .data
radius      dq    10.0
pi          dq    3.14
fmt         db    "The area of the circle is %.2f",10,0
section .bss
section .text
global main
;----------------------------------------------
main:
push  rbp
mov   rbp, rsp
call  area              ; call the function
mov   rdi,fmt           ; print format
movsd xmm1, [radius]    ; move float to xmm1
mov   rax,1             ; area in xmm0
call  printf
leave
ret
;----------------------------------------------
area:
push  rbp
mov   rbp, rsp
movsd xmm0, [radius]    ; move float to xmm0
mulsd xmm0, [radius]    ; multiply xmm0 by float
mulsd xmm0, [pi]        ; multiply xmm0 by float
leave
ret
清单 12-1
function.asm
```

图 12-1 显示了输出结果。

![../images/483996_1_En_12_Chapter/483996_1_En_12_Fig1_HTML.jpg](img/483996_1_En_12_Fig1_HTML.jpg)

*图 12-1 function.asm 输出*

这里有一个主部分，和之前一样通过标签 `main` 标识，然后是一个函数，通过标签 `area` 标识。在 `main` 中，调用了函数 `area`，该函数使用存储在内存位置中的变量 `radius` 和 `pi` 来计算圆的面积。如你所见，函数必须有一个序言和一个尾声，类似于 `main`。

计算出的面积存储在 `xmm0` 中。从函数返回到 `main` 后，调用 `printf`，此时 `rax` 包含值 1，意味着有一个 xmm 寄存器需要被打印。我们在这里引入了一条新指令：`leave`。该指令执行的操作与 `mov rsp`、`rbp` 和 `pop rbp`（尾声）相同。

如果你从函数返回一个值，则对于浮点数值使用 `xmm0`，对于其他值（如整数或地址）使用 `rax`。函数参数 `pi` 和 `radius` 位于内存中。目前这样是可以的，但更好的做法是使用寄存器和栈来存储函数参数。使用内存变量将值传递给函数可能会导致 `main` 中使用的值与函数中使用的值之间产生命名冲突，并使你的代码“可移植性”降低。



## 更多函数

接下来我们用另一个示例（见代码清单 12-2）来讨论函数的更多特性。

```
; function2.asm
extern printf
section .data
radius      dq    10.0
section .bss
section .text
;----------------------------------------------
area:
section .data
.pi  dq    3.141592654      ; 局部于 area
section .text
push  rbp
mov   rbp, rsp
movsd      xmm0, [radius]
mulsd      xmm0, [radius]
mulsd      xmm0, [.pi]
leave
ret
;----------------------------------------------
circum:
section .data
.pi  dq     3.14        ; 局部于 circum
section .text
push  rbp
mov   rbp, rsp
movsd       xmm0, [radius]
addsd       xmm0, [radius]
mulsd       xmm0, [.pi]
leave
ret
;----------------------------------------------
circle:
section .data
.fmt_area  db    "The area is %f",10,0
.fmt_circum      db    "The circumference is %f",10,0
section .text
push  rbp
mov   rbp, rsp
call  area
mov   rdi,.fmt_area
mov   rax,1            ; area in xmm0
call  printf
call  circum
mov   rdi,.fmt_circum
mov   rax,1            ; circumference in xmm0
call  printf
leave
ret
;----------------------------------------------
global main
main:
push  rbp
mov   rbp, rsp
call  circle
leave
ret
代码清单 12-2
function2.asm
```

这里，`main` 调用了函数 `circle`，而 `circle` 又调用了 `area` 和 `circum` 函数。因此，函数可以调用其他函数。事实上，`main` 本身也只是一个调用其他函数的函数。但请注意，函数不能嵌套，这意味着函数内部不能包含其他函数的代码。

此外，函数可以拥有自己的节（如 `.data`、`.bss` 和 `.text`）。变量 `pi` 和 `fmt` 前的点号表示什么意思？点号表示这是一个局部变量，意味着该变量仅在声明它的函数内部可见。在 `area` 函数中，我们使用的 `pi` 值与 `circum` 函数中使用的 `pi` 值是不同的。在 `main` 的 `.data` 节中声明的变量 `radius` 在此源代码清单中的所有函数（包括 `main`）中都是可见的。我们始终建议尽可能使用局部变量；这能降低变量名冲突的风险。

图 12-2 展示了该程序的输出结果。

![../images/483996_1_En_12_Chapter/483996_1_En_12_Fig2_HTML.jpg](img/483996_1_En_12_Fig2_HTML.jpg)

图 12-2

`function2.asm` 的输出结果

## 本章小结

在本章中，你学习了以下内容：

*   如何使用函数。
*   函数可以拥有自己的 `section .data` 和 `section .bss`。
*   函数不能嵌套。
*   函数可以调用其他函数。
*   `main` 也只是一个函数。
*   如何使用局部变量。

## 栈对齐与栈帧

当主程序调用一个函数时，会在栈上压入一个 8 字节的返回地址。该 8 字节地址是函数结束后要执行的那条指令的地址。因此，当函数结束时，程序执行流程会从栈中找到这个返回地址，并继续执行函数调用之后的指令。在函数内部，我们也可以将栈用于其他目的。每当你向栈推送数据时，栈指针会减少 8 字节；每当你从栈弹出数据时，栈指针会增加 8 字节。因此，我们必须确保在离开函数前将栈“恢复”到适当的值。否则，正在执行的程序将无法获得函数调用后要执行的指令的正确地址。

### 栈对齐

在英特尔手册中，你会看到这样的要求：**调用函数时，栈必须保持 16 字节对齐**。这听起来有点奇怪，因为栈本身是建立在 8 字节（或 64 位）内存上的。原因是存在一些 SIMD 指令，它们可以对更大的数据块执行并行操作，而这些 SIMD 指令可能要求这些数据在内存中的地址是 16 的倍数。在之前的示例中，当我们使用 `xmm` 寄存器调用 `printf` 时，我们已将栈按 16 字节对齐，只是没有明确告诉你。回到关于浮点运算的第 11 章，那里我们通过注释掉 `push rbp` 和 `pop rbp` 导致程序崩溃。程序崩溃的原因正是删除了这些指令导致栈不再对齐。如果你在不使用 `xmm` 寄存器的情况下调用 `printf`，或许可以绕过栈对齐的要求，但如果不这样做，总有一天会遇到 Bug。

我们将在后续章节中讨论 SIMD 和对齐问题，所以如果你对前面的解释不太理解，也不必担心。目前只需记住：当你调用一个函数时，需要将栈对齐到地址为 16 字节倍数的位置。

就处理器而言，`main` 也只是一个函数。在你的程序开始执行之前，栈是对齐的。在 `main` 即将开始执行之前，一个 8 字节的返回地址会被压入栈中，这意味着在 `main` 开始时栈是不对齐的。如果在 `main` 开始执行到调用某个函数之间没有操作栈，那么栈指针 `rsp` 就不是 16 字节对齐的。你可以通过查看 `rsp` 来验证：如果 `rsp` 的末尾是 0，则表示它是 16 字节对齐的。为了让它末尾为 0，你需要在栈上压入一些东西，使其变为 16 字节对齐。当然，之后不要忘记相应的 `pop` 指令。

这种对齐要求是使用序言和尾声的原因之一。在 `main` 和函数中，第一条指令应该向栈压入一些东西来使其对齐。这就是使用序言指令 `push rbp` 的原因。`rbp` 寄存器也被称为*基址指针*。

我们为什么要使用 `rbp`？在序言中，当使用栈帧（稍后解释）时，`rbp` 会被修改，因此在 `rbp` 用于栈帧之前，会先将其压入栈中，以便在返回时恢复其值。即使不构建栈帧，`rbp` 也是对齐栈的理想候选，因为它不用于向函数传递参数。参数传递将在本章后面讨论。在序言中，我们还会使用指令 `mov rbp, rsp`。这条指令保存了 `rsp`，即包含返回地址的栈指针。序言指令在尾声中会被反转执行；不用说，最好不要乱动 `rbp`！在后续章节中，你会看到其他一些对齐栈的方法。

代码清单 13-1 展示了一些可供测试的源代码。在 SASM 中调试和单步执行程序时，请留意 `rsp`。尝试注释掉 `push rbp` 和 `pop rbp`，看看会发生什么。如果程序在未对齐栈的情况下执行到 `printf`，程序将会崩溃。这是因为 `printf` 绝对要求栈对齐。

在这个程序中，我们没有使用完整的序言和尾声；也就是说，我们没有构建栈帧。我们仅用 `push` 和 `pop` 来演示对齐。

```
; aligned.asm
extern printf
section .data
fmt  db     "2 times pi equals %.14f",10,0
pi   dq     3.14159265358979
section .bss
section .text
;-----------------------------------------------
func3:
push  rbp
movsd       xmm0, [pi]
addsd       xmm0, [pi]
mov   rdi,fmt
mov   rax,1
call  printf     ; 打印一个浮点数
pop   rbp
ret
;-----------------------------------------------
func2:
push  rbp
call  func3 ; 调用第三个函数
pop   rbp
ret
;-----------------------------------------------
func1:
push  rbp
call  func2 ; 调用第二个函数
pop   rbp
ret
;-----------------------------------------------
global main
main:
push  rbp
call  func1 ; 调用第一个函数
pop   rbp
ret
代码清单 13-1
aligned.asm
```

注意，如果你执行了一定数量的调用（调用次数是偶数还是奇数，取决于你如何开始），即使你没有使用 push/pop 来对齐栈，栈也可能恰好是 16 字节对齐的，程序也不会崩溃。这纯粹是运气！



### 更多关于栈帧的内容

你可以区分两种类型的函数：分支函数和叶函数。分支函数包含对其他函数的调用，而叶函数则执行一些指令后直接返回父函数，不调用任何其他函数。

原则上，每次调用函数时，都需要构建一个栈帧。具体做法如下：在被调用函数中，首先将栈对齐到 16 字节边界，即执行 `push rbp`。然后将栈指针 `rsp` 保存到 `rbp` 中。离开函数时，恢复 `rsp` 并执行 `pop rbp` 来恢复 `rbp`。这就是函数序言（prologue）和尾声（epilogue）的作用。在函数内部，寄存器 `rbp` 作为指向原始栈位置的锚点。每当一个函数调用另一个函数时，新函数应构建自己的栈帧。

在叶函数内部，通常可以忽略栈帧和栈对齐；只要不操作栈，就没有必要。注意，当你在函数中调用例如 `printf` 时，你的函数就不再是叶函数了。类似地，如果函数不使用 SIMD 指令，也无需关心对齐问题。

编译器具有优化功能，有时当你查看编译器生成的代码时，会发现没有使用栈帧。这种情况发生在编译器在优化过程中发现不需要栈帧时。

无论如何，养成始终包含栈帧并检查栈对齐的习惯是个好习惯；这能在以后省去很多麻烦。包含栈帧的一个重要原因是 `GDB` 以及基于 `GDB` 的调试器（如 DDD 和 SASM）期望能找到栈帧。如果代码中没有栈帧，调试器会行为异常，例如忽略断点或跳过指令。可以拿前一章的代码（例如 `alife.asm`）做实验，注释掉函数序言和尾声，然后启动 `GDB` 观察发生了什么。

作为额外练习，用 SASM 或 `GDB` 查看前一章的代码（`function2.asm`），观察执行过程中栈是如何保持对齐的。

这里提供一个快捷方式：你可以用指令 `enter 0,0` 替代函数序言，用指令 `leave` 替代函数尾声。不过，`enter` 性能较差，所以如果你关心性能，可以继续使用 `push rbp` 和 `mov rbp, rsp`。而 `leave` 指令没有这样的性能问题。

## 本章小结

本章你学习了以下内容：

- 栈对齐
- 使用栈帧
- 使用 SASM 检查栈指针
- 进入和离开指令

