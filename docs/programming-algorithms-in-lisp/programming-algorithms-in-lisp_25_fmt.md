# 哈希函数

哈希函数的种类非常多样：任何能够充分随机化键哈希的函数都可以胜任。但怎样才算“足够好”呢？一种判断方法是查看[哈希分布图](https://softwareengineering.stackexchange.com/questions/49550/which-hashing-algorithm-is-best-for-uniqueness-and-speed)。然而，还有其他因素可能影响选择：速度、实现的复杂性以及抗碰撞性（对于本书不讨论的加密哈希而言尤为重要）。

好消息是，对于大多数实际用途而言，存在一个既快速又易于实现和理解的单一函数。它被称为 `FNV-1a`：

```lisp
(defparameter *fnv-primes*
  '((32 . 16777619)
    (64 . 1099511628211)
    (128 . 309485009821345068724781371)
    (256 . 374144419156711147060143317175368453031918731002211)))
(defparameter *fnv-offsets*
  '((32 . 2166136261)
    (64 . 14695981039346656037)
    (128 . 144066263297769815596495629667062367629)
    (256 . 100029257958052580907070968620625704837092796014241193945225284501741471925557)))
(defun fnv-1a (x &key (bits 32))
  (assert (member bits '(32 64 128 256)))
  (let ((rez (rtl:assoc1 bits *fnv-offsets*))
        (prime (rtl:assoc1 bits *fnv-primes*)))
    (dotimes (i (/ bits 8))
      (setf rez (ldb (byte bits 0)
                     (* (logxor rez (ldb (byte 8 (* i 8)) x))
                        prime))))
    rez))
```

常量 `*fnv-primes*` 和 `*fnv-offsets*` 是预计算到 1024 位的（这里我只使用了表格的一部分）。

请注意，在此实现中，我们使用了普通的 Lisp 乘法（`*`），它不受固定位数（32 位、64 位等）的限制，因此我们需要使用 `ldb` 仅提取前 `bits` 位。

同时请注意，如果你使用某个在线哈希计算器计算 `FNV-1a`，很可能会得到不同的结果。通过实验我发现，如果只使用输入数字的非零字节，结果是一致的。这一观察结果与计算简单字符串（每个字符为单个字节）的哈希值非常吻合。对于字符串，哈希函数看起来如下：

```lisp
(defun fnv-1a-str (str)
  (let ((rez (assoc1 32 *fnv-offsets*))
        (prime (assoc1 32 *fnv-primes*)))
    (rtl:dovec (char str)
      (setf rez (ldb (byte 32 0)
                     (* (logxor rez (char-code char))
                        prime))))
    rez))
```

因此，即使是这样简单的哈希函数，在实现中也有细微差别，需要对照某个参考实现或一组预期结果进行仔细检查。

除了 `FNV-1a`，还有 `FNV-1`，这是一种稍差的变体，但如果需要同时应用两种不同的哈希函数（例如在双向哈希或双重哈希中），可能会用到它。

`FNV-1a` 的哈希属性源自何处？异或和取模运算。将这些简单高效的操作结合起来，就足以产生所需的随机化程度。大多数其他哈希函数都使用与 `FNV-1a` 相同的基本构建块。它们都执行算术运算（通常是加法和乘法，因为除法较慢）和异或运算，并在其中引入一些质数。例如，另一个流行的哈希函数 "djb2" 的代码如下所示：

```lisp
(defun djb2-str (str)
  (let ((rez 5381))  ; 一个 DJB2 质数
    (rtl:dovec (char str)
      (setf rez (ldb 32 (+ (char-code char)
                           (ldb (byte 32 0)
                                (+ (ash rez 5)
                                   rez))))))
    rez))
```

## 操作

我们在前一章讨论的通用键值操作显然也适用于哈希表。Lisp 标准还定义了一些特定的底层操作。值得一提的是，就哈希表而言，我认为标准相当欠缺，因此 `RUTILS` 中添加了大量实用工具。我认为标准存在缺陷的原因是，当哈希表被添加到 `Lisp` 中时，它们仍然是相当新颖的技术，在编程语言社区中并未广泛采用。因此，既没有使用它们的显著经验，也没有充分理解它们将扮演的重要角色。像 `Python` 或 `Clojure` 以及更晚设计的语言，在开发时已经具备了这种认识。然而，这种情况对 `Lisp` 用户而言并不构成难以逾越的障碍，因为该语言提供了诸如宏和读取器宏等高级扩展工具，因此必要的部分可以添加，并且实际上已经以第三方扩展的形式存在。使用它们只是一个改变习惯并适应更高效方法的问题。对于许多其他语言的用户来说，情况则有所不同，例如 `Java` 用户，他们必须等待该语言的新主要版本才能获得诸如字面量哈希表初始化之类的功能——我认为这一功能对于在声明式范式中提高代码清晰度至关重要。

### 初始化

通常，哈希表可以通过 `make-hash-table` 创建，它有许多配置选项，包括 `:test`（默认值：`eql`）。大多数实现允许程序员通过另一个配置参数创建同步（线程安全）的哈希表，但并发控制的变体有所不同。

然而，有一种重要需求是定义已经预初始化了多个键值对的哈希表，而 `make-hash-table` 无法处理这种情况。预初始化的哈希表在用作字典的表结构中很常见，这种预初始化极大地简化了许多代码模式。因此，`RUTILS` 通过读取宏提供了这样的语法（实际上有两种形式）：

```lisp
#{equal "foo" :bar "baz" 42}
#h(equal "foo" :bar "baz" 42)
```

这两个表达式都会展开为对 `make-hash-table` 的调用，使用 `equal` 测试，并执行两次设置操作来用键值对 `"foo" :bar` 和 `"baz" 42` 填充表。要使其工作，你需要通过执行 `(named-readtables:in-readtable rutils-readtable)` 切换到适当的读取表。

用于解析 `#h()` 风格字面量读取表的读取宏并不复杂。像所有读取宏一样，它操作程序文本的字符流，一次处理一个字符。以下是其实现：

```lisp
(defun |#h-reader| (stream char arg)
  (read-char stream)  ; 跳过左括号
  ;; 我们还可以添加一个健全性检查，以确保这个字符确实是 #
  (rtl:with (;; read-delimited-list 是一个标准库函数
             ;; 它会读取项直到遇到分隔符，然后将它们作为已解析的 Lisp 对象列表返回
             (sexp (read-delimited-list #\) stream t))
             ;; 思路是：第一个元素可能是哈希表的测试函数；在这种情况下，
             ;; 定义中的项数将是奇数，因为每个键值对应该有偶数个元素
             (test (when (oddp (length sexp))
                     (first sexp)))
             ;; 其余的值，在可能的测试函数之后，是键值对
             (kvs (rtl:group 2 (if test (rest sexp) sexp)))
             (ht (gensym)))
    `(let ((,ht (make-hash-table :test ',(or test 'eql))))
       ;; 遍历 KVS 列表的尾部（使用 :on 循环子句）
       ;; 对于每个键值对，生成一个表达式来将值添加到生成的哈希表中对应的键
       ,@(mapcar (lambda (kv)
                   `(setf (rtl:? ,ht ,(first kv)) ,(second kv)))
                 ,kvs)
       ,ht)))
```

定义了这样的函数后，可以将其插入标准读取表：

```lisp
(set-dispatch-macro-character #\# #\h '|#h-reader|)
```

或者可以在命名读取表中使用它（你可以从文档中学习如何操作）。

`print-hash-table` 是一个用于执行反向操作的工具——以类似的方式显示哈希表：

```lisp
CL-USER> (print-hash-table #h(equal "foo" :bar "baz" 42))
#{EQUAL
"foo" :BAR
"baz" 42
}
#
```

# Lisp 哈希表

输出的最后一行是哈希表的默认 Lisp 打印表示形式。如你所见，它是不透明的，没有显示表的元素。`RUTILS` 还允许通过 `toggle-print-hash-table` 切换到打印字面量表示形式，而不是标准表示形式。然而，此扩展仅用于调试目的，因为它不完全符合标准。

## 访问

访问哈希表元素通过 `gethash` 执行，它返回两个值：键对应的值和 `t`（如果键在表中找到），否则返回两个 `nil`。通过使用 `(setf (gethash key ht) val)`（或 `(setf (rtl:? ht key) val)`），我们可以修改存储的值。请注意 `gethash` 的参数顺序与大多数访问器函数中通常的顺序（结构体放在第一位，键放在第二位）相反。然而，`gethash` 与通用的 `?` 不同之处在于，它接受一个可选参数作为默认值，当请求的键在表中不存在时使用该默认值。一种替代方法可以在诸如 Python 这样的语言中找到，其中存在“默认哈希表”的概念，可以用一个共同的默认元素初始化。Lisp 默认不提供这种功能；但是，可以轻松地实现默认哈希表并将其插入到 `generic-elt` 机制中：

```lisp
(defstruct default-hash-table
  table
  default-value)

(defun gethash-default (key ht)
  (gethash key (rtl:? ht 'table) (rtl:? ht 'default-value)))

(defmethod generic-elt ((kv default-hash-table) key &rest keys)
  (gethash-default key kv))
```

`RUTILS` 还定义了哈希表操作的一些别名/简写形式。由于 `#` 符号在词源上与哈希相关，它被用于所有这些函数的名称中：

*   `get#` 是 `gethash` 的简写和更具区分性的别名。
*   `set#` 是 `(setf (gethash ...)` 的别名。
*   `getset#` 实现了一个常见模式：此操作要么在键存在于表中时检索值，要么计算其第三个参数，返回它，并为该键设置它以便将来检索。
*   `rem#` 是 `remhash`（从表中移除元素）的别名。
*   `take#` 同时返回键并将其移除（与仅移除的 `rem#` 不同）。
*   `in#` 测试键是否存在于表中。
*   另外，`p#` 是 `print-hash-table` 的缩写版本。

## 迭代

哈希表在原则上是一种无序集合。尽管如此，我们总还是有办法以某种（未指定的）顺序对其进行遍历。标准做法是使用 `maphash`（与 `map` 不同，它不会填充结果集合，而是仅为了副作用而调用），或者使用特殊的 `loop` 语法。从多个角度来看，这两种方法都不够理想，因此 `RUTILS` 定义了一些替代方案：

*   `dotable` 的工作方式与 `dolist` 相同，但它使用两个变量：一个用于键，一个用于值。
*   上一章提到的 `mapkv`，其工作方式类似于 `mapcar`：它会创建一个新的结果表，该表具有与它所遍历的哈希表相同的配置，并将调用第一个参数（一个接受两个元素的函数）处理每个键值对的结果赋值给新表。

尽管没有预定义的顺序，但确实存在一些方法可以引入某种顺序。例如，在 SBCL 中，通过使用名为 `index-vector` 和 `next-vector` 的额外向量来存储信息，从而保留了元素添加的顺序。另一种允许强制指定任意顺序的方法是使用所谓的`链表哈希表`。它是哈希表和链表的结合体：每个键值对还有一个指向表中另一个项目的下一项指针。通过这种方式，可以在不依赖基于树的结构的情况下实现有序的键值对。一种简陋的链表哈希表可以通过以下技巧在普通哈希表之上创建：用包含一个值和一个指向下一对的指针的对来替换值，并从一个特殊槽中跟踪指向第一对的指针：

```lisp
(defstruct linked-hash-table-item
  key
  val
  next)

(defstruct linked-hash-table
  (table (make-hash-table))
  head
  tail)

(defun gethash-linked (key ht)
  ;; 使用 GETHASH 而不是更短的 (rtl:? ht 'table key 'val)
  ;; 以保留第二个返回值
  (gethash key (rtl:? ht 'table)))

(defun sethash-linked (key ht val)
  ;; 项目的初始顺序是添加顺序。
  ;; 如果我们想要施加不同的顺序，则必须在每次添加后重新排序，
  ;; 或者实现一个自定义的 sethash 函数。
  (with-slots (table head tail) ht
    (rtl:if-it (gethash key table)
      (setf (rtl:? rtl:it 'val) val)
      (let ((new (make-linked-hash-table-item
                   :key key :val val)))
        (rtl:sethash key table new)
        (when (null head)
          (setf (rtl:? ht 'head) new))
        (setf (rtl:? ht 'tail)
              (if tail
                (setf (rtl:? ht 'tail 'next) new)
                new))))))

(defmethod mapkv (fn (ht linked-hash-table))
  (let ((rez (make-linked-hash-table
              :table (make-hash-table
                       :test (hash-table-test (rtl:? ht 'table))))))
    (do ((item (rtl:? ht 'head) (rtl:? item 'next)))
        ((null item))
      (let ((k (rtl:? item 'key)))
        (sethash-linked k rez (funcall fn k (rtl:? item 'val)))))
    rez))
```

从代码中可以看出，这种方法的问题在于我们还需要存储键，而这会与底层哈希表本身存储的数据重复。因此，一个高效的链表哈希表必须从头开始实现，使用数组作为基础结构，而不是哈希表。

## 完美哈希

在之前的阐述中，我们得出结论：使用哈希表意味着会保留大量未使用的空间（高达 30%）以及不可避免的冲突。然而，如果键集是静态的并且事先已知，我们可以做得更好：找到一个能够排除冲突的哈希函数（简单完美哈希），甚至完全消除保留空间（最小完美哈希，`MPH`）。尽管后一种变体仍然需要额外的空间来存储关于哈希函数的附加信息，但这个空间可能小得多：在某些方法中，每个键只需约 3-4 位，因此开销仅为 5-10%。从统计角度看，构建这样一个哈希函数是可能的。但寻找其参数可能需要一些反复试验。

### 实现

总体思路很简单，但如何找到合适的哈希函数呢？有几种方法在一些有时难以理解的科学论文和底层 C 语言库中数量众多的神秘程序中有所描述。曾经在我需要实现某种类型的 `MPH` 时，我阅读了那些论文并在一定程度上研究了这些库。我不得不承认，这并非一个愉快的经历。我的一位推特好友曾写道：“看起来，对于人们来说，读 40 篇博客文章比读一篇白皮书更容易。”尽管他对此带有负面含义，但我认为这个说法非常精确地描述了一位研究工程师的工作：阅读一篇白皮书（或者一打，如果有意义的话）并将其转化为可工作的代码，并且——可能作为副产品——转化为其他工程师能够理解和复现的解释（“博客文章”）。而这并非每个软件开发人员都应该轻易掌握的技能。并非所有论文都能被复现，因为实验设置可能不正确，描述的某些部分缺失，数据不可用等等。在原则上可以复现的论文中，也只有一部分是以足够清晰、能够可靠编程的形式呈现的。

以下是具有这些品质的最小完美哈希的一种变体。它适用于任何大小的数据集，分为三步：

1.  在第一阶段，通过使用一个常见的哈希函数（特别是 Jenkins 哈希），所有键被近似均匀地分布到多个桶中，使得每个桶中的键数不超过 256 个。如果哈希除数设置为 `(ceiling (length keyset) 200)`，则能以极高的概率实现这一点。这使得算法能够处理任意大小的数据集，从而将问题简化为一个已有已知解决方案的更简单问题。

# 哈希表算法详解

接下来，为每个桶构建完美哈希函数。这个函数是一个表（一个重要的数学事实是，每个离散函数都等价于一个表，尽管可能是长度无限的）。该表包含每个哈希码的字节大小的偏移量，这些偏移量是通过对 Jenkins 哈希的另一次应用计算得出的，Jenkins 哈希一次性生成两个值（实际上是三个，但其中一个未使用）。这次，哈希函数的除数等于桶中元素数量的两倍。唯一性要求是，对于每个键，表中对应于 Jenkins 哈希产生的两个值的偏移量之和是唯一的。为了检查该约束是否满足，这些哈希值被视为图的顶点，如果它恰好是无环的（如果参数选择得当，这种情况的概率非常高），那么该要求可以得到满足，并且可以通过下一步描述的过程来构建完美哈希函数。否则，我们更改 Jenkins 哈希的种子并重试，直到生成的图是无环的。在实践中，通常只需要尝试几次。

## CHM92 算法实现

最后，当前桶的哈希函数可以通过 CHM92 算法（以论文作者和发表年份命名）从图中构建，`CHM92` 是完美哈希的另一个版本，但仅适用于有限的键集。这里你可以看到用代码实现的 `CHM92` 公式。

```lisp
(deftype octet () '(unsigned-byte 8))
(deftype quad () '(unsigned-byte 32))
(defstruct mpht
  (data #() :type simple-vector)
  (offsets (make-array 0 :element-type 'octet) :type (simple-array octet))
  (meta (make-array 0 :element-type 'quad) :type (simple-array quad))
  (div nil))
;; div 是顶层哈希的除数，计算公式为：
;; (/ (1- (length meta)) 2)
(defun mpht-index (item mpht)
  (with-slots (offsets meta div) mpht
    (rtl:with ((bucket-id (* (mod (jenkins-hash item) div) 2))
               (bucket-offset (aref meta bucket-id))
               (bucket-seed (aref meta (+ 1 bucket-id)))
               ;; 桶内的元素数量通过
               ;; 下一个桶的偏移量减去当前桶的偏移量来计算
               (bucket-count (- (aref meta (+ 2 bucket-id))
                                bucket-offset))
               (hash1 hash2 (jenkins-hash2
                             item bucket-div))
               (base (* bucket-offset 2)))
      (+ bucket-offset (mod (+ (aref offsets (+ base hash1))
                               (aref offsets (+ base hash2)))
                            bucket-count)))))
```

此处未提供 `jenkins-hash` 函数，以节省篇幅：除 FNV-1 外，大多数哈希函数都需要一两页代码来实现，Jenkins 哈希也不例外。实际实现可在 [const-table 代码库](https://github.com/vseloved/const-table/blob/master/src/hash.lisp) 中找到。

该算法保证哈希表访问严格为 `O(1)`，且每个键使用 2 字节，这意味着除了每个桶约 200 个元素所需的元信息（每个桶 8 字节，可忽略不计）外，它会在表的大小上产生恒定的 25% 开销（在 64 位系统中）：哈希的两个字节大小的偏移量。存在空间利用率更高的方案（效率可提升四倍），但实现和解释起来更困难。

选择 Jenkins 哈希函数有两个原因：
*   首先，作为质量相对较好的哈希函数，它有一个可配置的参数 `seed`，用于概率性探测（搜索无环图）。相比之下，`FNV-1a` 与任意质数配合不佳，因此需要使用预先计算好且不可更改的质数。
*   其次，它可以直接生成三个伪随机数，而我们在算法的第二阶段需要其中两个。

## CHM92 算法描述

`CHM92` 算法通过在图上执行深度优先搜索（DFS）来运行，在此过程中为边分配唯一编号，并为每个 Jenkins 哈希值计算相应的偏移量。在图中，你可以看到一种可能的编号方式：每个顶点是 `jenkins-hash2` 为每个键返回的两个哈希码之一的值，而连接它们的每条边则对应一个产生这些哈希值的键。边的唯一索引是在 DFS 期间获得的。现在，每个哈希码被迭代映射到数字 `(- edge-index other-vertex-index)`。因此，某些码会映射到相同的数字，但可以保证，对于每个键，两个对应数字之和是唯一的（因为边索引是唯一的）。

![图示：哈希值与图结构的关系](img/502489_1_En_8_Figb_HTML.jpg)

## 空间测量与基准测试

假设我们已经实现了描述的模式，就像我在 [const-table](https://github.com/vseloved/const-table) 库中所做的那样。现在，我们需要进行测量，以验证我们确实实现了相对于标准哈希表实现的预期改进。在这种情况下，我们不仅关心速度测量（我们已经知道如何执行），还关心计算占用空间。

后者目标更难实现。通常，大多数编程语言会提供 `sizeof` 函数的类似功能，用于返回数组、结构或对象占用的空间。这里，我们感兴趣的不是“浅层”的 `sizeof`，而是“深层”的 `sizeof`，它会深入结构的槽位并递归地添加它们的大小。

首先，让我们创建函数，用大量随机字符串键值对填充表：

```lisp
(defun random-string (size)
  (coerce (loop :repeat size :collect (code-char (+ 32 (random 100))))
          'string))

(defun random-hash-table (&key (n 100000))
  (let ((rez (make-hash-table :test 'equal)))
    (loop :repeat n :do
      (setf (gethash (random-string (+ 3 (random 4))) rez)
            (random-string (+ 3 (random 4)))))
    rez))

(defun random-const-table (&key (n 100000))
  (let ((rez (make-const-table :test 'equal)))
    (loop :repeat n :do
      (setf (gethash (random-string (+ 3 (random 4))) rez)
            (random-string (+ 3 (random 4)))))
    rez))
```

可以使用标准操作符 `room` 进行非常粗略的空间测量。但它不提供详细的每个对象的统计信息。以下是在 SBCL 中 `room` 测量的结果（报告格式在不同实现中会略有不同）：

# 内存使用与哈希表性能分析

首先，我们查看初始内存状态：
```lisp
CL-USER> (room)
Dynamic space usage is:   45,076,224 bytes.
Immobile space usage is:  18,998,832 bytes (64,672 bytes overhead).
Read-only space usage is:          0 bytes.
Static space usage is:         1,264 bytes.
Control stack usage is:        9,048 bytes.
Binding stack usage is:          640 bytes.
Control and binding stack usage is for the current thread only.
Garbage collection is currently enabled.
Breakdown for dynamic space:
11,369,232 bytes for  76,040 simple-vector objects
9,095,952 bytes for 160,669 instance objects
8,289,568 bytes for 518,098 cons objects
3,105,920 bytes for  54,655 simple-array-unsigned-byte-8 objects
2,789,168 bytes for  54,537 simple-base-string objects
2,344,672 bytes for   9,217 simple-character-string objects
6,973,472 bytes for 115,152 other objects
43,967,984 bytes for 988,368 dynamic objects (space total)
Breakdown for immobile space:
16,197,840 bytes for 24,269 code objects
1,286,496 bytes for 26,789 symbol objects
1,041,936 bytes for 27,922 other objects
18,526,272 bytes for 78,980 immobile objects (space total)
CL-USER> (defparameter *ht* (random-hash-table))
*HT*
CL-USER> (room)
...
Breakdown for dynamic space:
13,349,920 bytes for    77,984 simple-vector objects
11,127,008 bytes for   208,576 simple-character-string objects
9,147,824 bytes for   161,469 instance objects
8,419,360 bytes for   526,210 cons objects
3,517,792 bytes for     2,997 simple-array-unsigned-byte-32 objects
3,106,288 bytes for    54,661 simple-array-unsigned-byte-8 objects
7,671,168 bytes for   166,882 other objects
56,339,360 bytes for 1,198,779 dynamic objects (space total)
```

由此可见，我们通过创建一个包含10万个随机五到九字符键和值的哈希表，大约增加了10兆字节的空间。几乎所有这些空间都用在了键和值本身上——9 MB（“用于208,576个`simple-character-string`对象的11,127,008字节”对比“用于9,217个`simple-character-string`对象的2,344,672字节”——新增约20万个字符串时略少一些）。

此外，如果检查这个哈希表，我们可发现其占有率相当高——大约90%！（键的数量为99706而非100000，这说明随机生成的键中有一小部分重复。）

```lisp
CL-USER> (describe *ht*)
#  [hash-table]
Occupancy: 0.9
Rehash-threshold: 1.0
Rehash-size: 1.5
Size: 111411
```

现在，进行一次简单的时间测量：

```lisp
CL-USER> (let ((keys (keys *ht*)))
(time (loop :repeat 100 :do
(dolist (k keys)
(gethash k *ht*)))))
Evaluation took:
0.029 seconds of real time
0.032000 seconds of total run time (0.032000 user, 0.000000 system)
110.34% CPU
72,079,880 processor cycles
0 bytes consed
```

现在，让我们尝试作为 MPHT（最小完美哈希表）实现的`const-tables`：

```lisp
CL-USER> (time (defparameter *ct* (cstab:build-const-table *ht*)))
...........................................................................
Evaluation took:
0.864 seconds of real time
...
CL-USER> (room)
...
Breakdown for dynamic space:
14,179,584 bytes for    78,624 simple-vector objects
11,128,464 bytes for   208,582 simple-character-string objects
9,169,120 bytes for   161,815 instance objects
8,481,536 bytes for   530,096 cons objects
3,521,808 bytes for     2,998 simple-array-unsigned-byte-32 objects
3,305,984 bytes for    54,668 simple-array-unsigned-byte-8 objects
7,678,064 bytes for   166,992 other objects
57,464,560 bytes for 1,203,775 dynamic objects (space total)
```

新表的元数据又增加了一兆字节，这与哈希表版本相比并无显著差异。诚然，我们通常希望在空间测量上更加精确。为此，SBCL 最近添加了一个分配分析器`sb-aprof`，但我们不会在本章深入探讨其用法。

现在进行时间测量：

```lisp
CL-USER> (let ((keys (rtl:keys *ht*)))
(time (loop :repeat 100 :do
(dolist (k keys)
(cstab:csget k *ct*)))))
Evaluation took:
3.561 seconds of real time
```

哎呀，性能下降了整整两个数量级！这归因于多个因素：我的实现相比 SBCL 内部实现缺乏优化、需要计算更多哈希值且使用了更慢的哈希函数，以及其他原因。我相信该实现至少可以提升一个数量级的速度，但即便如此，与默认哈希表相比，使用它又有什么好处呢？尤其是考虑到 MPHT 包含大量活动部件，并依赖于图遍历或高效成员测试等众多“底层”算法，其中大部分都需要自定义的高效实现……

不过，在某个方面，MPHT 可能具备优势：通过不存储键来显著减少空间使用。然而，如果我们需要区分表中的键和未知键，这就会变得棘手，因为未知键也会哈希到某个索引，即与现有键重叠。因此，要么必须事先知道键空间并在表中穷举覆盖，要么在我们预见可能出现未知键时，必须有某种前置的成员测试。不过，有一些方法可以高效地（精确地或概率性地）执行这种测试，其所需存储空间远小于存储键本身所需的空间。其中一些方法我们将在后续章节中看到。

如果省略键，整个表可以简化为一个**跳转表**。当所有键都是区间`[0, n)`内的整数时，跳转表便成为可能的一种底层技巧。它无需为每个可能的分支依次进行相等性比较，直到条件匹配为止；而是直接将数字用作偏移量。也就是说，该表由一个向量表示，每个哈希代码就是该向量中的索引。

MPHT 的跳转表将仅是一个数据数组，但有时对不同键需要执行不同的代码。这类更复杂的行为可以在 Lisp 中使用最低层级的操作符`tagbody`和`go`来实现（如果需要生成大型表，还可借助一些宏技巧）。这种实现将是 C 语言`switch`语句的完整模拟。这种“可执行”表的骨架如下所示，其中 0、1 等是 goto 标签：

```
(block nil
(tagbody (go key)
0 (return (do-something0))
1 (return (do-something1))
...))
```