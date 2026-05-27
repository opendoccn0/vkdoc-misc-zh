# 正则表达式

搜索很可能是最重要的高级字符串操作。不仅如此，它也不仅限于子字符串搜索——对更复杂模式的匹配需求甚至更高。这些被称为"正则表达式"或简称为**正则**的模式，可以包含可选字符、重复、分支选择、反向引用等等。正则表达式在 Unix 命令行历史中扮演了重要角色，是臭名昭著的`grep`工具的核心技术，后来也成为 Perl 语言的基石。所有现代编程语言要么在标准库中支持它们，要么像 Lisp 那样通过高质量的第三方扩展（`cl-ppcre`）来支持。

我最喜欢的编程书籍之一《*代码之美*》中有一章，由布莱恩·克尼汉（Brian Kernighan）撰写，罗勃·派克（Rob Pike）编写代码，讲述了如何实现简单的正则匹配。它展示了如何轻松地对以下模式进行基础匹配：

```
c    匹配任意字面字符 c
.    匹配任意单个字符
^    匹配输入字符串的开头
$    匹配输入字符串的结尾
*    匹配前一个字符的零次或多次出现
```

下面将把书中的 C 代码翻译成等效的 Lisp 版本：

```lisp
(defun match (regex text)
  "在 TEXT 中搜索 REGEX。"
  (if (rtl:starts-with "^" regex)
      (match-here (rtl:slice regex 1) text)
      (dotimes (i (length text))
        (when (match-here regex (rtl:slice text i))
          (return t)))))
(defun match-here (regex text)
  "在 TEXT 的开头搜索 REGEX。"
  (cond ((= 0 (length regex))
         t)
        ((and (> (length regex) 1)
              (char= #\* (char regex 1)))
         (match-star (char regex 1) (rtl:slice regex 2) text))
        ((string= "$" regex)
         (= 0 (length text)))
        ((and (> (length text) 0)
              (member (char text 0) (list #\. (char text 0)))
              (match-here (rtl:slice regex 1) (rtl:slice text 1)))))
(defun match-star (c regex text)
  "在 TEXT 的开头搜索 C*REGEX。"
  (loop
    (when (match-here regex text) (return t))
    (setf text (rtl:slice text 1))
    (unless (and (> (length text) 0)
                 (member c (list #\. (char text 0))))
      (return))))
```

这是一个贪婪的线性算法。然而，现代的正则表达式远比这个朴素版本先进。它们包含诸如寄存器组（用于记录匹配特定子模式的文本跨度）、反向引用、非贪婪重复等等功能。实现这些功能将需要把简单的线性算法改为回溯算法。而整合所有这些功能，很快就会使上述代码变成一堆难以维护的混乱代码：这不仅仅是因为需要支持的情况数量众多，更是因为需要考虑它们之间复杂的相互依赖关系。

更糟糕的是，很快就需要求助于回溯方法。然而，回溯方法有一个严重的性能缺陷：对于某些输入模式，可能导致指数级的运行时间。例如，Perl 的正则引擎（PCRE）在标准硬件上，匹配一个 30 字符的字符串`aa..a`与模式`a? {15}a{15}`需要超过 60 秒；而我们接下来要讨论的另一种方法只需 20 微秒——速度快了一百万倍。并且，它处理一个 100 字符的类似字符串只需不到 200 微秒，而 Perl 则需要超过 10¹⁵ 年。^(（13）)

这个问题相当严重，甚至促使谷歌发布了他们自己的、具有严格线性性能保证的正则库——`RE2`。该库的目标并非在所有情况下都比其他引擎更快。尽管`RE2`保证了线性时间性能，但线性时间常数会因其处理正则表达式的方式所带来的开销而变化。从某种意义上说，`RE2`的行为是悲观的，而回溯引擎的行为是乐观的，因此在各种情况下它可能被超越。此外，它的目标也不是实现 PCRE 和其他引擎提供的所有功能。原则上，`RE2`不支持那些已知只有回溯解决方案的构造。因此，反向引用和环视（look-around）断言不被支持。

以上数据取自罗斯·考克斯（Russ Cox）的一篇开创性文章。他接着补充道：

> *从历史上看，正则表达式是计算机科学中一个光辉范例，展示了如何利用好的理论来产生好的程序。它们最初由理论家作为一种简单的计算模型而开发，但肯·汤普逊（Ken Thompson）在为 CTSS 系统实现文本编辑器 QED 时，将其引入了程序员的世界。丹尼斯·里奇（Dennis Ritchie）在 GE-TSS 系统上实现自己的 QED 版本时也紧随其后。汤普逊和里奇后来创建了 Unix，并将正则表达式带入了其中。到 20 世纪 70 年代末，正则表达式已成为 Unix 领域的核心特性，出现在 ed、sed、grep、egrep、awk 和 lex 等工具中。而如今，正则表达式也成了一个反面教材，展示了忽视好的理论如何导致糟糕的程序。当今流行工具所使用的正则表达式实现，其速度远低于许多三十年前 Unix 工具中的实现。*

## 正则匹配的线性时间方法

正则匹配的线性时间方法依赖于与 Aho-Corasick 算法类似的技术——有限状态机（FSM）。实际上，如果我们将正则表达式理解为遵循乔姆斯基语言层级中正则文法规则的一组语言，那么 FSM 正是其精确的理论计算模型。下面是一个简单正则表达式`a*b$`的 FSM 可能的样子：

![../images/502489_1_En_11_Chapter/502489_1_En_11_Figc_HTML.jpg](img/502489_1_En_11_Figc_HTML.jpg)

这种 FSM 被称为**NFA**（非确定性有限自动机），因为某些状态有多个可选的后续状态。另一种自动机类型是**DFA**（确定性有限自动机），它允许每个状态最多转移到一个状态。将正则表达式转换为 NFA 的方法称为汤普逊构造法。而 NFA 可以通过幂集构造法转换为 DFA，然后进行最小化以获得最优自动机。DFA 的执行效率比 NFA 更高，因为 DFA 在任一时刻只处于一个状态：它们永远不必在多个可能的下一状态之间进行选择。但构造过程需要额外的时间。无论如何，NFA 和 DFA 都保证了线性时间的执行。

汤普逊算法通过为每个子表达式构建部分 NFA，并为每个运算符采用不同的构造方法，逐步构建出完整的 NFA。这些部分 NFA 没有匹配状态；相反，它们有一个或多个悬空的箭头，指向空无。构造过程最终会将这些箭头连接到一个匹配状态：

- 用于匹配单个字符`e`的 NFA 是一个单一节点，带有一个用于输入箭头的插槽和一个标记为`e`的待连接输出箭头。

- 用于连接`e1e2`的 NFA 将`e1`机器的输出箭头连接到`e2`机器的输入箭头。

- 用于分支选择`e1|e2`的 NFA 添加一个新的起始状态，可以选择`e1`机器或`e2`机器。

- 用于`e?`的 NFA 使`e`机器与一条空路径进行分支选择。

- 用于`e*`的 NFA 使用相同的分支选择，但将匹配的`e`机器循环回起点。

- 用于`e+`的 NFA 也创建了一个循环，但要求至少经过`e`一次。

通过统计上述构造中的状态数量，我们可以看到该技术恰好为正则表达式中的每个字符或元字符创建一个状态。唯一的例外是构造`c{n}`或`c{n,m}`，它们需要分别将单字符自动机复制`n`或`m`次，但这仍然是一个常数数量。因此，最终 NFA 中的状态数量最多等于原始正则表达式的长度加上某个常数。

### 汤普森构造法的实现

借助 Lisp 的泛型函数，该算法的核心可以非常透明地实现。然而，要应用这些函数，我们首先需要将原始表达式转换为 sexp（基于树）形式。例如，在`CL-PPCRE`库中就支持这种表示形式：

```lisp
PPCRE> (parse-string "ab[0-9]+c$")
(:SEQUENCE "ab"
(:GREEDY-REPETITION 1 NIL (:RANGE #\0 #\9))
#\c
:END-ANCHOR)
```

解析是一个完整且独立的主题，将在后续讨论。但一旦我们完成了解析，我们就能够直接实现汤普森构造法：通过遍历解析树，并为每个状态输出自动机的相应部分。Lisp 的泛型函数是实现此类转换的绝佳工具，因为它们允许定义基于参数类型或参数标识进行选择的方法。而且这些方法可以独立添加，因此实现既清晰又易于扩展。我们将定义两个泛型函数：一个用于输出自动机片段（`th-part`），另一个用于辅助状态转移选择（`th-match`）。

# 有限状态机（FSM）的构建与运行

首先，让我们定义 FSM 的状态节点。我们将使用链接图表示法来表示自动机。因此，代码中 FSM 的变量将指向其起始节点，而该节点又会引用其他节点。此外，还有一个特殊的节点，负责记录匹配结果（`*matched-state*`）：

```
(defstruct th-state
  transitions)
(defparameter *initial-state* nil)
(defparameter *matched-state* (make-th-state))
(defun th-state (&rest transitions)
  "一个用于构建 TH-STATE 结构体的小型便捷函数。"
  (make-th-state :transitions (loop :for (cond state) :on transitions :by 'cddr
                                   :collect (rtl:pair cond state))))
```

## 定义节点生成器

现在，我们可以定义用于生成节点的泛型函数了：

```
(define-condition check-start-anchor () ())
(defgeneric th-part (next-state kind &rest args)
  (:documentation
   "生成特定 KIND（可能是关键字或原始字符串）的 TH-STATE 结构体，
    使用其他 ARGS 参数，并指向 NEXT-STATE 结构体。")
  (:method (next-state (kind (eql :sequence)) &rest args)
    (apply 'th-part (if (rest args)
                        (apply 'th-part :sequence (rest args))
                        next-state)
           (first args)))
  (:method (next-state (kind (eql :greedy-repetition)) &rest args)
    ;; 此方法可处理 *, +, {n} 和 {n,m} 正则表达式修饰符。
    ;; 在任何情况下，都存在一个固定非负长度的相同元素前缀序列，
    ;; 该序列必须无条件匹配，
    ;; 随后是一个有界或无界序列，
    ;; 若匹配失败，则会转移到下一个状态。
    (apply 'th-part
           (let ((*initial-state* next-state))
             (apply 'th-part next-state :sequence
                    (loop :repeat (or (second args) 1)
                          :collect (rtl:mklist (third args)))))
           :sequence (loop :repeat (first args)
                           :collect (rtl:mklist (third args)))))
  (:method (next-state (kind character) &rest args)
    (th-state kind next-state
              ;; 通常，*initial-state* 为 nil，
              ;; 即沿此路径的进一步计算将被中止，
              ;; 但对于某些变体 (? 或 *)，它们将正常继续到下一个状态。
              ;; 该特殊变量控制此设置，
              ;; 如您在 :greedy-repetition 方法中所见。
              t *initial-state*))
  (:method (next-state (kind (eql :end-anchor)) &rest args)
    (th-state nil *matched-state*
              t *initial-state*))
  (:method (next-state (kind (eql :start-anchor)) &rest args)
    ;; 这部分是独一无二的，因为所有其他部分都会消耗下一个字符
    ;; （我们这里不实现前瞻），但此部分不应该消耗字符。
    ;; 为了实现此行为，而又不增加向此函数传递搜索字符串的复杂性
    ;; （虽然稍后我们可能还需要这样做，但迄今为止我们都避免了），
    ;; 我们可以采用一种酷炫的 Lisp 技术：发出一个条件信号，
    ;; 该信号可以在顶层代码中专门处理。
    (signal 'check-start-anchor)
    next-state))
```

这里，我们为`th-part`定义了一些方法，它们专门针对以下模式：基本的表达式序列（`:sequence`）、贪婪重复（`:greedy-repetition`，对应正则表达式的`*`和`+`）、单个字符，以及单个符号`:start-anchor`和`:end-anchor`（对应正则表达式的`^`和`$`）。如您所见，其中一些方法根据第一个参数的标识进行分派（使用`eql`特化器），而与字符相关的方法则根据参数的类型进行特化。开发此功能时，我们可以使用`defmethod`添加更多方法。在整个解析树上运行`th-part`将生成完整的自动机；我们无需再做其他事情！

## 运行 FSM

要使用构建好的 FSM，我们将字符串作为输入来运行它。NFA 具有在面对下一个状态的选择时完美猜测的能力：为了在真实计算机上运行 NFA，我们必须找到一种模拟这种猜测的方法。一种方法是猜测一个选项，如果行不通，再尝试另一个。更高效地模拟完美猜测的方法是同时追踪所有可行的路径。在这种方法中，模拟允许机器同时处于多个状态。处理每个字符时，它会沿着所有与该字符匹配的箭头推进所有状态。在最坏情况下，NFA 每一步可能处于每一个状态，但这最终只会产生与字符串长度无关的常量级工作量，因此可以线性时间内处理任意大的输入字符串。其效率源于追踪可达状态集，而不是追踪使用哪些路径到达它们。在一个具有`n`个节点的 NFA 中，任何一步最多只能有`n`个可达状态：

```
(defun run-nfa (nfa str)
  (let ((i 0)
        (start 0)
        (matches (list))
        (states (list nfa)))
    ;; 这是针对 start-anchor 信号的对应处理代码
    (handler-bind ((check-start-anchor
                    ;; 如果字符串不在其开头，继续匹配
                    ;; ^... 正则表达式是没有意义的
                    (lambda (c)
                      (when (> i 0) (return-from run-nfa)))))
      (dovec (char (concatenate 'vector str
                                #(nil)))  ; end-anchor
        (let ((new-states (list)))
          (dolist (state states)
            (dolist (tr (th-state-transitions state))
              (when (th-match tr char)
                (case (rtl:rt tr)
                  (*matched-state* (push start matches))
                  ((nil) )  ; 忽略它
                  (t (pushnew (rtl:rt tr) new-states)))
                (return))))
          (if new-states
              (setf states new-states)
              (setf states (list nfa)
                    start nil)))
        (incf i)
        (unless start (setf start i))))
    matches))
```

`th-match`函数可以有多种方法，用于匹配单个字符、字符范围以及特定的谓词。其实现很简单，留给读者作为练习。

## 总结与性能考虑

总体而言，解释执行自动机是一种简单且健壮的方法。然而，如果我们想榨取所有可能的性能，我们可以将其直接编译为机器码。对于 DFA 来说，这要容易得多，因为每个状态最多只有两个可能的转移，因此自动机可以编译成一个多级条件判断，甚至是一个跳转表。