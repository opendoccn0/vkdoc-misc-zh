# 23. 内联汇编

本章我们将使用 C 编程语言来解释内联汇编。你可以在 C 程序中编写汇编指令。大多数情况下，不建议这样做，因为当今的 C 编译器设计得非常出色，只有技艺非常精湛的汇编程序员才能超越 C 代码的性能。事实上，使用内联汇编会使 C 或 C++ 编译器更难优化包含内联汇编的代码。

此外，C 编译器不会对你的汇编指令进行任何错误检查；你只能自己找到所有问题。而且，访问 C 程序正在使用的内存和寄存器可能会带来风险。然而，许多网络文章都使用带内联汇编的 C 语言来解释底层功能，因此了解如何阅读这类代码会很有用。

内联汇编有两种类型：基本内联汇编和扩展内联汇编。

## 基本内联汇编

我们先从一个基本内联汇编的例子开始。参见清单 23-1 和清单 23-2。

```
## makefile inline1.c
inline1: inline1.c
gcc -o inline1 inline1.c -masm=intel -no-pie
```

清单 23-2 makefile

```
// inline1.c
#include <stdio.h>
int x=11, y=12, sum, prod;
int subtract(void);
void multiply(void);
int main(void)
{
    printf("这两个数字是 %d 和 %d\n",x,y);
    __asm__(
        ".intel_syntax noprefix;"
        "mov rax,x;"
        "add rax,y;"
        "mov sum,rax"
    );
    printf("总和是 %d.\n",sum);
    printf("差值是 %d.\n",subtract());
    multiply();
    printf("乘积是 %d.\n",prod);
}
int subtract(void)
{
    __asm__(
        ".intel_syntax noprefix;"
        "mov rax,x;"
        "sub rax,y"                // 返回值在 rax 中
    );
}
void multiply(void)
{
    __asm__(
        ".intel_syntax noprefix;"
        "mov rax,x;"
        "imul rax,y;"
        "mov prod,rax"   // 无返回值，结果在 prod 中
    );
}
```

清单 23-1 inline1.c

请注意 `makefile` 中的额外参数，即 `-masm=intel`。在使用内联汇编时，这个参数是必需的。

前面的例子展示了一个所谓的*基本*内联汇编程序。在 `main` 程序中，先对两个变量进行加法运算；然后调用一个函数对两个变量进行减法运算，接着再调用另一个函数对两个变量进行乘法运算。如果你想在基本内联汇编程序中访问这些变量，你需要将它们声明为全局变量，即在任何函数外部声明它们。如果这些变量不是全局的，`gcc` 会报错说找不到它们。但是，全局变量容易出错，例如命名冲突。此外，当你在汇编代码中修改寄存器时，你可能需要在调用内联汇编之前保存它们，并在离开内联汇编时将其恢复为原始值，否则有让程序崩溃的风险。被内联汇编修改的寄存器称为*被破坏*的寄存器。

在 `__asm__(...)` 括起来的汇编部分中，第一个语句表明我们想使用不带前缀的 Intel 语法。（请回忆第 3 章关于 Intel 语法和 AT&T 语法风格的讨论。）然后我们像往常一样使用汇编指令，并以 `;` 或 `\n` 终止。最后一个汇编指令不必以 `;` 或 `\n` 终止。请注意全局变量的使用。我们很幸运，因为破坏寄存器并没有导致程序崩溃。为了避免这种寄存器破坏和全局变量的使用，你需要使用扩展内联汇编，如下一节所示。

图 23-1 展示了输出结果。

![图 23-1 inline1.c 的输出](img/483996_1_En_23_Fig1_HTML.jpg)

## 扩展内联

清单 23-3 和清单 23-4 展示了扩展内联汇编的示例。

```
## makefile inline2.c
inline2: inline2.c
gcc -o inline2 inline2.c -masm=intel -no-pie
```

清单 23-4 makefile

```
// inline2.c
#include <stdio.h>
int a=12;    // 全局变量
int b=13;
int bsum;
int main(void)
{
    printf("全局变量是 %d 和 %d\n",a,b);
    __asm__(
        ".intel_syntax noprefix\n"
        "mov rax,a \n"
        "add rax,b \n"
        "mov bsum,rax \n"
        :::"rax"
    );
    printf("全局变量的扩展内联求和结果是 %d.\n\n", bsum);
    int x=14,y=16, esum, eproduct, edif;   // 局部变量
    printf("局部变量是 %d 和 %d\n",x,y);
    __asm__(
        ".intel_syntax noprefix;"
        "mov rax,rdx;"
        "add rax,rcx;"
        :"=a"(esum)
        :"d"(x), "c"(y)
    );
    printf("扩展内联求和结果是 %d.\n", esum);
    __asm__(
        ".intel_syntax noprefix;"
        "mov rbx,rdx;"
        "imul rbx,rcx;"
        "mov rax,rbx;"
        :"=a"(eproduct)
        :"d"(x), "c"(y)
        :"rbx"
    );
    printf("扩展内联乘积结果是 %d.\n", eproduct);
    __asm__(
        ".intel_syntax noprefix;"
        "mov rax,rdx;"
        "sub rax,rcx;"
        :"=a"(edif)
        :"d"(x), "c"(y)
    );
    printf("扩展内联汇编的差是 %d.\n", edif);
}
```

清单 23-3 inline2.c

汇编指令看起来有所不同；具体来说，这里使用了模板，如下所示：

```
asm (
汇编代码
: 输出操作数                  /* 可选 */
: 输入操作数                   /* 可选 */
: 被破坏寄存器列表      /* 可选 */
);
```

在汇编代码之后，使用了额外的可选信息。以上述代码中的内联乘法为例（在此重复）：

```
__asm__(
    ".intel_syntax noprefix;"
    "mov rbx,rdx;"
    "imul rbx,rcx;"
    "mov rax,rbx;"
    :"=a"(eproduct)
    :"d"(x), "c"(y)
    :"rbx"
);
printf("扩展内联乘积结果是 %d.\n", eproduct);
```

每个可选行都以冒号（`:`）开头，你必须严格遵守指令的顺序。`a`、`d`、`c` 被称为*寄存器约束*，它们分别映射到寄存器 `rax`、`rdx` 和 `rcx`。以下是寄存器约束到寄存器的映射关系：

```
a -> rax, eax, ax, al
b -> rbx, ebx, bx, bl
c -> rcx, ecx, cx, cl
d -> rdx, edx, dx, dl
S -> rsi, esi, si
D -> rdi, edi, di
r -> 任意寄存器
```

第一个可选行中的 `:"=a"(eproduct)` 表示输出将在 `rax` 中，并且 `rax` 将引用变量 `eproduct`。寄存器 `rdx` 引用 `x`，`rcx` 引用 `y`，这些都是输入变量。

最后，请注意 `rbx` 在代码中被视为被破坏的寄存器，并且会被恢复为其原始值，因为它已在被破坏寄存器列表中声明。在本例中，将其标记为被破坏并不会导致程序崩溃；这仅仅是为了演示该用法。关于内联汇编，可以在互联网上找到大量信息，但如前所述，你只需要在特定情况下使用内联汇编。请记住，使用内联汇编会降低 C 代码的可移植性。参见图 23-2。

![图 23-2 inline2.c 输出](img/483996_1_En_23_Fig2_HTML.jpg)

在后续章节中，我们将介绍如何在 Windows 中使用汇编。值得一提的是，Visual Studio 在 x64 处理器上不支持内联汇编；它仅在 x86 处理器上受支持。然而，`gcc` 没有这个限制。

## 总结

在本章中，你学习了以下内容：

* 基本内联汇编
* 扩展内联汇编