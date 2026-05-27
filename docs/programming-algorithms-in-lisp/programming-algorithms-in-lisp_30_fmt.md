# 字典树

如果有人问我“最被低估的数据结构是什么？”，我可能会说，字典树（trie）。对我来说，字典树是一份不断给予的礼物，它已经在几个看似无望的情况下拯救了我的程序性能。此外，它们非常易于理解和实现。

字典树也被称为前缀树。通常，当字典条目众多且彼此之间存在一些重叠时，它被用来优化字典的存储和查找。最明显的例子就是一本普通的英语词典。很多单词有共同的词干（`“work”，“word”，“worry”` 都以相同的开头 `“wor”` 开始），并且同一个单词有许多词形变化（`“word”，“words”，“wording”，“worded”`）。

实现字典树有很多方法。让我们讨论一种最直接、也可以说是最原始的方法。下面是一个字典树，用于表示一个基于字符的字符串字典，并使用一个关联列表来存储子节点指针：

```lisp
(defstruct (tr-node (:conc-name nil))
  val
  (children (list)))
(defun tr-lookup (key root)
  (rtl:dovec (ch key
      ;; 当迭代正常终止时
      ;; 我们已经找到了我们正在寻找的节点
      (val root))
    (rtl:if-it (rtl:assoc1 ch (children root))
      (setf root rtl:it)
      (return))))
(defun tr-add (key val root)
  (let ((i 0))
    (rtl:dovec (ch key )
      (rtl:if-it (rtl:assoc1 ch (children root))
        (setf root rtl:it
              i (1+ i))
        (return)))
    (if (= i (length key))
        ;; 键处已经存储了某些内容 -
        ;; 因此我们发出一个可继续的错误，
        ;; 给用户两个选项：覆盖或中止
        (cerror "分配一个新值"
                "在键: ~A 处已存在一个值" (val root))
        (rtl:dovec (ch (rtl:slice key i))
          (let ((child (make-tr-node)))
            (push (cons ch child) (children root))
            (setf root child))))
    (setf (val root) val)))
CL-USER> (defparameter *trie* (make-tr-node))
*TRIE*
CL-USER> *trie*
#S(TR-NODE :VAL NIL :CHILDREN NIL)
```

为简洁起见，我们不会为字典树定义专门的打印函数，而是使用默认函数。然而，在实际环境中，强烈建议这样做：

```lisp
CL-USER> (tr-lookup "word" *trie*)
NIL
CL-USER> (tr-add "word" 42 *trie*)

CL-USER> *trie*
#S(TR-NODE
   :VAL NIL
   :CHILDREN
   ((#\w
     . #S(TR-NODE
          :VAL NIL
          :CHILDREN
          ((#\o
            . #S(TR-NODE
                 :VAL NIL
                 :CHILDREN
                 ((#\r
                   . #S(TR-NODE
                        :VAL NIL
                        :CHILDREN
                        ((#\d
                          . #S(TR-NODE
                               :VAL 42
                               :CHILDREN NIL)))))))))))))
CL-USER> (tr-lookup "word" *trie*)

CL-USER> (tr-add "word" :foo *trie*)
There was already a value at key: 42
[Condition of type SIMPLE-ERROR]
Restarts:
  0: [CONTINUE] Assign a new value
  1: [RETRY] Retry SLIME REPL evaluation request.
  2: [*ABORT] Return to SLIME's top level.
  3: [ABORT] abort thread (#)
Backtrace:
  0: (TR-ADD "word" :FOO #S(TR-NODE :VAL 42 :CHILDREN NIL))
  1: (SB-INT:SIMPLE-EVAL-IN-LEXENV (TR-ADD "word" :FOO *TRIE*) #)
  2: (EVAL (TR-ADD "word" :FOO *TRIE*))
--more--
;;; 选择重启 0
:FOO
CL-USER> (tr-add "we" :baz *trie*)
:BAZ
CL-USER> *trie*
#S(TR-NODE
   :VAL NIL
   :CHILDREN
   ((#\w
     . #S(TR-NODE
          :VAL NIL
          :CHILDREN
          ((#\e . #S(TR-NODE
                     :VAL :BAZ
                     :CHILDREN NIL))
           (#\o . #S(TR-NODE
                     :VAL NIL
                     :CHILDREN
                     ((#\r
                       . #S(TR-NODE
                            :VAL NIL
                            :CHILDREN
                            ((#\k
                              . #S(TR-NODE
                                   :VAL :BAR
                                   :CHILDREN NIL))
                             (#\d
                              . #S(TR-NODE
                                   :VAL :FOO
                                   :CHILDREN NIL)))))))))))))
```

有许多方法可以优化这个字典树实现。首先，你可以看到在无值的中间节点上浪费了一些空间。这个问题可以通过`基数树`（也称为 Patricia 树）来修正，它会合并所有中间节点。也就是说，我们的字典树将变成下面这种更紧凑的结构：

```lisp
#S(TR-NODE
   :VAL NIL
   :CHILDREN
   ((#\w
     . #S(TR-NODE
          :VAL NIL
          :CHILDREN
          ((#\e . #S(TR-NODE
                     :VAL :BAZ
                     :CHILDREN NIL))
           ("or" . #S(TR-NODE
                      :VAL NIL
                      :CHILDREN ((#\k . #S(TR-NODE
                                          :VAL :BAR
                                          :CHILDREN NIL))
                                 (#\d . #S(TR-NODE
                                           :VAL :FOO
                                           :CHILDREN NIL))))))))))))
```

此外，还有利用数组来存储字典树偏移量（类似于堆）的方法，而不是使用链表主干。这种变体被称为`简洁`字典树。此外，还有压缩字典树、哈希数组映射字典树以及其他类型的字典树。

字典树的主要优势在于高效的空间利用，这得益于消除了键存储中的重复。在许多场景下，使用字典树还能提高访问速度。考虑一下匹配短语词典的任务，例如，生物或医学术语、公司名称、艺术作品名称等等。这些通常是两到三个单词长的短语，但偶尔也可能出现十个或更多单词的特例。直接的方法是将字典放入哈希表，然后从每个单词开始，遍历输入字符串，尝试在哈希表中找到短语。唯一的问题是：短语的结尾在哪里？正如我们所说，短语长度可能从一到十个单词不等。使用哈希表，我们必须检查每一种变体：一个单词的短语、两个单词的短语，一直到最大长度。而且，如果有多个短语共享相同的开头（这是常见情况），那么对于每种变体，我们都会重复计算该开头部分的哈希值（除非使用加法哈希，但不建议用于哈希表）。而使用字典树，所有重复都是不必要的：我们可以迭代地匹配每个单词，直到在树中找到匹配项，或者发现当前子短语无法继续匹配下去。