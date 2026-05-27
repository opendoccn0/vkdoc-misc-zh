# FIFO 和 LIFO

列表的灵活性使其成为实现多种流行抽象数据结构的常见选择。

## 队列

队列或 FIFO（先进先出）具有以下接口：

* 在末尾`入队`一个项目。
* 将第一个元素`出队`：获取它并将其从队列中移除。

它对元素施加了先进先出（FIFO）的排序。队列可以直接使用像 `our-own-list` 这样的单向链表来实现。显然，它也可以基于动态数组构建，但这将需要不断地扩展和收缩集合，正如我们已经知道的，这并不是其使用的首选场景。

队列结构有许多用途，用于按特定顺序处理项目（我们将在本书后续章节中看到其中一些）。

### 栈

栈（stack）或后进先出（LIFO）结构比队列更简单，应用也更广泛。它的接口如下：

* `push` 将一个元素压入栈顶，使其成为第一个元素。
* `pop` 从栈顶弹出一个元素：获取它并将其从栈中移除。

一个简单的 Lisp 列表就可以作为栈使用，你几乎能在每个包含 Lisp 代码的文件中看到这样的用法。最常见的模式是在迭代过程中累积结果——通过栈接口，我们可以用更简单的方式重写 `simple-mapcar`（这也是地道的 Lisp 写法）：

```lisp
(defun simple-mapcar (fn list)
  (let ((rez (list)))
    (dolist (item list)
      (push (funcall fn item) rez))
    (reverse rez)))
```

栈以逆时间顺序保存元素，因此可以用来记录变更历史以实现撤销功能。编译器在过程调用约定中利用了这一特性：程序内存中存在一个独立的段称为栈段，当发生函数调用时（从程序的入口点开始，在 C 语言中称为 `main` 函数），其所有参数、局部变量以及程序代码段中发起调用的返回地址都会被压入此栈。这种方法使得局部变量仅存在于调用期间，且相对于当前栈顶进行引用，而不像全局变量那样绑定到内存中的某个绝对位置。过程调用返回后，栈会被“展开”，所有局部数据被丢弃，上下文恢复到调用前的状态。这种基于栈的历史记录机制是一种非常普遍且实用的模式，同样可以在用户态代码中使用。

Lisp 自身也利用这一技巧实现全局变量，使其通过 `let` 块的作用域具备上下文相关值的能力：每个这样的变量都关联着一个值的栈。这是 Lisp 语言最被低估的特性之一，经验丰富的 Lisp 程序员经常使用它。下面是一个使用标准全局变量的小例子（由于这种特殊属性，在 Lisp 术语中它们被称为`特殊`变量）`*standard-output*`，它存储了对当前输出流的引用：

```lisp
CL-USER> (print 1)
1
1

CL-USER> (let ((*standard-output* (make-broadcast-stream)))
            (print 1))
1
```

在第一次调用 `print` 时，我们同时看到了打印的值和返回的值；而在第二次调用中，只能看到 `print` 函数的返回值，其输出实际上被发送到了 `/dev/null`。

栈也可以用来实现队列。我们需要两个栈来完成这个任务：一个用于入队，另一个用于出队。实现如下：

```lisp
(defstruct queue
  head
  tail)

(defun enqueue (item queue)
  (push item (rtl:? queue 'head)))

(defun dequeue (queue)
  ;; 这里以及下一个条件中，我们利用了空链表
  ;; 在逻辑上为假的性质。许多 Lisp 风格指南不鼓励这样做，
  ;; 但在很多情况下，这样的代码不仅更紧凑，而且更清晰。
  (unless (rtl:? queue 'tail)
    (do ()
        ;; 此循环持续执行，直到 head 变为空
        ((null (rtl:? queue 'head)))
      (push (pop (rtl:? queue 'head)) (rtl:? queue 'tail))))
  ;; 通过将所有元素从 head 推到 tail，
  ;; 我们反转了它们的顺序——这是第二次反转，
  ;; 抵消了将元素压入 head 时执行的反转，从而恢复了原始顺序。
  (when (rtl:? queue 'tail)
    (values (pop (rtl:? queue 'tail))
            t)))  ; 这第二个值用于指示
                  ; 队列不为空

CL-USER> (let ((q (make-queue)))
           (print q)
           (enqueue 1 q)
           (enqueue 2 q)
           (enqueue 3 q)
           (print q)
           (dequeue q)
           (print q)
           (enqueue 4 q)
           (print q)
           (dequeue q)
           (print q)
           (dequeue q)
           (print q)
           (dequeue q)
           (print q)
           (dequeue q))
#S(QUEUE :HEAD NIL :TAIL NIL)
#S(QUEUE :HEAD (3 2 1) :TAIL NIL)
#S(QUEUE :HEAD NIL :TAIL (2 3))
#S(QUEUE :HEAD (4) :TAIL (2 3))
#S(QUEUE :HEAD (4) :TAIL (3))
#S(QUEUE :HEAD (4) :TAIL NIL)
#S(QUEUE :HEAD NIL :TAIL NIL)
NIL  ; 没有第二个值表示队列现在为空
```

这种队列实现仍然具有 `O(1)` 的 `enqueue`/`dequeue` 操作时间。每个元素恰好会经历四次操作：两次 `push` 和两次 `pop`（针对 `head` 和 `tail`）。不过，对于 `dequeue` 而言，这是平均（分摊）性能，而个别操作可能会出现偶尔的运行时间峰值：特别是在长时间连续执行 `enqueue` 之后。

另一种基于栈的结构是带有最小元素的栈，即一种不仅在 LIFO 顺序中保存元素，还跟踪其中最小元素的结构。挑战在于，如果我们只添加一个保存当前最小值的 `min` 槽，当这个最小值被 `pop` 出栈时，我们将需要检查所有剩余元素来找到新的最小值。我们可以通过添加另一个栈——最小值栈——来避免这种额外的工作。现在，每次 `push` 和 `pop` 操作都需要我们同时检查第二个栈的栈顶，如果添加/移除的元素是最小值，就相应地将其 `push` 到最小值栈或从那里 `pop` 出去。

一个说明栈用法的著名算法是完全括号化的算术表达式求值：

```lisp
(defun arith-eval (expr)
  "EXPR 是一个符号列表，可能包含：
方括号、算术运算和数字。"
  (let ((ops ())
        (vals ())
        (op nil)
        (val nil))
    (dolist (item expr)
      (case item
        ([ ) ; 什么也不做
        ((+ - * /) (push item ops))
        (] (setf op (pop ops)
                  val (pop vals))
           (case op
             (+ (incf val (pop vals)))
             (- (decf val (pop vals)))
             (* (setf val (* val (pop vals))))
             (/ (setf val (/ val (pop vals)))))
           (push val vals))
        (otherwise (push item vals))))
    (pop vals)))

CL-USER> (arith-eval '([ 1 + [ [ 2 + 3 ] * [ 4 * 5 ] ] ] ]))
101
```

### 双端队列

双端队列（deque）是双端队列的简称，可以按 FIFO 和 LIFO 两种顺序遍历。它有四个操作：`push-front` 和 `push-back`（也称为 `shift`）以及 `pop-front` 和 `pop-back`（`unshift`）。这种结构可以用双向链表实现，或者像简单的队列那样用两个栈来实现。两种栈实现的不同之处在于，现在元素可能会根据我们 `pop` 的方向在 `head` 和 `tail` 之间来回推送，这会导致此类操作在最坏情况下具有线性复杂度：当频繁交替从前后两端进行操作时。

此类结构的使用场景是利用正向和反向排序的算法：一个经典例子是任务窃取算法，其中主工作线程从队列前端处理任务，而其他工作线程空闲时，可能从后端“窃取”优先级最低的任务（以最小化争夺同一任务发生冲突的可能性）。

### 栈的实际应用：SAX 解析

对于处理不同数据集的人来说，自定义 XML 解析是一项常见任务，因为许多数据集（例如维基百科和其他维基数据资源）都以 XML 形式提供。XML 解析主要有两种方法：

- **DOM 解析**会读取整个文档并在内存中创建其树形表示。这种技术对于小型文档非常方便，但对于像维基百科导出文件这样的大型文档，它会迅速占满所有可用内存。此外，如果你只想从中提取某些特定部分，处理深层树形结构也不太方便。

# SAX 解析

`SAX`解析是一种替代方案，它采用流式方法。解析器读取文档，并在完成特定部分的处理后，调用相关的回调函数：例如读到开始标签时做什么，读到结束标签时做什么，以及当前元素的内容如何处理。这些操作针对每个标签执行，我们可以将整个过程视为利用所谓的“访问者模式”遍历文档树：在访问每个节点时，我们有机会在开始、中间和结束时做出响应。

## 选择 SAX 解析

一旦你习惯了 `SAX` 解析，由于其简洁性，它将成为处理 XML 以及 JSON 和其他支持类似流式解析方法的格式的首选工具。通常，最简单的解析模式就足够了：记住我们正在查看的标签，当它与一组感兴趣的标签匹配时，处理其内容。然而，有时我们需要根据更广泛的上下文做出决策。例如，假设我们有一段文本被标记为段落，段落又被拆分为句子，句子再被分词。为了使用 `SAX` 解析处理这种三级结构，我们可以使用以下概要（利用 `CXML` 库中的原语）：

```lisp
(defclass text-sax (sax:sax-parser-mixin)
  ((parags :initform (list) :accessor sax-parags)
   (parag :initform (list) :accessor sax-parag)
   (sent :initform (list) :accessor sax-sent)
   (tag-stack :initform (list) :accessor sax-tag-stack)))

(defmethod sax:start-element ((sax text-sax)
                               namespace-uri local-name qname attrs)
  (declare (ignore namespace-uri qname attrs))
  (push (rtl:mkeyw local-name) (sax-tag-stack sax)))

(defmethod sax:end-element ((sax text-sax)
                             namespace-uri local-name qname)
  (declare (ignore namespace-uri qname))
  (with-slots (tag-stack sent parag parags) sax
    (case (pop tag-stack)
      (:paragraph (push (reverse parag) parags)
                  (setf parag nil))
      (:sentence (push (reverse sent) parag)
                 (setf sent nil)))))

(defmethod sax:characters ((sax text-sax) text)
  (when (eql :token (first (sax-tag-stack sax)))
    (push text (sax-sent sax))))

(defmethod sax:end-document ((sax text-sax))
  (reverse (sax-parags sax)))
```

## CLOS 与实现思想

这是我们第一次接触 Common Lisp 对象系统（`CLOS`），它基于对象的概念，这些对象属于特定的类，并且方法专门针对这些类进行特化。对象实际上是增强后的结构体（具有多重继承能力），而方法则允许程序员将相同操作（在 Lisp 术语中称为“泛型函数”）针对不同输入类别的重载行为安排到独立的、自包含的代码块中。`CLOS` 是一个非常庞大的主题，超出了本书的范围。^(⁸) 然而，对于熟悉面向对象编程范式及其在任何编程语言中实现的人来说，上述代码背后的思想应该很熟悉。事实上，这就是在类似的 Python 或 Java 库中处理 `SAX` 解析的方式：通过扩展提供的基础类并实现其 API 函数的特化版本。

## 数据结构与栈的应用

这段代码从 `sax:end-document` 方法返回累积的段落结构。它使用了两个栈——一个用于当前句子，一个用于当前段落——以在解析过程中累积中间数据。类似地，如果有必要，可能会使用另一个已遇到标签的栈来精确追踪我们在文档树中的位置。总的来说，你使用 `SAX` 解析越多，就越会意识到栈足以解决 99% 出现的挑战。

## 解析示例

以下是在一个玩具 XML 文档上运行解析器的示例：

```lisp
CL-USER> (cxml:parse-octets
          ;; 这里使用了 FLEXI-STREAMS 库
          (flex:string-to-octets "
<parag>
  <sent>
    <token>A</token>
    <token>test</token>
  </sent>
  <sent>
    <token>foo</token>
    <token>bar</token>
    <token>baz</token>
  </sent>
</parag>
<parag>
  <sent>
    <token>42</token>
  </sent>
</parag>
")
          (make-instance 'text-sax))
((( "A" "test")
  ( "foo" "bar" "baz"))
 (( "42")))
```

# 列表作为集合

另一种非常重要的抽象数据结构是集合。它是一种集合，无论我们向其中添加多少次，每个元素只保留一次。这种结构可用于多种情况：当我们需要跟踪已经看到并处理过的项目时，当我们想要计算元素组之间的一些关系时，等等。

基本上，它的接口由集合论操作组成：

- 添加/删除一个项目。

- 检查项目是否在集合中。

- 检查一个集合是否是另一个集合的子集。

- 并集、交集、差集等。

集合的一个有趣方面是，元素级操作（添加/删除/成员）的高效实现需要使用与集合级操作（并集/交集/...）不同的具体数据结构，因此应根据主要用例做出选择。

## 基于列表的集合操作

实现集合的一种方法是使用链表。Lisp 对此提供了标准库支持，通过以下函数实现：

- `adjoin` 用于向列表中添加项目（如果尚未存在）

- `member` 用于检查项目是否存在于集合中

- `subsetp` 用于子集关系查询

- `union`、`intersection`、`set-difference` 和 `set-exclusive-or` 用于集合操作

这种方法对于小型集合（多达几十个元素）效果不错，但总体而言效率较低。向集合中添加一个项目或检查成员身份需要 `O(n)` 次操作，而在哈希集合（我们将在第 7 章讨论）中，这些是 `O(1)` 次操作。`union` 和其他集合论操作的天真实现将需要 `O(n²)` 次操作，因为我们必须将一个集合中的每个元素与另一个集合中的每个元素进行比较。然而，如果我们的集合列表已排序，则集合论操作可以通过对每个集合并行执行一次线性扫描，高效地在仅 `O(n)` 次操作内实现，其中 `n` 是所有集合中的元素总数。使用哈希集合也会得到相同的复杂度。

## 排序列表的 union 实现

以下是为基于已排序列表的数字集合实现的 `union` 的简化版本：

```lisp
(defun sorted-union (s1 s2)
  (let ((rez ()))
    (do ()
        ((and (null s1) (null s2)))
      (let ((i1 (first s1))
            (i2 (first s2)))
        (cond ((null i1) (dolist (i2 s2)
                           (push i2 rez))
               (return))
              ((null i2) (dolist (i1 s1)
                           (push i1 rez))
               (return))
              ((= i1 i2) (push i1 rez)
               (setf s1 (rest s1)
                     s2 (rest s2)))
              ((< i1 i2) (push i1 rez)
               (setf s1 (rest s1)))
              ((> i1 i2) (push i2 rez)
               (setf s2 (rest s2))))))
    (reverse rez)))
CL-USER> (sorted-union '(1 2 3)
                        '(0 1 5 6))
(0 1 2 3 5 6)
```

这种方法甚至对于基于未排序列表的集合也可能有用，因为排序只是一个 `O(n * log n)` 的操作。更妙的是，当用例主要需要对集合进行集合论操作，且更改/成员查询的数量相对较低时，最有效的技术可能是始终保持列表的排序状态。