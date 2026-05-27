# 字符串分割

现在我们来看另一个一维问题：假设我们有一个单词字典，以及一个由这些单词组成的字符串，但单词之间的空格丢失了——它们粘在了一起。我们需要恢复带有空格的原始字符串，或者换句话说，将字符串分割成单词。这是字符串分割问题的一个实例。如果你好奇这种情况在现实中会如何以及在哪里发生，不妨考虑一下不必须包含空格的中文文本。每个中文语言处理系统都需要解决类似的任务。

以下是输入示例：

```
字符串: thisisatest
字典: a, i, s, at, is, hi, ate, his, sat, test, this
预期输出: this is a test
```

很明显，即使字典这么小，我们也有多种方式分割该字符串。最直接、最朴素的方法是使用`贪心`算法。例如，一种“最短优先”方案会尝试从字典中找到从当前位置开始的最短单词，然后将其（作为前缀）从字符串中分割出来。结果会得到如下分割：`this i sat est`。但最后一部分`est`不在字典中，因此该算法未能产生某些可能正确的分割（虽然如果初始条件不同，它碰巧也可能成功）。另一种版本——“最长优先”方法——会寻找最长单词而不是最短的。这会导致：`this is ate st`。同样，最后的 token 不是一个单词。很明显，这些简单的做法是不正确的，我们需要一个更精妙的解决方案。

作为开发这种暴力方法时的常见后续步骤，开发者会求助于`回溯`：当计算到达字符串中某个位置，而该位置之后无法从字典中找到任何单词时，它会回退到上一个成功分割的位置，并尝试一个不同的单词。这个过程可能需要回退多步——甚至可能回到最开始。因此，在最坏情况下，为了找到正确的分割，我们可能需要穷举所有能拼成该字符串的单词组合。

以下是递归最短优先贪心算法的操作图示：

```lisp
(defun shortest-first-restore-spaces (dict str)
  (dotimes (i (length str))
    (let ((word (rtl:slice str 0 (1+ i))))
      (when (rtl:? dict word)
        (return (rtl:cond-it
                  ((= (1+ i) (length str))
                   word)
                  ((shortest-first-restore-spaces dict (rtl:slice str (1+ i)))
                   (format nil "~A ~A" word rtl:it))))))))

CL-USER> (defparameter *dict* (rtl:hash-set 'equal "a" "i" "at" "is" "hi" "ate"
                                            "his" "sat" "test" "this"))

CL-USER> (trace shortest-first-restore-spaces)

CL-USER> (shortest-first-restore-spaces *dict* "thisisatest")
0: (SHORTEST-FIRST-RESTORE-SPACES # "thisisatest")
1: (SHORTEST-FIRST-RESTORE-SPACES # "isatest")
2: (SHORTEST-FIRST-RESTORE-SPACES # "satest")
3: (SHORTEST-FIRST-RESTORE-SPACES # "est")
3: SHORTEST-FIRST-RESTORE-SPACES returned NIL
2: SHORTEST-FIRST-RESTORE-SPACES returned NIL
1: SHORTEST-FIRST-RESTORE-SPACES returned NIL
0: SHORTEST-FIRST-RESTORE-SPACES returned NIL
NIL
```

## 通过回溯寻找解决方案

为了引入回溯，我们需要在递归调用失败的情况下避免直接返回：

```lisp
(defun bt-shortest-first-restore-spaces (dict str)
  (dotimes (i (length str))
    (let ((word (rtl:slice str 0 (1+ i))))
      (when (rtl:in# word dict)
        (when (= (1+ i) (length str))
          (return word))
        (rtl:when-it (bt-shortest-first-restore-spaces
                      dict (slice str (1+ i)))
          (return (format nil "~A ~A" word rtl:it)))))))

CL-USER> (trace shortest-first-restore-spaces)
CL-USER> (bt-best-first-restore-spaces *dict* "thisisatest")
0: (BT-SHORTEST-FIRST-RESTORE-SPACES # "thisisatest")
1: (BT-SHORTEST-FIRST-RESTORE-SPACES # "isatest")
2: (BT-SHORTEST-FIRST-RESTORE-SPACES # "satest")
3: (BT-SHORTEST-FIRST-RESTORE-SPACES # "est")
3: BT-SHORTEST-FIRST-RESTORE-SPACES returned NIL
2: BT-SHORTEST-FIRST-RESTORE-SPACES returned NIL
;; 回溯从这里开始
2: (BT-SHORTEST-FIRST-RESTORE-SPACES # "atest")
3: (BT-SHORTEST-FIRST-RESTORE-SPACES # "test")
3: BT-SHORTEST-FIRST-RESTORE-SPACES returned "test"
2: BT-SHORTEST-FIRST-RESTORE-SPACES returned "a test"
1: BT-SHORTEST-FIRST-RESTORE-SPACES returned "is a test"
0: BT-SHORTEST-FIRST-RESTORE-SPACES returned "this is a test"
"this is a test"
```

Lisp 的 `trace` 是理解递归函数行为的宝贵工具。不幸的是，它不适用于循环，处理循环时不得不求助于调试打印。

认识到这是暴力方法后，我们不妨采用另一种方法：从字典中生成所有总字符数为 `n` 的单词组合，然后选择那些与当前字符串匹配的。这个方案的确切复杂度是 `O(2^n)`。换句话说，我们的解法会导致可能变体数量上的`组合爆炸`——这对于任何算法开发者来说都是明确不可行的。

所以我们需要想点别的办法，正如你可能已经猜到的，`动态规划（DP）`非常契合，因为该问题具有最优子结构：字符串子串中的一个完整单词在整个字符串中也仍然是一个完整单词。基于这个理解，让我们以更适合 DP 的方式重新描述任务：找到字符串中每个结束一个完整单词的字符，使得所有单词组合起来覆盖整个字符串且互不重叠。

## 引入动态规划

以下是基于 DP 的流程实现。除了计算字典中最长单词的长度（这通常可以在离线状态下完成）之外，它只需要单次正向和反向遍历。正向遍历是对字符串的线性扫描，在每个字符处尝试找出所有以该字符开头且与字符串匹配的单词。这次遍历的复杂度为 `O(n * w)`，其中 `w` 是字典中最长单词的常数长度，也就是说，它实际上是 `O(n)`。反向遍历（在 DP 上下文中称为`解码`）利用存储在 `dp` 数组中的所谓后向指针来恢复空格。下面是一个返回单个匹配的简单实现。也可以不通过反向遍历，而是使用递归变体来累积所有可能的变体：

```lisp
(defun dp-restore-spaces (dict str)
(let ((dp (make-array (1+ (length str)) :initial-element nil))
;; 在生产实现中，以下计算
;; 应在预处理阶段完成
(w (reduce 'max (mapcar 'length (keys dict))))
(begs (list))
(rez (list)))
;; 外层循环尝试寻找下一个单词
;; 仅从之前找到的单词的结束位置开始
(do ((i 0 (pop begs)))
((or (null i)
(= i (length str))))
;; 内层循环检查长度为 1..w 的所有子串
(do ((j (1+ i) (1+ j)))
((>= j (1+ (min (length str)
(+ w i)))))
(when (rtl:? dict (rtl:slice str i j))
(setf (aref dp j) i)
(push j begs)))
(setf begs (reverse begs)))
;; 反向遍历
(do ((i (length str) (aref dp i)))
((null (aref dp i)))
(push (rtl:slice str (aref dp i) i) rez))
(strjoin #\Space rez)))
```

```
CL-USER> (dp-restore-spaces *dict* "thisisatest")
"this is a test"
```

与斐波那契数列类似，这个问题的解决方案在选择分割的多个变体时，并未使用任何额外信息；它只是选择第一个。然而，如果我们想找到对人类读者来说最合理的变体，就需要添加某种合理性度量。一个想法可能是使用词频词典，即优先选择在语言中出现频率更高的词。不幸的是，这种方法也有缺点：它会过度强调短而高频的词，例如限定词，并且不考虑单词在上下文中的组合方式。一个更高级的方案是使用不仅包含单词，还包含单独短语（`ngrams`）的词频词典。从语言学角度来看，使用的短语越长越好，但从工程角度来看则越差：需要更多的存储空间和更多的数据来处理，以便为所有可能的变体收集可靠的统计信息。此外，随着`ngram`中单词数量的增加，我们很快会面临组合爆炸的问题。对于这个特定任务，最佳点可能是二元词组或三元词组，即两个或三个单词的短语。使用它们时，我们必须为程序提供另一个词典，并将当前分割的合理性度量追踪为所选`ngram`频率的乘积。这样表述后，我们的练习不仅是一个算法任务，更是一个优化问题。而`DP`（动态规划）也适合解决此类问题。事实上，在运筹学领域中，这正是`DP`最初设计的主要目的。^(¹⁷)我们将在下一个问题——文本对齐中看到它的实际应用。届时，你将能够应用相同的方法来创建一个更智能的程序（我们称之为`restore-spaces-plausibly`）。

## 文本对齐

文本对齐任务与编辑和阅读软件都相关：给定一个由段落组成的文本，将每个段落分割成只包含完整单词的行，并满足给定的行长度限制，使得各行长度的方差最小。其解决方案可用于例如在具有`align=justify`属性的 HTML 块中显示文本。

更正式的任务描述如下：

- 算法接收一个文本字符串和一个行长度限制（例如 80 个字符）。
- 存在一个合理性公式，用于指定每行短于长度限制时的惩罚。通常的公式如下：
- 结果应是一个字符串列表。

```lisp
(defun penalty (limit length)
  (if (<= length limit)
      (expt (- limit length) 3)
      most-positive-fixnum))
```

当我们在`DP`的背景下讨论这个问题时，首先需要确定其最优子结构是什么。表面上看，我们可以断言最优解中的行应该只包含那些根据公式具有最小惩罚的行。然而，这并不总是成立，因为一些具有最佳合理性（长度最接近 80 个字符）的潜在行可能会重叠，也就是说，最优分割可能无法包含所有这些行。我们可以可靠地断言的是，如果文本从位置 0 到`i`已经对齐，那么无论前缀如何分割成行，我们仍然可以最优地对剩余部分进行对齐。这基本上与字符串分割中的情况相同，在字符串分割中，我们并不关心字符串在位置`i`之前是如何分割的。这也是`DP`问题中的一个常见主题：允许我们节省冗余计算的关键特性是，我们只记住导致特定部分解的最优计算结果，而不关心获取该结果的具体路径（除了我们关心恢复路径，但这正是反向指针的作用——它不影响算法的正向传递）。因此，文本对齐的最优子结构属性是：如果整个字符串的最优分割包含连续索引`x`和`y`，那么从 0 到`y`的最优分割应该包含`x`。

让我们用 50 个字符的行长度限制来对齐以下文本：

```
Common Lisp is the modern, multi-paradigm, high-performance, compiled,
ANSI-standardized, most prominent descendant of the long-running family
of Lisp programming languages.
```

假设我们已经对齐了前 104 个字符。这给我们留下了一个长度为 69 的后缀：`descendant of the long-running family of Lisp programming languages.`由于它的长度超过 50 个字符但小于 100 个字符，我们可以推断它恰好需要一次分割。这个分割可以在第一个词、第二个词、第三个词等之后进行。让我们计算每个候选方案的总合理性：

```
after "the": 5832 + 0 = 5832
after "long-running": 6859 + 2197 = 9056
after "family": 1728 + 8000 = 9728
after "of": 729 + 12167 = 12896
after "Lisp": 64 + 21952 = 22016
```

因此，从索引 105 处开始的最优分割^(¹⁸)是分割成字符串：`"descendant of the"`和`"long-running family of Lisp programming languages."`现在，我们尚未保证索引 105 实际上是整个字符串最优分割中的点，但如果是，我们便已经知道如何继续。这是基于`DP`的对齐算法的关键思想：从末尾开始，利用之前的计算结果，计算每个词后对剩余后缀进行对齐的成本。起初，当后缀长度低于行长度限制时，只需单次调用合理性函数即可轻松计算。当超过行长度限制后，计算将由两部分组成：合理性惩罚和先前计算的值。

```lisp
(defun justify (limit str)
  (rtl:with ((toks (reverse (split #\Space str)))
             (n (length toks))
             (penalties (make-array n))
             (backptrs (make-array n))
             (lengths (make-array n)))
    ;; 前向传递（从字符串末尾开始）
    (rtl:doindex (i tok toks)
      (let ((len (+ (length tok) (max 0 (aref lengths (1- i))))))
        (setf (aref lengths i) (1+ len))
        (if (<= len limit)
            (setf (aref penalties i) (expt (- limit len) 3))
            (progn
              (setf (aref penalties i) most-positive-fixnum)
              (do ((j (1- i) (1- j)))
                  ((< j 0))
                (let* ((this-len (- (aref lengths i) (aref lengths j)))
                       (cost (if (<= this-len limit)
                                 (expt (- limit this-len) 3)
                                 most-positive-fixnum))
                       (total (+ cost (aref penalties j))))
                  (when (< total (aref penalties i))
                    (setf (aref penalties i) total
                          (aref backptrs i) j)))))))
    ;; 反向构建结果
    (let ((result (list))
          (i (1- n)))
      (loop while (>= i 0) do
        (let ((j (aref backptrs i)))
          (push (rtl:slice str
                           (if j (aref lengths j) 0)
                           (aref lengths i))
                result)
          (setf i j)))
      (strjoin #\Newline result))))
```

```
CL-USER> (justify 50 "Common Lisp is the modern, multi-paradigm, high-performance, compiled, ANSI-standardized, most prominent descendant of the long-running family of Lisp programming languages.")
Common Lisp is the modern, multi-paradigm,
high-performance, compiled, ANSI-standardized,
most prominent descendant of the long-running
family of Lisp programming languages.
```

虽然这个函数稍长一些，但从概念上看相当简单。我为了高效实现它而需要的关键思路，就是额外用一个数组来存储我们目前已检查过的所有字符串后缀的`lengths`（长度）。这样一来，我们就可以两次运用记忆化技术——既避免重复计算惩罚值，也避免重复计算后缀长度——并且在每次迭代时都能用到所有已检查过的数据。如果我们直接存储后缀本身，那么每次迭代都还需要执行额外的 `O(n)` 长度计算。

## 算法执行过程

该算法执行两次传递。在前向传递中（实际上是从末尾开始执行），它通过将当前行与剩余后缀的最小联合惩罚值（该后缀的惩罚值已在算法之前的某次迭代中计算得出）填入动态规划数组的各个槽位。在反向传递中，通过从最后一个索引开始遍历反向指针，提取出最终的各行文本。

## 关键区别与优化框架

与之前动态规划示例的关键区别在于以下几行代码：

```lisp
(setf (aref penalties i) min
      (aref backptrs  i) arg)
```

将它们（连同整个最小化循环）加入后，动态规划就变成了一个优化框架，在此案例中用于最小化惩罚值。正如我们所说，`backptrs`（反向指针）数组用于回溯得到最优解的步骤。因为最终（对于大多数动态规划优化问题也是如此）我们关心的是这个序列，而非优化结果本身。

## 优化问题与递推关系

正如我们所见，对于优化问题，最优子结构性质体现为一个数学公式，称为`递推关系`。它是从算法当前步骤可能存在的多个变体中选取特定子结构的基础。这个关系涉及一个已经记忆化的局部解，以及我们考虑加入的下一个部分的代价。对于文本对齐而言，公式就是当前惩罚值与新拆分后缀的惩罚值之和。每一个动态规划优化任务都基于类似的递推关系。

## 决策空间的图论表示

现在，让我们从另一个角度来看待这个问题。我们可以将决策空间表示为一个有向无环图。它的最左侧节点（“源点”）是索引 0，并且它有多个直接后继节点：字符串中那些我们可以潜在拆分且不超过 50 字符行限制的索引节点，或者换句话说，每个从索引 0 延伸到某个单词末尾且长度不超过 50 字符的子串所对应的节点。接下来，我们以类似的方式，将每个后继节点与所有从它“可达”的节点相连，也就是说，这些节点关联的字符串位置索引值更大，并且它们的索引与当前节点索引之差小于 50。图的最终节点（“汇点”）的值是字符串的长度。每条边的代价就是惩罚函数的值。现在，任务就变成了寻找从源点到汇点的最短路径。

下面是针对示例字符串的 DAG 图，节点用潜在字符串拆分处的索引进行标记。如你所见，即使对于这样简单的字符串，图也已经相当大了，更不用说真实的文本了。但这可以让我们对算法需要评估的变体数量有一个概念。

![../images/502489_1_En_12_Chapter/502489_1_En_12_Figb_HTML.jpg](img/502489_1_En_12_Figb_HTML.jpg)

## 算法复杂度分析

这个算法的复杂度是多少？表面上看，它似乎是 `O(m²)`，其中 `m` 是单词数量，因为存在两个循环：一个遍历所有单词，另一个遍历剩余部分。然而，`(when (> len limit) (return))` 这行代码将内层循环限制在了字符串中能放入 `limit` 个字符的那部分，这实际上将其减少为常数次操作（不超过 `limit`，但实际上要少一个数量级）。因此，实际复杂度是 `O(m)`。^(¹⁹)