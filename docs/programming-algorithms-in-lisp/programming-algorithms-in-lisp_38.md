# 语法

正则表达式之所以被称为“正则”，是有原因的：存在一种相应的数学形式体系“正则语言”，它源自诺姆·乔姆斯基所整理的语法层级体系。该层级体系分为四个级别，每一级都能表达更复杂的语言。并且，每个级别都有一种对应的计算模型：

- 0 型：递归可枚举（或通用）语法——图灵机
- 1 型：上下文有关（或上下文敏感）语法——线性有界自动机
- 2 型：上下文无关语法——下推自动机
- 3 型：正则语法——有限状态机

我们已经讨论了该层级体系的最底层。正则语言是最受限的（因此也最容易实现）：例如，你可以写一个正则表达式 `a{15}b{15}`，但无法表达任意 `n` 的 `a{n}b{n}`，即无法确保 `b` 重复的次数与 `a` 相同。最顶层对应所有程序，因此整个编程科学与知识体系通常都适用于它。现在，我们来谈谈上下文无关语法，这是另一种在实践中被广泛使用，甚至拥有专门算法的语法类型。此类语法不仅能用于简单的匹配，还能用于解析和生成。正如我们之前所见，解析是将一段假定遵循特定语法规则的文本，转化为与适用于该文本的特定规则相对应的结构化形式的过程。而生成则是相反的过程：应用规则并得到文本。这个主题十分庞大，相关文献众多，其中包括著名的《龙书》。

解析既用于处理人工语言（包括编程语言），也用于处理自然语言。尽管可能使用不同的规则集以及不同的特定规则选择方法，但最终得到的结构都是一棵树。事实上，从形式上讲，每种语法都由四个要素组成：

- 终结符集（解析树的叶子节点）或文本的词素：对于自然语言，这些可能是单词或字符；对于编程语言，则可能是关键词、标识符和字面量等。
- 非终结符集——用于命名规则及最终解析树中不同项目的符号，即树的非叶子节点。这些符号是抽象的，在实际文本中不会出现。非终结符的例子包括自然语言解析中的 `VB`（动词）或 `NP`（名词短语），以及 C++ 代码解析中的 `if-section`（if 部分）或 `template-argument`（模板参数）。
- 起始符号（必须是某个非终结符）。
- 产生式规则集，每条规则包含左右两侧：左侧至少有一个非终结符，它被右侧的若干终结符或非终结符所替换。在生成过程中，该规则允许算法为某个抽象的非终结符选择特定的表层形式（例如，将非终结符 `VB` 转换为单词 `d`）。在解析这一逆向过程中，该规则允许程序在查看特定子串时，将其替换为一个非终结符并扩展树结构。当解析过程通过执行此类替换和扩展，最终到达起始符号时，即被视为解析完成。

每个编译器都必须将解析作为一个步骤，用于将源代码转换为可执行代码。此外，解析也可以应用于任何数据格式（例如 JSON），将其转换为机器数据。在自然语言处理中，解析用于构建句子各种树形表示，这些表示编码了语言规则和结构。

有许多不同类型的解析器，它们在对语法产生式规则结构施加的额外约束方面有所不同。通用的上下文无关约束是：在每个产生式规则中，左侧只能是一个非终结符。最常用的上下文无关语法包括 `LL(k)`（特别是 `LL(1)`）和 `LR`（`LR(1)`、`SLR`、`LALR`、`GLR` 等）。例如，`LL(1)` 解析器（最容易构建的解析器之一）从左到右解析输入，执行句子的最左推导，并且最多允许向前查看一个字符。并非所有推导规则的组合都能让算法在如此约束下构建出能够进行无歧义规则选择的解析器。但是，由于 `LL(1)` 解析简单高效，一些语法编写者专门设计其语言，使其可被 `LL(1)` 解析。例如，Pascal 和由尼克劳斯·维尔特创建的其他编程语言就属于这一类。

实现解析器有两种主要方法：自顶向下和自底向上。在自顶向下方法中，解析器尝试从根节点开始构建树；而在自底向上方法中，解析器尝试找到适用于终结符分组的规则，然后合并这些规则，直到到达起始符号。显然，我们无法在此列举所有解析算法，因此我们只研究一种最常见、高效且灵活的方法——移进-规约解析。它是一种自底向上的线性算法，可被视为下推自动机方法的一个实例——这是一种用于上下文无关语法的理论计算模型。

移进-规约解析器操作于原始句子的词素队列。它还可以访问一个栈。在每一步，算法可以执行：

- 要么是`移进`操作：从队列中取出词素并将其压入栈。
- 要么是`规约`操作：从栈中取出顶部项目，从语法中选择一条匹配的规则，并将相应的子树添加到部分解析树中，同时将这些项目从栈中移除。

因此，对于每个词素，它将恰好执行两次“移动”操作：压入栈和从栈中弹出。此外，它还会执行规则查找，如果使用高效结构存储规则，这只需要恒定数量的操作（任何规则右侧的最大长度）。以右侧内容为索引的哈希表或字典树都是不错的选择。

下面是一个来自自然语言处理句法解析领域的小例子。让我们考虑一个玩具语法：

```
S -> NP VP .
NP -> DET ADJ NOUN
NP -> PRP$ NOUN  ; PRP$ 是物主代词
VP -> VERB VP
VP -> VERB NP
```

以及以下词汇：

```
DET -> a|an|the
NOUN -> elephant|pyjamas
ADJ -> large|small
VERB -> is|wearing
PRP$ -> my
```

现在，让我们解析这个句子（已分词）：`A large elephant is wearing my pyjamas.` 首先，我们需要进行词性标注，在这个例子中，就是从词汇语法中查找相应的非终结符。这将得到以下结果：

```
DET ADJ    NOUN  VERB  VERB PRP$  NOUN  .
|   |      |      |    |     |    |    |
A large elephant is wearing my pyjamas .
```

这些词性标注将作为我们解析语法的终结符。现在，移进-规约过程就开始了。



1.  初始队列：(`DET` `ADJ` `NOUN` `VERB` `VERB` `PRP$` `NOUN` `.`)
    初始栈：()
    操作：`shift`
2.  队列：(`ADJ` `NOUN` `VERB` `VERB` `PRP$` `NOUN` `.`)
    栈：(`DET`)
    操作：`shift` (因为没有规则右部为`DET`)
3.  队列：(`NOUN` `VERB` `VERB` `PRP$` `NOUN` `.`)
    栈：(`ADJ` `DET`)
    操作：`shift`
4.  队列：(`VERB` `VERB` `PRP$` `NOUN` `.`)
    栈：(`NOUN` `ADJ` `DET`)
    操作：`reduce` (规则 `NP` -> `DET` `ADJ` `NOUN`)
    ; 我们按照反向顺序将规则与栈匹配
5.  队列：(`VERB` `VERB` `PRP$` `NOUN` `.`)
    栈：(`NP`)
    操作：`shift`
6.  队列：(`VERB` `PRP$` `NOUN` `.`)
    栈：(`VERB` `NP`)
    操作：`shift`
7.  队列：(`PRP$` `NOUN` `.`)
    栈：(`VERB` `VERB` `NP`)
    操作：`shift`
8.  队列：(`NOUN` `.`)
    栈：(`PRP$` `VERB` `VERB` `NP`)
    操作：`shift`
9.  队列：(`.`)
    栈：(`NOUN` `PRP$` `VERB` `VERB` `NP`)
    操作：`reduce` (规则: `NP` -> `PRP$` `NOUN`)
10. 队列：(`.`)
    栈：(`NP` `VERB` `VERB` `NP`)
    操作：`reduce` (规则: `VP` -> `VERB` `NP`)
11. 队列：(`.`)
    栈：(`VP` `VERB` `NP`)
    操作：`reduce` (规则: `VP` -> `VERB` `VP`)
12. 队列：(`.`)
    栈：(`VP` `NP`)
    操作：`shift`
11. 队列：()
    栈：(`.` `VP` `NP`)
    操作：`reduce` (规则: `S` -> `NP` `VP` `.`)
12. 到达根符号 - 结束。
得到的分析树是：
```
__________S___________
/              \       \
/             __VP__     \
/             /      \     \
/             /     __VP_    \
/             /     /     \    \
___NP_____       /     /     _NP_   \
/   |      \     /     /     /    \   \
DET ADJ    NOUN  VERB  VERB PRP$  NOUN  .
|   |      |      |    |     |    |    |
A large elephant is wearing my pyjamas .
```

基本算法的实现非常简单：

```lisp
(defstruct grammar
rules
max-length)

(defmacro grammar (&rest rules)
`(make-grammar
:rules (pairs->ht (mapcar (lambda (rule)
(rtl:pair (nthcdr 2 rule) (first rule)))
',rules))
:max-length
(let ((max 0))
(dolist (rule ',rules)
;; Here, #1= and #1# are reader-macros for capturing
;; a form and re-evaluating it again
(when (> #1=(length (nthcdr 2 rule)) max)
(setf max #1#)))
max)))

(defun parse (grammar queue)
(let ((stack (list)))
(loop :while queue :do
(print stack)  ; diagnostic output
(rtl:if-it (find-rule stack grammar)
;; reduce
(dotimes (i (length (cdr rtl:it))
(push rtl:it stack))
(pop stack))
;; shift
(push (pop queue) stack))
:finally (return (find-rule stack grammar)))))

(defun find-rule (stack grammar)
(let (prefix)
(loop :for item in stack
:repeat (grammar-max-length grammar) :do
(push (first (rtl:mklist item)) prefix)
(rtl:when-it (rtl:? grammar 'rules prefix)
;; otherwise parsing will fail with a stack
;; containing a number of partial subtrees
(return (cons rtl:it (reverse (subseq stack 0
(length prefix)))))))))
```

```lisp
CL-USER> (parse (print (grammar (S -> NP VP |.|)
(NP -> DET ADJ NOUN)
(NP -> PRP$ NOUN)
(VP -> VERB VP)
(VP -> VERB NP)))
'(DET ADJ NOUN VERB VERB PRP$ NOUN |.|))
#S(GRAMMAR
:RULES #{
'(NP VP |.|) S
'(DET ADJ NOUN) NP
'(PRP$ NOUN) NP
'(VERB VP) VP
'(VERB NP) VP
}
:MAX-LENGTH 3)
NIL
(DET)
(ADJ DET)
(NOUN ADJ DET)
((NP DET ADJ NOUN))
(VERB (NP DET ADJ NOUN))
(VERB VERB (NP DET ADJ NOUN))
(PRP$ VERB VERB (NP DET ADJ NOUN))
(NOUN PRP$ VERB VERB (NP DET ADJ NOUN))
((NP PRP$ NOUN) VERB VERB (NP DET ADJ NOUN))
((VP VERB (NP PRP$ NOUN)) VERB (NP DET ADJ NOUN))
((VP VERB (VP VERB (NP PRP$ NOUN))) (NP DET ADJ NOUN))
(S (NP DET ADJ NOUN) (VP VERB (VP VERB (NP PRP$ NOUN))) |.|)
```

然而，算法的额外复杂性来自于当文法产生歧义时，即可能会出现多条规则都适用的情形。移进-归约是一个贪心算法，因此在其基本形式中，它会选择某条规则（例如，选择右部最短的规则或仅选择第一个匹配的规则），并且无法回溯。这可能导致解析失败。如果添加了某种形式的规则权重，贪心选择可能会产生次优的解析结果。无论如何，都没有回溯来纠正解析错误的选项。

在自然语言处理领域，移进-归约解析应用的特殊之处在于规则数量非常多（可能达到数千条），并且当然存在歧义。在这种情况下，移进-归约解析与机器学习技术相结合，后者在每一步对要执行的动作进行“软”选择，因为`reduce`几乎总是适用的，所以朴素的贪心技术变得毫无意义。

实际上，移进-归约解析最好被称为类似栈-队列解析的东西，因为不同的解析器可能不会将实现仅限于`shift`和`reduce`操作。例如，一个允许构建非投影树（那些箭头可以交叉的树，即后续单词可能并不总是属于单个或后续上层类别）的自然语言处理解析器会添加一个`swap`操作。一个更高级的自然语言处理解析器，用于生成称为 AMR（抽象语义表示）的图结构，则有九种不同的操作。

移进-归约解析在许多解析器生成工具中都有实现，这些工具从一组产生式规则生成一个解析器程序。例如，流行的 Unix 工具`yacc`就是一个使用移进-归约的 LALR 解析器生成器。另一个流行的工具`ANTLR`是一个用于 LL(k)语言的解析器生成器，它使用非移进-归约的直接下推自动机实现。

除了移进-归约和类似的基于自动机的解析器之外，在实践中还使用了许多其他解析技术。例如，CYK 概率解析曾经在自然语言处理中流行过一段时间，但它是`O(n³)`算法，因此逐渐失宠，并被机器学习增强的移进-归约变体所取代。另一种方法是`packrat`解析（基于 PEG——解析表达文法），它有一个优秀的 Lisp 解析器生成器库[esrap](https://scymtym.github.io/esrap/)。`Packrat`是一种更强大的自顶向下解析方法，具有回溯和无限前视能力，但依然保证线性解析时间。任何由 LL(k)或 LR(k)文法定义的语言，以及许多传统线性时间算法不支持的语言，都可以被`packrat`解析器识别。这种额外的能力简化了对常见语法习语（如普遍但麻烦的最长匹配规则）的处理，支持使用复杂的消歧策略（如语法和语义谓词），提供了更好的文法组合特性，并允许将词法分析无缝集成到解析中。最后一个特性使得`packrat`对程序员非常有吸引力，因为他们不必为词法分析（分词和词分类）和解析定义单独的工具。此外，用于标记的规则使用相同的语法，这也与正则表达式语法非常相似。例如，下面是用于解析 Markdown 文档中表格的`esrap`规则的一部分。Markdown 表格可能看起来像这样：

```
| Left-Aligned  | Center Aligned  | Right Aligned |
| :------------ |:---------------:|         -----:|
| col 3 is      | some wordy text |         $1600 |
| col 2 is      | centered        |           $12 |
| zebra stripes | are neat        |            $1 |
```



可以看到代码是相当不言自明的：每个 `defrule` 形式包含一个规则名 (`lhs`)、其 `rhs` 以及对 `rhs` 进行数据结构转换的规则。例如，在规则 `table-row` 中，`rhs` 是 `(and (& #\|) (+ table-cell) #\| sp newline)`。该行应以 `|` 字符开头，后面跟一个或多个 `table-cell`（另一个规则），并以 `|` 结尾，后面跟一些空格字符和一个换行符。而转换 `(:destructure (_ cells &rest) ...)` 只关心内容，即表格单元格：

```
(defrule sp (* space-char)
(:text t))
(defrule table-cell (and #\|
sp
(* (and (! (or (and sp #\|) endline)) inline))
sp
(& #\|))
(:destructure (_ __ content &rest ___)
(mapcar 'second content)))
(defrule table-row (and (& #\|) (+ table-cell) #\| sp newline)
(:destructure (_ cells &rest __)
(mapcar (lambda (a) (cons :plain a))
cells)))
(defrule table-align-cell (and sp (? #\:) (+ #\-) (? #\:) sp #\|)
(:destructure (_ left __ right &rest ___)
(if right (if left 'center 'right) (when left 'left))))
(defrule table-align-row (and #\| (+ table-align-cell) sp newline)
(:destructure (_ aligns &rest __)
aligns))
(defrule table-head (and table-row table-align-row))
```

为了结束解析这个话题，我想提出一个问题：它可以用来匹配正则表达式吗？答案当然是可以，因为我们操作在一个更强大的范式之上，而正则表达式只是其中的一个子领域。然而，将解析应用于这个问题的关键障碍在于需要定义文法，而不是编写一个紧凑且或多或少直观的正则表达式……

## 字符串搜索的应用：剽窃检测

剽窃检测是一个极具挑战性的问题，没有完美的解决方案。原因在于，对于什么算剽窃、什么不算，并没有精确的定义；界限相当模糊。显然，如果文本或其部分只是简单的复制粘贴，那一切都很清楚。但是，通常情况下（尤其是当人们知道剽窃检测系统在运行时），人们会发挥创造力，对文本进行轻微甚至显著的改动。然而，多年来，研究人员提出了众多剽窃检测算法，其质量足以应用于我们的教育机构。这个问题非常流行，甚至还有专门致力于改进剽窃捕捉器的共享任务挑战。这在某种程度上是一场剽窃者与检测系统之间的军备竞赛。

实现剽窃检测最早但至今仍相当有效的方法之一是 Shingle 算法。它也基于使用哈希和某些基本统计抽样技术的思路。该算法按以下阶段运行：

1. 文本规范化（这可能包括大小写规范化、将单词还原为基本形式、纠错、清理标点、停用词等）
2. 选取 shingle 并计算它们的哈希值
3. 从待检测文本中抽样 shingle
4. 比较原始 shingle 的哈希值与抽样哈希值并进行评估

单个 shingle 是来自规范化文本的一个连续单词序列（在 NLP 中，这种对象的另一个名称是 `ngram`）。原始文本将为我们提供 `(1-n)` 个 shingle，其中 `n` 是单词数量。shingle 的哈希值是普通的字符串哈希值（例如 FNV-1）。

用于分析剽窃的文本也会被分割成 shingle，但并非所有 shingle 都被使用——只使用一个大小为 `m` 的随机样本。抽样定理可以给出一个良好的估计值，该值具有较高的可信度。为了实现高效比较，所有原始哈希值都可以存储在一个哈希集合中。如果重叠的 shingle 数量超过某个阈值，则该文本可被视为剽窃。该算法应用结果的另一种解读方式可能是返回剽窃程度，即重叠 shingle 的百分比。该算法的复杂度为 `O(n + m)`。

从某种意义上说，Shingle 算法可以被视为大规模字符串搜索的一个实例，在此我们关心的结果与其说是模式在文本中的位置（尽管这些位置也可用于指示可疑剽窃的文本部分），不如说是它们确实存在于文本中这一事实。

## 要点总结

字符串是奇特的对象：起初，它们看起来可能只是数组。但超越这种简单理解，由于主要的使用模式，可以看到一幅有趣得多的图景。高级字符串表示和算法是针对通用数据结构进行专用优化的范例。这也是为什么字符串被放在派生数据结构部分的末尾：字符串算法大量使用了我们之前介绍过的内容，例如树和图。

我们还讨论了 FSM（有限状态机）——一种强大的数据结构，可用于可靠地实现复杂工作流。FSM 不仅可用于字符串匹配，还可用于实现协议处理（例如在 HTTP 服务器中）、复杂用户交互等。Erlang 编程语言甚至有一个标准库行为 `gen_fsm`（已被较新的 `gen_statem` 取代），它是一个便于实现 FSM 的框架——因为许多 Erlang 应用程序都是具有状态机式操作的大规模服务系统。

附注：最初我预计这一章会是本书最短的章节之一，但它最终成了最长的一章。字符串并不像它们看上去那么简单…… ;)

脚注 1  2



