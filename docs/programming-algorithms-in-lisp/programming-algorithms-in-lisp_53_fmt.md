# 无损压缩

无损压缩背后的思路直截了当：找到一种针对特定数据集量身定制的编码方式，使其产生的编码版本比使用标准编码的版本更短。这种编码的词汇表并非通用，它会为频繁出现的内容采用更紧凑的表示，为罕见内容采用更长的表示，而完全跳过那些从未出现的内容。这种编码方案很可能与结构无关，只是将字节序列转换为更小尺寸的其他序列，当然，针对特定结构感知的定制压缩也是可行的。

用一个简单例子就能说明这种方法。短语“this is a test”使用 8 位 ASCII 字符来表示每个字母。ASCII 字符总共有 256 个。然而，对于这条特定消息，只用了七个字符：`t`、`h`、`i`、`s`、`Space`、`a` 和 `e`。根据熵的定义，七个字符仅需 2.81 位即可区分。用 3 位（2.81 向上取整）而不是 8 位来编码它们，会使消息大小减少近三分之二。换句话说，我们可以创建如下词汇表（其中`#*000`是 Lisp 中 3 位零向量的字面表示）：

```
#h(#\t #*000
#\h #*001
#\i #*010
#\s #*011
#\a #*100
#\e #*101
#\Space #*110)
```

使用这个词汇表，我们的消息可以编码为如下位向量：`#*0000010100111100100111101001100001010111000`。与使用某种标准编码相比，其缺点在于我们需要将词汇表与消息打包在一起，这使得总尺寸比原始使用已知词汇表的 8 位标准编码更大。不过很明显，随着消息变长，词汇表的固定开销很快就会被消息尺寸减小所带来的收益所覆盖。然而，我们还必须考虑到，词汇表本身也可能持续增长，需要更多位来表示每个条目（例如，如果使用所有拉丁字母和数字，很快就会达到 6 或 7 位，我们的收益也会随之减少）。尽管如此，这种差异可以预先计算，并为每条消息或一批消息做出决策。例如，在这个例子中，词汇表大小可能为 30 字节，而消息尺寸缩减了 62.5%，因此，一条 50 个或更多字符的消息，即使把词汇表一起发送，使用这个词汇表编码后也会更加紧凑。当然，只有七个字符的情况相当特殊，但想想 DNA 序列，它仅有四个字符。

然而，这种简单的方法仅仅是个开始。再以拉丁字母表为例，有些字母，如 `q` 或 `x`，使用频率可能远低于 `p` 或 `a`。我们的编码方案使用等长向量来表示它们所有。但是，如果我们对更频繁使用的字符采用更短的表示，而对出现较少的字符采用更长的表示，就能获得额外的压缩收益。这正是霍夫曼编码背后的思想。

## 霍夫曼编码

霍夫曼编码为每条消息量身定制一个最优的“字母表”，根据所有字母的出现频率排序，并将其放入一棵二叉树中，其中频率最高的字母靠近树顶，频率最低的靠近树底。这棵树允许根据从树顶到达每个字母所需的向左或向右分支序列，为每个字母计算出唯一的编码。该算法的关键技巧是使用一个堆来维护字符（包括单个字符和已处理字符组）的有序状态。它自底向上构建树，首先提取两个频率最低的字母并合并：频率最低的放在左边，较高的放在右边。让我们考虑一下我们的测试消息。其中字母按频率排序如下：

```
((#\a 1) (#\e 1) (#\h 1) (#\i 2) (#\s 3) (#\t 3) (#\Space 3))
```

提取前两个字母得到如下小树：

```
((#\a #\e) 2)
/         \
(#\a 1)  (#\e 1)
```

合并这两个字母创建了一个总频率为 2 的树节点。为了进一步利用这个信息，我们将其放回队列中替换原来的字母，并在算法的后续步骤中继续代表它们：

```
((#\h 1) ((#\a #\e) 2) (#\i 2) (#\s 3) (#\t 3) (#\Space 3))
```

通过继续这个过程，我们将得到以下最终结果：

```
((#\s #\t #\Space #\i #\h #\a #\e) 14)
/                                \
((#\s #\t) 6)     ((#\Space #\i #\h #\a #\e) 8)
/        \        /                       \
(#\s 3)   (#\t 3) (#\Space 3)  ((#\i #\h #\a #\e) 5)
/               \
(#\i 2)  ((#\h #\a #\e) 3)
/           \
(#\h 1)  ((#\a #\e) 2)
/       \
(#\a 1)  (#\e 1)
```

从这棵树中，我们可以构建出最优编码：

```
#h(#\s #*00
#\t #*01
#\Space #*10
#\i #*110
#\h #*1110
#\a #*11110
#\e #*11111)
```

与之前每个字符固定使用 3 位的简单方法相比，三个最频繁的字母少用了 1 位，而两个最不频繁的字母多用了 2 位。编码后的消息变成 `#*01111011000101100010111101001111110001`，长度为 38，而之前的尝试是 43。

为了清晰起见，以下是使用预构建词汇表的编码和解码方法（为简化起见，它们对向量和字符串进行操作，而非流）：

```
(defun huffman-encode (envocab str)
  (let ((rez (make-array 0 :element-type 'bit
                         :adjustable t :fill-pointer t)))
    (rtl:dovec (char str)
      (rtl:dovec (bit (rtl:? envocab char))
        (vector-push-extend bit rez)))
    rez))

(defun huffman-decode (devocab vec)
  (let (rez)
    (dotimes (i (length vec))
      (dotimes (j (- (length vec) i))
        (rtl:when-it (rtl:? devocab (rtl:slice vec i (+ i j 1)))
          (push rtl:it rez)
          (incf i j)
          (return))))
    (coerce (reverse rez) 'string)))
```

值得回想一下，`vector-push-extend` 的实现方式不会每次调用时只调整数组增加 1 位。高效的实现“会做正确的事”，至于在这种情况下“正确的事”具体指什么（可能按一个机器字来调整）。你可以尝试手动扩展数组（使用 `adjust-array` 或为 `vector-push-extend` 提供第三个可选参数），并比较不同变体所需的时间，来更详细地验证我的说法。

最后，这是霍夫曼算法中最复杂的部分，它构建编码和解码词汇表（借助我们在第 9 章中开发的堆实现）：

```
(defun huffman-vocabs (str)
  ;; 这里我们假设 STR 中不止一个唯一字符
  (let ((counts #h())
        (q (make-heap :op '< :key 'rt))
        (envocab #h())
        (devocab #h(equal)))  ; 位向量作为键需要
                               ; 相等比较
    ;; 统计字符频率
    (rtl:dovec (char str)
      (incf (gethash char counts 0)))  ; 这里，我们使用 get# 的默认第三个参数
                                       ; 值为 0
    ;; 基于频率对字符进行堆排序
    (rtl:dotable (char count counts)
      (heap-push (pair char count) q))
    ;; 构建树
    (dotimes (i (1- (heap-size q)))
      (rtl:with (((lt cl) (heap-pop q))
                 ((rt cr) (heap-pop q)))
        (heap-push (pair (list lt rt) (+ cl cr))
                   q)))
    ;; 以深度优先搜索方式遍历树
    ;; 将到达每个叶节点的路径编码为位向量
    (labels ((dfs (node &optional (level 0) path)
               (if (listp node)
                   (progn
                     (dfs (rtl:lt node) (1+ level) (cons 0 path))
                     (dfs (rtl:rt node) (1+ level) (cons 1 path)))
                   (let ((vec (make-array level :element-type 'bit
                                           :initial-contents                                          (reverse path))))
                     (setf (rtl:? envocab node) vec
                           (rtl:? devocab vec) node)))))
      (dfs (lt (heap-pop q))))
    (list envocab devocab)))
```

### 哈夫曼编码实战：字典优化

压缩是直接比较实际空间节约量与理论预期值特别有趣的领域之一。然而，正如我们在前几章讨论过的，这种测量并不像执行速度测量那样简单直接。没错，如果我们将单个字节序列压缩成另一个序列，再没有比比较它们的长度更简单的事了，但在许多任务中，我们更希望看到压缩应用于复杂数据结构后的累积效果。这正是我们接下来要做的事情。

考虑我在文本语言识别工具 [wiki-lang-detec](https://github.com/vseloved/wiki-lang-detect) 开发工作中遇到的问题。该软件依赖多个大型字典，这些字典将字符串（字符三元组和单个单词）映射为浮点数。存储这些映射的直观方法是使用哈希表。然而，由于键数量庞大，这样的表通常会有可观的开销，我们希望避免这种情况。此外，键是字符串，因此压缩后它们有很好的减小占用空间潜力。数据还被序列化为按语言分文件的制表符分隔格式。以下是丹麦语单词级文件的示例：

```
afrika    -8.866735
i    -2.9428265
the    -6.3879676
ngo    -11.449115
of    -6.971129
kanye    -12.925021
e    -8.365895
natal    -12.171249
```

我们的任务是将数据加载到内存中，使得对键的访问具有常数运行时间，且占用空间最小。

让我们从基于哈希表的简单方法开始。以下函数将从默认目录（`*default-pathname-defaults*`）加载两个文件，并返回一个包含两个哈希表的列表——分别用于单词和三元组概率：

```lisp
(defun load-data-into-hts (lang)
(declare (optimize sb-c::instrument-consing))
(mapcar (lambda (kind)
(let ((rez (make-hash-table :test 'equal)))
(dolines (line (fmt "~A-~A.csv" lang kind))
(let ((space (position #\Space line)))
(rtl:sethash (slice line 0 space) rez
(read-from-string (slice line (1+ space))))))
rez))
'("words" "3gs")))
```

为了测量它将占用的空间，我们将使用一个新的 SBCL 扩展，称为来自 `sb-aprof` 包的分配分析。^((24)) 为了启用测量，我们在 `defun` 头部之后立即添加了一个特殊声明：`(optimize sb-c::instrument-consing)`。

现在，在运行代码之前，让我们看看 `room` 的输出：

```lisp
CL-USER> (room)
Dynamic space usage is:   60,365,216 bytes.
...
```

这是一个刚加载的镜像，所以空间使用量很小。通常，在开始实验之前，我会调用垃圾回收以确保没有来自之前运行的残留数据可能与当前数据重叠。在 SBCL 中，你可以通过 `(sb-ext:gc:full t)` 运行它。

现在，让我们在 `aprof` 下加载德语文件（最大的那些）。数据可以从项目的 [GitHub 仓库](https://github.com/vseloved/wiki-lang-detect/blob/master/models/wiki156min.zip) 获取。磁盘上两个德语文件（单词和三元组字典）的总大小约为 4 MB。

# 性能分析报告

以下是使用 `sb-aprof:aprof-run` 运行分析器后得到的结果：

```
CL-USER> (sb-aprof:aprof-run
(lambda () (defparameter *de* (load-data-into-hts "DE"))))
227 (of 50000 max) profile entries consumed
%        Bytes        Count    Function
-------  -----------    ---------    --------
24.2     34773600       434670    SB-KERNEL:%MAKE-ARRAY - #:|unknown|
19.4     27818880       217335    SB-IMPL::%MAKE-STRING-INPUT-STREAM - SB-IMPL::STRING-INPUT-STREAM
19.4     27818880       434670    SLICE - LIST
17.3     24775088                 SB-IMPL::HASH-TABLE-NEW-VECTORS
54.0     13369744         52      SIMPLE-VECTOR
46.0     11405344        156      (SIMPLE-ARRAY (UNSIGNED-BYTE 32) (*))
14.9     21406176                 SB-IMPL::ANSI-STREAM-READ-LINE-FROM-FRC-BUFFER
99.4     21280192     225209      (SIMPLE-ARRAY CHARACTER (*))
0.6       125984       7874      LIST
4.8      6957184     217412      SB-KERNEL::INTEGER-/-INTEGER - RATIO
00.0        14160                 SB-IMPL::%MAKE-PATHNAME
91.8        12992        812      LIST
8.2         1168          1      SIMPLE-VECTOR
00.0         4160          2      SB-IMPL::SET-FD-STREAM-ROUTINES - (SIMPLE-ARRAY CHARACTER (*))
00.0         3712                 SB-IMPL::%MAKE-DEFAULT-STRING-OSTREAM
62.1         2304          8      (SIMPLE-ARRAY CHARACTER (*))
37.9         1408          8      SB-IMPL::CHARACTER-STRING-OSTREAM
00.0         1024                 MAKE-HASH-TABLE
53.1          544          2      SIMPLE-VECTOR
46.9          480          6      (SIMPLE-ARRAY (UNSIGNED-BYTE 32) (*))
00.0          832                 SB-IMPL::%MAKE-FD-STREAM
73.1          608          2      SB-SYS:FD-STREAM
19.2          160          2      SB-VM::ARRAY-HEADER
7.7           64          2      (SIMPLE-ARRAY CHARACTER (*))
00.0          576                 GET-OUTPUT-STREAM-STRING
55.6          320          8      SIMPLE-BASE-STRING
44.4          256          8      SB-KERNEL:CLOSURE
00.0          400                 SB-KERNEL:VECTOR-SUBSEQ*
60.0          240          6      (SIMPLE-ARRAY CHARACTER (*))
40.0          160          5      SIMPLE-BASE-STRING
00.0          400          5      SB-IMPL::%%MAKE-PATHNAME - PATHNAME
00.0          384          2      SB-IMPL::%MAKE-HASH-TABLE - HASH-TABLE
00.0          288          4      SB-KERNEL:%CONCATENATE-TO-STRING - (SIMPLE-ARRAY CHARACTER (*))
00.0         1w92           12    SB-IMPL::UNPARSE-NATIVE-PHYSICAL-FILE - LIST
00.0          176            2    SB-IMPL::READ-FROM-C-STRING/UTF-8 - (SIMPLE-ARRAY CHARACTER (*))
00.0          128            4    SB-ALIEN-INTERNALS:%SAP-ALIEN - SB-ALIEN-INTERNALS:ALIEN-VALUE
00.0           96                 SB-IMPL::QUERY-FILE-SYSTEM
66.7           64            2    SB-KERNEL:CLOSURE
33.3           32            2    SB-VM::VALUE-CELL
=======  ===========
100.0    143576336
```

## 报告分析与解读

分析报告乍看之下相当晦涩，需要了解一些 SBCL 内部知识才能理解。它包含了测试运行期间进行的所有分配，因此我们应该注意到，部分已使用的内存是垃圾，将在下一次垃圾回收时被回收。我们可以通过查看 `room` 输出来确认这一点：

```
CL-USER> (room)
Dynamic space usage is:   209,222,464 bytes.
CL-USER> (sb-ext:gc :full t)
NIL
CL-USER> (room)
Dynamic space usage is:   107,199,296 bytes.
```

让我们详细研究这份报告。实际上，大约使用了 47 MB 用于新创建的数据结构——这比磁盘上存储数据所需的空间多出十倍以上。没错，高效访问需要牺牲大量空间。从报告中，我们可以推测这 47 MB 的来源：24.7 MB 用于哈希表结构本身（`SB-IMPL::HASH-TABLE-NEW-VECTORS`），21.4 MB 用于键（`SB-IMPL::ANSI-STREAM-READ-LINE-FROM-FRC-BUFFER`），外加少量记账信息。我们还可以推断浮点值占用了大约 7 MB（`SB-KERNEL::INTEGER-/-INTEGER - RATIO`），但它们似乎被直接放入哈希表数组中，没有经过任何间接引用。要验证这一假设是否正确，我们可以计算哈希表中键的总数，即 216993 个，然后乘以 32（此处使用的短浮点数的位数）。此外，前三行总共累计约 90 MB，占用了近三分之二的内存，这些都与数据读取及其处理有关；而这块内存在垃圾回收过程中被释放。

因此，尽管这份报告不易理解，但它为算法运行期间空间的使用方式提供了深刻洞见。而能够指定在每个代码块层级跟踪哪些内容，使其变得更加有用。

## 数据来源与优化潜力

从获得的分解情况来看，我们可以看到当前方案的优化潜力：

*   使用比哈希表更节省空间的数据结构，可能会为我们节省高达 17 MB 的空间（7 MB 的浮点值将保持不变）。
*   如果压缩键，还可以节省另外 20 MB。

让我们尝试第二个选项，因为它正是本章的重点。我们将使用已创建的哈希表，用哈夫曼编码的键来生成新的哈希表。以下是词概率表的内容：

## 以下是用于转换这些表的函数：

```lisp
;; 以下输出是在*print-length*设置为 10 时获得的
CL-USER> (rtl:print-ht (first *de*))
#{EQUAL
"afrika" -9.825206
"i" -7.89809
"the" -7.0929685
"ngo" -12.696277
"noma" -14.284437
"of" -6.82038
"kanye" -14.233144
"e" -7.7334323
"natal" -11.476304
"c" -8.715089
...
}
```

以下是用于转换这些表的函数：

```lisp
(defun huffman-tables (hts envocab)
  (declare (optimize sb-c::instrument-consing))
  (mapcar (lambda (ht)
    (let ((rez (make-hash-table :test 'equal)))
      (rtl:dotable (str logprob ht)
        (setf (rtl:? rez (huffman-encode envocab str)) logprob))
      rez))
    hts))
;; 应该根据所有*DE*表的键单独构建哈夫曼编码词汇表*DE-VOCAB*
CL-USER> (sb-aprof:aprof-run
          (lambda () (defparameter *de2* (huffman-tables *de* *de-vocab*))))
1294 (of 50000 max) profile entries consumed
%        Bytes        Count    Function
-------  -----------  ---------  --------
42.5     44047104     1376461    SB-VM::ALLOCATE-VECTOR-WITH-WIDETAG - ARRAY
23.9     24775088                SB-IMPL::HASH-TABLE-NEW-VECTORS
54.0     13369744     52         SIMPLE-VECTOR
46.0     11405344     156        (SIMPLE-ARRAY (UNSIGNED-BYTE 32) (*))
20.1     20864160                HUFFMAN-ENCODE
83.3     17386800     217335     SB-VM::ARRAY-HEADER
16.7     3477360      217335     SIMPLE-BIT-VECTOR
6.7      6955072      217335     SB-KERNEL:VECTOR-SUBSEQ* - SIMPLE-BIT-VECTOR
3.4      3477360      217335     (SB-PCL::FAST-METHOD RUTILS.GENERIC::GENERIC-SETF :AROUND (T T)) - LIST
3.4      3477360      217335     (SB-PCL::FAST-METHOD RUTILS.GENERIC::GENERIC-SETF (HASH-TABLE T)) - LIST
00.0     2464         77         SB-KERNEL::INTEGER-/-INTEGER - RATIO
00.0     1024                    MAKE-HASH-TABLE
53.1     544           2         SIMPLE-VECTOR
46.9     480           6         (SIMPLE-ARRAY (UNSIGNED-BYTE 32) (*))
00.0     384           2         SB-IMPL::%MAKE-HASH-TABLE - HASH-TABLE
00.0     96                      SB-C::%PROCLAIM
66.7     64            2         LIST
33.3     32            1         SB-KERNEL:CLOSURE
00.0     96            2         SB-INT:SET-INFO-VALUE - SIMPLE-VECTOR
00.0     64            2         SB-THREAD:MAKE-MUTEX - SB-HREAD:MUTEX
00.0     32            1         SB-IMPL::%COMPILER-DEFVAR - LIST
00.0     32            2         HUFFMAN-TABLES - LIST
00.0     16            1         SB-KERNEL:ASSERT-SYMBOL-HOME-PACKAGE-UNLOCKED - LIST
======= ===========
100.0   103600352
CL-USER> (sb-ext:gc :full t)
NIL
CL-USER> (room)
Dynamic space usage is:   139,922,208 bytes.
```

因此，我们占用了额外的 32 MB 空间（而不是 47 MB），其中一部分似乎被其他不相关的数据（例如我实验中在 REPL 中重新定义的一些函数）占用，因为压缩后的键仅占用了 3.5 MB：

```
3477360     217335     SIMPLE-BIT-VECTOR
```

这比原来的大小减少了五倍多，或者说整个数据结构压缩了近 40%！

那性能如何呢？每次数据访问都需要进行哈夫曼压缩，所以让我们测量一下普通字符串键和位向量键所花费的时间。我们将使用来自`wiki-lang-detect`仓库的另一个文件进行冒烟测试——[Faust 的一段代码片段](https://github.com/vseloved/wiki-lang-detect/blob/master/data/smoke/de.txt)：

```lisp
CL-USER> (defparameter *de-words*
  (let ((words (list))
        (dict (first *de*)))
    (rtl:dolines (line "data/smoke/de.txt")
      (dolist (word (split #\Space line))
        (push word words)))
    words))
CL-USER> (length *de-words*)

CL-USER> (let ((vocab (first *de*)))
  (time (loop :repeat 1000 :do
    (dolist (word *de-words*)
      (gethash word vocab)))))
Evaluation took:
0.045 seconds of real time
CL-USER> (let ((vocab (first *de2*)))
  (time (loop :repeat 1000 :do
    (dolist (word *de-words*)
      (gethash (huffman-encode *de-vocab* word) vocab)))))
Evaluation took:
0.341 seconds of real time
```

嗯，用霍夫曼编码的话，速度慢了将近 10 倍。:( 有什么办法可以加快速度吗？为了回答这个问题，我们可以使用另一个分析器——这次是一个更传统的分析器，它可以测量每个操作中花费的时间。SBCL 提供了两种版本的分析器：精确分析器和统计分析器。统计分析器不会严重干扰程序流程，因为它使用采样来捕获分析数据，并且是开发者中首选的。要使用它，我们需要执行`(require 'sb-sprof)`，然后在启用分析的情况下运行计算（冗长的输出已被删减，只显示最重要的部分）：

# 性能分析结果与优化尝试

以下是使用 `sb-sprof` 进行性能分析得到的结果，以及后续的优化思路。

## 初始性能分析

```
CL-USER> (let ((dict (first *de2*)))
(sb-sprof:with-profiling (:report :graph)
(loop :repeat 100 :do
(dolist (word *de-words*)
(gethash (huffman-encode *de-vocab* word) dict)))))
Number of samples:   34
Sample interval:     0.01 seconds
Total sampling time: 0.34 seconds
Number of cycles:    0
Sampled threads:
#
Count     %  Count     %      Callees

24  70.6                   "Unknown component: #x52CD6390" [41]
5  14.7     24  70.6      HUFFMAN-ENCODE [1]
1   2.9                   SB-IMPL::GETHASH/EQL [17]
1   2.9                   SB-IMPL::GETHASH3 [6]
1   2.9                   LENGTH [14]
1   2.9                   SB-KERNEL:HAIRY-DATA-VECTOR-REF/CHECK-BOUNDS [13]
2   5.9                   (SB-VM::OPTIMIZED-DATA-VECTOR-REF BIT) [5]
13  38.2                   VECTOR-PUSH-EXTEND [11]

4  11.8                   SB-VM::EXTEND-VECTOR [4]
4  11.8      4  11.8      SB-VM::ALLOCATE-VECTOR-WITH-WIDETAG [2]

6  17.6                   "Unknown component: #x52CD6390" [41]
3   8.8      6  17.6      SB-IMPL::GETHASH/EQUAL [3]
1   2.9                   SXHASH [42]
2   5.9                   SB-INT:BIT-VECTOR-= [10]

8  23.5                   VECTOR-PUSH-EXTEND [11]
2   5.9      8  23.5      SB-VM::EXTEND-VECTOR [4]
2   5.9                   SB-VM::COPY-VECTOR-DATA [9]
4  11.8                   SB-VM::ALLOCATE-VECTOR-WITH-WIDETAG [2]

2   5.9                   HUFFMAN-ENCODE [1]
2   5.9      2   5.9      (SB-VM::OPTIMIZED-DATA-VECTOR-REF BIT) [5]

...
Self        Total        Cumul
Nr  Count     %  Count     %  Count     %    Calls  Function

1      5  14.7     24  70.6      5  14.7        -  HUFFMAN-ENCODE
2      4  11.8      4  11.8      9  26.5        -  SB-VM::ALLOCATE-VECTOR-WITH-WIDETAG
3      3   8.8       6  17.6     12  35.3        -  SB-IMPL::GETHASH/EQUAL
4      2   5.9      8  23.5     14  41.2        -  SB-VM::EXTEND-VECTOR
5      2   5.9      2   5.9     16  47.1        -  (SB-VM::OPTIMIZED-DATA-VECTOR-REF BIT)
6      2   5.9      2   5.9     18  52.9        -  SB-IMPL::GETHASH3
7      2   5.9      2   5.9     20  58.8        -  GETHASH
8      2   5.9      2   5.9     22  64.7        -  (SB-VM::OPTIMIZED-DATA-VECTOR-SET BIT)
9      2   5.9      2   5.9     24  70.6        -  SB-VM::COPY-VECTOR-DATA
10      2   5.9      2   5.9     26  76.5        -  SB-INT:BIT-VECTOR-=
11      1   2.9     13  38.2     27  79.4        -  VECTOR-PUSH-EXTEND
12      1   2.9      1   2.9     28  82.4        -  SB-VM::SLOW-HAIRY-DATA-VECTOR-SET
13      1   2.9      1   2.9     29  85.3        -  SB-KERNEL:HAIRY-DATA-VECTOR-REF/CHECK-BOUNDS
14      1   2.9      1   2.9     30  88.2        -  LENGTH
15      1   2.9      1   2.9     31  91.2        -  SB-KERNEL:HAIRY-DATA-VECTOR-SET
16      1   2.9      1   2.9     32  94.1        -  SB-KERNEL:VECTOR-SUBSEQ*
17      1   2.9      1   2.9     33  97.1        -  SB-IMPL::GETHASH/EQL
...
```

## 结果分析与第一次优化尝试

毫不意外，大部分时间都花在了 `huffman-encode` 上，其中最大的部分是 `vector-push-extend` 和哈希表访问（用于获取字母的霍夫曼编码）。当然，与其在每次迭代中扩展向量，不如直接将每个字符的位批量复制到向量中。让我们尝试一下，看看效果：

```lisp
(defun huffman-encode2 (envocab str)
(let ((vecs (map 'vector (lambda (ch) (get# ch envocab))
str))
(total-size 0))
(rtl:dovec (vec vecs)
(incf total-size (length vec)))
(let ((rez (make-array total-size :element-type 'bit))
(i 0))
(rtl:dovec (vec vecs)
(let ((size (length vec)))
(setf (subseq rez i) vec)
(incf i size)))
rez)))
```

然后进行测试：

```
CL-USER> (let ((vocab (first *de2*)))
(time (loop :repeat 1000 :do
(dolist (word *de-words*)
(gethash (huffman-encode2 *de-vocab* word) vocab)))))
Evaluation took:
0.327 seconds of real time
```

几乎没有区别。嗯，这是微优化的常见情况：你有一个绝妙的想法，在分析器下尝试，然后，嗯，没有区别……但这不会阻止我们。另一个想法是使用跳转表代替哈希表来存储字符到向量的映射。我的数据中大约只有 500 个字符有映射，尽管它们跨越了整个 Unicode 范围：

```
CL-USER> (reduce 'max (mapcar 'char-code (rtl:keys *de-vocab*)))

CL-USER> (defparameter *jvocab* (make-array (1+ 65533)
:element-type 'bit-vector
:initial-element #*))
CL-USER> (rtl:dokv (k v *de-vocab*)
(setf (aref *jvocab* (char-code k)) v))
(defun huffman-encode3 (envocab str)
(let ((rez (make-array 0 :element-type 'bit :adjustable t :fill-pointer t)))
(rtl:dovec (char str)
;; 这里，我们将哈希表改为了跳转表
(rtl:dovec (bit (svref envocab (char-code char)))
(vector-push-extend bit rez)))
rez))
CL-USER> (let ((vocab (first *de2*)))
(time (loop :repeat 1000 :do
(dolist (word *de-words*)
(gethash (huffman-encode3 *jvocab* word) vocab)))))
Evaluation took:
0.308 seconds of real time
```

好，我们得到了大约 10%的改进。这是一个开始。但如果要显著优化这个实现，还需要更多的想法和实验。不过，为了节省本书的篇幅，我们不再继续讨论。

另一个可用于分析性能并思考进一步改进的工具是火焰图——一种可视化分析器输出的方法。`cl-flamegraph`是`sb-sprof`的一个包装器，它生成通用格式的输出，可以进一步由 Perl 工具处理，以生成图像本身。这是我得到的基本输出。它相当粗糙，可能需要使用 Perl 工具进行调整才能获得更漂亮的图像：

![../images/502489_1_En_14_Chapter/502489_1_En_14_Figb_HTML.jpg](img/502489_1_En_14_Figb_HTML.jpg)

总而言之，键压缩本身可以在牺牲性能的情况下显著减少使用的空间。

另一个可能的攻击角度是从哈希表迁移到更节省空间的结构。我们已经在第[8]章中对此方向进行了一些探索。