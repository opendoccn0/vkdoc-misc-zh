# 元组

## 概念与实现

在大多数编程语言中，一些常见的数据结构（如数组或列表）是“内置”的，但在底层，它们通常与用户自定义的数据结构工作方式相同。为了实现任意数据结构，这些语言提供了称为记录、结构体、对象等的特殊机制。其恰当的术语应是“元组”。这种数据结构由多个字段组成，每个字段要么包含一个原始值、另一个元组，要么是指向任意类型其他元组的指针。通过这种方式，元组可以表示任何结构，包括嵌套结构和递归结构。在类型理论的语境下，这类结构被称为`积类型`。

元组是一种抽象的数据结构，其唯一的接口是字段访问函数：通过名称（命名元组）或索引（匿名元组）访问。它可以有多种实现方式，但更倾向于使用具有常量时间访问能力的连续内存变体。然而，在许多语言（尤其是动态语言）中，程序员经常使用列表或动态数组来创建一次性临时元组。Python 有专门的元组数据类型（通常为此目的使用），但它在底层是一种链式数据结构。

## Python 示例

以下 Python 函数将返回数字 `x` 的整数部分和余数部分组成的元组（用括号表示）：

```python
def truncate(x):
    dec = int(x)
    rem = x - dec
    return (dec, rem)
```

这是一种简单但效率不高的方式，当字段数量较少且结构生命周期较短时，它可能仍有其用武之地。然而，从效率和代码清晰度两方面考虑，更好的方法是使用预定义的结构。

## Lisp 中的结构体

在 Lisp 中，元组被称为“结构体”，并使用 `defstruct` 定义，默认情况下它采用连续存储表示（尽管也有选项可以在底层使用链表）。以下是简单二元数据结构的定义，它有两个字段（在 Lisp 术语中称为“槽位”）——`left` 和 `right`：

```lisp
(defstruct pair
  left
  right)
```

实际上，`defstruct` 宏会生成多个定义：结构体类型、构造函数（命名为 `make-pair`，带有两个关键字参数 `:left` 和 `:right`），以及字段访问器 `pair-left` 和 `pair-right`。此外，一个通用的 `print-object` 方法（适用于结构体）也能用于我们的新结构，并且还有一个读取器宏可以从打印形式中恢复它。以下代码展示了这一切如何协同工作：

```lisp
CL-USER> (make-pair :left "foo" :right "bar")
#S(PAIR :LEFT "foo" :RIGHT "bar")
CL-USER> (pair-right (read-from-string (prin1-to-string *)))
"bar"
```

`prin1-to-string` 和 `read-from-string` 是互补的 Lisp 函数，它们允许以计算机可读的形式打印值（如果提供了适当的打印函数）并重新读取它。对人类和计算机都友好的良好打印表示对于代码的透明性至关重要，决不能忽视。

## 定制与库

定义的每个部分都可以进行定制。例如，如果我们计划频繁使用二元组，可以通过指定 `(:conc-name nil)` 属性来省略 `pair-` 前缀。以下是 RUTILS 库中改进后的 `pair` 定义及其简写构造函数（本书将使用该库）。它使用 `:type list` 分配以与解构宏集成：

```lisp
(defstruct (pair (:type list) (:conc-name nil))
  "A generic pair with left (LT) and right (RT) elements."
  lt rt)

(defun pair (x y)
  "A shortcut to make a pair of X and Y."
  (make-pair :lt x :rt y))
```