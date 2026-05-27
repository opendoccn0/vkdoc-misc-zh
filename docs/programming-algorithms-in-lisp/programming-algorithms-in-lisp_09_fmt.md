# 5. 数组

![../images/502489_1_En_5_Chapter/502489_1_En_5_Figa_HTML.png](img/502489_1_En_5_Figa_HTML.png)

数组与结构体一样，是最基础的数据结构，同时也是实现算法的默认选择。一维数组（也称为“向量”）是一种由相同类型元素组成的连续结构。在 Lisp 中，创建此类数组的方法之一是：

```lisp
CL-USER> (make-array 3)
#(0 0 0)
```

打印的结果是数组的字面量表示形式。这里显示数组持有 0，但这取决于具体实现。可以在数组初始化时设置额外的细节——例如 `:element-type`、`:initial-element`，甚至完整的内容：

```lisp
CL-USER> (make-array 3 :element-type 'list :initial-element nil)
#(NIL NIL NIL)
CL-USER> (make-array 3 :initial-contents '(1.0 2.0 3.0))
#(1.0 2.0 3.0)
```

如果你回读这样一个数组，你会得到一份内容相同的新副本：

```lisp
CL-USER> #(1.0 2.0 3.0)
#(1.0 2.0 3.0)
```

值得注意的是，元素类型的限制实际上并非限制；默认类型是 `T`。在这种情况下，数组将仅持有指向其元素的指针，而这些元素可以是任意类型。然而，如果我们指定更精确的类型，编译器或许能够通过将元素直接存储在数组空间的内存中来优化存储和访问。这主要对数值数组有用，但由于多种原因（包括存在可操作此类数组的向量 CPU 指令），它能为这些数组带来数量级上的性能差异。

我们创建的数组是可变的，也就是说，我们可以更改它们的内容，尽管我们无法调整它们的大小。访问数组元素的主要操作符是 `aref`。在本章中，你会在那些我们关心性能的代码片段里看到它：

```lisp
CL-USER> (let ((vec (make-array 3 :initial-contents '(1.0 2.0 3.0))))
           (print (aref vec 0))
           (print (rtl:? vec 1))
           (setf (aref vec 2) 4.0))
           (print (rtl:? vec 2))
           (aref vec 3))
1.0
2.0
4.0
; Evaluation aborted on #
```

在 Lisp 中，超出边界的数组访问，正如预期的那样，会导致错误。

也可以使用字面量表示法 `#()` 创建常量数组。实际上，这些常量在某些环境中是可以被更改的，但不要指望这种滥用会带来什么好结果——编译器会为此警告你：

```lisp
CL-USER> (let ((vec #(1.0 2.0 3.0)))
           (setf (aref vec 2) nil)
           (print vec))
; caught WARNING:
;   Destructive function (SETF AREF) called on constant data.
;   See also:
;     The ANSI Standard, Special Operator QUOTE
;     The ANSI Standard, Section 3.2.2.3
;
; compilation unit finished
;   caught 1 WARNING condition
#(1.0 2.0 NIL)
```

`RUTILS` 提供了更多选项，通过速记表示法轻松创建数组：

```lisp
RTL-USER> #v(1 2 3)
#(1 2 3)
RTL-USER> (vec 1 2 3)
#(1 2 3)
```

尽管结果看似相同，但它们并非如此。第一个版本创建了 `#(1 2 3)` 的可变模拟，而第二个版本还使其可调整（我们接下来将讨论可调整数组或动态数组）。

## 数组作为序列

向量是抽象 `sequence` 容器类型的代表之一，该类型具有以下基本接口：

*   查询序列长度：在 Lisp 中使用函数 `length` 执行。
*   按索引访问元素：`RUTILS` 的 `?` 操作符是最通用的变体，而数组的原生操作符是 `aref`，以及用于所有内置序列的更通用的 `elt`（这也包括列表，并且在某些实现中，还包括用户定义的所谓可扩展序列）。
*   获取子序列：标准为此提供了函数 `subseq`。

这些方法存在一些你应该注意的问题：

*   `length` 函数对于数组而言以 `O(1)` 时间运行，因为长度在数组结构中被跟踪。还有一种（更原始的）处理数组的方式，主要在 C 语言中使用，即不存储长度，而是使用一个特殊的终止“符号”来指示数组的结尾。例如，C 字符串有一个 `'\0'` 终止字符，而代表命令行参数的数组（在 Unix 系统调用 API 中，诸如 `exec` 函数）则以空指针终止。首先，从算法角度来看，这种方法效率不高，因为它需要 `O(n)` 时间来查询数组长度。更重要的是，它已被证明是众多灾难性安全漏洞的根源——即臭名昭著的“缓冲区溢出”系列错误。

*   `subseq` 函数会创建其参数的一部分的副本，这是一个开销很大的操作。这是一种函数式方法，作为默认设置是合适的，但许多算法不涉及子数组修改，对于它们来说，更高效的变体是使用共享结构变体，该变体不进行复制，而仅返回指向原始数组的指针。在 Lisp 标准中，这种选项通过所谓的位移数组提供，但使用起来有些繁琐。这就是为什么 `RUTILS` 中提供了一个更直接的版本，命名为 `slice`：

```lisp
CL-USER> (rtl:with ((vec (rtl:vec 1 2 3))
                    (part (rtl:slice vec 2)))
           (print part)
           (setf (aref part 0) 4)
           (print part)
           vec)
#(3)
#(4)
#(1 2 4)
```

除了基本操作之外，Lisp 中的序列还是许多高阶函数（例如 `find`、`position`、`remove-if` 等）的目标。我们将在本书后面继续讨论它们的用法。